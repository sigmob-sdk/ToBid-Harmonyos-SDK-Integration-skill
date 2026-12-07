# SDK、渠道与初始化

## 依赖与构建配置

应用模块（一般为 entry）的 `oh-package.json5` 添加 `@tobid/adsdk`，再按后台实际配置添加官方 Adapter。远程版本选已确认兼容且可获取的版本；本地 HAR 使用相对于该配置文件的 `file:./libs/实际包名.har`。**Demo 的 `file:../adsdk` 等路径只用于拥有对应源码模块的工程**，不要给外部应用照抄。

项目根 `.ohpmrc` 合并仓库配置，保留宿主已有源及认证信息：

```ini
registry=https://ohpm.openharmony.cn/ohpm/,https://ohpm.sigmob.com/repos/ohpm
```

当前官方包与枚举：

| 渠道 | Adapter 包名 | TBType.Adn |
|---|---|---|
| 华为 | `@tobid/huawei_adapter` | `huawei`（25） |
| 穿山甲 | `@tobid/csj_adapter` | `csj`（13） |
| 优量汇 | `@tobid/gdt_adapter` | `gdt`（16） |
| 快手 | `@tobid/kuaishou_adapter` | `kuaishou`（19） |
| GroMore | `@tobid/gromore_adapter` | `gromore`（22） |

不要因 `TBType.Adn` 包含其他枚举，就宣称对应官方 Adapter 已可用。当前官聚 Adapter 自带渠道 SDK 依赖，不要求业务重复引入；若业务已直接集成渠道，核对版本冲突。CSJ/GroMore 共用 `@csj/openadsdk`，避免重复或不同版本。

动态加载的官方 Adapter **无需手动 import 或调用注册 API**。必须在应用模块 `build-profile.json5` 的 `buildOption.arkOptions.runtimeOnly.packages` 中声明与依赖键完全一致的 Adapter 包名。以下仅演示选择优量汇的构建配置；其他渠道按实际添加，不用把所有渠道都装入：

```json5
{
  "buildOption": {
    "arkOptions": {
      "runtimeOnly": {
        "packages": ["@tobid/gdt_adapter"]
      }
    }
  }
}
```

字节码 HAR 按 SDK 接入文档要求，在工程级 `build-profile.json5` 的 `app.products` 对应产品配置中确认 `buildOption.strictMode.useNormalizedOHMUrl: true`（以目标 DevEco 配置 schema 为准）。不要覆盖宿主整个配置。执行依赖安装与同步；升级 HAR 时先排除旧依赖缓存，**不要默认删除 lockfile 或清全局缓存**。

release 包也必须验证 Adapter 可动态加载；按目标 SDK/渠道要求保留必要导出和类名，不以关闭全部混淆作为长期方案。错误 `800040` 优先查依赖、runtimeOnly、实际打包及混淆，不通过补副作用 import 掩盖问题。

## 权限与隐私

在 `src/main/module.json5` 合并 `requestPermissions`：

- 必需：`ohos.permission.INTERNET`。
- OAID/跟踪：`ohos.permission.APP_TRACKING_CONSENT`，按隐私同意与系统权限流程申请。
- 网络：`ohos.permission.GET_NETWORK_INFO`；WiFi：`ohos.permission.GET_WIFI_INFO`，仅在实际需求时配置。
- 定位：`ohos.permission.APPROXIMATELY_LOCATION`。传感器：`ohos.permission.ACCELEROMETER`。震动：`ohos.permission.VIBRATE`。持久化：`ohos.permission.STORE_PERSISTENT_DATA`。这些只按启用渠道、互动能力和当前平台要求添加。
- 运行时授权权限补齐 reason、usedScene、资源字符串和申请逻辑。不要复制 Demo 全量权限。

**用户未同意隐私政策前，不启动聚合或渠道 SDK，不请求广告，也不因“前置初始化”绕过同意流程。** 配置文件声明不等于用户已授权。用户拒绝/撤销时按宿主合规流程停止相关采集/请求，不以广告填充为由建议开启敏感能力。

需要限制采集时，继承 `ToBidCustomPrivacyController`，通过 builder 的 `customController(...)` 注入；核对 `isCanUseAppTrackingConsent/getDevOaid`、`isCanUseLocation/getLocation`、`isCanUseWifiState/getMacAddress` 的实际声明。不要伪造 OAID、MAC、经纬度。初始化模板把控制器作为可选参数，在 `build()` 之前注入。

未成年、年龄、个性化和程序化推荐按下面的枚举配置，不要传布尔值。程序化开关不等同于系统跟踪授权。`openPrivacyView()` 要在初始化成功后调用。

| 方法 | 参数 | 取值 |
|---|---|---|
| `setAdult` | `TBType.Age` | `adult = 0`（默认），`child = 1` |
| `setUserAge` | `number` | 用户真实年龄 |
| `setPersonalizedAdvertising` | `TBType.PersonalizedAdvertising` | `on = 0` 开启，`off = 1` 关闭。`on` 不是 1 |
| `setProgrammaticRecommend` | `boolean` | `true` 允许（默认），`false` 禁止 |

```typescript
import { TBType, ToBidAdSDK, ToBidCustomPrivacyController } from '@tobid/adsdk';

class HostPrivacyController extends ToBidCustomPrivacyController {
  isCanUseAppTrackingConsent(): boolean {
    return false;
  }

  getDevOaid(): string | undefined {
    return undefined;
  }
}

export function applyPrivacyChoices(isChild: boolean, allowPersonalized: boolean,
  allowProgrammatic: boolean): void {
  const age: TBType.Age = isChild ? TBType.Age.child : TBType.Age.adult;
  ToBidAdSDK.setAdult(age);
  const personalized: TBType.PersonalizedAdvertising = allowPersonalized ?
    TBType.PersonalizedAdvertising.on : TBType.PersonalizedAdvertising.off;
  ToBidAdSDK.setPersonalizedAdvertising(personalized);
  ToBidAdSDK.setProgrammaticRecommend(allowProgrammatic);
}
```

## 初始化与前置初始化

使用 assets 中的初始化模板，在用户同意后、取得真实 `common.UIAbilityContext` 时调用并等待 Promise。可从 UIAbility 生命周期传入 `this.context`；页面侧使用目标 UIContext 提供的安全获取方式，不写 `getContext(this) as ...`。需要限制采集时，把 `ToBidCustomPrivacyController` 实例作为最后一个参数传入，模板会在 `build()` 之前调用 `customController(...)`。

配置 `SDKConfigBuilder.appId(...).debug(...).build()` 后 `await ToBidAdSDK.init(context, config)`；成功且 `getInitState() === TBType.InitState.complete` 才可 load。正式环境 debug=false。维护宿主的初始化状态/Promise，防止多个广告入口同时初始化。

**前置初始化是可选优化，不是 SDK 可用的前提**：构造显式类型 `TBSDKConfigure[]`，每项为 `adnId`、渠道 `appId`、可选 `appKey`，传给 `preInitConfigures(...)`，再调用聚合 init。参数必须与 ToBid 后台一致。未配置的渠道首次命中时按需初始化。

某渠道的策略一旦成功返回，SDK 会把瀑布流里的渠道 `appId` / `appKey` 写入本地缓存。下次进程里，同一个 `adnId` 的前置初始化优先用这份缓存，不再用本次传入的 `preInitConfigures`。更换渠道应用参数后，只改调用代码可能不生效。当前没有对接入方公开的清缓存接口，不要自行编造清理方法。

- 不在业务侧额外调用渠道 init/start，不把 ToBid AppId 填入渠道 appId。
- CSJ/GroMore 同时配置时，共用 SDK 初始化，当前实现优先 GroMore、CSJ 复用结果。
- `AdNetworkInitListener` 要完整实现 `onNetworkInitBefore(channelId, instance?)`、`onNetworkInitSuccess(channelId)`、`onNetworkInitFailed(channelId, error)`；绑定在 builder 上，监听同时覆盖前置与按需初始化。
- 不假定 before 一定触发，不在回调中执行耗时任务，不强转不透明的 `instance?: Object`。
- 聚合初始化成功不等于所有渠道成功，更不等于必有填充；分别观测各渠道回调和广告加载结果。
- **当前源码在聚合状态 error 时再次 init 会直接拒绝**；不要无限自动重试或自行写入内部状态。渠道 init 失败后再次命中可重试，是另一个层次。目标 SDK 升级后重新核对重试策略。
