# Latest papers for 程旭丽

Updated: 2026-12-04T12:39:38.535007+00:00
Window: last 14 days

## Notes

- arXiv query failed for 凝聚态物理强关联体系和多铁性质: The read operation timed out
- 凝聚态物理强关联体系和多铁性质 kept previous papers because the current query returned 0 results.

## 机器学习分子动力学模拟与热力学性质

### 1. Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows and Fine-Tuned Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-03T15:14:59Z
- Venue: cond-mat.mtrl-sci, physics.chem-ph
- Authors: Harveen Kaur, Edgar Olehnovics, Venkat Kapil, Matteo Salvalaglio
- Link: https://arxiv.org/abs/2612.05888v1
- Score: 18.0
- Match: 标题匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 预测分子晶体的热力学稳定性需要精确的自由能计算，其中能量和熵的贡献都是根据第一性原理导出的非简谐势能面来估计的。 传统上，基于热力学积分的方法用于自由能估计，但需要多个中间态来在自由能扰动下实现连续状态之间足够的构型重叠，这使得这些方法的计算成本很高，即使对于使用（微调的）基础机器学习原子间势的模拟也是如此。 在这项工作中，我们将归一化流与微调的机器学习原子间势相结合，以计算高效的单次方式估计第一原理质量的非谐自由能。我们使用 vdW-DF2 级别的微调 MACE-MP0-b3 基础模型，通过经典 NVT 模拟对势能表面进行采样，从而包括非谐波能量贡献。然后使用分子动力学的样本来训练归一化流模型以获得非和谐熵贡献。 使用这种方法计算出的非简谐晶格自由能与简谐近似值进行比较，后者在此处充当基线参考。在 X23 中，非谐晶格自由能校正的平均绝对量值为 0.85 kJ/mol，约 40% 的系统超过 1 kJ/mol，并且主要与构型熵贡献（平均绝对量值约 1.00 kJ/mol）相关，而不是与能量贡献（约 0.27 kJ/mol）相关。
**讨论重点：** 使用这种方法计算出的非简谐晶格自由能与简谐近似值进行比较，后者在此处充当基线参考。传统上，基于热力学积分的方法用于自由能估计，但需要多个中间态来在自由能扰动下实现连续状态之间足够的构型重叠，这使得这些方法的计算成本很高，即使对于使用（微调的）基础机器学习原子间势的模拟也是如此。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 2. Scaling charge-aware machine learning molecular dynamics through memory-bounded GPU streaming

- Source: arXiv
- Date: 2026-11-27T16:03:06Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci
- Authors: Xiaoyun Yu, Yicheng Chen, Peichen Zhong
- Link: https://arxiv.org/abs/2611.37665v1
- Score: 15.0
- Match: 标题匹配 machine learning molecular dynamics; 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 电荷感知机器学习原子间势 (MLIP) 捕获长程静电和电响应，但在全局静电求解中保留神经激活会创建限制模拟规模的激活记忆墙。在这里，我们介绍 ERStream，一种用于学习电荷等变 MLIP 的 GPU 引擎，应用于一层和两层 MACE-ER 和 DPA4C-ER。 ERStream 在全局求解之前丢弃前向激活，然后在每个图块中重新具体化它们，将神经记忆限制在一个图块内，而不改变训练后的电位。 每一步都会评估远程力和玻恩有效电荷响应，单层 MACE-ER 在一台 NVIDIA B200 上可容纳 3 亿个水原子，在一台 RTX~5090 上可容纳 8100 万个水原子，而 8 个 GPU 对 210 万个原子溶剂化蛋白质实现了 7.8 倍的加速。这些模型仅接受能量和力的训练，可重现 SrTiO$_3$ 声子分裂和水团簇红外光谱。 ERStream 还运行显式溶剂蛋白质动力学、一千万个原子的孤立水滴和固液润湿。 去除这种激活记忆墙可以使集体静电、界面和场驱动现象的设备规模模拟达到常规原子建模的范围。
**讨论重点：** 在这里，我们介绍 ERStream，一种用于学习电荷等变 MLIP 的 GPU 引擎，应用于一层和两层 MACE-ER 和 DPA4C-ER。 ERStream 在全局求解之前丢弃前向激活，然后在每个图块中重新具体化它们，将神经记忆限制在一个图块内，而不改变训练后的电位。 结合关键词看，阅读时应重点关注机器学习分子动力学、机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 3. Orientation-Tunable Interfacial Thermal Conductance in Lateral MoSe2/MoS2 Heterostructures: A Deep Potential Molecular Dynamics Study

- Source: arXiv
- Date: 2026-11-18T14:51:32Z
- Venue: cond-mat.mtrl-sci
- Authors: Shirin Sabokdast, Pedram Mirchi, Ali Rajabpour
- Link: https://arxiv.org/abs/2611.24547v1
- Score: 14.0
- Match: 标题匹配 deep potential molecular dynamics; 摘要匹配 DeepMD; 摘要匹配 DeePMD-kit

**中文摘要：** 管理横向二维过渡金属二硫属化物 (TMD) 异质结构中界面的热流是下一代纳米电子和光电器件的关键挑战。为了解决这个问题，我们使用 DeePMD-kit 在密度泛函理论 (DFT) 数据上训练了深度学习原子间势 (DLP)，然后将其与非平衡分子动力学 (NEMD) 模拟配对，以研究横向 MoSe$_2$/MoS$_2$ 异质结构中的界面热导 (ITC)，同时考虑扶手椅和锯齿形界面方向。 我们训练的势与 DFT 能量、力和声子色散关系密切匹配，这证实了其热传输模拟的可靠性。检查从 10 到 40 nm 的电池长度并外推到无限长度，扶手椅界面显示出比之字形界面 (387 MW/m$^2$K) 更高的 ITC (473 MW/m$^2$K)，并且扶手椅界面在考虑的每个长度上都保持较高。随着温度升高，两者都会进一步增加。在 300 K 时，状态的振动密度在扶手椅界面处显示出比锯齿形界面处更大的声子谱重叠。 总之，这些结果为研究横向 TMD 异质结构中的热传输提供了坚实的机器学习框架，并将界面方向确定为控制这些结处散热的有效手段。
**讨论重点：** 为了解决这个问题，我们使用 DeePMD-kit 在密度泛函理论 (DFT) 数据上训练了深度学习原子间势 (DLP)，然后将其与非平衡分子动力学 (NEMD) 模拟配对，以研究横向 MoSe$_2$/MoS$_2$ 异质结构中的界面热导 (ITC)，同时考虑扶手椅和锯齿形界面方向。总之，这些结果为研究横向 TMD 异质结构中的热传输提供了坚实的机器学习框架，并将界面方向确定为控制这些结处散热的有效手段。 结合关键词看，阅读时应重点关注深度势分子动力学、DeepMD、DeePMD-kit相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 4. Are universal machine learning interatomic potentials (uMLIPs) a real alternative to classical interatomic potentials for the allotropes of 2D materials?

- Source: arXiv
- Date: 2026-11-29T10:41:31Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Marcin Maździarz
- Link: https://arxiv.org/abs/2611.39533v1
- Score: 13.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 专门的机器学习原子间势（sMLIP）在描述二维（2D）材料同素异形体方面表现不佳，表明该领域的可转移性有限。原子间势的比较通常侧重于根据密度泛函理论 (DFT) 计算得出的数据集计算平均绝对误差 (MAE)，而不是评估预测的物理正确性或它们是否满足诺依曼原理。通用机器学习原子间势（uMLIP）在这种情况下会表现得更好吗？ 此外，它们在 CPU 上的计算成本与经典原子间势的计算成本相比如何？
**讨论重点：** 专门的机器学习原子间势（sMLIP）在描述二维（2D）材料同素异形体方面表现不佳，表明该领域的可转移性有限。原子间势的比较通常侧重于根据密度泛函理论 (DFT) 计算得出的数据集计算平均绝对误差 (MAE)，而不是评估预测的物理正确性或它们是否满足诺依曼原理。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 5. Lattice Thermal Conductivity of MgO and the MgSiO$_3$ Polymorphs Bridgmanite and Post-Perovskite at Lower-Mantle Conditions Using Fine-Tuned MACE Potentials

- Source: arXiv
- Date: 2026-11-24T15:01:28Z
- Venue: cond-mat.mtrl-sci
- Authors: Amrendra Kumar Tiwari, Sandro Jahn
- Link: https://arxiv.org/abs/2611.32761v1
- Score: 9.0
- Match: 标题匹配 MACE potential; 近两周发布

**中文摘要：** 穿过核幔边界 (CMB) 的热流取决于最下地幔矿物的晶格热导率 ($κ_{\mathrm{latt}}$)，但计算出的 MgO CMB 值相差数倍，并且在桥锰矿-后钙钛矿转变范围内热导率的高温估计增加了约 20% 至 50%。线性化声子玻尔兹曼输运方程 (LBTE) 的直接求解需要对每个热力学状态进行数千次密度泛函理论 (DFT) 力评估。 在这里，我们用 MgO、MgSiO3 桥锰矿 (Pv) 和 MgSiO3 后钙钛矿 (PPv) 的特定相、微调的 MACE 电势代替这些评估。势能再现所有三相的 DFT 能量、力、应力、压力-体积关系和压缩态声子。对于 0 GPa 的 MgO，在其他方面相同的输运计算中用 DFT 力替换 MACE 力会使 $κ_{\mathrm{latt}}$ 在 300 K 时改变 0.2%，在 2000 K 时改变 1.9%。 在相同压力和温度下，PPv 的电导率比 Pv 高 44-55%，且具有强各向异性，$κ_{[100]}/κ_{[010]}$ 范围为 1.7 至 2.1。准谐波相界的克拉佩龙斜率为 $(7.4 \pm 0.1)$ MPa/K，并在 116.2 GPa 和 2660 K 处与模型地温相交，其中转变使硅酸盐电导率提高了 47%，达到 8.6 W/(m K)。 基底热边界层中的加热将 CMB 处的 MgO 和 PPv 电导率降低至 37.3 和 6.7 W/(m·K)，其中对于 80 vol% 硅酸盐和 20 vol% MgO 的无铁骨料，Hashin-Shtrikman 界限为 9.5-11.4 W/(m·K)，涵盖了早期热流估计中使用的 10 W/(m·K)。密度-温度参数化为下地幔热模型提供了内在的端元参考。
**讨论重点：** 准谐波相界的克拉佩龙斜率为 $(7.4 \pm 0.1)$ MPa/K，并在 116.2 GPa 和 2660 K 处与模型地温相交，其中转变使硅酸盐电导率提高了 47%，达到 8.6 W/(m K)。线性化声子玻尔兹曼输运方程 (LBTE) 的直接求解需要对每个热力学状态进行数千次密度泛函理论 (DFT) 力评估。 结合关键词看，阅读时应重点关注MACE 势函数相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

### 6. Comparative Molecular Dynamics Study of Initial Oxide Film Growth on Al, Mg, and Ti Using a Universal Neural Network Potential

- Source: arXiv
- Date: 2026-11-24T14:12:12Z
- Venue: cond-mat.mtrl-sci
- Authors: Yoyo Hinuma, Taisuke Hasegawa
- Link: https://arxiv.org/abs/2611.32659v1
- Score: 9.0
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

**中文摘要：** 丙烯酸酯环氧化大豆油 (AESO) 的光聚合是一种柔软的生物基材料中自组织过程的便捷模型：紫外线引发自由基链式反应，不断增长的网络释放热量，分子团的迁移率同时在多个时间尺度上发生变化。我们从两个方面跟踪这个过程。 实验上，在间歇开/关照明方案下，以 500-5000 Hz 的频率记录了含有 3 mol% 光引发剂 DMPA 的 AESO:VDM (1:0.5) 混合物的介电常数的实部和虚部，并使用滑动窗口香农熵和 Grassberger-Procaccia 相关积分对所得时间序列进行了分析。这两项测量都表明，固化开始时的短光脉冲会触发强相关的集体松弛，这种松弛会随着网络的形成而消失，只留下局部重新定向活跃。 我们将这些重新定向描述为方向缺陷，并使用 AESO 片段的五种旋转模式（$α$、$α/β$、$β$、$γ$、$δ$）的松弛二面角扫描，通过 MACE-OFF23 机器学习原子间势来量化其能量。 与密度泛函理论 (DFT) 参考曲线相比，MACE 再现了所有五个曲线的形状 (Pearson $r=0.95$-$0.98$) 和势垒层次 - 从受约束主链旋转的 2.9 eV，通过丙烯酸酯旋转的 0.54-0.81 eV，到甲基的 0.16-0.18 eV 和羟基旋转的 0.06 eV - 而低估势垒高度 3-20%。简单的阿伦尼乌斯估计表明，丙烯酸酯旋转是最接近介电测量频率窗口的模式。
**讨论重点：** 丙烯酸酯环氧化大豆油 (AESO) 的光聚合是一种柔软的生物基材料中自组织过程的便捷模型：紫外线引发自由基链式反应，不断增长的网络释放热量，分子团的迁移率同时在多个时间尺度上发生变化。我们从两个方面跟踪这个过程。 结合关键词看，阅读时应重点关注机器学习原子间势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 9. Efficient Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-11-17T09:14:12Z
- Venue: cond-mat.mtrl-sci, cs.LG
- Authors: Yury Lysogorskiy, Anton Bochkarev, Ralf Drautz
- Link: https://arxiv.org/abs/2611.22444v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 机器学习原子间势 (MLIP) 的精度接近量子力学参考计算，而成本仅为其一小部分。效率是多层投资计划的目的，但高效多层投资计划的策略尚未得到系统的审查。本次审查以效率为指导方针。为了在共同基础上比较 MLIP，我们用完整的基础扩展、原子簇扩展 (ACE) 及其图泛化 (GRACE) 来表示它们。该展开式是规范的，由单粒子函数的乘积构建。 经典的原子间势（例如嵌入原子方法）和许多现代 MLIP（包括等变变压器）可以在此展开中表示。因此，MLIP 架构的许多明显多样性反映了如何处理非线性、层耦合和优化，而不是模型可以表示哪些交互。我们展示了 MLIP 的成本如何在系统规模上以及在张量分解的固定秩下在模型复杂度上变得线性，并且我们讨论了机器学习的作用，它提供了非线性参数化和优化。 由于效率仅在给定精度下才有意义，因此我们还比较了精度和成本。在 Matbench Discovery 排行榜上，三到五层的模型接近更深层次模型的精度，而一个基础（沿着误差和速度的 Pareto 前沿截断）的成本跨越两个数量级以上。最终，训练数据决定了任何 MLIP 的质量。
**讨论重点：** 经典的原子间势（例如嵌入原子方法）和许多现代 MLIP（包括等变变压器）可以在此展开中表示。效率是多层投资计划的目的，但高效多层投资计划的策略尚未得到系统的审查。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 10. Computing hydration free energies and crystalline solubility of drug-like molecules with MACE

- Source: arXiv
- Date: 2026-11-24T20:35:20Z
- Venue: physics.chem-ph
- Authors: J. Harry Moore, Paul Mortenson, Davide Branduardi, Pavel Buslaev, Javier Antorán, Laurence Midgley
- Link: https://arxiv.org/abs/2611.33408v1
- Score: 5.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 准确预测热力学溶解度对于药物发现至关重要，它会影响口服生物利用度并推动配方化学决策。内在溶解度的第一性原理计算提供了对现有的直接数据驱动预测器实现卓越泛化的潜力，这些预测器在训练分布之外通常会遭受显着的性能下降。 虽然自由能扰动计算提供了一个严格的框架来估计这些量，但它们的准确性通常受到所使用的经验力场的质量的限制。在这项工作中，我们提出了一个由机器学习原子间势 MACE 系列驱动的计算工作流程，用于计算中性类药物分子的溶解度。 我们引入了 $λ$-MACE，这是一种针对凝聚相自由能计算进行优化的潜在方法，它能够以实验精度对 FreeSolv 数据库中的 70 种化合物的评估集进行水合自由能计算，这些化合物是根据与药物化学的相关性而选择的。我们进一步将这些水合自由能计算与升华自由能计算结合起来，在已知的实验晶体结构的情况下，预测另外一组 10 种化合物的晶体溶解度。 我们的每个计算分支都实现了最先进的性能，水合分支具有实验精度，升华分支的精度可与行业标准 DFT 相媲美。然而，结合两条腿后的总体误差导致精度为 1.53 个对数单位。这明显高于实验精度（0.17-0.6 对数单位）。缩小这一差距将需要每条腿的精度大大提高，约为化学精度的一半（0.5 kcal/mol），而晶体热力学是剩下的最困难的挑战。
**讨论重点：** 在这项工作中，我们提出了一个由机器学习原子间势 MACE 系列驱动的计算工作流程，用于计算中性类药物分子的溶解度。虽然自由能扰动计算提供了一个严格的框架来估计这些量，但它们的准确性通常受到所使用的经验力场的质量的限制。 结合关键词看，阅读时应重点关注机器学习原子间势相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

## 凝聚态物理强关联体系和多铁性质

### 1. From symmetry-preserving spin fluctuations to altermagnetism-breaking magnetic order

- Source: arXiv
- Date: 2026-12-01T10:10:46Z
- Venue: cond-mat.str-el
- Authors: Evgeny A. Stepanov
- Link: https://arxiv.org/abs/2612.01456v1
- Score: 29.0
- Match: 摘要匹配 Hubbard model; 标题匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet

**中文摘要：** 交替磁性是一种共线磁性态，其特征是在电子谱函数中存在动量相关的自旋劈裂，并受到特定自旋群对称性的保护。由于库仑相互作用保持这种对称性，因此通常认为电子关联会使交错磁态重整化，而不是破坏它们。在这里，我们证明了非局域关联仍能破坏交替磁性有序。 QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 由此产生的轨道之间平行自旋排列与交替磁性所依据的轨道间自旋补偿不相容。值得注意的是，即使在没有洪德交换的情况下，这种机制也能实现，而洪德交换通常有利于轨道之间的平行自旋，这表明仅非局域关联就能有利于破坏交替磁性的竞争性磁序。
**讨论重点：** 在为实现相互作用驱动的交错磁性而提出的最小双轨道哈伯德模型中，我们发现了沿正交晶体学方向具有轨道相关波矢的强不相称磁涨落。由于库仑相互作用保持这种对称性，因此通常预计电子关联会使交替磁态重整化，而不是破坏它们。 结合关键词看，阅读时应重点关注Hubbard 模型、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Optopiezo-anomalous Hall effect: Diagnosing altermagnets

- Source: arXiv
- Date: 2026-12-01T18:51:16Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Mohsen Yarmohammadi, James K. Freericks, Jairo Sinova
- Link: https://arxiv.org/abs/2612.02414v1
- Score: 22.0
- Match: 摘要匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 与贝里曲率偶极子的非线性霍尔信号不同，OPAHE在电流中是线性的，并与应变和光学泵浦锁定。
**讨论重点：** 本文提出了一种新的光学开关、压电读出的可变磁性指纹，称为光压电异常霍尔效应（OPAHE）。在连续介质模型中，$1/ω$的领先阶上，双频光在$d$-波可变磁体中开启OPAHE，而在反铁磁体中使其为零；在平面$g$-波和$i$-波可变磁体中，单束光就足够了。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Differentiable Variational Projector Quantum Monte Carlo: Accurate Simulation of the Hubbard Model

- Source: arXiv
- Date: 2026-12-02T15:22:30Z
- Venue: cond-mat.str-el
- Authors: Shao-Hang Shi, Cong Zhang, Xiaodong Wang, Shi-Xin Zhang, Zi-Xiang Li
- Link: https://arxiv.org/abs/2612.03996v1
- Score: 20.0
- Match: 摘要匹配 strongly correlated systems; 标题匹配 Hubbard model; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 将VPQMC应用于1/8掺杂的二维哈伯德模型，VPQMC证实了在高达$16\times16$的晶格上，在$t'=0$时存在稳健的填充条纹，所获得的能量与最先进的基准相当或更低。在$t'/t=-0.2$时，我们的大规模模拟显示，在周期性边界条件下，在高达$32\times32$方形几何结构的宽大晶格上，存在一种占主导地位的2/3填充条纹序，从而得到最先进的基态能量。 这些结果共同为掺杂哈伯德模型中竞争性条纹序提供了重要启示，并将VPQMC确立为强关联系统的一个多功能、高精度范式。
**讨论重点：** 我们引入了变分投影量子蒙特卡洛（VPQMC），这是一个可微分框架，将Gutzwiller投影的试探波函数与有限虚时演化相结合。VPQMC不是预先优化静态变分态，而是通过自动微分直接使虚时投影能量最小化。 结合关键词看，阅读时应重点关注强关联体系、Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 4. Chiral polar d-wave altermagnets with magnetochiral spin splitting in two-dimensional hybrid metal halides

- Source: arXiv
- Date: 2026-12-01T11:21:00Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Palanichamy Gayathri, Biplab Sanyal, Jonas Fransson
- Link: https://arxiv.org/abs/2612.01564v1
- Score: 19.0
- Match: 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 在七个共线次序中，它是Mn、Fe、Co和Ni在溴化物和氯化物中的基态，层间耦合可忽略不计，而Cu化合物是铁磁性的。自旋劈裂源于交换作用，在锰溴化物中达到62\,meV。SOC增加了一个非倒易能带位移，其方向由每种金属的奈尔矢量确定。 晶体的手性控制着劈裂：两种对映体在每个面内波矢处具有相反的交替磁性劈裂，并且在存在SOC的情况下，在相同的能带上具有相反的面内自旋织构，或者对于垂直于该层的奈尔矢量，具有相反的非倒易能带偏移，这是一种磁手性效应。因此，手性杂化卤化金属是交替磁体，其自旋劈裂可以通过选择对映异构体来确定。
**讨论重点：** 交错磁体是具有补偿磁矩的共线磁体，其电子能带在没有自旋轨道耦合（SOC）的情况下在动量空间中发生自旋劈裂。我们使用第一性原理计算，预测了一系列二维杂化金属卤化物S-\cmpd{M}{X}（M = Mn、Fe、Co、Ni、Cu；X = Br、Cl），它们源自手性极性层状钙钛矿S-\cmpd{Pb}{Br}（空间群$P2_1$），同时具有交错磁性、手性和极性。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Origin of magnetoelectricity in a multiferroic oxide with spin liquid-like correlations

- Source: arXiv
- Date: 2026-12-01T10:20:54Z
- Venue: cond-mat.mtrl-sci
- Authors: David W. Tam, Ermanno Botti, Flaviano José dos Santos, Christof Niedermayer, David Voneshen, Alexandra A. Turrini
- Link: https://arxiv.org/abs/2612.01477v1
- Score: 19.0
- Match: 标题匹配 multiferroic; 摘要匹配 ferroelectricity; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 在这里，我们使用带有Hubbard $U$修正的密度泛函理论计算来确定CoCr$_2$O$_4$的磁性哈密顿量。我们使用两种互补的第一性原理方法（磁力定理和总能量差）计算磁性交换相互作用。所得的海森堡哈密顿量在线性自旋波理论中用于计算磁子色散，我们将此结果与单晶上的非弹性中子散射测量结果进行比较。 我们发现，从线性响应理论中获得的哈伯德$U$参数所产生的交换相互作用与实验相比被大大低估。通过经验性地降低$U$参数，实现了与所测交换相互作用的一致性，这导致直接Cr-Cr交换和Co-Cr超交换均显著增强。 增强的直接交换产生了一种类液态的低能自旋涨落流形，该流形沿整个反铁磁区边界延伸，波矢大小几乎恒定为$|Q|$，这是螺旋自旋液体的特征。当该流形的旋转简并性被解除时，基态螺旋序在低温下出现。我们建立了CoCr$_2$O$_4$磁电行为背后的磁能标度层次结构。
**讨论重点：** 我们发现，从线性响应理论中获得的Hubbard $U$参数所产生的交换相互作用与实验相比被大大低估。CoCr$_2$O$_4$中的铁电性与一种亚铁磁性自旋螺旋相关，其较大的非公度波矢位于经典尖晶石理论所预测的稳定性区域之外，这表明传统描述中缺少一个要素。 结合关键词看，阅读时应重点关注多铁性、铁电性相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 6. Spin-orbit-induced magnetism and crystal-symmetry design of anomalous Hall effect in altermagnets

- Source: arXiv
- Date: 2026-12-02T16:07:07Z
- Venue: cond-mat.mtrl-sci
- Authors: Jiahao Shentu, Jianting Dong, Yizhuo Song, Qing Zhang, Chen Wang, Jia Zhang
- Link: https://arxiv.org/abs/2612.04072v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 反常霍尔效应（AHE）是磁体中磁有序参数的一种多功能电学探测方法，受自旋轨道耦合（SOC）和磁有序之间相互作用的支配。在交错磁体中，有限磁矩和反常霍尔电导率（AHC）原则上是受对称性允许的。然而，与铁磁体不同，交错磁体中的AHE取决于两个磁有序参数：奈尔矢量和SOC诱导的净磁矩。 此外，在大多数实验中发现的交错磁体的磁性基态中，AHC因对称性而被强制消失，这阻碍了将AHE作为反铁磁序的有效电学探测手段的部署。在这项工作中，我们首先研究了SOC诱导的净磁矩的类型，然后建立了可变磁体中AHC的统一理论框架，并基于群表示和自旋群理论确定了10个自旋劳厄群的主要贡献。 QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 在本文中，我们首先研究了SOC诱导的净磁矩的类型，然后建立了可变磁体中AHC的统一理论框架，并基于群表示和自旋群理论确定了10个自旋劳厄群的主要贡献。在交错磁体中，有限磁矩和反常霍尔电导率（AHC）原则上是受对称性允许的。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 7. QSCI-Seeded DMRG: Initializing Density Matrix Renormalization Group Calculations with Quantum-Selected Configuration Interaction Wave Functions

- Source: arXiv
- Date: 2026-12-02T13:16:18Z
- Venue: physics.chem-ph, cond-mat.str-el, quant-ph
- Authors: Yuya O. Nakagawa, Soichiro Nishio, Wataru Mizukami
- Link: https://arxiv.org/abs/2612.03802v1
- Score: 17.0
- Match: 标题匹配 density matrix renormalization group; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 我们还展示了一种工作流程，该流程将$N$-电子价态二阶微扰论应用于QSCI种子DMRG。我们的结果提出了一种有前景的量子-经典混合策略，该策略将近期的量子器件与DMRG和后续微扰理论等成熟的经典方法相结合。
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注密度矩阵重整化群相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 8. Possible unconventional superconductivity originating from hidden ladders in Sr$_3M_2$O$_5$Cl$_2$ ($M=$V, Nb)

- Source: arXiv
- Date: 2026-12-02T08:07:37Z
- Venue: cond-mat.supr-con
- Authors: Daiki Kudo, Masayuki Ochi, Kazuhiko Kuroki
- Link: https://arxiv.org/abs/2612.03363v1
- Score: 17.0
- Match: 标题匹配 unconventional superconductivity; 最近 3 天发布

**中文摘要：** 我们提出双层氧氯化物Sr$_3M_2$O$_5$Cl$_2$ ($M=$V, Nb)作为材料候选物，其中$d_{xz}/d_{yz}$能带形成有利于层间配对超导性的双腿梯形电子结构。此前，我们已在Sr$_3$Mo$_2$O$_7$中识别出这种电子结构，称之为“隐藏梯”，但尚未在该材料中观察到超导性。 在本文的氧氯化物中，Sr$_3$Mo$_2$O$_7$中$d_{xz}/d_{yz}$带的强一维性（我们推测这可能有利于密度波而非超导性）因内侧和外侧顶角阴离子之间不对称性的增强而通过不同$d$轨道之间的杂化而减弱。尽管一维性降低，但我们的分析表明，隐藏的梯形机制仍然有效，这些氯氧化物表现出强烈的超导倾向。 晶体结构的变形还会导致相邻层中过渡金属原子之间最近邻距离的缩短，这被发现会增强Sr$_3$V$_2$O$_5$Cl$_2$中$d_{xz}/d_{yz}$轨道的$t_{\rm rung}/t_{\rm leg}$，这种效应也有利于超导性。
**讨论重点：** 我们提出双层氧氯化物Sr$_3M_2$O$_5$Cl$_2$ ($M=$V, Nb)作为材料候选物，$d_{xz}/d_{yz}$能带形成有利于层间配对超导性的双腿梯形电子结构。此前，我们已在Sr$_3$Mo$_2$O$_7$中识别出这种电子结构，称之为“隐性梯”，但尚未在该材料中观察到超导性。 结合关键词看，阅读时应重点关注非常规超导相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 9. Octupolar magneto-optics of altermagnets: Spin conservation, spin-orbit coupling, and surfaces

- Source: arXiv
- Date: 2026-12-02T06:34:17Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Shun Zhou, Fangwei Han, Qi Zhang, Shen V. Chong
- Link: https://arxiv.org/abs/2612.03259v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 自旋分离导电率$Δσ$是两个自旋通道导电率之间的差值，是使交错磁体对自旋电子学具有吸引力的输运性质，但零光子波矢的磁光效应无法观察到它。我们建立了交错磁体八极磁光响应的第一性原理理论，即光波矢$\mathbf{q}$的二阶时间奇反对称电导率，并将其应用于CrSb、RuO$_2$和KV$_2$Se$_2$O。 如果没有自旋轨道耦合（SOC），每个自旋的连续性方程通过$Δσ$确定这种响应，恰好对应于保持每个自旋的粒子数不变的弛豫。恒定的展宽使每个自旋密度以$1/τ$的速率衰减，仅将此关系式的系数$1/ω$替换为$1/(ω+i/τ)$，对于带间跃迁和带内跃迁均如此。 QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 在十个表面中，只有KV$_2$Se$_2$O(001)满足清晰读出的所有条件。在该表面，近0.8 eV、0.8-1.8 $μ$rad的斜入射克尔角通过由对角介电函数固定的闭合形式因子给出复数$Δσ_{xx}$。由于在这些能量下$Δσ_{xx}$是带内的，它们也产生直流自旋劈裂比。
**讨论重点：** 我们发展了反铁磁体的八极磁光响应的第一性原理理论，即光波矢$\mathbf{q}$的二阶时间奇反对称电导率，并将其应用于CrSb、RuO$_2$和KV$_2$Se$_2$O。在没有自旋轨道耦合（SOC）的情况下，每个自旋的连续性方程通过$Δσ$确定了这种响应，这正好对应于一个保持每个自旋粒子数不变的弛豫过程。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 10. Measuring the spin-splitter conductivity of altermagnets with light

- Source: arXiv
- Date: 2026-12-02T06:26:17Z
- Venue: cond-mat.mtrl-sci
- Authors: Shun Zhou, Fangwei Han, Qi Zhang, Shen V. Chong
- Link: https://arxiv.org/abs/2612.03247v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 对CrSb、RuO$_2$和KV$_2$Se$_2$O的第一性原理计算表明，自旋轨道激活的轨道电流在可见光范围内占主导地位，而在接近0.8 eV时，C型KV$_2$Se$_2$O(001)在斜入射下的克尔角为0.8-1.8 $μ$rad，测量这种导电性时的表面校正小于1%。我们表明，如果没有自旋-轨道耦合，自旋守恒将八极磁光响应与这种电导率完全联系起来。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。
