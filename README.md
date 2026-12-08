<p align="center">
  <img src="assets/banner.webp" alt="A lavender sprig beside its translucent wireframe twin" width="100%">
</p>

### Hi there 🖖 · 你好

Independent research and engineering at the intersection of **artificial intelligence, cognition and ethics**.
The guiding question: *how can intelligent systems perceive, reason and act together with people — transparently and safely?*

---

#### 🧭 Focus areas · 研究方向

- **Multimodal AI · 多模态人工智能** — combining vision, language and other signals into shared representations
- **Cognitive architectures · 认知架构** — memory, attention and planning as building blocks of agent behaviour
- **Agentic systems · 智能体系统** — tool-using agents, orchestration and human-in-the-loop workflows
- **Predictive & self-supervised learning · 预测与自监督学习** — world models that learn structure from observation
- **Neuro-inspired computing · 类脑计算** — ideas from neuroscience as inspiration for machine learning
- **Embodied & simulated environments · 具身与仿真环境** — testing behaviour in physics-based simulation
- **Human–AI interaction · 人机交互** — shared attention, explainability and trustworthy collaboration
- **AI safety as a system · 系统化人工智能安全** — safety treated as a property of the whole pipeline, not a single filter
- **Quantum & interdisciplinary science · 量子与跨学科科学** — bringing methods from physics, life and earth sciences into AI research

#### 🔬 How we work · 工作方式

- **One environment per field, not per project** — new ones only where dependencies truly conflict
- **Shared building blocks become lightweight libraries**, usable in every environment
- **Environments behind results that must hold up are pinned** for reproducible runs
- **Updates are tested in clones first**, with snapshots as a safety net
- **Statements are linked to their sources** through knowledge graphs
- **Ethics and safety from the first design step** — part of the architecture, not a filter added at the end

#### 🧰 Research toolkit · 研究工具

Eleven conda environments on Apple Silicon (PyTorch on Metal, MLX).
Shared scientific core across the environments:
NumPy · SciPy · pandas · Polars · scikit-learn · statsmodels · SymPy · xarray · NetworkX · JupyterLab

| Environment · 环境 | Field · 领域 | Key libraries · 核心库 |
|---|---|---|
| `research-core` | AI & deep learning · 人工智能与深度学习 | PyTorch · MLX · Transformers · timm · Lightning · MLflow · Hydra |
| `neuro` | Brain signals, BCI, spiking & biophysical models · 脑信号、脑机接口、脉冲与生物物理模型 | MNE · braindecode · BrainFlow · YASA · Nilearn · snnTorch · Norse · SpikingJelly · NIR · Brian2 · NEURON · Nengo |
| `cognition` | Integrated information & information dynamics · 整合信息与信息动力学 | PyPhi (Φ) · copent · Nengo |
| `emotion` | Active inference · 主动推理 | pymdp · JAX · PyTorch |
| `neurosymbolic` | Neural ↔ symbolic, probabilistic, causal, fuzzy · 神经符号、概率、因果与模糊推理 | Pyro · ArviZ · pgmpy · LTNtorch · scikit-fuzzy · Z3 · DoWhy · causal-learn · RDFLib · Owlready2 |
| `quantum` | Quantum computing & quantum ML · 量子计算与量子机器学习 | Qiskit · Cirq · PennyLane · quimb · PyQuil · Braket · D-Wave Ocean |
| `medicine` | Medical imaging, physiology, clinical statistics · 医学影像、生理学与临床统计 | MONAI · TorchIO · SimpleITK · pydicom · NeuroKit2 · lifelines |
| `genomic` | Sequences, genomes, single-cell, phylogenetics · 序列、基因组、单细胞与系统发育 | Biopython · pysam · pyensembl · Scanpy · AnnData · scikit-bio · DendroPy |
| `evolution` | Evolutionary & genetic algorithms, neuroevolution · 进化与遗传算法、神经进化 | DEAP · PyGAD · pymoo · CMA-ES · NEAT · EvoTorch · Nevergrad |
| `exposom` | Environment, geo, climate, knowledge graphs · 环境、地理、气候与知识图谱 | GeoPandas · Rasterio · rioxarray · Cartopy · OSMnx · Meteostat · pvlib · RDFLib |
| `airq` | Air-quality data analysis · 空气质量数据分析 | pandas · statsmodels · scikit-learn · SciPy · seaborn |

Ideas on how to organise this differently are welcome — feel free to [open an issue](https://github.com/A-I-Ethic-Dialogue/A-I-Ethic-Dialogue/issues).

#### 🏗️ Systems engineering · 系统工程

Beyond analysis, we build runtimes, simulations and interactive interfaces.

| Layer · 层级 | What we work with · 所用技术 |
|---|---|
| Runtime & tooling · 运行时与工具 | TypeScript · Node.js · Python · Make · pytest · Ruff |
| Simulation & embodiment · 仿真与具身 | MuJoCo · Skyfield · libRoadRunner · Three.js · React Three Fiber |
| Neural & adaptive models · 神经与自适应模型 | PyTorch · MLX · liquid neural networks (ncps) · pymdp |
| Studied & referenced · 研究与参考 | PSI theory · MicroPsi · OpenCog Hyperon · JEPA world models · Braindecode · BrainPy · pyRiemann · PsychoPy |

#### 🧭 Where it's heading · 发展方向

Toward integrated architectures in which perception, world models, motivation and memory work together — embodied in simulation, auditable at every step, and bound by explicit ethical constraints.

#### 🤝 Who we learn from · 我们向谁学习

The people, labs and communities whose open work shapes ours, grouped by field: [**Who we learn from →**](WHO-WE-LEARN-FROM.md)

---

<sub>Views expressed here are our own. Projects shown are experimental and for learning purposes. Examples shared here use publicly available datasets.</sub>
