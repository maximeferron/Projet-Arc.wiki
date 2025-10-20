# ============================================================================

# MODULE 14: ARC Benchmark & Test Suite

# arc_benchmark_test.py

# 

# Purpose: Test playbook on real ARC-2 puzzles, measure baseline performance

# Minimal config (modules 1-6 only), no external dependencies

# 

# Run on Monday to get real baseline before any optimization

# ============================================================================

import numpy as np
import json
import time
from pathlib import Path
from typing import Dict, List, Any, Tuple
from dataclasses import dataclass
import csv

# ==============================================================================

# BENCHMARK CONFIG

# ==============================================================================

@dataclass
class BenchmarkConfig:
“”“Configuration for benchmark.”””
dataset_path: str = ‘data/arc_agi_2/training’
num_puzzles_per_level: int = 5  # Test 5 puzzles per level
levels: List[int] = None  # Which levels to test [1-12]
timeout_per_puzzle: float = 10.0  # Max seconds per puzzle
verbose: bool = True
save_results: bool = True
output_dir: str = ‘benchmark_results’

```
def __post_init__(self):
    if self.levels is None:
        self.levels = list(range(1, 13))
```

# ==============================================================================

# PUZZLE LOADER

# ==============================================================================

class PuzzleLoader:
“”“Load ARC-2 puzzles by difficulty level.”””

```
def __init__(self, dataset_path: str):
    self.dataset_path = Path(dataset_path)
    self.puzzles = {}
    self.difficulty_map = None

def load_all_puzzles(self) -> Dict[int, List[Dict]]:
    """Load all puzzles, estimate difficulty levels."""
    
    puzzles_by_level = {i: [] for i in range(1, 13)}
    
    if not self.dataset_path.exists():
        print(f"Warning: {self.dataset_path} not found")
        print("Creating dummy puzzles for testing...")
        return self._create_dummy_puzzles()
    
    json_files = sorted(self.dataset_path.glob('*.json'))
    
    if not json_files:
        print("No JSON files found. Using dummy puzzles.")
        return self._create_dummy_puzzles()
    
    print(f"Loading {len(json_files)} puzzles from {self.dataset_path}...")
    
    for i, json_file in enumerate(json_files):
        try:
            with open(json_file, 'r') as f:
                puzzle = json.load(f)
                puzzle['puzzle_id'] = json_file.stem
                
                # Estimate difficulty (simple heuristic)
                level = self._estimate_difficulty(puzzle)
                puzzles_by_level[level].append(puzzle)
            
            if (i + 1) % 100 == 0:
                print(f"  Loaded {i+1}/{len(json_files)}")
        
        except Exception as e:
            continue
    
    self.puzzles = puzzles_by_level
    return puzzles_by_level

@staticmethod
def _estimate_difficulty(puzzle: Dict) -> int:
    """
    Simple difficulty estimation based on puzzle characteristics.
    
    Heuristics:
    - More colors = harder
    - Larger grids = harder
    - More examples = easier
    """
    
    train = puzzle.get('train', [])
    
    if not train:
        return 6  # Default middle
    
    # Calculate complexity metrics
    grid_sizes = []
    colors_set = set()
    
    for ex in train:
        try:
            inp = np.array(ex['input'])
            out = np.array(ex['output'])
            grid_sizes.append(inp.size)
            colors_set.update(np.unique(inp).tolist())
            colors_set.update(np.unique(out).tolist())
        except:
            continue
    
    if not grid_sizes:
        return 6
    
    avg_size = np.mean(grid_sizes)
    num_colors = len(colors_set)
    num_examples = len(train)
    
    # Score (higher = harder)
    score = 0
    score += min(12, avg_size / 50)  # Larger grids = harder
    score += min(12, num_colors)      # More colors = harder
    score -= min(3, num_examples / 2) # More examples = easier
    
    # Map to level 1-12
    level = max(1, min(12, int(score)))
    return level

@staticmethod
def _create_dummy_puzzles() -> Dict[int, List[Dict]]:
    """Create dummy puzzles for testing if dataset not available."""
    
    puzzles = {i: [] for i in range(1, 13)}
    
    # Level 1-3: Simple puzzles
    for level in [1, 2, 3]:
        for i in range(5):
            puzzle = {
                'puzzle_id': f'dummy_level{level}_{i}',
                'train': [
                    {
                        'input': [[0, 1], [1, 0]],
                        'output': [[1, 0], [0, 1]]
                    }
                ],
                'test': [
                    {'input': [[0, 2], [2, 0]]}
                ]
            }
            puzzles[level].append(puzzle)
    
    # Level 4-6: Medium puzzles
    for level in [4, 5, 6]:
        for i in range(5):
            puzzle = {
                'puzzle_id': f'dummy_level{level}_{i}',
                'train': [
                    {
                        'input': [[0, 1, 1], [0, 1, 1], [0, 0, 0]],
                        'output': [[1, 1, 0], [1, 1, 0], [0, 0, 0]]
                    }
                ],
                'test': [
                    {'input': [[0, 2, 2], [0, 2, 2], [0, 0, 0]]}
                ]
            }
            puzzles[level].append(puzzle)
    
    # Level 7-12: Hard puzzles (same for demo)
    for level in range(7, 13):
        for i in range(5):
            puzzle = {
                'puzzle_id': f'dummy_level{level}_{i}',
                'train': [
                    {
                        'input': [[0, 1, 1], [0, 1, 1], [0, 0, 0]],
                        'output': [[1, 1, 0], [1, 1, 0], [0, 0, 0]]
                    }
                ],
                'test': [
                    {'input': [[0, 2, 2], [0, 2, 2], [0, 0, 0]]}
                ]
            }
            puzzles[level].append(puzzle)
    
    return puzzles
```

# ==============================================================================

# BENCHMARK RUNNER

# ==============================================================================

@dataclass
class BenchmarkResult:
“”“Result for one puzzle.”””
puzzle_id: str
level: int
solved: bool
accuracy: float
time_seconds: float
error: str = None
output_shape: Tuple = None
confidence: float = 0.0

class ArcBenchmark:
“”“Run benchmark on ARC-2 puzzles.”””

```
def __init__(self, config: BenchmarkConfig):
    self.config = config
    self.loader = PuzzleLoader(config.dataset_path)
    self.results = []
    self.statistics = {}

def run(self, solver_class, solver_config=None) -> List[BenchmarkResult]:
    """
    Run benchmark on playbook.
    
    Args:
        solver_class: ARCPlaybook or similar
        solver_config: Configuration for solver
    
    Returns:
        List of BenchmarkResult
    """
    
    print(f"{'='*80}")
    print("ARC-2 BENCHMARK TEST")
    print(f"{'='*80}\n")
    
    # Load puzzles
    print("[Step 1] Loading puzzles...")
    all_puzzles = self.loader.load_all_puzzles()
    
    # Initialize solver
    print("[Step 2] Initializing solver...")
    if solver_config:
        solver = solver_class(solver_config)
    else:
        solver = solver_class()
    
    # Run tests per level
    print("[Step 3] Running benchmark...\n")
    
    for level in self.config.levels:
        puzzles_for_level = all_puzzles.get(level, [])
        
        if not puzzles_for_level:
            continue
        
        # Sample up to N puzzles
        sampled = puzzles_for_level[:self.config.num_puzzles_per_level]
        
        print(f"Level {level}: Testing {len(sampled)} puzzles...")
        level_accuracies = []
        level_times = []
        
        for puzzle in sampled:
            result = self._test_puzzle(solver, puzzle, level)
            self.results.append(result)
            
            if result.solved:
                level_accuracies.append(result.accuracy)
            
            level_times.append(result.time_seconds)
            
            status = "✓" if result.solved else "✗"
            print(f"  {status} {result.puzzle_id}: " +
                  f"acc={result.accuracy:.2f}, time={result.time_seconds:.2f}s")
        
        # Level summary
        if level_accuracies:
            avg_acc = np.mean(level_accuracies)
            print(f"  → Level {level} average accuracy: {avg_acc:.2%}\n")
        else:
            print(f"  → Level {level}: 0% solved\n")
    
    # Print summary
    self._print_summary()
    
    # Save results
    if self.config.save_results:
        self._save_results()
    
    return self.results

def _test_puzzle(self, solver, puzzle: Dict, level: int) -> BenchmarkResult:
    """Test single puzzle."""
    
    puzzle_id = puzzle.get('puzzle_id', 'unknown')
    start_time = time.time()
    
    try:
        # Set timeout
        result = solver.solve(puzzle)
        elapsed = time.time() - start_time
        
        if elapsed > self.config.timeout_per_puzzle:
            return BenchmarkResult(
                puzzle_id=puzzle_id,
                level=level,
                solved=False,
                accuracy=0.0,
                time_seconds=elapsed,
                error="Timeout"
            )
        
        # Check if output is valid
        output = result.get('output')
        confidence = result.get('confidence', 0.0)
        
        if output is None:
            return BenchmarkResult(
                puzzle_id=puzzle_id,
                level=level,
                solved=False,
                accuracy=0.0,
                time_seconds=elapsed,
                error="No output",
                confidence=confidence
            )
        
        # Convert to array
        output_arr = np.array(output)
        
        # Check if it matches expected output (if available)
        accuracy = 0.0
        if 'test' in puzzle and puzzle['test']:
            test_item = puzzle['test'][0]
            if 'output' in test_item:
                expected = np.array(test_item['output'])
                if output_arr.shape == expected.shape:
                    match = np.sum(output_arr == expected)
                    accuracy = match / expected.size
                else:
                    accuracy = 0.0  # Wrong shape
        else:
            # No expected output, just mark as attempted
            accuracy = 0.5
        
        solved = accuracy > 0.5
        
        return BenchmarkResult(
            puzzle_id=puzzle_id,
            level=level,
            solved=solved,
            accuracy=accuracy,
            time_seconds=elapsed,
            output_shape=output_arr.shape,
            confidence=confidence
        )
    
    except Exception as e:
        elapsed = time.time() - start_time
        return BenchmarkResult(
            puzzle_id=puzzle_id,
            level=level,
            solved=False,
            accuracy=0.0,
            time_seconds=elapsed,
            error=str(e)[:100]
        )

def _print_summary(self):
    """Print benchmark summary."""
    
    print(f"\n{'='*80}")
    print("BENCHMARK SUMMARY")
    print(f"{'='*80}\n")
    
    total = len(self.results)
    solved = sum(1 for r in self.results if r.solved)
    
    print(f"Total puzzles tested: {total}")
    print(f"Puzzles solved: {solved}")
    print(f"Success rate: {100*solved/max(total, 1):.1f}%")
    
    # By level
    print(f"\nPerformance by level:")
    for level in sorted(set(r.level for r in self.results)):
        level_results = [r for r in self.results if r.level == level]
        level_solved = sum(1 for r in level_results if r.solved)
        avg_acc = np.mean([r.accuracy for r in level_results])
        avg_time = np.mean([r.time_seconds for r in level_results])
        
        print(f"  Level {level:2d}: {level_solved}/{len(level_results)} solved, " +
              f"avg_acc={avg_acc:.2%}, avg_time={avg_time:.2f}s")
    
    # Overall stats
    all_accuracies = [r.accuracy for r in self.results]
    all_times = [r.time_seconds for r in self.results]
    
    print(f"\nOverall statistics:")
    print(f"  Average accuracy: {np.mean(all_accuracies):.2%}")
    print(f"  Average time: {np.mean(all_times):.2f}s")
    print(f"  Total time: {np.sum(all_times):.2f}s")
    
    # Errors
    errors = [r for r in self.results if r.error]
    if errors:
        print(f"\nErrors encountered ({len(errors)}):")
        error_types = {}
        for r in errors:
            error_types[r.error] = error_types.get(r.error, 0) + 1
        for error, count in sorted(error_types.items(), key=lambda x: -x[1])[:5]:
            print(f"  {error}: {count}")
    
    print(f"{'='*80}\n")

def _save_results(self):
    """Save results to CSV."""
    
    Path(self.config.output_dir).mkdir(exist_ok=True)
    
    csv_path = Path(self.config.output_dir) / 'benchmark_results.csv'
    
    with open(csv_path, 'w', newline='') as f:
        writer = csv.DictWriter(
            f,
            fieldnames=['puzzle_id', 'level', 'solved', 'accuracy', 'time_seconds', 'confidence', 'error']
        )
        writer.writeheader()
        
        for r in self.results:
            writer.writerow({
                'puzzle_id': r.puzzle_id,
                'level': r.level,
                'solved': r.solved,
                'accuracy': f"{r.accuracy:.3f}",
                'time_seconds': f"{r.time_seconds:.2f}",
                'confidence': f"{r.confidence:.3f}",
                'error': r.error or ''
            })
    
    print(f"Results saved to {csv_path}")
```

# ==============================================================================

# MAIN ENTRY POINT

# ==============================================================================

def run_benchmark_minimal():
“”“Run benchmark with minimal playbook (modules 1-6 only).”””

```
print("\n" + "="*80)
print("MONDAY BASELINE TEST - MINIMAL PLAYBOOK")
print("Modules 1-6 only (no external optimizations)")
print("="*80 + "\n")

# Configuration
config = BenchmarkConfig(
    dataset_path='data/arc_agi_2/training',
    num_puzzles_per_level=5,
    levels=[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12],
    timeout_per_puzzle=10.0,
    verbose=True
)

# Try to load playbook
try:
    from playbook_solve import ARCPlaybook, PlaybookConfig
    
    solver_config = PlaybookConfig()
    solver_config.verbose = False
    solver_config.num_candidates = 50
    solver_config.use_multiscale = False  # Disable external techs
    solver_config.use_dsl = False
    solver_config.use_star_trm = False
    solver_config.use_rl = False
    
    benchmark = ArcBenchmark(config)
    results = benchmark.run(ARCPlaybook, solver_config)
    
    print("\n✓ BASELINE TEST COMPLETE")
    print("Next: Review results, then decide on optimizations")
    
    return results

except ImportError as e:
    print(f"Error: Could not import playbook: {e}")
    print("Make sure playbook_solve.py is in the same directory")
    return []
```

if **name** == “**main**”:
results = run_benchmark_minimal()