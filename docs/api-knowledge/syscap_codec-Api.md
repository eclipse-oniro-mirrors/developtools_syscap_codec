# syscap_codec（系统能力编解码）API实体知识

按API组组织，每组一张五维表：**接口定义、语义与场景、规格与约束、知识关联、代码与符号**。路径相对仓根；本仓无 knowledge 体系，运行机制参见 AGENTS.md 与 README_ZH.md；本页聚焦"对外契约"。

> 源码基线：`f859a3d3ec8aa042f851489637b1917ebdd1abe3` | 生成日期：2026-11-24
> API分组与总览见 [api-inventory.md](api-inventory.md)；只收录对外承诺的函数，`src/` 内部辅助函数不入本页。

## 共享库编解码API（syscap_interface_shared）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | `interfaces/inner_api/syscap_interface.h`（syscap_interface_shared；bundle.json inner_kits 声明，external_deps 用法：syscap_codec:syscap_interface_shared） |
| 关键方法 | `EncodeOsSyscap(char *output, int len)` — 编码OS系统能力为PCID主段（128字节）；`DecodeOsSyscap(const char input[128], char (**output)[273], int *outputCnt)` — PCID主段解码为syscap字符串数组；`EncodePrivateSyscap(char **output, int *outputLen)` — 编码私有能力段（含长度头）；`DecodePrivateSyscap(char *input, ...)` — 私有段解码；`DecodeRpcidToStringFormat(const char *inputFile)` — rpcid文件解码为字符串格式；`ComparePcidString(pc, rpc, CompareError *result)` — PCID与RPCID字符串格式比对；`FreeCompareError(CompareError *result)` — 释放比对结果 |
| 数据类型 | CompareError（syscap指针数组[512]、missSyscapNum、targetApiVersion）；PCIDMain位域结构（apiVersion:15bit、apiVersionType:1bit、systemType:3bit、reserved:13bit、manufacturerID、osSyscap[120]，定义于 `include/create_pcid.h`） |
| 常量规格 | SINGLE_SYSCAP_LEN=273、MAX_MISS_SYSCAP=512、PCID_MAIN_BYTES=128、OS_SYSCAP_BYTES=120 |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | 设备能力（PCID）与应用所需能力（RPCID）的编解码与兼容性判定。`ComparePcidString` 返回值是**判定结论**：E_OK=满足、E_APIVERSION=API版本不足、E_SYSCAP=缺能力、E_APIVERSION|E_SYSCAP=两者皆缺、E_ERROR=比对失败（格式/输入错误）——"比对成功"与"满足要求"须区分 |
| 典型调用流程 | 调用方构造字符串格式pcid/rpcid → ComparePcidString → 按返回值分支处理（result.targetApiVersion 为所需API版本、result.syscap 为缺失能力数组）→ FreeCompareError 释放 |
| 前置条件 | 输入为字符串格式（非二进制）；OS段解码输入必须恰好128字节主段；返回 E_APIVERSION/E_SYSCAP 时 result 字段有效 |
| 后置状态 | 纯计算无系统副作用；Encode/Decode 的 output 由调用方分配（或按 out 参数接收），CompareError 必须经 FreeCompareError 释放 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 无系统权限要求（库级纯计算） |
| 错误码 | E_ERROR(-1)/E_OK(0)/E_APIVERSION(1)/E_SYSCAP(2)，定义于 `interfaces/inner_api/syscap_interface.h`；CLI层另有路径/文件类错误（打印后返回非0） |
| 线程与并发 | 线程安全无共享状态（每次调用独立缓冲）；NAPI侧以异步工作线程调用 `GetSystemCapability` |
| 容量与配额 | 缺失能力报告上限512条；单个syscap字符串缓冲273字节 |
| 稳定性等级 | ABI冻结：7符号由 `libsyscap_interface_shared.versionscript` 声明，禁删改签名，新增须追加 global 段并全仓同步 |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | `include/codec_config/syscap_define.h`（枚举映射）、`src/endian_internal.c`（大小端）、cJSON、bounds_checking_function |
| 下游影响 | 安装/应用分发兼容性判定；`napi/query_syscap.js` 设备查询底座 |
| 平级关联 | CLI工具syscap_tool组复用同一套 `src/` 实现；Taihe/NAPI组经本组语义暴露给JS |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `interfaces/inner_api/syscap_interface.h` |
| 实现入口 | `interfaces/inner_api/syscap_interface.c`、`src/syscap_tool.c`、`src/create_pcid.c`、`src/context_tool.c` |
| IPC接口码/协议 | 无（进程内C库）；PCID二进制协议=PCIDMain结构 |
| 测试参考 | `test/unittest/common/syscap_codec_test.cpp`（EncodeOsSyscap/DecodeOsSyscap/ComparePcidString等6用例，标准用法范例） |

## NAPI与Taihe设备侧查询（@ohos.systemCapability）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 模块与目标 | NAPI：`napi/napi_query_syscap.cpp` → 目标 napi:systemcapability（模块名 systemcapability）；Taihe：`taihe/syscap/idl/ohos.systemCapability.taihe` → 目标 taihe:systemCapability_taihe_native（加载库 systemCapability_taihe_native.z） |
| 关键方法 | JS面唯一函数 `querySystemCapabilities()` — 查询设备系统能力，返回字符串（Promise）；Taihe IDL：`@gen_async` + `@gen_promise` 声明 `querySystemCapabilities(): String` |
| 数据类型 | 返回值为JSON字符串格式的能力集合；失败经Promise reject（错误信息 key does not exist） |
| 获取方式 | JS import @ohos.systemCapability；d.ts 本体在跨仓 interface/sdk_c（本工作区未检出，登记归属） |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | 读取当前设备已生效的系统能力集合并以字符串返回；异步接口，回调与Promise双模式（NAPI实现） |
| 典型调用流程 | 应用 import 模块 → 调用 querySystemCapabilities() → NAPI异步工作线程执行 `GetSystemCapability` → resolve字符串结果 → 应用解析判断能力可用性 |
| 前置条件 | 设备侧 syscap 数据已生成（由系统集成配置写入）；Taihe目标需 support_jsapi 且 is_standard_system |
| 后置状态 | 无副作用（纯查询） |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 无 ohos.permission 要求；Taihe生成桩含 loadLibraryWithPermissionCheck 加载校验 |
| 错误码 | NAPI侧 status=1 时 reject（key does not exist）；d.ts 侧错误面以跨仓 d.ts 为准 |
| 线程与并发 | napi_create_async_work 异步执行，回调在JS线程 |
| 容量与配额 | 受 SINGLE_SYSCAP_LEN 与设备能力总数约束 |
| 稳定性等级 | d.ts API评审冻结（跨仓）；Taihe IDL 为新式API源头，生成代码（*.ani.cpp、*.abi.c、@ohos.*.ets）不入库、禁手改 |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | 共享库编解码API（同 `src/` 核心实现）、napi:ace_napi、node头、runtime_core/taihe_ffi_gen |
| 下游影响 | IDE能力检测、应用运行时能力判断 |
| 平级关联 | NAPI与Taihe为同一能力面向不同运行时的两个面；querySystemCapabilities 语义一致 |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `napi/napi_query_syscap.cpp`、`taihe/syscap/idl/ohos.systemCapability.taihe` |
| 实现入口 | NAPI：QuerySystemCapability（napi_query_syscap.cpp）；Taihe手写桥接：`taihe/syscap/src/` 下 impl.cpp 与 ani_constructor.cpp |
| IPC接口码/协议 | 无 |
| 测试参考 | `test/unittest/common/syscap_codec_test.cpp`（核心算法单测佐证语义） |

## CLI工具syscap_tool

### 接口定义

| 子维度 | 内容 |
|---|---|
| 入口与目标 | `src/main.c` → 目标 syscap_tool_bin，产物 syscap_tool（宿主机 Linux/Windows/Darwin x86_64；macOS须本机构建） |
| 命令行接口 | getopt_long："hvRPC:edsi:o:"；-R/--rpcid、-P/--pcid、-e/--encode（编码为sc格式）、-d/--decode（解码为json）、-s/--string（字符串格式）、-C/--compare（pcid与rpcid比对）、-i 输入、-o 输出目录、-v/--version、-h |
| 工具函数（头文件契约） | `include/syscap_tool.h`：PCIDEncode/PCIDDecode/RPCIDEncode/RPCIDDecode/EncodeRpcidscToString/ComparePcidWithRpcidString/SeparateSyscapFromString；`include/create_pcid.h`：CreatePCID/DecodePCID/DecodeStringPCIDToJson/EncodePcidscToString |
| 输入输出约定 | pcid产物 outputPath/产品名.sc；rpcid产物 outputPath/rpcid.sc；解码输出同名 .json |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | 宿主机侧pcid/rpcid文件级操作：编码（json→sc二进制）、解码（sc→json）、字符串化（sc→可传输字符串）、比对（设备pcid与应用rpcid兼容判定） |
| 典型调用流程 | 产品配置json → syscap_tool -P -e -i xxx.json -o dir → 生成 .sc → 随系统打包；比对：syscap_tool -C -i pcidFile -i rpcidFile（或字符串形式）输出兼容结论 |
| 前置条件 | 输入json格式正确（产品能力清单）；Windows构建需 _POSIX_ 宏（BUILD.gn is_mingw 分支） |
| 后置状态 | 产物文件落 -o 目录；退出码0成功非0失败 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 宿主机工具，无系统权限概念 |
| 错误码 | int32_t返回；路径/文件/格式错误打印诊断后非0退出（PRINT_ERR体系，改错误返回码须确认所有调用方） |
| 线程与并发 | 单进程CLI |
| 容量与配额 | PCID主段固定128字节（PCIDMain），OS能力位图120字节 |
| 稳定性等级 | 工具面自由演进；命令行选项与 .sc 产物格式向后兼容；同一 `src/` 与共享库共用，算法变更影响全部4目标 |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | `include/codec_config/syscap_define.h`、cJSON、libsec；`src/endian_internal.c` 跨平台大小端 |
| 下游影响 | IDE/DevEco工具链、打包流水线的 .sc 产物 |
| 平级关联 | 与共享库API的区别：文件级操作（含路径与json IO）对比共享库的内存缓冲级操作 |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `include/syscap_tool.h`、`include/create_pcid.h` |
| 实现入口 | `src/main.c`（参数解析与PrintHelp）、`src/syscap_tool.c`、`src/create_pcid.c` |
| IPC接口码/协议 | 无；.sc 文件即PCIDMain二进制 |
| 测试参考 | `test/unittest/common/syscap_codec_test.cpp`；CLI用法见 AGENTS.md CLI用法参考段 |

## SysCap主列表数据契约（syscap_define.h与扩展机制）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 声明文件 | `include/codec_config/syscap_define.h`：SystemCapabilityNum枚举（约数百项，全OS系统能力注册表）+ g_arraySyscap字符串数组（与枚举一一对应）+ SyscapWithNum结构（str[273]+num） |
| 追加规则 | 新增SysCap必须在枚举与数组**末尾**追加；禁删除禁重排；废弃仅注释 // abandoned；g_arraySyscap 须按枚举值从小到大有序 |
| 扩展机制 | `config.gni` 两参数：syscap_codec_config_path（默认 `include/codec_config`，可指向定制syscap定义目录）；syscap_codec_config_extern_path（非空时构建触发 `tools/syscap_config_merge.py` 生成 syscap_define_custom.h 并定义 -DSYSCAP_DEFINE_EXTERN_ENABLE 宏，产物在构建输出目录不入库） |
| 一致性检查 | `tools/syscap_check.py -p OHOS源码根 -t component_codec` 裁决本文件与全OS声明一致性 |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | SysCap字符串（SystemCapability.XX.Yyy）与紧凑数值的双向映射主表——编解码、能力比对、syscap配置产物全部以此表为唯一真源 |
| 典型调用流程 | 子系统新增系统能力 → 枚举末尾登记 → 跑 syscap_check.py 一致性 → 提交评审（全OS公共面） |
| 前置条件 | 枚举项与数组项严格同序同长；外部扩展（extern机制）需产品配置同时给出两个路径参数 |
| 后置状态 | 枚举值即能力位图中的比特位序，一经发布即冻结 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 无运行时权限；变更为全OS公共面（多仓依赖此表） |
| 错误码 | 越界枚举在编解码层表现为 E_ERROR / 解析失败；syscap_check.py 以退出码报告不一致项 |
| 线程与并发 | 编译期常量表，运行期只读 |
| 容量与配额 | OS能力位图上限120字节（960能力位）；syscap_check.py 校验数组与枚举数量一致 |
| 稳定性等级 | 冻结：只追加；删改重排=破坏全OS能力位图与已发布 .sc 产物兼容性 |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | 无（本仓是全OS syscap注册的唯一主表） |
| 下游影响 | 三个API组（共享库/NAPI与Taihe/CLI）全部依赖此表；syscap配置扫描工具（跨仓）引用 |
| 平级关联 | taihe扩展 extern 机制允许厂商侧追加私有能力定义而不改本仓文件 |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `include/codec_config/syscap_define.h`、`config.gni` |
| 实现入口 | 合并工具 `tools/syscap_config_merge.py`；BUILD.gn 的 gen_syscap_define_custom 目标 |
| IPC接口码/协议 | 无（编译期数据契约） |
| 测试参考 | `tools/syscap_check.py`（一致性即验证）；单测 `test/unittest/common/syscap_codec_test.cpp` 覆盖编解码映射 |
