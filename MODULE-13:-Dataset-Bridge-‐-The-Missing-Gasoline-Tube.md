# ============================================================================

# MODULE 13: Dataset Bridge - The Missing Gasoline Tube 🪝⛽

# playbook_dataset_bridge.py

# 

# Purpose: Connect the car (playbook) to the gas tank (dataset ARC-2/3)

# - Load puzzles from Kaggle/local

# - Route through playbook

# - Collect & aggregate results

# ============================================================================

import numpy as np
import json
import os
from pathlib import Path
from typing import Dict, List, Any, Optional, Tuple
import time
from dataclasses import dataclass
import pickle

# ==============================================================================

# DATASET LOADER

# ==============================================================================

@dataclass
class DatasetConfig:
“”“Configuration for dataset loading.”””
dataset_path: str = ‘data/arc_agi_2’
dataset_type: str = ‘arc2’  # ‘arc2’ or ‘arc3’
split: str = ‘training’  # ‘training’, ‘evaluation’, ‘test’
max_puzzles: Optional[int] = None  # Limit for testing
shuffle: bool = False
seed: int = 42

class ArcDatasetLoader:
“”“Load ARC-2/3 puzzles from various sources.”””

```
def __init__(self, config: DatasetConfig):
    """Initialize dataset loader."""
    self.config = config
    self.puzzles = []
    self.metadata = {}

def load_from_kaggle_format(self) -> List[Dict[str, Any]]:
    """
    Load from Kaggle ARC-AGI format.
    
    Expected structure:
    data/arc_agi_2/training/
    ├── 0a0ed6e4.json
    ├── 0a1e1c1f.json
    └── ...
    """
    
    puzzles = []
    base_path = Path(self.config.dataset_path) / self.config.split
    
    if not base_path.exists():
        raise ValueError(f"Dataset path not found: {base_path}")
    
    json_files = sorted(base_path.glob('*.json'))
    
    if self.config.max_puzzles:
        json_files = json_files[:self.config.max_puzzles]
    
    print(f"Loading {len(json_files)} puzzles from {base_path}...")
    
    for i, json_file in enumerate(json_files):
        try:
            with open(json_file, 'r') as f:
                puzzle_data = json.load(f)
                puzzle_data['puzzle_id'] = json_file.stem
                puzzles.append(puzzle_data)
            
            if (i + 1) % 100 == 0:
                print(f"  Loaded {i+1}/{len(json_files)}")
        
        except Exception as e:
            print(f"  Warning: Failed to load {json_file}: {e}")
    
    print(f"✓ Loaded {len(puzzles)} puzzles\n")
    return puzzles

def load_from_local_json(self, file_path: str) -> List[Dict[str, Any]]:
    """Load from single consolidated JSON file."""
    
    print(f"Loading puzzles from {file_path}...")
    
    with open(file_path, 'r') as f:
        data = json.load(f)
    
    if isinstance(data, list):
        puzzles = data
    elif isinstance(data, dict):
        puzzles = [
            {**puzzle_data, 'puzzle_id': puzzle_id}
            for puzzle_id, puzzle_data in data.items()
        ]
    else:
        raise ValueError("Invalid JSON format")
    
    if self.config.max_puzzles:
        puzzles = puzzles[:self.config.max_puzzles]
    
    print(f"✓ Loaded {len(puzzles)} puzzles\n")
    return puzzles

def load(self) -> List[Dict[str, Any]]:
    """Load dataset."""
    
    try:
        # Try Kaggle format first
        self.puzzles = self.load_from_kaggle_format()
    except:
        # Fallback to single JSON file
        json_path = Path(self.config.dataset_path) / f'{self.config.dataset_type}_{self.config.split}.json'
        self.puzzles = self.load_from_local_json(str(json_path))
    
    # Shuffle if requested
    if self.config.shuffle:
        np.random.seed(self.config.seed)
        np.random.shuffle(self.puzzles)
    
    return self.puzzles

def get_statistics(self) -> Dict[str, Any]:
    """Get dataset statistics."""
    
    grid_sizes = []
    num_train_examples = []
    num_test_examples = []
    
    for puzzle in self.puzzles:
        train = puzzle.get('train', [])
        test = puzzle.get('test', [])
        
        for ex in train:
            shape = np.array(ex['input']).shape
            grid_sizes.append(shape[0] * shape[1])
        
        num_train_examples.append(len(train))
        num_test_examples.append(len(test))
    
    stats = {
        'total_puzzles': len(self.puzzles),
        'avg_train_examples': np.mean(num_train_examples),
        'avg_test_examples': np.mean(num_test_examples),
        'avg_grid_size': np.mean(grid_sizes),
        'min_grid_size': np.min(grid_sizes),
        'max_grid_size': np.max(grid_sizes),
    }
    
    return stats
```

# ==============================================================================

# PIPELINE BRIDGE

# ==============================================================================

class PlaybookBridge:
“”“Bridge between dataset and playbook.”””

```
def __init__(self, solver_class, solver_config=None):
    """
    Initialize bridge.
    
    Args:
        solver_class: ARCPlaybook or HybridARCSolver
        solver_config: Configuration for solver
    """
    self.solver_class = solver_class
    self.solver_config = solver_config
    self.solver = None
    self.results = []
    self.statistics = {
        'total_puzzles': 0,
        'solved': 0,
        'failed': 0,
        'total_time': 0.0,
        'avg_confidence': 0.0,
    }

def initialize_solver(self):
    """Create solver instance."""
    if self.solver_config:
        self.solver = self.solver_class(self.solver_config)
    else:
        self.solver = self.solver_class()
    
    print(f"✓ Solver initialized: {self.solver_class.__name__}\n")

def solve_puzzle(self, puzzle: Dict[str, Any]) -> Dict[str, Any]:
    """Solve single puzzle through playbook."""
    
    try:
        result = self.solver.solve(puzzle)
        result['status'] = 'success'
        return result
    
    except Exception as e:
        return {
            'puzzle_id': puzzle.get('puzzle_id', 'unknown'),
            'status': 'failed',
            'error': str(e),
            'output': None,
            'confidence': 0.0,
        }

def solve_batch(
    self,
    puzzles: List[Dict[str, Any]],
    verbose: bool = True,
    save_interval: int = 100
) -> List[Dict[str, Any]]:
    """
    Solve batch of puzzles.
    
    Args:
        puzzles: List of puzzles
        verbose: Print progress
        save_interval: Save results every N puzzles
    
    Returns:
        List of results
    """
    
    if not self.solver:
        self.initialize_solver()
    
    self.results = []
    start_time = time.time()
    
    if verbose:
        print(f"{'='*80}")
        print(f"Solving {len(puzzles)} puzzles")
        print(f"{'='*80}\n")
    
    for i, puzzle in enumerate(puzzles):
        puzzle_start = time.time()
        result = self.solve_puzzle(puzzle)
        puzzle_time = time.time() - puzzle_start
        
        result['solver_time'] = puzzle_time
        self.results.append(result)
        
        self.statistics['total_puzzles'] += 1
        if result['status'] == 'success':
            self.statistics['solved'] += 1
        else:
            self.statistics['failed'] += 1
        self.statistics['total_time'] += puzzle_time
        
        # Progress
        if verbose and (i + 1) % 10 == 0:
            avg_conf = np.mean([
                r.get('confidence', 0) for r in self.results
                if r.get('status') == 'success'
            ])
            print(f"[{i+1}/{len(puzzles)}] Avg confidence: {avg_conf:.3f}, " +
                  f"Avg time: {puzzle_time:.2f}s")
        
        # Save checkpoint
        if (i + 1) % save_interval == 0:
            self._save_checkpoint(i + 1)
    
    total_time = time.time() - start_time
    self.statistics['total_time'] = total_time
    self.statistics['avg_confidence'] = np.mean([
        r.get('confidence', 0) for r in self.results
        if r.get('status') == 'success'
    ]) if self.statistics['solved'] > 0 else 0.0
    
    if verbose:
        self._print_summary()
    
    return self.results

def _save_checkpoint(self, num_solved: int):
    """Save intermediate results."""
    checkpoint = {
        'num_solved': num_solved,
        'results': self.results,
        'timestamp': time.time(),
    }
    
    with open(f'results_checkpoint_{num_solved}.pkl', 'wb') as f:
        pickle.dump(checkpoint, f)
    
    print(f"  [Checkpoint] Saved {num_solved} results")

def _print_summary(self):
    """Print solving summary."""
    print(f"\n{'='*80}")
    print("Summary")
    print(f"{'='*80}")
    print(f"  Total puzzles: {self.statistics['total_puzzles']}")
    print(f"  Solved: {self.statistics['solved']}")
    print(f"  Failed: {self.statistics['failed']}")
    print(f"  Success rate: {100*self.statistics['solved']/max(self.statistics['total_puzzles'], 1):.1f}%")
    print(f"  Total time: {self.statistics['total_time']:.2f}s")
    print(f"  Avg time per puzzle: {self.statistics['total_time']/max(self.statistics['total_puzzles'], 1):.2f}s")
    print(f"  Avg confidence: {self.statistics['avg_confidence']:.3f}")
    print(f"{'='*80}\n")
```

# ==============================================================================

# RESULTS MANAGER

# ==============================================================================

class ResultsManager:
“”“Manage and export results.”””

```
def __init__(self, output_dir: str = 'results'):
    """Initialize results manager."""
    self.output_dir = Path(output_dir)
    self.output_dir.mkdir(exist_ok=True)

def save_results_json(self, results: List[Dict], filename: str = 'solutions.json'):
    """Save results as JSON."""
    
    # Convert numpy arrays to lists
    results_serializable = []
    for r in results:
        r_copy = dict(r)
        if isinstance(r_copy.get('output'), np.ndarray):
            r_copy['output'] = r_copy['output'].tolist()
        results_serializable.append(r_copy)
    
    filepath = self.output_dir / filename
    with open(filepath, 'w') as f:
        json.dump(results_serializable, f, indent=2)
    
    print(f"✓ Saved results to {filepath}")

def save_results_csv(self, results: List[Dict], filename: str = 'results.csv'):
    """Save results as CSV for analysis."""
    
    import csv
    
    filepath = self.output_dir / filename
    
    with open(filepath, 'w', newline='') as f:
        writer = csv.DictWriter(
            f,
            fieldnames=['puzzle_id', 'status', 'confidence', 'time', 'num_candidates']
        )
        writer.writeheader()
        
        for r in results:
            writer.writerow({
                'puzzle_id': r.get('puzzle_id', 'unknown'),
                'status': r.get('status', 'unknown'),
                'confidence': r.get('confidence', 0),
                'time': r.get('time', 0),
                'num_candidates': r.get('num_candidates', 0),
            })
    
    print(f"✓ Saved CSV to {filepath}")

def save_submission(self, results: List[Dict], filename: str = 'submission.json'):
    """Save in ARC competition format."""
    
    submission = {}
    
    for r in results:
        puzzle_id = r.get('puzzle_id', 'unknown')
        output = r.get('output', [])
        
        # Convert to list if needed
        if isinstance(output, np.ndarray):
            output = output.tolist()
        
        submission[puzzle_id] = output
    
    filepath = self.output_dir / filename
    with open(filepath, 'w') as f:
        json.dump(submission, f)
    
    print(f"✓ Saved submission to {filepath}")
```

# ==============================================================================

# DEMO: THE FULL PIPELINE

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: Dataset Bridge - Connecting Car to Gas Tank”)
print(”=”*80 + “\n”)

```
# STEP 1: Load dataset
print("[Step 1] Loading dataset...")
config = DatasetConfig(
    dataset_path='data/arc_agi_2',
    dataset_type='arc2',
    split='training',
    max_puzzles=5  # Demo: 5 puzzles
)

loader = ArcDatasetLoader(config)
try:
    puzzles = loader.load()
    stats = loader.get_statistics()
    
    print(f"Dataset stats:")
    for key, val in stats.items():
        print(f"  {key}: {val:.1f}" if isinstance(val, float) else f"  {key}: {val}")
except FileNotFoundError:
    print("  ⚠️  Dataset not found. Using demo puzzles instead.\n")
    puzzles = [
        {
            'puzzle_id': 'demo_001',
            'train': [
                {'input': [[0,1],[1,0]], 'output': [[1,0],[0,1]]}
            ],
            'test': [
                {'input': [[0,2],[2,0]]}
            ]
        }
    ]

# STEP 2: Initialize bridge
print("\n[Step 2] Initializing bridge...")
try:
    from playbook_hybrid_solve import HybridARCSolver, HybridConfig
    
    solver_config = HybridConfig()
    solver_config.verbose = False
    solver_config.base_config.num_candidates = 30
    
    bridge = PlaybookBridge(HybridARCSolver, solver_config)
except ImportError:
    print("  ⚠️  Hybrid solver not available. Using basic playbook.\n")
    from playbook_solve import ARCPlaybook
    bridge = PlaybookBridge(ARCPlaybook)

# STEP 3: Solve batch
print("\n[Step 3] Solving puzzles through bridge...")
results = bridge.solve_batch(puzzles[:3], verbose=True)

# STEP 4: Save results
print("\n[Step 4] Saving results...")
manager = ResultsManager()
manager.save_results_json(results)
manager.save_results_csv(results)
manager.save_submission(results)

print(f"\n✅ Bridge working! Voiture 🏎️ + Essence ⛽ = Prêt à rouler! 🚀")
```