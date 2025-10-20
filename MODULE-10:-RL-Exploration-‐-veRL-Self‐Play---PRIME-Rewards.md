# ============================================================================

# MODULE 10: RL Exploration - veRL Self-Play + PRIME Rewards

# playbook_rl_exploration.py

# 

# Purpose: Self-play RL pour explorer transformations optimales:

# - PROPOSE: Generate variants via mutations

# - SOLVE: Execute candidates

# - VALIDATE: Assign PRIME rewards (dense, per-pixel)

# - SELECT: Keep best performers

# ============================================================================

import numpy as np
from typing import List, Dict, Any, Tuple, Optional
import time
from dataclasses import dataclass

# ==============================================================================

# REWARD MODEL (PRIME - Per-token Reward Model)

# ==============================================================================

@dataclass
class RewardSignal:
“”“PRIME reward components.”””
consistency_score: float    # Pixel-wise match with training examples
diversity_bonus: float      # How novel is this output?
complexity_penalty: float   # Avoid overly complex transforms
total_reward: float         # Weighted sum

class PrimeRewardModel:
“”“PRIME: Rewards implicites denses pour chaque output.”””

```
def __init__(self):
    self.seen_outputs = set()

def compute_consistency_reward(
    self,
    output_grid: np.ndarray,
    train_examples: List[Dict[str, Any]]
) -> float:
    """
    Mesure consistency avec training examples.
    
    Multidimensional consistency:
    - Color distribution
    - Size plausibility
    - Pattern similarity
    
    Returns: [0-1] score
    """
    
    if not train_examples or output_grid is             mutation_rate: Probability of mutation
    """
    self.reward_model = reward_model or PrimeRewardModel()
    self.mutation_rate = mutation_rate
    self.population = []
    self.generation = 0

def propose_variants(
    self,
    programs: List[str],
    num_variants: int = 20
) -> List[str]:
    """
    PROPOSE: Génère variants via mutations.
    
    Mutations:
    - Swap operations
    - Add operations
    - Remove operations
    - Reorder operations
    
    Args:
        programs: Parent programs
        num_variants: Number to generate
    
    Returns:
        List of variant program names
    """
    
    variants = []
    
    for _ in range(num_variants):
        if not programs:
            break
        
        # Select random parent
        parent = np.random.choice(programs)
        parent_ops = parent.split('->')
        
        # Mutate
        mutation_type = np.random.choice([
            'swap', 'add', 'remove', 'reorder'
        ], p=[0.3, 0.3, 0.2, 0.2])
        
        if mutation_type == 'swap' and len(parent_ops) >= 2:
            i, j = np.random.choice(len(parent_ops), 2, replace=False)
            parent_ops[i], parent_ops[j] = parent_ops[j], parent_ops[i]
        
        elif mutation_type == 'add':
            ops_pool = ['rotate_90', 'flip_h', 'flip_v', 'transpose',
                       'remap_0_to_1', 'invert_colors', 'dilate']
            new_op = np.random.choice(ops_pool)
            insert_pos = np.random.randint(0, len(parent_ops) + 1)
            parent_ops.insert(insert_pos, new_op)
        
        elif mutation_type == 'remove' and len(parent_ops) > 1:
            remove_idx = np.random.randint(0, len(parent_ops))
            parent_ops.pop(remove_idx)
        
        elif mutation_type == 'reorder' and len(parent_ops) >= 2:
            np.random.shuffle(parent_ops)
        
        # Limit depth
        if len(parent_ops) > 5:
            parent_ops = parent_ops[:5]
        
        variant = '->'.join(parent_ops)
        variants.append(variant)
    
    return variants

def self_play_round(
    self,
    input_grid: np.ndarray,
    programs: List[Tuple[str, np.ndarray]],  # (name, output)
    train_examples: List[Dict[str, Any]],
    num_rounds: int = 1
) -> List[Tuple[str, np.ndarray, float]]:
    """
    Self-play round: PROPOSE → SOLVE → VALIDATE.
    
    Args:
        input_grid: Input puzzle
        programs: Parent programs with outputs
        train_examples: Training for validation
        num_rounds: Number of RL rounds
    
    Returns:
        List of (program_name, output, reward)
    """
    
    results = []
    
    for round_idx in range(num_rounds):
        # PROPOSE: Generate variants
        program_names = [name for name, _ in programs]
        variants = self.propose_variants(program_names, num_variants=20)
        
        # SOLVE: Execute (in real version, would execute DSL)
        # Here we simulate by creating mutations of outputs
        for variant_name in variants:
            try:
                # Simulate output (in reality, would execute program)
                if 'flip' in variant_name:
                    output = np.fliplr(input_grid) if 'flip_h' in variant_name else np.flipud(input_grid)
                elif 'rotate' in variant_name:
                    k = int(variant_name.split('_')[1]) // 90
                    output = np.rot90(input_grid, k)
                else:
                    output = input_grid.copy()
                
                # VALIDATE: Compute PRIME reward
                reward_signal = self.reward_model.compute_prime_reward(
                    output,
                    variant_name,
                    train_examples
                )
                
                results.append((variant_name, output, reward_signal.total_reward))
            
            except:
                continue
    
    return results
```

# ==============================================================================

# RL EXPLORER INTEGRATION

# ==============================================================================

class RLExplorer:
“”“High-level RL exploration interface.”””

```
def __init__(self):
    self.reward_model = PrimeRewardModel()
    self.self_play = SelfPlayRL(self.reward_model)

def explore_transformations(
    self,
    input_grid: np.ndarray,
    initial_programs: List[str],
    train_examples: List[Dict[str, Any]],
    num_generations: int = 3,
    population_size: int = 20,
    verbose: bool = False
) -> List[Tuple[np.ndarray, float, str]]:
    """
    Explore transformation space via RL.
    
    Générationally:
    1. Start with initial programs
    2. Run self-play rounds
    3. Select top performers
    4. Repeat for num_generations
    
    Returns:
        List of (output_grid, total_reward, program_name)
    """
    
    population = [(name, None) for name in initial_programs]
    all_results = []
    
    for gen_idx in range(num_generations):
        if verbose:
            print(f"  [RL Gen {gen_idx + 1}/{num_generations}]")
        
        # Run self-play
        results = self.self_play.self_play_round(
            input_grid,
            population,
            train_examples,
            num_rounds=1
        )
        
        all_results.extend(results)
        
        # Sort by reward
        results.sort(key=lambda x: x[2], reverse=True)
        
        # Select top performers for next generation
        population = [(name, out) for name, out, _ in results[:population_size]]
        
        if verbose and results:
            best_reward = results[0][2]
            print(f"    Best reward: {best_reward:.3f}")
    
    return all_results
```

def generate_rl_candidates(
input_grid: np.ndarray,
train_examples: List[Dict[str, Any]],
num_candidates: int = 30,
num_generations: int = 2,
verbose: bool = False
) -> List[np.ndarray]:
“””
Génère candidates via RL exploration.

```
Utilisé dans playbook_solve.py Phase 3.

Returns:
    List of candidate grids
"""

if verbose:
    print("  [RL Exploration] Running self-play RL...")

# Initial programs (simple transforms)
initial_programs = [
    'rotate_90',
    'flip_h',
    'flip_v',
    'transpose',
    'rotate_90->flip_h',
    'flip_h->rotate_90',
]

# Run RL explorer
explorer = RLExplorer()
rl_results = explorer.explore_transformations(
    input_grid,
    initial_programs,
    train_examples,
    num_generations=num_generations,
    population_size=10,
    verbose=verbose
)

# Extract candidates (sort by reward)
rl_results.sort(key=lambda x: x[1], reverse=True)

candidates = [out for out, _, _ in rl_results if out is not None]

if verbose:
    print(f"    Generated {len(candidates)} RL candidates")

return candidates[:num_candidates]
```

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: RL Exploration (veRL + PRIME)”)
print(”=”*80)

```
# Test grids
input_grid = np.array([
    [0, 1, 1],
    [0, 1, 1],
    [0, 0, 0],
], dtype=np.int32)

train_examples = [
    {'input': input_grid.tolist(), 'output': np.fliplr(input_grid).tolist()}
]

print("\nInput grid:")
print(input_grid)

# Test PRIME reward model
print("\n[PRIME Reward Model]")
reward_model = PrimeRewardModel()

test_output = np.fliplr(input_grid)
signal = reward_model.compute_prime_reward(
    test_output,
    'flip_h',
    train_examples
)

print(f"  Consistency: {signal.consistency_score:.3f}")
print(f"  Diversity bonus: {signal.diversity_bonus:.3f}")
print(f"  Complexity penalty: {signal.complexity_penalty:.3f}")
print(f"  Total reward: {signal.total_reward:.3f}")

# Test self-play
print("\n[Self-Play RL]")
self_play = SelfPlayRL(reward_model)

initial_programs = ['flip_h', 'rotate_90', 'flip_v']
programs_with_out = [(name, None) for name in initial_programs]

results = self_play.self_play_round(
    input_grid,
    programs_with_out,
    train_examples,
    num_rounds=1
)

print(f"  Generated {len(results)} variants")

if results:
    results.sort(key=lambda x: x[2], reverse=True)
    best_name, best_out, best_reward = results[0]
    print(f"  Best: {best_name} (reward={best_reward:.3f})")

# Test full exploration
print("\n[Full RL Exploration]")
candidates = generate_rl_candidates(
    input_grid,
    train_examples,
    num_candidates=10,
    num_generations=2,
    verbose=True
)

print(f"  Total candidates: {len(candidates)}")

print("\n✅ RL Exploration module ready!"):
        return 0.0
    
    rewards = []
    
    for example in train_examples:
        example_out = np.array(example['output'])
        
        # 1. Color distribution consistency
        out_colors = set(np.unique(output_grid).tolist())
        ex_colors = set(np.unique(example_out).tolist())
        color_overlap = len(out_colors & ex_colors) / max(len(out_colors | ex_colors), 1)
        
        # 2. Size plausibility
        size_match = 1.0 - abs(output_grid.size - example_out.size) / max(example_out.size, 1)
        size_match = max(0, min(1, size_match))
        
        # 3. Pattern similarity (Frobenius norm normalized)
        try:
            # Pad to same size
            h_max = max(output_grid.shape[0], example_out.shape[0])
            w_max = max(output_grid.shape[1], example_out.shape[1])
            
            out_padded = np.pad(output_grid, 
                               ((0, h_max - output_grid.shape[0]), 
                                (0, w_max - output_grid.shape[1])), 
                               constant_values=0)
            ex_padded = np.pad(example_out,
                              ((0, h_max - example_out.shape[0]),
                               (0, w_max - example_out.shape[1])),
                              constant_values=0)
            
            diff = np.sum(np.abs(out_padded - ex_padded))
            total = h_max * w_max * 9
            pattern_sim = 1.0 - (diff / total)
            pattern_sim = max(0, min(1, pattern_sim))
        except:
            pattern_sim = 0.5
        
        # Combine (weighted average)
        consistency = 0.3 * color_overlap + 0.3 * size_match + 0.4 * pattern_sim
        rewards.append(consistency)
    
    return float(np.mean(rewards)) if rewards else 0.5

def compute_diversity_bonus(
    self,
    output_grid: np.ndarray,
    bonus_weight: float = 0.1
) -> float:
    """
    Bonus pour diversité (exploratory bonus).
    
    Outputs que nous n'avons pas vus → bonus
    Outputs similaires aux précédents → malus
    
    Returns: [0-bonus_weight]
    """
    
    if output_grid is None:
        return 0.0
    
    output_key = tuple(output_grid.flatten())
    
    if output_key not in self.seen_outputs:
        self.seen_outputs.add(output_key)
        return bonus_weight  # Novel output
    else:
        return 0.0  # Seen before

def compute_complexity_penalty(
    self,
    program_name: str,
    penalty_weight: float = 0.05
) -> float:
    """
    Pénalité pour programs complexes (Occam's razor).
    
    Programs simples → moins de pénalité
    Programs longues → plus de pénalité
    
    Returns: [-penalty_weight, 0]
    """
    
    # Count number of operations
    num_ops = len(program_name.split('->'))
    
    # Penalty increases with complexity
    penalty = -penalty_weight * min(1.0, num_ops / 5.0)
    
    return float(penalty)

def compute_prime_reward(
    self,
    output_grid: np.ndarray,
    program_name: str,
    train_examples: List[Dict[str, Any]],
    weights: Dict[str, float] = None
) -> RewardSignal:
    """
    Compute full PRIME reward.
    
    PRIME = w_consistency * consistency
          + w_diversity * diversity_bonus
          + w_complexity * complexity_penalty
    
    Args:
        output_grid: Generated output
        program_name: Name of program (for complexity)
        train_examples: Training examples
        weights: Custom weights (or defaults)
    
    Returns:
        RewardSignal with breakdown
    """
    
    if weights is None:
        weights = {
            'consistency': 0.6,
            'diversity': 0.3,
            'complexity': 0.1,
        }
    
    consistency = self.compute_consistency_reward(output_grid, train_examples)
    diversity = self.compute_diversity_bonus(output_grid)
    complexity = self.compute_complexity_penalty(program_name)
    
    total_reward = (
        weights['consistency'] * consistency +
        weights['diversity'] * diversity +
        weights['complexity'] * complexity
    )
    
    return RewardSignal(
        consistency_score=consistency,
        diversity_bonus=diversity,
        complexity_penalty=complexity,
        total_reward=total_reward
    )
```

# ==============================================================================

# SELF-PLAY RL (veRL-style)

# ==============================================================================

class SelfPlayRL:
“”“veRL-style self-play: PROPOSE → SOLVE → VALIDATE.”””

```
def __init__(
    self,
    reward_model: Optional[PrimeRewardModel] = None,
    mutation_rate: float = 0.3
):
    """
    Initialize self-play RL.
    
    Args:
        reward_model: PRIME reward model
        mutation_rate:
```