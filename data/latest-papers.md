# Latest papers for 程旭丽

Updated: 2026-12-10T12:39:20.753811+00:00
Window: last 14 days

## Notes

- arXiv query failed for 机器学习分子动力学模拟与热力学性质: The read operation timed out
- 机器学习分子动力学模拟与热力学性质 kept previous papers because the current query returned 0 results.
- arXiv query failed for 凝聚态物理强关联体系和多铁性质: The read operation timed out
- 凝聚态物理强关联体系和多铁性质 kept previous papers because the current query returned 0 results.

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

**中文摘要：** 管理横向二维过渡金属二硫属化物 (TMD) 异质结构中界面的热流是下一代纳米电子和光电器件的关键挑战。为了解决这个问题，我们使用 DeePMD-kit 在密度泛函理论 (DFT) 数据上训练了深度学习原子间势 (DLP)，然后将其与非平衡分子动力学 (NEMD) 模拟配对，以研究横向 MoSe$_2$/MoS$_2$ 异质结构中的界面热导 (ITC)，同时考虑扶手椅和锯齿形界面方向。 我们训练的势与 DFT 能量、力和声子色散关系密切匹配，这证实了其热传输模拟的可靠性。检查从 10 到 40 nm 的电池长度并外推到无限长度，扶手椅界面显示出比之字形界面 (387 MW/m$^2$K) 更高的 ITC (473 MW/m$^2$K)，并且扶手椅界面在考虑的每个长度上都保持较高。随着温度升高，两者都会进一步增加。在 300 K 时，状态的振动密度在扶手椅界面处显示出比锯齿形界面处更大的声子谱重叠。 总之，这些结果为研究横向 TMD 异质结构中的热传输提供了坚实的机器学习框架，并将界面方向确定为控制这些结处散热的有效手段。
**讨论重点：** 为了解决这个问题，我们使用 DeePMD-kit 在密度泛函理论 (DFT) 数据上训练了深度学习原子间势 (DLP)，然后将其与非平衡分子动力学 (NEMD) 模拟配对，以研究横向 MoSe$_2$/MoS$_2$ 异质结构中的界面热导 (ITC)，同时考虑扶手椅和锯齿形界面方向。总之，这些结果为研究横向 TMD 异质结构中的热传输提供了坚实的机器学习框架，并将界面方向确定为控制这些结处散热的有效手段。 结合关键词看，阅读时应重点关注深度势分子动力学、DeepMD、DeePMD-kit相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 3. Scaling charge-aware machine learning molecular dynamics through memory-bounded GPU streaming

- Source: arXiv
- Date: 2026-11-27T16:03:06Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci
- Authors: Xiaoyun Yu, Yicheng Chen, Peichen Zhong
- Link: https://arxiv.org/abs/2611.37665v1
- Score: 13.0
- Match: 标题匹配 machine learning molecular dynamics; 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 电荷感知机器学习原子间势 (MLIP) 捕获长程静电和电响应，但在全局静电求解中保留神经激活会创建限制模拟规模的激活记忆墙。在这里，我们介绍 ERStream，一种用于学习电荷等变 MLIP 的 GPU 引擎，应用于一层和两层 MACE-ER 和 DPA4C-ER。 ERStream 在全局求解之前丢弃前向激活，然后在每个图块中重新具体化它们，将神经记忆限制在一个图块内，而不改变训练后的电位。 每一步都会评估远程力和玻恩有效电荷响应，单层 MACE-ER 在一台 NVIDIA B200 上可容纳 3 亿个水原子，在一台 RTX~5090 上可容纳 8100 万个水原子，而 8 个 GPU 对 210 万个原子溶剂化蛋白质实现了 7.8 倍的加速。这些模型仅接受能量和力的训练，可重现 SrTiO$_3$ 声子分裂和水团簇红外光谱。 ERStream 还运行显式溶剂蛋白质动力学、一千万个原子的孤立水滴和固液润湿。 去除这种激活记忆墙可以使集体静电、界面和场驱动现象的设备规模模拟达到常规原子建模的范围。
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
**讨论重点：** 专门的机器学习原子间势（sMLIP）在描述二维（2D）材料同素异形体方面表现不佳，表明该领域的可转移性有限。原子间势的比较通常侧重于根据密度泛函理论 (DFT) 计算得出的数据集计算平均绝对误差 (MAE)，而不是评估预测的物理正确性或它们是否满足诺依曼原理。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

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

**中文摘要：** 许多金属（例如铝和钛）会自发形成氧化膜，该氧化膜可能是钝化的。我们报告了使用通用神经网络势 (NNP) 通过分子动力学 (MD) 对三种主要轻结构金属 Al、Mg 和 Ti 上氧化膜形成的直接计算观察。在 MD 模拟过程中提供 O2 分子以补充金属消耗的 O2。在氧气压力为 102-103 atm 的情况下，Al 和 Ti 在模拟的几皮秒内形成了 1-2 nm 厚的薄膜。 所有金属氧化物的薄膜厚度继续与模拟时间的对数成比例增加，与卡布雷拉-莫特理论一致。 Al和Ti氧化物在表面生长，而Mg氧化物生长到Mg金属中。 Al、Mg和Ti在氧化物中分别配位约4.4、4.3和5.2倍。
**讨论重点：** 许多金属（例如铝和钛）会自发形成氧化膜，该氧化膜可能是钝化的。我们报告了使用通用神经网络势 (NNP) 通过分子动力学 (MD) 对三种主要轻结构金属 Al、Mg 和 Ti 上氧化膜形成的直接计算观察。 结合关键词看，阅读时应重点关注神经网络势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 7. OMNI-P3x universal neural network potential for large-scale computational photochemistry workflows

- Source: arXiv
- Date: 2026-11-24T07:47:42Z
- Venue: physics.chem-ph, physics.comp-ph
- Authors: Mikołaj Martyka, Joanna Jankowska, Pavlo O. Dral
- Link: https://arxiv.org/abs/2611.32133v1
- Score: 8.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** Computational photochemistry supports the design and understanding of new materials. However, the high cost of excited-state quantum-mechanical (QM) calculations makes screening large molecular libraries prohibitively expensive.为了解决这一限制，我们引入了 OMNI-P3x，这是一种通用机器学习原子间势 (MLIP)，用于中性和带电有机分子的单线态基态和激发态模拟。它经过基态和激发态构象的训练，可以执行完整的计算光化学工作流程，精度接近 TD-DFT。 我们通过筛选 234,375 个 flavylium 衍生物的组合库来证明其实际适用性，其中预训练模型执行基态几何优化并预测吸收特性，而无需额外的 QM 计算。经过微调，我们进一步筛选了 162,960 种呫吨基染料，确定了红色、近红外和短波长红外发射的新候选染料。此外，在没有参考原子电荷的情况下学习的状态依赖神经电荷提供了激发时分子内电荷重新分布的可解释图片。
**讨论重点：** Computational photochemistry supports the design and understanding of new materials.我们通过筛选 234,375 个 flavylium 衍生物的组合库来证明其实际适用性，其中预训练模型执行基态几何优化并预测吸收特性，而无需额外的 QM 计算。 结合关键词看，阅读时应重点关注神经网络势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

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
- Score: 4.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 准确预测热力学溶解度对于药物发现至关重要，它会影响口服生物利用度并推动配方化学决策。内在溶解度的第一性原理计算提供了对现有的直接数据驱动预测器实现卓越泛化的潜力，这些预测器在训练分布之外通常会遭受显着的性能下降。 虽然自由能扰动计算提供了一个严格的框架来估计这些量，但它们的准确性通常受到所使用的经验力场的质量的限制。在这项工作中，我们提出了一个由机器学习原子间势 MACE 系列驱动的计算工作流程，用于计算中性类药物分子的溶解度。 我们引入了 $λ$-MACE，这是一种针对凝聚相自由能计算进行优化的潜在方法，它能够以实验精度对 FreeSolv 数据库中的 70 种化合物的评估集进行水合自由能计算，这些化合物是根据与药物化学的相关性而选择的。我们进一步将这些水合自由能计算与升华自由能计算结合起来，在已知的实验晶体结构的情况下，预测另外一组 10 种化合物的晶体溶解度。 我们的每个计算分支都实现了最先进的性能，水合分支具有实验精度，升华分支的精度可与行业标准 DFT 相媲美。然而，结合两条腿后的总体误差导致精度为 1.53 个对数单位。这明显高于实验精度（0.17-0.6 对数单位）。缩小这一差距将需要每条腿的精度大大提高，约为化学精度的一半（0.5 kcal/mol），而晶体热力学是剩下的最困难的挑战。
**讨论重点：** 在这项工作中，我们提出了一个由机器学习原子间势 MACE 系列驱动的计算工作流程，用于计算中性类药物分子的溶解度。虽然自由能扰动计算提供了一个严格的框架来估计这些量，但它们的准确性通常受到所使用的经验力场的质量的限制。 结合关键词看，阅读时应重点关注机器学习原子间势相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

## 凝聚态物理强关联体系和多铁性质

### 1. Weak ferromagnetism in altermagnets with hexagonal structure

- Source: arXiv
- Date: 2026-12-07T10:49:15Z
- Venue: cond-mat.str-el
- Authors: Vladimir P. Mineev
- Link: https://arxiv.org/abs/2612.10818v1
- Score: 31.0
- Match: 标题匹配 ferromagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 摘要匹配 altermagnetic materials

**中文摘要：** 考虑了交变磁材料中出现弱铁磁态的问题。为此，研究了六方化合物FeS、CrSb和MnTe中三种反铁磁态的晶体对称性。它们都具有动量依赖的电子能带分裂，这是交磁态的特殊性质。其中一种在 FeS 中实现的具有弱铁磁磁化强度。该状态相应的贝里曲率甚至是动量的函数，这使得在没有外部磁场的情况下可能产生自发霍尔效应。
**讨论重点：** 考虑了交变磁材料中出现弱铁磁态的问题。为此，研究了六方化合物FeS、CrSb和MnTe中三种反铁磁态的晶体对称性。 结合关键词看，阅读时应重点关注铁磁性、交变磁性、交变磁性材料相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Structural Control of Altermagnetic Wave Symmetry in Two-Dimensional Perovskites

- Source: arXiv
- Date: 2026-12-04T18:54:13Z
- Venue: cond-mat.mtrl-sci
- Authors: Ke Ji, Yu Xie, Xiaofan Shen, Junting Zhang, Milorad V. Milošević
- Link: https://arxiv.org/abs/2612.07963v1
- Score: 25.0
- Match: 摘要匹配 altermagnetism; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁学将补偿磁化与动量相关的自旋分裂相结合。我们在这里建立了单层钙钛矿的对称规则——八面体旋转支持 g 波交变磁性，而旋转与倾斜的耦合可以产生 d 波顺序。 \textit{Ab initio} 计算在候选氧化物和氟化物中验证了这一规则，并预测了应变驱动的相变。我们表明，双轴应变在 g 波和 d 波状态之间切换 Ca$_2$MnO$_4$，而较大的拉伸应变有利于条纹反铁磁和铁磁有序。 对于所研究的多层堆叠和磁性配置，我们推导了交变磁分裂持续存在的条件。总之，这些结果将晶格畸变对称性确立为控制二维材料中交变磁自旋分裂的设计原理。
**讨论重点：** 总之，这些结果将晶格畸变对称性确立为控制二维材料中交变磁自旋分裂的设计原理。我们在这里建立了单层钙钛矿的对称规则——八面体旋转支持 g 波交变磁性，而旋转与倾斜的耦合可以产生 d 波顺序。 \textit{Ab initio} 计算在候选氧化物和氟化物中验证了这一规则，并预测了应变驱动的相变。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Néel and Mott transitions in the two-orbital Honeycomb Hubbard Model: role of Hund's coupling and next-nearest-neighbor hopping

- Source: arXiv
- Date: 2026-12-07T13:16:38Z
- Venue: cond-mat.str-el
- Authors: Youssra Anene, Matteo Crispino, Luca de' Medici, Lorenzo Fratino
- Link: https://arxiv.org/abs/2612.11031v1
- Score: 18.0
- Match: 标题匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 我们使用从自旋平均场理论研究了亨德耦合和次近邻跳跃 $t'$ 对蜂窝晶格上半填充双轨道哈伯德模型中竞争莫特和反铁磁相的影响。我们构建了莫特跃迁和尼尔跃迁相对于 $t'$ 的关键相互作用的相图，这是一种打破粒子空穴对称性并在强耦合状态下破坏尼尔序的跳跃。 我们观察到，在 $t'/t=1/3$ 处的 Lifshitz 转变以下，顺磁和反铁磁解对 $t'$ 不敏感，而对于 $t'/t>1/3$，莫特和尼尔转变的关键相互作用都会增加。相反，增加洪德耦合会减少两个转变的关键相互作用，而不改变莫特转变对 $t'$ 的响应。 我们还表明，在没有亨德耦合的情况下，半金属到反铁磁体的转变是一阶的，实现了顺磁半金属和反铁磁绝缘体之间的共存区域；有限洪德耦合使过渡连续，而大的 $t'$ 使其再次一阶。
**讨论重点：** 我们构建了莫特跃迁和尼尔跃迁相对于 $t'$ 的关键相互作用的相图，这是一种打破粒子空穴对称性并在强耦合状态下破坏尼尔序的跳跃。我们使用从自旋平均场理论研究了亨德耦合和次近邻跳跃 $t'$ 对蜂窝晶格上半填充双轨道哈伯德模型中竞争莫特和反铁磁相的影响。 结合关键词看，阅读时应重点关注Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 4. Néel-vector control of Majorana edge modes and transport in altermagnet-superconductor hybrids

- Source: arXiv
- Date: 2026-12-07T13:01:39Z
- Venue: cond-mat.mes-hall, cond-mat.supr-con
- Authors: Dawid Bugajewski, Tomasz Dietl, Jakub Tworzydło
- Link: https://arxiv.org/abs/2612.11006v1
- Score: 18.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体-超导混合体是无需外部磁场即可实现马约拉纳边缘模式的有前景的平台，因为它们将自旋分裂电子​​能带与零净磁化结合在一起。我们研究了尼尔矢量 $\mathbf{N}$ 的方向如何影响具有各向异性跳跃、Rashba 自旋轨道耦合和邻近感应 s 波超导的二维 d 波交替磁体的拓扑边缘状态。 旋转尼尔矢量可以反转一个零动量马约拉纳边缘模式的手性，并在有限动量下创建一对额外的与粒子空穴相关的零能量交叉。这种边界重建将带中零能量边缘交叉的数量从两个改变为四个，而块体仍然有间隙并且其陈数保持不变。 我们确定了弹道热导和电导中的相应特征，包括一通道和两通道热尺度之间的交叉、强方向性电响应以及作为尼尔矢量方向函数的法布里-珀罗型振荡。这些结果将尼尔矢量确立为交流磁体-超导混合体中马约拉纳边缘模式的控制参数，并提供边界重建的传输特征。
**讨论重点：** 我们研究了尼尔矢量 $\mathbf{N}$ 的方向如何影响具有各向异性跳跃、Rashba 自旋轨道耦合和邻近感应 s 波超导的二维 d 波交替磁体的拓扑边缘状态。旋转尼尔矢量可以反转一个零动量马约拉纳边缘模式的手性，并在有限动量下创建一对额外的与粒子空穴相关的零能量交叉。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Topological defects in altermagnets in three dimensions

- Source: arXiv
- Date: 2026-12-04T22:09:58Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci, math-ph
- Authors: Ishaan U. Patel, Jeffrey C. Y. Teo
- Link: https://arxiv.org/abs/2612.08362v1
- Score: 18.0
- Match: 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 我们对连续向列相交磁体的经典朗道理论中的拓扑缺陷进行了三维分类。非常规磁序保留了空间平移和反转，但打破了旋转和时间反转对称性。它在微扰极限内具有消失的净自旋磁化强度。我们重点关注交流磁体的（自旋 1）三重态、（自旋 2）四极和（自旋 3）八极相，其中序参数最小化电子自旋和动量的耦合。我们提出了所有有序相及其相应的旋转稳定剂子组。 我们对所有空间拓扑缺陷进行了完全分类，其中交变磁序参数的空间调制无法连续消除。这包括磁畴壁、涡旋、单极子，以及周期性通量周期、斯格明子和霍普芬子的拓扑纹理。我们通过分析和数值方法解决了其中一些缺陷和纹理的能量稳定性和有利性。特别是，我们得出了四极和八极交变磁体中自旋流受限涡流的稳定解。 通过允许朗道能量中的特定拓扑项，我们预测了周期性斯格明子和霍普菲子晶格的出现。
**讨论重点：** 我们提出了所有有序相及其相应的旋转稳定剂子组。非常规磁序保留了空间平移和反转，但打破了旋转和时间反转对称性。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 6. Cavity-Induced Enhancement of Singlet Pairing in a One-Dimensional Extended Hubbard Model

- Source: arXiv
- Date: 2026-12-06T01:37:29Z
- Venue: cond-mat.str-el, cond-mat.supr-con, quant-ph
- Authors: Haoyuan Shi, Henry Margasak, Juan José Mendoza-Arenas
- Link: https://arxiv.org/abs/2612.09299v1
- Score: 16.0
- Match: 标题匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 将量子物质嵌入光腔中，可以通过光的量子涨落来操纵相关电子系统中的有序相。然而，电子-光子耦合在多大程度上改变了此类系统中的超导相关性，以及控制这种改变的机制的性质仍然是悬而未决的问题。在这里，我们使用矩阵积态来模拟半填充一维扩展哈伯德模型在其单态超导相中的基态，耦合到单模腔。 我们表明，电子-光子耦合增强了单线态配对相关性，正如电荷卢廷格参数的增加所反映的那样，其增强程度随着耦合和腔频率的增加而增加。除了随腔频率增加的临界耦合之外，卢廷格液体描述不再成立。分析处理揭示了配对相关性增强的机制：空腔引起的电子跳跃重整化，这解释了其对耦合强度和空腔频率的依赖性。 我们的结果为开发控制量子材料电子特性的新策略提供了理论见解。
**讨论重点：** 在这里，我们使用矩阵积态来模拟半填充一维扩展哈伯德模型在其单态超导相中的基态，耦合到单模腔。然而，电子-光子耦合在多大程度上改变了此类系统中的超导相关性，以及控制这种改变的机制的性质仍然是悬而未决的问题。 结合关键词看，阅读时应重点关注Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 7. TensorMC: a Python library for tensor network calculations with Monte Carlo methods

- Source: arXiv
- Date: 2026-12-05T06:46:16Z
- Venue: cond-mat.str-el, physics.comp-ph, quant-ph
- Authors: Yantao Wu
- Link: https://arxiv.org/abs/2612.08627v1
- Score: 15.0
- Match: 标题匹配 tensor network; 最近 3 天发布

**中文摘要：** TensorMC 是一个基于 JAX 的 Python 库，用于强相关晶格模型的基态和时间演化的数值模拟。它使用张量网络状态，特别是投影纠缠对状态，作为波函数 ansatz 来执行变分蒙特卡罗 (VMC) 计算。采样是使用多个马尔可夫链与批处理张量并行完成的，设计为在 GPU 上运行。玻色子、费米子和规范不变 ansätze 共享一个通用的 VMC 驱动程序。 该图书馆附带了一套纸质复制项目，每个项目都根据独立的精确基准进行交叉检查，为人工智能代理提供学习材料和背景。
**讨论重点：** 该图书馆附带了一套纸质复制项目，每个项目都根据独立的精确基准进行交叉检查，为人工智能代理提供学习材料和背景。它使用张量网络状态，特别是投影纠缠对状态，作为波函数 ansatz 来执行变分蒙特卡罗 (VMC) 计算。 结合关键词看，阅读时应重点关注张量网络相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 8. Scaling of Symmetry-Informed Autoregressive Neural Networks for the Low-Temperature Doped Hubbard Model

- Source: arXiv
- Date: 2026-12-04T10:16:36Z
- Venue: cond-mat.str-el, cs.LG, hep-lat
- Authors: Janik Kreit, Dominic Schuh, Lena Funcke
- Link: https://arxiv.org/abs/2612.07215v1
- Score: 15.0
- Match: 标题匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 我们为掺杂哈伯德模型的离散辅助场公式构建了一个自回归神经网络，该模型利用了基础作用的对称性。我们第一次使用生成模型，在具有 $24\,000$ 时空位点的晶格上计算高达 $β=100$ 的逆温度下的电荷。 尽管对称性将训练步骤数从 $\mathcal{O}(N_x^{3.95(12)})$ 提高到 $\mathcal{O}(N_x^{1.73(4)})$，但有效样本量在低温下随着网络参数的数量而饱和，我们认为这是大规模模拟的主要障碍。
**讨论重点：** 我们为掺杂哈伯德模型的离散辅助场公式构建了一个自回归神经网络，该模型利用了基础作用的对称性。我们第一次使用生成模型，在具有 $24\,000$ 时空位点的晶格上计算高达 $β=100$ 的逆温度下的电荷。 结合关键词看，阅读时应重点关注Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 9. Propagator Backflow: Fermionic Wave Functions from Configuration-Conditioned Imaginary-Time Evolution

- Source: arXiv
- Date: 2026-12-07T15:28:37Z
- Venue: cond-mat.str-el
- Authors: Zhaochen Liu, Lu Zhang
- Link: https://arxiv.org/abs/2612.11302v1
- Score: 14.0
- Match: 摘要匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 我们引入了传播器回流，其中平均场状态在虚时间内传播，交互作用被评估配置的哈特里场所取代。每个振幅都是一个行列式，其轨道取决于构型。使该字段成为所有站点共享的本地环境的学习函数，定义了变分层次结构。 对于 $U/t=8$ 和空穴掺杂 $1/8$ 的哈伯德模型，现场 Hartree 场已经给出了比贾斯特罗回流状态更低的能量，并且学习的局部场在已发布的最低变分能量的 $0.4$ 到 $0.9\%$ 范围内。在 $U/t=6$ 和 8 的半填充状态下，优化的平均场状态接近仅带有马歇尔符号的经典尼尔状态。我们的结果表明，以结构为条件的虚时间传播给出了紧凑且可解释的回流波函数。
**讨论重点：** 我们引入了传播器回流，其中平均场状态在虚时间内传播，交互作用被评估配置的哈特里场所取代。对于 $U/t=8$ 和空穴掺杂 $1/8$ 的哈伯德模型，现场 Hartree 场已经给出了比贾斯特罗回流状态更低的能量，并且学习的局部场在已发布的最低变分能量的 $0.4$ 到 $0.9\%$ 范围内。 结合关键词看，阅读时应重点关注Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 10. Cavity-mediated nonlocality collapses Dirac cones without symmetry breaking

- Source: arXiv
- Date: 2026-12-07T13:01:25Z
- Venue: cond-mat.mes-hall, quant-ph
- Authors: Jie-Cheng Feng, Ceren B. Dağ, Vasil Rokaj, Hang Liu, Dante M. Kennes, Angel Rubio
- Link: https://arxiv.org/abs/2612.11005v1
- Score: 14.0
- Match: 摘要匹配 quantum many-body; 最近 3 天发布

**中文摘要：** 光子可以介导原子、分子和固态平台之间的相互作用，为控制量子多体系统提供了通用途径。在腔体内，光子场通常近似为均匀的，产生无限范围的相互作用。然而，我们在这里表明，有限的相互作用范围可以是一个独立的控制参数，即使在固定的光-物质耦合强度下，它也可以定性地改变材料特性。 在耦合到线性偏振腔的石墨烯中，非局域相互作用驱动狄拉克锥体的塌缩，将周围的低能态转移到有限能量，同时保留对称性保护的交叉。对于足够长程的相互作用，这会导致准能隙，耗尽零测量节点附近的态密度，并产生光学吸收阈值。在现实的空腔中，塌陷的动量程度取决于空腔和样本大小。 总之，这些发现强调了空间非定域性在理解光与物质相互作用及其对材料特性的影响方面的重要性。
**讨论重点：** 对于足够长程的相互作用，这会导致准能隙，耗尽零测量节点附近的态密度，并产生光学吸收阈值。在腔体内，光子场通常近似为均匀的，产生无限范围的相互作用。 结合关键词看，阅读时应重点关注量子多体相关的样品制备、实验表征条件、关键观测信号，以及这些信号如何支撑物理机制解释。
