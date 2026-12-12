# Latest papers for 程旭丽

Updated: 2026-12-12T13:29:01.559204+00:00
Window: last 14 days

## Notes

- arXiv query failed for 机器学习分子动力学模拟与热力学性质: HTTP Error 429: Unknown Error
- 机器学习分子动力学模拟与热力学性质 kept previous papers because the current query returned 0 results.

## 机器学习分子动力学模拟与热力学性质

### 1. Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows and Fine-Tuned Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-03T15:14:59Z
- Venue: cond-mat.mtrl-sci, physics.chem-ph
- Authors: Harveen Kaur, Edgar Olehnovics, Venkat Kapil, Matteo Salvalaglio
- Link: https://arxiv.org/abs/2612.05888v1
- Score: 16.0
- Match: 标题匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 预测分子晶体的热力学稳定性需要精确的自由能计算，其中能量和熵的贡献都是根据第一性原理导出的非简谐势能面来估计的。 传统上，基于热力学积分的方法用于自由能估计，但需要多个中间态来在自由能扰动下实现连续状态之间足够的构型重叠，这使得这些方法的计算成本很高，即使对于使用（微调的）基础机器学习原子间势的模拟也是如此。 在这项工作中，我们将归一化流与微调的机器学习原子间势相结合，以计算高效的单次方式估计第一原理质量的非谐自由能。我们使用 vdW-DF2 级别的微调 MACE-MP0-b3 基础模型，通过经典 NVT 模拟对势能表面进行采样，从而包括非谐波能量贡献。然后使用分子动力学的样本来训练归一化流模型以获得非和谐熵贡献。 使用这种方法计算出的非简谐晶格自由能与简谐近似值进行比较，后者在此处充当基线参考。在 X23 中，非谐晶格自由能校正的平均绝对量值为 0.85 kJ/mol，约 40% 的系统超过 1 kJ/mol，并且主要与构型熵贡献（平均绝对量值约 1.00 kJ/mol）相关，而不是与能量贡献（约 0.27 kJ/mol）相关。
**讨论重点：** 使用这种方法计算出的非简谐晶格自由能与简谐近似值进行比较，后者在此处充当基线参考。传统上，基于热力学积分的方法用于自由能估计，但需要多个中间态来在自由能扰动下实现连续状态之间足够的构型重叠，这使得这些方法的计算成本很高，即使对于使用（微调的）基础机器学习原子间势的模拟也是如此。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 2. Orientation-Tunable Interfacial Thermal Conductance in Lateral MoSe2/MoS2 Heterostructures: A Deep Potential Molecular Dynamics Study

- Source: arXiv
- Date: 2026-11-18T14:51:32Z
- Venue: cond-mat.mtrl-sci
- Authors: Shirin Sabokdast, Pedram Mirchi, Ali Rajabpour
- Link: https://arxiv.org/abs/2611.24547v1
- Score: 14.0
- Match: 标题匹配 deep potential molecular dynamics; 摘要匹配 DeepMD; 摘要匹配 DeePMD-kit

**中文摘要：** 管理横向二维过渡金属二硫属化物 (TMD) 异质结构中界面的热流是下一代纳米电子和光电器件的关键挑战。为了解决这个问题，我们使用 DeePMD-kit 在密度泛函理论 (DFT) 数据上训练了深度学习原子间势 (DLP)，然后将其与非平衡分子动力学 (NEMD) 模拟配对，以研究横向 MoSe$_2$/MoS$_2$ 异质结构中的界面热导 (ITC)，同时考虑扶手椅和锯齿形界面方向。 我们训练的势与 DFT 能量、力和声子色散关系密切匹配，这证实了其热传输模拟的可靠性。检查从 10 到 40 nm 的电池长度并外推到无限长度，扶手椅界面显示出比之字形界面 (387 MW/m$^2$K) 更高的 ITC (473 MW/m$^2$K)，并且扶手椅界面在考虑的每个长度上都保持较高。随着温度升高，两者都会进一步增加。在 300 K 时，状态的振动密度在扶手椅界面处显示出比锯齿形界面处更大的声子谱重叠。 这些结果共同为研究横向TMD异质结构中的热传输提供了一个稳健的机器学习框架，并确定了界面取向是控制这些结处散热的有效手段。
**讨论重点：** 为了解决这个问题，我们使用 DeePMD-kit 在密度泛函理论 (DFT) 数据上训练了深度学习原子间势 (DLP)，然后将其与非平衡分子动力学 (NEMD) 模拟配对，以研究横向 MoSe$_2$/MoS$_2$ 异质结构中的界面热导 (ITC)，同时考虑扶手椅和锯齿形界面方向。总之，这些结果为研究横向 TMD 异质结构中的热传输提供了坚实的机器学习框架，并将界面方向确定为控制这些结处散热的有效手段。 结合关键词看，阅读时应重点关注深度势分子动力学、DeepMD、DeePMD-kit相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 3. Scaling charge-aware machine learning molecular dynamics through memory-bounded GPU streaming

- Source: arXiv
- Date: 2026-11-27T16:03:06Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci
- Authors: Xiaoyun Yu, Yicheng Chen, Peichen Zhong
- Link: https://arxiv.org/abs/2611.37665v1
- Score: 13.0
- Match: 标题匹配 machine learning molecular dynamics; 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 每一步都会评估远程力和玻恩有效电荷响应，单层 MACE-ER 在一台 NVIDIA B200 上可容纳 3 亿个水原子，在一台 RTX~5090 上可容纳 8100 万个水原子，而 8 个 GPU 对 210 万个原子溶剂化蛋白质实现了 7.8 倍的加速。这些模型仅接受能量和力的训练，可重现 SrTiO$_3$ 声子分裂和水团簇红外光谱。 ERStream 还运行显式溶剂蛋白质动力学、一千万个原子的孤立水滴和固液润湿。 去除这种激活记忆墙可以使集体静电、界面和场驱动现象的设备规模模拟达到常规原子建模的范围。
**讨论重点：** 在这里，我们介绍 ERStream，一种用于学习电荷等变 MLIP 的 GPU 引擎，应用于一层和两层 MACE-ER 和 DPA4C-ER。 ERStream 在全局求解之前丢弃前向激活，然后在每个图块中重新具体化它们，将神经记忆限制在一个图块内，而不改变训练后的电位。 结合关键词看，阅读时应重点关注机器学习分子动力学、机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 4. Are universal machine learning interatomic potentials (uMLIPs) a real alternative to classical interatomic potentials for the allotropes of 2D materials?

- Source: arXiv
- Date: 2026-11-29T10:41:31Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Marcin Maździarz
- Link: https://arxiv.org/abs/2611.39533v1
- Score: 12.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 专门的机器学习原子间势（sMLIP）在描述二维（2D）材料同素异形体方面表现不佳，表明该领域的可转移性有限。原子间势的比较通常侧重于根据密度泛函理论 (DFT) 计算得出的数据集计算平均绝对误差 (MAE)，而不是评估预测的物理正确性或它们是否满足诺依曼原理。通用机器学习原子间势（uMLIP）在这种情况下会表现得更好吗？ 此外，它们在 CPU 上的计算成本与经典原子间势的计算成本相比如何？
**讨论重点：** 专用机器学习原子间势（sMLIP）在描述二维（2D）材料同素异形体方面表现不佳，表明其在该领域的迁移性有限。原子间势的比较通常侧重于计算与密度泛函理论 (DFT) 计算得出的数据集相比的平均绝对误差 (MAE)，而不是评估预测的物理正确性或其是否满足诺伊曼原理。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 5. Lattice Thermal Conductivity of MgO and the MgSiO$_3$ Polymorphs Bridgmanite and Post-Perovskite at Lower-Mantle Conditions Using Fine-Tuned MACE Potentials

- Source: arXiv
- Date: 2026-11-24T15:01:28Z
- Venue: cond-mat.mtrl-sci
- Authors: Amrendra Kumar Tiwari, Sandro Jahn
- Link: https://arxiv.org/abs/2611.32761v1
- Score: 8.0
- Match: 标题匹配 MACE potential; 近两周发布

**中文摘要：** 穿过核幔边界 (CMB) 的热流取决于最下地幔矿物的晶格热导率 ($κ_{\mathrm{latt}}$)，但计算出的 MgO CMB 值相差数倍，并且在桥锰矿-后钙钛矿转变范围内热导率的高温估计增加了约 20% 至 50%。线性化声子玻尔兹曼输运方程 (LBTE) 的直接求解需要对每个热力学状态进行数千次密度泛函理论 (DFT) 力评估。 在这里，我们用 MgO、MgSiO3 桥锰矿 (Pv) 和 MgSiO3 后钙钛矿 (PPv) 的特定相、微调的 MACE 电势代替这些评估。势能再现所有三相的 DFT 能量、力、应力、压力-体积关系和压缩态声子。对于 0 GPa 的 MgO，在其他方面相同的输运计算中用 DFT 力替换 MACE 力会使 $κ_{\mathrm{latt}}$ 在 300 K 时改变 0.2%，在 2000 K 时改变 1.9%。 在相同压力和温度下，PPv 的电导率比 Pv 高 44-55%，且具有强各向异性，$κ_{[100]}/κ_{[010]}$ 范围为 1.7 至 2.1。准谐波相界的克拉佩龙斜率为 $(7.4 \pm 0.1)$ MPa/K，并在 116.2 GPa 和 2660 K 处与模型地温相交，其中转变使硅酸盐电导率提高了 47%，达到 8.6 W/(m K)。 基底热边界层中的加热将 CMB 处的 MgO 和 PPv 电导率降低至 37.3 和 6.7 W/(m·K)，其中对于 80 vol% 硅酸盐和 20 vol% MgO 的无铁骨料，Hashin-Shtrikman 界限为 9.5-11.4 W/(m·K)，涵盖了早期热流估计中使用的 10 W/(m·K)。密度-温度参数化为下地幔热模型提供了内在的端元参考。
**讨论重点：** 准谐波相界的克拉佩龙斜率为 $(7.4 \pm 0.1)$ MPa/K，并在 116.2 GPa 和 2660 K 处与模型地温相交，其中转变使硅酸盐电导率提高了 47%，达到 8.6 W/(m K)。线性化声子玻尔兹曼输运方程 (LBTE) 的直接求解需要对每个热力学状态进行数千次密度泛函理论 (DFT) 力评估。 结合关键词看，阅读时应重点关注MACE 势函数相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

### 6. Comparative Molecular Dynamics Study of Initial Oxide Film Growth on Al, Mg, and Ti Using a Universal Neural Network Potential

- Source: arXiv
- Date: 2026-11-24T14:12:12Z
- Venue: cond-mat.mtrl-sci
- Authors: Yoyo Hinuma, Taisuke Hasegawa
- Link: https://arxiv.org/abs/2611.32659v1
- Score: 8.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 许多金属（例如铝和钛）会自发形成氧化膜，该氧化膜可能是钝化的。我们报告了使用通用神经网络势 (NNP) 通过分子动力学 (MD) 对三种主要轻结构金属 Al、Mg 和 Ti 上氧化膜形成的直接计算观察。在 MD 模拟过程中提供 O2 分子以补充金属消耗的 O2。在氧气压力为 102-103 atm 的情况下，Al 和 Ti 在模拟的几皮秒内形成了 1-2 nm 厚的薄膜。 所有金属氧化物的薄膜厚度继续与模拟时间的对数成比例增加，与卡布雷拉-莫特理论一致。 Al 和 Ti 氧化物在表面生长，而 Mg 氧化物则生长到 Mg 金属中。 Al、Mg和Ti在氧化物中分别配位约4.4、4.3和5.2倍。
**讨论重点：** 许多金属（例如铝和钛）会自发形成氧化膜，该氧化膜可能是钝化的。我们报告了使用通用神经网络势 (NNP) 通过分子动力学 (MD) 对三种主要轻结构金属 Al、Mg 和 Ti 上氧化膜形成的直接计算观察。 结合关键词看，阅读时应重点关注神经网络势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 7. OMNI-P3x universal neural network potential for large-scale computational photochemistry workflows

- Source: arXiv
- Date: 2026-11-24T07:47:42Z
- Venue: physics.chem-ph, physics.comp-ph
- Authors: Mikołaj Martyka, Joanna Jankowska, Pavlo O. Dral
- Link: https://arxiv.org/abs/2611.32133v1
- Score: 8.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 计算光化学支持新材料的设计和理解。然而，激发态量子力学（QM）计算的高昂成本使得筛选大型分子库的成本过高。为了解决这一限制，我们引入了 OMNI-P3x，这是一种通用机器学习原子间势 (MLIP)，用于中性和带电有机分子的单线态基态和激发态模拟。它经过基态和激发态构象的训练，可以执行完整的计算光化学工作流程，精度接近 TD-DFT。 我们通过筛选 234,375 个 flavylium 衍生物的组合库来证明其实际适用性，其中预训练模型执行基态几何优化并预测吸收特性，而无需额外的 QM 计算。经过微调，我们进一步筛选了 162,960 种呫吨基染料，确定了红色、近红外和短波长红外发射的新候选染料。此外，在没有参考原子电荷的情况下学习的状态依赖神经电荷提供了激发时分子内电荷重新分布的可解释图片。
**讨论重点：** 计算光化学支持新材料的设计和理解。我们通过筛选 234,375 个 flavylium 衍生物的组合库来证明其实际适用性，其中预训练模型执行基态几何优化并预测吸收特性，而无需额外的 QM 计算。 结合关键词看，阅读时应重点关注神经网络势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 8. Machine learning interatomic potentials and orientational defects in polymers

- Source: arXiv
- Date: 2026-11-18T09:54:37Z
- Venue: cond-mat.mtrl-sci, cond-mat.soft, physics.chem-ph
- Authors: Arnold Kiv, Volodymyr Soloviev, Andrii Tuzhykov, Andrii Bielinskyi, Taras Kavetskyy, Nataliia Hoivanovych
- Link: https://arxiv.org/abs/2611.24148v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 丙烯酸化环氧化大豆油（AESO）的光聚合是一种软质生物基材料中自组织过程的便捷模型：紫外线引发自由基链式反应，不断生长的网络释放热量，分子基团的迁移性在多个时间尺度上同时发生变化。我们从两个方面来跟踪这一过程。 实验上，在间歇开/关照明方案下，以 500-5000 Hz 的频率记录了含有 3 mol% 光引发剂 DMPA 的 AESO:VDM (1:0.5) 混合物的介电常数的实部和虚部，并使用滑动窗口香农熵和 Grassberger-Procaccia 相关积分对所得时间序列进行了分析。这两项测量都表明，固化开始时的短光脉冲会触发强相关的集体松弛，这种松弛会随着网络的形成而消失，只留下局部重新定向活跃。 我们将这些重定向称为取向缺陷，并使用AESO片段的五种旋转模式（$α$、$α/β$、$β$、$γ$、$δ$）的弛豫二面角扫描，通过MACE-OFF23机器学习原子间势来量化其能量。 与密度泛函理论 (DFT) 参考曲线相比，MACE 再现了所有五个曲线的形状 (Pearson $r=0.95$-$0.98$) 和势垒层次 - 从受约束主链旋转的 2.9 eV，通过丙烯酸酯旋转的 0.54-0.81 eV，到甲基的 0.16-0.18 eV 和羟基旋转的 0.06 eV - 而低估势垒高度 3-20%。简单的阿伦尼乌斯估计表明，丙烯酸酯旋转是最接近介电测量频率窗口的模式。
**讨论重点：** 丙烯酸酯环氧化大豆油 (AESO) 的光聚合是一种柔软的生物基材料中自组织过程的便捷模型：紫外线引发自由基链式反应，不断增长的网络释放热量，分子团的迁移率同时在多个时间尺度上发生变化。我们从两个方面跟踪这个过程。 结合关键词看，阅读时应重点关注机器学习原子间势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 9. Efficient Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-11-17T09:14:12Z
- Venue: cond-mat.mtrl-sci, cs.LG
- Authors: Yury Lysogorskiy, Anton Bochkarev, Ralf Drautz
- Link: https://arxiv.org/abs/2611.22444v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 机器学习原子间势 (MLIP) 的精度接近量子力学参考计算，而成本仅为其一小部分。效率是多层投资计划的目的，但高效多层投资计划的策略尚未得到系统的审查。本次审查以效率为指导方针。为了在共同基础上比较 MLIP，我们用完整的基础扩展、原子簇扩展 (ACE) 及其图泛化 (GRACE) 来表示它们。该展开式是规范的，由单粒子函数的乘积构建。 QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 由于效率仅在给定精度下才有意义，因此我们还比较了精度和成本。在 Matbench Discovery 排行榜上，三到五层的模型接近更深层次模型的精度，而一个基础（沿着误差和速度的 Pareto 前沿截断）的成本跨越两个数量级以上。最终，训练数据决定了任何 MLIP 的质量。
**讨论重点：** 经典的原子间势（例如嵌入原子方法）和许多现代 MLIP（包括等变变压器）可以在此展开中表示。效率是多层投资计划的目的，但高效多层投资计划的策略尚未得到系统的审查。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 10. Computing hydration free energies and crystalline solubility of drug-like molecules with MACE

- Source: arXiv
- Date: 2026-11-24T20:35:20Z
- Venue: physics.chem-ph
- Authors: J. Harry Moore, Paul Mortenson, Davide Branduardi, Pavel Buslaev, Javier Antorán, Laurence Midgley
- Link: https://arxiv.org/abs/2611.33408v1
- Score: 4.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 准确预测热力学溶解度对于药物发现至关重要，它会影响口服生物利用度并推动配方化学决策。内在溶解度的第一性原理计算提供了对现有的直接数据驱动预测器实现卓越泛化的潜力，这些预测器在训练分布之外通常会遭受显着的性能下降。 虽然自由能微扰计算为估算这些量提供了一个严谨的框架，但其准确性通常受所用经验力场的质量限制。在本文中，我们介绍了一种由MACE系列机器学习原子间势驱动的计算工作流程，用于计算中性类药物分子的溶解度。 我们引入了 $λ$-MACE，这是一种针对凝聚相自由能计算进行优化的潜在方法，它能够以实验精度对 FreeSolv 数据库中的 70 种化合物的评估集进行水合自由能计算，这些化合物是根据与药物化学的相关性而选择的。我们进一步将这些水合自由能计算与升华自由能计算结合起来，在已知的实验晶体结构的情况下，预测另外一组 10 种化合物的晶体溶解度。 我们的每个计算分支都实现了最先进的性能，水合分支具有实验精度，升华分支的精度可与行业标准 DFT 相媲美。然而，结合两条腿后的总体误差导致精度为 1.53 个对数单位。这明显高于实验精度（0.17-0.6 对数单位）。缩小这一差距将需要每条腿的精度大大提高，约为化学精度的一半（0.5 kcal/mol），而晶体热力学是剩下的最困难的挑战。
**讨论重点：** 在这项工作中，我们提出了一个由机器学习原子间势 MACE 系列驱动的计算工作流程，用于计算中性类药物分子的溶解度。虽然自由能扰动计算提供了一个严格的框架来估计这些量，但它们的准确性通常受到所使用的经验力场的质量的限制。 结合关键词看，阅读时应重点关注机器学习原子间势相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

## 凝聚态物理强关联体系和多铁性质

### 1. Triplet Pairing in an Altermagnetic Hubbard Model for Ultracold Atoms

- Source: arXiv
- Date: 2026-12-09T04:12:52Z
- Venue: cond-mat.supr-con, cond-mat.quant-gas, cond-mat.str-el
- Authors: Tao Cheng, Wei-Jian Liang, Jian-Jian Miao, Wei-Qiang Chen
- Link: https://arxiv.org/abs/2612.14288v1
- Score: 29.0
- Match: 标题匹配 Hubbard model; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Hubbard 模型、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Altermagnetic Superlattice: Imaging Real-Space Spin Signatures

- Source: arXiv
- Date: 2026-12-10T14:22:37Z
- Venue: cond-mat.mes-hall
- Authors: Xing-Yao Guo, Xizhi Fu, Jin-Xin Hu
- Link: https://arxiv.org/abs/2612.16822v1
- Score: 27.0
- Match: 摘要匹配 altermagnetism; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 这种介观图案提供了一种通过自旋极化扫描隧道显微镜识别交替磁序的新途径，而无需分辨原子尺度的磁性子晶格。除了这种平衡自旋特征外，通过空间均匀的照射，还可以在交替磁性超晶格中诱导出局部自旋光电流。根据光的偏振，这些自旋光电流形成独特的空间织构，包括新颖的纳米级涡旋。 因此，我们的结果确立了人工超晶格作为在实空间识别交错磁序和光学控制自旋电流织构的平台。
**讨论重点：** 交错磁性的特点是独特的动量依赖性自旋劈裂，但在二维材料中识别其实空间特征仍然具有挑战性。在本文中，我们展示了通过使交错磁体受到静电超晶格势的作用，可以将动量相关的自旋劈裂转换为介观实空间指纹。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Altermagnetic Fermi superfluids at the BEC-BCS crossover

- Source: arXiv
- Date: 2026-12-09T10:05:32Z
- Venue: cond-mat.quant-gas, cond-mat.supr-con
- Authors: Xia-Ji Liu, Hui Hu
- Link: https://arxiv.org/abs/2612.14704v1
- Score: 25.0
- Match: 摘要匹配 altermagnetism; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：We investigate the zero-temperature phase diagram of a two-dimensional $s$-wave Fermi superfluid with $d$-wave altermagnetic spin splitting across the BEC-BCS crossover, using Gaussian pair-fluctuation theory beyond mean-field. We predict a remarkably broad stability window for the inhomogeneous Fulde-Ferrell-Larkin-Ovchinnikov (FFLO) superfluid, which emerges beyond a critical altermagnetic coupling $λ_{c}$ and extends from the BCS regime into the crossover region. The instability of the uniform superfluid is driven by two distinct mechanisms: quasiparticle gap closing on the BCS side and softening of a finite-momentum roton minimum in the Goldstone-mode dispersion near the crossover. Both are unified by the Landau criterion, according to which the critical superfluid velocity vanishes at $λ_{c}$ through either fermionic or collective excitations. At weak attraction, the FFLO phase terminates at a second critical coupling $λ_{\mathrm{FFLO}}$, beyond which the system becomes normal. Remarkably, for sufficiently strong altermagnetic coupling, a re-entrant FFLO phase emerges, enclosing a pocket of normal state on the BCS side. We further show that altermagnetism substantially reshapes the equation of state, with modest effects in the BCS regime but pronounced changes near unitarity and on the BEC side, where the effective mass of composite bosons is enhanced.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 4. Topological altermagnetism in K$_3$Fe$_2$Se$_4$

- Source: arXiv
- Date: 2026-12-10T05:52:42Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Takahiro Misawa, Kota Ido, Takashi Koretsune
- Link: https://arxiv.org/abs/2612.16170v1
- Score: 23.0
- Match: 标题匹配 altermagnetism; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Altermagnets, collinear antiferromagnets whose electronic bands show momentum-dependent spin splitting without spin-orbit coupling, have attracted much interest because they exhibit ferromagnet-like responses despite zero net magnetization. Since they are defined without spin-orbit coupling, whereas topological insulators usually rely on it, altermagnets seem incompatible with topological insulating states. Here, by ab initio calculations, we show that the block-type antiferromagnet K$_3$Fe$_2$Se$_4$, in its collinear limit, hosts both altermagnetism and nontrivial band topology characterized by a quantized spin-resolved Zak phase. A key to realizing this coexistence is the emergent spin-polarized Su-Schrieffer-Heeger chain induced by the block-type antiferromagnetic order. Consequently, spin-polarized edge states appear when the chains are cut at the long Fe-Fe bonds. We confirm that the spin splitting and edge states remain nearly unchanged under the experimentally observed canting. Our findings identify collinear block order as a route to the coexistence of nontrivial band topology and altermagnetism.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Magnetocrystalline anisotropy and Néel vector reorientation driven by first-order spin-orbit splitting in p-type altermagnetic $α$-MnTe

- Source: arXiv
- Date: 2026-12-09T14:18:27Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Oleg Rubel, Marine Balanant, Xavier Rocquefelte
- Link: https://arxiv.org/abs/2612.15045v1
- Score: 23.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：$α$-MnTe is an altermagnet with a small spontaneous anomalous Hall conductivity, and hole doping has been proposed as a way to enhance it. Li doping, however, turns the Néel vector from the basal plane to the $c$ axis, where symmetry forbids the anomalous Hall effect. We show that this reorientation comes from the first-order spin-orbit splitting of the degenerate top of the valence band at the $A$ point. When the Néel vector turns to the $c$ axis, the valence band edge rises by 0.25 eV. Li on Mn sites acts as an acceptor that shifts the Fermi energy rigidly into the valence band, and each hole lowers the energy of this orientation by up to the same amount, enough to turn the Néel vector already at a few $10^{19}$ cm$^{-3}$. Symmetry arguments show that, by the same mechanism, doping an insulating compensated collinear magnet whose band edge is an orbital doublet protected by a rotation axis of order three or higher favours a Néel vector along this axis, where the anomalous Hall effect is forbidden.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 6. Classical algorithms for quantum many-body systems in equilibrium

- Source: arXiv
- Date: 2026-12-09T18:41:27Z
- Venue: quant-ph, cond-mat.str-el
- Authors: Naixu Guo, Bin Cheng, Patrick Rebentrost, Feng Pan
- Link: https://arxiv.org/abs/2612.15446v1
- Score: 19.0
- Match: 摘要匹配 tensor network; 标题匹配 quantum many-body; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注张量网络、量子多体相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 7. Observation of lattice superfluidity in the 3D attractive fermionic Hubbard model

- Source: arXiv
- Date: 2026-12-08T15:58:26Z
- Venue: cond-mat.quant-gas, cond-mat.str-el, cond-mat.supr-con
- Authors: De-Zhi Zhu, Yan-Song Zhu, Yu-Feng Song, Yu-Xuan Wang, Hao-Nan Sun, Si-Yuan Chen
- Link: https://arxiv.org/abs/2612.13419v1
- Score: 18.0
- Match: 标题匹配 Hubbard model; 摘要匹配 high-temperature superconductivity; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Hubbard 模型、高温超导相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 8. Symmetry-driven Multipiezo Effect with Five Coexisting Responses in Janus Cr2XYO Altermagnets

- Source: arXiv
- Date: 2026-12-10T10:11:39Z
- Venue: cond-mat.mtrl-sci
- Authors: Kai Cheng, Liuzhen He, Sandong Guo, Yan Su, Xue Jiang, Jijun Zhao
- Link: https://arxiv.org/abs/2612.16484v1
- Score: 16.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 9. Orientation-dependent interfacial ferroelectricity coupled to superconductivity at LaAlO3/KTaO3 interfaces

- Source: arXiv
- Date: 2026-12-10T08:00:14Z
- Venue: cond-mat.supr-con
- Authors: M. D. Dong, M. Qin, J. D. Xu, X. X. Yang, X. B. Cheng, Q. M. Chen
- Link: https://arxiv.org/abs/2612.16301v1
- Score: 16.0
- Match: 标题匹配 ferroelectricity; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注铁电性相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 10. Generalized quantum geometric rectifier with auxiliary fields

- Source: arXiv
- Date: 2026-12-10T08:03:39Z
- Venue: cond-mat.mes-hall
- Authors: Timsy T. Lin, Zhi-Chun Ouyang, Jin-Xin Hu, K. T. Law
- Link: https://arxiv.org/abs/2612.16304v1
- Score: 15.0
- Match: 摘要匹配 altermagnetic; 摘要匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。
