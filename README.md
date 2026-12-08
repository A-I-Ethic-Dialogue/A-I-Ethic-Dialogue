<p align="center">
  <img src="assets/banner.webp" alt="A lavender sprig beside its translucent wireframe twin" width="100%">
</p>

### Hi there 🖖 · 你好

Independent research and engineering at the intersection of **artificial intelligence, cognition and ethics**.
The guiding question: *how can intelligent systems perceive, reason and act together with people — transparently and safely?*

<sub>在<b>人工智能、认知与伦理</b>的交汇处开展独立研究与工程实践。<br>核心问题：<i>智能系统如何与人类一同感知、推理与行动——并做到透明与安全？</i></sub>

---

#### 🧭 Focus areas · 研究方向

- **Multimodal AI · 多模态人工智能** — combining vision, language and other signals into shared representations<br><sub>将视觉、语言及其他信号融合为共享表征</sub>
- **Cognitive architectures · 认知架构** — memory, attention and planning as building blocks of agent behaviour<br><sub>以记忆、注意与规划作为智能体行为的基本构件</sub>
- **Agentic systems · 智能体系统** — tool-using agents, orchestration and human-in-the-loop workflows<br><sub>工具调用型智能体、任务编排与人在回路的工作流</sub>
- **Predictive & self-supervised learning · 预测与自监督学习** — world models that learn structure from observation<br><sub>从观测中习得结构的世界模型</sub>
- **Neuro-inspired computing · 类脑计算** — ideas from neuroscience as inspiration for machine learning<br><sub>以神经科学的思想启发机器学习</sub>
- **Embodied & simulated environments · 具身与仿真环境** — testing behaviour in physics-based simulation<br><sub>在基于物理的仿真中检验行为</sub>
- **Human–AI interaction · 人机交互** — shared attention, explainability and trustworthy collaboration<br><sub>共同注意、可解释性与可信协作</sub>
- **AI safety as a system · 系统化人工智能安全** — safety treated as a property of the whole pipeline, not a single filter<br><sub>将安全视为整条流程的属性，而非单一的过滤器</sub>
- **Quantum & interdisciplinary science · 量子与跨学科科学** — bringing methods from physics, life and earth sciences into AI research<br><sub>将物理学、生命科学与地球科学的方法引入人工智能研究</sub>

#### 🔬 How we work · 工作方式

- **One environment per field, not per project** — new ones only where dependencies truly conflict<br><sub><b>按领域而非按项目划分环境</b>——仅在依赖确有冲突时才新建</sub>
- **Shared building blocks become lightweight libraries**, usable in every environment<br><sub><b>共用构件沉淀为轻量级库</b>，可在所有环境中使用</sub>
- **Environments behind results that must hold up are pinned** for reproducible runs<br><sub><b>支撑关键结论的环境均锁定版本</b>，确保运行可复现</sub>
- **Updates are tested in clones first**, with snapshots as a safety net<br><sub><b>更新先在克隆环境中测试</b>，并以快照作为安全保障</sub>
- **Statements are linked to their sources** through knowledge graphs<br><sub><b>论断通过知识图谱与其来源相关联</b></sub>
- **Ethics and safety from the first design step** — part of the architecture, not a filter added at the end<br><sub><b>伦理与安全始于设计的第一步</b>——它是架构的一部分，而非事后附加的过滤器</sub>

#### 🧰 Research toolkit · 研究工具

Eleven conda environments on Apple Silicon (PyTorch on Metal, MLX).
Shared scientific core across the environments:<br>
<sub>基于 Apple Silicon 的十一个 conda 环境（PyTorch on Metal、MLX），共享同一科学计算核心：</sub><br>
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

Ideas on how to organise this differently are welcome — feel free to [open an issue](https://github.com/A-I-Ethic-Dialogue/A-I-Ethic-Dialogue/issues).<br>
<sub>欢迎就环境的组织方式提出不同思路——欢迎提交 issue。</sub>

#### 🏗️ Systems engineering · 系统工程

Beyond analysis, we build runtimes, simulations and interactive interfaces.<br>
<sub>除分析之外，我们还构建运行时、仿真系统与交互界面。</sub>

| Layer · 层级 | What we work with · 所用技术 |
|---|---|
| Runtime & tooling · 运行时与工具 | TypeScript · Node.js · Python · Make · pytest · Ruff |
| Simulation & embodiment · 仿真与具身 | MuJoCo · Skyfield · libRoadRunner · Three.js · React Three Fiber |
| Neural & adaptive models · 神经与自适应模型 | PyTorch · MLX · liquid neural networks (ncps) · pymdp |
| Studied & referenced · 研究与参考 | PSI theory · MicroPsi · OpenCog Hyperon · JEPA world models · Braindecode · BrainPy · pyRiemann · PsychoPy |

#### 🧭 Where it's heading · 发展方向

Toward integrated architectures in which perception, world models, motivation and memory work together — embodied in simulation, auditable at every step, and bound by explicit ethical constraints.<br>
<sub>迈向感知、世界模型、动机与记忆协同运作的整合架构——在仿真中具身实现，每一步皆可审计，并受明确的伦理约束。</sub>

#### 🤝 Who we learn from · 我们向谁学习

The people, labs and communities whose open work shapes ours, grouped by field: [**Who we learn from →**](WHO-WE-LEARN-FROM.md)<br>
<sub>按领域整理的个人、实验室与社区——他们的开放成果塑造了我们的工作：</sub>[<sub><b>我们向谁学习 →</b></sub>](WHO-WE-LEARN-FROM.md)

---

<sub>Views expressed here are our own. Projects shown are experimental and for learning purposes. Examples shared here use publicly available datasets.<br>此处观点仅代表我们自己。所展示的项目均为实验性质，仅用于学习。此处分享的示例均使用公开数据集。</sub>
