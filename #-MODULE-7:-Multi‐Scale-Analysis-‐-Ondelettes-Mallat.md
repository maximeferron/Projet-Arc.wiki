# ============================================================================

# MODULE 7: Multi-Scale Analysis - Ondelettes Mallat

# playbook_multiscale.py

# 

# Purpose: Décompose grilles en multi-fréquences pour détecter:

# - Symétries (verticales, horizontales, rotationnelles)

# - Patterns répétants (textures, grilles)

# - Structures multi-échelles

# ============================================================================

import numpy as np
from typing import Dict, List, Tuple, Any, Optional
import scipy.signal as signal
from scipy import ndimage

# ==============================================================================

# WAVELET DECOMPOSITION (Mallat-style)

# ==============================================================================

class MultiScaleDecomposer:
“”“Décompose grilles en multi-niveaux Mallat.”””

```
def __init__(self, num_levels: int = 4):
    """
    Initialize wavelet decomposer.
    
    Args:
        num_levels: Number of decomposition levels (1-4)
    """
    self.num_levels = num_levels
    self.decompositions = {}

def decompose_grid(self, grid: np.ndarray) -> Dict[int, Dict[str, np.ndarray]]:
    """
    Décompose grille en pyramide multi-échelle.
    
    Mallat decomposition:
    Level 0: Original grid
    Level 1: cA (approximation, low-freq) + cD (details, high-freq)
    Level 2-4: Récursive sur cA
    
    Args:
        grid: Input grid (H, W)
    
    Returns:
        Dict avec approx et details à chaque niveau
    """
    decompositions = {}
    current = grid.astype(np.float32)
    
    for level in range(self.num_levels):
        # Convolve avec filtres Haar simples
        # Pour simplifier, utilise des kernels de base
        
        # Low-pass: moyenne locale
        low_pass = signal.convolve2d(
            current,
            np.ones((2, 2)) / 4,
            mode='same'
        )
        
        # High-pass: différences
        high_pass_h = signal.convolve2d(
            current,
            np.array([[-1, 1], [-1, 1]]) / 2,
            mode='same'
        )
        high_pass_v = signal.convolve2d(
            current,
            np.array([[-1, -1], [1, 1]]) / 2,
            mode='same'
        )
        high_pass_d = signal.convolve2d(
            current,
            np.array([[1, -1], [-1, 1]]) / 2,
            mode='same'
        )
        
        decompositions[level] = {
            'approx': low_pass,
            'detail_h': high_pass_h,  # Horizontal edges
            'detail_v': high_pass_v,  # Vertical edges
            'detail_d': high_pass_d,  # Diagonal edges
        }
        
        # Next level uses approximation
        current = low_pass[::2, ::2] if low_pass.shape[0] > 4 else low_pass
    
    self.decompositions = decompositions
    return decompositions

def analyze_frequency_distribution(
    self,
    decompositions: Dict[int, Dict[str, np.ndarray]]
) -> Dict[str, float]:
    """
    Analyze distribution across frequency levels.
    
    Returns:
        Dict avec ratios low-freq/high-freq
    """
    energy = {}
    
    total_energy = 0
    for level in decompositions:
        approx = decompositions[level]['approx']
        approx_energy = np.sum(np.abs(approx))
        energy[f'level_{level}_approx'] = approx_energy
        total_energy += approx_energy
    
    # Normalize
    for key in energy:
        energy[key] /= (total_energy + 1e-6)
    
    return energy
```

# ==============================================================================

# SYMMETRY DETECTION

# ==============================================================================

class SymmetryDetector:
“”“Détecte symétries via analyse multi-échelle.”””

```
@staticmethod
def detect_vertical_symmetry(grid: np.ndarray) -> float:
    """
    Détecte symétrie verticale (left-right mirror).
    
    Returns: [0-1] score
    """
    flipped = np.fliplr(grid)
    match = np.sum(grid == flipped)
    total = grid.size
    return float(match / total)

@staticmethod
def detect_horizontal_symmetry(grid: np.ndarray) -> float:
    """Détecte symétrie horizontale (top-bottom mirror)."""
    flipped = np.flipud(grid)
    match = np.sum(grid == flipped)
    total = grid.size
    return float(match / total)

@staticmethod
def detect_rotational_symmetry(grid: np.ndarray) -> Dict[int, float]:
    """
    Détecte symétrie rotationnelle (90°, 180°, 270°).
    
    Returns: {90: score, 180: score, 270: score}
    """
    scores = {}
    for k in [1, 2, 3]:
        rotated = np.rot90(grid, k)
        if rotated.shape == grid.shape:
            match = np.sum(grid == rotated)
            scores[k * 90] = float(match / grid.size)
    return scores

@staticmethod
def detect_diagonal_symmetry(grid: np.ndarray) -> float:
    """Détecte symétrie diagonale (transpose)."""
    transposed = np.transpose(grid)
    if transposed.shape == grid.shape:
        match = np.sum(grid == transposed)
        return float(match / grid.size)
    return 0.0

@staticmethod
def multiscale_symmetry_analysis(
    decompositions: Dict[int, Dict[str, np.ndarray]]
) -> Dict[str, Any]:
    """
    Analyse symétries à chaque niveau multi-échelle.
    
    Haute résolution (level 0): Détails fins
    Basse résolution (level 3): Structure globale
    """
    symmetries = {}
    
    for level in decompositions:
        approx = decompositions[level]['approx']
        
        symmetries[f'level_{level}'] = {
            'vertical': SymmetryDetector.detect_vertical_symmetry(approx),
            'horizontal': SymmetryDetector.detect_horizontal_symmetry(approx),
            'rotational': SymmetryDetector.detect_rotational_symmetry(approx),
            'diagonal': SymmetryDetector.detect_diagonal_symmetry(approx),
        }
    
    return symmetries
```

# ==============================================================================

# TEXTURE & PATTERN DETECTION

# ==============================================================================

class TextureAnalyzer:
“”“Détecte patterns répétants et textures.”””

```
@staticmethod
def detect_repetition(grid: np.ndarray, cell_size: int = 2) -> float:
    """
    Détecte si grille contient patterns répétants.
    
    Args:
        cell_size: Taille supposée du motif (2-4)
    
    Returns: [0-1] score de répétition
    """
    h, w = grid.shape
    
    if h < cell_size or w < cell_size:
        return 0.0
    
    # Extrait première cellule
    first_cell = grid[:cell_size, :cell_size]
    
    # Compare avec autres cellules
    matches = 0
    count = 0
    
    for i in range(0, h - cell_size, cell_size):
        for j in range(0, w - cell_size, cell_size):
            cell = grid[i:i+cell_size, j:j+cell_size]
            if cell.shape == first_cell.shape:
                if np.array_equal(cell, first_cell):
                    matches += 1
                count += 1
    
    return float(matches / max(count, 1))

@staticmethod
def detect_grid_pattern(grid: np.ndarray) -> Optional[Tuple[int, int]]:
    """
    Détecte si grille est un grid/mesh pattern.
    
    Returns: (cell_height, cell_width) ou None
    """
    h, w = grid.shape
    
    for cell_h in range(1, h // 2):
        for cell_w in range(1, w // 2):
            if h % cell_h != 0 or w % cell_w != 0:
                continue
            
            # Vérifie si pattern se répète
            repetition = TextureAnalyzer.detect_repetition(grid, cell_h)
            if repetition > 0.8:
                return (cell_h, cell_w)
    
    return None

@staticmethod
def local_complexity(
    grid: np.ndarray,
    window_size: int = 3
) -> np.ndarray:
    """
    Calcule complexité locale (entropie locale).
    
    Returns: Grille de complexité (H, W)
    """
    h, w = grid.shape
    complexity = np.zeros((h, w))
    
    for i in range(window_size, h - window_size):
        for j in range(window_size, w - window_size):
            window = grid[
                i-window_size:i+window_size+1,
                j-window_size:j+window_size+1
            ]
            unique_colors = len(np.unique(window))
            complexity[i, j] = unique_colors / 10.0  # Normalize to [0-1]
    
    return complexity
```

# ==============================================================================

# MULTI-SCALE SIGNATURE

# ==============================================================================

def build_multiscale_signature(grid: np.ndarray) -> Dict[str, Any]:
“””
Construit signature multi-échelle complète.

```
Combine:
- Décomposition Mallat (4 niveaux)
- Analyse symétries multi-échelle
- Détection patterns/textures

Returns:
    Signature dict avec tous les features
"""

grid = np.array(grid, dtype=np.float32)

# Étape 1: Décomposition Mallat
decomposer = MultiScaleDecomposer(num_levels=4)
decompositions = decomposer.decompose_grid(grid)
frequency_dist = decomposer.analyze_frequency_distribution(decompositions)

# Étape 2: Symétries
sym_detector = SymmetryDetector()
symmetries_global = {
    'vertical': sym_detector.detect_vertical_symmetry(grid),
    'horizontal': sym_detector.detect_horizontal_symmetry(grid),
    'rotational': sym_detector.detect_rotational_symmetry(grid),
    'diagonal': sym_detector.detect_diagonal_symmetry(grid),
}
symmetries_multiscale = sym_detector.multiscale_symmetry_analysis(decompositions)

# Étape 3: Patterns/Textures
texture_analyzer = TextureAnalyzer()
grid_pattern = texture_analyzer.detect_grid_pattern(grid)
complexity = texture_analyzer.local_complexity(grid)

signature = {
    'frequency_distribution': frequency_dist,
    'symmetries_global': symmetries_global,
    'symmetries_multiscale': symmetries_multiscale,
    'grid_pattern': grid_pattern,
    'average_complexity': float(np.mean(complexity)),
    'complexity_map': complexity,
    'decomposition_levels': len(decompositions),
}

return signature
```

# ==============================================================================

# MULTI-SCALE GUIDED CANDIDATE GENERATION

# ==============================================================================

def generate_multiscale_candidates(
input_grid: np.ndarray,
signature: Dict[str, Any],
num_candidates: int = 20
) -> List[np.ndarray]:
“””
Génère candidates guidés par analyse multi-échelle.

```
Stratégie:
- Si haute symétrie vertical: essaye flips + mirrors
- Si patterns répétants: essaye tiles + crops
- Si complexe localement: essaye segmentation

Returns:
    List de candidates intelligentes
"""
from playbook_transformations import (
    GeometricTransforms,
    PatternTransforms,
    ColorTransforms
)

candidates = []

# Stratégie 1: Symétries
sym = signature['symmetries_global']
if sym['vertical'] > 0.7:
    candidates.append(GeometricTransforms.flip_vertical(input_grid))
if sym['horizontal'] > 0.7:
    candidates.append(GeometricTransforms.flip_horizontal(input_grid))

rot = sym['rotational']
for angle, score in rot.items():
    if score > 0.7:
        k = angle // 90
        candidates.append(GeometricTransforms.rotate(input_grid, k))

# Stratégie 2: Patterns répétants
grid_pattern = signature['grid_pattern']
if grid_pattern:
    cell_h, cell_w = grid_pattern
    # Essaye de dupliquer le pattern
    candidates.append(PatternTransforms.repeat_horizontally(
        input_grid[:cell_h, :cell_w], times=2
    ))
    candidates.append(PatternTransforms.repeat_vertically(
        input_grid[:cell_h, :cell_w], times=2
    ))

# Stratégie 3: Complexité locale
complexity_mean = signature['average_complexity']
if complexity_mean < 0.3:  # Basse complexité = probablement simple transform
    candidates.append(GeometricTransforms.transpose(input_grid))

# Stratégie 4: Color remapping (basé sur symétries)
if sym['vertical'] + sym['horizontal'] + sym['diagonal'] > 1.5:
    # Hautement symétrique = colors peuvent être importantes
    candidates.append(ColorTransforms.invert_colors(input_grid))

# Remplir avec variations aléatoires
while len(candidates) < num_candidates:
    variation = input_grid.copy()
    if np.random.rand() < 0.5:
        variation = GeometricTransforms.rotate(variation, np.random.randint(1, 4))
    if np.random.rand() < 0.3:
        variation = ColorTransforms.invert_colors(variation)
    candidates.append(variation)

# Remove duplicates
unique = []
seen = set()
for c in candidates:
    key = (c.shape, tuple(c.flatten()))
    if key not in seen:
        seen.add(key)
        unique.append(c)

return unique[:num_candidates]
```

# ==============================================================================

# DEMO

# ==============================================================================

if **name** == “**main**”:
print(”=”*80)
print(“DEMO: Multi-Scale Analysis”)
print(”=”*80)

```
# Create test grid
grid = np.array([
    [0, 1, 0, 1],
    [1, 0, 1, 0],
    [0, 1, 0, 1],
    [1, 0, 1, 0],
], dtype=np.float32)

print("\nOriginal grid:")
print(grid.astype(int))

# Analyze
print("\n[Multi-Scale Analysis]")
signature = build_multiscale_signature(grid)

print(f"  Symmetries global:")
for k, v in signature['symmetries_global'].items():
    print(f"    {k}: {v:.2f}")

print(f"  Grid pattern: {signature['grid_pattern']}")
print(f"  Average complexity: {signature['average_complexity']:.2f}")

# Generate candidates
print("\n[Generating Multi-Scale Guided Candidates]")
candidates = generate_multiscale_candidates(grid, signature, num_candidates=5)
print(f"  Generated {len(candidates)} candidates")

print("\n✅ Multi-Scale module ready!")
```