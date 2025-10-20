# ============================================================================

# STEP 4: Validation & Scoring Module

# playbook_validation.py

# 

# Purpose: Score and validate candidate solutions against training examples

# Implements pattern consistency checking and confidence estimation

# ============================================================================

import numpy as np
from typing import List, Dict, Any, Tuple, Optional
from dataclasses import dataclass
import json

# ==============================================================================

# SOLUTION SCORE COMPONENTS

# ==============================================================================

@dataclass
class ValidationScore:
“”“Detailed validation score breakdown.”””
pattern_consistency: float  # How well candidate matches training patterns
size_consistency: float     # Output size consistency
color_consistency: float    # Color usage consistency
structure_consistency: float # Structural features consistency
overall_confidence: float   # Weighted average
details: Dict[str, Any] = None  # Diagnostic info

# ==============================================================================

# PATTERN CONSISTENCY CHECKING

# ==============================================================================

class PatternValidator:
“”“Validate candidate outputs against training patterns.”””

```
@staticmethod
def compute_signature_similarity(sig1: Dict, sig2: Dict) -> float:
    """
    Compare two structural signatures.
    
    From playbook_features.py: build_structural_signature()
    
    Returns: [0, 1] where 1 = identical
    """
    score = 0.0
    weight_sum = 0.0
    
    # 1. Palette overlap
    palette1 = set([c for c, _ in sig1.get('palette', [])])
    palette2 = set([c for c, _ in sig2.get('palette', [])])
    if palette1 or palette2:
        overlap = len(palette1 & palette2) / max(1, len(palette1 | palette2))
        score += 0.35 * overlap
        weight_sum += 0.35
    
    # 2. Component count by color
    comps1 = sig1.get('components_by_color', {})
    comps2 = sig2.get('components_by_color', {})
    if comps1 and comps2:
        matching_colors = len(set(comps1.keys()) & set(comps2.keys()))
        color_match_score = matching_colors / max(1, len(set(comps1.keys()) | set(comps2.keys())))
        score += 0.25 * color_match_score
        weight_sum += 0.25
    
    # 3. Compactness of largest component
    comp1 = sig1.get('largest_comp_compactness', 0.0)
    comp2 = sig2.get('largest_comp_compactness', 0.0)
    if max(comp1, comp2) > 0:
        compactness_score = 1.0 - abs(comp1 - comp2)
        score += 0.2 * compactness_score
        weight_sum += 0.2
    
    # 4. Symmetry similarity
    sym1 = sig1.get('symmetry', {})
    sym2 = sig2.get('symmetry', {})
    if sym1 and sym2:
        sym_diff = sum(
            abs(sym1.get(k, 0) - sym2.get(k, 0))
            for k in ['vertical', 'horizontal', 'rot90', 'rot180']
        ) / 4.0
        sym_score = 1.0 - min(1.0, sym_diff)
        score += 0.2 * sym_score
        weight_sum += 0.2
    
    return score / weight_sum if weight_sum > 0 else 0.5

@staticmethod
def check_transformation_consistency(
    input_grid: np.ndarray,
    output_candidate: np.ndarray,
    train_input_output_pairs: List[Tuple[np.ndarray, np.ndarray]]
) -> float:
    """
    Check if the transformation applied is consistent with training examples.
    
    E.g., if all training examples show: input → (rotated), 
    then candidate should also be rotated.
    
    Returns: [0, 1] confidence
    """
    if len(train_input_output_pairs) == 0:
        return 0.5  # No training data to check
    
    # Analyze training transformations
    h_in, w_in = input_grid.shape
    h_out, w_out = output_candidate.shape
    
    scores = []
    for train_in, train_out in train_input_output_pairs:
        h_train_in, w_train_in = train_in.shape
        h_train_out, w_train_out = train_out.shape
        
        # Check if size relationship is similar
        size_ratio_candidate = (h_out * w_out) / (h_in * w_in)
        size_ratio_train = (h_train_out * w_train_out) / (h_train_in * w_train_in)
        
        size_consistency = 1.0 - min(1.0, abs(size_ratio_candidate - size_ratio_train) / max(size_ratio_train, 1e-5))
        scores.append(size_consistency)
    
    return float(np.mean(scores)) if scores else 0.5

@staticmethod
def check_color_validity(
    candidate: np.ndarray,
    train_examples: List[Dict]
) -> float:
    """
    Check if candidate uses only valid colors seen in training.
    
    Returns: [0, 1] where 1 = all colors valid
    """
    candidate_colors = set(np.unique(candidate).tolist())
    
    valid_colors = set()
    for ex in train_examples:
        valid_colors.update(np.unique(np.array(ex['output'])).tolist())
    
    if not valid_colors:
        return 0.5  # No training outputs to check
    
    invalid_count = len(candidate_colors - valid_colors)
    total_candidate_colors = len(candidate_colors)
    
    # All colors used must be valid
    validity = 1.0 - (invalid_count / max(total_candidate_colors, 1))
    return float(max(0, validity))
```

# ==============================================================================

# SIZE & STRUCTURE CONSISTENCY

# ==============================================================================

class SizeValidator:
“”“Validate output size consistency.”””

```
@staticmethod
def estimate_output_size(
    train_input_output_pairs: List[Tuple[np.ndarray, np.ndarray]]
) -> Tuple[float, float]:
    """
    Estimate typical output size from training examples.
    
    Returns: (avg_height, avg_width)
    """
    if not train_input_output_pairs:
        return (15.0, 15.0)
    
    heights = [out.shape[0] for _, out in train_input_output_pairs]
    widths = [out.shape[1] for _, out in train_input_output_pairs]
    
    return (float(np.mean(heights)), float(np.mean(widths)))

@staticmethod
def check_size_plausibility(
    candidate: np.ndarray,
    train_input_output_pairs: List[Tuple[np.ndarray, np.ndarray]]
) -> float:
    """
    Check if candidate size is plausible given training examples.
    
    Returns: [0, 1] confidence
    """
    avg_h, avg_w = SizeValidator.estimate_output_size(train_input_output_pairs)
    
    cand_h, cand_w = candidate.shape
    
    # Size within reasonable range: ±50% of average
    h_valid = abs(cand_h - avg_h) < (avg_h * 0.5)
    w_valid = abs(cand_w - avg_w) < (avg_w * 0.5)
    
    if h_valid and w_valid:
        return 1.0
    elif h_valid or w_valid:
        return 0.5
    else:
        return 0.1  # Very unlikely
```

# ==============================================================================

# FULL VALIDATION PIPELINE

# ==============================================================================

def validate_candidate(
candidate: np.ndarray,
train_examples: List[Dict],
input_signature: Optional[Dict] = None,
verbose: bool = False
) -> ValidationScore:
“””
Comprehensive validation of candidate solution.

```
Args:
    candidate: Candidate output grid
    train_examples: Training examples with 'input' and 'output'
    input_signature: Optional input structural signature
    verbose: Print details

Returns:
    ValidationScore object
"""

details = {}

# =========================================================================
# 1. PATTERN CONSISTENCY
# =========================================================================

pattern_scores = []

for ex in train_examples:
    train_out = np.array(ex['output'])
    try:
        from playbook_features import build_structural_signature
        sig_candidate = build_structural_signature(candidate)
        sig_train_out = build_structural_signature(train_out)
        pscore = PatternValidator.compute_signature_similarity(sig_candidate, sig_train_out)
        pattern_scores.append(pscore)
    except:
        # Fallback: simple color overlap
        candidate_colors = set(np.unique(candidate).tolist())
        train_colors = set(np.unique(train_out).tolist())
        overlap = len(candidate_colors & train_colors) / max(len(candidate_colors | train_colors), 1)
        pattern_scores.append(overlap)

pattern_consistency = float(np.mean(pattern_scores)) if pattern_scores else 0.5
details['pattern_scores'] = pattern_scores

# =========================================================================
# 2. SIZE CONSISTENCY
# =========================================================================

train_pairs = [
    (np.array(ex['input']), np.array(ex['output']))
    for ex in train_examples
]

size_consistency = SizeValidator.check_size_plausibility(candidate, train_pairs)
details['size_plausibility'] = size_consistency

# =========================================================================
# 3. COLOR CONSISTENCY
# =========================================================================

color_consistency = PatternValidator.check_color_validity(candidate, train_examples)
details['color_validity'] = color_consistency

# =========================================================================
# 4. TRANSFORMATION CONSISTENCY
# =========================================================================

if train_examples:
    input_grid = np.array(train_examples[0]['input'])  # Use first as reference
    trans_consistency = PatternValidator.check_transformation_consistency(
        input_grid, candidate, train_pairs
    )
else:
    trans_consistency = 0.5

details['transformation_consistency'] = trans_consistency

# =========================================================================
# COMPUTE OVERALL SCORE
# =========================================================================

# Weighted average
overall = (
    0.35 * pattern_consistency +
    0.25 * size_consistency +
    0.25 * color_consistency +
    0.15 * trans_consistency
)

if verbose:
    print(f"\n  Pattern consistency: {pattern_consistency:.3f}")
    print(f"  Size consistency: {size_consistency:.3f}")
    print(f"  Color consistency: {color_consistency:.3f}")
    print(f"  Transformation consistency: {trans_consistency:.3f}")
    print(f"  → Overall: {overall:.3f}")

return ValidationScore(
    pattern_consistency=float(pattern_consistency),
    size_consistency=float(size_consistency),
    color_consistency=float(color_consistency),
    structure_consistency=float(trans_consistency),
    overall_confidence=float(overall),
    details=details
)
```

# ==============================================================================

# CANDIDATE SELECTION

# ==============================================================================

def select_best_candidate(
candidates: List[np.ndarray],
train_examples: List[Dict],
verbose: bool = False
) -> Tuple[np.ndarray, ValidationScore]:
“””
Rank candidates and return the best one.

```
Args:
    candidates: List of candidate grids
    train_examples: Training examples
    verbose: Print ranking

Returns:
    (best_candidate, best_score)
"""

if not candidates:
    # Return empty grid
    return np.zeros((15, 15), dtype=np.int32), ValidationScore(0, 0, 0, 0, 0)

if verbose:
    print(f"\nValidating {len(candidates)} candidates...")

scores_list = []

for i, candidate in enumerate(candidates):
    score = validate_candidate(candidate, train_examples, verbose=False)
    scores_list.append((i, candidate, score))
    
    if verbose:
        print(f"  Candidate {i}: confidence={score.overall_confidence:.3f}")

# Sort by overall confidence
scores_list.sort(key=lambda x: x[2].overall_confidence, reverse=True)

best_idx, best_candidate, best_score = scores_list[0]

if verbose:
    print(f"\n✓ Best candidate: #{best_idx} with confidence={best_score.overall_confidence:.3f}")

return best_candidate, best_score
```

# ==============================================================================

# ENSEMBLE VOTING

# ==============================================================================

def ensemble_vote(
candidates: List[np.ndarray],
train_examples: List[Dict],
method: str = ‘majority’,
verbose: bool = False
) -> Tuple[np.ndarray, float]:
“””
Use ensemble voting to select from multiple candidates.

```
Methods:
- 'majority': Pixel-wise majority vote
- 'highest_score': Best validation score
- 'weighted': Weighted by validation scores

Args:
    candidates: List of candidate grids
    train_examples: Training examples
    method: Voting method
    verbose: Print details

Returns:
    (ensemble_result, confidence)
"""

if not candidates:
    return np.zeros((15, 15), dtype=np.int32), 0.0

if method == 'highest_score':
    return select_best_candidate(candidates, train_examples, verbose=verbose)

elif method == 'majority':
    # Pixel-wise majority voting
    if len(candidates) == 1:
        return candidates[0], 1.0
    
    # Pad to same size
    max_h = max(c.shape[0] for c in candidates)
    max_w = max(c.shape[1] for c in candidates)
    
    padded = []
    for c in candidates:
        pad_h = max_h - c.shape[0]
        pad_w = max_w - c.shape[1]
        padded_c = np.pad(c, ((0, pad_h), (0, pad_w)), mode='constant', constant_values=0)
        padded.append(padded_c)
    
    # Stack and compute majority
    stacked = np.stack(padded, axis=0)  # (n_candidates, h, w)
    majority_vote = np.mode(stacked, axis=0)[0]  # Most common value at each pixel
    
    # Confidence: how many agreed
    max_votes = np.max(np.bincount(stacked.reshape(-1), minlength=10))
    confidence = max_votes / len(candidates)
    
    if verbose:
        print(f"Majority vote: {len(candidates)} candidates, confidence={confidence:.3f}")
    
    return majority_vote.astype(np.int32), float(confidence)

elif method == 'weighted':
    # Weight each candidate by its validation score
    scores_list = []
    for c in candidates:
        score = validate_candidate(c, train_examples, verbose=False)
        scores_list.append((c, score.overall_confidence))
    
    # Normalize weights
    confidences = np.array([s[1] for s in scores_list])
    weights = confidences / (np.sum(confidences) + 1e-6)
    
    # Weighted average (for continuous values, or mode for discrete)
    # Use mode since we need discrete color values
    padded = []
    candidate_list = [s[0] for s in scores_list]
    
    max_h = max(c.shape[0] for c in candidate_list)
    max_w = max(c.shape[1] for c in candidate_list)
    
    for c in candidate_list:
        pad_h = max_h - c.shape[0]
        pad_w = max_w - c.shape[1]
        padded_c = np.pad(c, ((0, pad_h), (0, pad_w)), mode='constant', constant_values=0)
        padded.append(padded_c)
    
    stacked = np.stack(padded, axis=0)
    weighted_vote = np.mode(stacked, axis=0)[0]
    avg_confidence = float(np.mean(confidences))
    
    if verbose:
        print(f"Weighted vote: avg confidence={avg_confidence:.3f}")
    
    return weighted_vote.astype(np.int32), avg_confidence

else:
    raise ValueError(f"Unknown voting method: {method}")
```

# ==============================================================================

# BATCH VALIDATION

# ==============================================================================

def validate_batch(
candidates_list: List[List[np.ndarray]],
train_examples_list: List[List[Dict]]
) -> List[Tuple[np.ndarray, ValidationScore]]:
“””
Validate candidates for multiple puzzles.

```
Args:
    candidates_list: List of [candidates] for each puzzle
    train_examples_list: List of [train_examples] for each puzzle

Returns:
    List of (best_candidate, score) for each puzzle
"""
results = []

for candidates, train_examples in zip(candidates_list, train_examples_list):
    best, score = select_best_candidate(candidates, train_examples, verbose=False)
    results.append((best, score))

return results
```

# ==============================================================================

# ANALYSIS & REPORTING

# ==============================================================================

def analyze_validation_results(
scores: List[ValidationScore],
verbose: bool = True
) -> Dict[str, Any]:
“””
Analyze validation scores across multiple solutions.
“””
if not scores:
return {}

```
overall_confidences = [s.overall_confidence for s in scores]
pattern_scores = [s.pattern_consistency for s in scores]
size_scores = [s.size_consistency for s in scores]
color_scores = [s.color_consistency for s in scores]

summary = {
    'num_solutions': len(scores),
    'avg_overall_confidence': float(np.mean(overall_confidences)),
    'std_overall_confidence': float(np.std(overall_confidences)),
    'min_overall_confidence': float(np.min(overall_confidences)),
    'max_overall_confidence': float(np.max(overall_confidences)),
    'avg_pattern_score': float(np.mean(pattern_scores)),
    'avg_size_score': float(np.mean(size_scores)),
    'avg_color_score': float(np.mean(color_scores)),
}

if verbose:
    print("\n" + "="*60)
    print("Validation Summary")
    print("="*60)
    print(f"  Solutions: {summary['num_solutions']}")
    print(f"  Avg confidence: {summary['avg_overall_confidence']:.3f} ± {summary['std_overall_confidence']:.3f}")
    print(f"  Range: [{summary['min_overall_confidence']:.3f}, {summary['max_overall_confidence']:.3f}]")
    print(f"  Avg pattern score: {summary['avg_pattern_score']:.3f}")
    print(f"  Avg size score: {summary['avg_size_score']:.3f}")
    print(f"  Avg color score: {summary['avg_color_score']:.3f}")
    print("="*60)

return summary
```

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: Validation & Scoring”)
print(”=”*80)

```
# Create dummy training examples
train_ex = [
    {
        'input': np.array([[0, 1, 1], [0, 1, 1], [0, 0, 0]], dtype=np.int32).tolist(),
        'output': np.array([[1, 1, 0], [1, 1, 0], [0, 0, 0]], dtype=np.int32).tolist(),
    },
    {
        'input': np.array([[0, 2, 2], [0, 2, 2], [0, 0, 0]], dtype=np.int32).tolist(),
        'output': np.array([[2, 2, 0], [2, 2, 0], [0, 0, 0]], dtype=np.int32).tolist(),
    }
]

# Create candidate (good match: horizontally flipped)
candidate_good = np.array([[1, 1, 0], [1, 1, 0], [0, 0, 0]], dtype=np.int32)

# Create candidate (poor match: wrong colors)
candidate_bad = np.array([[5, 5, 5], [5, 5, 5], [5, 5, 5]], dtype=np.int32)

print("\nTraining examples: 3x3 grids with horizontal flip transformation")

print("\n--- Testing good candidate (matches training pattern) ---")
score_good = validate_candidate(candidate_good, train_ex, verbose=True)

print("\n--- Testing bad candidate (wrong colors) ---")
score_bad = validate_candidate(candidate_bad, train_ex, verbose=True)

print("\n--- Selecting best from batch ---")
candidates = [candidate_good, candidate_bad, candidate_good]
best, best_score = select_best_candidate(candidates, train_ex, verbose=True)

print("\n--- Ensemble voting ---")
ensemble_result, ens_conf = ensemble_vote(candidates, train_ex, method='majority', verbose=True)
print(f"Ensemble result shape: {ensemble_result.shape}")

print("\n✅ Validation module ready!")
```