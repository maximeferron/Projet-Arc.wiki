# ============================================================================

# STEP 2: TRM Reasoning Loops Module

# playbook_reasoning_loops.py

# 

# Purpose: Implement TRM’s H-cycles (global) and L-cycles (local) reasoning

# Handles ACT halt logic, progress tracking, and convergence detection

# ============================================================================

import numpy as np
import torch
from typing import Tuple, Dict, List, Any, Optional
from dataclasses import dataclass, field
from collections import defaultdict
import time

# ==============================================================================

# REASONING HISTORY TRACKING

# ==============================================================================

@dataclass
class ReasoningStep:
“”“Single reasoning step record.”””
h_cycle: int
l_cycle: int
step: int
y: torch.Tensor  # Output embedding
z: torch.Tensor  # Latent state
halt_prob: float
should_halt: bool
improvement: float = 0.0  # Change from previous step

@dataclass
class ReasoningHistory:
“”“Track all reasoning steps for analysis and debugging.”””
steps: List[ReasoningStep] = field(default_factory=list)
total_steps: int = 0
total_time: float = 0.0
halted_at_step: int = -1
halted_by: str = “”  # ‘halt_signal’, ‘max_steps’, ‘convergence’, ‘timeout’

```
def add_step(self, step: ReasoningStep):
    """Add a reasoning step to history."""
    self.steps.append(step)
    self.total_steps += 1

def get_halt_probs(self) -> List[float]:
    """Get all halt probabilities."""
    return [s.halt_prob for s in self.steps]

def get_y_embeddings(self) -> List[torch.Tensor]:
    """Get all output embeddings."""
    return [s.y for s in self.steps]

def get_convergence_rate(self, window: int = 5) -> float:
    """Estimate convergence: avg improvement in last N steps."""
    if len(self.steps) < window:
        return 0.0
    recent = self.steps[-window:]
    improvements = [s.improvement for s in recent]
    return float(np.mean(improvements))

def summary(self) -> Dict[str, Any]:
    """Get summary statistics."""
    return {
        'total_steps': self.total_steps,
        'total_time': self.total_time,
        'halted_by': self.halted_by,
        'halted_at_step': self.halted_at_step,
        'avg_halt_prob': float(np.mean(self.get_halt_probs())) if self.steps else 0.0,
        'final_halt_prob': self.steps[-1].halt_prob if self.steps else 0.0,
        'convergence_rate': self.get_convergence_rate(),
    }
```

# ==============================================================================

# CONVERGENCE DETECTION

# ==============================================================================

class ConvergenceDetector:
“”“Detect if reasoning has converged (no more improvement).”””

```
def __init__(
    self,
    window_size: int = 5,
    threshold: float = 1e-4,
    min_steps: int = 3
):
    """
    Args:
        window_size: Number of steps to look back
        threshold: Improvement threshold below which we consider converged
        min_steps: Minimum steps before checking convergence
    """
    self.window_size = window_size
    self.threshold = threshold
    self.min_steps = min_steps
    self.improvement_history = []

def update(self, improvement: float):
    """Update with new improvement value."""
    self.improvement_history.append(improvement)

def has_converged(self) -> bool:
    """Check if converged."""
    if len(self.improvement_history) < self.min_steps:
        return False
    
    recent = self.improvement_history[-self.window_size:]
    avg_improvement = np.mean(np.abs(recent))
    
    return avg_improvement < self.threshold

def reset(self):
    """Reset history."""
    self.improvement_history = []
```

# ==============================================================================

# MAIN REASONING LOOP

# ==============================================================================

def compute_embedding_similarity(y1: torch.Tensor, y2: torch.Tensor) -> float:
“””
Compute L2 distance between two embeddings (normalized).
Lower = more similar = less improvement needed.

```
Returns: [0, 1] where 0 = identical, 1 = completely different
"""
if y1 is None or y2 is None:
    return 0.0

distance = torch.norm(y1 - y2).item()
# Normalize by typical embedding magnitude
magnitude = torch.norm(y1).item() + 1e-6
similarity = min(1.0, distance / magnitude)

return float(similarity)
```

def deep_recursive_reasoning(
trm_model,  # TRMInference instance
input_grid: np.ndarray,
train_examples: Optional[List[Dict]] = None,
max_time: float = 10.0,
verbose: bool = False
) -> Tuple[torch.Tensor, torch.Tensor, ReasoningHistory]:
“””
Core TRM reasoning loop with H-cycles and L-cycles.

```
Architecture (from config):
- H_cycles: 3 (global reasoning iterations)
- L_cycles: 6 (local refinement per H-cycle)
- halt_max_steps: 16 (max local steps per L-cycle)
- no_ACT_continue: True (halt on sigmoid, not continue loss)

Args:
    trm_model: TRMInference instance
    input_grid: Input puzzle grid
    train_examples: Optional training examples (for constraint info)
    max_time: Maximum time budget (seconds)
    verbose: Print progress

Returns:
    (y_final, z_final, history)
    - y_final: Final output embedding
    - z_final: Final latent state
    - history: ReasoningHistory with all steps
"""

start_time = time.time()
history = ReasoningHistory()
convergence_detector = ConvergenceDetector()

# =========================================================================
# PHASE 0: Embedding
# =========================================================================

if verbose:
    print("\n[TRM] Phase 0: Embedding puzzle...")

x = trm_model.embed_puzzle(input_grid)  # Global input
y = trm_model.initial_output_embedding(input_grid)
z = trm_model.initial_latent_state(input_grid)

y_prev = y.clone()

if verbose:
    print(f"  Input: {x.shape}, Output: {y.shape}, Latent: {z.shape}")

# =========================================================================
# PHASE 1: H-CYCLES (Global Reasoning)
# =========================================================================

H_cycles = trm_model.config.get('H_cycles', 3)
L_cycles = trm_model.config.get('L_cycles', 6)
halt_max_steps = trm_model.config.get('halt_max_steps', 16)

for h_cycle in range(H_cycles):
    
    if verbose:
        print(f"\n[TRM] H-cycle {h_cycle + 1}/{H_cycles}")
    
    # =====================================================================
    # PHASE 2: L-CYCLES (Local Refinement)
    # =====================================================================
    
    for l_cycle in range(L_cycles):
        
        if verbose:
            print(f"  L-cycle {l_cycle + 1}/{L_cycles}", end=" | ")
        
        # =================================================================
        # LOCAL REASONING STEPS
        # =================================================================
        
        halted = False
        for step in range(halt_max_steps):
            
            # Check time budget
            elapsed = time.time() - start_time
            if elapsed > max_time:
                if verbose:
                    print(f"\n  ⏱️  Timeout! Halting at step {step}")
                history.halted_by = 'timeout'
                break
            
            # Local reasoning step
            y_new, z_new = trm_model.reasoning_step(x, y, z)
            
            # Compute improvement (how much y changed)
            improvement = compute_embedding_similarity(y, y_new)
            convergence_detector.update(improvement)
            
            # ACT: Compute halt probability
            halt_prob = trm_model.compute_halt_probability(y_new, z_new, step)
            
            # ACT: Decision
            exploration_prob = trm_model.config.get('halt_exploration_prob', 0.1)
            should_halt_signal = trm_model.should_halt(
                halt_prob,
                threshold=0.9,
                exploration_prob=exploration_prob
            )
            
            # Record step
            rec = ReasoningStep(
                h_cycle=h_cycle,
                l_cycle=l_cycle,
                step=step,
                y=y_new.clone().detach(),
                z=z_new.clone().detach(),
                halt_prob=halt_prob,
                should_halt=should_halt_signal,
                improvement=improvement
            )
            history.add_step(rec)
            
            # Update state
            y = y_new
            z = z_new
            
            # Convergence check
            if convergence_detector.has_converged():
                if verbose:
                    print(f"step {step}: CONVERGED")
                history.halted_by = 'convergence'
                halted = True
                break
            
            # ACT halt check
            if should_halt_signal:
                if verbose:
                    print(f"step {step}: halt_prob={halt_prob:.3f} → HALT")
                history.halted_by = 'halt_signal'
                halted = True
                break
            
            # Progress every 5 steps
            if verbose and (step + 1) % 5 == 0:
                print(f"step {step}: halt_prob={halt_prob:.3f}, improvement={improvement:.4f}")
        
        if halted:
            break
    
    if history.halted_by in ['timeout', 'halt_signal']:
        break

# =========================================================================
# FINALIZATION
# =========================================================================

history.total_time = time.time() - start_time
history.halted_at_step = history.total_steps

if verbose:
    print("\n[TRM] Reasoning complete!")
    print(f"  Total steps: {history.total_steps}")
    print(f"  Total time: {history.total_time:.2f}s")
    print(f"  Halted by: {history.halted_by}")
    print(f"  Summary: {history.summary()}")

return y, z, history
```

# ==============================================================================

# ITERATIVE REFINEMENT HELPERS

# ==============================================================================

def iterative_improvement_loop(
trm_model,
x: torch.Tensor,
y_init: torch.Tensor,
z_init: torch.Tensor,
num_refinement_rounds: int = 3,
max_steps_per_round: int = 10,
verbose: bool = False
) -> Tuple[List[torch.Tensor], ReasoningHistory]:
“””
Run multiple rounds of refinement, each improving the previous.
Useful for very hard puzzles.

```
Returns:
    (y_history, history): List of y embeddings, overall history
"""
history = ReasoningHistory()
y_history = [y_init]
z = z_init
y = y_init

for round_idx in range(num_refinement_rounds):
    if verbose:
        print(f"\nRefinement round {round_idx + 1}/{num_refinement_rounds}")
    
    convergence_detector = ConvergenceDetector()
    
    for step in range(max_steps_per_round):
        y_new, z_new = trm_model.reasoning_step(x, y, z)
        improvement = compute_embedding_similarity(y, y_new)
        halt_prob = trm_model.compute_halt_probability(y_new, z_new, step)
        
        rec = ReasoningStep(
            h_cycle=0,
            l_cycle=round_idx,
            step=step,
            y=y_new.clone().detach(),
            z=z_new.clone().detach(),
            halt_prob=halt_prob,
            should_halt=False,
            improvement=improvement
        )
        history.add_step(rec)
        
        convergence_detector.update(improvement)
        
        if verbose:
            print(f"  Round {round_idx}.{step}: improvement={improvement:.4f}, halt_prob={halt_prob:.3f}")
        
        y = y_new
        z = z_new
        
        if convergence_detector.has_converged():
            if verbose:
                print(f"  → Converged after {step} steps")
            break
    
    y_history.append(y.clone().detach())

history.total_time = time.time()
return y_history, history
```

# ==============================================================================

# MULTI-PUZZLE PARALLEL REASONING

# ==============================================================================

def reasoning_batch(
trm_model,
input_grids: List[np.ndarray],
max_time_per_puzzle: float = 5.0,
verbose: bool = False
) -> List[Tuple[torch.Tensor, torch.Tensor, ReasoningHistory]]:
“””
Run reasoning on multiple puzzles (sequential, but can be parallelized).

```
Returns:
    List of (y_final, z_final, history) for each puzzle
"""
results = []

for i, grid in enumerate(input_grids):
    if verbose:
        print(f"\n[Batch] Processing puzzle {i + 1}/{len(input_grids)}")
    
    y, z, hist = deep_recursive_reasoning(
        trm_model,
        grid,
        max_time=max_time_per_puzzle,
        verbose=verbose
    )
    
    results.append((y, z, hist))

return results
```

# ==============================================================================

# ANALYSIS FUNCTIONS

# ==============================================================================

def analyze_reasoning_trajectory(history: ReasoningHistory) -> Dict[str, Any]:
“””
Analyze how reasoning progressed.
“””
if not history.steps:
return {}

```
halt_probs = history.get_halt_probs()
improvements = [s.improvement for s in history.steps]

return {
    'num_steps': len(history.steps),
    'halt_prob_mean': float(np.mean(halt_probs)),
    'halt_prob_std': float(np.std(halt_probs)),
    'halt_prob_max': float(np.max(halt_probs)),
    'halt_prob_final': float(halt_probs[-1]),
    'improvement_mean': float(np.mean(improvements)),
    'improvement_max': float(np.max(improvements)),
    'improvement_final': float(improvements[-1]),
    'convergence_rate': history.get_convergence_rate(),
    'halted_by': history.halted_by,
}
```

def plot_reasoning_progress(history: ReasoningHistory, title: str = “TRM Reasoning Progress”):
“””
Plot reasoning progress (requires matplotlib).
“””
try:
import matplotlib.pyplot as plt
except ImportError:
print(“Matplotlib not available. Skipping plot.”)
return

```
steps = np.arange(len(history.steps))
halt_probs = history.get_halt_probs()
improvements = [s.improvement for s in history.steps]

fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 8))

# Halt probability over time
ax1.plot(steps, halt_probs, 'b-', linewidth=2, label='Halt Probability')
ax1.axhline(y=0.9, color='r', linestyle='--', alpha=0.5, label='Halt Threshold (0.9)')
ax1.set_ylabel('Halt Probability', fontsize=12)
ax1.set_title(f"{title} - Halt Trajectory", fontsize=14)
ax1.legend()
ax1.grid(True, alpha=0.3)
ax1.set_ylim([0, 1.1])

# Improvement over time
ax2.plot(steps, improvements, 'g-', linewidth=2, label='Embedding Change')
ax2.set_xlabel('Step', fontsize=12)
ax2.set_ylabel('Improvement (Distance)', fontsize=12)
ax2.set_title("Convergence Progress", fontsize=14)
ax2.legend()
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.show()
```

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
from playbook_trm_core import TRMInference

```
print("="*80)
print("DEMO: TRM Reasoning Loops")
print("="*80)

# Create TRM model (demo mode)
trm = TRMInference()
trm.print_config()

# Create dummy puzzle
input_grid = np.random.randint(0, 10, size=(20, 20), dtype=np.int32)

print("\n" + "="*80)
print("Running reasoning loop...")
print("="*80)

y_final, z_final, history = deep_recursive_reasoning(
    trm,
    input_grid,
    max_time=5.0,
    verbose=True
)

print("\n" + "="*80)
print("Reasoning Analysis")
print("="*80)
analysis = analyze_reasoning_trajectory(history)
for key, val in analysis.items():
    if isinstance(val, float):
        print(f"  {key:.<40} {val:.4f}")
    else:
        print(f"  {key:.<40} {val}")

print("\n✅ Reasoning loop demo complete!")
```