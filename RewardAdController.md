# 激励视频控制器模板

这是 ArkTS 示例。仅复制下方代码块内容，在宿主工程中保存为 `RewardAdController.ets`；不要复制 Markdown 标题或代码围栏。按目标 SDK 版本核对依赖，并替换业务配置。

```typescript
import { BusinessError } from '@kit.BasicServicesKit';
import {
  TBAdInfo, TBAdLoadListener, TBError, TBReward, TBRewardAdInteractionListener,
  TBRewardVideoAd, TBType, ToBidAdSDK
} from '@tobid/adsdk';

// 由业务实现失败提示、关闭后处理，以及服务端校验/幂等奖励发放。
// onLoaded 只表示本次 loadAd 成功；自动预加载走 onAutoLoaded，二者不要混用。
export interface RewardAdEvents {
  onLoaded(): void;
  onAutoLoaded(): void;
  onFailed(error: BusinessError): void;
  onAutoLoadFailed(error: BusinessError): void;
  onClosed(): void;
  onValidReward(adInfo: TBAdInfo, reward: TBReward): void;
}

export class RewardAdController implements TBAdLoadListener, TBRewardAdInteractionListener {
  private ad: TBRewardVideoAd;
  private events: RewardAdEvents;
  private loading: boolean = false;
  private destroyed: boolean = false;

  constructor(placementId: string, events: RewardAdEvents) {
    const request: TBType.AdRequest = { placementId: placementId };
    this.ad = new TBRewardVideoAd(request);
    this.events = events;
    this.ad.loadListener = this;
    this.ad.interactionListener = this;
  }

  load(): void {
    if (this.destroyed || this.loading) {
      return;
    }
    const state: TBType.InitState = ToBidAdSDK.getInitState();
    if (state !== TBType.InitState.complete) {
      this.events.onFailed(this.notReadyError(state));
      return;
    }
    this.loading = true;
    this.ad.loadAd();
  }

  show(options?: TBType.AdDisplayOptions): boolean {
    if (this.destroyed || !this.ad.ready()) {
      return false;
    }
    if (options === undefined) {
      this.ad.showAd();
    } else {
      this.ad.showAd(options);
    }
    return true;
  }

  destroy(): void {
    if (this.destroyed) {
      return;
    }
    this.destroyed = true;
    this.loading = false;
    this.ad.destroy();
  }

  onAdDidLoad(): void {
    this.loading = false;
    if (!this.destroyed) {
      this.events.onLoaded();
    }
  }

  onAdLoadError(error: BusinessError): void {
    this.loading = false;
    if (!this.destroyed) {
      this.events.onFailed(error);
    }
  }

  onAdDidAutoLoadSuccess(): void {
    if (!this.destroyed) {
      this.events.onAutoLoaded();
    }
  }

  onAdDidAutoLoadError(error: BusinessError): void {
    if (!this.destroyed) {
      this.events.onAutoLoadFailed(error);
    }
  }

  onAdShow(adInfo: TBAdInfo): void {}
  onAdClick(adInfo: TBAdInfo): void {}
  onSkipped(adInfo: TBAdInfo): void {}
  onAdWillClose(adInfo: TBAdInfo): void {}

  onAdShowError(error: BusinessError): void {
    if (!this.destroyed) {
      this.events.onFailed(error);
    }
  }

  onAdClose(adInfo: TBAdInfo): void {
    if (!this.destroyed) {
      this.events.onClosed();
    }
  }

  onRewardArrived(adInfo: TBAdInfo, reward: TBReward): void {
    if (!reward.isRewardValid || this.destroyed) {
      return;
    }
    // 这里能转到业务，说明 destroy() 还没拆掉监听。
    // 页面关闭后若奖励可能晚到，先不要调用 destroy()。
    this.events.onValidReward(adInfo, reward);
  }

  private notReadyError(state: TBType.InitState): BusinessError {
    let message: string = 'ToBid SDK is not initialized';
    if (state === TBType.InitState.initializing) {
      message = 'ToBid SDK is still initializing';
    } else if (state === TBType.InitState.error) {
      message = 'ToBid SDK init is in error state';
    }
    return new TBError(800010, message);
  }
}
```
