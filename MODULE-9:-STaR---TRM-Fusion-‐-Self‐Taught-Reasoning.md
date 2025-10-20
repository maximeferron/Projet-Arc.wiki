# ============================================================================

# MODULE 9: STaR + TRM Fusion - Self-Taught Reasoning

# playbook_star_trm_fusion.py

# 

# Purpose: Combine STaR (Self-Taught Reasoning) avec TRM pour:

# - Générer programs DSL candidates

# - Auto-valider programs

# - Raffiner via TRM reasoning

# - Boucles itératives d’amélioration

# ============================================================================

import numpy as np
from typing import List, Tuple, Dict, Any, Optional
import time

try:
from playbook_dsl_generation import DSLGenerator, DSLProgram
from playbook_validation import validate_candidate, ValidationScore
except ImportError:
print(“Warning: Some modules not found. Running in demo mode.”)

# ==============================================================================

# PROGRAM VALIDATOR

# ==============================================================================

class ProgramValidator:
“”“Valide et score DSL programs.”””

```
@staticmethod
def validate_program_output(
    program_output: np.ndarray,
    train_examples: List[Dict[str, Any]]
) -> float:
    """
    Valide si output du program est consistent avec examples.
    
    Args:
        program_output: Grille générée par program
        train_examples: Training examples pour validation
    
    Returns:
        Score [0-1] de validité
    """
    if program_output is None or program_output.size == 0:
        return 0.0
    
    # Check size consistency
    output_sizes = [np.array(ex['output']).shape for ex in train_examples]
    if output_sizes:
        avg_h, avg_w = np.mean([s[0] for s in output_sizes]), \
                       np.mean([s[1] for s in output_sizes])
        
        h, w = program_output.shape
        size_match = 1.0 - abs(h - avg_h) / max(avg_h, 1)
        size_match += 1.0 - abs(w - avg_w) / max(avg_w, 1)
        size_match /= 2.0
    else:
        size_match = 0.5
    
    # Check color validity
    valid_colors = set()
    for ex in train_examples:
        valid_colors.update(np.unique(np.array(ex['output'])).tolist())
    
    if valid_colors:
        used_colors = set(np.unique(program_output).tolist())
        color_validity = len(used_colors & valid_colors) / max(len(used_colors), 1)
    else:
        color_validity = 0.5
    
    # Check pattern consistency
    try:
        validation = validate_candidate(program_output, train_examples, verbose=False)
        pattern_score = validation.overall_confidence
    except:
        pattern_score = 0.5
    
    # Weighted average
    score = 0.4 * size_match + 0.3 * color_validity + 0.3 * pattern_score
    return float(score)

@staticmethod
def compare_to_example(
    program_output: np.ndarray,
    example_output: np.ndarray
) -> float:
    """
    Compare program output avec example (oracle).
    
    Utilisé en training (si output known).
    
    Returns: Pixel-wise accuracy
    """
    if program_output.shape != example_output.shape:
        return 0.0
    
    match = np.sum(program_output == example_output)
    total = program_output.size
    return float(match / total)
```

# ==============================================================================

# SELF-TAUGHT REASONING (STaR)

# ==============================================================================

class StarReasoner:
“”“STaR: Self-Taught Reasoning pour DSL programs.”””

```
def __init__(self, dsl_generator: Optional[DSLGenerator] = None):
    """
    Initialize STaR reasoner.
    
    Args:
        dsl_generator: DSL generator (or None for demo)
    """
    self.dsl_generator = dsl_generator or DSLGenerator(max_depth=2)
    self.validator = ProgramValidator()
    self.program_history = []

def generate_and_validate(
    self,
    input_grid: np.ndarray,
    train_examples: List[Dict[str, Any]],
    num_candidates: int = 50,
    num_rounds: int = 3
) -> List[Tuple[np.ndarray, float, str]]:
    """
    STaR: Génère programs, valide, filtre les bons.
    
    Returns:
        List de (output_grid, score, program_name)
    """
    
    validated_programs = []
    
    for round_idx in range(num_rounds):
        # GENERATE: Créer candidates
        programs = self.dsl_generator.generate_composed_programs(num_candidates)
        
        # VALIDATE: Exécuter et valider
        round_results = []
        for prog in programs:
            try:
                output = prog.execute(input_grid)
                if output is not None:
                    score = self.validator.validate_program_output(output, train_examples)
                    if score > 0.1:  # Filter bad outputs
                        round_results.append((output, score, prog.name))
                        self.program_history.append({
                            'round': round_idx,
                            'program': prog.name,
                            'score': score,
                            'output_shape': output.shape
                        })
            except:
                continue
        
        # FILTER: Keep top performers
        round_results.sort(key=lambda x: x[1], reverse=True)
        validated_programs.extend(round_results[:10])
    
    # Remove duplicates (based on output shape/content)
    unique = []
    seen = set()
    for output, score, name in validated_programs:
        key = (output.shape, tuple(output.flatten()))
        if key not in seen:
            seen.add(key)
            unique.append((output, score, name))
    
    return unique
```

# ==============================================================================

# TRM REFINEMENT

# ==============================================================================

class TRMRefinement:
“”“Raffine programs via TRM reasoning.”””

```
def __init__(self, trm_model=None):
    """
    Initialize TRM refinement.
    
    Args:
        trm_model: TRMInference instance (or None for demo)
    """
    self.trm = trm_model

def refine_program_outputs(
    self,
    program_outputs: List[np.ndarray],
    input_grid: np.ndarray,
    num_refinement_steps: int = 3
) -> List[np.ndarray]:
    """
    Raffine outputs via TRM H/L cycles.
    
    Pour chaque output:
    1. Encode as embedding
    2. Run TRM reasoning (local refinement)
    3. Decode back to grid
    
    Returns:
        Refined outputs
    """
    
    if not self.trm:
        # Demo: return as-is
        return program_outputs
    
    refined = []
    
    for output in program_outputs:
        try:
            # Encode
            y = self.trm.initial_output_embedding(output)
            z = self.trm.initial_latent_state(output)
            x = self.trm.embed_puzzle(input_grid)
            
            # Refine via L-cycles
            for step in range(num_refinement_steps):
                y, z = self.trm.reasoning_step(x, y, z)
            
            # Decode
            refined_output = self.trm.decode_output(y)
            refined.append(refined_output)
        
        except:
            # If fails, keep original
            refined.append(output)
    
    return refined
```

# ==============================================================================

# STAR + TRM PIPELINE

# ==============================================================================

class StarTrmPipeline:
“”“Combined STaR + TRM pipeline.”””

```
def __init__(
    self,
    dsl_generator: Optional[DSLGenerator] = None,
    trm_model=None
):
    """Initialize pipeline."""
    self.star = StarReasoner(dsl_generator)
    self.trm_refiner = TRMRefinement(trm_model)

def solve_with_star_trm(
    self,
    input_grid: np.ndarray,
    train_examples: List[Dict[str, Any]],
    num_star_rounds: int = 3,
    num_trm_steps: int = 3,
    num_candidates: int = 50
) -> Dict[str, Any]:
    """
    Full STaR + TRM pipeline.
    
    1. STaR: Generate programs
    2. STaR: Validate with consistency checks
    3. TRM: Refine top outputs
    4. Final: Rank and return best
    
    Returns:
        Dict avec top outputs et scores
    """
    
    start_time = time.time()
    
    # PHASE 1: STaR Generate & Validate
    print("[STaR Phase] Generating and validating DSL programs...")
    star_outputs = self.star.generate_and_validate(
        input_grid,
        train_examples,
        num_candidates=num_candidates,
        num_rounds=num_star_rounds
    )
    
    if not star_outputs:
        return {
            'status': 'failed',
            'message': 'No valid programs generated',
            'time': time.time() - start_time
        }
    
    # Extract top candidates
    top_outputs = [out for out, _, _ in star_outputs[:10]]
    
    # PHASE 2: TRM Refinement
    if self.trm_refiner.trm:
        print("[TRM Phase] Refining via TRM reasoning...")
        refined_outputs = self.trm_refiner.refine_program_outputs(
            top_outputs,
            input_grid,
            num_refinement_steps=num_trm_steps
        )
    else:
        refined_outputs = top_outputs
    
    # PHASE 3: Final ranking
    final_scores = []
    for output in refined_outputs:
        score = self.star.validator.validate_program_output(output, train_examples)
        final_scores.append((output, score))
    
    final_scores.sort(key=lambda x: x[1], reverse=True)
    
    # Collect results
    results = {
        'status': 'success',
        'num_star_programs': len(star_outputs),
        'top_outputs': [out for out, _ in final_scores[:5]],
        'top_scores': [score for _, score in final_scores[:5]],
        'best_output': final_scores[0][0] if final_scores else None,
        'best_score': final_scores[0][1] if final_scores else 0.0,
        'program_history': self.star.program_history,
        'time': time.time() - start_time,
    }
    
    return results
```

# ==============================================================================

# INTEGRATION WITH PLAYBOOK

# ==============================================================================

def generate_star_trm_candidates(
input_grid: np.ndarray,
train_examples: List[Dict[str, Any]],
num_candidates: int = 50,
trm_model=None,
verbose: bool = False
) -> List[np.ndarray]:
“””
Génère candidates via STaR + TRM pipeline.

```
Utilisé dans playbook_solve.py Phase 3 (Generate Candidates).

Returns:
    List de candidate grids
"""

if verbose:
    print("  [STaR+TRM] Generating self-taught reasoning candidates...")

# Create generators
dsl_gen = DSLGenerator(max_depth=2)
pipeline = StarTrmPipeline(dsl_gen, trm_model)

# Run pipeline
results = pipeline.solve_with_star_trm(
    input_grid,
    train_examples,
    num_star_rounds=2,
    num_trm_steps=2,
    num_candidates=num_candidates
)

if results['status'] == 'success':
    if verbose:
        print(f"    Generated {len(results['top_outputs'])} candidates")
        print(f"    Best score: {results['best_score']:.3f}")
    
    return results['top_outputs']
else:
    if verbose:
        print(f"    Failed: {results['message']}")
    return []
```

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: STaR + TRM Fusion”)
print(”=”*80)

```
# Create test data
input_grid = np.array([
    [0, 1, 1],
    [0, 1, 1],
    [0, 0, 0],
], dtype=np.int32)

output_grid = np.array([
    [1, 1, 0],
    [1, 1, 0],
    [0, 0, 0],
], dtype=np.int32)

train_examples = [
    {'input': input_grid.tolist(), 'output': output_grid.tolist()}
]

print("\nTest Input:")
print(input_grid)
print("\nExpected Output:")
print(output_grid)

# Test STaR
print("\n[STaR Reasoner]")
dsl_gen = DSLGenerator(max_depth=2)
star = StarReasoner(dsl_gen)

star_outputs = star.generate_and_validate(
    input_grid,
    train_examples,
    num_candidates=20,
    num_rounds=2
)

print(f"  Generated {len(star_outputs)} valid programs")
if star_outputs:
    best_out, best_score, best_name = star_outputs[0]
    print(f"  Best program: {best_name}")
    print(f"  Score: {best_score:.3f}")
    print(f"  Output shape: {best_out.shape}")

# Test full pipeline (without TRM)
print("\n[STaR + TRM Pipeline (demo mode)]")
pipeline = StarTrmPipeline(dsl_gen, trm_model=None)

results = pipeline.solve_with_star_trm(
    input_grid,
    train_examples,
    num_star_rounds=2,
    num_candidates=20
)

print(f"  Status: {results['status']}")
print(f"  Num programs generated: {results['num_star_programs']}")
print(f"  Best score: {results['best_score']:.3f}")
print(f"  Time: {results['time']:.2f}s")

print("\n✅ STaR + TRM module ready!")
```