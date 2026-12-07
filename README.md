<p align="center">
  <img src="assets/banner.webp" alt="A lavender sprig beside its translucent wireframe twin" width="100%">
</p>

### Hi there 🖖

Independent research and engineering at the intersection of **artificial intelligence, cognition and ethics**.
The guiding question: *how can intelligent systems perceive, reason and act together with people — transparently and safely?*

---

#### 🧭 Focus areas

- **Multimodal AI** — combining vision, language and other signals into shared representations
- **Cognitive architectures** — memory, attention and planning as building blocks of agent behaviour
- **Agentic systems** — tool-using agents, orchestration and human-in-the-loop workflows
- **Predictive & self-supervised learning** — world models that learn structure from observation
- **Neuro-inspired computing** — ideas from neuroscience as inspiration for machine learning
- **Embodied & simulated environments** — testing behaviour in physics-based simulation
- **Human–AI interaction** — shared attention, explainability and trustworthy collaboration
- **AI safety as a system** — safety treated as a property of the whole pipeline, not a single filter
- **Quantum & interdisciplinary science** — bringing methods from physics, life and earth sciences into AI research

#### 🧰 Research toolkit

Eleven conda environments on Apple Silicon (PyTorch on Metal, MLX) — **one per field, not per project**.
Shared scientific core across the environments:
NumPy · SciPy · pandas · Polars · scikit-learn · statsmodels · SymPy · xarray · NetworkX · JupyterLab

| Environment | Field | Key libraries | Updates |
|---|---|---|:---:|
| `research-core` | AI & deep learning | PyTorch · MLX · Transformers · timm · Lightning · MLflow · Hydra | 🟢 |
| `neuro` | Brain signals, BCI, spiking & biophysical models | MNE · braindecode · BrainFlow · YASA · Nilearn · snnTorch · Norse · SpikingJelly · NIR · Brian2 · NEURON · Nengo | 🟡 |
| `kognition` | Integrated information & information dynamics | PyPhi (Φ) · copent · Nengo | 🟡 |
| `emotion` | Active inference | pymdp · JAX · PyTorch | 🟢 |
| `neurosymbolik` | Neural ↔ symbolic, probabilistic, causal, fuzzy | Pyro · ArviZ · pgmpy · LTNtorch · scikit-fuzzy · Z3 · DoWhy · causal-learn · RDFLib · Owlready2 | 🟡 |
| `quantum` | Quantum computing & quantum ML | Qiskit · Cirq · PennyLane · quimb · PyQuil · Braket · D-Wave Ocean | 🟢 |
| `medizin` | Medical imaging, physiology, clinical statistics | MONAI · TorchIO · SimpleITK · pydicom · NeuroKit2 · lifelines | 🟡 |
| `genomik` | Sequences, genomes, single-cell, phylogenetics | Biopython · pysam · pyensembl · Scanpy · AnnData · scikit-bio · DendroPy | 🟢 |
| `evolution` | Evolutionary & genetic algorithms, neuroevolution | DEAP · PyGAD · pymoo · CMA-ES · NEAT · EvoTorch · Nevergrad | 🟢 |
| `exposom` | Environment, geo, climate, knowledge graphs | GeoPandas · Rasterio · rioxarray · Cartopy · OSMnx · Meteostat · pvlib · RDFLib | 🟢 |
| `airq` | Air-quality data analysis | pandas · statsmodels · scikit-learn · SciPy · seaborn | 🔒 |

<sub>🟢 active — updated freely · 🟡 stable — single packages only, then tested · 🔒 frozen — never updated, for reproducible results</sub>

Ideas on how to organise this differently are welcome — feel free to [open an issue](https://github.com/A-I-Ethic-Dialogue/A-I-Ethic-Dialogue/issues).

#### 🔬 How we work

- **One environment per field, not per project** — new ones only where dependencies truly conflict
- **Shared building blocks become lightweight libraries**, usable in every environment
- **Results that must hold up are computed in frozen environments** — reproducibility over novelty
- **Updates are tested in clones first**, with snapshots as a safety net
- **Statements are linked to their sources** through knowledge graphs
- **Ethics and safety from the first design step** — part of the architecture, not a filter added at the end

#### 🏗️ Systems engineering

Beyond analysis, we build runtimes, simulations and interactive interfaces.

| Layer | What we work with |
|---|---|
| Runtime & tooling | TypeScript · Node.js · Python · Make · pytest · Ruff |
| Simulation & embodiment | MuJoCo · Skyfield · libRoadRunner · Three.js · React Three Fiber |
| Neural & adaptive models | PyTorch · MLX · liquid neural networks (ncps) · pymdp |
| Studied & referenced | PSI theory · MicroPsi · OpenCog Hyperon · JEPA world models · Braindecode · BrainPy · pyRiemann · PsychoPy |

#### 🧭 Where it's heading

Toward integrated architectures in which perception, world models, motivation and memory work together — embodied in simulation, auditable at every step, and bound by explicit ethical constraints.

---

<sub>Views expressed here are our own. Projects shown are experimental and for learning purposes. Methods are explored on public and open datasets.</sub>
