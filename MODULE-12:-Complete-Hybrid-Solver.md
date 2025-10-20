# ============================================================================

# MODULE 12: Complete Hybrid Solver

# playbook_hybrid_solve.py

# 

# FINAL INTEGRATION: Fusionne tous les modules Grok + Playbook

# Multi-Scale + DreamCoder + STaR + RL + CDC

# 

# Architecture: 7 phases pour résoudre ARC-AGI-2

# ============================================================================

import numpy as np
import time
from typing import Dict, Any, List, Optional
from dataclasses import dataclass

# Import all modules

try:
from playbook_solve import ARCPlaybook, PlaybookConfig
from playbook_multiscale import build_multiscale_signature, generate_multiscale_candidates
from playbook_dsl_generation import generate_dsl_candidates
from playbook_star_trm_fusion import generate_star_trm_candidates
from playbook_rl_exploration import generate_rl_candidates
from playbook_cdc_orchestration import cdc_enhance_playbook
from playbook_validation import select_best_candidate, ensemble_vote
except ImportError as e:
print(f”Warning: {e}”)

# ==============================================================================

# HYBRID PLAYBOOK CONFIGURATION

# ==============================================================================

@dataclass
class HybridConfig:
“”“Extended config for hybrid solver.”””

```
# Base playbook config
base_config: PlaybookConfig = # ==============================================================================
```

# HYBRID SOLVER

# ==============================================================================

class HybridARCSolver:
“”“Complete hybrid solver combining all Grok technologies.”””

```
def __init__(self, config: Optional[HybridConfig] = None):
    """Initialize hybrid solver."""
    self.config = config or HybridConfig()
    self.base_playbook = ARCPlaybook(self.config.base_config)
    self.stats = {
        'total_puzzles': 0,
        'total_time': 0.0,
        'candidates_by_tech': {},
        'final_confidences': [],
    }

def solve_7_phase_hybrid(
    self,
    puzzle_data: Dict[str, Any],
    verbose: bool = None
) -> Dict[str, Any]:
    """
    7-Phase Hybrid Pipeline:
    1. ANALYSIS: Multi-scale feature extraction
    2. CDC: Multi-AI tuning
    3. REASONING: TRM with ACT
    4. GENERATION: Multi-tech candidate generation
       - Phase 4a: Multi-scale candidates
       - Phase 4b: DSL candidates
       - Phase 4c: STaR+TRM candidates
       - Phase 4d: RL candidates
       - Phase 4e: Heuristic candidates
    5. VALIDATION: Multi-metric scoring
    6. ENSEMBLE: Voting strategies
    7. OUTPUT: Final solution
    
    Returns:
        Solution dict with confidence and metadata
    """
    
    verbose = verbose if verbose is not None else self.config.verbose
    puzzle_start = time.time()
    puzzle_id = puzzle_data.get('puzzle_id', 'unknown')
    
    if verbose:
        print(f"\n{'='*80}")
        print(f"HYBRID SOLVE: {puzzle_id}")
        print(f"{'='*80}")
    
    train_examples = puzzle_data.get('train', [])
    test_input = puzzle_data['test'][0]['input']
    input_grid = np.array(test_input, dtype=np.int32)
    
    # =====================================================================
    # PHASE 1: ANALYSIS + Multi-Scale Features
    # =====================================================================
    
    if verbose:
        print("\n[Phase 1] Multi-Scale Analysis...")
    
    analysis = self.base_playbook.analyze_puzzle(puzzle_data)
    multiscale_sig = build_multiscale_signature(input_grid)
    
    if verbose:
        print(f"  Difficulty: {analysis['level']}/12")
        print(f"  Grid size: {input_grid.shape}")
        print(f"  Multi-scale symmetries: {multiscale_sig['symmetries_global']}")
    
    # =====================================================================
    # PHASE 2: CDC Multi-AI Enhancement
    # =====================================================================
    
    if self.config.use_cdc and verbose:
        print("\n[Phase 2] CDC Multi-AI Tuning...")
        
        current_perf = {
            'accuracy': 0.35,
            'avg_confidence': 0.5,
            'speed': self.config.base_config.max_reasoning_time,
        }
        
        enhanced_config = cdc_enhance_playbook(
            puzzle_data,
            self.config.base_config,
            current_perf,
            verbose=False
        )
        
        if verbose:
            print(f"  Recommended num_candidates: {enhanced_config.num_candidates}")
            print(f"  Recommended validation: {enhanced_config.validation_method}")
    
    # =====================================================================
    # PHASE 3: TRM Reasoning
    # =====================================================================
    
    if verbose:
        print("\n[Phase 3] TRM Recursive Reasoning...")
    
    y_final, z_final, reasoning_history = self.base_playbook.run_reasoning(
        puzzle_data, analysis
    )
    
    if verbose:
        summary = reasoning_history.summary()
        print(f"  Reasoning steps: {summary['total_steps']}")
        print(f"  Halted by: {summary['halted_by']}")
        print(f"  Time: {summary['total_time']:.2f}s")
    
    # =====================================================================
    # PHASE 4: Multi-Tech Candidate Generation
    # =====================================================================
    
    if verbose:
        print("\n[Phase 4] Generating Candidates (Multi-Tech)...")
    
    num_total = self.config.base_config.num_candidates
    candidates_all = []
    
    # 4a: Multi-Scale Candidates
    if self.config.use_multiscale:
        num_ms = max(1, int(num_total * self.config.multiscale_pct))
        try:
            ms_candidates = generate_multiscale_candidates(
                input_grid, multiscale_sig, num_ms
            )
            candidates_all.extend(ms_candidates)
            self.stats['candidates_by_tech']['multiscale'] = len(ms_candidates)
            if verbose:
                print(f"  Multi-scale: {len(ms_candidates)}")
        except Exception as e:
            if verbose:
                print(f"  Multi-scale: Failed ({str(e)[:30]})")
    
    # 4b: DSL Candidates (DreamCoder + NeSymRes)
    if self.config.use_dsl:
        num_dsl = max(1, int(num_total * self.config.dsl_pct))
        try:
            dsl_candidates = generate_dsl_candidates(
                input_grid, num_dsl, max_depth=2
            )
            candidates_all.extend(dsl_candidates)
            self.stats['candidates_by_tech']['dsl'] = len(dsl_candidates)
            if verbose:
                print(f"  DSL (DreamCoder+NeSymRes): {len(dsl_candidates)}")
        except Exception as e:
            if verbose:
                print(f"  DSL: Failed ({str(e)[:30]})")
    
    # 4c: STaR+TRM Candidates
    if self.config.use_star_trm:
        num_star = max(1, int(num_total * self.config.star_trm_pct))
        try:
            star_candidates = generate_star_trm_candidates(
                input_grid, train_examples, num_star,
                trm_model=self.base_playbook.trm,
                verbose=False
            )
            candidates_all.extend(star_candidates)
            self.stats['candidates_by_tech']['star_trm'] = len(star_candidates)
            if verbose:
                print(f"  STaR+TRM: {len(star_candidates)}")
        except Exception as e:
            if verbose:
                print(f"  STaR+TRM: Failed ({str(e)[:30]})")
    
    # 4d: RL Candidates
    if self.config.use_rl:
        num_rl = max(1, int(num_total * self.config.rl_pct))
        try:
            rl_candidates = generate_rl_candidates(
                input_grid, train_examples, num_rl,
                num_generations=2, verbose=False
            )
            candidates_all.extend(rl_candidates)
            self.stats['candidates_by_tech']['rl'] = len(rl_candidates)
            if verbose:
                print(f"  RL (veRL+PRIME): {len(rl_candidates)}")
        except Exception as e:
            if verbose:
                print(f"  RL: Failed ({str(e)[:30]})")
    
    # 4e: Heuristic Candidates (from base playbook)
    num_heur = max(1, int(num_total * self.config.heuristic_pct))
    try:
        heur_candidates = self.base_playbook.generate_candidates(
            puzzle_data, analysis, y_final, reasoning_history
        )
        candidates_all.extend(heur_candidates[:num_heur])
        self.stats['candidates_by_tech']['heuristic'] = len(heur_candidates[:num_heur])
        if verbose:
            print(f"  Heuristic (TRM+Geometric): {len(heur_candidates[:num_heur])}")
    except Exception as e:
        if verbose:
            print(f"  Heuristic: Failed ({str(e)[:30]})")
    
    # Remove duplicates
    unique_candidates = []
    seen = set()
    for c in candidates_all:
        if c is not None:
            key = (c.shape, tuple(c.flatten()[:100]))  # partial key
            if key not in seen:
                seen.add(key)
                unique_candidates.append(c)
    
    if verbose:
        print(f"  Total unique: {len(unique_candidates)}")
    
    # =====================================================================
    # PHASE 5: Multi-Metric Validation
    # =====================================================================
    
    if verbose:
        print("\n[Phase 5] Validating Candidates...")
    
    if not unique_candidates:
        return {
            'puzzle_id': puzzle_id,
            'output': np.zeros((15, 15), dtype=np.int32).tolist(),
            'confidence': 0.0,
            'status': 'no_candidates',
            'time': time.time() - puzzle_start,
        }
    
    validated = []
    for c in unique_candidates:
        try:
            score = self._validate_with_multiscale(c, train_examples, multiscale_sig)
            validated.append((c, score))
        except:
            pass
    
    if verbose:
        avg_score = np.mean([s for _, s in validated]) if validated else 0
        print(f"  Validated: {len(validated)}")
        print(f"  Avg confidence: {avg_score:.3f}")
    
    # =====================================================================
    # PHASE 6: Ensemble Voting
    # =====================================================================
    
    if verbose:
        print("\n[Phase 6] Ensemble Voting...")
    
    if self.config.use_ensemble and len(validated) > 1:
        candidates_for_ensemble = [c for c, _ in validated[:min(20, len(validated))]]
        solution_grid, ensemble_conf = ensemble_vote(
            candidates_for_ensemble,
            train_examples,
            method=self.config.ensemble_method,
            verbose=False
        )
        confidence = ensemble_conf
        if verbose:
            print(f"  Ensemble method: {self.config.ensemble_method}")
            print(f"  Ensemble confidence: {confidence:.3f}")
    else:
        # Just pick best
        best_candidate, best_score = select_best_candidate(
            [c for c, _ in validated],
            train_examples,
            verbose=False
        )
        solution_grid = best_candidate
        confidence = best_score.overall_confidence
        if verbose:
            print(f"  Selected best candidate (no ensemble)")
            print(f"  Confidence: {confidence:.3f}")
    
    # =====================================================================
    # PHASE 7: Output
    # =====================================================================
    
    total_time = time.time() - puzzle_start
    
    self.stats['total_puzzles'] += 1
    self.stats['total_time'] += total_time
    self.stats['final_confidences'].append(confidence)
    
    result = {
        'puzzle_id': puzzle_id,
        'output': solution_grid.tolist(),
        'confidence': float(confidence),
        'time': float(total_time),
        'num_candidates': len(unique_candidates),
        'num_validated': len(validated),
        'method': 'hybrid_7phase',
        'technologies_used': self._get_technologies_used(),
        'analysis': analysis,
        'multiscale_signature': {
            'symmetries': multiscale_sig['symmetries_global'],
            'complexity': multiscale_sig['average_complexity'],
        },
    }
    
    if verbose:
        print(f"\n[Phase 7] Solution Generated")
        print(f"  Output shape: {solution_grid.shape}")
        print(f"  Final confidence: {confidence:.3f}")
        print(f"  Total time: {total_time:.2f}s")
        print(f"{'='*80}\n")
    
    return result

@staticmethod
def _validate_with_multiscale(
    candidate: np.ndarray,
    train_examples: List[Dict],
    multiscale_sig: Dict
) -> float:
    """Validate candidate with multi-scale features."""
    try:
        from playbook_validation import validate_candidate
        score = validate_candidate(candidate, train_examples, verbose=False)
        return score.overall_confidence
    except:
        return 0.5

def _get_technologies_used(self) -> List[str]:
    """Get list of technologies enabled."""
    techs = []
    if self.config.use_multiscale:
        techs.append('multiscale')
    if self.config.use_dsl:
        techs.append('dsl_dreamcoder')
    if self.config.use_star_trm:
        techs.append('star_trm')
    if self.config.use_rl:
        techs.append('rl_verl_prime')
    if self.config.use_cdc:
        techs.append('cdc')
    return techs

def solve_batch_hybrid(
    self,
    puzzles: List[Dict[str, Any]],
    verbose: bool = None
) -> List[Dict[str, Any]]:
    """Solve multiple puzzles with hybrid solver."""
    verbose = verbose if verbose is not None else self.config.verbose
    
    results = []
    for i, puzzle in enumerate(puzzles):
        if verbose:
            print(f"\n[{i+1}/{len(puzzles)}] {puzzle.get('puzzle_id', f'puzzle_{i}')}")
        
        result = self.solve_7_phase_hybrid(puzzle, verbose=verbose and i == 0)
        results.append(result)
    
    return results

def print_stats(self):
    """Print solver statistics."""
    print(f"\n{'='*60}")
    print("Hybrid Solver Statistics")
    print(f"{'='*60}")
    print(f"  Puzzles solved: {self.stats['total_puzzles']}")
    print(f"  Total time: {self.stats['total_time']:.2f}s")
    
    if self.stats['total_puzzles'] > 0:
        avg_time = self.stats['total_time'] / self.stats['total_puzzles']
        print(f"  Avg time per puzzle: {avg_time:.2f}s")
        
        if self.stats['final_confidences']:
            avg_conf = np.mean(self.stats['final_confidences'])
            print(f"  Avg confidence: {avg_conf:.3f}")
    
    if self.stats['candidates_by_tech']:
        print(f"  Candidates by technology:")
        for tech, count in self.stats['candidates_by_tech'].items():
            print(f"    {tech}: {count}")
    
    print(f"{'='*60}\n")
```

# ==============================================================================

# CONVENIENCE FUNCTION

# ==============================================================================

def solve_arc_hybrid(
puzzle_data: Dict[str, Any],
hybrid_config: Optional[HybridConfig] = None,
verbose: bool = True
) -> Dict[str, Any]:
“””
Solve ARC puzzle using full hybrid approach.

```
Easy entry point for using hybrid solver.

Usage:
    puzzle = load_arc_puzzle('puzzle_001.json')
    solution = solve_arc_hybrid(puzzle, verbose=True)
    print(f"Solution confidence: {solution['confidence']:.2%}")

Returns:
    Solution dict with output, confidence, metadata
"""

if hybrid_config is None:
    hybrid_config = HybridConfig(verbose=verbose)

solver = HybridARCSolver(hybrid_config)
return solver.solve_7_phase_hybrid(puzzle_data, verbose=verbose)
```

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: Complete Hybrid 7-Phase Solver”)
print(”=”*80)

```
# Create test puzzle
puzzle = {
    'puzzle_id': 'hybrid_demo',
    'train': [
        {
            'input': [[0, 1, 1], [0, 1, 1], [0, 0, 0]],
            'output': [[1, 1, 0], [1, 1, 0], [0, 0, 0]],
        }
    ],
    'test': [
        {'input': [[0, 2, 2], [0, 2, 2], [0, 0, 0]]}
    ]
}

print("\nTest puzzle created")

# Configure hybrid solver
config = HybridConfig()
config.verbose = True
config.use_multiscale = True
config.use_dsl = True
config.use_star_trm = False  # Skip for demo
config.use_rl = False  # Skip for demo
config.use_cdc = False  # Skip for demo
config.base_config.num_candidates = 30

print("Hybrid solver configured")

# Solve
print("\n" + "="*80)
solver = HybridARCSolver(config)
solution = solver.solve_7_phase_hybrid(puzzle, verbose=True)

# Print results
print(f"\nSolution confidence: {solution['confidence']:.3f}")
print(f"Time: {solution['time']:.2f}s")
print(f"Technologies used: {', '.join(solution.get('technologies_used', []))}")

solver.print_stats()

print("✅ Hybrid solver ready!")

# Technologies to enable
use_multiscale: bool = True
use_dsl: bool = True
use_star_trm: bool = True
use_rl: bool = True
use_cdc: bool = True

# Candidate allocation (% of num_candidates)
multiscale_pct: float = 0.25
dsl_pct: float = 0.30
star_trm_pct: float = 0.20
rl_pct: float = 0.15
heuristic_pct: float = 0.10

# Ensemble voting
use_ensemble: bool = True
ensemble_method: str = 'majority'  # 'majority', 'weighted', 'highest_score'

# Verbose
verbose: bool = True

def __post_init__(self):
    if self.base_config is None:
        self.base_config = PlaybookConfig()
```

# ==============================================================================

# HYBRID SOLVER

# ==