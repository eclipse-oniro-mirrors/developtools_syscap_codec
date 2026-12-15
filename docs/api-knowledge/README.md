# syscap_codec（系统能力编解码）API知识库

面向SDD需求开发的API知识导航，回答四类问题：本模块**提供哪些API**、每个API的**契约与约束**、典型需求场景**如何组合API**、新增/修改API要遵守**什么规范**。模块内部实现机制属 knowledge 兄弟体系（本仓当前不存在）——两者互补：knowledge解释"内部怎么实现"，本目录解释"API怎么用、怎么改"。本仓是OpenHarmony系统能力（SysCap）编解码底座：共享库、CLI工具与设备侧JS查询共用一套核心实现。

> 源码基线：`f859a3d3ec8aa042f851489637b1917ebdd1abe3` | 生成日期：2026-11-24
> 代码路径均相对仓根解析；文档与源码冲突时以源码为准，并应同步更新本目录文档。

## 按问题路由

| 问题 | 先读 |
|---|---|
| 本模块对外有哪些API面？各面的消费者与稳定性？ | [API清单](api-inventory.md) |
| 某个函数的签名、语义、错误码、ABI约束？ | [API实体知识](syscap_codec-Api.md) |
| 一类需求场景（兼容比对/设备查询/CLI产物）应组合哪些API？ | [API场景用法](syscap_codec-Api-Usage.md) |
| 新增/修改共享库符号、SysCap枚举、JS接口的命名、兼容与评审要求？ | [API设计与变更约束](api-conventions.md) |

## 与其他知识的关系

| 依赖 | 说明 |
|---|---|
| docs/knowledge 体系 | 无（本仓不存在）；机制知识见 AGENTS.md 与 README_ZH.md |
| AGENTS.md | 代码修改的路由入口（不可破坏/syscap_define规则/Taihe代码生成约束）；本目录是其"API知识路由"的补充 |
| 跨仓 interface/sdk_c | @ohos.systemCapability 的 d.ts 本体所在仓（本工作区未检出）；本目录只登记归属，JS契约变更走跨仓API评审 |
| bundle.json | API面事实来源之一：inner_kits 声明 syscap_interface_shared，syscap 声明 SystemCapability.Developtools.Syscap |

## 维护规则

- **变更同步**：新增/修改/删除共享库符号、SysCap枚举、CLI命令、JS接口的代码合入时，同步更新对应条目；[API清单](api-inventory.md)每个大版本后复查一次。
- **基线更新**：整目录重新生成时刷新基线 commit 与生成日期；单条目维护不动基线，但条目内注明核实日期。
- **禁止编造**：所有条目必须落到真实代码路径；无法定位来源的写"待核实"并说明原因，不得臆测。
