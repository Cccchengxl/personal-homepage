# Latest papers for 程旭丽

Updated: 2027-01-02T04:38:00.198313+00:00
Window: last 14 days

## 机器学习分子动力学模拟与热力学性质

### 1. EMBRACE: Reformulating tensor coupling in equivariant interatomic potentials for efficient atomistic simulations

- Source: arXiv
- Date: 2026-12-29T08:57:40Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Minwoo Kim, Yousung Jung
- Link: https://arxiv.org/abs/2612.46233v1
- Score: 11.0
- Match: 摘要匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 机器学习原子间势（MLIP）扩展了系统尺寸和时间尺度，可进行精确的原子模拟，从而能够对宏观分子和材料特性进行微观描述。尽管等变表示系统地描述了原子几何形状，但球面张量乘积成本阻碍了大型复杂系统的准确、快速和稳定的模拟。我们引入了 EMBRACE，它将角度分辨率与方向张量耦合程度分开。 不可约笛卡尔张量积的精确分解重复使用共享收缩而不改变保留的等变映射，而更高程度的不变投影在标量消息中编码更精细的角度相关性。在 3BPA 上，混合耦合以低得多的评估成本接近全张量积力精度。混合耦合还在 NequIP 中实现了力和液态水极化率的高精度，证明了其超越 EMBRACE 的可传递性。 在分子和材料基准方面，EMBRACE 支持超出训练条件的准确、快速和稳定的动力学，并扩展到要求苛刻的材料模拟的普遍潜力。
**讨论重点：** 我们引入了 EMBRACE，它将角度分辨率与方向张量耦合程度分开。尽管等变表示系统地描述了原子几何形状，但球面张量乘积成本阻碍了大型复杂系统的准确、快速和稳定的模拟。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 2. Phase Diagram Construction Using Universal Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-23T00:26:57Z
- Venue: cond-mat.mtrl-sci
- Authors: Kareem Abdelmaqsoud, Karim Gadelrab
- Link: https://arxiv.org/abs/2612.38088v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 传统上，构建原子相图需要运行广泛的密度泛函理论 (DFT) 计算来训练给定感兴趣材料的自定义原子间势，这是一个耗时且计算密集型的瓶颈。通用机器学习原子间势 (uMLIP) 可以在多种材料上构建相图，而无需获取 DFT 数据。在这里，我们通过使用热力学积分计算 Al--Ge 和 Al--Si 二元相图以及 Al--Ge--Si 三元共晶谷来评估四种 uMLIP。 所有四个势均再现了两个相图的整体特征。 PBE 训练的势低估了 Al、Ge 和 Si 的熔点以及二元共晶温度。对模拟配置的直接 DFT 计算表明，大部分 Ge 和 Si 误差来自 PBE 本身，电势的贡献较小但不可忽略。将训练函数切换为 r$^{2}$SCAN 可以大大减少 Ge 和 Si 的误差，并使二元共晶温度接近实验温度，部分是通过消除误差来实现的。 此外，uMLIP 定性地捕捉了描述增加 Si 浓度对三元共晶谷影响的趋势。由于参考函数、训练集覆盖范围和势拟合质量的综合误差，uMLIP 计算的相图的准确性无法从静态基准（例如能量和力误差）推断出来。因此，相图提供了一个要求严格、与工程相关的热力学基准，对于 uMLIP 的开发非常有用。
**讨论重点：** 因此，相图提供了一个要求严格、与工程相关的热力学基准，对于 uMLIP 的开发非常有用。将训练函数切换为 r$^{2}$SCAN 可以大大减少 Ge 和 Si 的误差，并使二元共晶温度接近实验温度，部分是通过消除误差来实现的。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 3. Quantum-Aware Fifth-Generation High-Dimensional Neural Network Potentials

- Source: arXiv
- Date: 2026-12-21T11:24:21Z
- Venue: physics.chem-ph, cond-mat.mtrl-sci, physics.comp-ph
- Authors: Alexander L. M. Knoll, Maite Böhm, Jörg Behler
- Link: https://arxiv.org/abs/2612.34559v1
- Score: 8.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 机器学习潜力 (MLP) 有望将量子力学的准确性转移到大规模原子模拟。为了实现这一目标，他们需要捕获系统的底层物理原理。因此，人们提出了几代 MLP，通过结合额外的物理原理将其范围扩展到日益复杂的系统。尽管如此，如果势能面取决于电子结构的细节（当前 MLP 中未考虑这一点），则现有方法不适用。 在这里，我们通过引入基于描述符的量子感知第五代高维神经网络势（5G-HDNNP）克服了这一限制，该描述符携带有关电子结构的明确信息，使它们在物理上可解释。该方法作为模块化 Python 库实现，有助于与多种类型的 MLP 组合，并针对一系列具有挑战性的基准系统展示了其性能。 5G-HDNNP 可用作计算恒电位仪，将模拟扩展到大规范系综。
**讨论重点：** 该方法作为模块化 Python 库实现，有助于与多种类型的 MLP 组合，并针对一系列具有挑战性的基准系统展示了其性能。为了实现这一目标，他们需要捕获系统的底层物理原理。 结合关键词看，阅读时应重点关注神经网络势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 4. Machine learning interatomic potentials for electrochemistry: Merging GRACE with ACKS2 charge equilibration

- Source: arXiv
- Date: 2026-12-18T10:07:06Z
- Venue: physics.chem-ph, cond-mat.mtrl-sci
- Authors: Linus C. Erhard, Johannes Schörghuber, Liangzhao Huang, Yury Lysogorskiy, Aleix Comas-Vives, Ralf Drautz
- Link: https://arxiv.org/abs/2612.30432v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 在所需的长度和时间尺度上模拟电气化系统以匹配实验观察结果是原子建模的主要挑战。机器学习潜力原则上能够达到这些时间尺度；然而，它们通常无法包含电荷转移、长程相互作用和不同电化学势等形式所需的物理现象。 在这项工作中，我们将图原子簇扩展（GRACE）机器学习原子间势方案与近似二阶的原子凝聚 Kohn-Sham 密度泛函理论（ACKS2）（一种先进的电荷平衡方案）连接起来。我们使用固定的原子中心外部势来训练密度泛函理论（DFT）计算的模型，该模型可以探测金属和绝缘体的电子响应。我们证明该模型能够适当地区分金属响应和介电响应。 最后，我们将该模型应用于两个系统：带电的铜-水界面和水中的溶剂化铁离子。在对保持在固定电压下的两个铜电极之间的水膜进行分子动力学模拟时，该模型再现了与电极接触的水的特征响应，该响应将其氢原子转向负极并化学吸附在正极上。 此外，由于该模型以氧化态为输入，因此它为$\mathrm{Fe}^{2+}$和$\mathrm{Fe}^{3+}$提供了单独的非绝热势能面，这使我们能够计算$\mathrm{Fe}^{2+}$/$\mathrm{Fe}^{3+}$自交换反应的重组能。
**讨论重点：** 我们使用固定的原子中心外部势来训练密度泛函理论（DFT）计算的模型，该模型可以探测金属和绝缘体的电子响应。机器学习潜力原则上能够达到这些时间尺度；然而，它们通常无法包含电荷转移、长程相互作用和不同电化学势等形式所需的物理现象。 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 5. Deep machine learning interatomic potential for vanadium oxide

- Source: arXiv
- Date: 2026-12-17T07:43:13Z
- Venue: cond-mat.mtrl-sci
- Authors: Jemal Yimer Damte, Hassan Ataalite, Jiri Houska
- Link: https://arxiv.org/abs/2612.29459v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 二氧化钒是一种技术上重要的热致变色材料，具有多种应用。使用密度泛函理论参考数据为 VO2 开发了深度机器学习原子间势，涵盖热致变色多晶型 VO2 (R) 和 VO2 (M1)、非热致变色多晶型 VO2 (A) 和 VO2 (B)、其他化学计量包括 V2O3、V3O5、V3O7 和 V2O5、缩放的块体电池、含空位构型、低指数表面和有限温度环境。 参考计算采用 DFT+U，将有效哈伯德 U 参数应用于 V 3d 态，同时通过 300-1200 K 的并发学习逐步扩展构型空间。例如，独立的相位和温度分辨测试得出 VO2 (R) 和 VO2 (R) 的能量 RMSE 值为 2.70-4.93 meV/atom，力 RMSE 值为 0.144-0.233 eV/Angstrom (M1)，以及合理再现的晶格参数、线性热膨胀系数和部分径向分布函数。 沿所有三个笛卡尔方向进行的应力应变模拟得出 VO2 (R) 的杨氏模量约为 141 GPa，VO2 (M1) 的杨氏模量约为 130 GPa。总体而言，开发的潜力提供了对主要 VO2 相的能量、结构、热和机械行为的准确且计算有效的描述，而对其他 VO2 多晶型物和 VOx 化学计量的计算提供了超出主要 R/M1 验证集的更广泛的结构评估。
**讨论重点：** 二氧化钒是一种技术上重要的热致变色材料，具有多种应用。使用密度泛函理论参考数据为 VO2 开发了深度机器学习原子间势，涵盖热致变色多晶型 VO2 (R) 和 VO2 (M1)、非热致变色多晶型 VO2 (A) 和 VO2 (B)、其他化学计量包括 V2O3、V3O5、V3O7 和 V2O5、缩放的块体电池、含空位构型、低指数表面和有限温度环境。 结合关键词看，阅读时应重点关注机器学习原子间势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 6. FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces

- Source: arXiv
- Date: 2026-12-15T06:20:56Z
- Venue: cond-mat.mtrl-sci
- Authors: Taiping Hu, Runze Liu, Li Fu, Chang Han, Siyuan Liu, Tianze Zheng
- Link: https://arxiv.org/abs/2612.23832v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 机器学习原子间势（MLIP）对散装材料具有相当先进的原子模拟，但其在锂离子电池固体电解质界面（SEI）中的应用仍然具有挑战性。电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。该框架针对涂抹的倒易空间电荷密度以及总能量和原子力进行端到端训练，而不需要分区衍生的原子电荷标签。 我们进一步构建了一个数据集，其中包含金属锂、锂化石墨和锂化硅阳极的超过 124,000 种界面配置，搭配涵盖 3 种常见锂盐、20 种主要电解质溶剂和 20 种添加剂的电解质配方。广泛的评估表明，FACTO-ACKS2 不仅在探索的配方空间内实现了高精度，而且还可以在长时间尺度的反应轨迹、大尺寸界面系统，甚至我们的训练集中未见过的溶剂和添加剂分子中稳健地推广。 总体而言，通过集成倒易空间电荷密度、能量和力监控，FACTO-ACKS2 能够对复杂电化学界面进行预测性、第一性原理准确的模拟，同时保持明确的电子保真度。
**讨论重点：** 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。 电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 7. CatHamIP: A Unified Machine Learning Interatomic Potential and Electronic Hamiltonian Model for Heterogeneous Catalysis

- Source: arXiv
- Date: 2026-12-14T03:10:36Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci, physics.chem-ph
- Authors: Taishiro Wakamiya, Atsushi Ishikawa
- Link: https://arxiv.org/abs/2612.21401v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 在表面测试结构上，CatHamIP 预测吸附能、能带能量和 d 能带中心的准确度接近两个单独训练的独立模型，一个仅针对能量、力和应力，另一个针对哈密顿矩阵和磁矩。它还再现了金属和合金的吸附能与 d 带中心之间众所周知的相关性。对于 Cu(111) 上的 H$_2$ 解离吸附，相对于气相 H$_2$ 和清洁表面的活化能与沿反应路径的 DFT 计算非常吻合。 从预测的哈密顿矩阵获得的 H$_2$ 反键 $σ^*$ 轨道的占据在过渡态之前急剧增加，如 DFT 中那样，从电子结构角度捕获了 H--H 键的弱化和裂解。在 Co(0001) 上 O 的分子动力学中，O 键合 Co 原子的 d 能带交换分裂与 Co--O 距离呈正相关，再次再现了 DFT 结果。 CatHamIP 使电子结构分析能够直接集成到几何优化、反应路径搜索和分子动力学模拟中。
**讨论重点：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 8. Magnetic Interatomic Potentials with Equivariant Cartesian Tensor Networks

- Source: arXiv
- Date: 2026-12-25T16:09:35Z
- Venue: cond-mat.mtrl-sci
- Authors: Mingxiang Zhang, Yang Zhou, Qun Chen, Longjiang Deng, Mingjian Wen
- Link: https://arxiv.org/abs/2612.42249v1
- Score: 7.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 磁性材料的特性与原子结构和磁序之间的相互作用密切相关。由于磁相互作用的复杂性及其对局部原子环境的依赖，在原子模拟中捕获这种相互作用仍然具有挑战性。在这里，我们介绍 CarNet-M，一种适用于磁性和非磁性系统的机器学习原子间势。该模型使用不可约笛卡尔张量表示原子环境和局部磁矩，尊重空间和时间反转对称性。 当所有磁矩消失时，它自然会减少到其非磁性对应物，从而无需磁矩标签即可进行预训练。 CarNet-M 准确预测不同磁性材料的能量、原子力和磁力以及应力，在 FeAl、CrN 和 FePd 基准上优于现有的磁势。在铁中，它捕获了原子运动对居里温度的影响，并通过有针对性的细化，捕获了压力引起的 bcc--hcp 磁结构转变。 值得注意的是，在对铁进行微调时，在没有磁矩标签的 MatPES 上进行预训练可以恢复显式磁预训练的大部分优势，甚至可以预测固定原子几何形状下磁态之间的能量差异。这些发现开辟了一条利用现有大规模原子数据集开发磁性原子间势的途径。
**讨论重点：** 在这里，我们介绍 CarNet-M，一种适用于磁性和非磁性系统的机器学习原子间势。该模型使用不可约笛卡尔张量表示原子环境和局部磁矩，尊重空间和时间反转对称性。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 9. Machine-Learning Interatomic Potentials for Heavy-Element Adsorption: Hg on Graphene as a First Step Toward Superheavy Elements

- Source: arXiv
- Date: 2026-12-15T11:12:07Z
- Venue: cond-mat.mtrl-sci
- Authors: Shiladitya Karmakar, Miroslav Iliaš, Dipayan Sen
- Link: https://arxiv.org/abs/2612.24245v1
- Score: 7.0
- Match: 摘要匹配 DeepMD; 摘要匹配 DeePMD-kit

**中文摘要：** 预训练的通用机器学习原子间势 (MLIP) 对重元素和超重元素 (SHE) 的覆盖率很差，而适合此类元素的 DFT 赝势也仍然很少。这激励了有针对性的、范围狭窄的 MLIP 的开发，这些 MLIP 在精心策划的小型数据集上从头开始训练。第一步，我们使用石墨烯上的单个 Hg 吸附原子作为测试系统，从头开始构建并验证 Hg（较轻的铍 12 族同系物）的 MLIP 工作流程。 参考数据使用 Quantum ESPRESSO 在 PBE+D4 级别计算，再现全电子结果的位点排序。七种代表性架构，即 GAP、DeePMD-kit、ALIGNN-FF、NequIP、Allegro、MACE 和 SevenNet，在狭窄的 81 帧数据集上从头开始训练，并使用可比较的协议进行评估。所有势能将吸附几何形状再现到 0.05 Å 以内，而吸附能量偏差高达 55 meV。扩散可以追溯到解离极限的稀疏采样，而不是架构。 因此，对于弱结合的重元素吸附物，参考数据中解吸坐标的覆盖范围比模型的选择更重要。公开可用的工作流程为 SHE 开发有针对性的 MLIP 提供了一个经过验证的起点。
**讨论重点：** 第一步，我们使用石墨烯上的单个 Hg 吸附原子作为测试系统，从头开始构建并验证 Hg（较轻的铍 12 族同系物）的 MLIP 工作流程。因此，对于弱结合的重元素吸附物，参考数据中解吸坐标的覆盖范围比模型的选择更重要。 结合关键词看，阅读时应重点关注DeepMD、DeePMD-kit相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 10. Stacking-dependent vibrations and strain-driven band-gap crossovers in Janus carbon pnictide monolayers

- Source: arXiv
- Date: 2026-12-23T19:00:02Z
- Venue: cond-mat.mtrl-sci
- Authors: Hanchen Deng, Wanxing Lin
- Link: https://arxiv.org/abs/2612.39795v1
- Score: 5.0
- Match: 摘要匹配 machine learning molecular dynamics; 近两周发布

**中文摘要：** 二维 IV-V 化合物引起了人们极大的兴趣，因为它们的电子特性对成分和原子堆叠都很敏感。在Janus碳磷元素中，每个C-C键的两端面向不同的磷元素。在这里，我们使用第一性原理计算来比较十种 Janus 碳磷元素及其 Si、Ge、Sn 和 Pb 类似物的两种堆叠。我们还通过机器学习分子动力学 (MLMD) 检查 C$_2$NP 和 Pb$_2$SbBi。 在 C$_2$NP 位于$Γ$ 的最高光学模式中，两个碳原子沿相反方向移动，并且面向 P 的碳的振动重量是面向 N 的碳的振动重量的两倍以上。在下一个较低的模式中，原子同相移动，面向 N 的碳占主导地位。谐波模式分离从 $α$ 中的 19.348 meV 增加到 $β$ 中的 25.223 meV。自洽声子计算预测 $β$-C$_2$NP 从 0 到 1000 K 的上模态会软化 0.813 meV。 在 300 K MLMD 模拟中，八个 $α$-C$_2$NP 轨迹中的七个在 20 ps 内将其初始邻居保持在 2.30 埃以内。对于 P/As、P/Sb 和 As/Sb 外层，碳的 $α$ 和硅的 $β$ 中的无应变间隙较大。双轴张力在 C$_2$PSb 中以 4% 至 5% 的应变反转间隙排序，在 Si$_2$PSb 中以 5% 至 6% 的应变反转间隙排序，但两种堆叠仍然有间隙。这项工作不仅将堆积与位点选择性碳振动和电子间隙联系起来，而且还表明振动和隧道光谱如何区分这两种堆积。
**讨论重点：** 我们还通过机器学习分子动力学 (MLMD) 检查 C$_2$NP 和 Pb$_2$SbBi。在Janus碳磷元素中，每个C-C键的两端面向不同的磷元素。 结合关键词看，阅读时应重点关注机器学习分子动力学相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

## 凝聚态物理强关联体系和多铁性质

### 1. Altermagnetic control of singlet-triplet pairing competition under nonlocal attraction

- Source: arXiv
- Date: 2026-12-31T04:04:53Z
- Venue: cond-mat.supr-con
- Authors: Shuning Tan, Jiayi Shi, Zhe Li, Minghuan Zeng, Huaiming Guo, Tao Ying
- Link: https://arxiv.org/abs/2612.49733v1
- Score: 26.0
- Match: 摘要匹配 Hubbard model; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体可以在零净磁化强度下表现出动量相关的自旋分裂。当单重态和三重态配对都受到相同的最近邻吸引力的青睐时，这种分裂如何改变单重态和三重态配对之间的平衡？使用约束路径量子蒙特卡罗进行具有现场斥力的扩展哈伯德模型，我们发现，在自旋各向同性极限下，增加最近邻吸引力会将连接的单重态 $d$ 波响应的峰值从有限质心动量 $(π,0)$ 和 $(0,π)$ 移动到零动量。 对于强各向异性的自旋相关跳跃，随着吸引力的增加，对称相关的等自旋 $p_x^{\uparrow\uparrow}$ 和 $p_y^{\downarrow\downarrow}$ 峰值超过最大的相连 $d$ 波峰值。两个自旋解析费米面的正交畸变减少了均匀相反自旋配对的相空间，而相反动量的状态在每个自旋带内保持简并。 实空间相关性和有限尺寸趋势进一步表明，等自旋 $p_x^{\uparrow\uparrow}$ 响应比对称反自旋三元组 $p_x^{\uparrow\downarrow}$ 响应在空间上更持久。因此，交变磁带几何形状选择领先三重态对的内部键方向比它们的质心动量更尖锐。我们的研究结果提出了一种通过接近 $d$ 波交变磁体在铜酸盐超导体中实现等自旋 $p$ 波配对的可能途径。
**讨论重点：** 使用约束路径量子蒙特卡罗进行具有现场斥力的扩展哈伯德模型，我们发现，在自旋各向同性极限下，增加最近邻吸引力会将连接的单重态 $d$ 波响应的峰值从有限质心动量 $(π,0)$ 和 $(0,π)$ 移动到零动量。当单重态和三重态配对都受到相同的最近邻吸引力的青睐时，这种分裂如何改变单重态和三重态配对之间的平衡？ 结合关键词看，阅读时应重点关注Hubbard 模型、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Chiral magnons in altermagnetic Co-doped FeSb$_2$

- Source: arXiv
- Date: 2026-12-31T18:49:54Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Alex Moorhouse, Enrico Di Lucente, Michele Simoncelli
- Link: https://arxiv.org/abs/2612.51140v1
- Score: 24.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交替磁体可以容纳相反手性的非简并磁振子模式，将铁磁体的自旋极化磁振子与反铁磁体的补偿磁性相结合，这两者都是自旋电子学的关键。真实材料中的原子尺度无序（包括点缺陷、结构畸变和非晶化）可以稳定交磁构型，同时扰乱磁振子谱。在这里，我们提出了一个第一性原理框架，用于预测除无序平均场处理之外的任意材料中的手性分辨磁振子谱函数。 具体来说，我们在线性自旋波理论的旋转框架方法中推导了磁振子手性公式，而无需对原子结构进行任何假设，并将其与我们最近引入的准酉能带展开过程相结合。对于 15% Co 掺杂的 FeSb$_2$ 候选交流磁体，我们发现最低能量配置表现出高达 9.0 meV 的 d 波磁振子能量分裂，并且局部无序配置与 Luttinger 亚铁磁性 [E. Simoncelli, arXiv:2608.11089 (2026)]，能量仅高 $\sim$0.025 meV/atom，保留了大约一半能量分裂的 d 波磁振子织构，表明合金化可以在缺乏精确的交变磁晶体对称性的情况下稳定具有交变磁振子特征的磁性构型。
**讨论重点：** 在这里，我们提出了一个第一性原理框架，用于预测除无序平均场处理之外的任意材料中的手性分辨磁振子谱函数。真实材料中的原子尺度无序（包括点缺陷、结构畸变和非晶化）可以稳定交磁构型，同时扰乱磁振子谱。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Supervised extrapolation of quantum many-body eigenstates with neural networks

- Source: arXiv
- Date: 2026-12-31T18:50:58Z
- Venue: cond-mat.str-el, cs.LG, physics.comp-ph
- Authors: Shouvik Sur, Sayan Mitra, Chandan Setty
- Link: https://arxiv.org/abs/2612.51148v1
- Score: 20.0
- Match: 摘要匹配 Hubbard model; 标题匹配 quantum many-body; 最近 3 天发布

**中文摘要：** 在量子多体方法中，精确对角化具有独特的优势，可以在不受多体希尔伯特空间指数增长的限制时产生多体哈密顿量的精确本征态。在这里，我们研究了神经量子态在强相关电子系统的计算可承受大小的精确对角化数据上训练后，可以在多大程度上推广到超出当今计算硬件能力的更大系统规模。 我们开发了一类卷积神经网络量子态（NQS），它将相互作用的费米子系统的每个配置映射到多体波函数中的带符号振幅。作为具体实现，我们将此方法应用于一维 $t-t'-U$ Hubbard 模型，并证明 NQS 在较大系统尺寸下逼近多体基态波函数的能力，并将不保真度和能量/位点误差控制在几个百分比之内。 作为一种外推多体波函数本身的方法，我们证明了经过训练的 NQS 可以可靠地重现不属于其训练的可观测量，并讨论了它与学习哈密顿量的激发态的相关性。
**讨论重点：** 在这里，我们研究了神经量子态在强相关电子系统的计算可承受大小的精确对角化数据上训练后，可以在多大程度上推广到超出当今计算硬件能力的更大系统规模。作为具体实现，我们将此方法应用于一维 $t-t'-U$ Hubbard 模型，并证明 NQS 在较大系统尺寸下逼近多体基态波函数的能力，并将不保真度和能量/位点误差控制在几个百分比之内。 结合关键词看，阅读时应重点关注Hubbard 模型、量子多体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 4. Hubbard Models with Higher Symmetries: Tractable Mott Transitions to Kitaev Spin Liquids

- Source: arXiv
- Date: 2026-12-31T18:25:39Z
- Venue: cond-mat.str-el, quant-ph
- Authors: Ya-Cheng Chang, Ruben Verresen, Ramanjit Sohal
- Link: https://arxiv.org/abs/2612.51077v1
- Score: 20.0
- Match: 标题匹配 Hubbard model; 摘要匹配 Mott insulator; 最近 3 天发布

**中文摘要：** 虽然广义对称性的研究为物质相提供了新的线索，但对其与具有现实二体相互作用的费米子模型的相关性的系统理解仍不清楚。在这项工作中，我们通过构建费米-哈伯德模型的框架来弥补这一差距，该模型实现了莫特极限内的任何自旋哈伯德量，同时在所有哈伯德斥力值下保持自旋模型的对称性。这些对称性可以帮助解决哈伯德模型，并且它们的异常可以对相图施加强大的约束。 对于支持局部对称性的伊辛型模型，我们的框架证明了几个已知的可解父哈伯德模型是统一等价的。对于 $d$ 维 Kitaev 型模型，我们将它们嵌入 Hubbard 模型中，与之前研究的 Kitaev-Hubbard 模型不同，通量守恒以及 $\mathbb{Z}_2$ $(d-1)$ 形式对称性是精确的，我们表明需要包含配对项。 这种对称性使得哈伯德模型在某些参数范围内易于处理，我们证明对于任何哈伯德强度，它都可以简化为自由费米子和不受挫横向场伊辛模型。虽然一型对称性在紫外光下是非反常的，但它在莫特相中表现出一种新兴的反常现象。这将基塔耶夫蜂窝模型的无间隙相识别为本质上无间隙的拓扑相，尽管在莫特绝缘体的主体中存在间隙，但具有对称性保护的无间隙物理费米子边界激发。 因此，我们的工作提供了一个框架，通过仅控制跳跃和配对项来研究具有设计对称性的哈伯德模型。
**讨论重点：** 虽然广义对称性的研究为物质相提供了新的线索，但对其与具有现实二体相互作用的费米子模型的相关性的系统理解仍不清楚。在这项工作中，我们通过构建费米-哈伯德模型的框架来弥补这一差距，该模型实现了莫特极限内的任何自旋哈伯德量，同时在所有哈伯德斥力值下保持自旋模型的对称性。 结合关键词看，阅读时应重点关注Hubbard 模型、Mott 绝缘体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 5. Hamiltonian-Informed Neural Network Reconstruction of Spectral Functions in the Impurity Hubbard Model

- Source: arXiv
- Date: 2026-12-31T16:55:38Z
- Venue: cond-mat.str-el, cond-mat.dis-nn, physics.comp-ph
- Authors: Sayan Mitra, Shouvik Sur, Chandan Setty
- Link: https://arxiv.org/abs/2612.50891v1
- Score: 20.0
- Match: 摘要匹配 strongly correlated systems; 标题匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 在强相关系统中计算单粒子谱函数的成本很高，因为希尔伯特空间呈指数增长。我们在精确对角化 (ED) 数据上训练卷积神经网络 (CNN)，以预测具有局部潜在杂质的一维哈伯德模型的动量分辨谱。考虑到粒子添加和粒子去除哈密顿量以及半填充基态能量和波函数，CNN 再现了宽哈伯德能带以及与格林函数零相关的尖锐带隙零子的演化。 经过训练后，它可以快速准确地扫描杂质强度，而无需重复对角化添加/去除扇区。然而，Grad-CAM 归因将混合扇区贡献分配给每个哈伯德带，我们将其追溯到混合神经网络典型输入通道的旋转。这些结果为哈密尔顿知情的代理建立了概念验证，同时暴露了神经网络的一个关键漏洞：速度和准确性并不意味着物理学习。
**讨论重点：** 我们在精确对角化 (ED) 数据上训练卷积神经网络 (CNN)，以预测具有局部潜在杂质的一维哈伯德模型的动量分辨谱。考虑到粒子添加和粒子去除哈密顿量以及半填充基态能量和波函数，CNN 再现了宽哈伯德能带以及与格林函数零相关的尖锐带隙零子的演化。 结合关键词看，阅读时应重点关注强关联体系、Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 6. Inelastic Scattering Between Propagating and Domain-Wall-Bound Magnons in Altermagnets

- Source: arXiv
- Date: 2026-12-31T02:26:27Z
- Venue: cond-mat.mes-hall
- Authors: Chuhan Liu, Zhaozhuo Zeng, Zhejunyu Jin, Jie Liu, Peng Yan
- Link: https://arxiv.org/abs/2612.49606v1
- Score: 19.0
- Match: 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体包含手性分裂磁振子，其频率取决于传播方向，并且它们的磁畴壁引导无间隙束缚磁振子。传播磁振子和壁束缚磁振子之间的非线性散射如何选择双层互变磁体中的传出手性仍不清楚。在这里，我们从理论上研究了正常入射体磁振子和 $d$ 波双层交替磁体中与 $180^\circ$ 磁畴壁结合的磁振子之间的三磁振子散射。 沿壁的能量和动量守恒将汇合（和频）和受激分裂（差频）边带限制为在束缚磁振子的波数处穿过体带的切口。在此切割中，沿着壁法线的刚性分支（这里研究的壁的右手分支）跨越了很宽的频带，而另一个分支仅在其内部的狭窄窗口中打开。 因此，边带可以由该窗口外部的单个手性和其内部的两个手性来承载，除了分支交叉处之外，具有不同的出射波矢量。自旋动力学模拟证实了窗口上方单分支区域中汇合和分裂的预测波矢量，以及分裂的双分支区域中的预测波矢量，其中右手波和弱得多的左手波以相同频率离开壁。 对于局部入射光束，沿壁动量与束缚磁振子相反的分裂波在 $0.310$ THz 处出现 $67.6^\circ\pm 0.4^\circ$ 间隔，接近体色散预测的 $67^\circ$。我们推导了壁上的立方相互作用，并表明它允许两种传出手性。频率窗口源自交变磁带分裂并在简并分支中消失，这表明了磁振子手性的频率选择性控制的途径。
**讨论重点：** 在这里，我们从理论上研究了正常入射体磁振子和 $d$ 波双层交替磁体中与 $180^\circ$ 磁畴壁结合的磁振子之间的三磁振子散射。传播磁振子和壁束缚磁振子之间的非线性散射如何选择双层互变磁体中的传出手性仍不清楚。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 7. Dual-branch Neural Quantum States

- Source: arXiv
- Date: 2026-12-31T05:07:16Z
- Venue: cond-mat.str-el, cond-mat.dis-nn, cs.LG
- Authors: Wenli Duan, Lu Zhong, Lei Wang, Pan Zhang, Ying Tang
- Link: https://arxiv.org/abs/2612.49803v1
- Score: 16.0
- Match: 摘要匹配 quantum spin liquid; 摘要匹配 quantum many-body; 最近 3 天发布

**中文摘要：** 神经量子态（NQS）为量子多体系统提供了强大的框架。传统的 NQS 自然地结合了物理对称性，但依赖于昂贵的马尔可夫链蒙特卡罗采样，而自回归模型允许有效的祖先采样，但面临顺序生成和物理对称性之间的根本张力。在这里，我们介绍 DuoNQS，这是一种新框架，它将这两者协调为单个网络的双分支，既充当保持对称性的波函数又充当自回归采样器。 这种统一可以在不牺牲准确性的情况下实现高效的祖先采样。对于 $J_2/J_1=0.5$ 上周期晶格上的自旋 $1/2$ 方格 $J_1$-$J_2$ 海森堡模型，DuoNQS 可以在单个 GPU 上模拟 $20\times20$ 站点，并且每个变分步骤比最佳基线至少实现 14.77 倍的加速。有限尺寸缩放显示出受抑制的磁序和价键序以及自旋相关性的代数衰减，这意味着无间隙的量子自旋液体。 通过保对称自回归模型，DuoNQS 为探索大规模量子多体系统开辟了新途径。
**讨论重点：** 在这里，我们介绍 DuoNQS，这是一种新框架，它将这两者协调为单个网络的双分支，既充当保持对称性的波函数又充当自回归采样器。神经量子态（NQS）为量子多体系统提供了强大的框架。 结合关键词看，阅读时应重点关注量子自旋液体、量子多体相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 8. Terahertz signatures of Non-Markovian polarization dynamics

- Source: arXiv
- Date: 2026-12-30T22:18:22Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci
- Authors: K. Vasin, V. Ramloll, S. Admassu, L. Prodan, S. Ghara, J. Deisenhofer
- Link: https://arxiv.org/abs/2612.49416v1
- Score: 15.0
- Match: 摘要匹配 multiferroic; 摘要匹配 multiferroic materials; 最近 3 天发布

**中文摘要：** 电极化和磁化动力学中非马尔可夫过程的识别以及由此产生的记忆效应对于磁电和多铁材料的自旋电子应用非常重要。我们开发了一种唯象模型，该模型将电荷、自旋和晶格自由度耦合起来，并且可以通过单个参数揭示非马尔可夫对极化的贡献。 我们示例性地识别了磁电反铁磁体、巨磁阻亚锰矿材料和非磁性分子玻璃形成剂的太赫兹响应中的记忆效应，以展示我们方法的多功能性。特别是，我们的结果开辟了一条定量获取磁电和多铁材料的太赫兹动力学中的非马尔可夫行为和弛豫时间分布的新途径。
**讨论重点：** 我们开发了一种唯象模型，该模型将电荷、自旋和晶格自由度耦合起来，并且可以通过单个参数揭示非马尔可夫对极化的贡献。我们示例性地识别了磁电反铁磁体、巨磁阻亚锰矿材料和非磁性分子玻璃形成剂的太赫兹响应中的记忆效应，以展示我们方法的多功能性。 结合关键词看，阅读时应重点关注多铁性、多铁材料相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 9. First-Principles Spin Hamiltonians from Maximally Localized Magnon Wannier Functions

- Source: arXiv
- Date: 2026-12-30T18:49:27Z
- Venue: cond-mat.mtrl-sci
- Authors: Yaroslav Zhumagulov, Emiliano Cruz-Aranda, Denis Kochan, Oleg V. Yazyev
- Link: https://arxiv.org/abs/2612.49107v1
- Score: 15.0
- Match: 摘要匹配 altermagnetic; 摘要匹配 altermagnet; 最近 3 天发布

**中文摘要：** 第一性原理计算通常通过将磁构型之间的能量差映射到预先固定的自旋哈密顿量上或从刚性原子矩的无穷小旋转来提取磁交换相互作用。在我们的工作中，我们从密度泛函理论中自旋轨道耦合基态的线性响应中推导出自旋哈密顿量。由于磁振子能量本身并不能决定它，因此我们将横向自旋波动转换为最大局域磁振子 Wannier 函数，它代表线性自旋波理论的玻色子。 函数之间的跳跃和配对幅度再现磁振子能量并确定横向于力矩的交换张量。我们在两个系统上演示了该方法。在单层 CrI$_3$ 中，我们将 Dzyaloshinskii-Moriya 耦合确定为拓扑磁振子能隙的起源。在互磁 MnTe 中，我们确定了方向相关的长程耦合，该耦合可分裂相反手性的磁振子。因此，交换相互作用的范围和对称性成为第一原理计算的结果，没有严格的原子矩。
**讨论重点：** 我们在两个系统上演示了该方法。在我们的工作中，我们从密度泛函理论中自旋轨道耦合基态的线性响应中推导出自旋哈密顿量。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 10. Competing spin torques and current-polarity-controlled deterministic switching of antiferromagnets

- Source: arXiv
- Date: 2026-12-30T14:03:48Z
- Venue: cond-mat.mtrl-sci
- Authors: Yizhuo Song, Jiahao Shentu, Chen Wang, Qing Zhang, Jia Zhang
- Link: https://arxiv.org/abs/2612.48491v1
- Score: 15.0
- Match: 摘要匹配 altermagnetic; 摘要匹配 altermagnet; 最近 3 天发布

**中文摘要：** 具有消失净矩和超快自旋动力学的反铁磁体（AFM）对于自旋电子学来说是有希望的。特别是，低对称性 AFM 可以承载自扭矩和有限的 Dzyaloshinskii-Moriya 相互作用 (DMI)，为电写入反铁磁序提供额外的机会。然而，电流感应尼尔矢量切换的直观物理图像仍不清楚。在这里，我们开发了一种双子晶格 AFM 理论，并确定了不同的类场 (FL) 和类阻尼 (DL) 电流极性相关切换机制。 对于 FL 切换，交错场线性耦合到 Néel 矢量以克服各向异性势垒，而 DMI 将均匀场转换为有效的交错场。对于 DL 切换，类抗阻尼 (ADL) 机制与 Gilbert 阻尼竞争，并由 DMI 介导的 ADL 机制进行补充。我们推导出统一的选择标准和封闭形式的切换阈值，并通过第一原理计算和互磁 CrSb 薄膜的随机自旋动力学模拟得到证实。 与我们的理论一致，CrSb(11-20) 通过直接和 DMI 介导的 FL 机制表现出电流极性依赖性开关，并且为了获得足够强的 DL 扭矩，通过直接 ADL 机制。选择标准是必要的，但还不够。当 FL 和 DL 扭矩有利于相反的状态时，最终状态可能会变得随机，除非磁参数或电流方向使一个扭矩占主导地位。我们的理论为反铁磁自旋动力学实验提供了新的见解。
**讨论重点：** 在这里，我们开发了一种双子晶格 AFM 理论，并确定了不同的类场 (FL) 和类阻尼 (DL) 电流极性相关切换机制。特别是，低对称性 AFM 可以承载自扭矩和有限的 Dzyaloshinskii-Moriya 相互作用 (DMI)，为电写入反铁磁序提供额外的机会。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。
