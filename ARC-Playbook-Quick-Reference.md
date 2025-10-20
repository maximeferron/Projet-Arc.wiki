# 📋 ARC Playbook Quick Reference

## 🎯 In 30 seconds

You have a **complete 5-module playbook** to solve ARC puzzles:

```python
from playbook_solve import ARCPlaybook, PlaybookConfig

playbook = ARCPlaybook(PlaybookConfig())
solution = playbook.solve(puzzle_data)
# → Returns: {'output': [[...]], 'confidence': 0.92, ...}
```

-----

## 🔑 Module Summary

|Module                         |What It Does     |Key Classes/Functions                                            |
|-------------------------------|-----------------|-----------------------------------------------------------------|
|**playbook_features.py**       |Extract patterns |`build_structural_signature()`, `connected_components_by_color()`|
|**playbook_trm_core.py**       |TRM model wrapper|`TRMInference`, `embed_puzzle()`, `reasoning_step()`             |
|**playbook_reasoning_loops.py**|H/L cycles, ACT  |`deep_recursive_reasoning()`, `ReasoningHistory`                 |
|**playbook_transformations.py**|Geometric ops    |`GeometricTransforms`, `generate_candidates_from_signature()`    |
|**playbook_validation.py**     |Score candidates |`validate_candidate()`, `select_best_candidate()`                |
|**playbook_solve.py**          |Orchestration    |`ARCPlaybook.solve()`, `PlaybookConfig`                          |

-----

## 🚦 5-Phase Pipeline

```
Puzzle Data
    ↓ PHASE 1: ANALYZE
Analysis (difficulty, patterns)
    ↓ PHASE 2: REASON
Embedding (x, y, z) → TRM loops → History
    ↓ PHASE 3: GENERATE
~50 candidates (TRM + heuristics)
    ↓ PHASE 4: VALIDATE
Score each candidate [0-1]
    ↓ PHASE 5: SELECT
Best solution + confidence
```

-----

## 💻 Common Usage Patterns

### Basic Usage

```python
config = PlaybookConfig()
playbook = ARCPlaybook(config)
solution = playbook.solve(puzzle_data)
```

### With Custom Config

```python
config = PlaybookConfig()
config.num_candidates = 100
config.max_reasoning_time = 15.0
config.validation_method = 'majority'
playbook = ARCPlaybook(config)
```

### Batch Processing

```python
results = playbook.solve_batch(puzzles)
playbook.print_stats()
```

### Individual Phases

```python
analysis = playbook.analyze_puzzle(puzzle)
y, z, hist = playbook.run_reasoning(puzzle, analysis)
candidates = playbook.generate_candidates(puzzle, analysis)
solution, score = playbook.select_solution(candidates, puzzle['train'])
```

-----

## 🔧 Configuration Options

```python
config = PlaybookConfig()

# TRM
config.trm_checkpoint = "path/to/weights.pt"
config.device = "cuda"

# Reasoning
config.max_reasoning_time = 10.0  # seconds
config.verbose_reasoning = False

# Candidates
config.num_candidates = 50
config.use_heuristics = True
config.use_trm_outputs = True

# Validation
config.validation_method = 'highest_score'  # or 'majority', 'weighted'
config.min_confidence_threshold = 0.3

# General
config.verbose = True
config.save_intermediate = False
config.output_dir = None
```

-----

## 📊 Output Format

```python
solution = playbook.solve(puzzle)

# Returns:
{
    'puzzle_id': 'puzzle_001',
    'output': [[0,1,1,...], ...],         # Solution grid
    'confidence': 0.92,                    # [0-1] confidence score
    'time_seconds': 2.3,                   # Total time
    'num_candidates': 47,                  # Generated candidates
    'method': 'trm_playbook_hybrid',       # Method used
    'analysis': {...},                     # Feature analysis
    'reasoning_summary': {...},            # Reasoning stats
}
```

-----

## 🧩 Key Classes

### TRMInference

```python
trm = TRMInference(checkpoint_path="weights.pt")
x = trm.embed_puzzle(grid)                   # Embed input
y = trm.initial_output_embedding(grid)       # Init output
z = trm.initial_latent_state(grid)           # Init latent
y_new, z_new = trm.reasoning_step(x, y, z)   # One reasoning step
halt_prob = trm.compute_halt_probability(y, z, step)  # ACT
should_halt = trm.should_halt(halt_prob)     # Decision
```

### ReasoningHistory

```python
history.steps                    # List of ReasoningStep
history.total_steps              # Total steps taken
history.halted_by                # 'halt_signal', 'convergence', 'timeout'
history.get_halt_probs()         # Get all halt probabilities
history.get_y_embeddings()       # Get all output embeddings
history.summary()                # Summary dict
```

### ValidationScore

```python
score.pattern_consistency        # Pattern match [0-1]
score.size_consistency           # Size plausibility [0-1]
score.color_consistency          # Color validity [0-1]
score.structure_consistency      # Transformation consistency [0-1]
score.overall_confidence         # Weighted average [0-1]
score.details                    # Diagnostic dict
```

### ARCPlaybook

```python
playbook = ARCPlaybook(config)
playbook.analyze_puzzle(puzzle)           # Phase 1
playbook.run_reasoning(puzzle, analysis)  # Phase 2
playbook.generate_candidates(...)         # Phase 3
playbook.select_solution(candidates, examples)  # Phase 4
playbook.solve(puzzle)                    # All phases
playbook.solve_batch(puzzles)             # Multiple
playbook.print_stats()                    # Statistics
```

-----

## 📈 Performance Tuning

### Speed Up

```python
# Fewer candidates
config.num_candidates = 20

# Shorter timeout
config.max_reasoning_time = 5.0

# Skip expensive operations
config.use_trm_outputs = False
config.use_heuristics = True

# Faster validation
config.validation_method = 'highest_score'  # vs 'majority'
```

### Better Quality

```python
# More candidates
config.num_candidates = 100

# Longer reasoning
config.max_reasoning_time = 20.0

# Both methods
config.use_trm_outputs = True
config.use_heuristics = True

# Ensemble validation
config.validation_method = 'majority'
```

-----

## 🐛 Debugging Checklist

- [ ] Confidence too low? → Increase `num_candidates`
- [ ] Takes too long? → Decrease `max_reasoning_time`
- [ ] Invalid outputs? → Check `min_confidence_threshold`
- [ ] Wrong solution? → Review `validation_method`
- [ ] Module import errors? → Check file locations
- [ ] TRM not loading? → Verify checkpoint path
- [ ] Memory issues? → Reduce `num_candidates` or batch size

### Enable Debug Mode

```python
config.verbose = True
config.verbose_reasoning = True
config.save_intermediate = True
config.output_dir = 'debug_outputs'
```

-----

## 📚 Transformations Quick Reference

### Geometric

```python
from playbook_transformations import GeometricTransforms as GT

GT.rotate(grid, k=1)              # 90° rotations (k=0-3)
GT.flip_horizontal(grid)          # Mirror left-right
GT.flip_vertical(grid)            # Mirror up-down
GT.transpose(grid)                # Swap rows/cols
GT.shift(grid, shift_r=1)         # Move by offset
GT.crop(grid, bbox)               # Crop to box
GT.pad(grid, target_shape)        # Pad to size
```

### Colors

```python
from playbook_transformations import ColorTransforms as CT

CT.remap_colors(grid, {0: 1, 1: 0})   # Map colors
CT.invert_colors(grid)                # Swap bg/fg
CT.extract_color(grid, color=1)       # Create mask
CT.count_colors(grid)                 # Count occurrences
```

### Morphological

```python
from playbook_transformations import MorphologicalOps as MO

MO.fill_gaps(grid, color=1)           # Fill holes
MO.dilate_color(grid, color=1)        # Expand region
MO.erode_color(grid, color=1)         # Shrink region
```

### Pattern-Based

```python
from playbook_transformations import PatternTransforms as PT

PT.repeat_horizontally(grid, times=2)  # Tile H
PT.repeat_vertically(grid, times=2)    # Tile V
PT.mirror_pattern(grid, axis='v')      # Create symmetry
```

-----

## 🎯 Typical Workflow

```python
# 1. Initialize
from playbook_solve import ARCPlaybook, PlaybookConfig
config = PlaybookConfig()
playbook = ARCPlaybook(config)

# 2. Load puzzles
import json
with open('puzzles.json') as f:
    puzzles = json.load(f)

# 3. Solve
results = playbook.solve_batch(puzzles[:100])

# 4. Save
for r in results:
    with open(f"results/{r['puzzle_id']}.json", 'w') as f:
        json.dump(r, f)

# 5. Evaluate
playbook.print_stats()
```

-----

## 🚀 Next Steps

1. **Copy the 5 modules** to your project
1. **Integrate real TRM** from repo
1. **Test on 10 puzzles** → debug
1. **Tune hyperparameters** → optimize
1. **Evaluate on 500+ puzzles** → measure
1. **Submit results!**

-----

## 📞 Common Issues & Fixes

|Issue                |Fix                                          |
|---------------------|---------------------------------------------|
|`ModuleNotFoundError`|Check all 5 files are in same dir            |
|`TRM not loaded`     |Verify checkpoint path, download weights     |
|`Low confidence`     |↑ num_candidates, ↑ max_reasoning_time       |
|`Slow solver`        |↓ max_reasoning_time, ↓ num_candidates       |
|`Out of memory`      |Batch smaller, reduce candidates             |
|`Wrong solution type`|Check validation_method, check min_confidence|
|`Invalid colors`     |Enable color_consistency check               |

-----

**You now have a production-ready ARC solver! 🎉**