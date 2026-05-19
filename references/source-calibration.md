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
