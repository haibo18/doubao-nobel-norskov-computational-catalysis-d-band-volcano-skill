# 计算催化理论：d-band 模型、Sabatier 火山趋势与计算氢电极模型（Nørskov 等）

- 日期 / date: 2026-12-09 23:10 (Asia/Shanghai)
- 学科 / field: Chemistry（化学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

多相与电催化的核心问题是：给定一组表面活性位点，如何在反应物、中间体与产物之间判断吸附强度是否合适、反应活性沿何种趋势变化。传统催化经验以 Sabatier 原理概括：结合过强会使位点被中间体占据（中毒），结合过弱则不足以活化反应物；最优活性出现在结合强度居中的「火山顶」。过去四十余年，Jens K. Nørskov 团队把密度泛函理论（DFT）与表面科学结合，发展出一套可计算、可预测的催化描述符框架，使催化剂筛选从经验试错转向「理论预测—实验验证」的闭环。

**理论里程碑**：B. Hammer 与 J. K. Nørskov 在 "Why gold is the noblest of all the metals"，*Nature* 376(6537), 238–240 (1995)，DOI 10.1038/376238a0 中，以自洽 DFT 计算对比 H₂ 在 Au、Cu、Ni、Pt 表面的解离活化能与化学吸附能，提出用 d 带中心（d-band center，ε_d）相对费米能级的位置描述吸附键强度；配套工作 "Electronic factors determining the reactivity of metal surfaces"，*Surface Science* 343(3), 211–220 (1995)，DOI 10.1016/0039-6028(96)80007-015 系统整理了金属与合金表面反应性的电子因素（反键态填充度、轨道重叠、应变与配体效应）。

**计算氢电极（CHE）模型与电化学趋势**：Nørskov、Rossmeisl、Logadottir、Lindqvist、Kitchin、Bligaard、Jónsson 在 "Origin of the Overpotential for Oxygen Reduction at a Fuel-Cell Cathode"，*J. Phys. Chem. B* 108(46), 17886–17892 (2004)，DOI 10.1021/jp047349j 中，给出基于电子结构计算电化学中间体稳定性的方法（计算氢电极，CHE）：以标准氢电极作能量参考，把质子—电子对的化学势转化为吸附中间体的自由能，绘制随外加偏压变化的自由能图，识别氧还原反应（ORR）过电位的来源，并在一组过渡/贵金属吸附能数据库上复现 ORR 活性趋势与火山关系。

**理论指导实验的代表案例**：Stamenkovic、Fowler、Mun、Wang、Ross、Lucas、Marković 等在 "Improved Oxygen Reduction Activity on Pt3Ni(111) via Increased Surface Site Availability"，*Science* 315(5811), 493–497 (2007)，DOI 10.1126/science.1135941 中，发现 Pt₃Ni(111) 表面（外层富铂的「铂皮」结构）ORR 活性约为 Pt(111) 的 10 倍、约为当时 Pt/C 商业催化剂的 90 倍；其近表层电子结构（d 带中心下移）与表面原子排列使含氧物种吸附减弱、可用活性位点增多，与 d-band/火山描述符预测一致。

**核心研究者与机构**：

- **Jens K. Nørskov**：丹麦理论/计算化学家。早年与 Haldor Topsøe 公司合作研究工业催化剂；在丹麦理工大学（Technical University of Denmark, DTU）物理系组建中心尺度材料物理中心（Center for Atomic-scale Materials Physics, CAMP，与 Flemming Besenbacher 共建），后任斯坦福大学可持续能源催化中心（SUNCAT）主任。其研究横跨多相催化、电催化、理论表面科学与催化描述符设计。
- **长期合作者与学生/团队**：B. Hammer、J. Rossmeisl、T. Bligaard、A. Logadottir、J. R. Kitchin、H. Jónsson 等参与 d-band 模型与 CHE 方法的建立；实验侧与 Stamenković、Marković（阿贡国家实验室）等表面电化学团队合作完成铂合金皮结构验证。

**基本概念**：d-band 模型以金属 d 带中心 ε_d 相对费米能级的位置作为吸附键强度的主要描述符：d 带越靠近费米能级，反键态占据越少，吸附键越强；合金化、应变、配位与缺陷通过改变 d 带位置调节吸附强度。Sabatier 火山关系把活性对吸附能作图，结合过强与过弱各居火山两翼，顶点对应最优中间体结合能。CHE 模型把电化学步骤中加入的 H⁺/e⁻ 对按标准氢电极参考计入自由能，使 DFT 吸附自由能可直接与电极电位、过电位比较，从而对 ORR、HER、OER、CO₂ 还原、合成氨等反应给出趋势预测与活性位点设计方向。

**应用场景与生产工艺**：该框架用于质子交换膜燃料电池（PEMFC）阴极 ORR 低铂/合金催化剂设计；电解槽析氢（HER）与析氧（OER）催化剂筛选；电催化 CO₂ 还原与合成氨的活性位点优化；脱/加氢与选择性氧化催化；以及通过合金化、掺杂、应变、核壳/皮结构与形貌工程调控表面电子结构。高通量 DFT 计算结合描述符，已成为工业催化剂预筛选的标准环节之一。

截至本轮调研，计算催化理论、d-band 模型与 CHE 模型这一方向本身尚未获得诺贝尔化学奖。

## 待解命题

本仓库记录的开放目标不是复述既有催化经验，而是把描述符—吸附强度—活性趋势关系形式化为待核验命题：

1. **d-band/吸附能描述符关系**：在模型过渡金属表面上，d 带中心（或等价吸附能描述符）与吸附键强度、活化能垒之间单调/趋势关系成立的条件；可形式化的开放问题是：描述符适用范围（金属 d 带体系 vs. sp 金属、强排斥体系）、合金/应变/配体效应的定量边界，以及描述符误差向活性预测误差的传递。
2. **Sabatier 火山最优条件**：在给定反应网络与中间体集合下，活性对吸附能呈火山形、顶点对应最优结合强度的严格刻画；可形式化的开放问题是：多步反应中限速步骤随结合强度在火山两翼之间切换的判据，以及 CHE 自由能构造与过电位下界之间的关系。

仓库内 Topic.lean 仅以 stub 形式记录上述命题，证明目标以 sorry 标记，未完成证明。

## 预期贡献

- 理论层面：把多相/电催化的吸附自由能、描述符与活性趋势还原为可分析的表面键合与热力学问题，为催化筛选、合金设计与反应机理建模提供形式化基础。
- 应用层面：描述符驱动的催化剂预测服务于低铂 ORR、电解槽 HER/OER、CO₂ 还原与合成氨等能源催化方向；理论预测指导实验合成与表征的闭环，可缩短新材料研发周期。
- 形式化层面：若后续在 Lean 4 / Mathlib 中对描述符—吸附能单调性、火山最优条件或 CHE 自由能下界给出严格陈述与证明，可作为催化理论与计算化学命题形式化的示范案例。

## 局限与风险

- 选题性质：「有望获奖」是基于公开研究热度、引文影响力与既有里程碑（1995 Nature/Surf. Sci. d-band 模型、2004 JPCB CHE 模型、2007 Science 铂合金皮验证、2017 引文桂冠等）的判断，不构成获奖预测，也不代表本仓库拥有原创科研成果。
- 模型边界：d-band 模型主要针对金属 d 带体系；对 sp 金属、强排斥吸附对、离子液体/界面水合、带隙较宽的氧化物/硫化物表面，单一描述符可能失效。DFT 泛函存在系统性误差，溶剂化、电场、界面结构与动力学（活化能垒、覆盖度）在简化模型中常被忽略。
- 证据边界：火山趋势反映热力学/描述符层面的平均趋势，实际活性还受动力学、传质、稳定性与降解影响；本课题不对任何具体催化剂的极限活性、耐久性或工业化性能作承诺性断言。
- 重叠与避让：2013 年 Karplus/Levitt/Warshel（化学反应多尺度建模）、Car 与 Parrinello（从头算分子动力学，本地已收录）、单原子催化（张涛，本地已收录）、2007 年 Ertl（表面化学实验表面科学）、2019 年 Goodenough/Whittingham/Yoshino（锂离子电池）、2005 年 Grubbs/Schrock（烯烃复分解）、2001 年 Knowles/Noyori/Sharpless（不对称催化）均已获奖或已收录，本课题不将其列为候选；本课题聚焦催化电子结构描述符与电化学活性趋势，与上述方向在研究对象上相区别。
- 工具链边界：云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。

## 关键资料 References

1. Hammer, B.; Nørskov, J. K., "Why gold is the noblest of all the metals", *Nature* 376(6537), 238–240 (1995), DOI 10.1038/376238a0（d-band 模型：以 d 带中心位置描述吸附键强度，解释金的惰性）。 — https://doi.org/10.1038/376238a0
2. Hammer, B.; Nørskov, J. K., "Electronic factors determining the reactivity of metal surfaces", *Surface Science* 343(3), 211–220 (1995), DOI 10.1016/0039-6028(96)80007-015（金属/合金表面反应性的电子因素：反键态填充、轨道重叠、应变与配体效应）。 — https://doi.org/10.1016/0039-6028(96)80007-015
3. Nørskov, J. K.; Rossmeisl, J.; Logadottir, A.; Lindqvist, L.; Kitchin, J. R.; Bligaard, T.; Jónsson, H., "Origin of the Overpotential for Oxygen Reduction at a Fuel-Cell Cathode", *J. Phys. Chem. B* 108(46), 17886–17892 (2004), DOI 10.1021/jp047349j（计算氢电极 CHE 模型；ORR 自由能图、过电位来源与金属活性火山趋势）。 — https://doi.org/10.1021/jp047349j
4. Stamenkovic, V. R.; Fowler, B.; Mun, B. S.; Wang, G.; Ross, P. N.; Lucas, C. A.; Marković, N. M. 等, "Improved Oxygen Reduction Activity on Pt3Ni(111) via Increased Surface Site Availability", *Science* 315(5811), 493–497 (2007), DOI 10.1126/science.1135941（Pt₃Ni(111) 铂皮结构；ORR 活性约 10× Pt(111)、约 90× Pt/C）。 — https://www.science.org/doi/10.1126/science.1135941
5. Medford, A. J.; Moses, P. G.; Jacobsen, K. W.; Peterson, A. A. 等, "Catalysis by design: insights from the Nørskov research group" / 催化生涯回顾, *ACS Catalysis* (2022), DOI 10.1021/acscatal.2c02217（Nørskov 四十年催化理论与计算方法综述：电催化、电子结构理论、火山图、d-band 模型四主题）。 — https://m.x-mol.com/paper/1551728714585370624/t
6. Nørskov, J. K., "Short Autobiography", *The Journal of Physical Chemistry C* (2025), DOI 10.1021/acs.jpcc.4c08365（DTU 建组、CAMP 中心尺度材料物理、与 Topsøe 公司合作及 d-band 模型形成过程）。 — https://pubs.acs.org/doi/10.1021/acs.jpcc.4c08365
7. Nørskov 个人履历（CV），DTU Centre for Catalytic Science and Technology（2017 Clarivate Citation Laureate；2015 APS Irving Langmuir Prize in Chemical Physics；2018 Niels Bohr International Gold Medal；2014 US NAE Foreign Member；2013 Michel Boudart Award；2022 Eni Award Frontiers in Energy；2019 Havinga Medal；2015 Carlsberg Foundation Research Prize；2016 European Inventor Award；2016 Murray Raney Award）。 — https://www.staff.dtu.dk/-/media/centre/ctc/curriculum-vitae/jkn-cv-1p_nov-22.pdf
8. Abild-Pedersen, F.; Greeley, J.; Studt, F. 等, "Scaling properties of adsorption energies for hydrogen-containing molecules on transition-metal surfaces", *Phys. Rev. Lett.* 99, 016105 (2007)（含氢中间体吸附能标度关系，催化描述符体系的基础）。 — https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.99.016105
9. Greeley, J.; Nørskov, J. K.; Mavrikakis, M., "Electronic Structure and Catalysis on Metal Surfaces", *Annual Review of Physical Chemistry* 53, 319–348 (2002)（金属表面电子结构与催化综述）。 — https://www.annualreviews.org/doi/10.1146/annurev.physchem.53.082301.103413
10. 科睿唯安引文桂冠（Clarivate Citation Laureates）历年名单（2025：凝聚体、Tarascon、张涛；2024：Baker/Jumper/Hassabis、堂免一成、Car/Parrinello），用于避让已获奖与已收录方向。 — https://ir.clarivate.com/news-events/press-releases/news-details/2025/Clarivate-Unveils-Citation-Laureates-2025---Highlighting-Nobel-Class-Research-with-Global-Impact/default.aspx

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：英文摘要，与中文章节逐条对齐。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement 与 theorem candidate，sorry 为开放目标）。
- lakefile.toml：Lake 项目配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 .lake 构建目录、olean/ilean 中间文件与 lake-manifest.json。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档采用 Apache-2.0 许可；References 节所列著作与论文版权归原作者与出版方所有。
