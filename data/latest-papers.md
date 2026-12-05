# Latest papers for 程旭丽

Updated: 2026-12-05T05:47:44.782782+00:00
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
- Score: 18.0
- Match: 标题匹配 machine learning interatomic potential; 最近 3 天发布

**中文摘要：** 预测分子晶体的热力学稳定性需要进行精确的自由能计算，其中能量和熵的贡献均根据从第一性原理导出的非谐性势能面进行估算。 传统上，基于热力学积分的方法被用于自由能估算，但为了在自由能扰动下实现连续状态之间有足够的构型重叠，需要多个中间状态，这使得这些方法计算成本高昂，即使是使用（经过微调的）基础机器学习原子间势的模拟也是如此。 QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 2. Scaling charge-aware machine learning molecular dynamics through memory-bounded GPU streaming

- Source: arXiv
- Date: 2026-11-27T16:03:06Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci
- Authors: Xiaoyun Yu, Yicheng Chen, Peichen Zhong
- Link: https://arxiv.org/abs/2611.37665v1
- Score: 15.0
- Match: 标题匹配 machine learning molecular dynamics; 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 消除这一激活存储墙，使集体静电、界面和场驱动现象的器件级模拟进入了常规原子建模的范畴。
**讨论重点：** 本文介绍ERStream，这是一种用于学习电荷等变MLIP的GPU引擎，适用于单层和双层MACE-ER和DPA4C-ER。ERStream 在全局求解之前丢弃前向激活，然后在求解之后按分块重新物化这些激活，从而将神经记忆限制在一个分块内，而不会改变训练好的势能。 结合关键词看，阅读时应重点关注机器学习分子动力学、机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 3. Orientation-Tunable Interfacial Thermal Conductance in Lateral MoSe2/MoS2 Heterostructures: A Deep Potential Molecular Dynamics Study

- Source: arXiv
- Date: 2026-11-18T14:51:32Z
- Venue: cond-mat.mtrl-sci
- Authors: Shirin Sabokdast, Pedram Mirchi, Ali Rajabpour
- Link: https://arxiv.org/abs/2611.24547v1
- Score: 14.0
- Match: 标题匹配 deep potential molecular dynamics; 摘要匹配 DeepMD; 摘要匹配 DeePMD-kit

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 这些结果共同为研究横向TMD异质结构中的热传输提供了一个稳健的机器学习框架，并确定了界面取向是控制这些结处散热的有效手段。
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注深度势分子动力学、DeepMD、DeePMD-kit相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 4. Are universal machine learning interatomic potentials (uMLIPs) a real alternative to classical interatomic potentials for the allotropes of 2D materials?

- Source: arXiv
- Date: 2026-11-29T10:41:31Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Marcin Maździarz
- Link: https://arxiv.org/abs/2611.39533v1
- Score: 13.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 此外，它们在CPU上的计算成本与经典原子间势能的计算成本相比如何？
**讨论重点：** 专用机器学习原子间势（sMLIP）在描述二维（2D）材料同素异形体方面表现不佳，表明其在该领域的迁移性有限。原子间势的比较通常侧重于计算与密度泛函理论（DFT）计算得出的数据集相比的平均绝对误差（MAE），而不是评估预测的物理正确性或其是否满足诺伊曼原理。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 5. Lattice Thermal Conductivity of MgO and the MgSiO$_3$ Polymorphs Bridgmanite and Post-Perovskite at Lower-Mantle Conditions Using Fine-Tuned MACE Potentials

- Source: arXiv
- Date: 2026-11-24T15:01:28Z
- Venue: cond-mat.mtrl-sci
- Authors: Amrendra Kumar Tiwari, Sandro Jahn
- Link: https://arxiv.org/abs/2611.32761v1
- Score: 9.0
- Match: 标题匹配 MACE potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 在这里，我们用针对MgO、MgSiO3布里奇曼石（Pv）和MgSiO3后钙钛矿（PPv）的特定相精细调谐MACE势能来替代这些评估。这些势能再现了所有三个相的DFT能量、力、应力、压力-体积关系和压缩态声子。对于 0 GPa 下的 MgO，在其他方面相同的输运计算中，将 MACE 力替换为 DFT 力，使 $κ_{\mathrm{latt}}$ 在 300 K 下变化 0.2%，在 2000 K 下变化 1.9%。（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注MACE 势函数相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

### 6. Comparative Molecular Dynamics Study of Initial Oxide Film Growth on Al, Mg, and Ti Using a Universal Neural Network Potential

- Source: arXiv
- Date: 2026-11-24T14:12:12Z
- Venue: cond-mat.mtrl-sci
- Authors: Yoyo Hinuma, Taisuke Hasegawa
- Link: https://arxiv.org/abs/2611.32659v1
- Score: 9.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注神经网络势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 7. OMNI-P3x universal neural network potential for large-scale computational photochemistry workflows

- Source: arXiv
- Date: 2026-11-24T07:47:42Z
- Venue: physics.chem-ph, physics.comp-ph
- Authors: Mikołaj Martyka, Joanna Jankowska, Pavlo O. Dral
- Link: https://arxiv.org/abs/2611.32133v1
- Score: 8.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注神经网络势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 8. Machine learning interatomic potentials and orientational defects in polymers

- Source: arXiv
- Date: 2026-11-18T09:54:37Z
- Venue: cond-mat.mtrl-sci, cond-mat.soft, physics.chem-ph
- Authors: Arnold Kiv, Volodymyr Soloviev, Andrii Tuzhykov, Andrii Bielinskyi, Taras Kavetskyy, Nataliia Hoivanovych
- Link: https://arxiv.org/abs/2611.24148v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Photopolymerization of acrylated epoxidized soybean oil (AESO) is a convenient model of a self-organizing process in a soft, bio-based material: ultraviolet light starts a free-radical chain reaction, the growing network releases heat, and the mobility of molecular groups changes on several time scales at once. We follow this process from two sides. Experimentally, the real and imaginary parts of the dielectric permittivity of an AESO:VDM (1:0.5) mixture with 3 mol% of the photoinitiator DMPA were recorded at 500-5000 Hz under an intermittent on/off illumination protocol, and the resulting time series were analysed with a sliding-window Shannon entropy and the Grassberger-Procaccia correlation integral. Both measures show that short light pulses at the start of curing trigger strongly correlated, collective relaxation, which fades as the network forms, leaving only localized reorientations active. We describe these reorientations as orientational defects and quantify their energetics with the MACE-OFF23 machine learning interatomic potential, using relaxed dihedral scans of five rotational modes ($α$, $α/β$, $β$, $γ$, $δ$) of an AESO fragment. Compared with density functional theory (DFT) reference profiles, MACE reproduces the shape of all five profiles (Pearson $r=0.95$-$0.98$) and the hierarchy of barriers - from 2.9 eV for the constrained main-chain rotation, through 0.54-0.81 eV for the acrylate rotations, to 0.16-0.18 eV for the methyl and 0.06 eV for the hydroxyl rotation - while underestimating the barrier heights by 3-20%. A simple Arrhenius estimate shows that the acrylate rotations are the modes closest to the frequency window of the dielectric measurement.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注机器学习原子间势相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 9. Efficient Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-11-17T09:14:12Z
- Venue: cond-mat.mtrl-sci, cs.LG
- Authors: Yury Lysogorskiy, Anton Bochkarev, Ralf Drautz
- Link: https://arxiv.org/abs/2611.22444v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 10. Computing hydration free energies and crystalline solubility of drug-like molecules with MACE

- Source: arXiv
- Date: 2026-11-24T20:35:20Z
- Venue: physics.chem-ph
- Authors: J. Harry Moore, Paul Mortenson, Davide Branduardi, Pavel Buslaev, Javier Antorán, Laurence Midgley
- Link: https://arxiv.org/abs/2611.33408v1
- Score: 5.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Accurate prediction of thermodynamic solubility is critical in drug discovery, where it influences oral bioavailability and drives decisions in formulation chemistry. First-principles calculations of intrinsic solubility offer the potential to achieve superior generalization to existing direct, data-driven predictors, which often suffer significant performance degradation outside of their training distribution. Whilst free energy perturbation calculations provide a rigorous framework to estimate these quantities, their accuracy is typically limited by the quality of the empirical force field used. In this work, we present a computational workflow driven by the MACE family of machine learning interatomic potentials to compute the solubility of neutral drug-like molecules. We introduce $λ$-MACE, a potential optimised for condensed-phase free energy calculations, which enables hydration free energy calculations at experimental accuracy on an evaluation set of 70 compounds from the FreeSolv database selected for their relevance to medicinal chemistry. We further combine these hydration free energy calculations with sublimation free energy calculations to predict crystalline solubility given a known experimental crystal structure, on an additional set of 10 compounds. We achieve state-of-the-art performance for each leg of the calculation, with experimental accuracy for the hydration leg, and accuracy competitive with industry-standard DFT for the sublimation leg. However, the overall errors after combining both legs lead to accuracy of 1.53 log units. This is significantly above the experimental accuracy (0.17-0.6 log units). Closing this gap will require substantially tighter accuracy in each leg, on the order of half of chemical accuracy (0.5 kcal/mol)...
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注机器学习原子间势相关的自由能路径、相稳定性、热力学量的不确定性，以及势函数误差如何传递到宏观性质。

## 凝聚态物理强关联体系和多铁性质

### 1. From symmetry-preserving spin fluctuations to altermagnetism-breaking magnetic order

- Source: arXiv
- Date: 2026-12-01T10:10:46Z
- Venue: cond-mat.str-el
- Authors: Evgeny A. Stepanov
- Link: https://arxiv.org/abs/2612.01456v1
- Score: 29.0
- Match: 摘要匹配 Hubbard model; 标题匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Altermagnetism is a collinear magnetic state characterized by momentum-dependent spin splitting in the electronic spectral function, protected by a specific spin-group symmetry. Since Coulomb interactions preserve this symmetry, electronic correlations are generally expected to renormalize altermagnetic states rather than destroy them. Here, we demonstrate that nonlocal correlations can nevertheless destabilize altermagnetic order. In the minimal two-orbital Hubbard model proposed to realize interaction-driven altermagnetism, we find strong incommensurate magnetic fluctuations with orbital-dependent wave vectors along orthogonal crystallographic directions. These fluctuations strongly reshape the spectral function while preserving altermagnetic symmetry in the paramagnetic phase. Upon cooling, the fluctuations drive a spin-density-wave instability, accompanied by a reversal of the local interorbital spin correlations from weakly antiferromagnetic to strongly ferromagnetic. The resulting parallel spin alignment between the orbitals is incompatible with the interorbital spin compensation underlying altermagnetism. Remarkably, this mechanism is realized even in the absence of Hund's exchange, which conventionally favors parallel spins between orbitals, demonstrating that nonlocal correlations alone can favor competing magnetic order destabilizing altermagnetism.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Hubbard 模型、交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Optopiezo-anomalous Hall effect: Diagnosing altermagnets

- Source: arXiv
- Date: 2026-12-01T18:51:16Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Mohsen Yarmohammadi, James K. Freericks, Jairo Sinova
- Link: https://arxiv.org/abs/2612.02414v1
- Score: 22.0
- Match: 摘要匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Differentiable Variational Projector Quantum Monte Carlo: Accurate Simulation of the Hubbard Model

- Source: arXiv
- Date: 2026-12-02T15:22:30Z
- Venue: cond-mat.str-el
- Authors: Shao-Hang Shi, Cong Zhang, Xiaodong Wang, Shi-Xin Zhang, Zi-Xiang Li
- Link: https://arxiv.org/abs/2612.03996v1
- Score: 20.0
- Match: 摘要匹配 strongly correlated systems; 标题匹配 Hubbard model; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注强关联体系、Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 4. Chiral polar d-wave altermagnets with magnetochiral spin splitting in two-dimensional hybrid metal halides

- Source: arXiv
- Date: 2026-12-01T11:21:00Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Palanichamy Gayathri, Biplab Sanyal, Jonas Fransson
- Link: https://arxiv.org/abs/2612.01564v1
- Score: 19.0
- Match: 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 5. Origin of magnetoelectricity in a multiferroic oxide with spin liquid-like correlations

- Source: arXiv
- Date: 2026-12-01T10:20:54Z
- Venue: cond-mat.mtrl-sci
- Authors: David W. Tam, Ermanno Botti, Flaviano José dos Santos, Christof Niedermayer, David Voneshen, Alexandra A. Turrini
- Link: https://arxiv.org/abs/2612.01477v1
- Score: 19.0
- Match: 标题匹配 multiferroic; 摘要匹配 ferroelectricity; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注多铁性、铁电性相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 6. Spin-orbit-induced magnetism and crystal-symmetry design of anomalous Hall effect in altermagnets

- Source: arXiv
- Date: 2026-12-02T16:07:07Z
- Venue: cond-mat.mtrl-sci
- Authors: Jiahao Shentu, Jianting Dong, Yizhuo Song, Qing Zhang, Chen Wang, Jia Zhang
- Link: https://arxiv.org/abs/2612.04072v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：The anomalous Hall effect(AHE) serves as a versatile electrical probe of magnetic order parameters in magnets, governed by the interplay between spin-orbit coupling (SOC) and magnetic order. In altermagnets, a finite magnetic moment and anomalous Hall conductivity(AHC) are in principle symmetry-allowed. However, unlike ferromagnets, the AHE in altermagnets depends on two magnetic order parameters: the Neel vector and the SOC-induced net magnetic moment. Moreover, the AHC is symmetry-forced to vanish in the magnetic ground state of most experimentally discovered altermagnets, which has hindered deployment of the AHE as an efficient electrical probe of antiferromagnetic order. In this work, we first examine the type of SOC induced net magnetic moment and then develop a unified theoretical framework for the AHC in altermagnets and identify leading-order contributions for 10 spin Laue groups based on group representation and spin-group theory. We benchmark this framework on the g-wave altermagnet CrSb, whose bulk ground state hosts a vanishing AHC whereas thin films can exhibit a substantial AHC. Remarkably, CrSb (1-100) thin films with nonrelativistic spin-degenerate bands display an intrinsic AHC reaching hundreds of S/cm at the Fermi level, with the dependence of AHC on antiferromagnetic order parameters verified by first-principles calculations. Our work elucidates the symmetry principles and crystal-symmetry engineering of the AHE in altermagnets, laying the foundation for next-generation antiferromagnetic spintronic devices.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 7. QSCI-Seeded DMRG: Initializing Density Matrix Renormalization Group Calculations with Quantum-Selected Configuration Interaction Wave Functions

- Source: arXiv
- Date: 2026-12-02T13:16:18Z
- Venue: physics.chem-ph, cond-mat.str-el, quant-ph
- Authors: Yuya O. Nakagawa, Soichiro Nishio, Wataru Mizukami
- Link: https://arxiv.org/abs/2612.03802v1
- Score: 17.0
- Match: 标题匹配 density matrix renormalization group; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注密度矩阵重整化群相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 8. Possible unconventional superconductivity originating from hidden ladders in Sr$_3M_2$O$_5$Cl$_2$ ($M=$V, Nb)

- Source: arXiv
- Date: 2026-12-02T08:07:37Z
- Venue: cond-mat.supr-con
- Authors: Daiki Kudo, Masayuki Ochi, Kazuhiko Kuroki
- Link: https://arxiv.org/abs/2612.03363v1
- Score: 17.0
- Match: 标题匹配 unconventional superconductivity; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：We propose bilayer oxychlorides Sr$_3M_2$O$_5$Cl$_2$ ($M=$V, Nb) as candidates for materials where $d_{xz}/d_{yz}$ bands form two-leg-ladder-like electronic structures, favorable for interlayer pairing superconductivity. Previously, we identified such an electronic structure in Sr$_3$Mo$_2$O$_7$ as ``hidden ladders'', but superconductivity has yet to be observed in this material. In the present oxychlorides, the strong one-dimensionality of the $d_{xz}/d_{yz}$ bands in Sr$_3$Mo$_2$O$_7$, which we speculate might favor density waves over superconductivity, is reduced by hybridization between different $d$ orbitals due to the enhanced asymmetry between inner and outer apical anions. Despite the reduced one-dimensionality, our analysis shows that the hidden ladder mechanism still works, and these oxychlorides exhibit a strong tendency towards superconductivity. The deformation of the crystal structure also results in a reduction of the nearest neighbor distance between transition metal atoms in adjacent layers, which is found to enhance $t_{\rm rung}/t_{\rm leg}$ of the $d_{xz}/d_{yz}$ orbitals in Sr$_3$V$_2$O$_5$Cl$_2$, an effect also favorable for superconductivity.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注非常规超导相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 9. Octupolar magneto-optics of altermagnets: Spin conservation, spin-orbit coupling, and surfaces

- Source: arXiv
- Date: 2026-12-02T06:34:17Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Shun Zhou, Fangwei Han, Qi Zhang, Shen V. Chong
- Link: https://arxiv.org/abs/2612.03259v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：The spin-splitter conductivity $Δσ$, the difference between the conductivities of the two spin channels, is the transport property that makes altermagnets attractive for spintronics, yet magneto-optics at zero photon wave vector does not see it. We develop the first-principles theory of the octupolar magneto-optical response of altermagnets, the time-odd antisymmetric conductivity at second order in the wave vector $\mathbf{q}$ of light, and apply it to CrSb, RuO$_2$, and KV$_2$Se$_2$O. Without spin-orbit coupling (SOC), the continuity equation of each spin fixes this response through $Δσ$, exactly for a relaxation that conserves the particle number of each spin. A constant broadening, which lets each spin density decay at a rate $1/τ$, only replaces the prefactor $1/ω$ of this relation by $1/(ω+i/τ)$, for interband and intraband transitions alike. SOC adds orbital currents generated by the spin-conserving part $λL_zS_z$ of the atomic coupling $λ\mathbf{L}\cdot\mathbf{S}$, which grow in proportion to $λ$ in the visible and overtake the spin part at 1.7 eV in RuO$_2$ and 2.2 eV in KV$_2$Se$_2$O; in the $g$-wave CrSb, where $Δσ$ vanishes, the whole response comes from SOC. At surfaces the same continuity equation removes the low-order SOC-free surface terms on faces normal to the Néel vector that receive no spin, whereas $\mathbf{q}$-independent Hall sheets dominate transmission through films. Among ten surfaces only KV$_2$Se$_2$O(001) meets all conditions for a clean readout. There the oblique-incidence Kerr angles near 0.8 eV, 0.8-1.8 $μ$rad, give the complex $Δσ_{xx}$ through closed-form factors fixed by the diagonal dielectric functions. Because $Δσ_{xx}$ is intraband at these energies, they also yield the dc spin-splitter ratio.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 10. Measuring the spin-splitter conductivity of altermagnets with light

- Source: arXiv
- Date: 2026-12-02T06:26:17Z
- Venue: cond-mat.mtrl-sci
- Authors: Shun Zhou, Fangwei Han, Qi Zhang, Shen V. Chong
- Link: https://arxiv.org/abs/2612.03247v1
- Score: 17.0
- Match: 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。
