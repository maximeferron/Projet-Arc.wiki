# ============================================================================

# STEP 3: Transformation Primitives Module

# playbook_transformations.py

# 

# Purpose: Geometric and morphological transformations for ARC puzzles

# Combines TRM embeddings with heuristic-based transformations

# ============================================================================

import numpy as np
import torch
from typing import List, Tuple, Dict, Any, Optional, Callable
from collections import defaultdict
from scipy.ndimage import label, binary_fill_holes
import itertools

# ==============================================================================

# BASIC GEOMETRIC TRANSFORMATIONS

# ==============================================================================

class GeometricTransforms:
“”“Collection of basic geometric transformations.”””

```
@staticmethod
def rotate(grid: np.ndarray, k: int = 1) -> np.ndarray:
    """
    Rotate grid 90 degrees k times.
    
    Args:
        k: Number of 90° rotations (0-3)
    
    Returns:
        Rotated grid
    """
    k = k % 4
    return np.rot90(grid, k=k)

@staticmethod
def flip_horizontal(grid: np.ndarray) -> np.ndarray:
    """Flip left-right (mirror)."""
    return np.fliplr(grid)

@staticmethod
def flip_vertical(grid: np.ndarray) -> np.ndarray:
    """Flip up-down."""
    return np.flipud(grid)

@staticmethod
def transpose(grid: np.ndarray) -> np.ndarray:
    """Transpose (swap rows/columns)."""
    return np.transpose(grid)

@staticmethod
def shift(grid: np.ndarray, shift_r: int = 0, shift_c: int = 0, fill: int = 0) -> np.ndarray:
    """
    Shift grid by offset, fill empty with value.
    """
    result = np.full_like(grid, fill)
    h, w = grid.shape
    
    # Source rectangle in original grid
    src_r_start = max(0, -shift_r)
    src_r_end = min(h, h - shift_r)
    src_c_start = max(0, -shift_c)
    src_c_end = min(w, w - shift_c)
    
    # Destination rectangle in result grid
    dst_r_start = max(0, shift_r)
    dst_r_end = min(h, h + shift_r)
    dst_c_start = max(0, shift_c)
    dst_c_end = min(w, w + shift_c)
    
    result[dst_r_start:dst_r_end, dst_c_start:dst_c_end] = \
        grid[src_r_start:src_r_end, src_c_start:src_c_end]
    
    return result

@staticmethod
def crop(grid: np.ndarray, bbox: Tuple[int, int, int, int]) -> np.ndarray:
    """
    Crop to bounding box (rmin, rmax, cmin, cmax).
    """
    rmin, rmax, cmin, cmax = bbox
    return grid[rmin:rmax+1, cmin:cmax+1]

@staticmethod
def pad(grid: np.ndarray, target_shape: Tuple[int, int], fill: int = 0) -> np.ndarray:
    """
    Pad grid to target shape (centered or top-left).
    """
    h, w = grid.shape
    th, tw = target_shape
    
    result = np.full(target_shape, fill, dtype=grid.dtype)
    
    # Center it
    offset_r = (th - h) // 2
    offset_c = (tw - w) // 2
    
    r_start = max(0, offset_r)
    r_end = min(th, offset_r + h)
    c_start = max(0, offset_c)
    c_end = min(tw, offset_c + w)
    
    src_r_start = max(0, -offset_r)
    src_c_start = max(0, -offset_c)
    
    result[r_start:r_end, c_start:c_end] = \
        grid[src_r_start:src_r_start+r_end-r_start, 
             src_c_start:src_c_start+c_end-c_start]
    
    return result
```

# ==============================================================================

# COLOR OPERATIONS

# ==============================================================================

class ColorTransforms:
“”“Color mapping and manipulation.”””

```
@staticmethod
def remap_colors(grid: np.ndarray, mapping: Dict[int, int]) -> np.ndarray:
    """
    Remap colors using dictionary.
    
    Args:
        mapping: {old_color: new_color, ...}
    """
    result = grid.copy()
    for old_c, new_c in mapping.items():
        result[grid == old_c] = new_c
    return result

@staticmethod
def invert_colors(grid: np.ndarray, bg: int = 0, fg_colors: Optional[List[int]] = None) -> np.ndarray:
    """
    Swap background and foreground colors.
    """
    if fg_colors is None:
        fg_colors = [c for c in np.unique(grid) if c != bg]
    
    result = grid.copy()
    result[grid == bg] = -1  # Temp marker
    for fg in fg_colors:
        result[grid == fg] = bg
    result[result == -1] = fg_colors[0] if fg_colors else bg
    return result

@staticmethod
def extract_color(grid: np.ndarray, color: int) -> np.ndarray:
    """
    Extract mask of specific color (1 where color, 0 elsewhere).
    """
    return (grid == color).astype(np.int32)

@staticmethod
def count_colors(grid: np.ndarray) -> Dict[int, int]:
    """Count occurrences of each color."""
    unique, counts = np.unique(grid, return_counts=True)
    return dict(zip(unique, counts))
```

# ==============================================================================

# MORPHOLOGICAL OPERATIONS

# ==============================================================================

class MorphologicalOps:
“”“Morphological operations: fill, dilate, erode, etc.”””

```
@staticmethod
def fill_gaps(grid: np.ndarray, color: int, bg: int = 0) -> np.ndarray:
    """
    Fill holes in regions of given color.
    """
    mask = (grid == color)
    filled = binary_fill_holes(mask).astype(np.int32)
    
    result = grid.copy()
    result[filled > 0] = color
    result[filled == 0] = bg
    return result

@staticmethod
def dilate_color(grid: np.ndarray, color: int, iterations: int = 1) -> np.ndarray:
    """
    Expand region of color by 1 pixel (4-connectivity).
    """
    result = grid.copy()
    for _ in range(iterations):
        expanded = np.zeros_like(result)
        h, w = result.shape
        for r in range(h):
            for c in range(w):
                if result[r, c] == color:
                    expanded[r, c] = color
                    for dr, dc in [(1,0), (-1,0), (0,1), (0,-1)]:
                        nr, nc = r + dr, c + dc
                        if 0 <= nr < h and 0 <= nc < w:
                            expanded[nr, nc] = color
        result = expanded
    return result

@staticmethod
def erode_color(grid: np.ndarray, color: int, iterations: int = 1, bg: int = 0) -> np.ndarray:
    """
    Shrink region of color (remove boundary pixels).
    """
    result = grid.copy()
    for _ in range(iterations):
        eroded = grid.copy()
        h, w = grid.shape
        for r in range(h):
            for c in range(w):
                if result[r, c] == color:
                    # Check if all neighbors are also this color
                    neighbors_ok = True
                    for dr, dc in [(1,0), (-1,0), (0,1), (0,-1)]:
                        nr, nc = r + dr, c + dc
                        if not (0 <= nr < h and 0 <= nc < w and result[nr, nc] == color):
                            neighbors_ok = False
                            break
                    if not neighbors_ok:
                        eroded[r, c] = bg
        result = eroded
    return result
```

# ==============================================================================

# PATTERN-BASED TRANSFORMATIONS

# ==============================================================================

class PatternTransforms:
“”“Transformations based on detected patterns.”””

```
@staticmethod
def tile_pattern(grid: np.ndarray, pattern: np.ndarray, times: int = 2) -> np.ndarray:
    """
    Tile a pattern multiple times (horizontally or vertically).
    """
    if times <= 0:
        return grid
    
    # Try horizontal tiling
    result = np.hstack([pattern] * times)
    return result

@staticmethod
def repeat_horizontally(grid: np.ndarray, times: int = 2) -> np.ndarray:
    """Repeat grid horizontally."""
    return np.hstack([grid] * times)

@staticmethod
def repeat_vertically(grid: np.ndarray, times: int = 2) -> np.ndarray:
    """Repeat grid vertically."""
    return np.vstack([grid] * times)

@staticmethod
def mirror_pattern(grid: np.ndarray, axis: str = 'v') -> np.ndarray:
    """
    Create symmetric pattern by mirroring.
    
    Args:
        axis: 'v' (vertical), 'h' (horizontal), 'both'
    """
    if axis == 'h':
        return np.hstack([grid, np.fliplr(grid)])
    elif axis == 'v':
        return np.vstack([grid, np.flipud(grid)])
    elif axis == 'both':
        h_mirror = np.hstack([grid, np.fliplr(grid)])
        return np.vstack([h_mirror, np.flipud(h_mirror)])
    else:
        return grid
```

# ==============================================================================

# CANDIDATE GENERATION FROM SIGNATURES

# ==============================================================================

def generate_candidates_from_signature(
input_grid: np.ndarray,
signature: Dict[str, Any],
num_candidates: int = 30
) -> List[np.ndarray]:
“””
Generate candidate outputs based on structural signature.

```
Uses detected patterns (symmetry, compactness, color structure) to suggest
likely transformations.

Args:
    input_grid: Input grid
    signature: Structural signature (from playbook_features.py)
    num_candidates: Target number of candidates

Returns:
    List of candidate grids
"""
candidates = []

# 1. Identity (no change)
candidates.append(input_grid.copy())

# 2. Rotations (always try)
for k in range(1, 4):
    candidates.append(GeometricTransforms.rotate(input_grid, k))

# 3. Flips
candidates.append(GeometricTransforms.flip_horizontal(input_grid))
candidates.append(GeometricTransforms.flip_vertical(input_grid))

# 4. Transpose
candidates.append(GeometricTransforms.transpose(input_grid))

# 5. If highly symmetric → mirror extensions
symmetry = signature.get('symmetry', {})
if symmetry.get('vertical', 0) > 0.7:
    candidates.append(PatternTransforms.mirror_pattern(input_grid, axis='v'))
if symmetry.get('horizontal', 0) > 0.7:
    candidates.append(PatternTransforms.mirror_pattern(input_grid, axis='h'))

# 6. If compact components → try fill operations
if signature.get('largest_comp_compactness', 0) > 0.6:
    palette = signature.get('palette', [])
    if palette:
        dominant_color = palette[0][0]
        candidates.append(MorphologicalOps.fill_gaps(input_grid, dominant_color))
        candidates.append(MorphologicalOps.dilate_color(input_grid, dominant_color, iterations=1))

# 7. Color remapping (swap colors)
colors = ColorTransforms.count_colors(input_grid)
if len(colors) > 1:
    color_list = sorted(colors.keys())
    if len(color_list) >= 2:
        # Try swapping most common colors
        c1, c2 = color_list[0], color_list[1]
        mapping = {c1: c2, c2: c1}
        candidates.append(ColorTransforms.remap_colors(input_grid, mapping))

# 8. Repeat patterns
h, w = input_grid.shape
if h < 10 and w < 10:
    candidates.append(PatternTransforms.repeat_horizontally(input_grid, 2))
    candidates.append(PatternTransforms.repeat_vertically(input_grid, 2))

# 9. Combinations (random)
for _ in range(5):
    combo = input_grid.copy()
    # Random sequence of ops
    if np.random.rand() < 0.5:
        combo = GeometricTransforms.rotate(combo, np.random.randint(1, 4))
    if np.random.rand() < 0.3:
        combo = ColorTransforms.invert_colors(combo)
    candidates.append(combo)

# 10. Pad/crop variants
target_h = min(h + 5, 30)
target_w = min(w + 5, 30)
if target_h != h or target_w != w:
    candidates.append(GeometricTransforms.pad(input_grid, (target_h, target_w)))

# Remove duplicates (based on shape and content)
unique = []
seen = set()
for c in candidates:
    key = (c.shape, tuple(c.flatten()))
    if key not in seen:
        seen.add(key)
        unique.append(c)

# Return top N
return unique[:num_candidates]
```

# ==============================================================================

# TRANSFORMATION COMPOSITION

# ==============================================================================

class TransformComposer:
“”“Compose multiple transformations into pipelines.”””

```
def __init__(self):
    self.transforms: List[Callable] = []

def add_rotation(self, k: int = 1):
    """Add rotation to pipeline."""
    self.transforms.append(lambda g: GeometricTransforms.rotate(g, k))
    return self

def add_flip(self, axis: str = 'h'):
    """Add flip to pipeline."""
    if axis == 'h':
        self.transforms.append(GeometricTransforms.flip_horizontal)
    else:
        self.transforms.append(GeometricTransforms.flip_vertical)
    return self

def add_color_remap(self, mapping: Dict[int, int]):
    """Add color remapping."""
    self.transforms.append(lambda g: ColorTransforms.remap_colors(g, mapping))
    return self

def add_fill(self, color: int):
    """Add fill operation."""
    self.transforms.append(lambda g: MorphologicalOps.fill_gaps(g, color))
    return self

def apply(self, grid: np.ndarray) -> np.ndarray:
    """Apply all transforms in sequence."""
    result = grid.copy()
    for transform in self.transforms:
        result = transform(result)
    return result

def reset(self):
    """Reset pipeline."""
    self.transforms = []
    return self
```

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: Transformation Primitives”)
print(”=”*80)

```
# Create sample grid
grid = np.array([
    [0, 1, 1, 0],
    [0, 1, 1, 0],
    [0, 0, 0, 0],
    [2, 2, 0, 0],
], dtype=np.int32)

print("\nOriginal grid:")
print(grid)

# Test individual transforms
print("\nRotate 90:")
print(GeometricTransforms.rotate(grid, 1))

print("\nFlip horizontal:")
print(GeometricTransforms.flip_horizontal(grid))

print("\nRemap colors (1→2, 2→1):")
print(ColorTransforms.remap_colors(grid, {1: 2, 2: 1}))

# Test composer
print("\nComposed: rotate(90) → flip_h:")
composer = TransformComposer()
result = composer.add_rotation(1).add_flip('h').apply(grid)
print(result)

# Test candidate generation
print("\nGenerating candidates...")
dummy_sig = {
    'symmetry': {'vertical': 0.8, 'horizontal': 0.5},
    'largest_comp_compactness': 0.7,
    'palette': [(1, 4), (2, 3)]
}
candidates = generate_candidates_from_signature(grid, dummy_sig, num_candidates=10)
print(f"Generated {len(candidates)} candidates")

print("\n✅ Transformations module ready!")
```