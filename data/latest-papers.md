# Latest papers for 程旭丽

Updated: 2026-12-21T03:43:17.664910+00:00
Window: last 14 days

## Notes

- arXiv query failed for 机器学习分子动力学模拟与热力学性质: HTTP Error 429: Unknown Error
- 机器学习分子动力学模拟与热力学性质 kept previous papers because the current query returned 0 results.
- arXiv query failed for 凝聚态物理强关联体系和多铁性质: The read operation timed out
- 凝聚态物理强关联体系和多铁性质 kept previous papers because the current query returned 0 results.

## 机器学习分子动力学模拟与热力学性质

### 1. FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces

- Source: arXiv
- Date: 2026-12-15T06:20:56Z
- Venue: cond-mat.mtrl-sci
- Authors: Taiping Hu, Runze Liu, Li Fu, Chang Han, Siyuan Liu, Tianze Zheng
- Link: https://arxiv.org/abs/2612.23832v1
- Score: 14.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 机器学习原子间势（MLIP）对散装材料具有相当先进的原子模拟，但其在锂离子电池固体电解质界面（SEI）中的应用仍然具有挑战性。电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。该框架针对涂抹的倒易空间电荷密度以及总能量和原子力进行端到端训练，而不需要分区衍生的原子电荷标签。 我们进一步构建了一个数据集，其中包含金属锂、锂化石墨和锂化硅阳极的超过 124,000 种界面配置，搭配涵盖 3 种常见锂盐、20 种主要电解质溶剂和 20 种添加剂的电解质配方。广泛的评估表明，FACTO-ACKS2 不仅在探索的配方空间内实现了高精度，而且还可以在长时间尺度的反应轨迹、大尺寸界面系统，甚至我们的训练集中未见过的溶剂和添加剂分子中稳健地推广。 总体而言，通过集成倒易空间电荷密度、能量和力监控，FACTO-ACKS2 能够对复杂电化学界面进行预测性、第一性原理准确的模拟，同时保持明确的电子保真度。
**讨论重点：** 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。 电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 2. Machine-Learning Interatomic Potentials for Heavy-Element Adsorption: Hg on Graphene as a First Step Toward Superheavy Elements

- Source: arXiv
- Date: 2026-12-15T11:12:07Z
- Venue: cond-mat.mtrl-sci
- Authors: Shiladitya Karmakar, Miroslav Iliaš, Dipayan Sen
- Link: https://arxiv.org/abs/2612.24245v1
- Score: 13.0
- Match: 摘要匹配 DeepMD; 摘要匹配 DeePMD-kit; 近两周发布

**中文摘要：** 预训练的通用机器学习原子间势 (MLIP) 对重元素和超重元素 (SHE) 的覆盖率很差，而适合此类元素的 DFT 赝势也仍然很少。这激励了有针对性的、范围狭窄的 MLIP 的开发，这些 MLIP 在精心策划的小型数据集上从头开始训练。第一步，我们使用石墨烯上的单个 Hg 吸附原子作为测试系统，从头开始构建并验证 Hg（较轻的铍 12 族同系物）的 MLIP 工作流程。 参考数据使用 Quantum ESPRESSO 在 PBE+D4 级别计算，再现全电子结果的位点排序。七种代表性架构，即 GAP、DeePMD-kit、ALIGNN-FF、NequIP、Allegro、MACE 和 SevenNet，在狭窄的 81 帧数据集上从头开始训练，并使用可比较的协议进行评估。所有势能将吸附几何形状再现到 0.05 Å 以内，而吸附能量偏差高达 55 meV。扩散可追溯到解离极限的稀疏采样，而不是架构。 因此，对于弱结合的重元素吸附物，参考数据中解吸坐标的覆盖范围比模型的选择更重要。公开可用的工作流程为 SHE 开发有针对性的 MLIP 提供了一个经过验证的起点。
**讨论重点：** 第一步，我们使用石墨烯上的单个 Hg 吸附原子作为测试系统，从头开始构建并验证 Hg（较轻的铍 12 族同系物）的 MLIP 工作流程。因此，对于弱结合的重元素吸附物，参考数据中解吸坐标的覆盖范围比模型的选择更重要。 结合关键词看，阅读时应重点关注DeepMD、DeePMD-kit相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 3. CatHamIP: A Unified Machine Learning Interatomic Potential and Electronic Hamiltonian Model for Heterogeneous Catalysis

- Source: arXiv
- Date: 2026-12-14T03:10:36Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci, physics.chem-ph
- Authors: Taishiro Wakamiya, Atsushi Ishikawa
- Link: https://arxiv.org/abs/2612.21401v1
- Score: 12.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 在表面测试结构上，CatHamIP 预测吸附能、能带能量和 d 能带中心的准确度接近两个单独训练的独立模型，一个仅针对能量、力和应力，另一个针对哈密顿矩阵和磁矩。它还再现了金属和合金的吸附能与 d 带中心之间众所周知的相关性。对于 Cu(111) 上的 H$_2$ 解离吸附，相对于气相 H$_2$ 和清洁表面的活化能与沿反应路径的 DFT 计算非常吻合。 从预测的哈密顿矩阵获得的 H$_2$ 反键 $σ^*$ 轨道的占据在过渡态之前急剧增加，如 DFT 中那样，从电子结构角度捕获了 H--H 键的弱化和裂解。在 Co(0001) 上 O 的分子动力学中，O 键合 Co 原子的 d 能带交换分裂与 Co--O 距离呈正相关，再次再现了 DFT 结果。 CatHamIP 使电子结构分析能够直接集成到几何优化、反应路径搜索和分子动力学模拟中。
**讨论重点：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 4. TurboMACE: Fast and Memory-Efficient Inference for MACE Interatomic Potentials

- Source: arXiv
- Date: 2026-12-10T00:30:28Z
- Venue: cond-mat.mtrl-sci
- Authors: Oskar G. Soulas, Louie Slocombe, George E. H. Smith, David O. Scanlon
- Link: https://arxiv.org/abs/2612.15932v1
- Score: 11.0
- Match: 摘要匹配 MACE potential; 标题匹配 MACE interatomic potential; 近两周发布

**中文摘要：** 机器学习的原子间势可以在超出标准方法的长度和时间尺度上接近密度泛函理论的准确性。通过合适的训练数据，他们可以描述从溶剂化蛋白质到界面以及结晶或无序固体的系统。然而，即使具有训练有素的潜力，评估每一步的力所需的时间和内存也会限制模拟可以达到的程度。 在这里，我们推出 TurboMACE，这是一种用于经过训练的 MACE 势的推理引擎，它允许在单个 GPU 上快速模拟包含数百万个原子的系统，从而极大地突破了规模的界限。该引擎预先计算与距离相关的相互作用，为角度相互作用生成特定于模型的代码，并在连续的原子组之间重用内存。批处理和平铺还可以在 ASE 和 i-PI 工作流程中更好地利用 GPU，从而实现大规模核量子模拟。 在 32 珠水模拟中，原生珠批量处理的吞吐量是测试的最快 i-PI 设置的 14.5 倍。对于 SrTiO3 测试系统，在一张 A100 80 GB 卡和 65.89 GB 固定主机内存上，TurboMACE 完成了对 2574 万个原子的连续三个能量、力和应力评估，这是相同标准下平铺 Symmetrix-XL 处理的原子数量的 2.9 倍。相比之下，mace-torch 加速的 cuEquivariance 仅达到 61,000 个原子。通过更有效地使用计算资源，TurboMACE 可以实现更大的系统。 与此同时，更快的力计算使研究人员能够在相同的计算预算内在更长的物理时间内跟踪原子运动。
**讨论重点：** 在这里，我们推出 TurboMACE，这是一种用于经过训练的 MACE 势的推理引擎，它允许在单个 GPU 上快速模拟包含数百万个原子的系统，从而极大地突破了规模的界限。机器学习的原子间势可以在超出标准方法的长度和时间尺度上接近密度泛函理论的准确性。 结合关键词看，阅读时应重点关注MACE 势函数、MACE interatomic potential相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 5. Revisiting delta-learning for reliable adaptation of universal interatomic potentials

- Source: arXiv
- Date: 2026-12-15T05:42:01Z
- Venue: cond-mat.mtrl-sci, physics.chem-ph
- Authors: Wenwen Li, Nontawat Charoenphakdee, Yuta Tsuboi, So Takamoto
- Link: https://arxiv.org/abs/2612.23782v1
- Score: 10.0
- Match: 摘要匹配 MACE potential; 近两周发布

**中文摘要：** 适应通用的机器学习原子间势需要原子模拟中的准确预测和可靠的行为。在这里，我们重新审视增量学习作为一种简单的适应策略，为冻结的预训练 MACE 潜力添加独立的轻量级矩张量校正。我们通过跨越液态水的热力学和传输特性、钨中的缺陷和位错行为以及二氧化硅中的状态方程和相变的基准，将这种方法与五种微调策略进行比较。 Delta 学习在这些不同的应用程序中实现了具有竞争力的准确性。增量学习和基于重放的微调都成功完成了所有测试计算，而其他策略尽管改进了保留的预测误差，但在某些模拟设置中表现出不稳定或收敛困难。对故障路径的分析进一步表明，增量学习可以保留基础模型在适应数据之外的物理合理的能量响应。 这些结果将轻量级增量学习确立为强大的实用基线，将预测准确性与模拟可靠性结合起来，而无需预训练数据重放。他们还证明了通过应用程序级属性和模拟结果以及保留的错误来评估适应潜力的重要性。
**讨论重点：** 我们通过跨越液态水的热力学和传输特性、钨中的缺陷和位错行为以及二氧化硅中的状态方程和相变的基准，将这种方法与五种微调策略进行比较。在这里，我们重新审视增量学习作为一种简单的适应策略，为冻结的预训练 MACE 潜力添加独立的轻量级矩张量校正。 结合关键词看，阅读时应重点关注MACE 势函数相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 6. High-Dimensional Neural Network Potentials for Silicon/Graphene Interfaces, Graphene, and Bulk Silicon

- Source: arXiv
- Date: 2026-12-11T05:07:16Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Rumana Hasan, Dibakar Datta
- Link: https://arxiv.org/abs/2612.19205v1
- Score: 10.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 不同材料之间的界面决定着许多功能器件的结构、机械和传输特性。硅/石墨烯异质结构在能量存储方面很有前景，因为石墨烯可以提供机械限制和导电路径，同时适应硅的结构变化。 然而，它们的原子学描述具有挑战性：界面区域结合了无序硅、石墨碳、晶格缺陷以及异质硅-碳和范德华相互作用，而密度泛函理论（DFT）虽然准确，但仅限于小系统和短时间尺度。为了解决这个问题，我们开发了三种基于原子中心对称函数的高维神经网络势（HDNNP），用于非晶硅/石墨烯界面、石墨烯和块体硅，并在 DFT 和从头算分子动力学参考数据上进行训练。 数据集分别包含 4811、5346 和 4200 个配置，在 300 到 1600 K 之间采样。顺序五阶段超参数筛选揭示了系统相关的最佳角度指数、对称函数缩放、截止函数和半径以及卡尔曼滤波器参数。这些势能分别达到能量的 0.989、0.724 和 4.268 meV/atom 的测试均方根误差，以及力的 155.0、66.2 和 128.2 meV $Å^{-1}$ 的测试均方根误差，具有较小的泛化差距。 对独立结构的验证表明，参考数据中表示局部环境的配置保留了测试级精度，而多层石墨烯、双界面和训练数据中不存在的新缺陷组合会出现较大偏差。这些结果为参考域内接近 DFT 精度的大规模原子模拟奠定了基础，并表明可以通过扩展参考数据集而不修改网络架构来改进 HDNNP。
**讨论重点：** 为了解决这个问题，我们开发了三种基于原子中心对称函数的高维神经网络势（HDNNP），用于非晶硅/石墨烯界面、石墨烯和块体硅，并在 DFT 和从头算分子动力学参考数据上进行训练。硅/石墨烯异质结构在能量存储方面很有前景，因为石墨烯可以提供机械限制和导电路径，同时适应硅的结构变化。 结合关键词看，阅读时应重点关注神经网络势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 7. Using machine learning to determine the effect of long-range electrostatics on the ferroelectric transition in BaTiO$_3$

- Source: arXiv
- Date: 2026-12-14T08:51:39Z
- Venue: cond-mat.mtrl-sci
- Authors: Mohamed Abdelilah Fadla, Miryam Arredondo, David M. Wilkins, Gareth A. Tribello
- Link: https://arxiv.org/abs/2612.21778v1
- Score: 9.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 通过使用密度泛函理论计算和 PBEsol 泛函计算 BaTiO$_3$ 配置的能量、力和应力，训练了一系列机器学习原子间势 (MLIP)。这些势具有不同的有效相互作用半径，有些还包括静电相互作用的明确描述。使用这些势进行的元动力学计算表明，该材料的四方相和立方相之间的转变温度取决于势的选择。 特别是，没有显式静电的最短范围电势预测的 $T_\mathrm{C}$ 值比较长范围电势预测的值低大约 55 K。这一结果令人惊讶，因为短程电势似乎可以非常准确地再现小型模拟单元中的能量和力。然而，在我们所有的模拟中，强烈的针状相关性会导致偶极子在端到端链中排列，并在立方相中持续存在。这些相关性对 $T_\mathrm{C}$ 的值引入了显着的有限尺寸效应。 然而，最关键的是，未明确包含静电相互作用并因此低估 $T_\mathrm{C}$ 的电势这样做是因为与破坏这些链相关的能量被低估了。
**讨论重点：** 这些相关性对 $T_\mathrm{C}$ 的值引入了显着的有限尺寸效应。这些势具有不同的有效相互作用半径，有些还包括静电相互作用的明确描述。 结合关键词看，阅读时应重点关注机器学习原子间势相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 8. Evaluating foundational machine learning interatomic potentials on solid-state surface thermodynamics

- Source: arXiv
- Date: 2026-12-10T22:58:00Z
- Venue: cond-mat.mtrl-sci
- Authors: Kyle Noordhoek, Christopher Akiki, Armand J. Lannerd, Christopher J. Bartel
- Link: https://arxiv.org/abs/2612.17754v1
- Score: 9.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 基础势 (FP) 的发展通过以低几个数量级的计算成本提供接近 DFT 的精度，加速了高通量材料的设计和发现。然而，这些经过大量训练的电位在表面上的零样本可转移性仍然是一个悬而未决的问题。我们对 MACE 系列 FP 的表面热力学进行了广泛的基准测试，涉及约 2,500 种独特的本体氧化物成分、约 12,500 种独特的表面终端和约 135 万种表面配置。 研究发现，批量训练的 FP 可以很好地推广到表面能的静态估计，与 DFT 相比，平均绝对误差约为 10 meV/$\unicode{x212B}^2$。当使用 FP 弛豫非平衡表面结构时，FP 预测的势能表面和 DFT 计算的势能表面之间的差异表现为低估了 FP 弛豫表面能，但平均误差仍然很低。 除了各个表面成分的能量之外，准确的表面热力学还取决于源自相同母体结构的竞争表面结构的排名。表面稳定性的数学原理是这样的：表面成分的微小变化会放大小的解理能误差。对于此处测试的 FP，发现竞争表面之间的转变化学势误差约为 1 eV，导致预测的转变温度和氧压存在较大误差。 相反，当 FP 的任务是对化学计量表面重建进行排名时（其中稳定性仅取决于固定组成的相对裂解能），FP 会以高保真度保留 DFT 计算的相对能量排名。这些结果证实了 FP 作为低成本高通量筛选工具的直接效用，但强调了准确的表面相变预测所需的非常高的精度。
**讨论重点：** 基础势 (FP) 的发展通过以低几个数量级的计算成本提供接近 DFT 的精度，加速了高通量材料的设计和发现。我们对 MACE 系列 FP 的表面热力学进行了广泛的基准测试，涉及约 2,500 种独特的本体氧化物成分、约 12,500 种独特的表面终端和约 135 万种表面配置。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 9. Finite-Temperature Potential Energy Surfaces for Universal Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-09T08:48:29Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Abhishek Ojha, Hafijullah Rajaullah Khan, Shubham Sharma, Michael Wolloch, Ferenc Karsai, Martijn Marsman
- Link: https://arxiv.org/abs/2612.14588v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 通用机器学习原子间势 (uMLIP) 在密度泛函理论 (DFT) 计算的大型数据库上进行训练，这些数据库以松弛结构为主。根据此类数据训练的 uMLIP 低估了原子远离平衡的力，这种效应称为潜在软化。有限温度配置可以减少这种软化，可以通过随机扰动原子或从数百万个分子动力学 (MD) 步骤中选择快照来获得。 在这项工作中，我们展示了 MD 采样可以被每种材料的单一配置所取代，这是我们使用一次性冻结声子方法生成的。每种材料的原子在根据其自身声子谱设定的温度下立即沿所有声子模式位移。使用这种方法，我们构建了 FiTPES 数据集，并在其上从头开始训练 MACE 模型。为了说明其在材料发现中的用途，我们在生成模型 MatterGen 的非松弛结构上测试了该模型，并将其与 MatPES 模型（一个在 MD 采样配置上微调的模型）进行了比较。 我们发现这两个模型在能量、力和应力方面具有相当的精度，将大多数结构松弛到 DFT 最小值并再现 DFT 振动频率。 FiTPES 模型在每种材料的单一配置上从头开始训练后达到了这种精度，从而能够快速生成 uMLIP 的训练数据。
**讨论重点：** 使用这种方法，我们构建了 FiTPES 数据集，并在其上从头开始训练 MACE 模型。在这项工作中，我们展示了 MD 采样可以被每种材料的单一配置所取代，这是我们使用一次性冻结声子方法生成的。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 10. GPTFF-metal: A machine learning interatomic potential for metals and alloys validated across multiple properties

- Source: arXiv
- Date: 2026-12-08T09:46:58Z
- Venue: cond-mat.mtrl-sci
- Authors: Jiangnan Zheng, Tenglong Lu, Fankai Xie, Qingchen Li, Yifan Huang, Hanwen Kang
- Link: https://arxiv.org/abs/2612.12825v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 在原始 GPTFF 的基础上，我们更新了其架构，开发了 GPTFF-metal，这是一种特定于金属的机器学习原子间势，在 Open Materials 2024 (OMat24) 的超过 2400 万种金属和合金结构上进行了训练。它拥有约 122 万个可训练参数，可联合预测能量、原子力和应力。 在包含涵盖 56 个金属元素的 397,129 个配置的官方 OMat24 验证子集中，力优先模型实现了 78.9 meV Å^-1 的力平均绝对误差 (MAE)，而使用相等能量和力权重训练的模型实现了 19.0 meV 原子^-1 的能量 MAE。对所选系统的预测通常与 DFT 或弹性常数、声子色散、晶格热导率、熔化温度和空位迁移势垒的实验参考一致。 GPTFF-metal 经过大规模金属构型数据集的训练，提供了特定领域的潜力，具有准确的原子力预测和高计算效率，用于模拟金属和合金中的机械、热和缺陷过程。
**讨论重点：** 在原始 GPTFF 的基础上，我们更新了其架构，开发了 GPTFF-metal，这是一种特定于金属的机器学习原子间势，在 Open Materials 2024 (OMat24) 的超过 2400 万种金属和合金结构上进行了训练。在包含涵盖 56 个金属元素的 397,129 个配置的官方 OMat24 验证子集中，力优先模型实现了 78.9 meV Å^-1 的力平均绝对误差 (MAE)，而使用相等能量和力权重训练的模型实现了 19.0 meV 原子^-1 的能量 MAE。 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

## 凝聚态物理强关联体系和多铁性质

### 1. Disorder-induced altermagnetism in quantum paramagnets

- Source: arXiv
- Date: 2026-12-16T19:00:01Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci
- Authors: Urban F. P. Seifert, Matthias Vojta
- Link: https://arxiv.org/abs/2612.27353v1
- Score: 25.0
- Match: 标题匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交替磁体是共线有序的磁体，其总矩消失，由于其低对称性，具有手性分裂磁振子和自旋分裂电子​​能带。在这里，我们证明，在某些量子顺磁体中，非磁性缺陷的存在可以引起交变磁性。我们考虑双层棋盘晶格上自旋 1/2 耦合二聚体的模型，其中海森堡耦合遵循交磁对称性。该模型具有带隙的量子顺磁相，并且我们表明引入磁空位使该相具有交磁性。 我们使用场论技术来确定由单个空位引起的磁性纹理，并利用非齐次键算子方法来研究感应顺序及其作为缺陷浓度函数的激发。我们预测百分比水平的缺陷足以产生交变磁性的大量特征。
**讨论重点：** 我们使用场论技术来确定由单个空位引起的磁性纹理，并利用非齐次键算子方法来研究感应顺序及其作为缺陷浓度函数的激发。我们考虑双层棋盘晶格上自旋 1/2 耦合二聚体的模型，其中海森堡耦合遵循交磁对称性。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Effects of Orbital Order and Structural Distortions on the Electronic Properties of Altermagnetic CaCrO$_3$

- Source: arXiv
- Date: 2026-12-17T12:42:05Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Alejandro González Pacheco, Maxime Braun, Andrés Cano, Quintin N. Meier
- Link: https://arxiv.org/abs/2612.28559v1
- Score: 23.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** CaCrO$_3$ 是名义上的 $d^2$ 交变磁性钙钛矿，具有 $Pnma$ 对称性。它以其异常传输特征而闻名，据报道具有金属和绝缘特征。利用第一原理密度泛函计算，我们确定了这种材料中的轨道有序不稳定性，并研究了它与磁序和 $Pnma$-钙钛矿八面体倾斜的相互作用。我们证明轨道排序会引起金属-绝缘体转变，并且进一步揭示了包含几种竞争的自旋轨道构型的丰富能量景观。 特别是，我们区分了具有 C 型轨道排序的配置，它保留了 $Pnma$ 对称性，以及 G 型轨道排序，它将这种对称性降低到 $P2_1/c$。我们进一步展示了轨道排序如何倾向于增加这种材料中的非相对论性自旋分裂。我们将其与 Cr 位点上大型磁性八极子的形成联系起来。我们进一步表明，在 $G$ 型轨道排序的情况下，我们获得两个非零八极分量，导致 $d+d$ 波非相对论性自旋分裂的形成。
**讨论重点：** 利用第一原理密度泛函计算，我们确定了这种材料中的轨道有序不稳定性，并研究了它与磁序和 $Pnma$-钙钛矿八面体倾斜的相互作用。它以其异常传输特征而闻名，据报道具有金属和绝缘特征。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Mode-Selective Raman Polarization Switching in the Layered Mott Insulator VOCl

- Source: arXiv
- Date: 2026-12-17T12:23:21Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Chinmay K. Mohanty, Igor Antoniazzi, Tomasz Wożniak, Katarzyna Olkowska-Pucko, Jakub Iwański, Iva Plutnarová
- Link: https://arxiv.org/abs/2612.28527v1
- Score: 16.0
- Match: 标题匹配 Mott insulator; 最近 3 天发布

**中文摘要：** 光学共振提供了一种在各向异性层状材料中定制偏振相关的光与物质相互作用的途径。在这里，我们演示了分层莫特绝缘体 VOCl 中的模式选择性拉曼偏振切换。调节激发能量可将 $\mathrm{A_g^1}$ 声子的主偏振方向在 1.96 至 2.21 eV 之间切换近 $90^\circ$，并将 $\mathrm{A_g^3}$ 声子的主偏振方向在 2.21 至 2.41 eV 之间切换，而 $\mathrm{A_g^2}$ 模式保留其首选方向。 光吸收测量和复杂的拉曼张量分析表明，这些不同的切换间隔与各向异性电子谐振的模式相关耦合一致。值得注意的是，这种转换在反铁磁和顺磁相中都持续存在，这表明磁序对于这种效应并不重要。此外，在剥离的 VOCl 薄片中也观察到了这种转换。这些发现揭示了一种在层状磁性材料中定制声子特异性偏振拉曼响应的激发能量选择性途径。
**讨论重点：** 光学共振提供了一种在各向异性层状材料中定制偏振相关的光与物质相互作用的途径。在这里，我们演示了分层莫特绝缘体 VOCl 中的模式选择性拉曼偏振切换。 结合关键词看，阅读时应重点关注Mott 绝缘体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 4. Exchange couplings of honeycomb Kitaev candidates from first principles: the role of the bridge angle

- Source: arXiv
- Date: 2026-12-17T08:23:20Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Nicolas Tancogne-Dejean, Paulo R. Pires, Miguel A. L. Marques, Silvana Botti
- Link: https://arxiv.org/abs/2612.28161v1
- Score: 15.0
- Match: 摘要匹配 Mott insulator; 摘要匹配 quantum spin liquid; 最近 3 天发布

**中文摘要：** 在基塔耶夫模型中，蜂窝晶格上自旋 1/2 之间的键相关伊辛耦合导致量子自旋液体。到目前为止，在这种情况下研究的每种候选材料都是磁性有序的，因为其他交换耦合与 Kitaev 耦合 K 竞争。我们计算了 Alexandria 数据库凸包上或附近的 55 种 Ir4+ 、 Rh4+ 、 Ru3+ 和 Co2+ 的蜂窝和超蜂窝化合物的交换耦合。 我们使用密度泛函计算的 Wannier 模型和小团簇的精确对角化来计算这些材料的有效电子参数。在d5化合物中，我们发现当金属-配体-金属桥角较小时，非对角耦合Γ为正，当其大于约98°时为负。符号变化来自于相邻离子的 xy 轨道之间的跳跃，其符号在 97° 附近发生变化。在 Na2 IrO3 和 Na2 RhO3 的蜂窝层中掺入锂，可使桥角缩小约 2°，并使 Γ 接近于零。 所得的铑酸盐 Na3 Li(RhO3)2 位于凸包上但尚未合成，是具有 jeff = 1/2 矩的莫特绝缘体。每对交换 Li 和 Na 的成本为 0.55 eV，平衡时形成的反位点对耦合的影响很小。 Na3Li(RhO3)2 的 Kitaev 分数（K 在耦合中的份额）在六位点簇中为 0.84，而在其测量的结构中 α-RuCl3 为 0.55。 24 个位点上的精确对角化使两种化合物都具有锯齿形基态，但 Na3 Li(RhO3)2 具有明显更稳定的自旋液相。 最后，在共边钴酸盐中，通过配体的交换使得海森堡耦合具有铁磁性并且大于 K。
**讨论重点：** 在基塔耶夫模型中，蜂窝晶格上自旋 1/2 之间的键相关伊辛耦合导致量子自旋液体。到目前为止，在这方面研究的每种候选材料都是磁性有序的，因为其他交换耦合与基塔耶夫耦合 K 竞争。 结合关键词看，阅读时应重点关注Mott 绝缘体、量子自旋液体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 5. Toward the thermodynamic limit with twist-conditioned neural network backflow

- Source: arXiv
- Date: 2026-12-17T05:14:43Z
- Venue: cond-mat.str-el
- Authors: Kieran Loehr, Bryan K. Clark
- Link: https://arxiv.org/abs/2612.27931v1
- Score: 15.0
- Match: 摘要匹配 Hubbard model; 摘要匹配 quantum many-body; 最近 3 天发布

**中文摘要：** 模拟量子多体系统的一个核心挑战是在大系统规模下准确地接近可观测值。实现这一目标的两种方法是使用扭曲平均边界条件 (TABC) 最小化有限尺寸效应，以及以高精度和有限的计算复杂性模拟大型系统。此类模拟最准确的方法之一是变分方法，但 TABC 通常需要对每个边界扭曲进行单独的昂贵优化。 我们引入了用于晶格模型的扭转条件神经网络回流（TC-NNBF），这是一种费米子波函数，可同时表示所有扭转时的状态。我们还开发了一种技术，该技术在小晶格上采用 TC-NNBF，并且无需优化，即可在较大的系统尺寸上提供极具竞争力的 TC-NNBF。对于 $8\times8$ 晶格上的空穴掺杂 Hubbard 模型，我们发现我们的 TC-NNBF 在每次扭转时都是准确的，其能量与在各个扭转处单独优化的网络相当。然后，这个单一网络直接给出扭曲平均观测值。 当平铺到更大的晶格时，这些平铺状态在周期边界处的能量低于在这些晶格上优化的最先进的未投影神经网络回流状态。通过测量平铺态的扭曲平均可观测量，我们发现它们具有持续到热力学极限的自旋条纹，但没有长程 $d$ 波配对。
**讨论重点：** 我们引入了用于晶格模型的扭转条件神经网络回流（TC-NNBF），这是一种费米子波函数，可同时表示所有扭转时的状态。此类模拟最准确的方法之一是变分方法，但 TABC 通常需要对每个边界扭曲进行单独的昂贵优化。 结合关键词看，阅读时应重点关注Hubbard 模型、量子多体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 6. Gutzwiller Projected Fermionic Neural Quantum States for Quantum Spin Liquid candidates

- Source: arXiv
- Date: 2026-12-16T16:52:39Z
- Venue: cond-mat.str-el, cond-mat.dis-nn, cond-mat.quant-gas
- Authors: Fabian Döschl, Francesco Conoscenti, Hannah Lange, Juan Carrasquilla, Ashvin Vishwanath, Clemens Kuhlenkamp
- Link: https://arxiv.org/abs/2612.26948v1
- Score: 15.0
- Match: 标题匹配 quantum spin liquid; 最近 3 天发布

**中文摘要：** 量子自旋液体缺乏传统的磁序，而是以长程纠缠、涌现规范结构以及在有隙相中的拓扑序为特征。用数值方法捕获这些非局部属性仍然很困难，因为仅低变分能量并不能保证正确的表示。在这里，我们介绍了自旋 $1/2$ 系统的 Gutzwiller 投影隐藏费米子行列式态 (G-HFDS)。 在精确对角化的 $J_1$-$J_2$ 方格海森堡模型上，G-HFDS 用大约一半的参数来匹配视觉变换器的变分能量，同时更准确地学习重要的符号结构并达到较低的不保真度。它显示出与随机初始化时的体积定律缩放一致的纠缠，并以几乎一致的精度再现了基态的纠缠谱。最后，它的量子几何张量受采样噪声的影响较小，这使得优化过程中的正则化程度较弱。 我们将 G-HFDS 应用于三角晶格 $J_1$-$J_χ$ 模型的手性自旋液相。在 $9\times6$ 环面上，我们获得了两个准简并基态，并在通量插入下跟踪它们，找到了量化的自旋量子霍尔响应 $σ^s_{xy}$。使用贝内特的接受比估计器，我们评估了一组样本中基态流形内任意叠加的纠缠。由此产生的最小纠缠态显示了符号统计，与卡尔迈耶-劳克林态一致。 我们的工作为量子自旋液态及其表征的精确大规模模拟铺平了道路。
**讨论重点：** 在这里，我们介绍了自旋 $1/2$ 系统的 Gutzwiller 投影隐藏费米子行列式态 (G-HFDS)。我们将 G-HFDS 应用于三角晶格 $J_1$-$J_χ$ 模型的手性自旋液相。 结合关键词看，阅读时应重点关注量子自旋液体相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 7. Light-induced manipulation of oxygen hybridization in cuprates

- Source: arXiv
- Date: 2026-12-17T01:36:47Z
- Venue: cond-mat.str-el, cond-mat.supr-con
- Authors: A. Roll, L. Wang, X. Luo, S. F. R. TenHuisen, J. Hales, B. Zager
- Link: https://arxiv.org/abs/2612.27740v1
- Score: 14.0
- Match: 摘要匹配 strongly correlated systems; 摘要匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 光学修整已被广泛认为是控制弱相关材料中电子能带的一种手段，但它如何改变强相关系统中的局部轨道能量仍然悬而未决。在铜酸盐中，铜和氧状态之间的相互作用控制着低能电子和磁性，并且可以通过这些轨道之间的电荷转移跃迁来探测。在这里，我们使用氧 $K$ 边缘的时间分辨共振非弹性 X 射线散射来跟踪超导和过掺杂金属状态下 La$_{2-x}$Sr$_x$CuO$_4$ 中的这些转变。 飞秒光激发迅速增加了电荷转移能级，这与平衡空穴掺杂下的降低相反。这种瞬态增加随着空穴掺杂而增长，而低能等离子体激元则软化并变宽。三带哈伯德模型的多体模拟再现了电荷转移硬化，Floquet 理论支持光学修整作为模拟响应中的主导机制。我们的结果表明，操纵金属配体能量是将光学哈密顿工程扩展到强相关电子态的关键途径。
**讨论重点：** 三带哈伯德模型的多体模拟再现了电荷转移硬化，Floquet 理论支持光学修整作为模拟响应中的主导机制。在铜酸盐中，铜和氧状态之间的相互作用控制着低能电子和磁性，并且可以通过这些轨道之间的电荷转移跃迁来探测。 结合关键词看，阅读时应重点关注强关联体系、Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 8. Bridging classically selected and quantum-sampled configuration interaction through spin projection and orbital optimization

- Source: arXiv
- Date: 2026-12-17T18:54:30Z
- Venue: cond-mat.mtrl-sci
- Authors: Nikhil Kodali, Soham Bhandary, Debasmita Bhoumik, Dhinakaran Vinayagamurthy, Phani Motamarri
- Link: https://arxiv.org/abs/2612.29406v1
- Score: 12.0
- Match: 摘要匹配 density matrix renormalization group; 最近 3 天发布

**中文摘要：** 选择构型相互作用 (SCI) 近似于 Slater 行列式子集中的分子电子波函数，这些行列式是经典选择的或从量子测量中得出的。 SCI 的一个核心挑战是在计算可处理的行列式空间内实现高精度。虽然相当多的努力集中在改进行列式选择上，但补充方法是提高给定数量的行列式可实现的准确性。 为此，我们引入了 PrOSCI，一种自旋投影、轨道优化的 SCI 方法，该方法从给定的占据串中选择重要的决定因素，用轨道更新交替选择，对自旋投影能量添加封闭形式二阶校正，并将该能量外推到零校正。在七个具有代表性的分子哈密顿量中，轨道优化使变分能量的误差降低了 4.2$\times$。 对于铁-硫簇，采用所提出的校正的自旋投影比 Epstein-Nesbet 校正的变分能量的误差低 19$\times$。外推法在 0.06 毫哈树内再现精确的 [2Fe-2S] 和 N$_2$ 能量。与 PrOSCI 相结合，热浴 CI 和 TrimCI 在二阶校正能量中的误差比独立运行分别降低了 11$\times$ 和 64$\times$。对于具有 $3\times10^6$ 行列式的 [4Fe-4S]，PrOSCI 的外推能量比接近精确的密度矩阵重正化群估计高出 3.1 毫哈特。 其二阶校正能量的误差比来自具有相同数量行列式的定域轨道的独立 TrimCI 的误差低 1.4$\times$，比具有 $9.7\times10^6$ 行列式的独立热浴 CI 的误差低 2.8$\times$。使用从 IBM Nighthawk 量子处理器上的本地酉集群 Jastrow 电路采样的字符串，PrOSCI 将这些精度匹配到 0.1 毫哈特以内。
**讨论重点：** 为此，我们引入了 PrOSCI，一种自旋投影、轨道优化的 SCI 方法，该方法从给定的占据串中选择重要的决定因素，用轨道更新交替选择，对自旋投影能量添加封闭形式二阶校正，并将该能量外推到零校正。虽然相当多的努力集中在改进行列式选择上，但补充方法是提高给定数量的行列式可实现的准确性。 结合关键词看，阅读时应重点关注密度矩阵重整化群相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 9. Toward scalable quantum-classical auxiliary-field quantum Monte Carlo: The role of trial state quality

- Source: arXiv
- Date: 2026-12-17T18:43:04Z
- Venue: quant-ph, cond-mat.str-el, physics.chem-ph
- Authors: Yu-Ping Lin, Joshua J. Goings, Evgeny Epifanovsky, Martin Roetteler, Luning Zhao, Arseny Kovyrshin
- Link: https://arxiv.org/abs/2612.29365v1
- Score: 12.0
- Match: 摘要匹配 strongly correlated systems; 最近 3 天发布

**中文摘要：** 量子经典辅助场量子蒙特卡罗方法（QC-AFQMC）结合了量子计算机生成试验态的优点和经典无相AFQMC处理强相关电子问题的能力。通过在选定的活动空间内在量子计算机上准备的高质量试验状态，经典后处理通过随机虚数时间演化有效地接近全空间基态。最近的发展显着降低了经典后处理中每步的成本。 然而，在很长的虚时间传播过程中重复这些评估仍然是昂贵的。在这项工作中，我们研究了如何提高试验状态的质量来减少 AFQMC 中经典传播的步骤数。使用不同尺寸和相关强度的氢链，我们发现提高试验状态质量通常会提高 AFQMC 能量精度，并降低目标统计不确定性的虚时间传播的估计长度。 特别是，在高质量状态下，成本会快速降低，其中试验状态与所选活动空间内的基态具有接近一致的重叠。我们的基准测试表明，具有高质量试验状态的 QC-AFQMC（可能在量子计算机上准备）是一种有前途的方法，可以对大型强相关系统进行可扩展、高精度计算。
**讨论重点：** 在这项工作中，我们研究了如何提高试验状态的质量来减少 AFQMC 中经典传播的步骤数。量子经典辅助场量子蒙特卡罗方法（QC-AFQMC）结合了量子计算机生成试验态的优点和经典无相AFQMC处理强相关电子问题的能力。 结合关键词看，阅读时应重点关注强关联体系相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 10. Coherent-core simulation of interacting fermionic dynamics

- Source: arXiv
- Date: 2026-12-17T16:18:58Z
- Venue: quant-ph, cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Pablo Bermejo, M. Cerezo
- Link: https://arxiv.org/abs/2612.29058v1
- Score: 12.0
- Match: 摘要匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 我们使用我们的相干核心模拟 (CCS) 框架来模拟分别在 IBM 和 Google 的 Willow 量子处理器上研究的一维和二维 Fermi-Hubbard 模型的动力学，最多具有 120 个量子位。我们不是进化整个晶格，而是利用其几何形状和粒子数守恒对不同的相干子系统进行计算，并结合它们的预测来解释它们之间的相关性。 对于 120 模链，我们在笔记本电脑 GPU 上计算所有一模和二模占用相关器的时间约为 4.97-6.56 秒，分别比矩阵乘积算子和时间矩阵乘积状态模拟快 5400 倍和 490 倍以上，比报告的 IBM 量子设备执行时间快 25-33 倍。对于二维模型，我们计算了多达 72 个费米子模式的晶格的所有一模和二模占用相关器。 在 32 模式基准测试中，CCS 相对于马约拉纳传播和拼凑传播，将交错磁化的误差分别降低了大约 114 倍和 6 倍，同时使用的报告内存显着减少。有趣的是，对于一维链，CCS 再现了实验观察到的磁化强度的后期增加，但较低键维张量网络模拟忽略了这一点。相反，对于二维晶格，CCS 和拼凑传播都预测实验数据中不存在增加。 我们的结果证明了 CCS 在研究相互作用的费米子动力学和评估大型量子模拟的准确性方面的潜力。
**讨论重点：** 在 32 模式基准测试中，CCS 相对于马约拉纳传播和拼凑传播，将交错磁化的误差分别降低了大约 114 倍和 6 倍，同时使用的报告内存显着减少。我们使用我们的相干核心模拟 (CCS) 框架来模拟分别在 IBM 和 Google 的 Willow 量子处理器上研究的一维和二维 Fermi-Hubbard 模型的动力学，最多具有 120 个量子位。 结合关键词看，阅读时应重点关注Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。
