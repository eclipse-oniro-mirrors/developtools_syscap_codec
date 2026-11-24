# syscap_codec（系统能力编解码）API清单

本模块全部对外API面的盘点。2类API面（A1 Inner API + A5 NAPI/Taihe，另含A7 CLI工具与A8数据契约支撑面），共4组；本仓无 `interfaces/` 之外的对外目录，全部对外目录已盘点。

> 源码基线：`f859a3d3ec8aa042f851489637b1917ebdd1abe3` | 生成日期：2026-11-24
> 每组的契约详情见 [API实体知识](syscap_codec-Api.md)；本页只回答"有什么、给谁用、多稳定"。

## API分类总览

| API类别 | 覆盖内容（目录/头文件） | 主要消费者 | 稳定性 | 详细条目 |
|---|---|---|---|---|
| Inner API（C共享库） | `interfaces/inner_api/syscap_interface.h`、`libsyscap_interface_shared.versionscript` | 其他OHOS部件（跨部件external_deps） | ABI符号冻结（versionscript） | 共享库编解码API |
| NAPI / ArkTS（@ohos.*） | `napi/napi_query_syscap.cpp`、`taihe/syscap/idl/ohos.systemCapability.taihe` | 设备侧JS/ETS应用 | API评审冻结（d.ts跨仓） | NAPI与Taihe设备侧查询 |
| CLI / 工具 | `include/syscap_tool.h`、`include/create_pcid.h`、`src/main.c`、`tools/` | IDE/开发者/CI（宿主机侧） | 自由演进（工具产物） | CLI工具syscap_tool |
| 配置声明格式 | `include/codec_config/syscap_define.h`、`config.gni`、PCID二进制格式 | 系统集成方/全OS syscap注册方 | 枚举追加式冻结 | SysCap主列表数据契约 |

## 各API面明细

### 1. Inner API（C共享库）

| 头文件 | 库（BUILD.gn目标） | 接口族 | 用途一句话 | 条目 |
|---|---|---|---|---|
| `interfaces/inner_api/syscap_interface.h` | syscap_interface_shared（bundle.json inner_kits 声明，liteos_m 下为空group） | Encode/Decode/Compare 7函数 | PCID/RPCID编解码与兼容性比对 | 共享库编解码API |

### 2. NAPI / ArkTS

| 面 | 声明/实现 | Kit归属 | 消费方 | 条目 |
|---|---|---|---|---|
| NAPI模块 | `napi/napi_query_syscap.cpp`（JS侧 `napi/query_syscap.js`） | @ohos.systemCapability | JS应用 | NAPI与Taihe设备侧查询 |
| Taihe IDL | `taihe/syscap/idl/ohos.systemCapability.taihe`（生成代码不入库） | @ohos.systemCapability | ETS应用 | NAPI与Taihe设备侧查询 |
| d.ts本体 | 跨仓 interface/sdk_c（本工作区未检出，仅登记归属，不展开） | SystemCapability kit | 应用开发者 | NAPI与Taihe设备侧查询 |

### 3. CLI / 工具

| 工具 | 入口 | 子命令/用法 | 说明 | 条目 |
|---|---|---|---|---|
| syscap_tool | `src/main.c`（产物 syscap_tool，宿主机 Linux/Windows/macOS） | -R/-P -e/-d -s -C -v，-i 输入 -o 输出 | pcid/rpcid 编码、解码、字符串化、比对 | CLI工具syscap_tool |
| syscap_check.py | `tools/syscap_check.py` | -p OHOS源码根 -t component_codec | syscap_define.h 与全OS声明一致性检查 | SysCap主列表数据契约 |
| syscap_config_merge.py | `tools/syscap_config_merge.py` | 构建期由 gen_syscap_define_custom 调用 | 外部syscap定义合并生成 syscap_define_custom.h | SysCap主列表数据契约 |

### 4. 配置声明格式

| 格式 | 典型文件位置 | 声明对象 | 解析方 | 条目 |
|---|---|---|---|---|
| SysCap主列表 | `include/codec_config/syscap_define.h` | SystemCapabilityNum枚举 + g_arraySyscap数组（追加式） | 本仓全部目标、syscap_check.py | SysCap主列表数据契约 |
| PCID二进制格式 | `include/create_pcid.h`（PCIDMain，128字节） | 设备能力标识 | 本仓编解码、安装分发链 | 共享库编解码API |
| 构建参数 | `config.gni`（syscap_codec_config_path、syscap_codec_config_extern_path） | syscap定义路径与外部扩展 | BUILD.gn条件分支 | SysCap主列表数据契约 |

## 豁免与限缩说明

| 路径 | 理由 |
|---|---|
| `src/` | 内部实现（核心算法），无对外头文件，经4个目标重复编译暴露；契约见上表各组 |
| `include/context_tool.h` | CLI内部支撑（context管理），不对部件外承诺 |
| `test/` | 本仓单测（gtest），作用法佐证不属API面 |
| `napi/query_syscap.js` | NAPI模块JS胶水（gen_js_obj），契约面在 d.ts 与 cpp桥接 |

## 消费者视图

| API面 | 已知主要消费方 | 跨仓同步点（如有） |
|---|---|---|
| syscap_interface_shared | 跨部件声明 external_deps 的系统部件（bundle.json inner_kits 对外承诺）；设备侧安装/应用管理链 | versionscript 符号=ABI契约，删改即断裂 |
| @ohos.systemCapability（NAPI/Taihe） | 设备侧JS/ETS应用 | d.ts 与 IDL 与实现三方一致；taihe生成物不入库 |
| syscap_tool CLI | IDE工具链/打包流水线（宿主机） | .sc 产物格式（PCIDMain）向后兼容 |
| syscap_define.h | 全OS syscap注册方（新增系统能力都要在此登记）+ syscap_check.py 一致性裁决 | 枚举值只增不减，g_arraySyscap 与枚举序一致 |

## 稳定性与变更边界

- **ABI冻结**：`libsyscap_interface_shared.versionscript` 已发布符号（ComparePcidString、DecodeOsSyscap、DecodePrivateSyscap、EncodeOsSyscap、EncodePrivateSyscap、DecodeRpcidToStringFormat、FreeCompareError）禁删改签名；新增函数须同步追加 global 段。
- **数据契约冻结**：`include/codec_config/syscap_define.h` 枚举只追加、禁删禁重排，废弃仅注释；PCID 二进制结构（128字节）向后兼容。
- **API评审冻结**：@ohos.systemCapability JS面变更走 d.ts API评审（跨仓）。
- **自由演进**：CLI 子命令参数、tools 脚本内部实现（保持既有选项兼容）。
