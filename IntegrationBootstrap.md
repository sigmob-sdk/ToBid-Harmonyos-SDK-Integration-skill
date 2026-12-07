# 初始化模板

这是 ArkTS 示例。仅复制下方代码块内容，在宿主工程中保存为 `IntegrationBootstrap.ets`；不要复制 Markdown 标题或代码围栏。按目标 SDK 版本核对依赖，并替换业务配置。

```typescript
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import {
  AdNetworkInitListener, SDKConfig, SDKConfigBuilder,
  TBSDKConfigure, TBType, ToBidAdSDK, ToBidCustomPrivacyController
} from '@tobid/adsdk';

class IntegrationNetworkListener implements AdNetworkInitListener {
  onNetworkInitBefore(channelId: number, instance?: Object): void {
    console.info('ToBid channel init before: ' + channelId.toString());
  }

  onNetworkInitSuccess(channelId: number): void {
    console.info('ToBid channel init success: ' + channelId.toString());
  }

  onNetworkInitFailed(channelId: number, error: BusinessError): void {
    console.error('ToBid channel init failed: ' + channelId.toString() +
      ', code=' + error.code.toString() + ', message=' + error.message);
  }
}

// 宿主只在用户同意隐私政策后调用；调用方须处理 Promise 拒绝并禁止广告加载。
// channelConfigures 传 [] 表示不启用前置初始化，而非不支持渠道。
// privacyController 在 build() 之前注入；不限制采集时传 undefined。
export async function initializeToBid(
  context: common.UIAbilityContext,
  tobidAppId: string,
  channelConfigures: TBSDKConfigure[],
  debugEnabled: boolean,
  privacyController?: ToBidCustomPrivacyController
): Promise<void> {
  if (tobidAppId.trim().length === 0) {
    throw new Error('ToBid AppId must not be empty');
  }
  if (ToBidAdSDK.getInitState() === TBType.InitState.complete) {
    return;
  }
  const builder: SDKConfigBuilder = new SDKConfigBuilder()
    .appId(tobidAppId)
    .debug(debugEnabled)
    .preInitConfigures(channelConfigures)
    .adNetworkListener(new IntegrationNetworkListener());
  if (privacyController !== undefined) {
    builder.customController(privacyController);
  }
  const config: SDKConfig = builder.build();
  await ToBidAdSDK.init(context, config);
}
```
