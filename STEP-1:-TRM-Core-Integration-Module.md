# ============================================================================

# STEP 1: TRM Core Integration Module

# playbook_trm_core.py

# 

# Purpose: Wrapper around TRM model for easy integration with playbook

# Handles model loading, embedding, reasoning steps, halt logic

# ============================================================================

import numpy as np
import torch
import torch.nn as nn
from typing import Tuple, Dict, Any, Optional
from pathlib import Path
import json

# ==============================================================================

# MINIMAL TRM MODEL WRAPPER

# ==============================================================================

class TRMInference:
“””
Lightweight wrapper around TRM model for inference.

```
Config (from your YAML):
- H_cycles: 3
- L_cycles: 6
- H_layers: 0
- L_layers: 2
- hidden_size: 512
- num_heads: 8
- puzzle_emb_ndim: 512
- puzzle_emb_len: 16
- halt_max_steps: 16
- halt_exploration_prob: 0.1
"""

def __init__(
    self,
    checkpoint_path: str = None,
    device: str = "cuda" if torch.cuda.is_available() else "cpu",
    config: Optional[Dict[str, Any]] = None
):
    """
    Initialize TRM inference wrapper.
    
    Args:
        checkpoint_path: Path to pretrained TRM weights (.pt file)
        device: 'cuda' or 'cpu'
        config: Optional config dict (if checkpoint not available, for demo)
    """
    self.device = device
    self.checkpoint_path = checkpoint_path
    
    # Default config (from your YAML)
    self.config = config or {
        'H_cycles': 3,
        'L_cycles': 6,
        'H_layers': 0,
        'L_layers': 2,
        'hidden_size': 512,
        'num_heads': 8,
        'puzzle_emb_ndim': 512,
        'puzzle_emb_len': 16,
        'halt_max_steps': 16,
        'halt_exploration_prob': 0.1,
        'forward_dtype': 'bfloat16',
    }
    
    self.model = None
    self.loaded = False
    
    # Try to load checkpoint if provided
    if checkpoint_path and Path(checkpoint_path).exists():
        self._load_checkpoint(checkpoint_path)
    else:
        print(f"⚠️  No checkpoint at {checkpoint_path}. Running in demo mode.")
        print("   TRM model will use mock embeddings. For real inference, provide checkpoint.")

def _load_checkpoint(self, checkpoint_path: str):
    """
    Load pretrained TRM model from checkpoint.
    
    Expected checkpoint structure:
    {
        'model': {...state_dict...},
        'config': {...},
        'step': int,
    }
    """
    print(f"Loading TRM checkpoint from {checkpoint_path}...")
    try:
        ckpt = torch.load(checkpoint_path, map_location=self.device)
        
        # Update config if available in checkpoint
        if 'config' in ckpt:
            self.config.update(ckpt['config'])
        
        # TODO: Load actual model architecture here
        # This requires access to TRM repo: src/arch/trm.py
        # For now, placeholder:
        print("  ✓ Config loaded")
        print("  ⚠️  Model architecture loading requires TRM repo import")
        print("      Add: from src.arch.trm import TinyRecursiveModel")
        
        self.loaded = True
        
    except Exception as e:
        print(f"❌ Failed to load checkpoint: {e}")
        print("   Continuing in demo mode...")

# =========================================================================
# EMBEDDING STAGE
# =========================================================================

def embed_puzzle(self, input_grid: np.ndarray) -> torch.Tensor:
    """
    Embed input puzzle into latent space.
    
    Args:
        input_grid: np.ndarray of shape (H, W) with color values [0-9]
    
    Returns:
        Embedded tensor of shape (puzzle_emb_len, puzzle_emb_ndim)
        = (16, 512) by default
    """
    # Normalize grid to [0, 1]
    grid_normalized = input_grid.astype(np.float32) / 9.0
    
    if self.loaded and self.model:
        # Use real model
        grid_tensor = torch.from_numpy(grid_normalized).to(self.device)
        with torch.no_grad():
            x = self.model.encode_puzzle(grid_tensor)
    else:
        # Demo mode: random embedding
        x = torch.randn(
            self.config['puzzle_emb_len'],
            self.config['puzzle_emb_ndim'],
            dtype=torch.float32,
            device=self.device
        )
    
    return x

def initial_output_embedding(self, input_grid: np.ndarray) -> torch.Tensor:
    """
    Generate initial predicted output embedding.
    
    Usually a learned bias or derived from input embedding.
    
    Returns:
        Tensor of shape (puzzle_emb_len, puzzle_emb_ndim)
    """
    if self.loaded and self.model:
        with torch.no_grad():
            y = self.model.initial_output(input_grid)
    else:
        # Demo: random initialization
        y = torch.randn(
            self.config['puzzle_emb_len'],
            self.config['puzzle_emb_ndim'],
            dtype=torch.float32,
            device=self.device
        )
    
    return y

def initial_latent_state(self, input_grid: np.ndarray) -> torch.Tensor:
    """
    Initialize latent reasoning state z.
    
    z stores intermediate reasoning (e.g., detected patterns, constraints).
    
    Returns:
        Tensor of shape (puzzle_emb_len, puzzle_emb_ndim)
    """
    if self.loaded and self.model:
        with torch.no_grad():
            z = self.model.initial_latent()
    else:
        # Demo: zeros or small random
        z = torch.zeros(
            self.config['puzzle_emb_len'],
            self.config['puzzle_emb_ndim'],
            dtype=torch.float32,
            device=self.device
        )
    
    return z

# =========================================================================
# REASONING STEP (L-cycle local refinement)
# =========================================================================

def reasoning_step(
    self,
    x: torch.Tensor,
    y: torch.Tensor,
    z: torch.Tensor,
) -> Tuple[torch.Tensor, torch.Tensor]:
    """
    Perform one local reasoning step (L-cycle iteration).
    
    TRM does:
    1. Improve z given (x, y, z)  ← latent refinement
    2. Improve y given (y, z)     ← output refinement
    
    Args:
        x: Input embedding (puzzle_emb_len, hidden_size)
        y: Current output embedding (puzzle_emb_len, hidden_size)
        z: Latent state (puzzle_emb_len, hidden_size)
    
    Returns:
        (y_new, z_new): Updated embeddings
    """
    if self.loaded and self.model:
        with torch.no_grad():
            y_new, z_new = self.model.local_step(x, y, z)
    else:
        # Demo: small perturbations
        noise_scale = 0.01
        y_new = y + torch.randn_like(y) * noise_scale
        z_new = z + torch.randn_like(z) * noise_scale
    
    return y_new, z_new

# =========================================================================
# ACT HALT LOGIC (Adaptive Computation Time)
# =========================================================================

def compute_halt_probability(
    self,
    y: torch.Tensor,
    z: torch.Tensor,
    step: int
) -> float:
    """
    Compute probability to halt reasoning (ACT mechanism).
    
    From config: no_ACT_continue: True
    → Use sigmoid of halt signal, not continue loss
    
    Args:
        y: Current output embedding
        z: Current latent state
        step: Current step number (for decay schedule)
    
    Returns:
        Probability to halt [0, 1]
    """
    if self.loaded and self.model:
        with torch.no_grad():
            halt_logit = self.model.compute_halt_logit(y, z)
            halt_prob = torch.sigmoid(halt_logit).item()
    else:
        # Demo: increasing halt probability with steps
        halt_prob = min(0.5, step / self.config['halt_max_steps'])
    
    return halt_prob

def should_halt(
    self,
    halt_prob: float,
    threshold: float = 0.9,
    exploration_prob: float = 0.1
) -> bool:
    """
    Decision: halt reasoning or continue?
    
    Logic:
    - If halt_prob > threshold: likely halt
    - With exploration_prob: explore more steps anyway
    
    Args:
        halt_prob: Computed halt probability [0, 1]
        threshold: Halt threshold (default 0.9 = confident stop)
        exploration_prob: Probability to ignore halt signal
    
    Returns:
        True if should halt, False if continue
    """
    # Exploration: sometimes ignore halt signal
    if np.random.rand() < exploration_prob:
        return False
    
    # Regular ACT decision
    return halt_prob > threshold

# =========================================================================
# DECODE UTILS (from embedding back to grid)
# =========================================================================

def decode_output(self, y_embedding: torch.Tensor) -> np.ndarray:
    """
    Decode output embedding y back to grid.
    
    Args:
        y_embedding: Tensor of shape (puzzle_emb_len, hidden_size)
    
    Returns:
        Grid np.ndarray of shape (H, W) with values [0-9]
    """
    if self.loaded and self.model:
        with torch.no_grad():
            grid = self.model.decode_output(y_embedding)
    else:
        # Demo: random grid
        grid = np.random.randint(0, 10, size=(15, 15), dtype=np.int32)
    
    # Ensure valid color range
    grid = np.clip(grid, 0, 9)
    return grid.astype(np.int32)

# =========================================================================
# BATCH OPERATIONS (future optimization)
# =========================================================================

def batch_reasoning_steps(
    self,
    x_list: list,
    y_list: list,
    z_list: list,
) -> Tuple[list, list]:
    """
    Apply reasoning step to batch of (x, y, z) tuples.
    Useful for parallel processing of multiple puzzles.
    
    Args:
        x_list, y_list, z_list: Lists of embeddings
    
    Returns:
        (y_new_list, z_new_list)
    """
    y_new_list = []
    z_new_list = []
    
    for x, y, z in zip(x_list, y_list, z_list):
        y_new, z_new = self.reasoning_step(x, y, z)
        y_new_list.append(y_new)
        z_new_list.append(z_new)
    
    return y_new_list, z_new_list

# =========================================================================
# CONFIG & STATUS
# =========================================================================

def print_config(self):
    """Print current TRM configuration."""
    print("\n" + "="*60)
    print("TRM Configuration")
    print("="*60)
    for key, val in self.config.items():
        print(f"  {key:.<40} {val}")
    print(f"  {'Model loaded':.<40} {self.loaded}")
    print(f"  {'Device':.<40} {self.device}")
    print("="*60 + "\n")
```

# ==============================================================================

# FACTORY FUNCTION for easy instantiation

# ==============================================================================

def create_trm_inference(
checkpoint_path: Optional[str] = None,
device: str = “cuda” if torch.cuda.is_available() else “cpu”
) -> TRMInference:
“””
Create TRM inference wrapper.

```
Usage:
    trm = create_trm_inference("path/to/checkpoint.pt")
    x = trm.embed_puzzle(input_grid)
    y, z = initial_states
    y_new, z_new = trm.reasoning_step(x, y, z)
"""
return TRMInference(checkpoint_path=checkpoint_path, device=device)
```

# ==============================================================================

# DEMO: How to use

# ==============================================================================

if **name** == “**main**”:
# Create inference engine
trm = TRMInference()
trm.print_config()

```
# Demo puzzle (random grid)
input_grid = np.random.randint(0, 10, size=(15, 15), dtype=np.int32)

print("Demo: Embedding puzzle...")
x = trm.embed_puzzle(input_grid)
print(f"  Input embedding shape: {x.shape}")

print("\nDemo: Initialize reasoning state...")
y = trm.initial_output_embedding(input_grid)
z = trm.initial_latent_state(input_grid)
print(f"  Output embedding shape: {y.shape}")
print(f"  Latent state shape: {z.shape}")

print("\nDemo: Reasoning loop...")
halt_probs = []
for step in range(5):
    y, z = trm.reasoning_step(x, y, z)
    halt_prob = trm.compute_halt_probability(y, z, step)
    halt_probs.append(halt_prob)
    should_halt = trm.should_halt(halt_prob)
    print(f"  Step {step}: halt_prob={halt_prob:.3f}, should_halt={should_halt}")

print("\nDemo: Decode output...")
output_grid = trm.decode_output(y)
print(f"  Output grid shape: {output_grid.shape}")
print(f"  Output grid:\n{output_grid}")

print("\n✅ TRM Core module ready!")
```