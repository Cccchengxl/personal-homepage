# Latest papers for 程旭丽

Updated: 2026-12-18T03:43:10.680375+00:00
Window: last 14 days

## Notes

- arXiv query failed for 机器学习分子动力学模拟与热力学性质: HTTP Error 429: Unknown Error
- 机器学习分子动力学模拟与热力学性质 kept previous papers because the current query returned 0 results.
- arXiv query failed for 凝聚态物理强关联体系和多铁性质: HTTP Error 429: Unknown Error
- 凝聚态物理强关联体系和多铁性质 kept previous papers because the current query returned 0 results.

## 机器学习分子动力学模拟与热力学性质

### 1. Machine-Learning Interatomic Potentials for Heavy-Element Adsorption: Hg on Graphene as a First Step Toward Superheavy Elements

- Source: arXiv
- Date: 2026-12-15T11:12:07Z
- Venue: cond-mat.mtrl-sci
- Authors: Shiladitya Karmakar, Miroslav Iliaš, Dipayan Sen
- Link: https://arxiv.org/abs/2612.24245v1
- Score: 17.0
- Match: 摘要匹配 DeepMD; 摘要匹配 DeePMD-kit; 最近 3 天发布

**中文摘要：** 预训练的通用机器学习原子间势 (MLIP) 对重元素和超重元素 (SHE) 的覆盖率很差，而适合此类元素的 DFT 赝势也仍然很少。这激励了有针对性的、范围狭窄的 MLIP 的开发，这些 MLIP 在精心策划的小型数据集上从头开始训练。第一步，我们使用石墨烯上的单个 Hg 吸附原子作为测试系统，从头开始构建并验证 Hg（较轻的铍 12 族同系物）的 MLIP 工作流程。 参考数据使用 Quantum ESPRESSO 在 PBE+D4 级别计算，再现全电子结果的位点排序。七种代表性架构，即 GAP、DeePMD-kit、ALIGNN-FF、NequIP、Allegro、MACE 和 SevenNet，在狭窄的 81 帧数据集上从头开始训练，并使用可比较的协议进行评估。所有势能将吸附几何形状再现到 0.05 Å 以内，而吸附能量偏差高达 55 meV。扩散可追溯到解离极限的稀疏采样，而不是架构。 因此，对于弱结合的重元素吸附物，参考数据中解吸坐标的覆盖范围比模型的选择更重要。公开可用的工作流程为 SHE 开发有针对性的 MLIP 提供了一个经过验证的起点。
**讨论重点：** 第一步，我们使用石墨烯上的单个 Hg 吸附原子作为测试系统，从头开始构建并验证 Hg（较轻的铍 12 族同系物）的 MLIP 工作流程。因此，对于弱结合的重元素吸附物，参考数据中解吸坐标的覆盖范围比模型的选择更重要。 结合关键词看，阅读时应重点关注DeepMD、DeePMD-kit相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 2. FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces

- Source: arXiv
- Date: 2026-12-15T06:20:56Z
- Venue: cond-mat.mtrl-sci
- Authors: Taiping Hu, Runze Liu, Li Fu, Chang Han, Siyuan Liu, Tianze Zheng
- Link: https://arxiv.org/abs/2612.23832v1
- Score: 17.0
- Match: 标题匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 机器学习原子间势（MLIP）对散装材料具有相当先进的原子模拟，但其在锂离子电池固体电解质界面（SEI）中的应用仍然具有挑战性。电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。该框架针对涂抹的倒易空间电荷密度以及总能量和原子力进行端到端训练，而不需要分区衍生的原子电荷标签。 我们进一步构建了一个数据集，其中包含金属锂、锂化石墨和锂化硅阳极的超过 124,000 种界面配置，搭配涵盖 3 种常见锂盐、20 种主要电解质溶剂和 20 种添加剂的电解质配方。广泛的评估表明，FACTO-ACKS2 不仅在探索的配方空间内实现了高精度，而且还可以在长时间尺度的反应轨迹、大尺寸界面系统，甚至我们的训练集中未见过的溶剂和添加剂分子中稳健地推广。 总体而言，通过集成倒易空间电荷密度、能量和力监控，FACTO-ACKS2 能够对复杂电化学界面进行预测性、第一性原理准确的模拟，同时保持明确的电子保真度。
**讨论重点：** 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。 电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 3. CatHamIP: A Unified Machine Learning Interatomic Potential and Electronic Hamiltonian Model for Heterogeneous Catalysis

- Source: arXiv
- Date: 2026-12-14T03:10:36Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci, physics.chem-ph
- Authors: Taishiro Wakamiya, Atsushi Ishikawa
- Link: https://arxiv.org/abs/2612.21401v1
- Score: 16.0
- Match: 标题匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 在表面测试结构上，CatHamIP 预测吸附能、能带能量和 d 能带中心的准确度接近两个单独训练的独立模型，一个仅针对能量、力和应力，另一个针对哈密顿矩阵和磁矩。它还再现了金属和合金的吸附能与 d 带中心之间众所周知的相关性。对于 Cu(111) 上的 H$_2$ 解离吸附，相对于气相 H$_2$ 和清洁表面的活化能与沿反应路径的 DFT 计算非常吻合。 从预测的哈密顿矩阵获得的 H$_2$ 反键 $σ^*$ 轨道的占据在过渡态之前急剧增加，如 DFT 中那样，从电子结构角度捕获了 H--H 键的弱化和裂解。在 Co(0001) 上 O 的分子动力学中，O 键合 Co 原子的 d 能带交换分裂与 Co--O 距离呈正相关，再次再现了 DFT 结果。 CatHamIP 使电子结构分析能够直接集成到几何优化、反应路径搜索和分子动力学模拟中。
**讨论重点：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 4. TurboMACE: Fast and Memory-Efficient Inference for MACE Interatomic Potentials

- Source: arXiv
- Date: 2026-12-10T00:30:28Z
- Venue: cond-mat.mtrl-sci
- Authors: Oskar G. Soulas, Louie Slocombe, George E. H. Smith, David O. Scanlon
- Link: https://arxiv.org/abs/2612.15932v1
- Score: 15.0
- Match: 摘要匹配 MACE potential; 标题匹配 MACE interatomic potential; 近两周发布

**中文摘要：** 机器学习的原子间势可以在超出标准方法的长度和时间尺度上接近密度泛函理论的准确性。通过合适的训练数据，他们可以描述从溶剂化蛋白质到界面以及结晶或无序固体的系统。然而，即使具有训练有素的潜力，评估每一步的力所需的时间和内存也会限制模拟可以达到的程度。 在这里，我们推出 TurboMACE，这是一种用于经过训练的 MACE 势的推理引擎，它允许在单个 GPU 上快速模拟包含数百万个原子的系统，从而极大地突破了规模的界限。该引擎预先计算与距离相关的相互作用，为角度相互作用生成特定于模型的代码，并在连续的原子组之间重用内存。批处理和平铺还可以在 ASE 和 i-PI 工作流程中更好地利用 GPU，从而实现大规模核量子模拟。 在 32 珠水模拟中，原生珠批量处理的吞吐量是测试的最快 i-PI 设置的 14.5 倍。对于 SrTiO3 测试系统，在一张 A100 80 GB 卡和 65.89 GB 固定主机内存上，TurboMACE 完成了对 2574 万个原子的连续三个能量、力和应力评估，这是相同标准下平铺 Symmetrix-XL 处理的原子数量的 2.9 倍。相比之下，mace-torch 加速的 cuEquivariance 仅达到 61,000 个原子。通过更有效地使用计算资源，TurboMACE 可以实现更大的系统。 与此同时，更快的力计算使研究人员能够在相同的计算预算内在更长的物理时间内跟踪原子运动。
**讨论重点：** 在这里，我们推出 TurboMACE，这是一种用于经过训练的 MACE 势的推理引擎，它允许在单个 GPU 上快速模拟包含数百万个原子的系统，从而极大地突破了规模的界限。机器学习的原子间势可以在超出标准方法的长度和时间尺度上接近密度泛函理论的准确性。 结合关键词看，阅读时应重点关注MACE 势函数、MACE interatomic potential相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 5. Revisiting delta-learning for reliable adaptation of universal interatomic potentials

- Source: arXiv
- Date: 2026-12-15T05:42:01Z
- Venue: cond-mat.mtrl-sci, physics.chem-ph
- Authors: Wenwen Li, Nontawat Charoenphakdee, Yuta Tsuboi, So Takamoto
- Link: https://arxiv.org/abs/2612.23782v1
- Score: 13.0
- Match: 摘要匹配 MACE potential; 最近 3 天发布

**中文摘要：** 适应通用的机器学习原子间势需要原子模拟中的准确预测和可靠的行为。在这里，我们重新审视增量学习作为一种简单的适应策略，为冻结的预训练 MACE 潜力添加独立的轻量级矩张量校正。我们通过跨越液态水的热力学和传输特性、钨中的缺陷和位错行为以及二氧化硅中的状态方程和相变的基准，将这种方法与五种微调策略进行比较。 Delta 学习在这些不同的应用程序中实现了具有竞争力的准确性。增量学习和基于重放的微调都成功完成了所有测试计算，而其他策略尽管改进了保留的预测误差，但在某些模拟设置中表现出不稳定或收敛困难。对故障路径的分析进一步表明，增量学习可以保留基础模型在适应数据之外的物理合理的能量响应。 这些结果将轻量级增量学习确立为强大的实用基线，将预测准确性与模拟可靠性结合起来，而无需预训练数据重放。他们还证明了通过应用程序级属性和模拟结果以及保留的错误来评估适应潜力的重要性。
**讨论重点：** 我们通过跨越液态水的热力学和传输特性、钨中的缺陷和位错行为以及二氧化硅中的状态方程和相变的基准，将这种方法与五种微调策略进行比较。在这里，我们重新审视增量学习作为一种简单的适应策略，为冻结的预训练 MACE 潜力添加独立的轻量级矩张量校正。 结合关键词看，阅读时应重点关注MACE 势函数相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 6. High-Dimensional Neural Network Potentials for Silicon/Graphene Interfaces, Graphene, and Bulk Silicon

- Source: arXiv
- Date: 2026-12-11T05:07:16Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Rumana Hasan, Dibakar Datta
- Link: https://arxiv.org/abs/2612.19205v1
- Score: 13.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 不同材料之间的界面决定着许多功能器件的结构、机械和传输特性。硅/石墨烯异质结构在能量存储方面很有前景，因为石墨烯可以提供机械限制和导电路径，同时适应硅的结构变化。 然而，它们的原子学描述具有挑战性：界面区域结合了无序硅、石墨碳、晶格缺陷以及异质硅-碳和范德华相互作用，而密度泛函理论（DFT）虽然准确，但仅限于小系统和短时间尺度。为了解决这个问题，我们开发了三种基于原子中心对称函数的高维神经网络势（HDNNP），用于非晶硅/石墨烯界面、石墨烯和块体硅，并在 DFT 和从头算分子动力学参考数据上进行训练。 数据集分别包含 4811、5346 和 4200 个配置，在 300 到 1600 K 之间采样。顺序五阶段超参数筛选揭示了系统相关的最佳角度指数、对称函数缩放、截止函数和半径以及卡尔曼滤波器参数。这些势能分别达到能量的 0.989、0.724 和 4.268 meV/atom 的测试均方根误差，以及力的 155.0、66.2 和 128.2 meV $Å^{-1}$ 的测试均方根误差，具有较小的泛化差距。 对独立结构的验证表明，参考数据中表示局部环境的配置保留了测试级精度，而多层石墨烯、双界面和训练数据中不存在的新缺陷组合会出现较大偏差。这些结果为参考域内接近 DFT 精度的大规模原子模拟奠定了基础，并表明可以通过扩展参考数据集而不修改网络架构来改进 HDNNP。
**讨论重点：** 为了解决这个问题，我们开发了三种基于原子中心对称函数的高维神经网络势（HDNNP），用于非晶硅/石墨烯界面、石墨烯和块体硅，并在 DFT 和从头算分子动力学参考数据上进行训练。硅/石墨烯异质结构在能量存储方面很有前景，因为石墨烯可以提供机械限制和导电路径，同时适应硅的结构变化。 结合关键词看，阅读时应重点关注神经网络势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 7. Evaluating foundational machine learning interatomic potentials on solid-state surface thermodynamics

- Source: arXiv
- Date: 2026-12-10T22:58:00Z
- Venue: cond-mat.mtrl-sci
- Authors: Kyle Noordhoek, Christopher Akiki, Armand J. Lannerd, Christopher J. Bartel
- Link: https://arxiv.org/abs/2612.17754v1
- Score: 13.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 基础势 (FP) 的发展通过以低几个数量级的计算成本提供接近 DFT 的精度，加速了高通量材料的设计和发现。然而，这些经过大量训练的电位在表面上的零样本可转移性仍然是一个悬而未决的问题。我们对 MACE 系列 FP 的表面热力学进行了广泛的基准测试，涉及约 2,500 种独特的本体氧化物成分、约 12,500 种独特的表面终端和约 135 万种表面配置。 研究发现，批量训练的 FP 可以很好地推广到表面能的静态估计，与 DFT 相比，平均绝对误差约为 10 meV/$\unicode{x212B}^2$。当使用 FP 弛豫非平衡表面结构时，FP 预测的势能表面和 DFT 计算的势能表面之间的差异表现为低估了 FP 弛豫表面能，但平均误差仍然很低。 除了各个表面成分的能量之外，准确的表面热力学还取决于源自相同母体结构的竞争表面结构的排名。表面稳定性的数学原理是这样的：表面成分的微小变化会放大小的解理能误差。对于此处测试的 FP，发现竞争表面之间的转变化学势误差约为 1 eV，导致预测的转变温度和氧压存在较大误差。 相反，当 FP 的任务是对化学计量表面重建进行排名时（其中稳定性仅取决于固定组成的相对裂解能），FP 会以高保真度保留 DFT 计算的相对能量排名。这些结果证实了 FP 作为低成本高通量筛选工具的直接效用，但强调了准确的表面相变预测所需的非常高的精度。
**讨论重点：** 基础势 (FP) 的发展通过以低几个数量级的计算成本提供接近 DFT 的精度，加速了高通量材料的设计和发现。我们对 MACE 系列 FP 的表面热力学进行了广泛的基准测试，涉及约 2,500 种独特的本体氧化物成分、约 12,500 种独特的表面终端和约 135 万种表面配置。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 8. Using machine learning to determine the effect of long-range electrostatics on the ferroelectric transition in BaTiO$_3$

- Source: arXiv
- Date: 2026-12-14T08:51:39Z
- Venue: cond-mat.mtrl-sci
- Authors: Mohamed Abdelilah Fadla, Miryam Arredondo, David M. Wilkins, Gareth A. Tribello
- Link: https://arxiv.org/abs/2612.21778v1
- Score: 12.0
- Match: 摘要匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 通过使用密度泛函理论计算和 PBEsol 泛函计算 BaTiO$_3$ 配置的能量、力和应力，训练了一系列机器学习原子间势 (MLIP)。这些势具有不同的有效相互作用半径，有些还包括静电相互作用的明确描述。使用这些势进行的元动力学计算表明，该材料的四方相和立方相之间的转变温度取决于势的选择。 特别是，没有显式静电的最短范围电势预测的 $T_\mathrm{C}$ 值比较长范围电势预测的值低大约 55 K。这一结果令人惊讶，因为短程电势似乎可以非常准确地再现小型模拟单元中的能量和力。然而，在我们所有的模拟中，强烈的针状相关性会导致偶极子在端到端链中排列，并在立方相中持续存在。这些相关性对 $T_\mathrm{C}$ 的值引入了显着的有限尺寸效应。 然而，最关键的是，未明确包含静电相互作用并因此低估 $T_\mathrm{C}$ 的电势这样做是因为与破坏这些链相关的能量被低估了。
**讨论重点：** 这些相关性对 $T_\mathrm{C}$ 的值引入了显着的有限尺寸效应。这些势具有不同的有效相互作用半径，有些还包括静电相互作用的明确描述。 结合关键词看，阅读时应重点关注机器学习原子间势相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 9. Persistent Water-Starved Hydronium States Accompany Slow Grotthuss Hopping in HCl/NaCl Water-Ethanol Electrolytes

- Source: arXiv
- Date: 2026-12-12T17:20:49Z
- Venue: cond-mat.mtrl-sci, cond-mat.soft, physics.chem-ph
- Authors: Vishwajit Rajesh, Shiladitya Sengupta, Nandlal Pingua
- Link: https://arxiv.org/abs/2612.20132v1
- Score: 11.0
- Match: 摘要匹配 MACE potential; 最近 3 天发布

**中文摘要：** Grotthuss 机制通过重组氢键网络来传输多余的质子，但其对水-乙醇电解质中局部溶剂化变化和离子缔合的响应仍未完全解决。我们使用分子动力学模拟水-乙醇细胞，$[\mathrm{HCl}]=[\mathrm{NaCl}]\approx 0.79$ - $0.92\ \mathrm{M}$，并在三轮主动学习中将等变 MACE 电位微调到 revPBE-D3 数据。 验证包括保留结构、模型轨迹的 84 个 DFT 单点、缺水水合氢环境的 34 个目标 DFT 单点以及沿冷冻水到乙醇转移坐标的 99 个 DFT 点。 在 $x_{\mathrm{EtOH}}=0$ - $0.7301$ 中，用 45 个轨迹采样（每个组合物有 8 个单质子细胞和 1 个四质子细胞），平均水到水跳跃率从每个质子 $1.64\pm 0.05$ 下降到 $0.59\pm 0.22$ ps$^{-1}$（四质子细胞： $1.45$ 至 $0.54$ ps$^{-1}$)，约2.8倍；由于高乙醇细胞是双峰的，因此有限样本的减速范围可能为 1.7 倍到 8 倍。宿主与氯化物接触的时间分数从 $0.05\pm 0.01$ 上升到 $0.62\pm 0.12$，并且水合氢第一壳将水（3.2 到 0.7 个邻居）交换为乙醇（0 到 1.6）。 在 $x_{\mathrm{EtOH}}=0.7301$ 时，所有移动细胞保留大约一个或多个第一层水，而几乎被困住的细胞仍然持续缺水，平均最多 0.4；单独接触氯化物并不能将它们分开。由于水到水的跳跃需要附近的水接受体，因此该关系的低水端是部分定义的，并且数据无法确定接触是否会导致水损失。乙醇仅短暂地承载质子（乙醇最高时的时间为 $0.12\pm 0.05$）。
**讨论重点：** 验证包括保留结构、模型轨迹的 84 个 DFT 单点、缺水水合氢环境的 34 个目标 DFT 单点以及沿冷冻水到乙醇转移坐标的 99 个 DFT 点。我们使用分子动力学模拟水-乙醇细胞，$[\mathrm{HCl}]=[\mathrm{NaCl}]\approx 0.79$ - $0.92\ \mathrm{M}$，并在三轮主动学习中将等变 MACE 电位微调到 revPBE-D3 数据。 结合关键词看，阅读时应重点关注MACE 势函数相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 10. Finite-Temperature Potential Energy Surfaces for Universal Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-09T08:48:29Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Abhishek Ojha, Hafijullah Rajaullah Khan, Shubham Sharma, Michael Wolloch, Ferenc Karsai, Martijn Marsman
- Link: https://arxiv.org/abs/2612.14588v1
- Score: 11.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 通用机器学习原子间势 (uMLIP) 在密度泛函理论 (DFT) 计算的大型数据库上进行训练，这些数据库以松弛结构为主。根据此类数据训练的 uMLIP 低估了原子远离平衡的力，这种效应称为潜在软化。有限温度配置可以减少这种软化，可以通过随机扰动原子或从数百万个分子动力学 (MD) 步骤中选择快照来获得。 在这项工作中，我们展示了 MD 采样可以被每种材料的单一配置所取代，这是我们使用一次性冻结声子方法生成的。每种材料的原子在根据其自身声子谱设定的温度下立即沿所有声子模式位移。使用这种方法，我们构建了 FiTPES 数据集，并在其上从头开始训练 MACE 模型。为了说明其在材料发现中的用途，我们在生成模型 MatterGen 的非松弛结构上测试了该模型，并将其与 MatPES 模型（一个在 MD 采样配置上微调的模型）进行了比较。 我们发现这两个模型在能量、力和应力方面具有相当的精度，将大多数结构松弛到 DFT 最小值并再现 DFT 振动频率。 FiTPES 模型在每种材料的单一配置上从头开始训练后达到了这种精度，从而能够快速生成 uMLIP 的训练数据。
**讨论重点：** 使用这种方法，我们构建了 FiTPES 数据集，并在其上从头开始训练 MACE 模型。在这项工作中，我们展示了 MD 采样可以被每种材料的单一配置所取代，这是我们使用一次性冻结声子方法生成的。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

## 凝聚态物理强关联体系和多铁性质

### 1. CrB4: An Ambient-Pressure Candidate for Unconventional Superconductivity Promoted by Altermagnetic Spin Fluctuations

- Source: arXiv
- Date: 2026-12-14T11:55:38Z
- Venue: cond-mat.supr-con, cond-mat.mtrl-sci
- Authors: Shu-Xiang Qiao, Peng-Jie Guo, Yi-Yan Wang, Ze-Feng Gao, Miao Gao, Zhong-Yi Lu
- Link: https://arxiv.org/abs/2612.22064v1
- Score: 34.0
- Match: 标题匹配 unconventional superconductivity; 摘要匹配 altermagnetism; 标题匹配 altermagnetic; 标题匹配 altermagnet

**中文摘要：** 寻找新的非常规超导体仍然是凝聚态物理学的中心主题。最近，交变磁性——一种结合了铁磁体的自旋分裂特性和反铁磁体的零净磁化强度的磁相——在理论上被提出并在实验上建立，提出了交变磁自旋涨落是否可以促进非常规超导的重要问题。 尽管这种机制已经在 Lieb 晶格模型和高压 MnB4 中得到了探索，但识别出一种真正的材料，可以在环境压力下通过交磁自旋涨落促进超导性仍然是一个重大挑战。在这里，我们确定斜方 CrB4 是一种有前途的环境压力候选材料。第一性原理计算揭示了晶胞内的交变磁不稳定性。 基于材料特定的二铬、八轨道万尼尔哈密顿量，我们发现裸多轨道磁化率主要有利于晶胞内交错磁通道，同时在有限动量下保留大量重量。相应的线性化超导间隙方程将偶宇称自旋单重态配对不稳定性识别为竞争自旋三重态通道上的主导通道。短程交换相互作用的互补投影进一步将 Ag 扩展 s 波状态识别为最有可能的主导配对状态。 因此，我们的研究结果强调了已经以单晶形式合成的 CrB4 作为一种实验上可访问且有前途的环境压力平台，用于探索交磁自旋涨落促进的非常规超导性。
**讨论重点：** 尽管这种机制已经在 Lieb 晶格模型和高压 MnB4 中得到了探索，但识别出一种真正的材料，可以在环境压力下通过交磁自旋涨落促进超导性仍然是一个重大挑战。最近，交变磁性——一种结合了铁磁体的自旋分裂特性和反铁磁体的零净磁化强度的磁相——在理论上被提出并在实验上建立，提出了交变磁自旋涨落是否可以促进非常规超导的重要问题。 结合关键词看，阅读时应重点关注非常规超导、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Wide-field two-colour magneto-optical microscopy of altermagnetic domains in α-MnTe

- Source: arXiv
- Date: 2026-12-14T22:26:29Z
- Venue: cond-mat.mtrl-sci, physics.optics
- Authors: Oliver J. Amin, Michal Hubert, Elisa M. Dawa, Ivan Soldatov, Jan Dzian, Alfred Dal Din
- Link: https://arxiv.org/abs/2612.23394v1
- Score: 27.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 摘要匹配 altermagnetic materials; 最近 3 天发布

**中文摘要：** 交替磁体将补偿磁序与电子结构的时间反转对称性破缺相结合，尽管净磁化强度消失，但仍能实现通常与铁磁体相关的电学和光学响应。解决它们的真实空间磁序对于开发用于可扩展自旋电子技术的交变磁材料至关重要。磁光显微镜的最新进展为实验室设置中的交变磁域成像开辟了一条可行的途径。 然而，现有技术缓慢的逐点扫描限制了扩展磁性配置的单次捕获。在这里，我们展示了一种对称分辨的宽视场光学显微镜技术，用于对薄膜 $α$-MnTe 中的定向和时间反转域进行成像。将照明调整到极磁光光谱的相反符号极值，可以在宽视场中产生微观交变磁态的差分对比度快照。 在约束尼尔矢量轴的光刻光栅中，制备宏观均匀区域（${>100 \times 80 \text{ }μ\text{m}^2}$），并通过 ${\pm 80}$ mT 面外磁场中的热循环进行可逆切换。在磁态时间反转下分离奇数和偶数的贡献分离出克尔和沃伊特分量，分别解析交变磁序的符号和尼尔矢量相对于光偏振的方向。 我们的研究结果为高通量、多状态交变磁域成像建立了一个可行的平台，为实时表征和设备相关研究开辟了一条途径。
**讨论重点：** 交替磁体将补偿磁序与电子结构的时间反转对称性破缺相结合，尽管净磁化强度消失，但仍能实现通常与铁磁体相关的电学和光学响应。解决它们的真实空间磁序对于开发用于可扩展自旋电子技术的交变磁材料至关重要。 结合关键词看，阅读时应重点关注交变磁性、交变磁性材料相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. From Altermagnetic Multipoles to Charge and Pairing Order

- Source: arXiv
- Date: 2026-12-14T16:23:35Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci, cond-mat.quant-gas
- Authors: Ludovica Zullo, Kirill Parshukov, Andreas P. Schnyder, Giorgio Sangiovanni, Lorenzo Del Re
- Link: https://arxiv.org/abs/2612.22615v1
- Score: 27.0
- Match: 摘要匹配 Hubbard model; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体表现出具有明显空间对称性的初级尼尔级和次级磁级的层次结构。这种非常规结构是磁性所特有的，还是可以推广到其他类型的自发对称破缺相？我们通过二维哈伯德模型的 Shiba 变换来解决这个问题，该模型的二次磁序具有 d 波对称性。 值得注意的是，该映射产生均匀的 s 波配对，并伴有交错的 d 波分量，或具有二次电荷多极的电荷密度波阶，具体取决于尼尔矢量方向。我们的对称性分析建立了这些对应关系，并显示了狄拉克穿越和自旋轨道引起的拓扑间隙如何延续到双光谱。除了当前的模型之外，我们与交流磁体的基于对称的链接为寻找具有电荷层次结构和配对顺序的材料开辟了一条新途径。
**讨论重点：** 除了当前的模型之外，我们与交流磁体的基于对称的链接为寻找具有电荷层次结构和配对顺序的材料开辟了一条新途径。我们通过二维哈伯德模型的 Shiba 变换来解决这个问题，该模型的二次磁序具有 d 波对称性。 结合关键词看，阅读时应重点关注Hubbard 模型、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 4. Vortex fractionalization in altermagnetic superconductors

- Source: arXiv
- Date: 2026-12-14T23:23:51Z
- Venue: cond-mat.supr-con, cond-mat.str-el
- Authors: M. Franz
- Link: https://arxiv.org/abs/2612.23445v1
- Score: 24.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 半量子涡旋是多组分超导体的部分拓扑缺陷，但总体而言，相对于传统涡旋，它们通常在能量上不受欢迎。我们证明，交变磁电子结构为涡旋分裂提供了一种内在机制，使得半量子涡旋在自旋三重态交变磁超导体磁相图的大部分区域上保持热力学稳定。在非相对论极限中，$d$波交替磁体支持两个无法锁相的等自旋三重态凝聚体。 两种凝聚体的正交各向异性在几何上阻碍了共同的涡晶格，而自旋涨落则产生了组分间的安德烈夫-巴什金阻力。具有微观导出系数的金兹堡-朗道理论表明，这些效应可以稳定强 II 型块体材料中 $H_{c2}$ 附近以及薄膜中毫特斯拉场的分裂半量子涡晶格，包括不相称晶格和条状晶体。 阻力的符号由费米表面拓扑控制：封闭的费米表面有利于分离的半量子涡旋，而开放的费米表面将它们结合成复合涡旋。相同的利夫希茨跃迁将每个凝聚态的陈数从 $\pm1$ 更改为 0，因此阻力有利于分离半量子涡旋的状态也是孤立半量子涡旋与马约拉纳零模式结合的状态。 由此产生的相在扫描隧道显微镜、扫描磁力测量和小角度中子散射中具有独特的特征，包括其方向揭示其自旋的涡核形状。
**讨论重点：** 半量子涡旋是多组分超导体的部分拓扑缺陷，但总体而言，相对于传统涡旋，它们通常在能量上不受欢迎。我们证明，交变磁电子结构为涡旋分裂提供了一种内在机制，使得半量子涡旋在自旋三重态交变磁超导体磁相图的大部分区域上保持热力学稳定。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Floquet engineering of Chern topology in altermagnetic mirror Chern insulators

- Source: arXiv
- Date: 2026-12-14T11:59:57Z
- Venue: cond-mat.mes-hall
- Authors: Mohammad Shafiei, Hosein Cheraghchi, Milorad V. Milošević
- Link: https://arxiv.org/abs/2612.22071v1
- Score: 24.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 我们研究了高频非谐振驱动下二维互变磁镜陈绝缘体中陈拓扑的 Floquet 工程。使用单层 Tc$_2$Cl$_2$O 作为代表性系统，我们确定了两种不同的间隙闭合机制：有效自旋轨道耦合的偏振相关反转，它反转了韦尔衍生谷的拓扑质量，以及重正化质量的崩溃，驱动了韦尔衍生谷的合并和间隙。 该驱动器打破了强制相反扇区陈数的对称性，允许不等价的 Floquet 重整化和扇区相关转换，同时保留镜像扇区解耦。因此，增加驱动幅度会产生一系列具有不同总陈数和镜像陈数的 Floquet 相位，而感应陈数的符号由入射光的螺旋度控制。我们进一步表明，这些拓扑转变伴随着横向霍尔响应的特征变化。 我们的结果证明了非谐振光的偏振、频率和振幅如何控制交变磁系统中镜扇区之间陈氏拓扑的重新分布。
**讨论重点：** 我们研究了高频非谐振驱动下二维互变磁镜陈绝缘体中陈拓扑的 Floquet 工程。使用单层 Tc$_2$Cl$_2$O 作为代表性系统，我们确定了两种不同的间隙闭合机制：有效自旋轨道耦合的偏振相关反转，它反转了韦尔衍生谷的拓扑质量，以及重正化质量的崩溃，驱动了韦尔衍生谷的合并和间隙。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 6. Steady state of bias-driven correlated altermagnets

- Source: arXiv
- Date: 2026-12-15T08:40:58Z
- Venue: cond-mat.str-el
- Authors: Sebastian Alois Fuchs, Enrico Arrigoni, Tommaso Maria Mazzocchi
- Link: https://arxiv.org/abs/2612.24015v1
- Score: 23.0
- Match: 摘要匹配 Hubbard model; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体将消失的净磁化强度与其能带结构的动量相关、非相对论性自旋分裂结合在一起。我们使用二维哈伯德模型研究了动态平均场理论中不平衡的相关交替磁体，其中依赖于亚晶格的次近邻跳跃仅从局部相互作用中产生 $d$ 波自旋分裂。相关性减小了磁隙，同时增强了交变分裂，使其超出了相同阶参数下的静态平均场值。 在垂直于平面施加的偏置电压下，产生的自旋分裂能带减小了输运间隙，从而使稳态电流超过相应的反铁磁体的稳态电流。当系统在偏压下加热时，自旋分裂比其衍生的有序参数下降得更慢，直到加热破坏介电击穿类型的一阶转变中的磁序，这伴随着磁滞回线。在此转变之上，交流磁体的电流接近反铁磁体的电流。
**讨论重点：** 我们使用二维哈伯德模型研究了动态平均场理论中不平衡的相关交替磁体，其中依赖于亚晶格的次近邻跳跃仅从局部相互作用中产生 $d$ 波自旋分裂。相关性减小了磁隙，同时增强了交变分裂，使其超出了相同阶参数下的静态平均场值。 结合关键词看，阅读时应重点关注Hubbard 模型、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 7. Néel-Controlled Interfacial Spin Chemistry in Altermagnetic Hematite

- Source: arXiv
- Date: 2026-12-14T09:57:26Z
- Venue: cond-mat.mtrl-sci
- Authors: Sahar Izadi Vishkayi, Carmine Autieri, Meysam Bagheri Tagani
- Link: https://arxiv.org/abs/2612.21866v1
- Score: 23.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体为无需宏观磁化的自旋功能提供了一个平台，但将其动量相关的自旋纹理转化为化学上可实现的自由度仍然具有挑战性。在这里，第一性原理计算和对称性分析建立了变磁赤铁矿 ($α$-Fe$_2$O$_3$) 中的面选择性界面自旋化学。化学加权投影描述符将 R 切确定为四个研究方向中最有利于保留化学相关的交变磁自旋扇区的方向。 由此产生的表面具有相反的局部自旋偏振，约为$\pm55.5\%$，尽管净光谱偏振几乎消失。在相同的吸附几何形状下，尼尔反转将氧吸附矩从大约 $-0.32$ 切换到 $+0.32~μ_{\rm B}$，同时保持可忽略不计的总磁化强度。尽管反应自由能景观相似，但在化学匹配的伙伴位点上，OH$^*$、O$^*$ 和 OOH$^*$ 中间体仍然存在相反的局域自旋极化。 对称约束的化学吸附模型合理化了奇数域吸附物自旋极化和偶数域平衡能量学之间的区别。这些发现将块体交变电子结构与局部化学功能联系起来，引入了补偿磁界面的面选择策略，并将反应性吸附物识别为潜在的尼尔级化学探针。
**讨论重点：** 这些发现将块体交变电子结构与局部化学功能联系起来，引入了补偿磁界面的面选择策略，并将反应性吸附物识别为潜在的尼尔级化学探针。对称约束的化学吸附模型合理化了奇数域吸附物自旋极化和偶数域平衡能量学之间的区别。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 8. Current Induced Magnetic Octupole in Centrosymmetric Altermagnets

- Source: arXiv
- Date: 2026-12-15T12:57:33Z
- Venue: cond-mat.mtrl-sci
- Authors: Wei Du, Xukun Feng, Jin Cao, Qian Niu, Shengyuan A. Yang, Cong Xiao
- Link: https://arxiv.org/abs/2612.24417v1
- Score: 21.0
- Match: 摘要匹配 altermagnetism; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 自旋磁性八极子最近引起了交变磁学领域的广泛关注，但如何对其进行电操纵仍然是一个严峻的挑战。由于八极子的非局域性质，如何公式化电流感应八极子是布洛赫电子理论中的一个基本问题。在这里，我们建立了布洛赫电子场校正自旋八极矩的基本公式，并揭示了潜在的能带几何起源。 基于这些结果，我们提出了中心对称交替磁体中非线性电流感应八极子的理论，重点关注反常自旋磁八极极化率的动量空间偶极子的时间反转偶响应和磁八极矩的动量空间四极子的时间反转奇效应。对称分析表明，该效应在所有磁对称类别的交流磁体中都是允许的。 将我们的理论与第一原理计算相结合，我们预测 $d$ 波交变磁体 V$_2$Te$_2$O 和 $g$ 波交变磁体 CrSb 中会产生显着的八极子。我们的工作为布洛赫电子理论增加了一个新的基础部分，为研究八极磁发电奠定了基础，并开辟了交流磁体电操纵的新途径。
**讨论重点：** 基于这些结果，我们提出了中心对称交替磁体中非线性电流感应八极子的理论，重点关注反常自旋磁八极极化率的动量空间偶极子的时间反转偶响应和磁八极矩的动量空间四极子的时间反转奇效应。由于八极子的非局域性质，如何公式化电流感应八极子是布洛赫电子理论中的一个基本问题。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 9. Enhancement of exchange interactions and spin-driven polarization at iodine vacancies in monolayer NiI$_2$

- Source: arXiv
- Date: 2026-12-15T17:37:21Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Ali Ghojavand, Eric Bousquet, Cem Sevik, Milorad V. Milošević
- Link: https://arxiv.org/abs/2612.24955v1
- Score: 20.0
- Match: 摘要匹配 multiferroic; 摘要匹配 magnetoelectric coupling; 摘要匹配 ferroelectricity; 最近 3 天发布

**中文摘要：** II 型多铁性材料的铁电性由自旋序驱动，具有本质上强的磁电耦合，但电极化程度较弱。使用单层 NiI$_2$ 作为模型系统，我们表明天然碘空位可以克服这一限制。将第一性原理计算与扩展自旋哈密顿量相结合，我们发现碘空位将 Ni $e_g$ 态拉入带隙，将邻近交换增强十五倍，并开启原始晶格中禁止的 Dzyaloshinskii-Moriya 相互作用。 这种局部重建使空位处的自旋诱发极化增加了三倍。值得注意的是，这种原子尺度的放大在宏观尺度上仍然存在，其中空位浓度从 0.15% 提高到 1.4% 使净极化增强了 44%，从而将空位密度确立为工程二维多铁性材料的控制参数。
**讨论重点：** 使用单层 NiI$_2$ 作为模型系统，我们表明天然碘空位可以克服这一限制。将第一性原理计算与扩展自旋哈密顿量相结合，我们发现碘空位将 Ni $e_g$ 态拉入带隙，将邻近交换增强十五倍，并开启原始晶格中禁止的 Dzyaloshinskii-Moriya 相互作用。 结合关键词看，阅读时应重点关注多铁性、磁电耦合、铁电性相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 10. The Kagome Heisenberg Antiferromagnet May Be a Gapped Spin Liquid: Evidence from Memory-Efficient Parallelized Tensor-Network Calculations

- Source: arXiv
- Date: 2026-12-15T17:31:02Z
- Venue: cond-mat.str-el
- Authors: Arpit Arora, Paavai Pari, Addison D. S. Richards, Paul Springer, Daniel Lowell, Prineha Narang
- Link: https://arxiv.org/abs/2612.24942v1
- Score: 17.0
- Match: 摘要匹配 quantum spin liquid; 摘要匹配 tensor network; 最近 3 天发布

**中文摘要：** 自旋$1/2$海森堡反铁磁体的基态是有隙的$\mathbb{Z}_2$还是无隙的U(1)狄拉克自旋液体，既是凝聚态物理的一个悬而未决的问题，也是量子模拟的试金石问题。虽然二维张量网络，例如无限投影纠缠对态 (iPEPS)，可以在不强加对称性或有限尺寸偏差的情况下模拟这些系统，但事实证明，利用完整环境优化 iPEPS 的内存过于密集，超出了较小的键维 $D$，因此通常过于近似。 我们通过对主要的角转移矩阵和完全更新收缩进行切片，然后跨多个 GPU 节点计算切片，而不引入额外的近似来消除此内存瓶颈。我们对模拟进行了高达 $D=24$ 的基准测试，与传统 iPEPS 计算相比，内存减少了 ${\sim}1000$ 倍，加速速度提高了 ${\times$ 115\times$。 使用我们高效的模拟和多达 64 个 NVIDIA GB200 GPU，我们执行了迄今为止最大的完全更新 iPEPS kagome Heisenberg 反铁磁体模拟 ($D=22$)，这比之前仅限于 $D \leq 6$ 的技术有了显着改进。值得注意的是，在 $D$ 这个扩展范围内的模拟捕获了 $D\approx10$ 处的状态重组，从 $120^\circ$ Néel 级转变为没有价键级的量子自旋液体。在 $D\ge20$ 处，我们发现相关长度几乎饱和。 根据这些特征，我们得出结论，海森堡反铁磁体基态是一种有间隙的 $\mathbb{Z}_2$ 自旋液体，相关长度为 $\approx 2$ 晶胞。这项工作表明，经典高性能计算的进步继续解决量子科学中长期存在的问题，包括那些曾经被认为对经典处理器来说难以解决的问题。
**讨论重点：** 我们对模拟进行了高达 $D=24$ 的基准测试，与传统 iPEPS 计算相比，内存减少了 ${\sim}1000$ 倍，加速速度提高了 ${\times$ 115\times$。虽然二维张量网络，例如无限投影纠缠对态 (iPEPS)，可以在不强加对称性或有限尺寸偏差的情况下模拟这些系统，但事实证明，利用完整环境优化 iPEPS 的内存过于密集，超出了较小的键维 $D$，因此通常过于近似。 结合关键词看，阅读时应重点关注量子自旋液体、张量网络相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。
