# 广告类型与生命周期

所有请求使用 `TBType.AdRequest`：必填 `placementId: string`；可选 `userId`、`options: Record<string, string>`、`adWidth/adHeight`（vp）。不要把像素、屏幕宽度和 vp 混用。`AdRequest.adCount` 在当前 5.1.0 没有读取点，不要靠它控制原生条数。所有监听在 load 前绑定；避免同实例并发 load，失败不无限紧循环重试。

全屏类型使用 `loadAd → 加载成功 → ready() → showAd`；`ready()` 是瞬时状态，仍要处理展示失败。`showAd` 可传显式类型 `TBType.AdDisplayOptions`，其中 `sceneId` 必须是后台配置的场景，`sceneDesc` 为可选描述。场景曝光统计另有 `ToBidAdSDK.sceneExpose(sceneId, sceneName)`，不要把它当成 `showAd` 的替代参数。

## 1. 激励视频

- 类：`TBRewardVideoAd`；加载：`TBAdLoadListener`。
- 交互：`TBRewardAdInteractionListener`，必需 `onAdShow`、`onAdShowError`、`onAdClick`、`onSkipped`、`onAdWillClose`、`onAdClose`、`onRewardArrived`。
- 可选 `TBAdVideoListener`：`onVideoPlayStart`、`onVideoAdComplete`、`onVideoPlayError`、`onProgressUpdate`；确认签名后完整实现。
- `onRewardArrived(adInfo: TBAdInfo, reward: TBReward)` 的 `isRewardValid` 才代表有效奖励；不能在关闭、倒计时或视频完成时发奖。用非空有效交易 ID 或服务端业务单幂等处理；不要用空字符串作为所有用户共享的去重键。
- 有服务端奖励校验要求时，先确认渠道及后台要求，再用 `AdRequest.options` 透传约定字段，不编造 S2S 参数名。
- 平台可能启用自动预加载；复用实例并实现 `onAdDidAutoLoadSuccess?`/`onAdDidAutoLoadError?`。自动加载成功只表示下一次可展示，不要在关闭回调里再 `new` 一个广告对象。
- [RewardAdController.md](../assets/RewardAdController.md) 是完整非 UI 模板。业务实现其 `RewardAdEvents`：首次加载走 `onLoaded`/`onFailed`，自动预加载走 `onAutoLoaded`/`onAutoLoadFailed`。`show` 接收 `TBType.AdDisplayOptions`。SDK 未到 `InitState.complete` 时 `load` 会回调 `onFailed`（本地 `800010`），加载中或已销毁则不再重复回调。
- `destroy()` 会拆掉 SDK 监听。页面关闭后如果奖励还可能晚到，先保留控制器；`onValidReward` 只在 `destroy()` 之前能转到业务。确认奖励已处理，或确认本次不会发奖后，再销毁。

## 2. 插屏

- 类：`TBInterstitialAd`；`loadListener: TBAdLoadListener`。
- `interactionListener: TBInterstitialAdInteractionListener` 只包含 `onAdShow`、`onAdShowError`、`onAdClick`、`onSkipped`、`onAdClose`。
- **没有 `onRewardArrived` 和 `onAdWillClose`**；不要把激励监听类直接替换名字当成插屏实现。
- 在业务自然停顿点展示；关闭、失败后恢复业务。`destroy()` 跟随实际所有者生命周期，不在 load 成功后立即销毁。

## 3. 开屏

- 类：`TBSplashAd`；加载回调仍为 `TBAdLoadListener`。
- 交互 `TBSplashAdInteractionListener`：`onAdShow`、`onAdShowError`、`onAdClick`、`onSkipped`、`onAdClose`、`onAdCounterZero`、`onBottomBrandView` 必需；`getBottomBrandViewHeight?` 可选。
- `onBottomBrandView(adInfo): TBNodeModel | undefined` 不定制时返回 undefined。`getBottomBrandViewHeight?` 的返回值是底部品牌区高度，单位 vp，用来从广告区域里扣掉这一段。产品口径是广告可视区域通常不低于屏高约 75%。接口注释里「品牌高度本身大于等于屏高 75%」不要照做，否则品牌区会几乎占满屏幕。也可使用已导出的 `SplashBottomViewHelper`。定制节点时核对真实类型和渲染周期。
- 二选一：`loadAdAndShow()` 自动展示；或 `loadAd()` 成功并 ready 后 `showAd()`。**不要自动展示后又手动 show**。`loadWaterfall()` 仅拉策略，不代表素材可展示。
- 配置业务等待上限（由产品确认，不固定所有应用都是 3 秒）。用一个幂等 `finish` 状态统一关闭、跳过、load/show 失败和超时的跳转；清理计时器，退出时销毁，忽略晚到加载成功，不能跳转首页后再弹开屏。

## 4. 原生（模板与自渲染）

- `TBNativeAdLoader` 返回 `TBNativeAd[]`。条数传给 `loadAd(count)`，`count` 默认 1。不要把条数写进 `AdRequest.adCount`。当前 5.1.0 里 `loadAd(count)` 只写入内部 `RequestAttr.loadCount`，策略请求的 `ad_count` 仍走 `NetworkAttribute.adCount ?? 1`，而这条字段没有被赋值。因此不要承诺一次 load 会按 `count` 返回多条；升级 SDK 后先核对这条链路是否已经接通。
- `TBNativeAdLoaderListener` 的四个方法都必须实现：`onAdDidLoad(ads)`、`onAdLoadError(error)`、`onAdDidAutoLoadSuccess(ads)`、`onAdDidAutoLoadError(error)`。
- 每个返回的广告设置 `interactListener: TBNativeAdInteractListener`，完整实现 `onRenderSuccess(adInfo,width,height)`、`onRenderFail(adInfo,error)`、`onAdShow`、`onAdClick`、`onAdClose`。不要把曝光等同于 load 成功。视频和负反馈另有可选的 `videoListener`、`dislikeListener`，需要时按公开声明整套实现。
- 尺寸都用 vp。自渲染必须设置 `adHeight`；模板渲染可以把 `adHeight` 设为 `0`，表示高度自适应。改尺寸后重建 Loader 和请求。
- **先判断 `getRenderType()` 与 `TBType.RenderType`**：`template` 使用 `TBNativeAdComponent` 挂载，不能指望 `data()` 返回素材；`render_self` 读取 `data()`，仍放在 `TBNativeAdComponent` 框架中，builder 负责自己的素材布局。这套枚举只用于渲染分支，不能拿去当过滤字段 `renderType` 的值。
- 再用 `getNativeType()` 区分 `TBType.NativeType.feedAd` 与 `drawAd`。Draw 没有请求高度时，组件会用屏高兜底。
- 自渲染广告根节点必须是 builder 内容内已挂载的实际容器，不是外层 `TBNativeAdComponent`。在根容器 `onAppear` 后注册：`registerViewForInteraction(rootId, uiContext, clickViewIds, creativeViewIds)`。四个参数均需提供；无创意热区传 `[]`，但两类点击区域不能同时为空。
- 需要补注册时使用 `applyRegisterViewForInteraction(uiContext, rootId)`。不要只在 `aboutToAppear` 注册尚不存在的渲染节点。快手自渲染会在补注册里直接返回，点击由 SDK 绑到子节点；仍按统一方式调用，不要把「没进入渠道注册」当成失败后再改一套调用。
- 广告列表中的根节点、CTA 和媒体区域 ID 全局唯一；CTA 使用 Row/Stack + Text，避免 Button 自带手势与渠道手势冲突。视频播放区域不盲目注册点击热区。
- 按素材要求展示广告标识。下载类合规信息用 `getComplianceInfo()`，返回值可能是 `undefined`。必要时使用 `TBNativeMediaComponent`、`TBAdLogoComponent`，先核对参数。
- 模板关闭走 `onAdClose`。自渲染关闭按钮由开发者绘制；负反馈弹窗用 `showDislikeDialog(uiContext)`。关闭或 dislike 后先从列表移除 UI，再销毁对应广告。页面退出时清理保留的广告和 Loader；保留预加载时不反复重建 Loader。单次条数按业务控制，常见不超过 3，不把推荐值当强制 SDK 上限。

## 5. 横幅

- 用 `TBBannerAdLoader` 加载，返回 `TBBannerAd[]`；不是全屏 `showAd()` 模式。
- `TBBannerAdLoaderListener` 四个必需方法：`onAdDidLoad(ads)`、`onAdLoadError(error)`、`onAdAutoRefreshSuccessed(ads)`、`onAdAutoRefreshFailed(error)`。**Successed 的拼写就是当前 API**，不要擅自改为 Success 或使用原生的自动加载方法名。
- 每个 `TBBannerAd.interactListener` 为 `TBBannerAdInteractListener`，完整实现渲染成功、渲染失败、曝光、点击、关闭五个回调，参数同当前公开声明。
- 状态保存当前 `TBBannerAd`，在真实 ArkUI `build()` 中以 `TBBannerAdComponent({ bannerAd: ... })` 挂载；新刷新结果同时更新监听与状态。先判断数组非空，不能用 `ads[0]!`。
- `adWidth/adHeight` 按后台及宿主容器设置 vp 尺寸；修改尺寸后重建 Loader 和请求参数。
- 关闭时移除视图并销毁 Loader 以停止刷新；页面退出同样清理，不能只隐藏容器让刷新请求持续运行。

## 渠道能力边界与扩展

聚合层提供五种广告类型，不意味着所有渠道都支持所有原生形态。当前 CSJ/GDT/GroMore/华为导出五种格式的 Adapter；快手导出激励、插屏、开屏、原生，**没有独立 BannerAdAdapter 导出**。是否可通过原转等方式混出，需核实后台、目标适配器和渠道能力，不承诺快手原生横幅或未核实的视频形态。

原转自定义模板不是普通原生接入的必需项：先确认后台启用和业务确有需要。实现 `TBCustomTemplateListener`（`customNativeAdViewWrapBuilder` 与 `orientationLock`）后，统一在首次 `loadAd()` 或 `loadAdAndShow()` **之前**赋给相应广告对象或 Loader 的 `customTemplateListener`。横幅没有 `showAd()`：必须在 Loader 首次加载前绑定，因为加载结果生成时会把监听复制到返回的 `TBBannerAd`；仅在加载成功后、组件挂载前修改 Loader，不会自动更新已有广告对象的监听。当前全屏类型也支持在 `showAd()` 前更新监听，但这只是类型特定能力，不能替代加载前绑定的统一接入要求。节点 `TBNodeModel` 的 `wrap` 与 `nodeController` 两条实现路径二选一，`args` 属于内层 `TBWrappedBuilder`，不能平铺在 `TBNodeModel` 顶层。涉及 Object 转换的旧文档示例不要照抄；目标类型无法安全建模时先核对声明再实现。自定义渠道适配器开发不属于本 Skill 的默认范围。
