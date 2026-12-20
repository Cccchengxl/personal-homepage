# Latest papers for 程旭丽

Updated: 2026-12-20T03:25:41.019579+00:00
Window: last 14 days

## 机器学习分子动力学模拟与热力学性质

### 1. FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces

- Source: arXiv
- Date: 2026-12-15T06:20:56Z
- Venue: cond-mat.mtrl-sci
- Authors: Taiping Hu, Runze Liu, Li Fu, Chang Han, Siyuan Liu, Tianze Zheng
- Link: https://arxiv.org/abs/2612.23832v1
- Score: 14.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 本文介绍FACTO-ACKS2，这是一个基于电荷密度的框架，将局部等变FACTO模型与我们提出的二阶近似的原子凝聚态核心-价Kohn-Sham DFT（ACKS2）非局部自洽静电模块相结合。该框架针对涂抹的倒空间电荷密度以及总能量和原子力进行端到端训练，无需使用由分区导出的原子电荷标签。 QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 总体而言，通过集成倒空间电荷密度、能量和力监督，FACTO-ACKS2 能够对复杂的电化学界面进行具有预测性的、从头算准确的模拟，同时保持显式的电子保真度。
**讨论重点：** 本文将介绍FACTO-ACKS2，这是一个基于电荷密度的框架，它将局部等变FACTO模型与我们提出的核心价原子凝聚Kohn-Sham DFT二阶近似（ACKS2）非局部自洽静电模块相结合。 电化学反应涉及电荷转移、界面极化和可变离子电荷态，因此需要明确的长程静电相互作用公式，而现有的静电MLIP则依赖于任意的部分电荷划分或不具备自洽电荷平衡的潜在电荷。 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 2. Machine-Learning Interatomic Potentials for Heavy-Element Adsorption: Hg on Graphene as a First Step Toward Superheavy Elements

- Source: arXiv
- Date: 2026-12-15T11:12:07Z
- Venue: cond-mat.mtrl-sci
- Authors: Shiladitya Karmakar, Miroslav Iliaš, Dipayan Sen
- Link: https://arxiv.org/abs/2612.24245v1
- Score: 13.0
- Match: 摘要匹配 DeepMD; 摘要匹配 DeePMD-kit; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 对于弱结合的重元素吸附质，参考数据中脱附坐标的覆盖范围比模型选择更为重要。公开可用的工作流程为开发针对SHE的MLIP提供了经过验证的起点。
**讨论重点：** 作为第一步，我们使用石墨烯上的单个Hg吸附原子作为测试系统，从头开始构建并验证了针对Hg（鎶的较轻的第12族同系物）的MLIP工作流程。因此，对于弱结合的重元素吸附质，参考数据中脱附坐标的覆盖范围比模型选择更为重要。 结合关键词看，阅读时应重点关注DeepMD、DeePMD-kit相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 3. CatHamIP: A Unified Machine Learning Interatomic Potential and Electronic Hamiltonian Model for Heterogeneous Catalysis

- Source: arXiv
- Date: 2026-12-14T03:10:36Z
- Venue: physics.comp-ph, cond-mat.mtrl-sci, physics.chem-ph
- Authors: Taishiro Wakamiya, Atsushi Ishikawa
- Link: https://arxiv.org/abs/2612.21401v1
- Score: 12.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注机器学习原子间势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 4. TurboMACE: Fast and Memory-Efficient Inference for MACE Interatomic Potentials

- Source: arXiv
- Date: 2026-12-10T00:30:28Z
- Venue: cond-mat.mtrl-sci
- Authors: Oskar G. Soulas, Louie Slocombe, George E. H. Smith, David O. Scanlon
- Link: https://arxiv.org/abs/2612.15932v1
- Score: 11.0
- Match: 摘要匹配 MACE potential; 标题匹配 MACE interatomic potential; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Machine-learned interatomic potentials can approach the accuracy of density functional theory at length and time scales beyond standard methods. With suitable training data, they can describe systems ranging from solvated proteins to interfaces and crystalline or disordered solids. However, even with a trained potential, the time and memory needed to evaluate forces at every step limit how far a simulation can reach. Here, we present TurboMACE, an inference engine for trained MACE potentials that allows rapid simulation of systems containing millions of atoms on a single GPU, vastly pushing the boundary of scale. The engine precomputes distance-dependent interactions, generates model-specific code for angular interactions, and reuses memory across successive groups of atoms. Batching and tiling also make better use of the GPU in ASE and i-PI workflows, enabling nuclear quantum simulations at scale. In a 32-bead water simulation, native bead batching delivered 14.5x the throughput of the fastest i-PI setup tested. For a SrTiO3 test system, on one A100 80 GB card and 65.89 GB of pinned host memory, TurboMACE completed three consecutive energy, force, and stress evaluations for 25.74 million atoms, 2.9 times as many atoms as tiled Symmetrix-XL handled under the same criterion. In contrast, mace-torch accelerated with cuEquivariance only reached 61,000 atoms. By using compute resources more efficiently, TurboMACE brings much larger systems within reach. At the same time, faster force calculations let researchers follow atomic motion over longer physical times within the same computing budget.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注MACE 势函数、MACE interatomic potential相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

### 5. Revisiting delta-learning for reliable adaptation of universal interatomic potentials

- Source: arXiv
- Date: 2026-12-15T05:42:01Z
- Venue: cond-mat.mtrl-sci, physics.chem-ph
- Authors: Wenwen Li, Nontawat Charoenphakdee, Yuta Tsuboi, So Takamoto
- Link: https://arxiv.org/abs/2612.23782v1
- Score: 10.0
- Match: 摘要匹配 MACE potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 在这些不同的应用中，δ-学习实现了具有竞争力的准确性。delta学习和基于重放的微调均成功完成了所有测试计算，而其他策略尽管留出预测误差有所改善，但在某些模拟设置中仍表现出不稳定性或收敛困难。对失败路径的分析进一步表明，增量学习可以在适应数据之外保留基准模型在物理上合理的能量响应。 这些结果确立了轻量级增量学习作为一种强大的实用基准，它将预测准确性与模拟可靠性相结合，而无需重放预训练数据。这些结果还表明，除了留出误差外，通过应用级属性和模拟结果来评估自适应势能的重要性。
**讨论重点：** 我们通过涵盖液态水的热力学和输运性质、钨中的缺陷和位错行为以及二氧化硅中的状态方程和相变的基准，将这种方法与五种微调策略进行了比较。在这里，我们重新审视了作为一种简单自适应策略的δ学习，将一个独立、轻量级的矩张量校正添加到冻结的预训练MACE势中。 结合关键词看，阅读时应重点关注MACE 势函数相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 6. High-Dimensional Neural Network Potentials for Silicon/Graphene Interfaces, Graphene, and Bulk Silicon

- Source: arXiv
- Date: 2026-12-11T05:07:16Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Rumana Hasan, Dibakar Datta
- Link: https://arxiv.org/abs/2612.19205v1
- Score: 10.0
- Match: 标题匹配 neural network potential; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Interfaces between dissimilar materials govern the structural, mechanical, and transport properties of many functional devices. Silicon/graphene heterostructures are promising for energy storage, as graphene can provide mechanical confinement and conductive pathways while accommodating structural changes in Si. Their atomistic description is nevertheless challenging: the interfacial region combines disordered Si, graphitic carbon, lattice defects, and heterogeneous Si--C and van der Waals interactions, while density functional theory (DFT), although accurate, is restricted to small systems and short timescales. To address this, we develop three high-dimensional neural network potentials (HDNNPs) based on atom-centered symmetry functions for amorphous Si/graphene interfaces, graphene, and bulk Si, trained on DFT and ab initio molecular dynamics reference data. The datasets comprise 4811, 5346, and 4200 configurations, respectively, sampled between 300 and 1600 K. Sequential five-stage hyperparameter screening reveals system-dependent optimal angular exponents, symmetry-function scaling, cutoff functions and radii, and Kalman-filter parameters. The potentials achieve respective test root-mean-square errors of 0.989, 0.724, and 4.268 meV/atom for energies and 155.0, 66.2, and 128.2 meV $Å^{-1}$ for forces, with small generalization gaps. Validation on independent structures shows that test-level accuracy is retained for configurations whose local environments are represented in the reference data, whereas larger deviations arise for multilayer graphene, double interfaces, and new defect combinations that are absent from the training data. These results provide a foundation for large-scale atomistic simulations at near-DFT accuracy within the reference dom...
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注神经网络势相关的模拟体系、时间尺度、温度条件、动力学稳定性，以及有限温度性质对势函数质量的敏感性。

### 7. Using machine learning to determine the effect of long-range electrostatics on the ferroelectric transition in BaTiO$_3$

- Source: arXiv
- Date: 2026-12-14T08:51:39Z
- Venue: cond-mat.mtrl-sci
- Authors: Mohamed Abdelilah Fadla, Miryam Arredondo, David M. Wilkins, Gareth A. Tribello
- Link: https://arxiv.org/abs/2612.21778v1
- Score: 9.0
- Match: 摘要匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 然而，最关键的是，不明确包含静电相互作用的势能，因此低估了$T_\mathrm{C}$，这是因为与断裂这些链相关的能量被低估了。
**讨论重点：** 这些关联性为 $T_\mathrm{C}$ 的值引入了显著的有限尺寸效应。这些势具有不同的有效相互作用半径，其中一些还包括对静电相互作用的明确描述。 结合关键词看，阅读时应重点关注机器学习原子间势相关的极化翻转、磁电耦合、自旋-晶格耦合以及多铁序参量之间的相互制约。

### 8. Evaluating foundational machine learning interatomic potentials on solid-state surface thermodynamics

- Source: arXiv
- Date: 2026-12-10T22:58:00Z
- Venue: cond-mat.mtrl-sci
- Authors: Kyle Noordhoek, Christopher Akiki, Armand J. Lannerd, Christopher J. Bartel
- Link: https://arxiv.org/abs/2612.17754v1
- Score: 9.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 9. Finite-Temperature Potential Energy Surfaces for Universal Machine Learning Interatomic Potentials

- Source: arXiv
- Date: 2026-12-09T08:48:29Z
- Venue: cond-mat.mtrl-sci, physics.comp-ph
- Authors: Abhishek Ojha, Hafijullah Rajaullah Khan, Shubham Sharma, Michael Wolloch, Ferenc Karsai, Martijn Marsman
- Link: https://arxiv.org/abs/2612.14588v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Universal machine learning interatomic potentials (uMLIPs) are trained on large databases of density functional theory (DFT) calculations, which are dominated by relaxed structures. uMLIPs trained on such data underestimate the forces on atoms away from equilibrium, an effect known as potential softening. Finite-temperature configurations reduce this softening and are obtained either by rattling the atoms at random or by selecting snapshots from millions of molecular dynamics (MD) steps. In this work, we show that MD sampling can be replaced by a single configuration per material, which we generate with the one-shot frozen-phonon method. The atoms of each material are displaced along all phonon modes at once, at a temperature set from its own phonon spectrum. Using this method, we construct the FiTPES dataset and train a MACE model on it from scratch. To illustrate its use in materials discovery, we test the model on unrelaxed structures from the generative model MatterGen and compare it with the MatPES model, a model fine-tuned on MD-sampled configurations. We find that both models are of comparable accuracy for energies, forces and stresses, relax most structures to the DFT minimum and reproduce DFT vibrational frequencies. The FiTPES model reaches this accuracy after training from scratch on a single configuration per material, which enables the fast generation of training data for uMLIPs.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注机器学习原子间势相关的基准数据集、评价指标、误差来源，以及不同模型在精度、效率和可迁移性之间的取舍。

### 10. GPTFF-metal: A machine learning interatomic potential for metals and alloys validated across multiple properties

- Source: arXiv
- Date: 2026-12-08T09:46:58Z
- Venue: cond-mat.mtrl-sci
- Authors: Jiangnan Zheng, Tenglong Lu, Fankai Xie, Qingchen Li, Yifan Huang, Hanwen Kang
- Link: https://arxiv.org/abs/2612.12825v1
- Score: 8.0
- Match: 标题匹配 machine learning interatomic potential; 近两周发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Building on the original GPTFF, we updated its architecture to develop GPTFF-metal, a metal-specific machine learning interatomic potential trained on over 24 million metal and alloy structures from Open Materials 2024 (OMat24). With approximately 1.22 million trainable parameters, it jointly predicts energies, atomic forces, and stresses. On an official OMat24 validation subset comprising 397,129 configurations spanning 56 metallic elements, the force-prioritized model achieves a force mean absolute error (MAE) of 78.9 meV Å^-1, while the model trained with equal energy and force weights achieves an energy MAE of 19.0 meV atom^-1. Predictions for selected systems generally agree with DFT or experimental references for elastic constants, phonon dispersions, lattice thermal conductivities, melting temperatures, and vacancy migration barriers. Trained on a large-scale dataset of metallic configurations, GPTFF-metal provides a domain-specific potential with accurate atomic-force predictions and high computational efficiency for simulating mechanical, thermal, and defect processes in metals and alloys.
**讨论重点：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS 结合关键词看，阅读时应重点关注机器学习原子间势相关的第一性原理设置、对称性分析、能带或响应函数计算，以及这些量与可观测物性的对应关系。

## 凝聚态物理强关联体系和多铁性质

### 1. Disorder-induced altermagnetism in quantum paramagnets

- Source: arXiv
- Date: 2026-12-16T19:00:01Z
- Venue: cond-mat.str-el, cond-mat.mtrl-sci
- Authors: Urban F. P. Seifert, Matthias Vojta
- Link: https://arxiv.org/abs/2612.27353v1
- Score: 25.0
- Match: 标题匹配 altermagnetism; 摘要匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 2. Effects of Orbital Order and Structural Distortions on the Electronic Properties of Altermagnetic CaCrO$_3$

- Source: arXiv
- Date: 2026-12-17T12:42:05Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Alejandro González Pacheco, Maxime Braun, Andrés Cano, Quintin N. Meier
- Link: https://arxiv.org/abs/2612.28559v1
- Score: 23.0
- Match: 标题匹配 altermagnetic; 标题匹配 altermagnet; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注交变磁性相关的交变磁性的对称性来源、动量空间自旋劈裂，以及这些特征如何影响输运、光学或磁动力学响应。

### 3. Mode-Selective Raman Polarization Switching in the Layered Mott Insulator VOCl

- Source: arXiv
- Date: 2026-12-17T12:23:21Z
- Venue: cond-mat.mtrl-sci, cond-mat.mes-hall
- Authors: Chinmay K. Mohanty, Igor Antoniazzi, Tomasz Wożniak, Katarzyna Olkowska-Pucko, Jakub Iwański, Iva Plutnarová
- Link: https://arxiv.org/abs/2612.28527v1
- Score: 16.0
- Match: 标题匹配 Mott insulator; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Mott 绝缘体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 4. Exchange couplings of honeycomb Kitaev candidates from first principles: the role of the bridge angle

- Source: arXiv
- Date: 2026-12-17T08:23:20Z
- Venue: cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Nicolas Tancogne-Dejean, Paulo R. Pires, Miguel A. L. Marques, Silvana Botti
- Link: https://arxiv.org/abs/2612.28161v1
- Score: 15.0
- Match: 摘要匹配 Mott insulator; 摘要匹配 quantum spin liquid; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：In the Kitaev model, bond-dependent Ising couplings between spins 1/2 on a honeycomb lattice lead to a quantum spin liquid. Up to now, every candidate material studied in this context orders magnetically, because other exchange couplings compete with the Kitaev coupling K. We computed the exchange couplings of 55 honeycomb and hyperhoneycomb compounds of Ir4+ , Rh4+ , Ru3+ and Co2+ that lie on or close to the convex hull of the Alexandria database. We used Wannier models of density-functional calculations and exact diagonalization of small clusters to compute the effective electronic parameters of these materials. In the d5 compounds, we found that the off-diagonal coupling Γ is positive when the metal-ligand-metal bridge angle is small, and negative when it is larger than about 98°. The sign change comes from the hopping between the xy orbitals of neighbouring ions, which changes sign near 97°. Incorporating lithium in the honeycomb layer of Na2 IrO3 and Na2 RhO3 closes the bridge angle by about 2° and brings Γ close to zero. The resulting rhodate Na3 Li(RhO3)2 , which lies on the convex hull but has not yet been synthesized, is a Mott insulator with jeff = 1/2 moments. Exchanging its Li and Na costs 0.55 eV per pair, and the antisites that form at equilibrium change the couplings little. The Kitaev fraction of Na3Li(RhO3)2 , the share of K in the couplings, is 0.84 with six-site clusters, against 0.55 for α-RuCl3 in its measured structure. Exact diagonalization on 24 sites gives both compounds a zigzag ground state, but Na3 Li(RhO3)2 has a considerably more robust spin liquid phase. Finally, in the edge-sharing cobaltates the exchange through the ligands makes the Heisenberg coupling ferromagnetic and larger than K.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Mott 绝缘体、量子自旋液体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 5. Toward the thermodynamic limit with twist-conditioned neural network backflow

- Source: arXiv
- Date: 2026-12-17T05:14:43Z
- Venue: cond-mat.str-el
- Authors: Kieran Loehr, Bryan K. Clark
- Link: https://arxiv.org/abs/2612.27931v1
- Score: 15.0
- Match: 摘要匹配 Hubbard model; 摘要匹配 quantum many-body; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：A core challenge in simulating quantum many-body systems is accurately approaching observables at large system size. Two approaches to accomplish this are to minimize finite-size effects using twist-averaged boundary conditions (TABC) and to simulate large systems at high accuracy and limited computational complexity. Amongst the most accurate approaches to such simulations is the variational approach, but TABC typically requires a separate costly optimization per boundary twist. We introduce twist-conditioned neural network backflow (TC-NNBF) for lattice models, a fermionic wavefunction which simultaneously represents the state at all twists. We also develop a technique which takes TC-NNBF on small lattices and, without optimization, gives energetically competitive TC-NNBF at larger system sizes. For the hole-doped Hubbard model on an $8\times8$ lattice, we find that our TC-NNBF is accurate at every twist, with energies comparable to networks optimized separately at individual twists. This single network then gives twist-averaged observables directly. When tiled to larger lattices, these tiled states have lower energies at periodic boundaries than state-of-the-art unprojected neural network backflow states optimized on those lattices. Measuring the twist-averaged observables of the tiled states, we find that they have spin stripes that persist into the thermodynamic limit but no long-range $d$-wave pairing.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Hubbard 模型、量子多体相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 6. Gutzwiller Projected Fermionic Neural Quantum States for Quantum Spin Liquid candidates

- Source: arXiv
- Date: 2026-12-16T16:52:39Z
- Venue: cond-mat.str-el, cond-mat.dis-nn, cond-mat.quant-gas
- Authors: Fabian Döschl, Francesco Conoscenti, Hannah Lange, Juan Carrasquilla, Ashvin Vishwanath, Clemens Kuhlenkamp
- Link: https://arxiv.org/abs/2612.26948v1
- Score: 15.0
- Match: 标题匹配 quantum spin liquid; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Quantum spin liquids lack conventional magnetic order, and are instead characterized by long range entanglement, emergent gauge structure and, in gapped phases, topological order. Capturing these non local properties with numerical methods remains difficult, since a low variational energy alone does not guarantee a correct representation. Here, we introduce Gutzwiller projected hidden fermion determinant states (G-HFDS) for spin $1/2$ systems. On exactly diagonalizable $J_1$-$J_2$ square lattice Heisenberg models, the G-HFDS matches the variational energies of a vision transformer with about half the number of parameters, while learning the non-trivial sign structure more accurately and reaching a lower infidelity. It shows entanglement consistent with a volume-law scaling already at random initialization and reproduces the entanglement spectrum of the ground state with almost uniform accuracy. Finally, its quantum geometric tensor is less affected by sampling noise, which allows for weaker regularization during optimization. We apply the G-HFDS to the chiral spin liquid phase of the triangular lattice $J_1$-$J_χ$ model. On a $9\times6$ torus, we obtain both quasi degenerate ground states and follow them under flux insertion, finding a quantized spin quantum Hall response $σ^s_{xy}$. Using Bennett's acceptance ratio estimator, we evaluate the entanglement of arbitrary superpositions within the ground state manifold from a single set of samples. The resulting minimally entangled states show semionic statistics, consistent with a Kalmeyer-Laughlin state. Our work paves the way for accurate large scale simulations of quantum spin liquid states and their characterization.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注量子自旋液体相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 7. Light-induced manipulation of oxygen hybridization in cuprates

- Source: arXiv
- Date: 2026-12-17T01:36:47Z
- Venue: cond-mat.str-el, cond-mat.supr-con
- Authors: A. Roll, L. Wang, X. Luo, S. F. R. TenHuisen, J. Hales, B. Zager
- Link: https://arxiv.org/abs/2612.27740v1
- Score: 14.0
- Match: 摘要匹配 strongly correlated systems; 摘要匹配 Hubbard model; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注强关联体系、Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 8. Bridging classically selected and quantum-sampled configuration interaction through spin projection and orbital optimization

- Source: arXiv
- Date: 2026-12-17T18:54:30Z
- Venue: cond-mat.mtrl-sci
- Authors: Nikhil Kodali, Soham Bhandary, Debasmita Bhoumik, Dhinakaran Vinayagamurthy, Phani Motamarri
- Link: https://arxiv.org/abs/2612.29406v1
- Score: 12.0
- Match: 摘要匹配 density matrix renormalization group; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：Selected configuration interaction (SCI) approximates molecular electronic wavefunctions in a subset of Slater determinants, chosen classically or drawn from quantum measurements. A central challenge in SCI is achieving high accuracy within computationally tractable determinant spaces. While considerable effort has focused on improving determinant selection, a complementary approach is to improve the accuracy achievable with a given number of determinants. To this end, we introduce PrOSCI, a spin-projected, orbital-optimized SCI method that selects the important determinants from given occupation strings, alternates selection with orbital updates, adds a closed-form second-order correction to the spin-projected energy and extrapolates that energy to zero correction. Across seven representative molecular Hamiltonians, orbital optimization gives up to 4.2$\times$ lower errors in the variational energy. For iron--sulfur clusters, spin projection with the proposed correction gives up to 19$\times$ lower errors than those of the Epstein--Nesbet-corrected variational energy. Extrapolations reproduce exact [2Fe-2S] and N$_2$ energies within 0.06 millihartree. Combined with PrOSCI, heat-bath CI and TrimCI reach up to 11$\times$ and 64$\times$ lower errors in the second-order-corrected energy than in stand-alone runs. For [4Fe-4S] with $3\times10^6$ determinants, the extrapolated energy of PrOSCI lies 3.1 millihartree above the near-exact density matrix renormalization group estimate. Its second-order-corrected energy has a 1.4$\times$ lower error than that of stand-alone TrimCI from localized orbitals with the same number of determinants and 2.8$\times$ lower than that of stand-alone heat-bath CI with $9.7\times10^6$ determinants. With strings sampled from loc...
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注密度矩阵重整化群相关的新方法的假设、训练或计算流程、适用体系，以及与已有方法相比的优势和局限。

### 9. Toward scalable quantum-classical auxiliary-field quantum Monte Carlo: The role of trial state quality

- Source: arXiv
- Date: 2026-12-17T18:43:04Z
- Venue: quant-ph, cond-mat.str-el, physics.chem-ph
- Authors: Yu-Ping Lin, Joshua J. Goings, Evgeny Epifanovsky, Martin Roetteler, Luning Zhao, Arseny Kovyrshin
- Link: https://arxiv.org/abs/2612.29365v1
- Score: 12.0
- Match: 摘要匹配 strongly correlated systems; 最近 3 天发布

**中文摘要：** QUERY LENGTH LIMIT EXCEEDED. MAX ALLOWED QUERY : 500 CHARS（部分摘要片段自动翻译失败，建议打开原文核对完整摘要。）
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注强关联体系相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。

### 10. Coherent-core simulation of interacting fermionic dynamics

- Source: arXiv
- Date: 2026-12-17T16:18:58Z
- Venue: quant-ph, cond-mat.mtrl-sci, cond-mat.str-el
- Authors: Pablo Bermejo, M. Cerezo
- Link: https://arxiv.org/abs/2612.29058v1
- Score: 12.0
- Match: 摘要匹配 Hubbard model; 最近 3 天发布

**中文摘要：** 自动翻译暂不可用，以下为原文摘要：We use our coherent-core simulation (CCS) framework to simulate the dynamics of one- and two-dimensional Fermi-Hubbard models studied on IBM and Google's Willow quantum processors, respectively, with up to 120 qubits. Rather than evolving the entire lattice, we exploit its geometry and the conservation of particle number to perform calculations on different coherent subsystems and combine their predictions to account for correlations between them. For the 120-mode chain, we calculate all one- and two-mode occupation correlators in approximately 4.97-6.56 seconds on a laptop GPU, over 5400 and 490 times faster than matrix product operator and temporal matrix product state simulations, respectively, and 25-33 times faster than the reported IBM quantum device execution time. For the two-dimensional model, we calculate all one- and two-mode occupation correlators for lattices of up to 72 fermionic modes. On the 32-mode benchmark, CCS reduces the error in the staggered magnetization by factors of approximately 114 and 6 relative to Majorana propagation and Patchwork Propagation, respectively, while using substantially less reported memory. Interestingly, for the one-dimensional chain CCS reproduces a late-time increase in the magnetization observed experimentally but missed by lower-bond-dimension tensor-network simulations. Conversely, for the two-dimensional lattice both CCS and Patchwork Propagation predict an increase absent from the experimental data. Our results demonstrate the potential of CCS for studying interacting fermionic dynamics and assessing the accuracy of large quantum simulations.
**讨论重点：** 可重点阅读摘要中关于研究对象、方法设计和关键验证的描述。 结合关键词看，阅读时应重点关注Hubbard 模型相关的有效模型参数、电子关联强度、相图边界以及可与实验对照的谱学或输运信号。
