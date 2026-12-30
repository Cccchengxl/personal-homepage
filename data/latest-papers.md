# Latest papers for 程旭丽

Updated: 2026-12-30T04:45:07.295384+00:00
Window: last 14 days

## Notes

- arXiv query failed for 机器学习分子动力学模拟与热力学性质: HTTP Error 429: Too Many Requests
- 机器学习分子动力学模拟与热力学性质 kept previous papers because the current query returned 0 results.
- arXiv query failed for 凝聚态物理强关联体系和多铁性质: HTTP Error 429: Unknown Error
- 凝聚态物理强关联体系和多铁性质 kept previous papers because the current query returned 0 results.

## 机器学习分子动力学模拟与热力学性质

### 1. Phase Diagram Construction Using Universal Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-23T00:26:57Z
- Venue: cond-mat.mtrl-sci
- Authors: Kareem Abdelmaqsoud, Karim Gadelrab
- Link: https://arxiv.org/abs/2612.38088v1
- Score: 16.0
- Match: 标题匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 传统上，构建原子相图需要运行广泛的密度泛函理论 (DFT) 计算来训练给定感兴趣材料的自定义原子间势，这是一个耗时且计算密集型的瓶颈。通用机器学习原子间势 (uMLIP) 可以在多种材料上构建相图，而无需获取 DFT 数据。在这里，我们通过使用热力学积分计算 Al--Ge 和 Al--Si 二元相图以及 Al--Ge--Si 三元共晶谷来评估四种 uMLIP。 所有四个势均再现了两个相图的整体特征。 PBE 训练的势低估了 Al、Ge 和 Si 的熔点以及二元共晶温度。对模拟配置的直接 DFT 计算表明，大部分 Ge 和 Si 误差来自 PBE 本身，电势的贡献较小但不可忽略。将训练函数切换为 r$^{2}$SCAN 可以大大减少 Ge 和 Si 的误差，并使二元共晶温度接近实验温度，部分是通过消除误差来实现的。 此外，uMLIP 定性地捕捉了描述增加 Si 浓度对三元共晶谷影响的趋势。由于参考函数、训练集覆盖范围和势拟合质量的综合误差，uMLIP 计算的相图的准确性无法从静态基准（例如能量和力误差）推断出来。因此，相图提供了一个要求严格、与工程相关的热力学基准，对于 uMLIP 的开发非常有用。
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
- Score: 28.0
- Match: 标题匹配 spin-lattice coupling; 标题匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** 通过偏振分辨拉曼散射实验在 15 至 330~K 温度范围内研究了交磁 $α$-MnTe。我们在 $T_{\mathrm N}=307$~K 以下的尼尔态中观察到磁振子和耦合磁振子-声子激发。双磁振子激发很容易用自旋波理论来解释。双磁振子响应之上的弱反对称 ($A_{2g}$) 分量表示手性激发。具有相反动量的磁振子和声子之间的耦合激活出现在$T_{\mathrm N}$下方的额外激励。 它是用晶格振动调制的单离子各向异性来解释的。
**讨论重点：** 通过偏振分辨拉曼散射实验在 15 至 330~K 温度范围内研究了交磁 $α$-MnTe。我们在 $T_{\mathrm N}=307$~K 以下的尼尔态中观察到磁振子和耦合磁振子-声子激发。 结合关键词看，阅读时应重点关注自旋-晶格耦合、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Intrinsic \textit{d}-wave altermagnetism in predicted square-lattice \textit{M}F\texorpdfstring{$_4$}{4} (\textit{M} = V, Cr, Fe) monolayers

- Source: arXiv
- Date: 2026-12-25T16:49:11Z
- Venue: cond-mat.mtrl-sci
- Authors: Feilong Wang, Guowen Jiang, Hong-Gang Luo, Jize Zhao, Fawei Zheng
- Link: https://arxiv.org/abs/2612.42280v1
- Score: 25.0
- Match: 标题匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交替磁体是一类新兴的非常规反铁磁体，它将消失的净磁化强度与由晶体对称性决定的动量相关的自旋分裂结合在一起，这使得它们在未来的自旋电子学应用中具有广阔的前景。然而，它们的实际应用受到迄今为止发现的少量本征交变磁单层的限制，这种稀缺性阻碍了基于交变磁体的设备的小型化和集成。 在这项工作中，利用 CALYPSO 结构搜索结合对称性分析和第一性原理计算，我们预测了一系列先前未报道的二维 (2D) 四氟化物、稳定方晶格 \textit{M}F$_4$ (\textit{M} = V, Cr, Fe) 单层，并将它们识别为新的本征 \textit{d} 波交替磁体家族。类伊辛 CrF$_4$ 表现出高达 103.8 meV 的非相对论性自旋分裂以及每晶胞 0.54 meV 的相当大的面外磁各向异性能量。 在所检查的磁性配置中，所有三个单层中的交变磁序都经受住了此处考虑的双轴应变，并且它们本质上破缺的反演对称性引起了剪切型压电响应。特别是，类 XY VF$_4$ 单层的压电系数 $|e_{36}|$ = 27.51 pC/m。这些结果确立了方晶格过渡金属四氟化物作为本征二维交变磁性和低维自旋电子器件的可行平台。
**讨论重点：** 交替磁体是一类新兴的非常规反铁磁体，它将消失的净磁化强度与由晶体对称性决定的动量相关的自旋分裂结合在一起，这使得它们在未来的自旋电子学应用中具有广阔的前景。然而，它们的实际应用受到迄今为止发现的少量本征交变磁单层的限制，这种稀缺性阻碍了基于交变磁体的设备的小型化和集成。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Neel-vector control of electrical transport in altermagnetic MnTe

- Source: arXiv
- Date: 2026-12-24T14:26:35Z
- Venue: cond-mat.mtrl-sci
- Authors: Fuyun Lv, Jingfeng Wang, Shengxiang Liu, Huijun Liu
- Link: https://arxiv.org/abs/2612.41049v1
- Score: 21.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** α-MnTe 是一种具有自旋分裂能带的交磁半导体，价带最大值附近的电子态对 Mn 矩的方向特别敏感。在这里，我们通过将电子-声子散射的第一原理计算与玻尔兹曼输运理论相结合，展示了这种敏感性如何影响交磁 MnTe 的热电性质。对于 Néel 矢量的两个面内方向，尽管 Γ 点附近的空穴数量不同，但我们获得了几乎相同的 p 型功率因数。 当尼尔矢量沿 c 轴排列时，会发生更大的变化，其中自旋轨道耦合提高了 A 点处的上价带，并且相应的空穴具有更大的面内速度权重和更长的有效弛豫时间。尽管塞贝克系数降低，但电导率的增强导致沿 x 方向的峰值功率因数增加超过两倍。在 300 K 时，沿 x 方向的 p 型品质因数从 0.5 增加到 1.1，与 n 型的 1.3 值相当。
**讨论重点：** α-MnTe 是一种具有自旋分裂能带的交磁半导体，价带最大值附近的电子态对 Mn 矩的方向特别敏感。在这里，我们通过将电子-声子散射的第一原理计算与玻尔兹曼输运理论相结合，展示了这种敏感性如何影响交磁 MnTe 的热电性质。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 4. Fractional-power magnon damping in altermagnetic Fermi liquids

- Source: arXiv
- Date: 2026-12-24T06:22:54Z
- Venue: cond-mat.str-el
- Authors: Kosuke Nogaki
- Link: https://arxiv.org/abs/2612.40403v1
- Score: 21.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** 在交磁费米液体的费米表面上，自旋分裂在与节点表面的交叉处消失，在节点表面附近，南部-戈德斯通磁振子衰变成自旋翻转粒子空穴对。我们证明，当费米表面具有 $\ell$ 折叠点节点且 $\ell>2$ 时，波数 $q$ 处的磁振子线宽以分数幂 $q^{1+2/\ell}$ 的形式缩放。 我们制定了观察分数幂律的条件，并且对 CrSb 的第一原理评估确定了容纳点节点的较大费米口袋和较少的离轴节点平面交叉点作为实验观察的途径。
**讨论重点：** 在交磁费米液体的费米表面上，自旋分裂在与节点表面的交叉处消失，在节点表面附近，南部-戈德斯通磁振子衰变成自旋翻转粒子空穴对。我们证明，当费米表面具有 $\ell$ 折叠点节点且 $\ell>2$ 时，波数 $q$ 处的磁振子线宽以分数幂 $q^{1+2/\ell}$ 的形式缩放。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Symmetry lowering controls the Kerr response in altermagnetic V$_{1/3}$NbS$_2$

- Source: arXiv
- Date: 2026-12-24T04:19:21Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci
- Authors: Shannon S. Fender, Dingbin Huang, Matthias D. Frontzek, Joseph Orenstein, D. Kwabena Bediako, James G. Analytis
- Link: https://arxiv.org/abs/2612.40288v1
- Score: 20.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** 交替磁体的对称景观产生了自旋分裂电子​​结构和非常规电子、光学和输运现象，其中许多现象受贝里曲率控制。因为这些响应是由几乎补偿的对称相关贡献产生的，所以对局部对称环境的适度改变可以强烈地重塑它们的大小，甚至反转它们的符号。 这将交替磁体建立为对称工程的平台，其中结构自由度（应变、无序、界面和局部扭曲）可以在不改变底层磁序的情况下调整涌现的量子现象。在这里，我们证明 V$_{1/3}$NbS$_2$ 中的局部对称性破缺重塑了交磁电子结构，产生空间变化的磁光响应，包括具有相反克尔对比度的区域。这些观察结果揭示了结构不均匀性是控制交变磁行为的主动自由度。 了解对称性如何与结构自由度耦合，为具有可调谐自旋电子、拓扑和非线性功能的交流磁体提供了一条途径。
**讨论重点：** 交替磁体的对称景观产生了自旋分裂电子​​结构和非常规电子、光学和输运现象，其中许多现象受贝里曲率控制。因为这些响应是由几乎补偿的对称相关贡献产生的，所以对局部对称环境的适度改变可以强烈地重塑它们的大小，甚至反转它们的符号。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 6. Weak pairing from altermagnetic spin fluctuations in compressed MnB$_4$

- Source: arXiv
- Date: 2026-12-24T01:02:37Z
- Venue: cond-mat.supr-con
- Authors: Shiya Chen, Yang Sun, Vladimir Antropov
- Link: https://arxiv.org/abs/2612.40134v1
- Score: 20.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** MnB$_4$ 在压力下的超导性以及 CrB$_4$ 在环境压力下可能的超导状态归因于交磁自旋涨落。这些建议确定了强度开放的相互作用所青睐的间隙对称性。我们估计 MnB$_4$ 的实力。四个Mn位点的自旋磁化率是根据非磁能带结构计算的，局域自旋相互作用通过对交错场的自洽响应来固定，并且线性化间隙方程通过相互作用的动量和频率依赖性来求解。 在 14 K 时，松弛结构的主要特征值为 0.02，具有较长 Mn-Mn 键的结构的主要特征值为 0.12，据报道，仅电子-声子相互作用即可解释测量的转变温度。通过这种机制在 14 K 下实现超导转变将需要在顺磁态变得不稳定的值的约 1% 范围内发生相互作用。区域中心的交错静态响应主要来自 1 eV 以上的带间跃迁。 区域中心附近的低能波动主要在两个 Mn 二聚体上同相，并且与符号变化的单线态间隙相反。因此，仅自旋涨落并不能解释 MnB$_4$ 的超导性。我们指出了 CrB$_4$ 仍需进行该测试的哪些部分。
**讨论重点：** MnB$_4$ 在压力下的超导性以及 CrB$_4$ 在环境压力下可能的超导状态归因于交磁自旋涨落。这些建议确定了强度开放的相互作用所青睐的间隙对称性。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 7. Ubiquitous domain-wall magnetization in altermagnets

- Source: arXiv
- Date: 2026-12-24T15:50:29Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci
- Authors: Jannik Gondolf, Mercè Roig, Andreas Kreisel, Daniel F. Agterberg, Brian M. Andersen
- Link: https://arxiv.org/abs/2612.41159v1
- Score: 17.0
- Match: 摘要匹配 altermagnetic; 标题匹配 altermagnet; 近两周发布

**中文摘要：** 交变磁体将反铁磁体的消失净磁化强度与铁磁体的自旋分裂带结合起来。它们的补偿受到晶体对称性的保护，该晶体对称性将一个磁性亚晶格映射到另一个磁性亚晶格上。畴壁局部打破了这种对称性，因此补偿不需要在那里保持。将自洽的微观计算与无拟合参数的金兹堡-朗道理论相结合，我们表明$d$波交流磁体中的磁畴壁普遍带有净磁矩。 在 (100) 壁处，与尼尔矢量梯度的非相对论耦合在其旋转平面中给出了力矩。在 (110) 壁处，这种耦合因对称性而消失。相反，该力矩垂直于该平面并且具有相对论起源。自旋轨道准对称性禁止均匀态下出现这样的力矩，但在壁面，它是通过与旋转尼尔矢量的 $p$ 波类阶次耦合产生的。畴壁充当补偿磁体中的磁化线，提供了检测和控制交变磁畴的途径。
**讨论重点：** 交变磁体将反铁磁体的消失净磁化强度与铁磁体的自旋分裂带结合起来。它们的补偿受到晶体对称性的保护，该晶体对称性将一个磁性亚晶格映射到另一个磁性亚晶格上。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 8. Large chiral magnon splitting and exchange-driven thermal spin transport in the insulating altermagnet CsCr$_2$S$_2$O

- Source: arXiv
- Date: 2026-12-26T08:34:37Z
- Venue: cond-mat.mtrl-sci
- Authors: Nafise Rezaei, Alireza Qaiumzadeh, Artem R. Oganov, Mojtaba Alaei
- Link: https://arxiv.org/abs/2612.42638v1
- Score: 16.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 我们预测在 d 波交流磁体 CsCr$_2$S$_2$O 的绝缘正交相中会出现大的手性磁振子分裂和零场交换驱动的热磁振子自旋输运。使用 DFT$+U$、线性自旋波理论和玻尔兹曼输运计算，我们将这两种效应追溯到配体几何形状。线性 Cr-O-Cr 桥介导反铁磁交换，而弯曲 Cr-S-Cr 桥则介导几乎相同强度的铁磁交换。这种对比在没有自旋轨道耦合的情况下分裂了相反手性的磁振子。 手性磁振子分裂达到约 30$~meV，大约是 MnTe 和赤铁矿中测量值的十倍。对于沿面内晶轴的温度梯度，交换驱动的磁振子自旋电流是纯横向的（耗散自旋能斯特效应），对于沿平分线的温度梯度，交换驱动的磁振子自旋电流是纯纵向的（自旋塞贝克效应）。在 $100$~K 时，假设磁振子寿命为 $10$~ps，最大纵向系数为每层 $1.8$~meV/K。声学磁振子贡献了 $99\%$ 的净响应，局部分裂低于 $10$~meV 的动量贡献了 $72\%$。 增加 $U$ 会减少峰分裂，但会通过固定寿命下的磁振子软化增强自旋输运。
**讨论重点：** 我们预测在 d 波交流磁体 CsCr$_2$S$_2$O 的绝缘正交相中会出现大的手性磁振子分裂和零场交换驱动的热磁振子自旋输运。使用 DFT$+U$、线性自旋波理论和玻尔兹曼输运计算，我们将这两种效应追溯到配体几何形状。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 9. Magnetic Interatomic Potentials with Equivariant Cartesian Tensor Networks

- Source: arXiv
- Date: 2026-12-25T16:09:35Z
- Venue: cond-mat.mtrl-sci
- Authors: Mingxiang Zhang, Yang Zhou, Qun Chen, Longjiang Deng, Mingjian Wen
- Link: https://arxiv.org/abs/2612.42249v1
- Score: 15.0
- Match: 标题匹配 tensor network; 最近 3 天发布

**中文摘要：** 磁性材料的特性与原子结构和磁序之间的相互作用密切相关。由于磁相互作用的复杂性及其对局部原子环境的依赖，在原子模拟中捕获这种相互作用仍然具有挑战性。在这里，我们介绍 CarNet-M，一种适用于磁性和非磁性系统的机器学习原子间势。该模型使用不可约笛卡尔张量表示原子环境和局部磁矩，尊重空间和时间反转对称性。 当所有磁矩消失时，它自然会减少到其非磁性对应物，从而无需磁矩标签即可进行预训练。 CarNet-M 准确预测不同磁性材料的能量、原子力和磁力以及应力，在 FeAl、CrN 和 FePd 基准上优于现有的磁势。在铁中，它捕获了原子运动对居里温度的影响，并通过有针对性的细化，捕获了压力引起的 bcc--hcp 磁结构转变。 值得注意的是，在对铁进行微调时，在没有磁矩标签的 MatPES 上进行预训练可以恢复显式磁预训练的大部分优势，甚至可以预测固定原子几何形状下磁态之间的能量差异。这些发现开辟了一条利用现有大规模原子数据集开发磁性原子间势的途径。
**讨论重点：** 在这里，我们介绍 CarNet-M，一种适用于磁性和非磁性系统的机器学习原子间势。该模型使用不可约笛卡尔张量表示原子环境和局部磁矩，尊重空间和时间反转对称性。 结合关键词看，阅读时应重点关注张量网络相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 10. All-electrical spin relaxation in d-wave altermagnet quantum dot

- Source: arXiv
- Date: 2026-12-25T13:33:30Z
- Venue: cond-mat.mes-hall
- Authors: G. S. Diniz, E. Vernek
- Link: https://arxiv.org/abs/2612.42135v1
- Score: 15.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 我们研究了交替磁体中托管的门定义量子点的自旋弛豫。我们考虑 Lieb 晶格上 d 波交流磁体的最小模型。电门定义的量子点产生抛物线势，其宽度控制沿主轴的限制长度。通过假设沿 x 和 y 方向的不同限制长度，我们获得了具有破缺 $C_{4z}\mathcal{T}$ 对称性的椭圆量子点。这使得能量双峰能够针对点的特定方向进行自旋分裂。 着眼于基态双峰，我们评估了自旋弛豫率（变形势和键长变化），并证明通过调整电栅极限制（沿x和y方向）和点方向可以在交流磁体中实现精细控制，而不需要外部磁场。
**讨论重点：** 我们研究了交替磁体中托管的门定义量子点的自旋弛豫。我们考虑 Lieb 晶格上 d 波交流磁体的最小模型。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。
