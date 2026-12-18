<p align="center">
  <img src="assets/banner.webp" alt="一枝薰衣草与其半透明的线框孪生体" width="100%">
</p>

<p align="center"><a href="README.md"><b>English</b></a> · <b>简体中文</b></p>

### Lysander Lumara Labs

*智能 · 生命 · 想象——探索生命的智能。*

你好 🖖

**Lysander Lumara Labs** 是一个独立研究实验室。我们在**人工智能、认知与伦理**的交汇处开展研究与工程实践，并引入生命科学与环境科学的方法，从植物模拟到空气质量研究。

核心问题：*智能系统如何与人类一同感知、推理与行动——并做到透明与安全？*

#### 🌱 首个项目

**[Astroflora 2 · 植物实验室](https://github.com/A-I-Ethic-Dialogue/astroflora-2/blob/main/README.zh-CN.md)**——一个虚拟植物实验室：在受航天研究启发的模拟生长舱中，探索薰衣草如何响应环境变化。🚧 开发中。

#### 🌫️ 空气质量研究

欢迎从事空气质量研究的同行与我们交流。我们尤其期待与在中国开展相关研究的同行分享空气质量监测、暴露评估和数据分析方面的方法，并探讨合作机会。

我们欣赏的跨学科研究范例之一：清华大学与复旦大学的团队将 368 个排放源的现场测量、化学指纹分析、毒性实验与暴露建模相结合，揭示了细颗粒物（PM₂.₅）的毒性如何因排放源而异（[*Nature*，2025](https://www.nature.com/articles/s41586-025-09158-w) · [清华大学](https://www.tsinghua.edu.cn/enven/info/1088/2370.htm)）。

---

#### 🧭 研究方向

- **多模态人工智能**——将视觉、语言及其他信号融合为共享表征
- **认知架构**——以记忆、注意与规划作为智能体行为的基本构件
- **智能体系统**——工具调用型智能体、任务编排与人在回路的工作流
- **预测与自监督学习**——从观测中习得结构的世界模型
- **类脑计算**——以神经科学的思想启发机器学习
- **具身与仿真环境**——在基于物理的仿真中检验行为
- **人机交互**——共同注意、可解释性与可信协作
- **系统层面的人工智能安全**——将安全视为整条流程的属性，而非单一的过滤器
- **量子与跨学科科学**——将物理学、生命科学与地球科学的方法引入人工智能研究

#### 🔬 工作方式

- **按领域而非按项目划分环境**——仅在依赖确有冲突时才新建
- **共用构件沉淀为轻量级库**，可在所有环境中使用
- **支撑关键结论的环境均锁定版本**，确保运行可复现
- **更新先在克隆环境中测试**，并以快照作为安全保障
- **论断通过知识图谱与其来源相关联**
- **伦理与安全始于设计的第一步**——它是架构的一部分，而非事后附加的过滤器

#### 🧰 研究工具

基于 Apple Silicon 的十一个 conda 环境（PyTorch on Metal、MLX）。
各环境共享的科学计算核心：
NumPy · SciPy · pandas · Polars · scikit-learn · statsmodels · SymPy · xarray · NetworkX · JupyterLab

| 环境 | 领域 | 核心库 |
|---|---|---|
| `research-core` | 人工智能与深度学习 | PyTorch · MLX · Transformers · timm · Lightning · MLflow · Hydra |
| `neuro` | 脑信号、脑机接口、脉冲与生物物理模型 | MNE · braindecode · BrainFlow · YASA · Nilearn · snnTorch · Norse · SpikingJelly · NIR · Brian2 · NEURON · Nengo |
| `cognition` | 整合信息与信息动力学 | PyPhi (Φ) · copent · Nengo |
| `emotion` | 主动推理 | pymdp · JAX · PyTorch |
| `neurosymbolic` | 神经符号、概率、因果与模糊推理 | Pyro · ArviZ · pgmpy · LTNtorch · scikit-fuzzy · Z3 · DoWhy · causal-learn · RDFLib · Owlready2 |
| `quantum` | 量子计算与量子机器学习 | Qiskit · Cirq · PennyLane · quimb · PyQuil · Braket · D-Wave Ocean |
| `medicine` | 医学影像、生理学与临床统计 | MONAI · TorchIO · SimpleITK · pydicom · NeuroKit2 · lifelines |
| `genomic` | 序列、基因组、单细胞与系统发育 | Biopython · pysam · pyensembl · Scanpy · AnnData · scikit-bio · DendroPy |
| `evolution` | 进化与遗传算法、神经进化 | DEAP · PyGAD · pymoo · CMA-ES · NEAT · EvoTorch · Nevergrad |
| `exposom` | 环境、地理、气候与知识图谱 | GeoPandas · Rasterio · rioxarray · Cartopy · OSMnx · Meteostat · pvlib · RDFLib |
| `airq` | 空气质量数据分析 | pandas · statsmodels · scikit-learn · SciPy · seaborn |

如果你对研究环境的组织方式有建议，欢迎提交 [GitHub Issue](https://github.com/A-I-Ethic-Dialogue/A-I-Ethic-Dialogue/issues)。

#### 🏗️ 系统工程

除分析之外，我们还构建运行时、仿真系统与交互界面。

| 层级 | 所用技术 |
|---|---|
| 运行时与工具 | TypeScript · Node.js · Python · Make · pytest · Ruff |
| 仿真与具身 | MuJoCo · Skyfield · libRoadRunner · Three.js · React Three Fiber |
| 神经与自适应模型 | PyTorch · MLX · 液态神经网络 (ncps) · pymdp |
| 研究与参考 | PSI 理论 · MicroPsi · OpenCog Hyperon · JEPA 世界模型 · Braindecode · BrainPy · pyRiemann · PsychoPy |

#### 🔭 发展方向

迈向感知、世界模型、动机与记忆协同运作的整合架构——在仿真中具身实现，每一步皆可审计，并受明确的伦理约束。

#### 🤝 我们向谁学习

按领域整理的个人、实验室与社区——他们的开放成果塑造了我们的工作：[**我们向谁学习 →**](WHO-WE-LEARN-FROM.zh-CN.md)

---

<sub>此处观点仅代表我们自己。所展示的项目均为实验性质，仅用于学习。若示例使用外部数据集，我们会注明其来源。</sub>
