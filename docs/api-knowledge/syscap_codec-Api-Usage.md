# syscap_codec（系统能力编解码）API场景用法

面向SDD需求开发的场景知识：**需求场景 → API组合 → 用法骨架 → 约束检查点**。每节回答"要做X需求，用哪些API、怎么组合、坑在哪"。场景选取标准：SDD需求开发中反复出现的调用模式。

> 源码基线：`f859a3d3ec8aa042f851489637b1917ebdd1abe3` | 生成日期：2026-11-24
> 单API契约见 [API实体知识](syscap_codec-Api.md)；新增API规范见 [api-conventions.md](api-conventions.md)。

## 场景：系统部件比对PCID与RPCID判定应用兼容性

| 子维度 | 内容 |
|---|---|
| 需求描述 | 安装/分发前判定目标设备能力是否满足应用所需。设计时需先确定三件事：调用方身份（系统部件，external_deps 引入）、输入形态（字符串格式）、比对失败分支的处置策略 |
| 涉及API | 共享库编解码API.ComparePcidString；共享库编解码API.FreeCompareError；SysCap主列表数据契约（能力名→位图映射） |
| 用法骨架 | 见下方代码块；用法佐证 `test/unittest/common/syscap_codec_test.cpp` 的 ComparePcidString 用例 |
| 约束检查点 | 输入必须是字符串格式pcid与rpcid（二进制须先经 CLI 或 DecodeRpcidToStringFormat 转换）；返回 E_APIVERSION 与 E_SYSCAP 可按位或组合；result 用毕必须 FreeCompareError 释放；E_ERROR 是**比对失败**（输入问题），与"不满足要求"（E_APIVERSION/E_SYSCAP）语义不同，不得混处理 |
| 常见错误 | 把 E_ERROR 当作"能力不满足"处理 → 误判安装结果；只处理了单一边返回值（漏 E_APIVERSION|E_SYSCAP 组合分支）→ 缺失能力清单丢失 |

```cpp
#include "syscap_interface.h"

// BUILD.gn: external_deps = [ "syscap_codec:syscap_interface_shared" ]

CompareError result = { nullptr, 0, 0 };
int32_t ret = ComparePcidString(pcidString, rpcidString, &result);
switch (ret) {
    case E_OK:
        // 设备满足应用全部要求
        break;
    case E_APIVERSION:            // API版本不足：result.targetApiVersion 为所需版本
        break;
    case E_SYSCAP:                 // 缺失能力：result.missSyscapNum 条，result.syscap[] 列表
        break;
    case E_APIVERSION | E_SYSCAP:  // 两者皆缺
        break;
    case E_ERROR:                  // 输入/格式错误，不是"不满足"
    default:
        break;
}
FreeCompareError(&result);
```

## 场景：设备侧应用查询系统能力（JS/ETS）

| 子维度 | 内容 |
|---|---|
| 需求描述 | 应用运行时判断设备是否支持某系统能力再走特性分支。设计时需先确定：运行时形态（JS走NAPI模块 / ETS走Taihe）、异步边界（Promise）、返回解析方式 |
| 涉及API | NAPI与Taihe设备侧查询.querySystemCapabilities；返回值结构参考共享库编解码API（字符串格式能力集合） |
| 用法骨架 | 见下方代码块；NAPI实现佐证 `napi/napi_query_syscap.cpp`（Promise/回调双模式），IDL源头 `taihe/syscap/idl/ohos.systemCapability.taihe` |
| 约束检查点 | 无需权限声明；Taihe面仅在 support_jsapi 且标准系统可用；失败走 reject（key does not exist），不得假设始终成功；d.ts 契约以跨仓 interface/sdk_c 为准（本仓不改 d.ts） |
| 常见错误 | 以为同步接口而同步解析 → 未挂 then/catch；直接修改 Taihe 生成产物 → 下次构建被覆盖 |

```js
import systemCapability from '@ohos.systemCapability';

// Promise 模式（NAPI 与 Taihe 均支持）
systemCapability.querySystemCapabilities()
    .then((caps) => {
        // caps: 字符串格式的能力集合，解析后判断目标能力
    })
    .catch((err) => {
        // "key does not exist"：设备侧能力数据不可用
    });
```

## 场景：宿主机生成与校验pcid/rpcid产物

| 子维度 | 内容 |
|---|---|
| 需求描述 | 产品集成/CI流水线生成 .sc 能力产物，或核验既有产物兼容性。设计时需先确定：操作对象（pcid产品侧 / rpcid应用侧）、格式方向（json↔sc、sc→string）、比对模式 |
| 涉及API | CLI工具syscap_tool.命令行接口；SysCap主列表数据契约（syscap_check.py 一致性检查） |
| 用法骨架 | 见下方命令序列；打印信息佐证 `src/main.c` 的 PrintHelp |
| 约束检查点 | -e/-d 决定 json↔sc 方向，-s 切换字符串格式；-C 比对时输入为 pcid 文件 + rpcid（文件或字符串）；产物命名固定（产品名.sc / rpcid.sc / 同名.json）；Windows 产物须 MinGW `_POSIX_` 分支构建；macOS 产物必须 macOS 宿主构建 |
| 常见错误 | 未指定 -o 输出目录导致产物散落当前目录；给共享库传二进制内存块期望字符串结果（应先 `DecodeRpcidToStringFormat` 或 CLI 转换）；枚举变更后未跑 `tools/syscap_check.py` 一致性即发布 .sc → 位图错位 |

```bash
# 产品pcid编码：json -> <产品名>.sc
syscap_tool -P -e -i product_input.json -o ./out_dir

# rpcid解码：rpcid.sc -> rpcid.json
syscap_tool -R -d -i rpcid.sc -o ./out_dir

# 比对设备pcid与应用rpcid（字符串格式）
syscap_tool -C -i pcid.sc -i rpcid.sc

# syscap主列表一致性检查（改动 syscap_define.h 后必跑）
python3 tools/syscap_check.py -p <ohos_root> -t component_codec
```
