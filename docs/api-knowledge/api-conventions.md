# syscap_codec（系统能力编解码）API设计与变更约束

新增或修改本模块API前必读。本页是**API层面的模块铁律**；通用编码约束见 AGENTS.md（本仓无 knowledge 体系），不重复。

> 源码基线：`f859a3d3ec8aa042f851489637b1917ebdd1abe3` | 生成日期：2026-11-24
> 本页规则必须从当前代码/构建配置中核实得出；社区通用规范仅在与本仓实际一致时引用。

## 命名与风格

- 共享库API：C函数无前缀（EncodeOsSyscap、ComparePcidString…），声明于 `interfaces/inner_api/syscap_interface.h`，**头文件、`interfaces/inner_api/syscap_interface.c` 实现、`libsyscap_interface_shared.versionscript` 符号列表三文件必须同步一致**。
- CLI函数：PascalCase（PCIDEncode、RPCIDDecode…），声明于 `include/syscap_tool.h` 与 `include/create_pcid.h`；改命令行行为须同步 `src/main.c` 的 PrintHelp。
- 错误码宏：E_ 前缀（E_OK/E_ERROR/E_APIVERSION/E_SYSCAP），集中定义于共享库头文件，不散落。
- SysCap命名：SystemCapability.XX.Yyy 三段式；枚举名=大写下划线形式（XX_Yyy）。

## 错误码

- 共享库判定码体系：E_OK=0、E_APIVERSION=1、E_SYSCAP=2、E_ERROR=-1；E_APIVERSION与E_SYSCAP按位或组合，新增判定维度须保持按位可组合语义。
- 新增错误路径只追加不复用；修改 PRINT_ERR 错误返回码前须确认所有调用方（共享库/NAPI/Taihe/CLI四处）兼容。

## 权限与安全

- 本模块无 ohos.permission 声明面；JS接口无权限门槛（Taihe生成桩自带 loadLibraryWithPermissionCheck 库加载校验）。
- 输入解析（cJSON、字符串数组）须保持 bounds_checking_function（libsec）安全函数纪律，新增解析路径不得引入不安全C库调用。

## 兼容性与版本

- **ABI契约**：`libsyscap_interface_shared.versionscript` 已发布7符号（ComparePcidString、DecodeOsSyscap、DecodePrivateSyscap、EncodeOsSyscap、EncodePrivateSyscap、DecodeRpcidToStringFormat、FreeCompareError）禁删改签名；新增函数必须同步追加 global 段，漏加=符号不导出=下游链接失败。
- **函数签名冻结**：`interfaces/inner_api/syscap_interface.h` 已发布函数参数类型、个数、返回值不可变更；只允许新增函数。
- **数据契约冻结**：`include/codec_config/syscap_define.h` 枚举只增不减不重排（枚举值=能力位图比特位），废弃仅注释 // abandoned，g_arraySyscap 与枚举严格同序；PCIDMain 二进制结构（128字节）与 .sc 产物向后兼容。
- **JS面版本化**：@ohos.systemCapability 变更走跨仓 d.ts API评审（@since标注）；Taihe IDL（`taihe/syscap/idl/ohos.systemCapability.taihe`）是唯一源头，生成产物（*.ani.cpp、*.abi.c、@ohos.*.ets）不入库禁手改。
- **影响面评估**：同一套 `src/*.c` 被全部4个目标重复编译——任何 src 改动同时影响 CLI、共享库、NAPI、Taihe，变更须评估四方行为。

## syscap与产品适配

- syscap声明：bundle.json 声明 SystemCapability.Developtools.Syscap；adapted_system_type 为 small+standard（liteos_m 下共享库为空 group，构建分支见 BUILD.gn 的 ohos_kernel_type 判断）。
- 定制扩展：厂商侧经 `config.gni` 的 syscap_codec_config_extern_path 注入外部能力定义（`tools/syscap_config_merge.py` 生成 syscap_define_custom.h + SYSCAP_DEFINE_EXTERN_ENABLE 宏），不改本仓主表；syscap_define_custom.h 为生成物禁入库禁手改。
- 跨平台：宿主工具支持 Linux/Windows/Darwin x86_64；MinGW 需 `_POSIX_` 宏；macOS 产物必须 macOS 宿主构建。

## DFX要求

- 小型纯计算模块，无 HiSysEvent 事件面；诊断依赖 CLI 打印与单测（gtest，`test/unittest/common/syscap_codec_test.cpp`）。
- 新增API须配套单测用例并挂入 `test/unittest/common` 目标。

## 变更检查清单

### 新增API

- [ ] 头文件+实现+versionscript 三文件同步；新符号已追加 global 段
- [ ] 单测已新增（标注用例名）；`tools/syscap_check.py` 一致性通过
- [ ] [api-inventory.md] 与 [syscap_codec-Api.md] 已同步新条目
- [ ] 若新增 SysCap 枚举：主表末尾追加且数组同序，废弃项 // abandoned 注释

### 修改API

- [ ] 已发布签名未变更（冻结项，原则上只能新增不能改）
- [ ] `src/` 改动对4目标（CLI/共享库/NAPI/Taihe）的影响已逐一评估
- [ ] Taihe/NAPI 面与跨仓 d.ts 语义一致
- [ ] 相关知识条目已更新到新语义

### 删除/废弃API

- [ ] 消费方已确认（versionscript 符号有下游 external_deps 依赖）；deprecated 说明与替代方案已给出
- [ ] [api-inventory.md] 稳定性边界声明未违反（versionscript符号、syscap_define枚举只增不减）
