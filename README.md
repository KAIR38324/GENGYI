# GENGYI｜更衣室设计底稿（2026-12-28）
本分支是后续深化设计的事实依据与资料储备，不是新的 CAD 插件开发分支。不要求安装插件。原始资料保持原样；规则变更、参考计算及历史否决方案分开存档。

## 后续 AI 从这里开始

**[更衣室深化设计总览知识库](knowledge/DESIGN_KNOWLEDGE_BASE.md)**：已逐张读取 11 张原图，转录全专业总表、设备参数、人口容量及设计规则；无需先读原图。最新底图默认 **V2**，V1 仅供历史参照。

- [V2 当前底图](references/plans/V2-current/README.md)；[V1 历史底图](references/plans/V1-original/README.md)
- [底图版本注册表](knowledge/plan_versions.json)；[补充机器可读参数](knowledge/extracted_parameters.json)

## 先看什么
| 资料 | 入口 |
|---|---|
| 11 张原始平面、设备资料与新增底图 | [原图索引](references/ORIGINAL_IMAGES.md) · [原文件及校验清单](references/image_manifest.json) |
| 最新设备参数和型号、图块对应 | [equipment_catalog](data/equipment_catalog.json) · [block_mapping](data/block_mapping.template.json) |
| 最新人数、班次、备用率、房间及规则 | [project_defaults](data/project_defaults.json) · [room_modes](data/room_modes.json) · [rules](data/rules.json) |
| 设计需求与工艺流线 | [需求基线](docs/00_REQUIREMENTS.md) · [原图与图块](docs/01_SOURCE_AND_BLOCK_STYLE.md) |
| 鞋柜 S 形、脏净分隔、容量、面积和房间分区 | [鞋柜拓扑](docs/02_SHOE_GEOMETRY_AND_TOPOLOGY.md) · [容量和面积](docs/03_CAPACITY_AND_AREA.md) · [房间模式](docs/07_ROOM_MODES.md) |
| 核算逻辑与可复核算例 | [Python 参考计算](tools/reference_calculations.py) · [核心规则源码](src/Gengyi.Core) · [算例](examples) · [校核程序](tests) |
| 历史资料、拒绝的旧稿与审核 | [旧稿隔离区](references/legacy/README.md) · [早期底稿](references/history/pre-plugin) · [云端交接](references/history/cloud-handoff) |

## 使用口径
- 以源分支最新用户确认的更新、机器可读规则和图像证据为准，不把初版默认值、旧算例或自动生成的方案当作实测事实。
- 源资料明确记录鞋柜外宽由 600 更新至 650 mm（中央 50 mm 风道），转角 R650；一更 12 门衣柜为 1140×500×2095 mm；一更柜面之间通道至少 1100 mm。最新班次与分房余量请以 data 中当前版本为准。旧图及旧说明中的 600/R600 是原始证据与历史参数，不应被悄悄修改。
- 以实际房间边界、隔断和出入口校核卫生流线；名义数量、有效容量和人员分配须区分。面积参考计算不等同于最终落地排布。
- 新增第 11 张为用户直接提供的平面原图，非 CAD 矢量图。尚无独立用户原始 DWG/DXF 块库；旧 F-R3 DXF 是被否定的示例，不用于直接复用。资料中的推算和待核项目不能当作真实施工条件。
- 早期规则、旧算例和开发交接材料仅供溯源；当前实现源码仅保留计算与空间布置核心，未打包 CAD 插件。此归档不代表现场 CAD 验收或工程规范审定。

## 来源快照
- [原始 main](https://github.com/KAIR38324/GENGYI/tree/82cb316dd1c9c5941f9f23f64128c74a6f1a0e04)：原始图片、历史几何、早期需求和算例。
- [最新规则/核心](https://github.com/KAIR38324/GENGYI/tree/0b1eaacb9f91f723b8519b1e7f91c45da1dc3f3b)：更新的数据、设计文档和核算逻辑。
- [云端交接历史](https://github.com/KAIR38324/GENGYI/tree/04cc01ad2a09d53c9602bc3bdffa0350a62c0c42)：前期调研与开发交接资料。
- 新增第 11 张：2026-12-28 用户直接上传的原始 JPG，校验信息在清单中。
