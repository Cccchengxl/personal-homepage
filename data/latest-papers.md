# Latest papers for 程旭丽

Updated: 2026-12-28T04:29:44.990864+00:00
Window: last 14 days

## Notes

- arXiv query failed for 机器学习分子动力学模拟与热力学性质: HTTP Error 429: Unknown Error
- 机器学习分子动力学模拟与热力学性质 kept previous papers because the current query returned 0 results.

## 机器学习分子动力学模拟与热力学性质

### 1. Phase Diagram Construction Using Universal Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-23T00:26:57Z
- Venue: cond-mat.mtrl-sci
- Authors: Kareem Abdelmaqsoud, Karim Gadelrab
- Link: https://arxiv.org/abs/2612.38088v1
- Score: 16.0
- Match: 标题匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 传统上，构建原子相图需要运行广泛的密度泛函理论 (DFT) 计算来训练给定感兴趣材料的自定义原子间势，这是一个耗时且计算密集型的瓶颈。通用机器学习原子间势 (uMLIP) 可以在多种材料上构建相图，而无需获取 DFT 数据。在这里，我们通过使用热力学积分计算 Al--Ge 和 Al--Si 二元相图以及 Al--Ge--Si 三元共晶谷来评估四种 uMLIP。 所有四个势均再现了两个相图的整体特征。 PBE 训练的势低估了 Al、Ge 和 Si 的熔点以及二元共晶温度。对模拟配置的直接 DFT 计算表明，大部分 Ge 和 Si 误差来自 PBE 本身，电势的贡献较小但不可忽略。将训练函数切换为 r$^{2}$SCAN 可以大大减少 Ge 和 Si 的误差，并使二元共晶温度接近实验温度，部分是通过消除误差来实现的。 此外，uMLIP 定性地捕捉了描述增加 Si 浓度对三元共晶谷影响的趋势。由于参考函数、训练集覆盖范围和势的拟合质量的综合误差，uMLIP 计算的相图的准确性无法从静态基准（例如能量和力误差）推断出来。因此，相图提供了一个要求严格、与工程相关的热力学基准，对于 uMLIP 的开发非常有用。
**讨论重点：** 因此，相图提供了一个要求严格、与工程相关的热力学基准，对于 uMLIP 的开发非常有用。将训练函数切换为 r$^{2}$SCAN 可以大大减少 Ge 和 Si 的误差，并使二元共晶温度接近实验温度，部分是通过消除误差来实现的。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 2. Quantum-Aware Fifth-Generation High-Dimensional Neural Network Potentials

- Source: arXiv
- Date: 2026-12-21T11:24:21Z
- Venue: physics.chem-ph, cond-mat.mtrl-sci, physics.comp-ph
- Authors: Alexander L. M. Knoll, Maite Böhm, Jörg Behler
- Link: https://arxiv.org/abs/2612.34559v1
- Score: 15.0
- Match: 标题匹配 neural network potential; 最近 3 天发布

**中文摘要：** 机器学习潜力 (MLP) 有望将量子力学的准确性转移到大规模原子模拟。为了实现这一目标，他们需要捕获系统的底层物理原理。因此，人们提出了几代 MLP，通过结合额外的物理原理将其范围扩展到日益复杂的系统。尽管如此，如果势能面取决于电子结构的细节（当前 MLP 中未考虑这一点），则现有方法不适用。 在这里，我们通过引入基于描述符的量子感知第五代高维神经网络势（5G-HDNNP）克服了这一限制，该描述符携带有关电子结构的明确信息，使它们在物理上可解释。该方法作为模块化 Python 库实现，有助于与多种类型的 MLP 组合，并针对一系列具有挑战性的基准系统展示了其性能。 5G-HDNNP 可用作计算恒电位仪，将模拟扩展到大规范系综。
**讨论重点：** 该方法作为模块化 Python 库实现，有助于与多种类型的 MLP 组合，并针对一系列具有挑战性的基准系统展示了其性能。为了实现这一目标，他们需要捕获系统的底层物理原理。 结合关键词看，阅读时应重点关注神经网络势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 3. Stacking-dependent vibrations and strain-driven band-gap crossovers in Janus carbon pnictide monolayers

- Source: arXiv
- Date: 2026-12-23T19:00:02Z
- Venue: cond-mat.mtrl-sci
- Authors: Hanchen Deng, Wanxing Lin
- Link: https://arxiv.org/abs/2612.39795v1
- Score: 13.0
- Match: 摘要匹配 machine learning molecular dynamics; 最近 3 天发布

**中文摘要：** 二维 IV-V 化合物引起了人们极大的兴趣，因为它们的电子特性对成分和原子堆叠都很敏感。在Janus碳磷元素中，每个C-C键的两端面对不同的磷元素。在这里，我们使用第一性原理计算来比较十种 Janus 碳磷元素及其 Si、Ge、Sn 和 Pb 类似物的两种堆叠。我们还通过机器学习分子动力学 (MLMD) 检查 C$_2$NP 和 Pb$_2$SbBi。 在 C$_2$NP 位于$Γ$ 的最高光学模式中，两个碳原子沿相反方向移动，并且面向 P 的碳的振动重量是面向 N 的碳的振动重量的两倍以上。在下一个较低的模式中，原子同相移动，面向 N 的碳占主导地位。谐波模式分离从 $α$ 中的 19.348 meV 增加到 $β$ 中的 25.223 meV。自洽声子计算预测 $β$-C$_2$NP 从 0 到 1000 K 的上模态会软化 0.813 meV。 在 300 K MLMD 模拟中，八个 $α$-C$_2$NP 轨迹中的七个在 20 ps 内将其初始邻居保持在 2.30 埃以内。对于 P/As、P/Sb 和 As/Sb 外层，碳的 $α$ 和硅的 $β$ 中的无应变间隙较大。双轴张力在 C$_2$PSb 中以 4% 到 5% 的应变反转间隙排序，在 Si$_2$PSb 中以 5% 到 6% 的应变反转间隙排序，但两种堆叠仍然有间隙。这项工作不仅将堆积与位点选择性碳振动和电子间隙联系起来，而且还表明振动和隧道光谱如何区分这两种堆积。
**讨论重点：** 我们还通过机器学习分子动力学 (MLMD) 检查 C$_2$NP 和 Pb$_2$SbBi。在Janus碳磷元素中，每个C-C键的两端面对不同的磷元素。 结合关键词看，阅读时应重点关注机器学习分子动力学相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 4. Machine learning interatomic potentials for electrochemistry: Merging GRACE with ACKS2 charge equilibration

- Source: arXiv
- Date: 2026-12-18T10:07:06Z
- Venue: physics.chem-ph, cond-mat.mtrl-sci
- Authors: Linus C. Erhard, Johannes Schörghuber, Liangzhao Huang, Yury Lysogorskiy, Aleix Comas-Vives, Ralf Drautz
- Link: https://arxiv.org/abs/2612.30432v1
- Score: 12.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 在所需的长度和时间尺度上模拟电气化系统以匹配实验观察结果是原子建模的主要挑战。机器学习潜力原则上能够达到这些时间尺度；然而，它们通常无法包含电荷转移、长程相互作用和不同电化学势等形式所需的物理现象。 在这项工作中，我们将图原子簇扩展（GRACE）机器学习原子间势方案与近似二阶的原子凝聚 Kohn-Sham 密度泛函理论（ACKS2）（一种先进的电荷平衡方案）连接起来。我们使用固定的原子中心外部势来训练密度泛函理论（DFT）计算的模型，该模型可以探测金属和绝缘体的电子响应。我们证明该模型能够适当地区分金属响应和介电响应。 最后，我们将该模型应用于两个系统：带电的铜-水界面和水中的溶剂化铁离子。在对保持在固定电压下的两个铜电极之间的水膜进行分子动力学模拟时，该模型再现了与电极接触的水的特征响应，该响应将其氢原子转向负极并化学吸附在正极上。 此外，由于该模型以氧化态为输入，因此它为$\mathrm{Fe}^{2+}$和$\mathrm{Fe}^{3+}$提供了单独的非绝热势能面，这使我们能够计算$\mathrm{Fe}^{2+}$/$\mathrm{Fe}^{3+}$自交换反应的重组能。
**讨论重点：** 我们使用固定的原子中心外部势来训练密度泛函理论（DFT）计算的模型，该模型可以探测金属和绝缘体的电子响应。机器学习潜力原则上能够达到这些时间尺度；然而，它们通常无法包含电荷转移、长程相互作用和不同电化学势等形式所需的物理现象。 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 5. Efficient learning for accurate modeling large pore zeolites and the response to temperature and pressure

- Source: arXiv
- Date: 2026-12-21T17:11:22Z
- Venue: cond-mat.mtrl-sci, physics.chem-ph, physics.comp-ph
- Authors: Antonio Rivas-Blanco, Fátima Ruíz-Ceballos, A. Rabdel Ruíz-Salvador, Said Hamad, Salvador R. G. Balestra
- Link: https://arxiv.org/abs/2612.35239v1
- Score: 11.0
- Match: 摘要匹配 DeepMD; 最近 3 天发布

**中文摘要：** 沸石的机器学习潜力通常是通过枚举接近环境压力的许多框架来训练的，因此必须根据框架之间的差异来推断每个框架的可压缩性。 相反，我们对一组紧凑且故意多样化的结构的状态方程进行了采样：27 种沸石，从具有应变三环和双四环的框架到超大孔 HZF (ZEO-5)，以及四种致密多晶型物，在 -0.4 至 1.5 GPa 之间松弛，并在固定单元和恒定压力下通过分子动力学进行采样，能量、力和应力为 r$^2$SCAN+rVV10水平。在这 26,507 个配置上对 MACE-MatPES-r$^2$SCAN 进行微调，得到 MACE-SiO$_2$，比专门的 DeePMD 潜力的训练数据少十一倍。 在五种压力下 199 个框架的 941 个松弛态的 DFT 基准上，MACE-SiO$_2$ 再现了 $α$-石英的过剩能量，平均绝对误差为 1.0 meV/原子，细胞体积在 1.6% 以内，而 DeePMD 为 9.2 meV/原子和 2.8%，通用 PBE 势为 45.8 meV/原子和 6.3% MACE-MP-0，将一半沸石置于石英下方。 MACE-SiO$_2$ 在其训练集中缺少的 173 个框架上与在其训练的框架上一样准确，并且其错误在压缩下仅适度增长。 压力采样也延续到集体响应：该模型遵循软化 AFI 的内部松弛，再现 RHO（从 0.2 到 1.1 GPa 为 0.3 meV/原子；在 0.20 与 0.28 GPa 交叉）和 PWN（PST-29 框架，训练中缺失）的开放和塌缩形式之间的焓差，并像 DFT 那样预测沿着 RHO 通道的负线性压缩性。 18MR/3MR 沸石 JU-87（+0.56% 对 +0.58%），DeePMD 预测其收缩。
**讨论重点：** 在五种压力下 199 个框架的 941 个松弛态的 DFT 基准上，MACE-SiO$_2$ 再现了 $α$-石英的过剩能量，平均绝对误差为 1.0 meV/原子，细胞体积在 1.6% 以内，而 DeePMD 为 9.2 meV/原子和 2.8%，通用 PBE 势为 45.8 meV/原子和 6.3% MACE-MP-0，将一半沸石置于石英下方。 沸石的机器学习潜力通常是通过枚举接近环境压力的许多框架来训练的，因此必须根据框架之间的差异来推断每个框架的可压缩性。 结合关键词看，阅读时应重点关注DeepMD相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 6. Deep machine learning interatomic potential for vanadium oxide

- Source: arXiv
- Date: 2026-12-17T07:43:13Z
- Venue: cond-mat.mtrl-sci
- Authors: Jemal Yimer Damte, Hassan Ataalite, Jiri Houska
- Link: https://arxiv.org/abs/2612.29459v1
- Score: 11.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 二氧化钒是一种技术上重要的热致变色材料，具有多种应用。使用密度泛函理论参考数据为 VO2 开发了深度机器学习原子间势，涵盖热致变色多晶型 VO2 (R) 和 VO2 (M1)、非热致变色多晶型 VO2 (A) 和 VO2 (B)、其他化学计量包括 V2O3、V3O5、V3O7 和 V2O5、缩放的块体电池、含空位构型、低指数表面和有限温度环境。 参考计算采用 DFT+U，将有效哈伯德 U 参数应用于 V 3d 态，同时通过 300-1200 K 的并发学习逐步扩展构型空间。例如，独立的相位和温度分辨测试得出 VO2 (R) 和 VO2 (R) 的能量 RMSE 值为 2.70-4.93 meV/atom，力 RMSE 值为 0.144-0.233 eV/Angstrom (M1)，以及合理再现的晶格参数、线性热膨胀系数和部分径向分布函数。 沿所有三个笛卡尔方向进行的应力应变模拟得出 VO2 (R) 的杨氏模量约为 141 GPa，VO2 (M1) 的杨氏模量约为 130 GPa。总体而言，开发的潜力提供了对主要 VO2 相的能量、结构、热和机械行为的准确且计算有效的描述，而对其他 VO2 多晶型物和 VOx 化学计量的计算提供了超出主要 R/M1 验证集的更广泛的结构评估。
**讨论重点：** 二氧化钒是一种技术上重要的热致变色材料，具有多种应用。使用密度泛函理论参考数据为 VO2 开发了深度机器学习原子间势，涵盖热致变色多晶型 VO2 (R) 和 VO2 (M1)、非热致变色多晶型 VO2 (A) 和 VO2 (B)、其他化学计量包括 V2O3、V3O5、V3O7 和 V2O5、缩放的块体电池、含空位构型、低指数表面和有限温度环境。 结合关键词看，阅读时应重点关注机器学习原子间势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 7. TurboMACE: Fast and Memory-Efficient Inference for MACE Interatomic Potentials

- Source: arXiv
- Date: 2026-12-10T00:30:28Z
- Venue: cond-mat.mtrl-sci
- Authors: Oskar G. Soulas, Louie Slocombe, George E. H. Smith, David O. Scanlon
- Link: https://arxiv.org/abs/2612.15932v1
- Score: 11.0
- Match: 摘要匹配 MACE potential; 标题匹配 MACE interatomic potential

**中文摘要：** 机器学习的原子间势可以在超出标准方法的长度和时间尺度上接近密度泛函理论的准确性。通过合适的训练数据，他们可以描述从溶剂化蛋白质到界面以及结晶或无序固体的系统。然而，即使具有训练有素的潜力，评估每一步的力所需的时间和内存也会限制模拟可以达到的程度。 在这里，我们推出 TurboMACE，这是一种用于经过训练的 MACE 势的推理引擎，它允许在单个 GPU 上快速模拟包含数百万个原子的系统，从而极大地突破了规模的界限。该引擎预先计算与距离相关的相互作用，为角度相互作用生成特定于模型的代码，并在连续的原子组之间重用内存。批处理和平铺还可以在 ASE 和 i-PI 工作流程中更好地利用 GPU，从而实现大规模核量子模拟。 在 32 珠水模拟中，原生珠批量处理的吞吐量是测试的最快 i-PI 设置的 14.5 倍。对于 SrTiO3 测试系统，在一张 A100 80 GB 卡和 65.89 GB 固定主机内存上，TurboMACE 完成了对 2574 万个原子的连续三个能量、力和应力评估，这是相同标准下平铺 Symmetrix-XL 处理的原子数量的 2.9 倍。相比之下，mace-torch 加速的 cuEquivariance 仅达到 61,000 个原子。通过更有效地使用计算资源，TurboMACE 可以实现更大的系统。 与此同时，更快的力计算使研究人员能够在相同的计算预算内在更长的物理时间内跟踪原子运动。
**讨论重点：** 在这里，我们推出 TurboMACE，这是一种用于经过训练的 MACE 势的推理引擎，它允许在单个 GPU 上快速模拟包含数百万个原子的系统，从而极大地突破了规模的界限。机器学习的原子间势可以在超出标准方法的长度和时间尺度上接近密度泛函理论的准确性。 结合关键词看，阅读时应重点关注MACE 势函数、MACE interatomic potential相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 8. FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces

- Source: arXiv
- Date: 2026-12-15T06:20:56Z
- Venue: cond-mat.mtrl-sci
- Authors: Taiping Hu, Runze Liu, Li Fu, Chang Han, Siyuan Liu, Tianze Zheng
- Link: https://arxiv.org/abs/2612.23832v1
- Score: 9.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 机器学习原子间势（MLIP）对散装材料具有相当先进的原子模拟，但其在锂离子电池固体电解质界面（SEI）中的应用仍然具有挑战性。电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。该框架针对涂抹的倒易空间电荷密度以及总能量和原子力进行端到端训练，而不需要分区衍生的原子电荷标签。 我们进一步构建了一个数据集，其中包含金属锂、锂化石墨和锂化硅阳极的超过 124,000 种界面配置，搭配涵盖 3 种常见锂盐、20 种主要电解质溶剂和 20 种添加剂的电解质配方。广泛的评估表明，FACTO-ACKS2 不仅在探索的配方空间内实现了高精度，而且还可以在长时间尺度的反应轨迹、大尺寸界面系统，甚至我们的训练集中未见过的溶剂和添加剂分子中稳健地推广。 总体而言，通过集成倒易空间电荷密度、能量和力监控，FACTO-ACKS2 能够对复杂电化学界面进行预测性、第一性原理准确的模拟，同时保持明确的电子保真度。
**讨论重点：** 在这里，我们介绍 FACTO-ACKS2，一种电荷密度信息框架，它将局部等变 FACTO 模型与我们提出的近似二阶核价原子凝聚 Kohn-Sham DFT (ACKS2) 非局部自洽静电模块结合起来。 电化学反应涉及电荷转移、界面极化和可变的离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电 MLIP 依赖​​于任意部分电荷分配或依赖于潜电荷，而没有自洽电荷平衡。 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 9. Machine-Learning Interatomic Potentials for Heavy-Element Adsorption: Hg on Graphene as a First Step Toward Superheavy Elements

- Source: arXiv
- Date: 2026-12-15T11:12:07Z
- Venue: cond-mat.mtrl-sci
- Authors: Shiladitya Karmakar, Miroslav Iliaš, Dipayan Sen
- Link: https://arxiv.org/abs/2612.24245v1
- Score: 8.0
- Match: 摘要匹配 DeepMD; 摘要匹配 DeePMD-kit; 近两周发布

**中文摘要：** 预训练的通用机器学习原子间势 (MLIP) 对重元素和超重元素 (SHE) 的覆盖率很差，而适合此类元素的 DFT 赝势也仍然很少。这激励了有针对性的、范围狭窄的 MLIP 的开发，这些 MLIP 在精心策划的小型数据集上从头开始训练。第一步，我们使用石墨烯上的单个 Hg 吸附原子作为测试系统，从头开始构建并验证 Hg（较轻的铍 12 族同系物）的 MLIP 工作流程。 参考数据使用 Quantum ESPRESSO 在 PBE+D4 级别计算，再现全电子结果的位点排序。七种代表性架构，即 GAP、DeePMD-kit、ALIGNN-FF、NequIP、Allegro、MACE 和 SevenNet，在狭窄的 81 帧数据集上从头开始训练，并使用可比较的协议进行评估。所有势能将吸附几何形状再现到 0.05 Å 以内，而吸附能量偏差高达 55 meV。扩散可追溯到解离极限的稀疏采样，而不是架构。 因此，对于弱结合的重元素吸附物，参考数据中解吸坐标的覆盖范围比模型的选择更重要。公开可用的工作流程为 SHE 开发有针对性的 MLIP 提供了一个经过验证的起点。
**讨论重点：** 第一步，我们使用石墨烯上的单个 Hg 吸附原子作为测试系统，从头开始构建并验证 Hg（较轻的铍 12 族同系物）的 MLIP 工作流程。因此，对于弱结合的重元素吸附物，参考数据中解吸坐标的覆盖范围比模型的选择更重要。 结合关键词看，阅读时应重点关注DeepMD、DeePMD-kit相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 10. CatHamIP: A Unified Machine Learning Interatomic Potential and Electronic Hamiltonian Model for Heterogeneous Catalysis

- Source: arXiv
- Date: 2026-12-14T03:10:36Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci, physics.chem-ph
- Authors: Taishiro Wakamiya, Atsushi Ishikawa
- Link: https://arxiv.org/abs/2612.21401v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 在表面测试结构上，CatHamIP 预测吸附能、能带能量和 d 能带中心的准确度接近两个单独训练的独立模型，一个仅针对能量、力和应力，另一个针对哈密顿矩阵和磁矩。它还再现了金属和合金的吸附能与 d 带中心之间众所周知的相关性。对于 Cu(111) 上的 H$_2$ 解离吸附，相对于气相 H$_2$ 和清洁表面的活化能与沿反应路径的 DFT 计算非常吻合。 从预测的哈密顿矩阵获得的 H$_2$ 反键 $σ^*$ 轨道的占据在过渡态之前急剧增加，如 DFT 中那样，从电子结构角度捕获了 H--H 键的弱化和裂解。在 Co(0001) 上 O 的分子动力学中，O 键合 Co 原子的 d 能带交换分裂与 Co--O 距离正相关，再次再现了 DFT 结果。 CatHamIP 使电子结构分析能够直接集成到几何优化、反应路径搜索和分子动力学模拟中。
**讨论重点：** 我们提出了 CatHamIP，一种用于异质催化的单等变图神经网络，可预测原子轨道基础上多元素周期系统的能量、力、应力和自旋极化 Kohn-Sham 哈密顿矩阵。我们根据大规模密度泛函理论 (DFT) 数据集的能量、力和应力以及从通用机器学习哈密顿模型中提取的自旋无关哈密顿矩阵对 CatHamIP 进行预训练，并根据自旋极化 DFT 数据（主要针对金属表面和吸附物）对其进行微调。 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

## 凝聚态物理强关联体系和多铁性质

### 1. Spin waves, spin-lattice coupling and chirality in altermagnetic MnTe

- Source: arXiv
- Date: 2026-12-24T10:19:57Z
- Venue: cond-mat.str-el
- Authors: Garima, Thomas P. Devereaux, Rudi Hackl, Daniel Jost, Sonia Deswal, Myrsini Kaitatzi
- Link: https://arxiv.org/abs/2612.40724v1
- Score: 29.0
- Match: 标题匹配 spin-lattice coupling; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 其解释是单离子各向异性受到晶格振动的调制。
**讨论重点：** 通过在15至330~K的温度范围内进行偏振分辨拉曼散射实验，对交替磁性$α$-MnTe进行了研究。我们在低于$T_{\mathrm N}=307$~K的奈尔态下观察到了磁子和耦合的磁子-声子激发。 结合关键词看，阅读时应重点关注自旋-晶格耦合、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Cooling the doped Hubbard model with fermionic tensor networks

- Source: arXiv
- Date: 2026-12-23T18:12:08Z
- Venue: cond-mat.str-el
- Authors: Taige Wang
- Link: https://arxiv.org/abs/2612.39653v1
- Score: 27.0
- Match: 标题匹配 Hubbard model; 摘要匹配 Mott insulator; 标题匹配 tensor network; 摘要匹配 ferromagnetism

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注Hubbard 模型、Mott 绝缘体、张量网络、铁磁性相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 3. Neel-vector control of electrical transport in altermagnetic MnTe

- Source: arXiv
- Date: 2026-12-24T14:26:35Z
- Venue: cond-mat.mtrl-sci
- Authors: Fuyun Lv, Jingfeng Wang, Shengxiang Liu, Huijun Liu
- Link: https://arxiv.org/abs/2612.41049v1
- Score: 22.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** α-MnTe是一种具有自旋劈裂能带的交错磁性半导体，价带顶附近的电子态对Mn磁矩的取向特别敏感。本文通过将电子-声子散射的第一性原理计算与玻尔兹曼输运理论相结合，展示了这种敏感性如何影响交错磁性MnTe的热电性质。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 4. Fractional-power magnon damping in altermagnetic Fermi liquids

- Source: arXiv
- Date: 2026-12-24T06:22:54Z
- Venue: cond-mat.str-el
- Authors: Kosuke Nogaki
- Link: https://arxiv.org/abs/2612.40403v1
- Score: 22.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 在交错磁性费米液体的费米面上，自旋劈裂在与节点面的交点处消失，在这些交点附近，南布-戈德斯通磁子衰变为自旋翻转的粒子-空穴对。我们表明，当费米面具有$\ell$重点节点且$\ell>2$时，波矢$q$处的磁振子线宽按分数幂$q^{1+2/\ell}$缩放。 我们制定了分数幂律的观测条件，对CrSb的第一性原理评估确定了一个容纳点节点的更大的费米口袋，以及更少的非轴向节点平面交叉点作为实验观测的途径。
**讨论重点：** 在交错磁性费米液体的费米面上，自旋劈裂在与节点面的交点处消失，在该交点附近，南布-戈德斯通磁子衰变为自旋翻转的粒子-空穴对。我们表明，当费米面具有$\ell$重点节点且$\ell>2$时，波矢$q$处的磁振子线宽按分数幂$q^{1+2/\ell}$标度。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Symmetry lowering controls the Kerr response in altermagnetic V$_{1/3}$NbS$_2$

- Source: arXiv
- Date: 2026-12-24T04:19:21Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci
- Authors: Shannon S. Fender, Dingbin Huang, Matthias D. Frontzek, Joseph Orenstein, D. Kwabena Bediako, James G. Analytis
- Link: https://arxiv.org/abs/2612.40288v1
- Score: 21.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** 交错磁体的对称性格局导致了自旋劈裂电子结构以及非常规的电子、光学和输运现象，其中许多现象受贝里曲率的支配。由于这些响应源于几乎相互抵消的对称性相关贡献，因此局部对称性环境的微小变化就能显著改变它们的强度，甚至使它们的符号发生反转。 QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 了解对称性如何与结构自由度耦合，为具有可调自旋电子、拓扑和非线性功能的交错磁体提供了一条途径。
**讨论重点：** 交错磁体的对称性格局导致了自旋劈裂电子结构以及非常规的电子、光学和输运现象，其中许多现象受贝里曲率的支配。由于这些响应源于几乎相互抵消的对称性相关贡献，因此局部对称性环境的微小变化就能显著改变它们的幅度，甚至使它们的符号发生逆转。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 6. Weak pairing from altermagnetic spin fluctuations in compressed MnB$_4$

- Source: arXiv
- Date: 2026-12-24T01:02:37Z
- Venue: cond-mat.supr-con
- Authors: Shiya Chen, Yang Sun, Vladimir Antropov
- Link: https://arxiv.org/abs/2612.40134v1
- Score: 21.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 7. Nonlinear Competition between Ferromagnetic and Altermagnetic orders in Itinerant Multiorbital Systems

- Source: arXiv
- Date: 2026-12-23T13:20:07Z
- Venue: cond-mat.str-el, cond-mat.other
- Authors: Yu-Li Lee, Yu-Wen Lee
- Link: https://arxiv.org/abs/2612.39075v1
- Score: 21.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：We investigate the nonlinear competition between uniform ferromagnetic and orbital-staggered altermagnetic orders using a multicomponent Ginzburg-Landau theory developed through the quartic order. We show that the mixed quartic couplings govern whether the two orders exclude one another or form stable coexistence phases, thereby determining the occurrence of bicritical and tetracritical phase-diagram structures. The vector character of the magnetic order parameters further permits distinct coexistence phases, which can be either a noncollinear magnet or collinear, uncompensated magnetic configurations with ferromagnetic or ferrimagnetic characteristics. We further examine how weak spin-orbit coupling and crystalline symmetry modify the magnetic competition, including the splitting of noncollinear magnets and the symmetry-allowed mixing of ferromagnetoic and altermagnetic fluctuations. Our results demonstrate that the quadratic response criteria alone, including those based on quantum metric susceptibility disgnostics, are insufficient to establish the thermodynamically stable magnetic phases in competing-order systems. They highlight the essential role of nonlinear couplings in determining the magnetic structures and phase transitions of itinerant multiorbital materials.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 8. Ubiquitous domain-wall magnetization in altermagnets

- Source: arXiv
- Date: 2026-12-24T15:50:29Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci
- Authors: Jannik Gondolf, Mercè Roig, Andreas Kreisel, Daniel F. Agterberg, Brian M. Andersen
- Link: https://arxiv.org/abs/2612.41159v1
- Score: 18.0
- Match: 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交替磁体将反铁磁体的净磁化强度消失与铁磁体的自旋劈裂能带结合在一起。它们的补偿受到一种晶体对称性的保护，这种对称性将一个磁性子晶格映射到另一个磁性子晶格上。畴壁在局部破坏了这种对称性，因此补偿不必在那里成立。我们将自洽微观计算与不含拟合参数的Ginzburg-Landau理论相结合，表明$d$-波交错磁体中的畴壁普遍具有净磁矩。 QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 可变磁体将反铁磁体的净磁化强度消失特性与铁磁体的自旋劈裂能带结合在一起。它们的补偿受到一种晶体对称性的保护，这种对称性将一个磁性子晶格映射到另一个磁性子晶格上。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 9. Digital Adiabatic Doping of the Fermi-Hubbard Model

- Source: arXiv
- Date: 2026-12-23T10:42:00Z
- Venue: quant-ph, cond-mat.str-el
- Authors: Dong Chen, Xin-Xin Yang, Yangsen Ye, Xiaopeng Li
- Link: https://arxiv.org/abs/2612.38802v1
- Score: 17.0
- Match: 标题匹配 Hubbard model; 摘要匹配 Mott insulator; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Preparing low-entropy states of the doped Fermi-Hubbard model remains a longstanding challenge, hindering access to the competing orders relevant to high-$T_c$ cuprates. Digital quantum simulation offers a programmable and potentially fault-tolerant path into this low-energy regime. Here, using the Derby-Klassen compact encoding, we develop a digital adiabatic protocol for doping a half-filled Mott insulator through local-potential modulation. Matrix-product-state simulations demonstrate that moderate evolution times yield pronounced Luttinger-liquid signatures in a 196-site ring and antiphase stripe correlations on four-leg ladders up to $24\times4$ sites, reaching excitation energy densities $\lesssim 10^{-2}t$ (with hopping amplitude $t$). For a $24\times24$ lattice at the classical simulation frontier, implementing this protocol requires $1693$ logical qubits and $7.4\times10^6$ non-Clifford T gates, a gate count two to three orders of magnitude below fault-tolerant benchmarks for RSA-2048 factoring and FeMoco quantum chemistry. These results thus highlight the promise of fault-tolerant digital adiabatic evolution for probing strongly correlated quantum orders.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Hubbard 模型、Mott 绝缘体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 10. A comparative study of the three-band Emery and one-band Hubbard models for cuprates

- Source: arXiv
- Date: 2026-12-23T09:19:52Z
- Venue: cond-mat.str-el, cond-mat.supr-con
- Authors: Ping Xu, Xiaodong Wang, Shao-Hang Shi, Hui-Ke Jin, Kun Jiang, Zi-Xiang Li
- Link: https://arxiv.org/abs/2612.38677v1
- Score: 17.0
- Match: 标题匹配 Hubbard model; 摘要匹配 density matrix renormalization group; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：In this work, we perform a comparative study of the two-dimensional three-band Emery model and the one-band Hubbard model. These two models are closely related for cuprates by noting that the Emery model can be downfolded to a low-energy effective one-band Hubbard model via Zhang-Rice singlet. While both two models have been extensively studied, a comprehensive direct comparison of the properties of the two models is largely lacking. To address this issue, we employ the density matrix renormalization group (DMRG) method, supplemented by variational Monte Carlo (VMC), to investigate the ground states of both models on cylinders. We also use determinant quantum Monte Carlo (DQMC) to study the spectral function at finite temperature. We find that the two models yield qualitatively consistent charge, spin, and pairing correlations in both the hole- and electron-doped regimes. On the hole-doped side, both models develop partially filled stripe order, and the fillings of the stripe states are in agreement. On the electron-doped side, both models exhibit Néel antiferromagnetic correlations. Furthermore, the plaquette $d$-wave pairing symmetry previously reported in the $t'$-Hubbard model on width-four cylinders is also observed in the Emery model on width-four cylinders. In addition, DQMC simulations at $1/8$ hole doping show that, despite differences at high energies, the two models exhibit consistent low-energy single-particle dispersions near the Fermi level. Our results confirm that the two models host similar low-energy physics.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Hubbard 模型、密度矩阵重整化群相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。
