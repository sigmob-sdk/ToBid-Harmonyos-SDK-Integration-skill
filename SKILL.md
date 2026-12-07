---
name: tobid-harmonyos-sdk-integration
description: 指导 HarmonyOS NEXT 应用接入 ToBid 聚合广告 SDK，包括接入条件核对、SDK 与渠道依赖、隐私合规、初始化与渠道前置初始化、激励视频/插屏/开屏/原生/横幅广告、过滤和流量分组；根据对外接入文档及 Demo 生成符合 ArkTS 规范的接入代码。用于应用接入或迁移，不用于修改聚合引擎或开发渠道适配器。
---

# ToBid HarmonyOS 聚合 SDK 接入

帮助应用开发者完成接入，而不是把 SDK 仓库的 Demo、调试工具和内部实现整体搬入业务工程。使用中文解释，按实际选择的广告类型和渠道最小化修改。

## 1. 先确认必要条件

先检查已有工程与用户提供的信息；只追问缺失项，不重复询问可从工程确定的信息。**在修改依赖或生成具体版本的接入代码前，先明确 SDK 目标版本和本次目标渠道**：

- **已有工程**：读取依赖声明、锁文件及可用 HAR 元数据，区分声明的版本范围与实际解析版本，列出当前 SDK/Adapter 版本和已安装渠道；确认本次保留、升级、新增或移除哪些，而不是把已有依赖直接当成目标。
- **新接入或信息不完整**：主动向媒体确认目标 ToBid SDK 版本、远程依赖或本地 HAR 接入方式、需要集成的渠道及广告类型。用户已明确的选择直接采用；缺失或有歧义的项集中询问。
- **未指定版本**：核实可获取且与宿主、目标渠道兼容的已发布版本后提出建议并取得确认；无法核实时标为待确认，不把参考快照 `5.1.0` 当成最新版，不静默升级现有版本。
- **渠道确认后**：核对目标版本对应的 Adapter 与渠道 SDK 依赖兼容性。分别记录后台配置渠道、工程实际集成渠道和前置初始化渠道；前置初始化只是优化子集，不能由该列表推断全部接入渠道。不默认安装全部渠道，也不自动移除已有渠道。

随后核对以下必要条件：

- ToBid 应用已经创建，具有有效 **ToBid AppId**，与当前应用包名、平台、后台状态相符。
- 每种目标广告类型已有对应 **ToBid placementId**，归属于该 AppId；确认所需场景 sceneId（可选）。不要拿渠道代码位 ID 当 ToBid 广告位 ID。
- 已确定使用的渠道；渠道应用、广告位已创建并配置到 ToBid 后台瀑布流，AppId/AppKey（渠道要求时）、代码位、竞价方式及广告类型一致。
- HarmonyOS NEXT，API 12+、DevEco Studio 5.0+ 为当前文档基线；实际 SDK/HAR 的编译 SDK 要求、目标工程兼容配置仍须核对。确认 Stage 模型、ArkTS、可用的 `UIAbilityContext`。
- 有可获取的 SDK/Adapter 版本或 HAR、仓库网络权限、可测试设备及用户隐私同意流程。
- 明确首屏等待预算、广告入口、奖励校验方式（激励场景）、是否需要过滤、应用级/广告位级/实例级分组或预置策略。

缺少真实 ID 时，可以给出明确标注的接入模板，但不得编造 ID、套用 Demo 测试 ID，或宣称已完成可投放接入。AppId/placementId 按字符串保存；不索取签名私钥、仓库令牌等无关秘密。

## 2. 选择可信依据

本 Skill 基于当前仓库的 5.x 接口整理；**不把版本号当成永久最新版**。

1. 对外文档决定面向接入方的用法；Demo 核实完整调用时序；目标 SDK 的公开导出与类型声明决定实际可编译签名。**官方在线文档入口：[ToBid 接入文档](https://doc.sigmob.com/tobid/200/)**。用户提供了目标版本文档时优先核对该资料；媒体没有本地接入文档时，不要求其先准备文档，而是主动读取官方 HarmonyOS 对应章节：从 [SDK 接入配置](https://doc.sigmob.com/tobid/2150/)、[初始化说明](https://doc.sigmob.com/tobid/2151/) 和 [第三方广告网络配置](https://doc.sigmob.com/tobid/2153/) 开始，再按本次广告类型与高级功能继续查阅。具体入口与访问注意事项见 [sources.md](references/sources.md)。确认页面正文属于 HarmonyOS 且适用于目标 SDK，不把网站列出的示例版本当成最新发布版。若当前环境无法访问、只返回首页或未读到目标正文，应明确说明，使用本 Skill 随附参考与目标 SDK 声明继续核对；仅对仍不明确的关键接口或版本，请媒体补充对应资料，不编造文档结论。
2. 当前仓库路径与逐功能对照见 [sources.md](references/sources.md)。在其他应用仓库使用时，先阅读本 Skill 的自包含参考；有目标 SDK 声明时再校准，不依赖本机绝对路径或 SDK 源码存在。
3. 文档、Demo 与声明不一致时，指出差异并采用目标版本可用接口。当前聚合入口为 `ToBidAdSDK.init(context, config)`，不是 `ToBidAdSDK.start()`；广告就绪检查为 `ready()`，不是猜测的 `isReady()`。
4. **不要原样复制文档/Demo 的 `as`、模板字符串、非空断言或不完整组件片段**；按 [ArkTS 规则](references/arkts-and-verification.md) 重写。

## 3. 按需执行接入

- SDK/渠道依赖、runtimeOnly、权限、初始化、前置初始化、隐私：读 [setup-and-init.md](references/setup-and-init.md)。初始化模板见 [IntegrationBootstrap.md](assets/IntegrationBootstrap.md)。
- 五种广告类型、回调、原生渲染、生命周期与奖励：读 [ad-formats.md](references/ad-formats.md)。完整的非 UI 激励控制器模板见 [RewardAdController.md](assets/RewardAdController.md)。
- 过滤、三层自定义分组、预置策略：读 [filters-and-groups.md](references/filters-and-groups.md)。三者并非同一能力，不能互相替代。
- 写或改 `.ets` 前读 [arkts-and-verification.md](references/arkts-and-verification.md)；如果环境具备 `arkts-grammar-standards` 或 `arkui-knowledge`，分别按语法和 UI 任务加载，但不能依赖它们一定存在。

执行顺序：核对必要条件 → 按需依赖和权限 → 用户同意后的初始化 → 初始化成功 → 请求前的分组与过滤 → 设置全部必要监听 → load → ready/渲染 → 展示/奖励/关闭 → 释放。前置初始化列表与隐私控制器必须在聚合 init 前构建。预置路径必须在首次广告请求前设置。

不要导入 Demo 的 `App`、`GlobalContext`、`Constants`、设置页、Mock 请求拦截器、自定义测试适配器、测试工具或发布脚本。不要自动打开日志、发布产物或上传应用。保留宿主已有页面、状态管理和隐私方案。

## 4. 交付与验收

交付必要条件的已确认/待补齐项、最小文件改动、关键调用时机、目标渠道和广告类型、验证结果与未验证项。生成示例必须有 import、命名类型、必需回调及所属类/组件，不能把无法独立编译的 UI 片段当成完整 `.ets` 文件。

实际检查：初始化成功前不 load；每个渠道 init 与实际命中情况；五种类型按所选范围覆盖成功、失败、关闭和销毁；激励去重与校验；原生点击/曝光；横幅刷新停止；开屏超时只跳转一次；过滤条件命中和清理；三层分组生效与覆盖；release 包动态 Adapter 可加载。

本次随附代码的实际验证范围见 [validation.md](references/validation.md)。

以 DevEco/Hvigor 的 ArkTS 编译结果判定语法与类型通过，不能用 TypeScript 编译、正则扫描或 Skill 元数据检查代替。没有运行编译或真机验证时明确说明，不承诺“零语法错误”或真实填充。
