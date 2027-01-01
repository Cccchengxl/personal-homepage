# Latest papers for 程旭丽

Updated: 2027-01-01T05:07:20.089836+00:00
Window: last 14 days

## Notes

- arXiv query failed for 凝聚态物理强关联体系和多铁性质: The read operation timed out
- 凝聚态物理强关联体系和多铁性质 kept previous papers because the current query returned 0 results.

## 机器学习分子动力学模拟与热力学性质

### 1. EMBRACE: Reformulating tensor coupling in equivariant interatomic potentials for efficient atomistic simulations

- Source: arXiv
- Date: 2026-12-29T08:57:40Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Minwoo Kim, Yousung Jung
- Link: https://arxiv.org/abs/2612.46233v1
- Score: 12.0
- Match: 摘要匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 机器学习原子间势（MLIP）扩展了系统尺寸和时间尺度，可进行精确的原子模拟，从而能够对宏观分子和材料特性进行微观描述。尽管等变表示系统地描述了原子几何形状，但球面张量乘积成本阻碍了大型复杂系统的准确、快速和稳定的模拟。我们引入了 EMBRACE，它将角度分辨率与方向张量耦合程度分开。 An exact factorization of irreducible Cartesian tensor products reuses shared contractions without changing the retained equivariant maps, while higher degree invariant projections encode finer angular correlations in scalar messages.在 3BPA 上，混合耦合以低得多的评估成本接近全张量积力精度。 Hybrid coupling also achieves high accuracy for both forces and liquid water polarizability in NequIP, demonstrating its transferability beyond EMBRACE. 在分子和材料基准方面，EMBRACE 支持超出训练条件的准确、快速和稳定的动力学，并扩展到要求苛刻的材料模拟的普遍潜力。
**讨论重点：** 我们引入了 EMBRACE，它将角度分辨率与方向张量耦合程度分开。尽管等变表示系统地描述了原子几何形状，但球面张量乘积成本阻碍了大型复杂系统的准确、快速和稳定的模拟。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 2. Phase Diagram Construction Using Universal Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-23T00:26:57Z
- Venue: cond-mat.mtrl-sci
- Authors: Kareem Abdelmaqsoud, Karim Gadelrab
- Link: https://arxiv.org/abs/2612.38088v1
- Score: 9.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 传统上，构建原子相图需要运行广泛的密度泛函理论 (DFT) 计算来训练给定感兴趣材料的自定义原子间势，这是一个耗时且计算密集型的瓶颈。通用机器学习原子间势 (uMLIP) 可以在多种材料上构建相图，而无需获取 DFT 数据。在这里，我们通过使用热力学积分计算 Al--Ge 和 Al--Si 二元相图以及 Al--Ge--Si 三元共晶谷来评估四种 uMLIP。 All four potentials reproduce the overall features of both phase diagrams. PBE-trained potentials underestimate the melting points of Al, Ge and Si and the binary eutectic temperatures.对模拟配置的直接 DFT 计算表明，大部分 Ge 和 Si 误差来自 PBE 本身，电势的贡献较小但不可忽略。将训练函数切换为 r$^{2}$SCAN 可以大大减少 Ge 和 Si 的误差，并使二元共晶温度接近实验温度，部分是通过消除误差来实现的。 Furthermore, uMLIPs qualitatively capture the trend describing the effect of increasing the Si concentration on the ternary eutectic valley.由于参考函数、训练集覆盖范围和势拟合质量的综合误差，uMLIP 计算的相图的准确性无法从静态基准（例如能量和力误差）推断出来。 Phase diagrams therefore provide a demanding, engineering-relevant thermodynamic benchmark that is useful for the development of uMLIPs.
**讨论重点：** 因此，相图提供了一个要求严格、与工程相关的热力学基准，对于 uMLIP 的开发非常有用。将训练函数切换为 r$^{2}$SCAN 可以大大减少 Ge 和 Si 的误差，并使二元共晶温度接近实验温度，部分是通过消除误差来实现的。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 3. Magnetic Interatomic Potentials with Equivariant Cartesian Tensor Networks

- Source: arXiv
- Date: 2026-12-25T16:09:35Z
- Venue: cond-mat.mtrl-sci
- Authors: Mingxiang Zhang, Yang Zhou, Qun Chen, Longjiang Deng, Mingjian Wen
- Link: https://arxiv.org/abs/2612.42249v1
- Score: 8.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 磁性材料的特性与原子结构和磁序之间的相互作用密切相关。由于磁相互作用的复杂性及其对局部原子环境的依赖，在原子模拟中捕获这种相互作用仍然具有挑战性。在这里，我们介绍 CarNet-M，一种适用于磁性和非磁性系统的机器学习原子间势。该模型使用不可约笛卡尔张量表示原子环境和局部磁矩，尊重空间和时间反转对称性。 当所有磁矩消失时，它自然会减少到其非磁性对应物，从而无需磁矩标签即可进行预训练。 CarNet-M 准确预测不同磁性材料的能量、原子力和磁力以及应力，在 FeAl、CrN 和 FePd 基准上优于现有的磁势。在铁中，它捕获了原子运动对居里温度的影响，并通过有针对性的细化，捕获了压力引起的 bcc--hcp 磁结构转变。 值得注意的是，在对铁进行微调时，在没有磁矩标签的 MatPES 上进行预训练可以恢复显式磁预训练的大部分优势，甚至可以预测固定原子几何形状下磁态之间的能量差异。这些发现开辟了一条利用现有大规模原子数据集开发磁性原子间势的途径。
**讨论重点：** 在这里，我们介绍 CarNet-M，一种适用于磁性和非磁性系统的机器学习原子间势。该模型使用不可约笛卡尔张量表示原子环境和局部磁矩，尊重空间和时间反转对称性。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 4. Quantum-Aware Fifth-Generation High-Dimensional Neural Network Potentials

- Source: arXiv
- Date: 2026-12-21T11:24:21Z
- Venue: physics.chem-ph, cond-mat.mtrl-sci, physics.comp-ph
- Authors: Alexander L. M. Knoll, Maite Böhm, Jörg Behler
- Link: https://arxiv.org/abs/2612.34559v1
- Score: 8.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 机器学习潜力 (MLP) 有望将量子力学的准确性转移到大规模原子模拟。为了实现这一目标，他们需要捕获系统的底层物理原理。因此，人们提出了几代 MLP，通过结合额外的物理原理将其范围扩展到日益复杂的系统。尽管如此，如果势能面取决于电子结构的细节（当前 MLP 中未考虑这一点），则现有方法不适用。 在这里，我们通过引入基于描述符的量子感知第五代高维神经网络势（5G-HDNNP）克服了这一限制，该描述符携带有关电子结构的明确信息，使它们在物理上可解释。该方法作为模块化 Python 库实现，有助于与多种类型的 MLP 组合，并针对一系列具有挑战性的基准系统展示了其性能。 5G-HDNNP 可用作计算恒电位仪，将模拟扩展到大规范系综。
**讨论重点：** 该方法作为模块化 Python 库实现，有助于与多种类型的 MLP 组合，并针对一系列具有挑战性的基准系统展示了其性能。为了实现这一目标，他们需要捕获系统的底层物理原理。 结合关键词看，阅读时应重点关注神经网络势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 5. Machine learning interatomic potentials for electrochemistry: Merging GRACE with ACKS2 charge equilibration

- Source: arXiv
- Date: 2026-12-18T10:07:06Z
- Venue: physics.chem-ph, cond-mat.mtrl-sci
- Authors: Linus C. Erhard, Johannes Schörghuber, Liangzhao Huang, Yury Lysogorskiy, Aleix Comas-Vives, Ralf Drautz
- Link: https://arxiv.org/abs/2612.30432v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 在所需的长度和时间尺度上模拟电气化系统以匹配实验观察结果是原子建模的主要挑战。机器学习潜力原则上能够达到这些时间尺度；然而，它们通常无法包含电荷转移、长程相互作用和不同电化学势等形式所需的物理现象。 在这项工作中，我们将图原子簇扩展（GRACE）机器学习原子间势方案与近似二阶的原子凝聚 Kohn-Sham 密度泛函理论（ACKS2）（一种先进的电荷平衡方案）连接起来。我们使用固定的原子中心外部势来训练密度泛函理论（DFT）计算的模型，该模型可以探测金属和绝缘体的电子响应。我们证明该模型能够适当地区分金属响应和介电响应。 最后，我们将该模型应用于两个系统：带电的铜-水界面和水中的溶剂化铁离子。在对保持在固定电压下的两个铜电极之间的水膜进行分子动力学模拟时，该模型再现了与电极接触的水的特征响应，该响应将其氢原子转向负极并化学吸附在正极上。 此外，由于该模型以氧化态为输入，因此它为$\mathrm{Fe}^{2+}$和$\mathrm{Fe}^{3+}$提供了单独的非绝热势能面，这使我们能够计算$\mathrm{Fe}^{2+}$/$\mathrm{Fe}^{3+}$自交换反应的重组能。
**讨论重点：** 我们使用固定的原子中心外部势来训练密度泛函理论（DFT）计算的模型，该模型可以探测金属和绝缘体的电子响应。机器学习潜力原则上能够达到这些时间尺度；然而，它们通常无法包含电荷转移、长程相互作用和不同电化学势等形式所需的物理现象。 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 6. Deep machine learning interatomic potential for vanadium oxide

- Source: arXiv
- Date: 2026-12-17T07:43:13Z
- Venue: cond-mat.mtrl-sci
- Authors: Jemal Yimer Damte, Hassan Ataalite, Jiri Houska
- Link: https://arxiv.org/abs/2612.29459v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 二氧化钒是一种技术上重要的热致变色材料，具有多种应用。使用密度泛函理论参考数据为 VO2 开发了深度机器学习原子间势，涵盖热致变色多晶型 VO2 (R) 和 VO2 (M1)、非热致变色多晶型 VO2 (A) 和 VO2 (B)、其他化学计量包括 V2O3、V3O5、V3O7 和 V2O5、缩放的块体电池、含空位构型、低指数表面和有限温度环境。 参考计算采用 DFT+U，将有效哈伯德 U 参数应用于 V 3d 态，同时通过 300-1200 K 的并发学习逐步扩展构型空间。例如，独立的相位和温度分辨测试得出 VO2 (R) 和 VO2 (R) 的能量 RMSE 值为 2.70-4.93 meV/atom，力 RMSE 值为 0.144-0.233 eV/Angstrom (M1)，以及合理再现的晶格参数、线性热膨胀系数和部分径向分布函数。 沿所有三个笛卡尔方向进行的应力应变模拟得出 VO2 (R) 的杨氏模量约为 141 GPa，VO2 (M1) 的杨氏模量约为 130 GPa。总体而言，开发的潜力提供了对主要 VO2 相的能量、结构、热和机械行为的准确且计算有效的描述，而对其他 VO2 多晶型物和 VOx 化学计量的计算提供了超出主要 R/M1 验证集的更广泛的结构评估。
**讨论重点：** 二氧化钒是一种技术上重要的热致变色材料，具有多种应用。使用密度泛函理论参考数据为 VO2 开发了深度机器学习原子间势，涵盖热致变色多晶型 VO2 (R) 和 VO2 (M1)、非热致变色多晶型 VO2 (A) 和 VO2 (B)、其他化学计量包括 V2O3、V3O5、V3O7 和 V2O5、缩放的块体电池、含空位构型、低指数表面和有限温度环境。 结合关键词看，阅读时应重点关注机器学习原子间势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 7. FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces

- Source: arXiv
- Date: 2026-12-15T06:20:56Z
- Venue: cond-mat.mtrl-sci
- Authors: Taiping Hu, Runze Liu, Li Fu, Chang Han, Siyuan Liu, Tianze Zheng
- Link: https://arxiv.org/abs/2612.23832v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 机器学习原子间势（MLIP）对散装材料具有相当先进的原子模拟，但其在锂离子电池固体电解质界面（SEI）中的应用仍然具有挑战性。电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。该框架针对涂抹的倒易空间电荷密度以及总能量和原子力进行端到端训练，而不需要分区衍生的原子电荷标签。 我们进一步构建了一个数据集，其中包含金属锂、锂化石墨和锂化硅阳极的超过 124,000 种界面配置，搭配涵盖 3 种常见锂盐、20 种主要电解质溶剂和 20 种添加剂的电解质配方。广泛的评估表明，FACTO-ACKS2 不仅在探索的配方空间内实现了高精度，而且还可以在长时间尺度的反应轨迹、大尺寸界面系统，甚至我们的训练集中未见过的溶剂和添加剂分子中稳健地推广。 总体而言，通过集成倒易空间电荷密度、能量和力监控，FACTO-ACKS2 能够对复杂电化学界面进行预测性、第一性原理准确的模拟，同时保持明确的电子保真度。
**讨论重点：** 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。 电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 8. CatHamIP: A Unified Machine Learning Interatomic Potential and Electronic Hamiltonian Model for Heterogeneous Catalysis

- Source: arXiv
- Date: 2026-12-14T03:10:36Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci, physics.chem-ph
- Authors: Taishiro Wakamiya, Atsushi Ishikawa
- Link: https://arxiv.org/abs/2612.21401v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 在表面测试结构上，CatHamIP 预测吸附能、能带能量和 d 能带中心的准确度接近两个单独训练的独立模型，一个仅针对能量、力和应力，另一个针对哈密顿矩阵和磁矩。它还再现了金属和合金的吸附能与 d 带中心之间众所周知的相关性。对于 Cu(111) 上的 H$_2$ 解离吸附，相对于气相 H$_2$ 和清洁表面的活化能与沿反应路径的 DFT 计算非常吻合。 从预测的哈密顿矩阵获得的 H$_2$ 反键 $σ^*$ 轨道的占据在过渡态之前急剧增加，如 DFT 中那样，从电子结构角度捕获了 H--H 键的弱化和裂解。在 Co(0001) 上 O 的分子动力学中，O 键合 Co 原子的 d 能带交换分裂与 Co--O 距离呈正相关，再次再现了 DFT 结果。 CatHamIP 使电子结构分析能够直接集成到几何优化、反应路径搜索和分子动力学模拟中。
**讨论重点：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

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
- Score: 6.0
- Match: 摘要匹配 machine learning molecular dynamics; 近两周发布

**中文摘要：** Two-dimensional IV-V compounds have attracted considerable interest because their electronic properties are sensitive to both composition and atomic stacking.在Janus碳磷元素中，每个C-C键的两端面向不同的磷元素。在这里，我们使用第一性原理计算来比较十种 Janus 碳磷元素及其 Si、Ge、Sn 和 Pb 类似物的两种堆叠。我们还通过机器学习分子动力学 (MLMD) 检查 C$_2$NP 和 Pb$_2$SbBi。 在 C$_2$NP 位于$Γ$ 的最高光学模式中，两个碳原子沿相反方向移动，并且面向 P 的碳的振动重量是面向 N 的碳的振动重量的两倍以上。 In the next lower mode, the atoms move in phase and the N-facing carbon dominates. The harmonic mode separation increases from 19.348 meV in $α$ to 25.223 meV in $β$. Self-consistent phonon calculations predict a 0.813 meV softening of the upper mode in $β$-C$_2$NP from 0 to 1000 K. 在 300 K MLMD 模拟中，八个 $α$-C$_2$NP 轨迹中的七个在 20 ps 内将其初始邻居保持在 2.30 埃以内。对于 P/As、P/Sb 和 As/Sb 外层，碳的 $α$ 和硅的 $β$ 中的无应变间隙较大。双轴张力在 C$_2$PSb 中以 4% 至 5% 的应变反转间隙排序，在 Si$_2$PSb 中以 5% 至 6% 的应变反转间隙排序，但两种堆叠仍然有间隙。这项工作不仅将堆积与位点选择性碳振动和电子间隙联系起来，而且还表明振动和隧道光谱如何区分这两种堆积。
**讨论重点：** 我们还通过机器学习分子动力学 (MLMD) 检查 C$_2$NP 和 Pb$_2$SbBi。在Janus碳磷元素中，每个C-C键的两端面向不同的磷元素。 结合关键词看，阅读时应重点关注机器学习分子动力学相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

## 凝聚态物理强关联体系和多铁性质

### 1. Néel-Order-Driven Large Anomalous Hall Effect in a Metallic Near-Room-Temperature Altermagnet

- Source: arXiv
- Date: 2026-12-30T08:51:23Z
- Venue: cond-mat.mtrl-sci
- Authors: Banik Rai, Nayana Devaraj, Sandip Kumar Kuila, Sourav Kanthal, Matthias Gutmann, Khokan Bhattacharya
- Link: https://arxiv.org/abs/2612.48028v1
- Score: 24.0
- Match: 摘要匹配 ferromagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体提供了一种自发霍尔响应的途径，而无需与铁磁性相关的大杂散场，但在块状金属交变磁体中实验实现相当大的反常霍尔效应（AHE）仍然难以实现。在这里，我们证明了 MnPtAl 中存在大量自发 AHE，MnPtAl 是一种在室温附近有序排列的金属变磁候选材料。结合磁输运、磁化、单晶中子衍射和第一性原理计算，我们确定了 Cm'c'm 磁结构，它允许面外反常霍尔响应。 霍尔信号表现出磁滞切换，即使净磁化消失也仍然存在，这揭示了超出传统磁化驱动霍尔传输的贡献。零场霍尔电导率在 2~K 时达到 -44 S/cm，比半导体交流磁体 α-MnTe 和 FeS 的报告值大两到三个数量级。霍尔响应的分解表明，自发霍尔信号由尼尔阶相关贡献主导，部分抵消了相反的磁化依赖贡献。 在低温下，反常霍尔电导率几乎与纵向电导率无关，这表明主要是内在起源，这与第一性原理计算一致，该计算产生了具有可比量级的贝里曲率驱动的霍尔电导率，与尼尔定律相反。我们的结果表明 MnPtAl 是一种金属霍尔活性交流磁体，其自发霍尔响应主要受尼尔阶控制。
**讨论重点：** 交变磁体提供了一种自发霍尔响应的途径，而无需与铁磁性相关的大杂散场，但在块状金属交变磁体中实验实现相当大的反常霍尔效应（AHE）仍然难以实现。在这里，我们证明了 MnPtAl 中存在大量自发 AHE，MnPtAl 是一种在室温附近有序排列的金属变磁候选材料。 结合关键词看，阅读时应重点关注铁磁性、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Emergence of a superconducting $T_c$ plateau in imbalanced trilayer Hubbard model

- Source: arXiv
- Date: 2026-12-30T11:05:24Z
- Venue: cond-mat.supr-con, cond-mat.str-el
- Authors: Xingfu Cai, Xun Liu, Mi Jiang
- Link: https://arxiv.org/abs/2612.48225v1
- Score: 18.0
- Match: 标题匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 在 Bi$_2$Sr$_2$Ca$_2$Cu$_3$O$_{10+δ}$ 铜酸盐中，超导 (SC) 转变温度 $T_c$ 形成从最佳掺杂延伸到过掺杂区域的平台，而不是铜酸盐中的一般圆顶。受这种异常现象的启发，我们使用动态簇量子蒙特卡罗计算研究了一系列平均空穴掺杂水平下的不平衡三层哈伯德模型，重点关注$T_c$如何取决于欠掺杂内层（IL）和过掺杂外层（OL）之间的空穴分布。 我们发现在宽平均空穴掺杂区 $δ_\mathrm{avg} = 0.1$ 至 0.175 中存在 $T_c$ 平台，并且 IL 和 OL 之间的相互作用增强了 IL 中主要存在的 SC 不稳定性。我们的结果不仅表明IL和OL之间的空穴分布可能是$T_c$平台的关键因素，而且还提供了一种可能的途径，通过层间空穴分布的精细调整在其他多层铜酸盐超导体中实现更高的$T_c$。
**讨论重点：** 受这种异常现象的启发，我们使用动态簇量子蒙特卡罗计算研究了一系列平均空穴掺杂水平下的不平衡三层哈伯德模型，重点关注$T_c$如何取决于欠掺杂内层（IL）和过掺杂外层（OL）之间的空穴分布。我们发现在宽平均空穴掺杂区 $δ_\mathrm{avg} = 0.1$ 至 0.175 中存在 $T_c$ 平台，并且 IL 和 OL 之间的相互作用增强了 IL 中主要存在的 SC 不稳定性。 结合关键词看，阅读时应重点关注Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 3. Competing spin torques and current-polarity-controlled deterministic switching of antiferromagnets

- Source: arXiv
- Date: 2026-12-30T14:03:48Z
- Venue: cond-mat.mtrl-sci
- Authors: Yizhuo Song, Jiahao Shentu, Chen Wang, Qing Zhang, Jia Zhang
- Link: https://arxiv.org/abs/2612.48491v1
- Score: 17.0
- Match: 摘要匹配 altermagnetic; 摘要匹配 altermagnet; 最近 3 天发布

**中文摘要：** 具有消失净矩和超快自旋动力学的反铁磁体（AFM）对于自旋电子学来说是有希望的。特别是，低对称性 AFM 可以承载自扭矩和有限的 Dzyaloshinskii-Moriya 相互作用 (DMI)，为电写入反铁磁序提供额外的机会。然而，电流感应尼尔矢量切换的直观物理图像仍不清楚。在这里，我们开发了一种双子晶格 AFM 理论，并确定了不同的类场 (FL) 和类阻尼 (DL) 电流极性相关切换机制。 对于 FL 切换，交错场线性耦合到 Néel 矢量以克服各向异性势垒，而 DMI 将均匀场转换为有效的交错场。对于 DL 切换，类抗阻尼 (ADL) 机制与 Gilbert 阻尼竞争，并由 DMI 介导的 ADL 机制进行补充。我们推导出统一的选择标准和封闭形式的切换阈值，并通过第一原理计算和互磁 CrSb 薄膜的随机自旋动力学模拟得到证实。 与我们的理论一致，CrSb(11-20) 通过直接和 DMI 介导的 FL 机制表现出电流极性依赖性开关，并且为了获得足够强的 DL 扭矩，通过直接 ADL 机制。选择标准是必要的，但还不够。当 FL 和 DL 扭矩有利于相反的状态时，最终状态可能会变得随机，除非磁参数或电流方向使一个扭矩占主导地位。我们的理论为反铁磁自旋动力学实验提供了新的见解。
**讨论重点：** 在这里，我们开发了一种双子晶格 AFM 理论，并确定了不同的类场 (FL) 和类阻尼 (DL) 电流极性相关切换机制。特别是，低对称性 AFM 可以承载自扭矩和有限的 Dzyaloshinskii-Moriya 相互作用 (DMI)，为电写入反铁磁序提供额外的机会。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 4. Absence of superconductivity in the half-filled $t$-$J$-$U$ model

- Source: arXiv
- Date: 2026-12-30T10:49:28Z
- Venue: cond-mat.str-el, cond-mat.supr-con, math-ph
- Authors: Benedikt Fauseweh
- Link: https://arxiv.org/abs/2612.48203v1
- Score: 17.0
- Match: 摘要匹配 Hubbard model; 摘要匹配 ferromagnetism; 最近 3 天发布

**中文摘要：** 我们证明了 $t$-$J$-$U$ 模型的基态、具有现场斥力 $U>0$ 的哈伯德模型以及相邻位置之间的附加反铁磁交换 $J\ge0$ 在半填充时不表现出超导非对角长程有序。对于每个最大度至多 $Δ$ 且对于 $JΔ\le4U$ 的连通二部图，双粒子约简密度矩阵的最大特征值是位点数量 $V$ 中的 $o(V)$。 在方形晶格上，这排除了各种理论计算为半填充模型预测的 $d$ 波薄纱超导性，包括它与反铁磁性的共存。该证明扩展了我们最近对哈伯德模型的结果，我们重点关注证明技术中所需的更改。本文的结果已经在精益定理证明器中得到了形式化验证。
**讨论重点：** 我们证明了 $t$-$J$-$U$ 模型的基态、具有现场斥力 $U>0$ 的哈伯德模型以及相邻位置之间的附加反铁磁交换 $J\ge0$ 在半填充时不表现出超导非对角长程有序。对于每个最大度至多 $Δ$ 且对于 $JΔ\le4U$ 的连通二部图，双粒子约简密度矩阵的最大特征值是位点数量 $V$ 中的 $o(V)$。 结合关键词看，阅读时应重点关注Hubbard 模型、铁磁性相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 5. Cubanite CuFe$_2$S$_3$: An earth-abundant altermagnet candidate with magnetic order at room temperature

- Source: arXiv
- Date: 2026-12-30T03:32:01Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Tomas Rojas, Ruhi Thorat
- Link: https://arxiv.org/abs/2612.47669v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 在没有自旋轨道耦合的情况下，交变磁体没有净磁化强度，但它们的电子能带因自旋而分裂。我们通过对称性分析和密度泛函计算表明，立方石矿物 CuFe$_2$S$_3$ 含有丰富的元素，在室温下具有反铁磁性，是一种具有带隙的候选 $d$ 波交替磁体。它的 Fe 原子形成平行自旋对。上下对通过镜像平面和滑移平面相关，但不通过反转或平移相关。 因此，$k_a$ 和 $k_b$ 中的分裂是奇数，并且在平面 $k_a=0$ 和 $k_b=0$ 以及垂直于 $a$ 和 $b$ 的区域面上消失。一项已发表的能带路径完全位于这些平面上，这解释了为什么它的能带被描述为自旋简并的。沿着我们的能带路径，在使用 PBE+$U$ 测量的结构中，在能带边缘 1 eV 范围内，分裂达到 190 meV。 Hubbard $U$ 的最大值在 128 到 249 meV 之间变化；在 k 点为 190 meV，HSE06 混合泛函给出 165 meV。 当 Fe 上的 $U=6$ eV 和 Cu 上的 8 eV 时，但 HSE06 的原子位置不同，两个能量几乎相等的扭曲结构位于未扭曲结构下方；没有自旋轨道耦合，它们保持分裂及其节点平面。在测量的结构中，用 LDA+$U$ 计算的自旋轨道耦合将最大分裂改变了不到 10 meV，并将节平面上的简并度提升到 $Γ$，其中沿着 Néel 矢量的自旋分量仍然消失。 自旋更倾向于 $a$ 轴，并且中子衍射发现沿 $b$ 出现弱净矩，尽管其计算尺寸太大。
**讨论重点：** 在没有自旋轨道耦合的情况下，交变磁体没有净磁化强度，但它们的电子能带因自旋而分裂。我们通过对称性分析和密度泛函计算表明，立方石矿物 CuFe$_2$S$_3$ 含有丰富的元素，在室温下具有反铁磁性，是一种具有带隙的候选 $d$ 波交替磁体。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 6. Antisymmetric spin transport in antiferroaxial altermagnets

- Source: arXiv
- Date: 2026-12-29T09:42:01Z
- Venue: cond-mat.mes-hall, cond-mat.mtrl-sci
- Authors: Hikaru Watanabe
- Link: https://arxiv.org/abs/2612.46296v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体无需自旋轨道耦合 (SOC) 即可产生自旋电流，例如 $d$ 波交变磁体中的自旋分离器效应。我们证明 $g$ 波和 $i$ 波反铁轴互变磁体允许在基面产生纯反对称线性自旋响应。尽管对称性允许，但在没有 SOC 和轨道磁性的情况下，任何自旋守恒静态单体哈密顿量的响应都会消失。电子-电子碰撞会产生自旋霍尔效应和自旋能斯特效应。 在二维模型中，在杂质主导的弹道状态下，效应分别缩放为 $T^2$ 和 $T^3\log(T_0/T)$。讨论了他们观察的候选材料。
**讨论重点：** 在二维模型中，在杂质主导的弹道状态下，效应分别缩放为 $T^2$ 和 $T^3\log(T_0/T)$。我们证明 $g$ 波和 $i$ 波反铁轴互变磁体允许在基面产生纯反对称线性自旋响应。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 7. Distinguishing magnetic and scalar modulations in layered d-wave altermagnets

- Source: arXiv
- Date: 2026-12-29T09:29:26Z
- Venue: cond-mat.mtrl-sci
- Authors: Meysam Bagheri Tagani, Carmine Autieri, Sahar Izadi Vishkayi
- Link: https://arxiv.org/abs/2612.46282v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** In RbV$_2$Se$_2$O, spin contrast repeats over twice the distance between neighboring topographic stripes.这个比率是否可以确定条纹的磁性起源？对于独立的自旋扇区，我们表明纵向自旋场和相等强度的标量势在电子密度中产生相同的二次谐波。 At the fundamental wave vector, however, the two fields interchange the spin and charge amplitudes.在弱场中，当两个自旋群体响应时，较大的基本振幅表明耦合较强。 在 RbV$_2$Se$_2$O 和 KV$_2$Se$_2$O 的四能带模型中，折叠能带之间的竞争可以将感应密度谐波的最大值从节点移动到自旋调制的极值。单独的局部自旋位移也可以在隧道谱中产生二次谐波。对于两个等效的缺陷共振，它们的倒数谱之间的差的三次谐波揭示了额外的标量偏移。
**讨论重点：** 在 RbV$_2$Se$_2$O 中，自旋对比度的重复次数是相邻地形条纹之间距离的两倍。这个比率是否可以确定条纹的磁性起源？ 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 8. Twisted Antiferromagnetic Bilayers: An Ideal Platform for Odd-Parity Magnetism

- Source: arXiv
- Date: 2026-12-30T16:18:47Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Yichen Liu, Junxi Yu, Cheng-Cheng Liu
- Link: https://arxiv.org/abs/2612.48766v1
- Score: 14.0
- Match: 摘要匹配 altermagnet; 最近 3 天发布

**中文摘要：** 奇偶校验磁体最近作为一类独特的补偿磁体出现，具有非常规的自旋响应。然而，实现它们的通用且可调的平台仍然难以捉摸。在这里，我们证明，用面内矩扭转两个共线反铁磁范德华单层提供了共面奇宇称磁性的通用途径。通过完整的自旋群分类，我们确定了单层对称性和堆叠操作（包括扭曲、滑动和层翻转）如何控制 $p$ 波和 $f$ 波自旋极化的出现。 我们为 $p$ 波和 $f$ 波扭曲奇宇称磁体构建了具有自旋相关层间跳跃的紧束缚模型，并证明与扭曲交替磁体相比，奇宇称自旋极化需要层间杂化。第一性原理计算分别预测扭曲 CoPS$_3$ 和扭曲 MnPSe$_3$ 双层中的 $p$ 波磁性和 $f$ 波磁性。 我们进一步证明，前者的埃德尔斯坦响应和后者的二阶自旋电流可以通过改变扭转角或栅极控制的化学势来调整大小并反转符号。我们的研究结果将扭曲的反铁磁双层作为设计奇宇称磁性及其新兴特性的通用且高度可调的平台。
**讨论重点：** 我们为 $p$ 波和 $f$ 波扭曲奇宇称磁体构建了具有自旋相关层间跳跃的紧束缚模型，并证明与扭曲交替磁体相比，奇宇称自旋极化需要层间杂化。然而，实现它们的通用且可调的平台仍然难以捉摸。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 9. Asymmetric and Scalable Electronic Hysteresis Induced by Ratchetlike Charge Injections in Van der Waals Heterostructures

- Source: arXiv
- Date: 2026-12-30T12:17:05Z
- Venue: cond-mat.mes-hall, cond-mat.mtrl-sci
- Authors: Linshang Chen, Rui Mei, Heng Wu, Zhengyu Su, Kenji Watanabe, Takashi Taniguchi
- Link: https://arxiv.org/abs/2612.48337v1
- Score: 14.0
- Match: 摘要匹配 ferroelectricity; 最近 3 天发布

**中文摘要：** 最近在本质上非极性石墨烯/六方氮化硼（hBN）异质结构中报道了异常铁电类电子磁滞现象，并广泛用于实现电可切换超导性、相关绝缘体和神经形态功能。这种异常滞后现象的起源仍存在争议，阻碍了其应用。这些建议包括莫尔驱动的电荷转移、六方氮化硼之间的扭转角、导电滑动铁电和介电缺陷。 在这里，我们研究了双门控六方氮化硼/石墨烯/六方氮化硼异质结构的详细滞后输运特性。共享相同莫尔条纹和扭转角配置的两个器件表现出截然不同的迟滞响应，使我们能够明确排除莫尔条纹引起的和扭转角相关的机制。 此外，棘轮状电荷注入会产生非常规磁滞，这种磁滞明显不对称，并且随着外部电场的扫描范围连续扩展，这与具有相对于零场对称的固定矫顽场的传统铁电行为形成鲜明对比。这些观察结果对自发层间电极化的理论场景提出了挑战，并促使我们考虑六方氮化硼薄片内的缺陷。 我们的分析和模拟表明，缺陷和导电沟道之间的相互作用在诱发棘轮状电荷注入和异常磁滞方面发挥着重要作用。我们的工作为基于石墨烯的范德华异质结构中电子磁滞的起源提供了更多见解，并且对不对称和可扩展电子磁滞的观察可能会导致新一代超快存储器和突触设备。
**讨论重点：** 在这里，我们研究了双门控六方氮化硼/石墨烯/六方氮化硼异质结构的详细滞后输运特性。这种异常滞后现象的起源仍存在争议，阻碍了其应用。 结合关键词看，阅读时应重点关注铁电性相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 10. Charge-to-spin conversion and nonlinear Hall transport in graphene controlled by in-plane polarization switching of ferroelectric GeSe

- Source: arXiv
- Date: 2026-12-30T10:10:32Z
- Venue: cond-mat.mes-hall
- Authors: Yaroslav Zhumagulov, Marko Milivojević
- Link: https://arxiv.org/abs/2612.48155v1
- Score: 14.0
- Match: 摘要匹配 ferroelectricity; 最近 3 天发布

**中文摘要：** 面内铁电提供了一种选择性控制石墨烯中自旋积累和非线性电荷传输的方法。利用第一原理下折叠和对称性分析，我们研究了单层 GeSe 面内铁电极化的切换如何影响石墨烯。我们预测，逆转铁电极化同时逆转了石墨烯中电流感应的面外自旋积累和非线性霍尔电流。 相比之下，传统的自旋霍尔电导率保持不变，这提供了一种区分埃德尔斯坦和自旋霍尔对面外自旋信号的贡献的方法。石墨烯中寿命最长的自旋几乎沿着极化轴分布。我们对邻近引起的自旋轨道相互作用的微观分析解释了铁电切换如何逆转面外自旋积累，同时保持自旋寿命各向异性。 我们的结果表明，自旋累积和霍尔传输的组合测量可以实现铁电态的电读出，并区分极化切换和层间滑动。
**讨论重点：** 利用第一原理下折叠和对称性分析，我们研究了单层 GeSe 面内铁电极化的切换如何影响石墨烯。我们预测，逆转铁电极化同时逆转了石墨烯中电流感应的面外自旋积累和非线性霍尔电流。 结合关键词看，阅读时应重点关注铁电性相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。
