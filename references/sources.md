# 依据与维护索引

## 官方在线文档

[ToBid 接入文档总入口](https://doc.sigmob.com/tobid/200/) 是媒体未持有本地文档时的查阅入口。主动选择 **HarmonyOS** 章节，不混用 Android/iOS 接口；从以下页面开始，再根据目标渠道、广告类型及高级功能按需沿目录查阅：

- [HarmonyOS SDK 接入配置](https://doc.sigmob.com/tobid/2150/)：环境要求、仓库/HAR、SDK/Adapter 依赖与 runtimeOnly。
- [HarmonyOS 初始化说明](https://doc.sigmob.com/tobid/2151/)：聚合初始化、配置及监听接口。
- [HarmonyOS 第三方广告网络配置](https://doc.sigmob.com/tobid/2153/)：各官方渠道依赖与动态加载配置。

2026-10-30 已实际读取上述三个直达页面的正文，不只是导航目录。本次访问中，目录中的 `/index` 地址直接请求返回了站点首页，而以上以 `/` 结尾的地址能读取正确正文；优先使用已验证的直达链接，后续若站点路由变化则从总入口重新定位。每次查阅仍应检查标题和正文，HTTP 请求成功不等于读到了目标文档。

在线页面会更新，先核对是否适用于目标 SDK；页面中出现 `5.1.0` 不证明它是最新可获取的发布版本。用户指定版本的资料、在线说明、目标公开声明不一致时，说明差异并以目标 SDK 的实际签名校准。无法访问或未读取到正文时明确告知，结合随附参考与目标 SDK 声明继续；仅对无法确认的关键项请媒体提供对应页面内容或声明，不要求媒体必须持有本仓库源码，不虚构在线结论。

## 本地参考快照

本 Skill 于 2026-10-30 根据 `tobid_sdk_ohos` 仓库当前文件核对，SDK 与五个官方 Adapter 的源码包版本为 5.1.0；这是参考快照，不证明相同版本已在远程仓库发布。以下均为 **SDK 仓库相对路径**，不是要求接入方拥有的目录；Skill 被带到外部应用后仍可使用其随附参考和模板。

| 能力 | 对外文档 | 当前 Demo / 配置 |
|---|---|---|
| 基础集成 | `ReadMe/HarmonyOS/SDK接入配置/README.md` | `entry/oh-package.json5`、`entry/build-profile.json5`、`entry/src/main/module.json5`、根 `build-profile.json5` |
| 渠道 | `ReadMe/HarmonyOS/第三方广告网络配置说明/README.md` | 各 `tobid_*_adapter/oh-package.json5` 与 `Index.ets` |
| 初始化/隐私 | `ReadMe/HarmonyOS/初始化说明/README.md`、`ReadMe/HarmonyOS/高级设置/隐私设置/README.md` | `entry/src/main/ets/ads/initialized/Index.ets`、`DemoPrivacyController.ets`、`AdNetworkListener.ets`（后两项与初始化入口同目录） |
| 前置初始化 | `ReadMe/HarmonyOS/高级设置/前置初始化/README.md` | `entry/src/main/ets/viewModels/PreInitSdkViewModel.ets` |
| 激励/插屏/开屏 | `ReadMe/HarmonyOS/广告类型/激励视频/README.md`、`插屏广告/README.md`、`开屏广告/README.md`（后两项同广告类型目录） | `entry/src/main/ets/ads/rewardVideoAd/`、`interstitialAd/`、`splashAd/`（后两项同 ads 目录） |
| 原生 | `ReadMe/HarmonyOS/广告类型/原生广告/README.md` | `entry/src/main/ets/ads/nativeAd/` |
| 横幅 | `ReadMe/HarmonyOS/广告类型/横幅广告/README.md` | `entry/src/main/ets/ads/bannerAd/BannerAdDemoPage.ets` |
| 过滤 | `ReadMe/HarmonyOS/高级设置/广告过滤/README.md` | `entry/src/main/ets/utils/FilterUtils.ets`、`entry/src/main/ets/viewModels/AdFilterViewModel.ets` |
| 自定义分组 | `ReadMe/HarmonyOS/高级设置/自定义流量分组/README.md` | `entry/src/main/ets/utils/CustomGroupUtils.ets`、`entry/src/main/ets/viewModels/GroupToolHelper.ets` |
| 预置策略 | `ReadMe/HarmonyOS/高级设置/预置分组/README.md` | 初始化入口、`entry/src/main/resources/rawfile/preGroup/` |
| 原转模板/错误 | `ReadMe/HarmonyOS/高级设置/原转自定义模板/README.md`、`ReadMe/HarmonyOS/错误码/README.md` | `entry/src/main/ets/component/adViews/DemoCustomTemplateListener.ets` |

类型最终依据：`adsdk/Index.ets` 公开导出、`adsdk/src/main/ets/core/initizlized/{SDKConfig,ToBidAdSDK}.ets`、`core/listeners/AdNetworkInitListener.ets`、`core/ads/alisteners/`、`core/ads/bannerAd/classes/`、`modules/models/public/TBSDKConfigure.ets`、`constants/TBTypes.ets`（未写 adsdk 前缀的项均相对 `adsdk/src/main/ets/`）。

已知差异，接入时不要沿用：

- 自定义分组、预置策略文档残留 `ToBidAdSDK.start()`，当前公开入口实际为 init。
- 错误码表 800040 的旧建议包含 import 适配器，当前官聚接入使用依赖 + runtimeOnly + 内置懒加载。
- Demo 与部分文档含 `as`、模板字符串和零散 UI 片段，不符合本项目采用的保守 ArkTS 生成规则；只能参考行为，不能原样复制。
- 初始化说明泛称失败可重试，但当前 `ToBidAdSDK.init` 在 error 状态会直接拒绝；不要生成无效重试循环。
- `TBType.AdRequest.adCount` 当前没有读取点。原生条数的公开入口是 `TBNativeAdLoader.loadAd(count)`，且 5.1.0 尚未把该 count 写入策略请求的 `ad_count`。
- 过滤字段 `renderType` 是瀑布流 `render_type`（`1` 为原转）。Demo 过滤下拉把 0/1 标成模板/自渲染，不要沿用。`TBType.RenderType` 只用于 `getRenderType()`。
- 开屏接口注释把底部品牌区高度写成需大于等于屏高 75%。对外开屏文档的口径是广告可视区域通常不低于屏高约 75%，品牌区高度是被扣减的 vp。

升级 SDK 时同时复核接口、监听必填项、渠道依赖与格式能力、过滤/分组语义、预置生效条件及以上已知差异，再更新模板。
