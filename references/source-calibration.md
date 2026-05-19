# 来源校准与使用规则

本 skill 的方法来自 Nuwa 主题 Skill 流程，并用公开、可追溯的行业资料校准。使用时优先采用官方、标准组织、研究机构和用户提供的一手数据。

## Nuwa 方法校准

- Nuwa skill: https://github.com/alchaincyf/nuwa-skill
- Nuwa SKILL.md: https://raw.githubusercontent.com/alchaincyf/nuwa-skill/main/SKILL.md
- Nuwa extraction framework: https://raw.githubusercontent.com/alchaincyf/nuwa-skill/main/references/extraction-framework.md
- 主题 Skill 示例 x-mastery-mentor: https://github.com/alchaincyf/nuwa-skill/tree/main/examples/x-mastery-mentor

采用的 Nuwa 原则：
- 主题 Skill 是领域工具箱，不模拟具体人物。
- 先找领域共识和流派分歧，再构建可运行工作流。
- 调研文件保存在 skill 内部，方便自包含分发。
- 信息不足时标注局限，不强行生成确定结论。

## 行业来源

### 宁波华泰盛富公开资料

公司官网显示，宁波华泰盛富位于宁波大榭开发区，轻烃利用项目包含60万吨/年乙丙烷脱氢、40万吨/年聚乙烯和苯乙烯装置，并有16万m3低温乙烷储罐等配套。Solar Turbines / Caterpillar 案例披露其以进口乙烷/丙烷和CNOOC干气为原料，PDH/EDH产生的富氢尾气进入三套 Titan 130 燃气轮机 CHP，供电供汽。常州瑞华公开文件披露华泰盛富40万吨/年苯乙烯装置性能考核数据。

链接：
- https://www.nbhtsf.com/
- https://s7d2.scene7.com/is/content/Caterpillar/CM20230209-347a1-6e1f7
- https://pdf.dfcfw.com/pdf/H2_AN202309131598377248_1.pdf

用于本 skill：
- 建立公司画像和适配假设。
- 不替代企业内部装置台账、设计文件、工艺包和考核报告。

### 国内专家与技术流派

中国工程院页面显示袁晴棠院士是石油化工专家，主要从事乙烯技术研究与开发；工程院贺信提到她主持开发 CBL 型新型裂解炉技术。中国石化 CBL 页面说明该技术可适应乙烷、轻烃、凝析油、石脑油等多种原料，并描述炉管构型、急冷、稀释蒸汽、供热和热效率等特点。中国工程院资料还显示钱锋院士主持典型流程工业低碳制造相关战略咨询项目。

链接：
- https://www.cae.cn/cae/html/main/colys/28946485.html
- https://en.cae.cn/cae/html/main/col43/2018-05/14/20180514182159624134580_1.html
- https://www.sinopectech.com/index.php?a=show&id=40&m=Product
- https://www.cae.cn/cae/html/main/col84/2022-05/11/20220511093841787144808_1.html

用于本 skill：
- 蒸馏国内乙烯裂解、轻烃原料适应性和流程工业低碳优化视角。
- 不冒充具名专家本人，不编造未公开观点。

### 技术许可商和设备原厂

Honeywell UOP Oleflex、Lummus/Clariant CATOFIN、Technip Energies ethylene/SPYRO、Univation UNIPOL PE、Solar Turbines Titan 130 等公开资料属于高权重工程边界来源。它们适合用来识别工艺约束、需向专利商/原厂确认的问题、低碳技术方向和设备风险，不适合直接套用宣传中的性能数值。

链接：
- https://uop.honeywell.com/en/industry-solutions/petrochemicals/olefins
- https://www.lummustechnology.com/services/foundational
- https://www.kbr.com/en/insights-news/press-release/kbr-announces-new-propane-dehydrogenation-technology
- https://www.univation.com/en-us/unipol.html
- https://www.ten.com/markets/ethylene
- https://www.solarturbines.com/en_US/products/power-generation-packages/titan-130.html

用于本 skill：
- 建立 PDH/EDH、聚乙烯、乙烯裂解和富氢尾气 CHP 的问题清单。
- 催化剂、再生、炉管、燃机燃料、联锁、排放和产品质量相关建议，必须以华泰盛富实际工艺包、原厂文件、设计院资料和 MOC/HAZOP 为准。
- 商业宣传中的选择性、转化率、节能率和回收期不能直接外推到华泰盛富。

### ENERGY STAR / LBNL Petrochemical Energy Guide

ENERGY STAR 的工业 energy guides 面向制造业节能机会，覆盖 petrochemical manufacturing。OSTI/LBNL 的 petrochemical guide 说明能源效率措施可以在部件、过程、设施和组织层面实施，并强调个厂适用性和经济性需要进一步分析。

链接：
- https://www.energystar.gov/industrial_plants/industrialfocus/energy-guides
- https://www.osti.gov/biblio/937505

用于本 skill：
- 组织级能源管理、机会库、成本有效性和 M&V 思路。
- 不直接套用节能率到具体装置。

### IEA The Future of Petrochemicals

IEA 报告说明石化是能源系统重要但常被忽视的领域；报告给出石脑油蒸汽裂解等路线的能耗范围，并指出清洁技术情景中 CCUS、煤转气原料变化和能效是重要减排贡献。

链接：
- https://www.iea.org/reports/the-future-of-petrochemicals

用于本 skill：
- 作为长期减碳路线图、能耗基准和战略低碳技术的校准来源。
- 不用于替代现场设计数据或企业碳核算制度。

### EU LVOC BREF / BAT Conclusions

EU LVOC BREF 覆盖大型有机化学品，包含 cracking process 制 lower olefins 等 illustrative processes，并发布 BAT conclusions。

链接：
- https://bureau-industrial-transformation.jrc.ec.europa.eu/reference/production-large-volume-organic-chemicals-0

用于本 skill：
- 校准 BAT、环保合规、连续化工生产和 lower olefins 工艺边界。
- 不替代所在地许可、国家标准或企业制度。

### IPCC AR4 Ethylene Section

IPCC AR4 工业章节说明乙烯通常由蒸汽裂解生产，裂解是乙烯生产主要能耗来源，并指出改进炉管材料、炉排烟余热利用、分离压缩改进等存在节能潜力。

链接：
- https://archive.ipcc.ch/publications_and_data/ar4/wg3/en/ch7s7-4-3-1.html

用于本 skill：
- 校准裂解炉、分离压缩和替代路线的优先级。
- 注意该来源年份较早，具体数值必须用最新和现场资料复核。

### ISO 50001

ISO 50001:2018 是能源管理体系标准，用于建立、实施、维护和改进 EnMS，目标是系统性提升能源绩效。

链接：
- https://www.iso.org/standard/69426.html

用于本 skill：
- 校准能源管理闭环、PDCA、基线和持续改进。

### IPMVP / EVO

IPMVP 是能源效率投资 M&V 的共识方法，由 Efficiency Valuation Organization 维护。

链接：
- https://www.evo-world.org/br/products-services-mainmenu-en/protocols/ipmvp

用于本 skill：
- 校准项目 M&V、基线、报告期和不确定性表达。

### GHG Protocol Corporate Standard

GHG Protocol Corporate Standard 为企业温室气体盘查提供要求和指导，Scope 2 Guidance 覆盖外购电力、蒸汽、热和冷的排放核算。

链接：
- https://ghgprotocol.org/corporate-standard

用于本 skill：
- 校准 Scope 1/2 边界和碳核算语言。
- 具体排放因子使用用户所在地或企业认可的最新官方来源。

## 使用规则

- 优先使用用户现场数据，其次使用官方/标准/研究机构来源，再使用供应商资料；博客和二手文章只作为线索。
- 涉及法规、排放因子、价格、碳价、补贴、标准版本时，必须查最新官方来源。
- 不引用无法验证的论坛、百科、营销材料作为关键依据。
- 把公开来源用于框架校准，不把公开数值直接当作现场承诺。
