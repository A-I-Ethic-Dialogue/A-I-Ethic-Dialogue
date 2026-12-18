<p align="center">
  <img src="assets/banner.webp" alt="A lavender sprig beside its translucent wireframe twin" width="100%">
</p>

<p align="center"><b>English</b> · <a href="README.zh-CN.md"><b>简体中文</b></a></p>

### Lysander Lumara Labs

*Intelligence · Life · Imagination — exploring the intelligence of life.*<br>
*智能 · 生命 · 想象——探索生命的智能。*

Hi there 🖖 · 你好

**Lysander Lumara Labs** is an independent research lab. We work at the intersection of **artificial intelligence, cognition and ethics**, and bring in methods from the life and environmental sciences, from plant simulation to air quality.<br>
**Lysander Lumara Labs** 是一个独立研究实验室。我们在**人工智能、认知与伦理**的交汇处开展研究与工程实践，并引入生命科学与环境科学的方法，从植物模拟到空气质量研究。

The guiding question: *how can intelligent systems perceive, reason and act together with people — transparently and safely?*<br>
核心问题：*智能系统如何与人类一同感知、推理与行动——并做到透明与安全？*

#### 🌱 First project · 首个项目

**[Astroflora 2 · Plant Lab](https://github.com/A-I-Ethic-Dialogue/astroflora-2)** — a virtual plant lab: in a simulated growth chamber inspired by space research, explore how lavender responds to changes in its environment. 🚧 In development.<br>
**[Astroflora 2 · 植物实验室](https://github.com/A-I-Ethic-Dialogue/astroflora-2/blob/main/README.zh-CN.md)**——一个虚拟植物实验室：在受航天研究启发的模拟生长舱中，探索薰衣草如何响应环境变化。🚧 开发中。

#### 🌫️ Air quality research · 空气质量研究

We welcome exchanges with air quality researchers, especially colleagues working in China. We're interested in sharing methods and exploring collaboration on air quality monitoring, exposure assessment and data analysis.<br>
欢迎从事空气质量研究的同行与我们交流。我们尤其期待与在中国开展相关研究的同行分享空气质量监测、暴露评估和数据分析方面的方法，并探讨合作机会。

One example of the interdisciplinary work we admire: a team from Tsinghua and Fudan University combined field measurements of 368 emission sources, chemical fingerprinting, toxicity assays and exposure modelling to show how the toxicity of fine particles (PM₂.₅) differs depending on their emission source ([*Nature*, 2025](https://www.nature.com/articles/s41586-025-09158-w) · [Tsinghua University](https://www.tsinghua.edu.cn/enven/info/1088/2370.htm)).<br>
我们欣赏的跨学科研究范例之一：清华大学与复旦大学的团队将 368 个排放源的现场测量、化学指纹分析、毒性实验与暴露建模相结合，揭示了细颗粒物（PM₂.₅）的毒性如何因排放源而异（[*Nature*，2025](https://www.nature.com/articles/s41586-025-09158-w) · [清华大学](https://www.tsinghua.edu.cn/enven/info/1088/2370.htm)）。

---

#### 🧭 Focus areas · 研究方向

- **Multimodal AI** — combining vision, language and other signals into shared representations<br>
  **多模态人工智能**——将视觉、语言及其他信号融合为共享表征
- **Cognitive architectures** — memory, attention and planning as building blocks of agent behaviour<br>
  **认知架构**——以记忆、注意与规划作为智能体行为的基本构件
- **Agentic systems** — tool-using agents, orchestration and human-in-the-loop workflows<br>
  **智能体系统**——工具调用型智能体、任务编排与人在回路的工作流
- **Predictive & self-supervised learning** — world models that learn structure from observation<br>
  **预测与自监督学习**——从观测中习得结构的世界模型
- **Neuro-inspired computing** — ideas from neuroscience as inspiration for machine learning<br>
  **类脑计算**——以神经科学的思想启发机器学习
- **Embodied & simulated environments** — testing behaviour in physics-based simulation<br>
  **具身与仿真环境**——在基于物理的仿真中检验行为
- **Human–AI interaction** — shared attention, explainability and trustworthy collaboration<br>
  **人机交互**——共同注意、可解释性与可信协作
- **AI safety as a system** — safety treated as a property of the whole pipeline, not a single filter<br>
  **系统层面的人工智能安全**——将安全视为整条流程的属性，而非单一的过滤器
- **Quantum & interdisciplinary science** — bringing methods from physics, life and earth sciences into AI research<br>
  **量子与跨学科科学**——将物理学、生命科学与地球科学的方法引入人工智能研究

#### 🔬 How we work · 工作方式

- **One environment per field, not per project** — new ones only where dependencies truly conflict<br>
  **按领域而非按项目划分环境**——仅在依赖确有冲突时才新建
- **Shared building blocks become lightweight libraries**, usable in every environment<br>
  **共用构件沉淀为轻量级库**，可在所有环境中使用
- **Environments behind results that must hold up are pinned** for reproducible runs<br>
  **支撑关键结论的环境均锁定版本**，确保运行可复现
- **Updates are tested in clones first**, with snapshots as a safety net<br>
  **更新先在克隆环境中测试**，并以快照作为安全保障
- **Statements are linked to their sources** through knowledge graphs<br>
  **论断通过知识图谱与其来源相关联**
- **Ethics and safety from the first design step** — part of the architecture, not a filter added at the end<br>
  **伦理与安全始于设计的第一步**——它是架构的一部分，而非事后附加的过滤器

#### 🧰 Research toolkit · 研究工具

Eleven conda environments on Apple Silicon (PyTorch on Metal, MLX).
Shared scientific core across the environments:
NumPy · SciPy · pandas · Polars · scikit-learn · statsmodels · SymPy · xarray · NetworkX · JupyterLab

| Environment | Field | Key libraries |
|---|---|---|
| `research-core` | AI & deep learning | PyTorch · MLX · Transformers · timm · Lightning · MLflow · Hydra |
| `neuro` | Brain signals, BCI, spiking & biophysical models | MNE · braindecode · BrainFlow · YASA · Nilearn · snnTorch · Norse · SpikingJelly · NIR · Brian2 · NEURON · Nengo |
| `cognition` | Integrated information & information dynamics | PyPhi (Φ) · copent · Nengo |
| `emotion` | Active inference | pymdp · JAX · PyTorch |
| `neurosymbolic` | Neural ↔ symbolic, probabilistic, causal, fuzzy | Pyro · ArviZ · pgmpy · LTNtorch · scikit-fuzzy · Z3 · DoWhy · causal-learn · RDFLib · Owlready2 |
| `quantum` | Quantum computing & quantum ML | Qiskit · Cirq · PennyLane · quimb · PyQuil · Braket · D-Wave Ocean |
| `medicine` | Medical imaging, physiology, clinical statistics | MONAI · TorchIO · SimpleITK · pydicom · NeuroKit2 · lifelines |
| `genomic` | Sequences, genomes, single-cell, phylogenetics | Biopython · pysam · pyensembl · Scanpy · AnnData · scikit-bio · DendroPy |
| `evolution` | Evolutionary & genetic algorithms, neuroevolution | DEAP · PyGAD · pymoo · CMA-ES · NEAT · EvoTorch · Nevergrad |
| `exposom` | Environment, geo, climate, knowledge graphs | GeoPandas · Rasterio · rioxarray · Cartopy · OSMnx · Meteostat · pvlib · RDFLib |
| `airq` | Air-quality data analysis | pandas · statsmodels · scikit-learn · SciPy · seaborn |

Ideas on how to organise this differently are welcome — feel free to [open an issue](https://github.com/A-I-Ethic-Dialogue/A-I-Ethic-Dialogue/issues).<br>
如果你对研究环境的组织方式有建议，欢迎提交 [GitHub Issue](https://github.com/A-I-Ethic-Dialogue/A-I-Ethic-Dialogue/issues)。

#### 🏗️ Systems engineering · 系统工程

Beyond analysis, we build runtimes, simulations and interactive interfaces.<br>
除分析之外，我们还构建运行时、仿真系统与交互界面。

| Layer | What we work with |
|---|---|
| Runtime & tooling | TypeScript · Node.js · Python · Make · pytest · Ruff |
| Simulation & embodiment | MuJoCo · Skyfield · libRoadRunner · Three.js · React Three Fiber |
| Neural & adaptive models | PyTorch · MLX · liquid neural networks (ncps) · pymdp |
| Studied & referenced | PSI theory · MicroPsi · OpenCog Hyperon · JEPA world models · Braindecode · BrainPy · pyRiemann · PsychoPy |

<sub>The full Chinese version of both tables is on the [简体中文](README.zh-CN.md) page.</sub>

#### 🧭 Where it's heading · 发展方向

Toward integrated architectures in which perception, world models, motivation and memory work together — embodied in simulation, auditable at every step, and bound by explicit ethical constraints.<br>
迈向感知、世界模型、动机与记忆协同运作的整合架构——在仿真中具身实现，每一步皆可审计，并受明确的伦理约束。

#### 🤝 Who we learn from · 我们向谁学习

The people, labs and communities whose open work shapes ours, grouped by field: [**Who we learn from →**](WHO-WE-LEARN-FROM.md)<br>
按领域整理的个人、实验室与社区——他们的开放成果塑造了我们的工作：[**我们向谁学习 →**](WHO-WE-LEARN-FROM.zh-CN.md)

---

<sub>Views expressed here are our own. Projects shown are experimental and for learning purposes. When our examples use external datasets, we cite their sources.<br>此处观点仅代表我们自己。所展示的项目均为实验性质，仅用于学习。若示例使用外部数据集，我们会注明其来源。</sub>
