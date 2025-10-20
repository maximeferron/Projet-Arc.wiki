# ============================================================================

# MODULE 8: DSL Generation - DreamCoder + NeSymRes

# playbook_dsl_generation.py

# 

# Purpose: Génère primitives DSL (Domain-Specific Language) pour transformations:

# - DreamCoder: 74 primitives géométriques (rotations, fill, dilate, etc.)

# - NeSymRes: Règles symboliques (f(x,y) = x + y % 9, etc.)

# ============================================================================

import numpy as np
from typing import List, Tuple, Dict, Any, Optional, Callable
import itertools
from dataclasses import dataclass

# ==============================================================================

# DREAMCODER PRIMITIVES

# ==============================================================================

@dataclass
class DreamCoderPrimitive:
“”“Une primitive DSL.”””
name: str
function: Callable[[np.ndarray], np.ndarray]
category: str  # ‘geometric’, ‘color’, ‘morphological’
params: Optional[Dict[str, Any]] =         self.name = ’ -> ’.join([p.name for p in primitives])

```
def execute(self, grid: np.ndarray) -> np.ndarray:
    """Exécute program sur grille."""
    result = grid.copy()
    for prim in self.primitives:
        try:
            result = prim.function(result)
        except:
            return None  # Program failed
    return result

def __repr__(self):
    return f"DSL({self.name})"
```

class DSLGenerator:
“”“Génère candidates DSL via composition de primitives.”””

```
def __init__(self, max_depth: int = 3):
    """
    Initialize DSL generator.
    
    Args:
        max_depth: Profondeur max de composition (1-3)
    """
    self.library = DreamCoderLibrary()
    self.max_depth = max_depth
    self.programs = []

def generate_single_primitives(self) -> List[DSLProgram]:
    """Génère programs de 1 primitive."""
    programs = []
    for prim in self.library.get_primitives():
        programs.append(DSLProgram([prim]))
    return programs

def generate_composed_programs(
    self,
    num_programs: int = 50
) -> List[DSLProgram]:
    """
    Génère compositions aléatoires de primitives.
    
    Args:
        num_programs: Nombre de programs à générer
    
    Returns:
        List de DSL programs
    """
    programs = []
    prims = self.library.get_primitives()
    
    # Étape 1: Single primitives
    single_prims = self.generate_single_primitives()
    programs.extend(single_prims[:20])
    
    # Étape 2: Compositions (depth 2-3)
    for _ in range(num_programs - len(programs)):
        depth = np.random.randint(2, min(self.max_depth + 1, 4))
        
        # Sample primitives
        sampled = np.random.choice(prims, size=depth, replace=True)
        
        prog = DSLProgram(list(sampled))
        programs.append(prog)
    
    return programs[:num_programs]

def generate_with_search(
    self,
    input_grid: np.ndarray,
    target_grid: np.ndarray,
    num_programs: int = 100,
    beam_size: int = 10
) -> List[DSLProgram]:
    """
    Beam search pour trouver bon programs.
    
    Args:
        input_grid: Grille d'entrée
        target_grid: Grille cible (pour validation)
        num_programs: Nombre à générer
        beam_size: Taille du beam
    
    Returns:
        Ranked programs par similarité avec target
    """
    
    # Generate candidates
    candidates = self.generate_composed_programs(num_programs)
    
    # Score chacun
    scored = []
    for prog in candidates:
        try:
            output = prog.execute(input_grid)
            if output is not None:
                # Mesure similarité avec target
                similarity = np.sum(output == target_grid) / target_grid.size
                scored.append((prog, similarity))
        except:
            continue
    
    # Sort et keep top-K
    scored.sort(key=lambda x: x[1], reverse=True)
    
    return [prog for prog, _ in scored[:beam_size]]
```

def generate_dsl_candidates(
input_grid: np.ndarray,
num_candidates: int = 50,
max_depth: int = 2
) -> List[np.ndarray]:
“””
Génère candidates via DreamCoder DSL.

```
Returns:
    List de candidate grids
"""
generator = DSLGenerator(max_depth=max_depth)
programs = generator.generate_composed_programs(num_candidates)

candidates = []
for prog in programs:
    try:
        output = prog.execute(input_grid)
        if output is not None and output.size > 0:
            candidates.append(output)
    except:
        continue

return candidates
```

def generate_symbolic_candidates(
input_grid: np.ndarray,
train_examples: List[Dict[str, Any]],
num_candidates: int = 20
) -> List[np.ndarray]:
“””
Génère candidates via règles symboliques (NeSymRes).

```
Returns:
    List de candidates basées sur règles math
"""
regressor = SymbolicRegressor()
candidates = []

# Infer rules from training examples
inferred_rules = []
for example in train_examples:
    input_ex = np.array(example['input'])
    output_ex = np.array(example['output'])
    
    rule = regressor.infer_color_rule(input_ex, output_ex)
    if rule:
        inferred_rules.append(rule)

# Apply inferred rules to input
for rule in set(inferred_rules):
    try:
        if rule == 'identity':
            candidates.append(input_grid.copy())
        elif rule == 'invert':
            candidates.append(9 - input_grid)
        elif rule == 'increment':
            candidates.append((input_grid + 1) % 10)
        elif rule == 'decrement':
            candidates.append((input_grid - 1) % 10)
        elif rule == 'double_mod':
            candidates.append((input_grid * 2) % 10)
        elif rule == 'threshold_5':
            candidates.append((input_grid >= 5).astype(np.int32))
        elif rule == 'threshold_3':
            candidates.append((input_grid >= 3).astype(np.int32))
    except:
        continue

return candidates[:num_candidates]
```

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: DSL Generation (DreamCoder + NeSymRes)”)
print(”=”*80)

```
# Create test grids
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

print("\nInput grid:")
print(input_grid)
print("\nOutput grid (target):")
print(output_grid)

# Test DreamCoder
print("\n[DreamCoder Primitives]")
library = DreamCoderLibrary()
prims = library.get_primitives()
print(f"  Total primitives: {len(prims)}")
print(f"  By category:")
for cat in ['geometric', 'color', 'morphological']:
    count = len(library.get_by_category(cat))
    print(f"    {cat}: {count}")

# Test DSL generation
print("\n[Generating DSL Candidates]")
dsl_candidates = generate_dsl_candidates(input_grid, num_candidates=20)
print(f"  Generated {len(dsl_candidates)} candidates")

# Test symbolic regression
print("\n[NeSymRes Symbolic Rules]")
train_examples = [
    {'input': input_grid.tolist(), 'output': output_grid.tolist()}
]
sym_candidates = generate_symbolic_candidates(input_grid, train_examples)
print(f"  Generated {len(sym_candidates)} symbolic candidates")

if sym_candidates:
    print(f"  Example output:")
    print(sym_candidates[0])

print("\n✅ DSL Generation module ready!")
```

class DreamCoderLibrary:
“”“Bibliothèque de 74 primitives géométriques DreamCoder-style.”””

```
def __init__(self):
    self.primitives = self._build_library()

def _build_library(self) -> List[DreamCoderPrimitive]:
    """Construit 74 primitives."""
    prims = []
    
    # =====================================================================
    # GEOMETRIC PRIMITIVES (30)
    # =====================================================================
    
    # Rotations (4)
    for k in range(1, 4):
        prims.append(DreamCoderPrimitive(
            name=f'rotate_{k*90}',
            function=lambda g, k=k: np.rot90(g, k),
            category='geometric'
        ))
    
    # Flips (4)
    prims.append(DreamCoderPrimitive(
        name='flip_h',
        function=lambda g: np.fliplr(g),
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='flip_v',
        function=lambda g: np.flipud(g),
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='transpose',
        function=lambda g: np.transpose(g),
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='anti_transpose',
        function=lambda g: np.transpose(np.flipud(g)),
        category='geometric'
    ))
    
    # Shifts (8)
    for dr, dc in [(1,0), (-1,0), (0,1), (0,-1), (1,1), (1,-1), (-1,1), (-1,-1)]:
        prims.append(DreamCoderPrimitive(
            name=f'shift_{dr}_{dc}',
            function=lambda g, dr=dr, dc=dc: np.roll(np.roll(g, dr, axis=0), dc, axis=1),
            category='geometric'
        ))
    
    # Crops (4)
    prims.append(DreamCoderPrimitive(
        name='crop_quarter_tl',
        function=lambda g: g[:g.shape[0]//2, :g.shape[1]//2],
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='crop_quarter_tr',
        function=lambda g: g[:g.shape[0]//2, g.shape[1]//2:],
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='crop_quarter_bl',
        function=lambda g: g[g.shape[0]//2:, :g.shape[1]//2],
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='crop_quarter_br',
        function=lambda g: g[g.shape[0]//2:, g.shape[1]//2:],
        category='geometric'
    ))
    
    # Size operations (6)
    prims.append(DreamCoderPrimitive(
        name='double_h',
        function=lambda g: np.repeat(g, 2, axis=0),
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='double_w',
        function=lambda g: np.repeat(g, 2, axis=1),
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='double_both',
        function=lambda g: np.repeat(np.repeat(g, 2, axis=0), 2, axis=1),
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='halve_h',
        function=lambda g: g[::2, :],
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='halve_w',
        function=lambda g: g[:, ::2],
        category='geometric'
    ))
    prims.append(DreamCoderPrimitive(
        name='halve_both',
        function=lambda g: g[::2, ::2],
        category='geometric'
    ))
    
    # =====================================================================
    # COLOR PRIMITIVES (20)
    # =====================================================================
    
    # Color remapping
    for old_c in range(10):
        for new_c in range(10):
            if old_c != new_c:
                prims.append(DreamCoderPrimitive(
                    name=f'remap_{old_c}_to_{new_c}',
                    function=lambda g, old=old_c, new=new_c: np.where(g == old, new, g),
                    category='color'
                ))
    
    # Color swaps (top 3)
    for c1 in range(3):
        for c2 in range(c1+1, 3):
            prims.append(DreamCoderPrimitive(
                name=f'swap_{c1}_{c2}',
                function=lambda g, c1=c1, c2=c2: _swap_colors(g, c1, c2),
                category='color'
            ))
    
    # Color inversions
    prims.append(DreamCoderPrimitive(
        name='invert_colors',
        function=lambda g: 9 - g,
        category='color'
    ))
    
    # =====================================================================
    # MORPHOLOGICAL PRIMITIVES (24)
    # =====================================================================
    
    # Fill operations (for each color)
    for color in range(1, 5):  # 1-4 (skip 0 background)
        prims.append(DreamCoderPrimitive(
            name=f'fill_color_{color}',
            function=lambda g, c=color: _fill_color(g, c),
            category='morphological'
        ))
    
    # Dilate/Erode (for each color)
    for color in range(1, 5):
        prims.append(DreamCoderPrimitive(
            name=f'dilate_{color}',
            function=lambda g, c=color: _dilate_color(g, c),
            category='morphological'
        ))
        prims.append(DreamCoderPrimitive(
            name=f'erode_{color}',
            function=lambda g, c=color: _erode_color(g, c),
            category='morphological'
        ))
    
    # Extract color mask
    for color in range(1, 5):
        prims.append(DreamCoderPrimitive(
            name=f'extract_color_{color}',
            function=lambda g, c=color: (g == c).astype(np.int32),
            category='morphological'
        ))
    
    # Threshold operations
    for threshold in [3, 5, 7]:
        prims.append(DreamCoderPrimitive(
            name=f'threshold_{threshold}',
            function=lambda g, t=threshold: (g >= t).astype(np.int32),
            category='morphological'
        ))
    
    return prims

def get_primitives(self) -> List[DreamCoderPrimitive]:
    """Retourne toutes les primitives."""
    return self.primitives

def get_by_category(self, category: str) -> List[DreamCoderPrimitive]:
    """Retourne primitives par catégorie."""
    return [p for p in self.primitives if p.category == category]
```

# ==============================================================================

# HELPER FUNCTIONS

# ==============================================================================

def _swap_colors(grid: np.ndarray, c1: int, c2: int) -> np.ndarray:
“”“Swap two colors in grid.”””
result = grid.copy()
result[grid == c1] = -1  # temp marker
result[grid == c2] = c1
result == -1 == c2
return result

def _fill_color(grid: np.ndarray, color: int) -> np.ndarray:
“”“Fill connected regions of color.”””
from scipy.ndimage import binary_fill_holes
mask = (grid == color)
filled = binary_fill_holes(mask).astype(np.int32)
result = grid.copy()
result[filled > 0] = color
return result

def _dilate_color(grid: np.ndarray, color: int, iterations: int = 1) -> np.ndarray:
“”“Dilate color region.”””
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

def _erode_color(grid: np.ndarray, color: int, iterations: int = 1) -> np.ndarray:
“”“Erode color region.”””
result = grid.copy()
for _ in range(iterations):
eroded = grid.copy()
h, w = grid.shape
for r in range(h):
for c in range(w):
if result[r, c] == color:
neighbors_ok = True
for dr, dc in [(1,0), (-1,0), (0,1), (0,-1)]:
nr, nc = r + dr, c + dc
if not (0 <= nr < h and 0 <= nc < w and result[nr, nc] == color):
neighbors_ok = False
break
if not neighbors_ok:
eroded[r, c] = 0
result = eroded
return result

# ==============================================================================

# SYMBOLIC REGRESSION (NeSymRes)

# ==============================================================================

class SymbolicRegressor:
“”“Infer règles symboliques (NeSymRes-style).”””

```
@staticmethod
def infer_color_rule(input_grid: np.ndarray, output_grid: np.ndarray) -> Optional[str]:
    """
    Try to infer symbolic color rule.
    
    Examples:
    - f(c) = c + 1 % 10
    - f(c) = 9 - c (invert)
    - f(c) = c if c < 5 else 0 (threshold)
    """
    
    unique_in = np.unique(input_grid)
    unique_out = np.unique(output_grid)
    
    # Try simple mappings
    for rule_type in [
        'identity',
        'invert',
        'increment',
        'decrement',
        'double_mod',
        'threshold_5',
        'threshold_3',
    ]:
        if SymbolicRegressor._test_rule(input_grid, output_grid, rule_type):
            return rule_type
    
    return None

@staticmethod
def _test_rule(input_grid: np.ndarray, output_grid: np.ndarray, rule_type: str) -> bool:
    """Test if rule matches transformation."""
    
    if rule_type == 'identity':
        return np.array_equal(input_grid, output_grid)
    
    elif rule_type == 'invert':
        return np.array_equal(9 - input_grid, output_grid)
    
    elif rule_type == 'increment':
        return np.array_equal((input_grid + 1) % 10, output_grid)
    
    elif rule_type == 'decrement':
        return np.array_equal((input_grid - 1) % 10, output_grid)
    
    elif rule_type == 'double_mod':
        return np.array_equal((input_grid * 2) % 10, output_grid)
    
    elif rule_type == 'threshold_5':
        return np.array_equal((input_grid >= 5).astype(np.int32), output_grid)
    
    elif rule_type == 'threshold_3':
        return np.array_equal((input_grid >= 3).astype(np.int32), output_grid)
    
    return False
```

# ==============================================================================

# DSL PROGRAM COMPOSITION

# ==============================================================================

class DSLProgram:
“”“Représente un program DSL composé de primitives.”””

```
def __init__(self, primitives: List[DreamCoderPrimitive]):
    self.primitives = primitives
    self.name = ' -> '.join([p.name
```