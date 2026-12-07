# 过滤、自定义分组与预置策略

## 广告过滤：命中即剔除

在 `loadAd()` 前添加 `WaterfallFilter`。构造参数是 **ToBid placementId 生效范围**，实例过滤器也必须与当前对象的广告位一致。

```typescript
import { TBRewardVideoAd, TBType, ToBidAdSDK, WaterfallFilter } from '@tobid/adsdk';

export function configureRewardFilter(ad: TBRewardVideoAd, placementId: string): void {
  // 仅清理该实例旧规则；不会清理全局规则。
  ad.removeFilter();
  const filter: WaterfallFilter = new WaterfallFilter(placementId);
  filter.equalTo(TBType.FilterKey.channelId, TBType.Adn.gdt);
  filter.lessThan(TBType.FilterKey.ecpm, 100);
  ad.addFilter(filter);
}

export function replaceGlobalFilter(placementId: string): void {
  // 此函数应由全局规则管理者调用，不能误删其他业务为该广告位设置的规则。
  ToBidAdSDK.removeFilterWithPlacementId(placementId);
  const filter: WaterfallFilter = new WaterfallFilter(placementId);
  filter.equalTo(TBType.FilterKey.channelId, TBType.Adn.kuaishou);
  ToBidAdSDK.addFilter(filter);
}

export function excludeOriginalToNative(ad: TBRewardVideoAd, placementId: string): void {
  ad.removeFilter();
  const filter: WaterfallFilter = new WaterfallFilter(placementId);
  // 瀑布流 render_type：0 是渠道自身形态，1 是原转。不要改用 TBType.RenderType。
  const originalToNative: Object = 1;
  filter.equalTo(TBType.FilterKey.renderType, originalToNative);
  ad.addFilter(filter);
}
```

第一条示例只屏蔽“优量汇且 eCPM 低于 100 分”的广告源。**同组条件 AND，`or()` 新建组，组间 OR；`and()` 为空操作，不创建括号或改变优先级**。多个过滤器任一命中即剔除，不是白名单保留逻辑。

- 支持 key：`channelId`（TBType.Adn）、`placementId`（聚合位）、`adnId`（渠道代码位）、`bidType`（TBType.BidType）、`ecpm`、`subAdType`（TBType.AdType）、`renderType`。
- `renderType` 取的是瀑布流元素 `render_type`，不是 `TBType.RenderType`。`0` 表示渠道自身形态，`1` 表示原转。`TBType.RenderType.template` 的数值也是 1，但含义是原生模板渲染；拿它来过滤会误伤原转源。`TBType.RenderType.render_self` 是 2，对不上这个字段。过滤值先赋给 `Object` 再传入，避免把数字字面量直接塞进需要 `Object` 的参数。Demo 下拉里把 0 标成「模板渲染」、1 标成「自渲染」，与引擎含义不一致，不要照抄那两个文案。
- 操作符：`equalTo`、`greaterThan`、`lessThan`、`greaterThanOrEqualTo`、`lessThanOrEqualTo`、`.in(key, values)`、`or`。方法 `.in(...)` 与禁止的 `in` 运算符不同。
- **eCPM 单位为分**；值为 0 时所有 eCPM 条件不命中，避免竞价返回前误过滤。不能用 `< 底价` 去除未知零价源。竞价返回真实价格后会再次过滤；缺失字段不命中。
- 实例级先执行，全局后执行，**叠加而不是覆盖**。实例 `removeFilter()` 不取消全局过滤。
- 全局 `addFilter` 为追加，重复绑定会累积。更新规则由明确所有者按广告位移除后重建；`ToBidAdSDK.removeFilter()` 会清理全局所有广告位，不能随意调用。
- load 分发、竞价回调、ready/show 和兜底选择均可能过滤；加载中改规则不保证本次生效，使用请求前配置的稳定规则。
- 全部被过滤可返回 `800150`；结合 message、命中条件及 `show_filter` 观察，不能只当作渠道无填充。客户端只能删减源，不能补出后台没配的源。

## 自定义流量分组：用于策略匹配，不是客户端过滤

三个层级都使用 SDK 要求的 `Record<string, string>`。以下是完整非 UI 辅助函数，所有值显式为字符串，Record 字面量的 key 使用字符串字面量（不能照搬普通对象的未加引号 key）：

```typescript
import { TBRewardVideoAd, ToBidAdSDK } from '@tobid/adsdk';

export function setTrafficGroups(ad: TBRewardVideoAd, placementId: string): void {
  const appGroup: Record<string, string> = {
    'user_source': 'organic',
    'channel': 'huawei'
  };
  const slotGroup: Record<string, string> = {
    'experiment': 'group_a',
    'source': 'home'
  };
  const loadGroup: Record<string, string> = {
    'source': 'game_over',
    'vip': 'true'
  };
  ToBidAdSDK.initCustomGroup(appGroup);
  ToBidAdSDK.initCustomGroupWithPlacementId(slotGroup, placementId);
  ad.setCustomGroup(loadGroup);
}
```

- 应用级 `initCustomGroup` → `ext_options` / 打点 `custom_info`。
- 广告位级 `initCustomGroupWithPlacementId(value, placementId)` 与实例级 `setCustomGroup` → 合并进 `slot_group` / 打点 `ad_position_custom_info`。
- **只有广告位级与实例级同名 key 发生实例覆盖**。例中 slot_group 的 source 为 game_over，保留 experiment 与 vip。应用级独立存在，不被实例级屏蔽。
- 每个 setter 重复调用都是**整体替换对应层级**，不是追加；应用级空 Record 清空，广告位/实例层级要按目标实现确认空值清理语义。应用级设置由全局所有者管理，不能每个页面无意覆盖其他页面字段。
- 应用级建议 init 成功后、首次请求前设置；广告位/实例级在其 load 前配置。Demo 也会在 init 前恢复应用/广告位配置；关键是早于请求。实例分组在策略请求组装时读取，加载过程中再改不会影响已经发出的请求。
- 与后台约定 key、大小写、字符串值及字段层级；多条件需同时满足。检查 key trim、空 key 丢弃和两个埋点字段，不能只看客户端“已设置”日志。

## 预置分组：随包的首启策略，不是自定义 KV 分组

1. 从 ToBid 后台导出对应应用、广告位的真实明文策略 JSON，不手工编造瀑布流。
2. 放到应用模块 `src/main/resources/rawfile/preGroup/{placementId}.json`，每个位一份。根为 Waterfall，当前实现也兼容外层 waterfall 包装。
3. 首次广告请求前 `ToBidAdSDK.setPresetPlacementConfigPath('preGroup')`，只传 rawfile 下的相对目录，不带 `rawfile/` 或文件名。
4. 常规请求依次尝试预置 → 本地缓存 → 服务端；异步刷新只走服务端。预置仅在首次安装首启、该广告位本进程未使用、文件可解析时命中，否则静默降级。
5. 空路径被忽略，不是清空已有路径；不能承诺每次冷启动都走预置。
6. 后台策略变更后同步导出资源；验证首次安装情景，不只覆盖安装后重启。查看 `preGroup HIT/SKIP/MISS`、`FINAL_SOURCE=preGroup`，重点排查目录和广告位文件名。
