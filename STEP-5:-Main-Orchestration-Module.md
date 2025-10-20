# ============================================================================

# STEP 5: Main Orchestration Module

# playbook_solve.py

# 

# Purpose: Main puzzle-solving orchestration

# Ties together all modules: features, TRM reasoning, transformations, validation

# ============================================================================

import numpy as np
import json
import time
from typing import Dict, List, Any, Optional, Tuple
from pathlib import Path

# Import all modules

try:
from playbook_trm_core import TRMInference, create_trm_inference
from playbook_reasoning_loops import deep_recursive_reasoning, ReasoningHistory
from playbook_transformations import generate_candidates_from_signature
from playbook_validation import validate_candidate, select_best_candidate, ensemble_vote
from playbook_features import (
analyze_puzzle_enhanced,
to_np,
build_structural_signature,
connected_components_by_color,
)
except ImportError as e:
print(f”⚠️  Import warning: {e}”)
print(”   Make sure all playbook modules are in the same directory”)

# ==============================================================================

# CONFIGURATION

# ==============================================================================

class PlaybookConfig:
“”“Configuration for puzzle solving.”””

```
def __init__(self):
    # TRM parameters
    self.trm_checkpoint: Optional[str] = None
    self.device: str = "cuda" if True else "cpu"  # torch.cuda.is_available()
    
    # Reasoning parameters
    self.max_reasoning_time: float = 10.0  # seconds
    self.verbose_reasoning: bool = True
    
    # Candidate generation parameters
    self.num_candidates: int = 50
    self.use_heuristics: bool = True
    self.use_trm_outputs: bool = True
    
    # Validation parameters
    self.validation_method: str = 'highest_score'  # 'highest_score', 'majority', 'weighted'
    self.min_confidence_threshold: float = 0.3
    
    # General
    self.verbose: bool = True
    self.save_intermediate: bool = False
    self.output_dir: Optional[str] = None

def to_dict(self) -> Dict:
    """Convert to dict for serialization."""
    return {
        'trm_checkpoint': self.trm_checkpoint,
        'device': self.device,
        'max_reasoning_time': self.max_reasoning_time,
        'verbose_reasoning': self.verbose_reasoning,
        'num_candidates': self.num_candidates,
        'use_heuristics': self.use_heuristics,
        'use_trm_outputs': self.use_trm_outputs,
        'validation_method': self.validation_method,
        'min_confidence_threshold': self.min_confidence_threshold,
        'verbose': self.verbose,
    }
```

# ==============================================================================

# MAIN PLAYBOOK CLASS

# ==============================================================================

class ARCPlaybook:
“””
Main orchestrator for solving ARC puzzles using:
1. Structural feature analysis
2. TRM-based recursive reasoning
3. Heuristic transformations
4. Validation & selection
“””

```
def __init__(self, config: Optional[PlaybookConfig] = None):
    """
    Initialize playbook.
    
    Args:
        config: PlaybookConfig instance
    """
    self.config = config or PlaybookConfig()
    
    # Initialize TRM model
    print(f"\n{'='*80}")
    print(f"Initializing ARC Playbook")
    print(f"{'='*80}")
    
    try:
        self.trm = create_trm_inference(
            checkpoint_path=self.config.trm_checkpoint,
            device=self.config.device
        )
        print(f"✓ TRM model initialized")
    except Exception as e:
        print(f"⚠️  TRM initialization failed: {e}")
        self.trm = None
    
    self.stats = {
        'puzzles_solved': 0,
        'total_time': 0.0,
        'avg_reasoning_time': 0.0,
    }

# =========================================================================
# PHASE 1: ANALYSIS
# =========================================================================

def analyze_puzzle(self, puzzle_data: Dict) -> Dict[str, Any]:
    """
    Phase 1: Analyze puzzle structure.
    
    Args:
        puzzle_data: {'train': [...], 'test': [...]}
    
    Returns:
        Analysis dict with features, difficulty, etc.
    """
    if self.config.verbose:
        print("\n[Phase 1] Analyzing puzzle structure...")
    
    try:
        analysis = analyze_puzzle_enhanced(puzzle_data)
    except Exception as e:
        if self.config.verbose:
            print(f"  ⚠️  Analysis failed: {e}")
        analysis = {
            'level': 6,
            'difficulty_score': 50,
            'features': {}
        }
    
    if self.config.verbose:
        print(f"  Difficulty: {analysis['level']}/12")
        print(f"  Score: {analysis['difficulty_score']:.1f}")
    
    return analysis

# =========================================================================
# PHASE 2: REASONING
# =========================================================================

def run_reasoning(
    self,
    puzzle_data: Dict,
    analysis: Dict
) -> Tuple[np.ndarray, np.ndarray, ReasoningHistory]:
    """
    Phase 2: Run TRM recursive reasoning.
    
    Args:
        puzzle_data: Puzzle data
        analysis: Output from analyze_puzzle()
    
    Returns:
        (y_final, z_final, reasoning_history)
    """
    if self.config.verbose:
        print("\n[Phase 2] Running TRM reasoning...")
    
    if not self.trm:
        if self.config.verbose:
            print("  ⚠️  TRM not available, skipping reasoning")
        return None, None, ReasoningHistory()
    
    # Get input grid from first test example
    test_input = puzzle_data['test'][0]['input']
    input_grid = to_np(test_input)
    
    try:
        y_final, z_final, history = deep_recursive_reasoning(
            self.trm,
            input_grid,
            train_examples=puzzle_data.get('train', []),
            max_time=self.config.max_reasoning_time,
            verbose=self.config.verbose_reasoning
        )
        
        if self.config.verbose:
            summary = history.summary()
            print(f"  ✓ Reasoning complete: {summary['total_steps']} steps, " +
                  f"time={summary['total_time']:.2f}s, halted_by={summary['halted_by']}")
        
        return y_final, z_final, history
        
    except Exception as e:
        if self.config.verbose:
            print(f"  ⚠️  Reasoning failed: {e}")
        return None, None, ReasoningHistory()

# =========================================================================
# PHASE 3: CANDIDATE GENERATION
# =========================================================================

def generate_candidates(
    self,
    puzzle_data: Dict,
    analysis: Dict,
    y_embedding: Optional[np.ndarray] = None,
    reasoning_history: Optional[ReasoningHistory] = None
) -> List[np.ndarray]:
    """
    Phase 3: Generate candidate solutions.
    
    Args:
        puzzle_data: Puzzle data
        analysis: Output from analyze_puzzle()
        y_embedding: Final output embedding from TRM
        reasoning_history: Reasoning history from TRM
    
    Returns:
        List of candidate grids
    """
    if self.config.verbose:
        print("\n[Phase 3] Generating candidates...")
    
    test_input = puzzle_data['test'][0]['input']
    input_grid = to_np(test_input)
    
    candidates = []
    
    # 1. TRM-based candidates (from reasoning history)
    if self.config.use_trm_outputs and reasoning_history and self.trm:
        if self.config.verbose:
            print(f"  - From TRM reasoning history ({len(reasoning_history.steps)} steps)...")
        
        try:
            # Take best y embeddings from history
            y_embeddings = reasoning_history.get_y_embeddings()
            for i, y in enumerate(y_embeddings[-10:]):  # Last 10 steps
                try:
                    grid = self.trm.decode_output(y)
                    candidates.append(grid)
                except:
                    pass
            
            if self.config.verbose and candidates:
                print(f"    ✓ Got {len(candidates)} TRM candidates")
        except Exception as e:
            if self.config.verbose:
                print(f"    ⚠️  Failed to extract TRM candidates: {e}")
    
    # 2. Heuristic candidates (from structural signature)
    if self.config.use_heuristics:
        if self.config.verbose:
            print(f"  - From heuristic transformations...")
        
        try:
            struct_sig = analysis.get('features', {}).get('struct_signature', {})
            heuristic_cands = generate_candidates_from_signature(
                input_grid,
                struct_sig,
                num_candidates=max(1, self.config.num_candidates - len(candidates))
            )
            candidates.extend(heuristic_cands)
            
            if self.config.verbose:
                print(f"    ✓ Got {len(heuristic_cands)} heuristic candidates")
        except Exception as e:
            if self.config.verbose:
                print(f"    ⚠️  Failed to generate heuristic candidates: {e}")
    
    # Remove duplicates
    unique_candidates = []
    seen_keys = set()
    for c in candidates:
        key = (c.shape, tuple(c.flatten()))
        if key not in seen_keys:
            seen_keys.add(key)
            unique_candidates.append(c)
    
    if self.config.verbose:
        print(f"  ✓ Total unique candidates: {len(unique_candidates)}")
    
    return unique_candidates

# =========================================================================
# PHASE 4: VALIDATION & SELECTION
# =========================================================================

def select_solution(
    self,
    candidates: List[np.ndarray],
    train_examples: List[Dict]
) -> Tuple[np.ndarray, float]:
    """
    Phase 4: Validate and select best candidate.
    
    Args:
        candidates: List of candidate grids
        train_examples: Training examples
    
    Returns:
        (best_grid, confidence_score)
    """
    if self.config.verbose:
        print("\n[Phase 4] Validating and selecting solution...")
    
    if not candidates:
        if self.config.verbose:
            print("  ⚠️  No candidates available!")
        return np.zeros((15, 15), dtype=np.int32), 0.0
    
    try:
        if self.config.validation_method == 'majority':
            best_solution, confidence = ensemble_vote(
                candidates,
                train_examples,
                method='majority',
                verbose=self.config.verbose
            )
        elif self.config.validation_method == 'weighted':
            best_solution, confidence = ensemble_vote(
                candidates,
                train_examples,
                method='weighted',
                verbose=self.config.verbose
            )
        else:  # highest_score
            best_solution, score = select_best_candidate(
                candidates,
                train_examples,
                verbose=self.config.verbose
            )
            confidence = score.overall_confidence
        
        if self.config.verbose:
            print(f"  ✓ Selected solution with confidence: {confidence:.3f}")
            if confidence < self.config.min_confidence_threshold:
                print(f"    ⚠️  Confidence below threshold ({self.config.min_confidence_threshold})")
        
        return best_solution, confidence
        
    except Exception as e:
        if self.config.verbose:
            print(f"  ⚠️  Selection failed: {e}")
        if candidates:
            return candidates[0], 0.5
        return np.zeros((15, 15), dtype=np.int32), 0.0

# =========================================================================
# MAIN SOLVE FUNCTION
# =========================================================================

def solve(self, puzzle_data: Dict) -> Dict[str, Any]:
    """
    Solve a single ARC puzzle using full pipeline.
    
    Args:
        puzzle_data: {
            'train': [{'input': [...], 'output': [...]}, ...],
            'test': [{'input': [...]}, ...],
            'puzzle_id': 'abc123'  # optional
        }
    
    Returns:
        Solution dict with output, confidence, and metadata
    """
    puzzle_start = time.time()
    puzzle_id = puzzle_data.get('puzzle_id', 'unknown')
    
    if self.config.verbose:
        print(f"\n{'='*80}")
        print(f"Solving puzzle: {puzzle_id}")
        print(f"{'='*80}")
    
    train_examples = puzzle_data.get('train', [])
    test_input = puzzle_data['test'][0]['input']
    
    # Phase 1: Analysis
    analysis = self.analyze_puzzle(puzzle_data)
    
    # Phase 2: Reasoning
    y_final, z_final, reasoning_history = self.run_reasoning(puzzle_data, analysis)
    
    # Phase 3: Generate candidates
    candidates = self.generate_candidates(
        puzzle_data,
        analysis,
        y_embedding=y_final,
        reasoning_history=reasoning_history
    )
    
    # Phase 4: Validation & selection
    solution_grid, confidence = self.select_solution(candidates, train_examples)
    
    # Finalize
    puzzle_time = time.time() - puzzle_start
    
    self.stats['puzzles_solved'] += 1
    self.stats['total_time'] += puzzle_time
    self.stats['avg_reasoning_time'] = self.stats['total_time'] / self.stats['puzzles_solved']
    
    result = {
        'puzzle_id': puzzle_id,
        'output': solution_grid.tolist(),
        'confidence': float(confidence),
        'time_seconds': float(puzzle_time),
        'num_candidates': len(candidates),
        'analysis': analysis,
        'reasoning_summary': reasoning_history.summary() if reasoning_history else {},
        'method': 'trm_playbook_hybrid',
    }
    
    if self.config.verbose:
        print(f"\n{'='*80}")
        print(f"Solution found!")
        print(f"  Confidence: {confidence:.3f}")
        print(f"  Time: {puzzle_time:.2f}s")
        print(f"  Output shape: {solution_grid.shape}")
        print(f"{'='*80}")
    
    return result

def solve_batch(self, puzzles: List[Dict]) -> List[Dict]:
    """Solve multiple puzzles."""
    results = []
    for puzzle in puzzles:
        result = self.solve(puzzle)
        results.append(result)
    return results

def print_stats(self):
    """Print solve statistics."""
    print(f"\n{'='*80}")
    print(f"Playbook Statistics")
    print(f"{'='*80}")
    print(f"  Puzzles solved: {self.stats['puzzles_solved']}")
    print(f"  Total time: {self.stats['total_time']:.2f}s")
    print(f"  Avg time per puzzle: {self.stats['avg_reasoning_time']:.2f}s")
    print(f"{'='*80}\n")
```

# ==============================================================================

# UTILITY FUNCTIONS

# ==============================================================================

def load_arc_puzzle(file_path: str) -> Dict:
“”“Load ARC puzzle from JSON file.”””
with open(file_path, ‘r’) as f:
return json.load(f)

def save_solution(solution: Dict, output_path: str):
“”“Save solution to JSON file.”””
Path(output_path).parent.mkdir(parents=True, exist_ok=True)
with open(output_path, ‘w’) as f:
json.dump(solution, f, indent=2)

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: ARC Playbook - Full Pipeline”)
print(”=”*80)

```
# Create config
config = PlaybookConfig()
config.verbose = True
config.verbose_reasoning = False
config.num_candidates = 20

# Initialize playbook
playbook = ARCPlaybook(config)

# Create dummy puzzle
dummy_puzzle = {
    'puzzle_id': 'demo_001',
    'train': [
        {
            'input': [[0, 1, 1], [0, 1, 1], [0, 0, 0]],
            'output': [[1, 1, 0], [1, 1, 0], [0, 0, 0]],
        }
    ],
    'test': [
        {
            'input': [[0, 2, 2], [0, 2, 2], [0, 0, 0]],
        }
    ]
}

# Solve
solution = playbook.solve(dummy_puzzle)

print(f"\nSolution output shape: {np.array(solution['output']).shape}")
print(f"Solution confidence: {solution['confidence']:.3f}")

playbook.print_stats()

print("✅ Playbook demo complete!")
```