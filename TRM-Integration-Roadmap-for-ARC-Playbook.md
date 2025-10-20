# 🎯 TRM Integration Roadmap for ARC Playbook

## STATUS ACTUEL

### ✅ Tu as déjà (Feature Extraction):

- `connected_components_by_color()` - Spatial decomposition
- `color_adjacency_graph()` - Local structure
- `symmetry_scores()` - Geometric invariants
- `row_col_runs()` - Projection analysis
- `build_structural_signature()` - Feature aggregation

### ❌ Tu vas PUISER du TRM (Inference + Reasoning):

- **Model architecture** (trm.py)
- **Reasoning loops** (H_cycles, L_cycles, ACT halt)
- **Inference pipeline** (forward pass, sampling)

### ⚠️ Ce qu’il faudra DÉVELOPPER (hybrid logic):

- **Transformation primitives** (ton code + TRM)
- **Validation logic** (vérifier solutions)
- **Main orchestration** (tie everything together)

-----

## 📦 TRM REPO STRUCTURE

```
SamsungSAILMontreal/TinyRecursiveModels/
├── src/
│   ├── arch/                    # Architecture definitions
│   │   ├── trm.py              # ← TRM model class
│   │   ├── components/          # Transformer layers
│   │   └── attention.py         # Multi-head attention
│   ├── models/
│   │   ├── model.py            # ← Main model wrapper
│   │   └── losses.py           # Loss functions (ACTLossHead)
│   ├── dataset/
│   │   ├── arc_dataset.py      # ARC data loading
│   │   └── build_*.py          # Dataset builders
│   ├── utils/
│   │   ├── inference.py        # ← Inference utilities
│   │   └── grid_utils.py       # Grid operations
│   └── configs/                 # Hydra configs (arch/trm.yaml)
├── pretrain.py                  # Training script
└── inference.py                 # ← Inference script
```

-----

## 🔌 INTEGRATION PLAN: 5 ÉTAPES

### STEP 1: Import TRM Core (30 min)

**Fichier à créer:** `playbook_trm_core.py`

```python
# Copy from TRM repo:
from src.arch.trm import TinyRecursiveModel
from src.models.model import ARCModel
from src.utils.inference import run_inference

# Minimal wrapper
class TRMInference:
    def __init__(self, checkpoint_path: str):
        self.model = load_trm_checkpoint(checkpoint_path)
        self.model.eval()
    
    def embed_puzzle(self, input_grid: np.ndarray):
        """puzzle_emb_ndim = 512"""
        return self.model.puzzle_embedding(input_grid)
    
    def reasoning_step(self, x, y, z):
        """One L-cycle iteration"""
        # x: embedded input
        # y: embedded current answer
        # z: latent reasoning state
        return self.model.local_reasoning(x, y, z)
    
    def halt_probability(self, y, z, step):
        """ACT halt signal"""
        return self.model.compute_halt_prob(y, z, step)
```

**À faire:** Clone TRM repo, extrait `trm.py`, adapte imports

-----

### STEP 2: Reasoning Loops (45 min)

**Fichier à créer:** `playbook_reasoning_loops.py`

```python
def deep_recursive_reasoning(model: TRMInference, x, y, z, max_steps=16):
    """
    Implémente TRM config:
    - H_cycles: 3
    - L_cycles: 6
    - halt_max_steps: 16
    - no_ACT_continue: True
    """
    history = {'y': [y], 'z': [z], 'halt_probs': []}
    
    for h_cycle in range(3):  # H_cycles
        # H: Global reasoning (H_layers=0 donc skip ou minimal)
        # x_global = model.global_reasoning(x)  # Optional
        
        for l_cycle in range(6):  # L_cycles
            for step in range(max_steps):
                # L: Local refinement
                y_new, z_new = model.reasoning_step(x, y, z)
                
                # ACT: Compute halt probability
                halt_prob = model.halt_probability(y_new, z_new, step)
                history['halt_probs'].append(halt_prob)
                
                # Update
                y, z = y_new, z_new
                history['y'].append(y)
                history['z'].append(z)
                
                # ACT halt logic (no_ACT_continue: True)
                if should_halt_sigmoid(halt_prob, threshold=0.9):
                    break  # Stop early
    
    return y, history
```

**À faire:** Implement ACT halt logic, H/L cycle structure

-----

### STEP 3: Transformation Primitives (1h 30)

**Fichier à créer/étendre:** `playbook_transformations.py`

**À COMBINER:**

- Tes fonctions d’analyse (déjà dans ton code)
- - Primitives géométriques (nouvelles)

```python
# TU DOIS DÉVELOPPER:

def rotate_grid(grid: np.ndarray, k: int) -> np.ndarray:
    """k = 0,1,2,3 rotations 90°"""
    return np.rot90(grid, k)

def flip_grid(grid: np.ndarray, axis: str) -> np.ndarray:
    """axis = 'h' (horizontal) or 'v' (vertical)"""
    if axis == 'h':
        return np.flipud(grid)
    return np.fliplr(grid)

def apply_color_mapping(grid: np.ndarray, mapping: Dict[int, int]) -> np.ndarray:
    """Remap colors"""
    output = grid.copy()
    for old_c, new_c in mapping.items():
        output[grid == old_c] = new_c
    return output

def fill_region(grid: np.ndarray, region_mask: np.ndarray, color: int) -> np.ndarray:
    """Fill a region with a color"""
    output = grid.copy()
    output[region_mask] = color
    return output

def crop_or_pad(grid: np.ndarray, target_size: Tuple[int, int]) -> np.ndarray:
    """Resize to target"""
    h, w = grid.shape
    th, tw = target_size
    if h > th or w > tw:
        return grid[:th, :tw]
    else:
        padded = np.zeros(target_size, dtype=grid.dtype)
        padded[:h, :w] = grid
        return padded

def detect_and_apply_pattern(grid: np.ndarray, signature: Dict) -> List[np.ndarray]:
    """
    Based on structural_signature from TON CODE:
    - Return candidate transformations
    """
    candidates = []
    
    # If high symmetry → try reflections
    if signature.get('symmetry', {}).get('vertical', 0) > 0.8:
        candidates.append(flip_grid(grid, 'v'))
    
    # If compact components → try fills
    if signature.get('largest_comp_compactness', 0) > 0.7:
        components = connected_components_by_color(grid)
        for comp in components:
            if comp['color'] != 0:  # Skip background
                filled = fill_region(grid, ..., comp['color'])
                candidates.append(filled)
    
    # Always try rotations
    for k in range(1, 4):
        candidates.append(rotate_grid(grid, k))
    
    return candidates
```

**À faire:**

- Implémente les primitives (rotate, flip, fill, etc.)
- Combine avec ton `build_structural_signature()` pour detection automatique

-----

### STEP 4: Validation & Scoring (1h)

**Fichier à créer:** `playbook_validation.py`

```python
def validate_solution(candidate: np.ndarray, train_examples: List[Dict]) -> float:
    """
    Score [0-1] si la solution respecte les patterns des exemples
    """
    if len(train_examples) == 0:
        return 0.0
    
    # Pattern consistency check
    sig_candidate = build_structural_signature(candidate)
    
    scores = []
    for ex in train_examples:
        # Does candidate follow same transformation as example?
        input_ex = np.array(ex['input'])
        output_ex = np.array(ex['output'])
        
        sig_input = build_structural_signature(input_ex)
        sig_output = build_structural_signature(output_ex)
        
        # Check if candidate is consistent with output
        consistency = signature_similarity(sig_candidate, sig_output)
        scores.append(consistency)
    
    return np.mean(scores)

def generate_all_candidates(input_grid: np.ndarray, n_candidates: int = 50) -> List[np.ndarray]:
    """
    Generate diverse candidates via:
    - TRM reasoning output
    - Heuristic transformations
    - Combinations
    """
    sig = build_structural_signature(input_grid)
    candidates = []
    
    # 1. From TRM reasoning (best ~20)
    for y_step in reasoning_history['y'][-20:]:
        candidates.append(decode_output(y_step))
    
    # 2. From pattern detection
    candidates.extend(detect_and_apply_pattern(input_grid, sig))
    
    # 3. Random combinations
    for _ in range(10):
        combo = apply_random_transform(input_grid)
        candidates.append(combo)
    
    return candidates[:n_candidates]

def best_solution(candidates: List[np.ndarray], train_examples: List[Dict]) -> np.ndarray:
    """Return highest-scoring candidate"""
    scores = [validate_solution(c, train_examples) for c in candidates]
    best_idx = np.argmax(scores)
    return candidates[best_idx], scores[best_idx]
```

**À faire:**

- Implement validation logic
- Combine pattern matching + scoring

-----

### STEP 5: Main Orchestration (1h)

**Fichier à créer:** `playbook_solve.py`

```python
class ARCPlaybook:
    """Main playbook for ARC puzzle solving"""
    
    def __init__(self, trm_checkpoint: str):
        self.trm = TRMInference(trm_checkpoint)
        self.feature_extractor = FeatureExtractor()  # Ton code
    
    def solve_puzzle(self, puzzle_data: Dict, max_time: float = 10.0) -> Dict:
        """
        puzzle_data = {
            'train': [{'input': [...], 'output': [...]}, ...],
            'test': [{'input': [...]}, ...]
        }
        """
        train_examples = puzzle_data['train']
        test_input = puzzle_data['test'][0]['input']
        
        # === PHASE 1: Analysis ===
        input_grid = np.array(test_input)
        analysis = self.feature_extractor.analyze_puzzle_enhanced(puzzle_data)
        
        print(f"Puzzle difficulty: {analysis['level']}/12")
        print(f"Structural signature: {analysis['features']['struct_signature']}")
        
        # === PHASE 2: TRM Reasoning ===
        x = self.trm.embed_puzzle(input_grid)
        y_init = self.trm.initial_output_embedding(input_grid)
        z_init = self.trm.initial_latent_state(input_grid)
        
        print("Running TRM reasoning loops...")
        y_final, reasoning_history = deep_recursive_reasoning(
            self.trm, x, y_init, z_init, max_steps=16
        )
        
        # === PHASE 3: Candidate Generation ===
        print("Generating candidates...")
        candidates = generate_all_candidates(input_grid, n_candidates=50)
        
        # === PHASE 4: Validation ===
        print("Validating candidates...")
        best_candidate, confidence = best_solution(candidates, train_examples)
        
        # === RETURN ===
        return {
            'output': best_candidate.tolist(),
            'confidence': float(confidence),
            'method': 'trm+heuristic',
            'reasoning_steps': len(reasoning_history['y']),
            'analysis': analysis
        }

# === MAIN ENTRY POINT ===
def main():
    playbook = ARCPlaybook("path/to/trm_arc_checkpoint.pt")
    
    # Load a puzzle
    puzzle = load_arc_puzzle("arc-agi-2/puzzle_001.json")
    
    # Solve
    solution = playbook.solve_puzzle(puzzle)
    
    print(f"Solution confidence: {solution['confidence']:.2%}")
    print(f"Method: {solution['method']}")
    print(f"Output grid:\n{np.array(solution['output'])}")
```

**À faire:**

- Tie everything together
- Handle edge cases (empty outputs, timeouts, etc.)
- Add logging/visualization

-----

## 📊 WHAT YOU’LL HAVE AFTER INTEGRATION

|Module            |Status           |Source                           |
|------------------|-----------------|---------------------------------|
|Feature Extraction|✅ Own code       |`playbook_features.py` (existing)|
|TRM Core          |✅ From TRM repo  |`playbook_trm_core.py`           |
|Reasoning Loops   |✅ Implement      |`playbook_reasoning_loops.py`    |
|Transformations   |⚠️ Develop + adapt|`playbook_transformations.py`    |
|Validation        |✅ New            |`playbook_validation.py`         |
|Orchestration     |✅ New            |`playbook_solve.py`              |
|**TOTAL**         |**~80% Done**    |**~4-5h dev**                    |

-----

## 🎯 WHAT YOU STILL NEED TO DEVELOP

After pulling TRM code, you must build:

### 1. **Transformation Primitives** (~1h 30)

- Rotate, flip, fill, crop operations
- Pattern detection → transformation mapping
- Multi-step compositions

### 2. **Validation Logic** (~1h)

- Solution scoring (pattern consistency)
- Candidate generation (diversity)
- Best-of-N selection

### 3. **Orchestration** (~1h)

- Main puzzle-solving pipeline
- Error handling
- Logging/monitoring

### 4. **Fine-tuning Heuristics** (~2-3h, iterative)

- Hyperparameter tuning (halt thresholds, n_candidates, etc.)
- Domain-specific rules (color invariance, size constraints)
- Edge case handling

### 5. **Testing & Evaluation** (~2-3h)

- Benchmark on ARC-AGI-2 test set
- Compare pure TRM vs hybrid vs heuristic-only
- Debug failures

-----

## ⏱️ TOTAL TIME ESTIMATE

|Phase                         |Time     |Status     |
|------------------------------|---------|-----------|
|Step 1: Import TRM            |30 min   |Quick      |
|Step 2: Reasoning loops       |45 min   |Moderate   |
|Step 3: Transformations       |1h 30    |Main work  |
|Step 4: Validation            |1h       |Moderate   |
|Step 5: Orchestration         |1h       |Integration|
|**Subtotal (TRM integration)**|**~5h**  |           |
|Fine-tuning & testing         |**2-3h** |Iterative  |
|**TOTAL**                     |**~7-8h**|           |

-----

## ✨ FINAL ARCHITECTURE

```
user_puzzle
    ↓
[Feature Extraction] ← TON CODE
    ↓
    ├→ Difficulty analysis
    ├→ Structural signature
    └→ Heuristic quick-solve (optional)
    ↓
[TRM Reasoning] ← FROM TRM REPO
    ↓
    ├→ H-cycles (global, optional)
    ├→ L-cycles (local refinement) ← MAIN
    ├→ ACT halt logic
    └→ Reasoning history
    ↓
[Candidate Generation] ← TU DÉVELOPPES
    ↓
    ├→ TRM outputs
    ├→ Heuristic transforms
    └→ Combinations
    ↓
[Validation & Selection] ← TU DÉVELOPPES
    ↓
    ├→ Pattern scoring
    ├→ Consistency check
    └→ Best candidate
    ↓
solution_output
```

-----

## 🚀 NEXT STEPS

1. **Clone TRM repo** and explore structure
1. **Extract core components** (trm.py, inference.py)
1. **Build integration layers** (Steps 1-5 above)
1. **Test on sample puzzle**
1. **Iterate on transformations + validation**

**Ready to dive in?** 🎯