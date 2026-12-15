# Latest papers for 程旭丽

Updated: 2026-12-15T18:00:35.930871+00:00
Window: last 14 days

## Notes

- arXiv query failed for 机器学习分子动力学模拟与热力学性质: HTTP Error 429: Unknown Error
- 机器学习分子动力学模拟与热力学性质 kept previous papers because the current query returned 0 results.
- arXiv query failed for 凝聚态物理强关联体系和多铁性质: HTTP Error 429: Unknown Error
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

**中文摘要：** 丙烯酸酯环氧化大豆油 (AESO) 的光聚合是一种柔软的生物基材料中自组织过程的便捷模型：紫外线引发自由基链式反应，不断增长的网络释放热量，分子团的迁移率同时在多个时间尺度上发生变化。我们从两个方面跟踪这个过程。 实验上，在间歇开/关照明方案下，以 500-5000 Hz 的频率记录了含有 3 mol% 光引发剂 DMPA 的 AESO:VDM (1:0.5) 混合物的介电常数的实部和虚部，并使用滑动窗口香农熵和 Grassberger-Procaccia 相关积分对所得时间序列进行了分析。这两项测量都表明，固化开始时的短光脉冲会触发强相关的集体松弛，这种松弛会随着网络的形成而消失，只留下局部重新定向活跃。 我们将这些重新定向描述为定向缺陷，并使用 AESO 片段的五种旋转模式（$α$、$α/β$、$β$、$γ$、$δ$）的松弛二面角扫描，通过 MACE-OFF23 机器学习原子间势来量化其能量。 与密度泛函理论 (DFT) 参考曲线相比，MACE 再现了所有五个曲线的形状 (Pearson $r=0.95$-$0.98$) 和势垒层次 - 从受约束主链旋转的 2.9 eV，通过丙烯酸酯旋转的 0.54-0.81 eV，到甲基的 0.16-0.18 eV 和羟基旋转的 0.06 eV - 而低估势垒高度 3-20%。简单的阿伦尼乌斯估计表明，丙烯酸酯旋转是最接近介电测量频率窗口的模式。
**讨论重点：** 丙烯酸酯环氧化大豆油 (AESO) 的光聚合是一种柔软的生物基材料中自组织过程的便捷模型：紫外线引发自由基链式反应，不断增长的网络释放热量，分子团的迁移率同时在多个时间尺度上发生变化。我们从两个方面跟踪这个过程。 结合关键词看，阅读时应重点关注机器学习原子间势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 9. Efficient Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-11-17T09:14:12Z
- Venue: cond-mat.mtrl-sci, cs.LG
- Authors: Yury Lysogorskiy, Anton Bochkarev, Ralf Drautz
- Link: https://arxiv.org/abs/2611.22444v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 机器学习原子间势 (MLIP) 的精度接近量子力学参考计算，而成本仅为其一小部分。效率是多层投资计划的目的，但高效多层投资计划的策略尚未得到系统的审查。本次审查以效率为指导方针。为了在共同基础上比较 MLIP，我们用完整的基础扩展、原子簇扩展 (ACE) 及其图泛化 (GRACE) 来表示它们。该展开式是规范的，由单粒子函数的乘积构建。 经典的原子间势（例如嵌入原子方法）和许多现代 MLIP（包括等变变压器）可以在此展开中表示。因此，MLIP 架构的许多明显多样性反映了如何处理非线性、层耦合和优化，而不是模型可以表示哪些交互。我们展示了 MLIP 的成本如何在系统规模上以及在张量分解的固定秩下在模型复杂度上变得线性，并且我们讨论了机器学习的作用，它提供了非线性参数化和优化。 由于效率仅在给定精度下才有意义，因此我们还比较了精度和成本。 On the Matbench Discovery leaderboard, models with three to five layers approach the accuracy of deeper models, and one basis, truncated along the Pareto front of error and speed, spans more than two orders of magnitude in cost.最终，训练数据决定了任何 MLIP 的质量。
**讨论重点：** 经典的原子间势（例如嵌入原子方法）和许多现代 MLIP（包括等变变压器）可以在此展开中表示。效率是多层投资计划的目的，但高效多层投资计划的策略尚未得到系统的审查。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 10. Computing hydration free energies and crystalline solubility of drug-like molecules with MACE

- Source: arXiv
- Date: 2026-11-24T20:35:20Z
- Venue: physics.chem-ph
- Authors: J. Harry Moore, Paul Mortenson, Davide Branduardi, Pavel Buslaev, Javier Antorán, Laurence Midgley
- Link: https://arxiv.org/abs/2611.33408v1
- Score: 4.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Accurate prediction of thermodynamic solubility is critical in drug discovery, where it influences oral bioavailability and drives decisions in formulation chemistry. First-principles calculations of intrinsic solubility offer the potential to achieve superior generalization to existing direct, data-driven predictors, which often suffer significant performance degradation outside of their training distribution. Whilst free energy perturbation calculations provide a rigorous framework to estimate these quantities, their accuracy is typically limited by the quality of the empirical force field used. In this work, we present a computational workflow driven by the MACE family of machine learning interatomic potentials to compute the solubility of neutral drug-like molecules. We introduce $λ$-MACE, a potential optimised for condensed-phase free energy calculations, which enables hydration free energy calculations at experimental accuracy on an evaluation set of 70 compounds from the FreeSolv database selected for their relevance to medicinal chemistry. We further combine these hydration free energy calculations with sublimation free energy calculations to predict crystalline solubility given a known experimental crystal structure, on an additional set of 10 compounds. We achieve state-of-the-art performance for each leg of the calculation, with experimental accuracy for the hydration leg, and accuracy competitive with industry-standard DFT for the sublimation leg. However, the overall errors after combining both legs lead to accuracy of 1.53 log units. This is significantly above the experimental accuracy (0.17-0.6 log units). Closing this gap will require substantially tighter accuracy in each leg, on the order of half of chemical accuracy (0.5 kcal/mol)...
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

**中文摘要：** 我们研究了为随机相近似内的超冷原子提出的交变哈伯德模型中的配对。我们发现，在有限参数范围内，对角键自旋三重态 p 波配对比单重态配对占主导地位。这种竞争受费米表面演化控制：随着 α 口袋向 Lifshitz 跃迁收缩，磁响应的主导波矢量在折叠布里渊区向 Г 方向移动，增加了小动量交变磁涨落的相对重要性。接近磁不稳定性时，这些波动有利于三重态配对。 前导三重态通道属于二维 Eu 表示，它支持两种拓扑不同的候选配置： |C_tot| 的手性态= 6 和 DIII 类中具有非平凡 Z_2 不变量的螺旋态，ν_DIII = 1。我们的结果建立了费米表面演化作为控制配对的手段，并指向超冷原子中的拓扑三重态超流性。
**讨论重点：** 我们研究了为随机相近似内的超冷原子提出的交变哈伯德模型中的配对。我们发现，在有限参数范围内，对角键自旋三重态 p 波配对比单重态配对占主导地位。 结合关键词看，阅读时应重点关注Hubbard 模型、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Altermagnetic Superlattice: Imaging Real-Space Spin Signatures

- Source: arXiv
- Date: 2026-12-10T14:22:37Z
- Venue: cond-mat.mes-hall
- Authors: Xing-Yao Guo, Xizhi Fu, Jin-Xin Hu
- Link: https://arxiv.org/abs/2612.16822v1
- Score: 27.0
- Match: 摘要匹配 altermagnetism; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁性的特点是独特的动量相关的自旋分裂，但识别其在二维材料中的真实空间特征仍然具有挑战性。在这封信中，我们表明，通过使交变磁体承受静电超晶格势，可以将动量相关的自旋分裂转换为介观实空间指纹。对于 $d$ 波交流磁体，自旋极化局部态密度在每个超级单元内表现出特征性的 $d$ 波空间图案。 这种介观图案提供了一种通过自旋极化扫描隧道显微镜识别交变磁序的新途径，而无需解析原子级磁性亚晶格。除了这种平衡自旋特征之外，可以通过空间均匀照明在交变磁超晶格中感应局部自旋光电流。根据光偏振，这些自旋光电流形成独特的空间纹理，包括新颖的纳米级涡旋。 因此，我们的结果将人工超晶格建立为实空间识别交变磁序和自旋流纹理光学控制的平台。
**讨论重点：** 交变磁性的特点是独特的动量相关的自旋分裂，但识别其在二维材料中的真实空间特征仍然具有挑战性。在这封信中，我们表明，通过使交变磁体承受静电超晶格势，可以将动量相关的自旋分裂转换为介观实空间指纹。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Altermagnetic Fermi superfluids at the BEC-BCS crossover

- Source: arXiv
- Date: 2026-12-09T10:05:32Z
- Venue: cond-mat.quant-gas, cond-mat.supr-con
- Authors: Xia-Ji Liu, Hui Hu
- Link: https://arxiv.org/abs/2612.14704v1
- Score: 25.0
- Match: 摘要匹配 altermagnetism; 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 我们使用超越平均场的高斯对涨落理论研究了二维 $s$ 波费米超流体的零温度相图，其中 $d$ 波交变磁自旋分裂穿过 BEC-BCS 交叉。我们预测非均匀 Fulde-Ferrell-Larkin-Ovchinnikov (FFLO) 超流体具有非常宽的稳定窗口，该窗口超出了临界交变磁耦合 $λ_{c}$ 并从 BCS 状态延伸到交叉区域。 均匀超流体的不稳定性是由两种不同的机制驱动的：BCS 侧的准粒子间隙闭合和交叉附近戈德斯通模式色散中有限动量旋转极小值的软化。两者均由朗道准则统一，根据该准则，临界超流体速度通过费米子或集体激励在 $λ_{c}$ 处消失。在弱吸引力下，FFLO 阶段终止于第二个临界耦合 $λ_{\mathrm{FFLO}}$，超过该耦合系统将变得正常。 值得注意的是，对于足够强的交磁耦合，会出现重入 FFLO 相，在 BCS 侧封闭一个正常状态的口袋。我们进一步表明，交变磁力极大地重塑了状态方程，在 BCS 体系中影响不大，但在幺正性附近和 BEC 一侧有显着变化，其中复合玻色子的有效质量得到增强。
**讨论重点：** 我们使用超越平均场的高斯对涨落理论研究了二维 $s$ 波费米超流体的零温度相图，其中 $d$ 波交变磁自旋分裂穿过 BEC-BCS 交叉。我们预测非均匀 Fulde-Ferrell-Larkin-Ovchinnikov (FFLO) 超流体具有非常宽的稳定窗口，该窗口超出了临界交变磁耦合 $λ_{c}$ 并从 BCS 状态延伸到交叉区域。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 4. Topological altermagnetism in K$_3$Fe$_2$Se$_4$

- Source: arXiv
- Date: 2026-12-10T05:52:42Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Takahiro Misawa, Kota Ido, Takashi Koretsune
- Link: https://arxiv.org/abs/2612.16170v1
- Score: 23.0
- Match: 标题匹配 altermagnetism; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体是一种共线反铁磁体，其电子能带表现出动量相关的自旋分裂，没有自旋轨道耦合，引起了人们的广泛兴趣，因为尽管净磁化强度为零，但它们仍表现出类似铁磁体的响应。由于它们的定义没有自旋轨道耦合，而拓扑绝缘体通常依赖于它，因此交变磁体似乎与拓扑绝缘态不相容。 在这里，通过从头计算，我们表明块型反铁磁体 K$_3$Fe$_2$Se$_4$ 在其共线极限下同时具有交替磁性和以量化自旋分辨 Zak 相为特征的非平凡能带拓扑。实现这种共存的关键是由块型反铁磁序诱导出现的自旋极化Su-Schrieffer-Heeger链。因此，当链在长 Fe-Fe 键处被切断时，就会出现自旋极化边缘态。我们证实，在实验观察到的倾斜下，自旋分裂和边缘态几乎保持不变。 我们的研究结果将共线块序确定为非平凡带拓扑和交变磁性共存的途径。
**讨论重点：** 交变磁体是一种共线反铁磁体，其电子能带表现出动量相关的自旋分裂，没有自旋轨道耦合，引起了人们的广泛兴趣，因为尽管净磁化强度为零，但它们仍表现出类似铁磁体的响应。由于它们的定义没有自旋轨道耦合，而拓扑绝缘体通常依赖于它，因此交变磁体似乎与拓扑绝缘态不相容。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Magnetocrystalline anisotropy and Néel vector reorientation driven by first-order spin-orbit splitting in p-type altermagnetic $α$-MnTe

- Source: arXiv
- Date: 2026-12-09T14:18:27Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Oleg Rubel, Marine Balanant, Xavier Rocquefelte
- Link: https://arxiv.org/abs/2612.15045v1
- Score: 23.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** $α$-MnTe 是一种具有较小自发反常霍尔电导率的交变磁体，并且已提出空穴掺杂作为增强它的方法。然而，锂掺杂将尼尔矢量从基面转向 $c$ 轴，其中对称性禁止反常霍尔效应。我们证明这种重新定向来自 $A$ 点价带简并顶部的一阶自旋轨道分裂。当尼尔矢量转向$c$轴时，价带边缘上升0.25 eV。 Mn 位点上的 Li 充当受主，将费米能量严格地转移到价带中，每个空穴都会将该方向的能量降低相同的量，足以使尼尔矢量已经达到几 $10^{19}$ cm$^{-3}$。对称性论证表明，通过相同的机制，掺杂绝缘补偿共线磁体（其带边缘是由三阶或更高阶旋转轴保护的轨道双峰）有利于沿着该轴的尼尔矢量，其中反常霍尔效应被禁止。
**讨论重点：** $α$-MnTe 是一种具有较小自发反常霍尔电导率的交变磁体，并且已提出空穴掺杂作为增强它的方法。然而，锂掺杂将尼尔矢量从基面转向 $c$ 轴，其中对称性禁止反常霍尔效应。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 6. Classical algorithms for quantum many-body systems in equilibrium

- Source: arXiv
- Date: 2026-12-09T18:41:27Z
- Venue: quant-ph, cond-mat.str-el
- Authors: Naixu Guo, Bin Cheng, Patrick Rebentrost, Feng Pan
- Link: https://arxiv.org/abs/2612.15446v1
- Score: 19.0
- Match: 摘要匹配 tensor network; 标题匹配 quantum many-body; 最近 3 天发布

**中文摘要：** 从微观相互作用预测量子多体系统的平衡特性是一个基本问题。然而，先前针对一般局部哈密顿量的最佳经典算法需要指数时间来估计基态能量或配分函数。在这里，我们引入一个统一的算法框架，可以解决次指数时间和多项式空间中的问题。我们的方法将它们转换为成对运算符的踪迹，这可以通过线性大小张量网络收缩来计算。 对于具有广泛相互作用强度的系统，我们估计逆多项式相对误差的配分函数，并提供任何固定正温度下吉布斯状态的紧凑近似。在零温度下，我们将基态能量估计在总相互作用强度的任意小的恒定分数内，并提供低能纯态的紧凑描述，这反驳了量子能隙指数时间假说。我们的框架还扩展到广泛的其他物理任务。 这些结果共同重塑了我们对量子多体系统经典可模拟性的理解。
**讨论重点：** 在这里，我们引入一个统一的算法框架，可以解决次指数时间和多项式空间中的问题。然而，先前针对一般局部哈密顿量的最佳经典算法需要指数时间来估计基态能量或配分函数。 结合关键词看，阅读时应重点关注张量网络、量子多体相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 7. Observation of lattice superfluidity in the 3D attractive fermionic Hubbard model

- Source: arXiv
- Date: 2026-12-08T15:58:26Z
- Venue: cond-mat.quant-gas, cond-mat.str-el, cond-mat.supr-con
- Authors: De-Zhi Zhu, Yan-Song Zhu, Yu-Feng Song, Yu-Xuan Wang, Hao-Nan Sun, Si-Yuan Chen
- Link: https://arxiv.org/abs/2612.13419v1
- Score: 18.0
- Match: 标题匹配 Hubbard model; 摘要匹配 high-temperature superconductivity; 最近 3 天发布

**中文摘要：** 有吸引力的费米子哈伯德模型（FHM）为晶格费米子的配对和超流性提供了基本框架。它捕捉了从巴丁-库珀-施里弗 (BCS) 超流性到玻色-爱因斯坦凝聚 (BEC) 的交叉物理学，并提供了对高温超导性的见解。然而，实现和识别这种超流相长期以来一直是该领域的中心目标，需要大型均匀费米子哈伯德系统的超低温以及能够检测超流性的探针。 在这里，我们满足了这些要求，并在三维（3D）有吸引力的哈伯德系统中提供了令人信服的晶格超流性证据，涵盖广泛的相互作用强度以及空穴和粒子掺杂状态。通过精确测量双布朗分数的温度依赖性，我们观察到在弱到中等相互作用强度下出现明显的 V 形下降。这种下降标志着进入略高于超流体转变的临界状态，其中预先形成的费米子对产生短程相位相干性。 随后双电子分数的低温演化——快速上升，在接近最低可达到温度时稍微减慢——反映了系统跨越转变并进入超流体相。随着相互作用强度的增加，V 形倾角逐渐减弱，揭示了 BCS-BEC 交叉。这些观察结果得到了行列式量子蒙特卡罗计算的证实。我们的结果在晶格上建立了费米子超流性，从而能够对强相关超导体进行量子模拟。
**讨论重点：** 在这里，我们满足了这些要求，并在三维（3D）有吸引力的哈伯德系统中提供了令人信服的晶格超流性证据，涵盖广泛的相互作用强度以及空穴和粒子掺杂状态。有吸引力的费米子哈伯德模型（FHM）为晶格费米子的配对和超流性提供了基本框架。 结合关键词看，阅读时应重点关注Hubbard 模型、高温超导相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 8. Symmetry-driven Multipiezo Effect with Five Coexisting Responses in Janus Cr2XYO Altermagnets

- Source: arXiv
- Date: 2026-12-10T10:11:39Z
- Venue: cond-mat.mtrl-sci
- Authors: Kai Cheng, Liuzhen He, Sandong Guo, Yan Su, Xue Jiang, Jijun Zhao
- Link: https://arxiv.org/abs/2612.16484v1
- Score: 16.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 第一原理计算表明，Janus Cr2XYO (X/Y = S、Se、Te) 单层具有热、动态和机械稳定性，并保留尼尔反铁磁序和非相对论性自旋分裂，结合了五种响应，即压电谷、压磁、压电、压电磁光和压电霍尔，所有响应均由单个单轴应变控制。 P4'm'm 磁空间群的 C4zT 对称性使 X 和 Y 谷简并，单轴应变消除了这种对称性，并在 Cr2STeO 中产生高达 272 meV 的谷极化。 通过空穴掺杂，相同的应变使 Cr2SeTeO 中每晶胞的净磁化强度达到 0.02 uB，饱和效率由价带自旋分裂 (767 meV) 决定，而不是仅由谷极化决定。 Janus 形成打破了面外镜和空间反转对称性，在 Cr2STeO 中产生 e31 = 90.26 pC/m 和 d31 = 0.81 pm/V 的固有面外偏振。 最重要的是，对角镜和 C4zT 禁止零应变下的磁光通道和反常霍尔通道；单轴应变将磁组降低到 Pm'm'2 并打开两个通道，极克尔旋转为 44.9-63.6 mdeg，反常霍尔电导率为 151-302 S cm-1。由于所有五个响应都源自相同的对称性破缺，因此它们可以沿着单个应变路径进行编程。
**讨论重点：** 第一原理计算表明，Janus Cr2XYO (X/Y = S、Se、Te) 单层具有热、动态和机械稳定性，并保留尼尔反铁磁序和非相对论性自旋分裂，结合了五种响应，即压电谷、压磁、压电、压电磁光和压电霍尔，所有响应均由单个单轴应变控制。 P4'm'm 磁空间群的 C4zT 对称性使 X 和 Y 谷简并，单轴应变消除了这种对称性，并在 Cr2STeO 中产生高达 272 meV 的谷极化。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 9. Orientation-dependent interfacial ferroelectricity coupled to superconductivity at LaAlO3/KTaO3 interfaces

- Source: arXiv
- Date: 2026-12-10T08:00:14Z
- Venue: cond-mat.supr-con
- Authors: M. D. Dong, M. Qin, J. D. Xu, X. X. Yang, X. B. Cheng, Q. M. Chen
- Link: https://arxiv.org/abs/2612.16301v1
- Score: 16.0
- Match: 标题匹配 ferroelectricity; 最近 3 天发布

**中文摘要：** 铁电性和超导性的共存和耦合可能会产生反演对称性破缺的超导态，而极性光学声子模式的软化可能会增强电子-声子耦合，从而促进超导。在这里，我们报告了 LaAlO3/KTaO3(110) [LAO/KTO(110)] 和 LAO/KTO(111) 界面中电极化的证据，通过二次谐波产生 (SHG)、压响应力显微镜 (PFM) 和扫描透射电子显微镜 (STEM) 揭示。 更重要的是，极化可以通过 PFM 尖端施加的局部电场进行切换，同时伴随着电阻的滞后调制。这些观察结果与 LAO/KTO(110) 和 LAO/KTO(111) 界面处铁电有序的存在一致。相比之下，LAO/KTO(100)仅表现出微弱的SHG信号，并且在相同条件下没有可检测到的偏振切换，这表明其SHG响应可能源自界面反演对称性破缺而不是铁电性。 铁电性的显着取向依赖性反映了界面超导性，这种现象出现在 LAO/KTO(110) 和 LAO/KTO(111) 中，但在 LAO/KTO(100) 中仍未检测到，这表明 KTaO3 界面处的铁电性和超导性之间存在密切联系。
**讨论重点：** 铁电性和超导性的共存和耦合可能会产生反演对称性破缺的超导态，而极性光学声子模式的软化可能会增强电子-声子耦合，从而促进超导。在这里，我们报告了 LaAlO3/KTaO3(110) [LAO/KTO(110)] 和 LAO/KTO(111) 界面中电极化的证据，通过二次谐波产生 (SHG)、压响应力显微镜 (PFM) 和扫描透射电子显微镜 (STEM) 揭示。 结合关键词看，阅读时应重点关注铁电性相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 10. Generalized quantum geometric rectifier with auxiliary fields

- Source: arXiv
- Date: 2026-12-10T08:03:39Z
- Venue: cond-mat.mes-hall
- Authors: Timsy T. Lin, Zhi-Chun Ouyang, Jin-Xin Hu, K. T. Law
- Link: https://arxiv.org/abs/2612.16304v1
- Score: 15.0
- Match: 摘要匹配 altermagnetic; 摘要匹配 altermagnet; 最近 3 天发布

**中文摘要：** 量子几何（QG）因其丰富的物理性质近年来引起了广泛的关注。在本征传输中，它描述了电流如何响应电场和光场。在这项工作中，我们通过定义广义量子几何（G-QG）来扩展传统的 QG 参数空间。这使得能够生成更丰富的物理量集的传输信号。具体来说，我们使用整流来表征不同交变磁阶的指纹。 同时，第一性原理计算表明，适当选择的整流结构也可以揭示晶体对称性。最后，我们讨论了基于 G-QG 的整流在识别磁对称性以及评估对称保护的 Weyl 半金属中自旋和轨道磁化强度贡献方面的效用。这些结果凸显了建立 G-QG 作为能够跨多个系统检测内部特性的整流器设计原则的重要性。
**讨论重点：** 这些结果凸显了建立 G-QG 作为能够跨多个系统检测内部特性的整流器设计原则的重要性。在本征传输中，它描述了电流如何响应电场和光场。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。
