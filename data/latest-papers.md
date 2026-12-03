# Latest papers for 程旭丽

Updated: 2026-12-03T23:23:38.895175+00:00
Window: last 14 days

## 机器学习分子动力学模拟与热力学性质

### 1. Scaling charge-aware machine learning molecular dynamics through memory-bounded GPU streaming

- Source: arXiv
- Date: 2026-11-27T16:03:06Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci
- Authors: Xiaoyun Yu, Yicheng Chen, Peichen Zhong
- Link: https://arxiv.org/abs/2611.37665v1
- Score: 15.0
- Match: 标题匹配 machine learning molecular dynamics; 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 电荷感知机器学习原子间势 (MLIP) 捕获长程静电和电响应，但在全局静电求解中保留神经激活会创建限制模拟规模的激活记忆墙。在这里，我们介绍 ERStream，一种用于学习电荷等变 MLIP 的 GPU 引擎，应用于一层和两层 MACE-ER 和 DPA4C-ER。 ERStream 在全局求解之前丢弃前向激活，然后在每个图块中重新具体化它们，将神经记忆限制在一个图块内，而不改变训练后的电位。 每一步都会评估远程力和玻恩有效电荷响应，单层 MACE-ER 在一台 NVIDIA B200 上可容纳 3 亿个水原子，在一台 RTX~5090 上可容纳 8100 万个水原子，而 8 个 GPU 对 210 万个原子溶剂化蛋白质实现了 7.8 倍的加速。这些模型仅接受能量和力的训练，可重现 SrTiO$_3$ 声子分裂和水团簇红外光谱。 ERStream 还运行显式溶剂蛋白质动力学、一千万个原子的孤立水滴和固液润湿。 去除这种激活记忆墙可以使集体静电、界面和场驱动现象的设备规模模拟达到常规原子建模的范围。
**讨论重点：** 在这里，我们介绍 ERStream，一种用于学习电荷等变 MLIP 的 GPU 引擎，应用于一层和两层 MACE-ER 和 DPA4C-ER。 ERStream 在全局求解之前丢弃前向激活，然后在每个图块中重新具体化它们，将神经记忆限制在一个图块内，而不改变训练后的电位。 结合关键词看，阅读时应重点关注机器学习分子动力学、机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 2. Are universal machine learning interatomic potentials (uMLIPs) a real alternative to classical interatomic potentials for the allotropes of 2D materials?

- Source: arXiv
- Date: 2026-11-29T10:41:31Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Marcin Maździarz
- Link: https://arxiv.org/abs/2611.39533v1
- Score: 14.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 专门的机器学习原子间势（sMLIP）在描述二维（2D）材料同素异形体方面表现不佳，表明该领域的可转移性有限。原子间势的比较通常侧重于根据密度泛函理论 (DFT) 计算得出的数据集计算平均绝对误差 (MAE)，而不是评估预测的物理正确性或它们是否满足诺依曼原理。通用机器学习原子间势（uMLIP）在这种情况下会表现得更好吗？ 此外，它们在 CPU 上的计算成本与经典原子间势的计算成本相比如何？
**讨论重点：** 专门的机器学习原子间势（sMLIP）在描述二维（2D）材料同素异形体方面表现不佳，表明该领域的可转移性有限。原子间势的比较通常侧重于根据密度泛函理论 (DFT) 计算得出的数据集计算平均绝对误差 (MAE)，而不是评估预测的物理正确性或它们是否满足诺依曼原理。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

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

### 4. Lattice Thermal Conductivity of MgO and the MgSiO$_3$ Polymorphs Bridgmanite and Post-Perovskite at Lower-Mantle Conditions Using Fine-Tuned MACE Potentials

- Source: arXiv
- Date: 2026-11-24T15:01:28Z
- Venue: cond-mat.mtrl-sci
- Authors: Amrendra Kumar Tiwari, Sandro Jahn
- Link: https://arxiv.org/abs/2611.32761v1
- Score: 9.0
- Match: 标题匹配 MACE potential; 近两周发布

**中文摘要：** 穿过核幔边界 (CMB) 的热流取决于最下地幔矿物的晶格热导率 ($κ_{\mathrm{latt}}$)，但计算出的 MgO CMB 值相差数倍，并且在桥锰矿-后钙钛矿转变范围内热导率的高温估计增加了约 20% 至 50%。线性化声子玻尔兹曼输运方程 (LBTE) 的直接求解需要对每个热力学状态进行数千次密度泛函理论 (DFT) 力评估。 在这里，我们用 MgO、MgSiO3 桥锰矿 (Pv) 和 MgSiO3 后钙钛矿 (PPv) 的特定相、微调的 MACE 电势代替这些评估。势能再现所有三相的 DFT 能量、力、应力、压力-体积关系和压缩态声子。对于 0 GPa 的 MgO，在其他方面相同的输运计算中用 DFT 力替换 MACE 力会使 $κ_{\mathrm{latt}}$ 在 300 K 时改变 0.2%，在 2000 K 时改变 1.9%。 在相同压力和温度下，PPv 的电导率比 Pv 高 44-55%，且具有强各向异性，$κ_{[100]}/κ_{[010]}$ 范围为 1.7 至 2.1。准谐波相界的克拉佩龙斜率为 $(7.4 \pm 0.1)$ MPa/K，并在 116.2 GPa 和 2660 K 处与模型地温相交，其中转变使硅酸盐电导率提高了 47%，达到 8.6 W/(m K)。 基底热边界层中的加热将 CMB 处的 MgO 和 PPv 电导率降低至 37.3 和 6.7 W/(m·K)，其中对于 80 vol% 硅酸盐和 20 vol% MgO 的无铁骨料，Hashin-Shtrikman 界限为 9.5-11.4 W/(m·K)，涵盖了早期热流估计中使用的 10 W/(m·K)。密度-温度参数化为下地幔热模型提供了内在的端元参考。
**讨论重点：** 准谐波相界的克拉佩龙斜率为 $(7.4 \pm 0.1)$ MPa/K，并在 116.2 GPa 和 2660 K 处与模型地温相交，其中转变使硅酸盐电导率提高了 47%，达到 8.6 W/(m K)。线性化声子玻尔兹曼输运方程 (LBTE) 的直接求解需要对每个热力学状态进行数千次密度泛函理论 (DFT) 力评估。 结合关键词看，阅读时应重点关注MACE 势函数相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

### 5. Comparative Molecular Dynamics Study of Initial Oxide Film Growth on Al, Mg, and Ti Using a Universal Neural Network Potential

- Source: arXiv
- Date: 2026-11-24T14:12:12Z
- Venue: cond-mat.mtrl-sci
- Authors: Yoyo Hinuma, Taisuke Hasegawa
- Link: https://arxiv.org/abs/2611.32659v1
- Score: 9.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 许多金属（例如铝和钛）会自发形成氧化膜，该氧化膜可能是钝化的。我们报告了使用通用神经网络势 (NNP) 通过分子动力学 (MD) 对三种主要轻结构金属 Al、Mg 和 Ti 上氧化膜形成的直接计算观察。在 MD 模拟过程中提供 O2 分子以补充金属消耗的 O2。在氧气压力为 102-103 atm 的情况下，Al 和 Ti 在模拟的几皮秒内形成了 1-2 nm 厚的薄膜。 所有金属氧化物的薄膜厚度继续与模拟时间的对数成比例增加，与卡布雷拉-莫特理论一致。 Al和Ti氧化物在表面生长，而Mg氧化物生长到Mg金属中。 Al、Mg和Ti在氧化物中分别配位约4.4、4.3和5.2倍。
**讨论重点：** 许多金属（例如铝和钛）会自发形成氧化膜，该氧化膜可能是钝化的。我们报告了使用通用神经网络势 (NNP) 通过分子动力学 (MD) 对三种主要轻结构金属 Al、Mg 和 Ti 上氧化膜形成的直接计算观察。 结合关键词看，阅读时应重点关注神经网络势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 6. OMNI-P3x universal neural network potential for large-scale computational photochemistry workflows

- Source: arXiv
- Date: 2026-11-24T07:47:42Z
- Venue: physics.chem-ph, physics.comp-ph
- Authors: Mikołaj Martyka, Joanna Jankowska, Pavlo O. Dral
- Link: https://arxiv.org/abs/2611.32133v1
- Score: 9.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 计算光化学支持新材料的设计和理解。然而，激发态量子力学（QM）计算的高昂成本使得筛选大型分子库的成本过高。为了解决这一限制，我们引入了 OMNI-P3x，这是一种通用机器学习原子间势 (MLIP)，用于中性和带电有机分子的单线态基态和激发态模拟。它经过基态和激发态构象的训练，可以执行完整的计算光化学工作流程，精度接近 TD-DFT。 我们通过筛选 234,375 个 flavylium 衍生物的组合库来证明其实际适用性，其中预训练模型执行基态几何优化并预测吸收特性，而无需额外的 QM 计算。经过微调，我们进一步筛选了 162,960 种呫吨基染料，确定了红色、近红外和短波长红外发射的新候选染料。此外，在没有参考原子电荷的情况下学习的状态依赖神经电荷提供了激发时分子内电荷重新分布的可解释图片。
**讨论重点：** 计算光化学支持新材料的设计和理解。我们通过筛选 234,375 个 flavylium 衍生物的组合库来证明其实际适用性，其中预训练模型执行基态几何优化并预测吸收特性，而无需额外的 QM 计算。 结合关键词看，阅读时应重点关注神经网络势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 7. Machine learning interatomic potentials and orientational defects in polymers

- Source: arXiv
- Date: 2026-11-18T09:54:37Z
- Venue: cond-mat.mtrl-sci, cond-mat.soft, physics.chem-ph
- Authors: Arnold Kiv, Volodymyr Soloviev, Andrii Tuzhykov, Andrii Bielinskyi, Taras Kavetskyy, Nataliia Hoivanovych
- Link: https://arxiv.org/abs/2611.24148v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 丙烯酸酯环氧化大豆油 (AESO) 的光聚合是一种柔软的生物基材料中自组织过程的便捷模型：紫外线引发自由基链式反应，不断增长的网络释放热量，分子团的迁移率同时在多个时间尺度上发生变化。我们从两个方面跟踪这个过程。 实验上，在间歇开/关照明方案下，以 500-5000 Hz 的频率记录了含有 3 mol% 光引发剂 DMPA 的 AESO:VDM (1:0.5) 混合物的介电常数的实部和虚部，并使用滑动窗口香农熵和 Grassberger-Procaccia 相关积分对所得时间序列进行了分析。这两项测量都表明，固化开始时的短光脉冲会触发强相关的集体松弛，这种松弛会随着网络的形成而消失，只留下局部重新定向活跃。 我们将这些重新定向描述为定向缺陷，并使用 AESO 片段的五种旋转模式（$α$、$α/β$、$β$、$γ$、$δ$）的松弛二面角扫描，通过 MACE-OFF23 机器学习原子间势来量化其能量。 与密度泛函理论 (DFT) 参考曲线相比，MACE 再现了所有五个曲线的形状 (Pearson $r=0.95$-$0.98$) 和势垒层次 - 从受约束主链旋转的 2.9 eV，通过丙烯酸酯旋转的 0.54-0.81 eV，到甲基的 0.16-0.18 eV 和羟基旋转的 0.06 eV - 而低估势垒高度 3-20%。简单的阿伦尼乌斯估计表明，丙烯酸酯旋转是最接近介电测量频率窗口的模式。
**讨论重点：** 丙烯酸酯环氧化大豆油 (AESO) 的光聚合是一种柔软的生物基材料中自组织过程的便捷模型：紫外线引发自由基链式反应，不断增长的网络释放热量，分子团的迁移率同时在多个时间尺度上发生变化。我们从两个方面跟踪这个过程。 结合关键词看，阅读时应重点关注机器学习原子间势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 8. Efficient Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-11-17T09:14:12Z
- Venue: cond-mat.mtrl-sci, cs.LG
- Authors: Yury Lysogorskiy, Anton Bochkarev, Ralf Drautz
- Link: https://arxiv.org/abs/2611.22444v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 机器学习原子间势 (MLIP) 的精度接近量子力学参考计算，而成本仅为其一小部分。效率是多层投资计划的目的，但高效多层投资计划的策略尚未得到系统的审查。本次审查以效率为指导方针。为了在共同基础上比较 MLIP，我们用完整的基础扩展、原子簇扩展 (ACE) 及其图泛化 (GRACE) 来表示它们。该展开式是规范的，由单粒子函数的乘积构建。 经典的原子间势（例如嵌入原子方法）和许多现代 MLIP（包括等变变压器）可以在此展开中表示。因此，MLIP 架构的许多明显多样性反映了如何处理非线性、层耦合和优化，而不是模型可以表示哪些交互。我们展示了 MLIP 的成本如何在系统规模上以及在张量分解的固定秩下在模型复杂度上变得线性，并且我们讨论了机器学习的作用，它提供了非线性参数化和优化。 由于效率仅在给定精度下才有意义，因此我们还比较了精度和成本。在 Matbench Discovery 排行榜上，三到五层的模型接近更深层次模型的精度，而一个基础（沿着误差和速度的 Pareto 前沿截断）的成本跨越两个数量级以上。最终，训练数据决定了任何 MLIP 的质量。
**讨论重点：** 经典的原子间势（例如嵌入原子方法）和许多现代 MLIP（包括等变变压器）可以在此展开中表示。效率是多层投资计划的目的，但高效多层投资计划的策略尚未得到系统的审查。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 9. Computing hydration free energies and crystalline solubility of drug-like molecules with MACE

- Source: arXiv
- Date: 2026-11-24T20:35:20Z
- Venue: physics.chem-ph
- Authors: J. Harry Moore, Paul Mortenson, Davide Branduardi, Pavel Buslaev, Javier Antorán, Laurence Midgley
- Link: https://arxiv.org/abs/2611.33408v1
- Score: 5.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 准确预测热力学溶解度对于药物发现至关重要，它会影响口服生物利用度并推动配方化学决策。内在溶解度的第一性原理计算提供了对现有的直接数据驱动预测器实现卓越泛化的潜力，这些预测器在训练分布之外通常会遭受显着的性能下降。 虽然自由能扰动计算提供了一个严格的框架来估计这些量，但它们的准确性通常受到所使用的经验力场的质量的限制。在这项工作中，我们提出了一个由机器学习原子间势 MACE 系列驱动的计算工作流程，用于计算中性类药物分子的溶解度。 我们引入了 $λ$-MACE，这是一种针对凝聚相自由能计算进行优化的潜在方法，它能够以实验精度对 FreeSolv 数据库中的 70 种化合物的评估集进行水合自由能计算，这些化合物是根据与药物化学的相关性而选择的。我们进一步将这些水合自由能计算与升华自由能计算结合起来，在已知的实验晶体结构的情况下，预测另外一组 10 种化合物的晶体溶解度。 我们的每个计算分支都实现了最先进的性能，水合分支具有实验精度，升华分支的精度可与行业标准 DFT 相媲美。然而，结合两条腿后的总体误差导致精度为 1.53 个对数单位。这明显高于实验精度（0.17-0.6 对数单位）。缩小这一差距将需要每条腿的精度大大提高，约为化学精度的一半（0.5 kcal/mol），而晶体热力学是剩下的最困难的挑战。
**讨论重点：** 在这项工作中，我们提出了一个由机器学习原子间势 MACE 系列驱动的计算工作流程，用于计算中性类药物分子的溶解度。虽然自由能扰动计算提供了一个严格的框架来估计这些量，但它们的准确性通常受到所使用的经验力场的质量的限制。 结合关键词看，阅读时应重点关注机器学习原子间势相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

### 10. CLFF: Automated Framework for Concurrent Learning Force Fields and Material Property Calculations

- Source: arXiv
- Date: 2026-11-22T03:28:37Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Cao Thang Nguyen, Sung Youb Kim
- Link: https://arxiv.org/abs/2611.29187v1
- Score: 4.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 机器学习原子间势（MLIP）为大规模原子模拟提供了一种有效的范例，具有接近第一原理的准确性。然而，开发和部署这些潜力通常涉及复杂的程序，需要大量的手动工作和领域专业知识。在这项工作中，我们提出了 CLFF，这是一个开源 Python 框架，旨在自动化 MLIP 的并发学习工作流程。 CLFF 将模型训练、MLIP 驱动的采样、基于不确定性的候选选择、量子力学标记和数据集增强集成到统一的工作流程中。 该框架目前支持多种基于图的现代 MLIP 架构，并且与广泛使用的计算化学和材料科学工具兼容。 CLFF 的一个显着特征是它能够跨多个异构远程计算资源异步分配计算任务，使用户能够在单个可控工作流程中聚合分散的硬件基础设施。 除了并发学习之外，CLFF 还提供用于初始数据生成和材料属性计算的自动化工作流程，包括声子色散和势能表面扫描。通过最大限度地减少人工干预并提高再现性，CLFF 为在计算材料研究中开发和部署 MLIP 提供了一个灵活的平台。
**讨论重点：** 在这项工作中，我们提出了 CLFF，这是一个开源 Python 框架，旨在自动化 MLIP 的并发学习工作流程。然而，开发和部署这些潜力通常涉及复杂的程序，需要大量的手动工作和领域专业知识。 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

## 凝聚态物理强关联体系和多铁性质

### 1. From symmetry-preserving spin fluctuations to altermagnetism-breaking magnetic order

- Source: arXiv
- Date: 2026-12-01T10:10:46Z
- Venue: cond-mat.str-el
- Authors: Evgeny A. Stepanov
- Link: https://arxiv.org/abs/2612.01456v1
- Score: 29.0
- Match: 摘要匹配 Hubbard model; 标题匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet

**中文摘要：** 交变磁性是一种共线磁态，其特征是电子谱函数中动量相关的自旋分裂，受到特定自旋群对称性的保护。由于库仑相互作用保持了这种对称性，因此通常预计电子相关性会重新规范化交磁态而不是破坏它们。在这里，我们证明非局部相关性仍然可以破坏交变磁序的稳定。 在为实现相互作用驱动的交变磁力而提出的最小二轨道哈伯德模型中，我们发现沿正交晶体方向具有与轨道相关的波矢量的强烈的不相称磁涨落。这些涨落强烈地重塑了谱函数，同时保留了顺磁相的交变磁对称性。冷却后，波动驱动自旋密度波不稳定性，伴随着局部轨道间自旋相关性从弱反铁磁到强铁磁的逆转。 由此产生的轨道之间的平行自旋排列与交变磁性背后的轨道间自旋补偿不相容。值得注意的是，即使在没有洪德交换的情况下，这种机制也能实现，洪德交换通常有利于轨道之间的平行自旋，这表明非局域相关性本身就可能有利于竞争性磁序，从而破坏交变磁力的稳定。
**讨论重点：** 在为实现相互作用驱动的交变磁力而提出的最小二轨道哈伯德模型中，我们发现沿正交晶体方向具有与轨道相关的波矢量的强烈的不相称磁涨落。由于库仑相互作用保持了这种对称性，因此通常预计电子相关性会重新规范化交磁态而不是破坏它们。 结合关键词看，阅读时应重点关注Hubbard 模型、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Optopiezo-anomalous Hall effect: Diagnosing altermagnets

- Source: arXiv
- Date: 2026-12-01T18:51:16Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Mohsen Yarmohammadi, James K. Freericks, Jairo Sinova
- Link: https://arxiv.org/abs/2612.02414v1
- Score: 22.0
- Match: 摘要匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 除了 ARPES 之外，区分二维 $d$ 波交变磁体和共线反铁磁体仍然是一个挑战：两者的净磁化强度都为零，并且平面外尼尔矢量都没有表现出异常霍尔效应，因此仅靠传输无法将它们分开。我们在这里提出了一种新的光开关、压电读出的交变磁指纹，称为光压电反常霍尔效应（OPAHE）。我们证明，在由频率为 $ω$ 和 $2ω$ 的锁相光泵浦的 Rashba 薄膜中，剪切应变会改变载流样品的霍尔电压。 在连续介质模型中，在 $1/ω$ 的主阶上，双频光在 $d$ 波交变磁体中打开 OPAHE，并在反铁磁体中将其保持为零；在平面 $g$ 和 $i$ 波交变磁体中，单束就足够了。在$d$波交变磁体的精确晶格模型中，从晶轴倾斜的单个线偏振光束就足够了，并且反铁磁响应完全消失；在两个频率下，反铁磁响应是有限的，但比交磁响应小约光子能量与带宽之比。 与贝里曲率偶极子的非线性霍尔信号不同，OPAHE 在电流中呈线性，并锁定于应变和光泵浦。
**讨论重点：** 我们在这里提出了一种新的光开关、压电读出的交变磁指纹，称为光压电反常霍尔效应（OPAHE）。在连续介质模型中，在 $1/ω$ 的主阶上，双频光在 $d$ 波交变磁体中打开 OPAHE，并在反铁磁体中将其保持为零；在平面 $g$ 和 $i$ 波交变磁体中，单束就足够了。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Differentiable Variational Projector Quantum Monte Carlo: Accurate Simulation of the Hubbard Model

- Source: arXiv
- Date: 2026-12-02T15:22:30Z
- Venue: cond-mat.str-el
- Authors: Shao-Hang Shi, Cong Zhang, Xiaodong Wang, Shi-Xin Zhang, Zi-Xiang Li
- Link: https://arxiv.org/abs/2612.03996v1
- Score: 20.0
- Match: 摘要匹配 strongly correlated systems; 标题匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 我们引入了变分投影量子蒙特卡罗（VPQMC），这是一种可微分框架，它将 Gutzwiller 投影试验波函数与有限虚时间演化相结合。 VPQMC 不是预先优化静态变分状态，而是通过自动微分直接最小化虚数时间投影能量。该策略加速了虚数时间弛豫，避免了局部最小捕获，并在较短的投影时间内实现了到基态的收敛，从而使费米子符号问题易于处理。 应用于 1/8 掺杂的二维 Hubbard 模型，VPQMC 确认在高达 $16\times16$ 的晶格上 $t'=0$ 处存在稳健的填充条纹，获得的能量与最先进的基准相当或更低。在 $t'/t=-0.2$ 处，我们的大规模模拟揭示了在周期性边界条件下跨宽晶格直至 $32\times32$ 方形几何形状的占主导地位的 2/3 填充条纹顺序，产生了最先进的基态能量。 总之，这些结果为掺杂哈伯德模型中的竞争条纹顺序提供了重要的线索，并将 VPQMC 确立为强相关系统的通用、高精度范例。
**讨论重点：** 我们引入了变分投影量子蒙特卡罗（VPQMC），这是一种可微分框架，它将 Gutzwiller 投影试验波函数与有限虚时间演化相结合。 VPQMC 不是预先优化静态变分状态，而是通过自动微分直接最小化虚数时间投影能量。 结合关键词看，阅读时应重点关注强关联体系、Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 4. Chiral polar d-wave altermagnets with magnetochiral spin splitting in two-dimensional hybrid metal halides

- Source: arXiv
- Date: 2026-12-01T11:21:00Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Palanichamy Gayathri, Biplab Sanyal, Jonas Fransson
- Link: https://arxiv.org/abs/2612.01564v1
- Score: 19.0
- Match: 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交替磁体是具有补偿力矩的共线磁体，其电子能带在动量空间中自旋分裂，而没有自旋轨道耦合（SOC）。利用第一性原理计算，我们预测了一系列二维杂化金属卤化物 S-\cmpd{M}{X}（M = Mn、Fe、Co、Ni、Cu；X = Br、Cl），衍生自手性极性层状钙钛矿 S-\cmpd{Pb}{Br}（空间群 $P2_1$），它们同时具有交变磁性、手性和极性。每层的两个金属离子仅通过 $2_1$ 螺旋轴相关，这使得层内 Néel 阶成为 $d$ 波交变磁体。 在七个共线有序中，它是溴化物和氯化物中 Mn、Fe、Co 和 Ni 的基态，层间耦合可忽略不计，而 Cu 化合物是铁磁性的。自旋分裂是交换起源的，在溴化锰中达到 62meV。 SOC 添加了一个不可逆的能带偏移，其方向由每种金属的尼尔矢量设定。 晶体的旋向性控制着分裂：两种对映体在每个面内波矢量处具有相反的交变磁分裂，并且对于 SOC，在相同的能带上具有相反的面内自旋结构，或者对于垂直于层的 Néel 向量，具有相反的非互易带位移，即磁手性效应。因此，手性杂化金属卤化物是交替磁体，其自旋分裂可以通过对映异构体的选择来选择。
**讨论重点：** 交替磁体是具有补偿力矩的共线磁体，其电子能带在动量空间中自旋分裂，而没有自旋轨道耦合（SOC）。利用第一性原理计算，我们预测了一系列二维杂化金属卤化物 S-\cmpd{M}{X}（M = Mn、Fe、Co、Ni、Cu；X = Br、Cl），衍生自手性极性层状钙钛矿 S-\cmpd{Pb}{Br}（空间群 $P2_1$），它们同时具有交变磁性、手性和极性。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Origin of magnetoelectricity in a multiferroic oxide with spin liquid-like correlations

- Source: arXiv
- Date: 2026-12-01T10:20:54Z
- Venue: cond-mat.mtrl-sci
- Authors: David W. Tam, Ermanno Botti, Flaviano José dos Santos, Christof Niedermayer, David Voneshen, Alexandra A. Turrini
- Link: https://arxiv.org/abs/2612.01477v1
- Score: 19.0
- Match: 标题匹配 multiferroic; 摘要匹配 ferroelectricity; 最近 3 天发布

**中文摘要：** 了解铁电材料的起源和现象对于计算、非易失性存储器、低功耗电子设备和多功能磁电设备等技术应用仍然具有重大意义。 CoCr$_2$O$_4$ 中的铁电性与亚铁磁自旋螺旋有关，其大的不可通约波矢位于经典尖晶石理论预测的稳定区域之外，这表明传统描述中缺少成分。 在这里，我们使用密度泛函理论计算和 Hubbard $U$ 修正来确定 CoCr$_2$O$_4$ 的磁性哈密顿量。我们使用两种互补的第一原理方法来计算磁交换相互作用：磁力定理和总能量差。由此产生的海森堡哈密顿量用于线性自旋波理论中来计算磁振子色散，我们将其与单晶上的非弹性中子散射测量进行比较。 我们发现从线性响应理论获得的 Hubbard $U$ 参数产生的交换相互作用与实验相比被大大低估了。通过凭经验降低 $U$ 参数来实现与测量的交换相互作用的一致性，这导致直接 Cr-Cr 交换和 Co-Cr 超级交换的显着增强。 增强的直接交换产生了低能自旋涨落的液体状流形，以几乎恒定的波矢量幅度 $|Q|$ 沿着整个反铁磁区边界延伸，这是螺旋自旋液体的特征。当该流形的旋转简并度被提升时，基态螺旋序会在低温下出现。我们建立了 CoCr$_2$O$_4$ 磁电行为基础的磁能等级层次结构。
**讨论重点：** 我们发现从线性响应理论获得的 Hubbard $U$ 参数产生的交换相互作用与实验相比被大大低估了。 CoCr$_2$O$_4$ 中的铁电性与亚铁磁自旋螺旋有关，其大的不可通约波矢位于经典尖晶石理论预测的稳定区域之外，这表明传统描述中缺少成分。 结合关键词看，阅读时应重点关注多铁性、铁电性相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 6. Spin-orbit-induced magnetism and crystal-symmetry design of anomalous Hall effect in altermagnets

- Source: arXiv
- Date: 2026-12-02T16:07:07Z
- Venue: cond-mat.mtrl-sci
- Authors: Jiahao Shentu, Jianting Dong, Yizhuo Song, Qing Zhang, Chen Wang, Jia Zhang
- Link: https://arxiv.org/abs/2612.04072v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 反常霍尔效应 (AHE) 是磁体中磁序参数的多功能电探针，由自旋轨道耦合 (SOC) 和磁序之间的相互作用控制。在交流磁体中，有限磁矩和反常霍尔电导率（AHC）原则上是允许对称的。然而，与铁磁体不同，交流磁体中的 AHE 取决于两个磁序参数：尼尔矢量和 SOC 感应净磁矩。 此外，AHC 在大多数实验发现的交变磁体的磁性基态中被迫对称消失，这阻碍了 AHE 作为反铁磁序的有效电探针的部署。在这项工作中，我们首先检查 SOC 感应净磁矩的类型，然后为交流磁体中的 AHC 开发统一的理论框架，并基于群表示和自旋群理论确定 10 个自旋劳厄群的前序贡献。 我们以 g 波交流磁体 CrSb 为基准对这个框架进行基准测试，其体基态具有消失的 AHC，而薄膜可以表现出大量的 AHC。值得注意的是，具有非相对论性自旋简并能带的 CrSb (1-100) 薄膜在费米能级上表现出高达数百 S/cm 的本征 AHC，并且 AHC 对反铁磁序参数的依赖性已通过第一原理计算得到验证。我们的工作阐明了交流磁体中 AHE 的对称原理和晶体对称工程，为下一代反铁磁自旋电子器件奠定了基础。
**讨论重点：** 在这项工作中，我们首先检查 SOC 感应净磁矩的类型，然后为交流磁体中的 AHC 开发统一的理论框架，并基于群表示和自旋群理论确定 10 个自旋劳厄群的前序贡献。在交流磁体中，有限磁矩和反常霍尔电导率（AHC）原则上是允许对称的。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 7. QSCI-Seeded DMRG: Initializing Density Matrix Renormalization Group Calculations with Quantum-Selected Configuration Interaction Wave Functions

- Source: arXiv
- Date: 2026-12-02T13:16:18Z
- Venue: physics.chem-ph, cond-mat.str-el, quant-ph
- Authors: Yuya O. Nakagawa, Soichiro Nishio, Wataru Mizukami
- Link: https://arxiv.org/abs/2612.03802v1
- Score: 17.0
- Match: 标题匹配 density matrix renormalization group; 最近 3 天发布

**中文摘要：** 量子选择构型相互作用（QSCI）是将噪声中等规模量子和早期容错量子计算设备应用于量子化学的一种有前景的方法，但其在近期硬件上的准确性通常受到噪声、有限采样以及缺乏选择有效输入状态的明确指导方针的限制。在这项研究中，我们提出了 QSCI 种子 DMRG，它使用随机矩阵乘积状态和 QSCI 波函数的叠加作为密度矩阵重整化群 (DMRG) 的初始状态，这是一种强大的量子化学经典方法。 我们使用经典选择构型相互作用波函数和带有经典模拟采样的 QSCI 波函数，评估了针对具有 20 至 34 个空间轨道的多环芳烃和过渡金属络合物所提出的方法。我们表明，所提出的方法可以通过避免自旋污染来提高收敛性，这种污染可能会在随机初始状态下发生，并且还可以实现比仅基于轨道占用数的初始状态略低的变分能量。 我们还演示了将 $N$-电子价态二阶微扰理论应用于 QSCI 种子 DMRG 的工作流程。我们的结果提出了一种很有前途的量子经典混合策略，它将近期量子器件与已建立的经典方法（例如 DMRG 和随后的微扰理论）相结合。
**讨论重点：** 在这项研究中，我们提出了 QSCI 种子 DMRG，它使用随机矩阵乘积状态和 QSCI 波函数的叠加作为密度矩阵重整化群 (DMRG) 的初始状态，这是一种强大的量子化学经典方法。量子选择构型相互作用（QSCI）是将噪声中等规模量子和早期容错量子计算设备应用于量子化学的一种有前景的方法，但其在近期硬件上的准确性通常受到噪声、有限采样以及缺乏选择有效输入状态的明确指导方针的限制。 结合关键词看，阅读时应重点关注密度矩阵重整化群相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 8. Possible unconventional superconductivity originating from hidden ladders in Sr$_3M_2$O$_5$Cl$_2$ ($M=$V, Nb)

- Source: arXiv
- Date: 2026-12-02T08:07:37Z
- Venue: cond-mat.supr-con
- Authors: Daiki Kudo, Masayuki Ochi, Kazuhiko Kuroki
- Link: https://arxiv.org/abs/2612.03363v1
- Score: 17.0
- Match: 标题匹配 unconventional superconductivity; 最近 3 天发布

**中文摘要：** 我们建议双层氯氧化物 Sr$_3M_2$O$_5$Cl$_2$ ($M=$V, Nb) 作为 $d_{xz}/d_{yz}$ 带形成双腿梯状电子结构的候选材料，有利于层间配对超导。此前，我们将 Sr$_3$Mo$_2$O$_7$ 中的这种电子结构识别为“隐藏的梯子”，但尚未在这种材料中观察到超导性。 在目前的氯氧化物中，Sr$_3$Mo$_2$O$_7$ 中 $d_{xz}/d_{yz}$ 能带的强一维性（我们推测可能有利于密度波而不是超导性）由于内部和外部顶端阴离子之间增强的不对称性而通过不同 $d$ 轨道之间的杂化而降低。尽管一维性降低，我们的分析表明隐藏的梯子机制仍然有效，并且这些氯氧化物表现出强烈的超导倾向。 晶体结构的变形还导致相邻层中过渡金属原子之间的最近邻距离减小，这被发现增强了Sr$_3$V$_2$O$_5$Cl$_2$中$d_{xz}/d_{yz}$轨道的$t_{\rm rung}/t_{\rmleg}$，这种效应也有利于超导性。
**讨论重点：** 我们建议双层氯氧化物 Sr$_3M_2$O$_5$Cl$_2$ ($M=$V, Nb) 作为 $d_{xz}/d_{yz}$ 带形成双腿梯状电子结构的候选材料，有利于层间配对超导。此前，我们将 Sr$_3$Mo$_2$O$_7$ 中的这种电子结构识别为“隐藏的梯子”，但尚未在这种材料中观察到超导性。 结合关键词看，阅读时应重点关注非常规超导相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 9. Octupolar magneto-optics of altermagnets: Spin conservation, spin-orbit coupling, and surfaces

- Source: arXiv
- Date: 2026-12-02T06:34:17Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Shun Zhou, Fangwei Han, Qi Zhang, Shen V. Chong
- Link: https://arxiv.org/abs/2612.03259v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 自旋分裂器电导率 $Δσ$（两个自旋通道的电导率之间的差异）是使交变磁体对自旋电子学有吸引力的传输特性，但零光子波矢量的磁光学却看不到它。我们发展了交流磁体八极磁光响应的第一原理理论，即光的波矢 $\mathbf{q}$ 中二阶时奇反对称电导率，并将其应用于 CrSb、RuO$_2$ 和 KV$_2$Se$_2$O。 在没有自旋轨道耦合 (SOC) 的情况下，每个自旋的连续性方程通过 $Δσ$ 修复此响应，这正是为了保持每个自旋的粒子数的松弛。对于带间和带内跃迁，恒定展宽使每个自旋密度以 $1/τ$ 速率衰减，仅用 $1/(ω+i/τ)$ 替换此关系的前因子 $1/ω$。 SOC 添加原子耦合 $λ\mathbf{L}\cdot\mathbf{S}$ 的自旋守恒部分 $λL_zS_z$ 产生的轨道电流，其在可见光中与 $λ$ 成比例增长，并在 RuO$_2$ 中的 1.7 eV 和 KV$_2$Se$_2$O 中的 2.2 eV 处超过自旋部分；在 $g$ 波 CrSb 中，$Δσ$ 消失，整个响应来自 SOC。在表面，相同的连续性方程消除了垂直于 Néel 向量且不接收自旋的面上的低阶 SOC-free 表面项，而与 $\mathbf{q}$ 无关的霍尔片主导了薄膜的传输。 在十个表面中，只有 KV$_2$Se$_2$O(001) 满足干净读数的所有条件。斜入射克尔角接近 0.8 eV、0.8-1.8 $μ$rad，通过对角介电函数固定的封闭形式因子给出复数 $Δσ_{xx}$。因为 $Δσ_{xx}$ 在这些能量下是带内的，所以它们也产生直流自旋分束比。
**讨论重点：** 我们发展了交流磁体八极磁光响应的第一原理理论，即光的波矢 $\mathbf{q}$ 中二阶时奇反对称电导率，并将其应用于 CrSb、RuO$_2$ 和 KV$_2$Se$_2$O。在没有自旋轨道耦合 (SOC) 的情况下，每个自旋的连续性方程通过 $Δσ$ 修复此响应，这正是为了保持每个自旋的粒子数的松弛。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 10. Measuring the spin-splitter conductivity of altermagnets with light

- Source: arXiv
- Date: 2026-12-02T06:26:17Z
- Venue: cond-mat.mtrl-sci
- Authors: Shun Zhou, Fangwei Han, Qi Zhang, Shen V. Chong
- Link: https://arxiv.org/abs/2612.03247v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 交变磁体的自旋分裂器电导率，即两个自旋之间的电导率差异，无法解决传统磁光问题。我们证明，在没有自旋轨道耦合的情况下，自旋守恒将八极磁光响应与这种电导率完全联系在一起。 CrSb、RuO$_2$ 和 KV$_2$Se$_2$O 的第一性原理计算表明，自旋轨道激活的轨道电流在可见光中占主导地位，而斜入射时 C 型 KV$_2$Se$_2$O(001) 的克尔角接近 0.8 eV，0.8-1.8 $μ$rad，通过低于 1% 的表面校正测量该电导率。
**讨论重点：** CrSb、RuO$_2$ 和 KV$_2$Se$_2$O 的第一性原理计算表明，自旋轨道激活的轨道电流在可见光中占主导地位，而斜入射时 C 型 KV$_2$Se$_2$O(001) 的克尔角接近 0.8 eV，0.8-1.8 $μ$rad，通过低于 1% 的表面校正测量该电导率。我们证明，在没有自旋轨道耦合的情况下，自旋守恒将八极磁光响应与这种电导率完全联系在一起。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。
