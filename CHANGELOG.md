# Windows 维护版改动历史

[README](README.md) · [English](CHANGELOG_EN.md)

按 `codex/local-main` 的发布版本记录改动。上游状态核对至 2027-01-01，「已合并」表示改动已进入上游 `main`，不代表上游已发布。

## [v1.6.9](https://github.com/morty6688/LiteNote/releases/tag/v1.6.9) · 2027-01-01

- 「关于轻签」新增维护者说明，分别提供维护分支和上游项目链接。

[完整代码对比](https://github.com/morty6688/LiteNote/compare/v1.6.8...v1.6.9)

## [v1.6.8](https://github.com/morty6688/LiteNote/releases/tag/v1.6.8) · 2027-01-01

- 拖动清单时实时显示蓝色边缘和中心参考线。横纵方向独立判断，相距 5 个逻辑像素以内时吸附，窗口保持原尺寸。
- 粉色数字显示 128 个逻辑像素以内的相邻间距。把清单拖到另外两张之间可同时比较两侧间距，接近等距时轻微吸附。按住 Alt 可自由移动。 [#29](https://github.com/SeaZhusp/LiteNote/issues/29)

上游 PR [#45](https://github.com/SeaZhusp/LiteNote/pull/45) · [完整代码对比](https://github.com/morty6688/LiteNote/compare/v1.6.7...v1.6.8)

## [v1.6.7](https://github.com/morty6688/LiteNote/releases/tag/v1.6.7) · 2027-01-01

- Windows 清单缩放时按同侧边缘的屏幕坐标对齐，参考线贯穿两张清单。拖动标题栏只对齐位置。 [#29](https://github.com/SeaZhusp/LiteNote/issues/29)

上游 PR [#45](https://github.com/SeaZhusp/LiteNote/pull/45) · [完整代码对比](https://github.com/morty6688/LiteNote/compare/v1.6.6...v1.6.7)

## [v1.6.6](https://github.com/morty6688/LiteNote/releases/tag/v1.6.6) · 2027-01-01

- 进度条支持自定义颜色、跟随优先级和调节背景不透明度，提供实时预览和恢复默认。默认蓝色，背景不透明度为 16%。
- 备注和删除按钮默认不占位，悬停或键盘导航时显示。右键菜单顶部可调进度，普通和专注模式均显示进度条。[#34](https://github.com/SeaZhusp/LiteNote/issues/34)
- 同步上游 [#43](https://github.com/SeaZhusp/LiteNote/pull/43)。文本导出时，缺少完成时间的已完成待办按更新时间显示和排序。

上游 PR [#44](https://github.com/SeaZhusp/LiteNote/pull/44) · [完整代码对比](https://github.com/morty6688/LiteNote/compare/v1.6.5...v1.6.6)

## [v1.6.5](https://github.com/morty6688/LiteNote/releases/tag/v1.6.5) · 2026-12-21

- 「已完成按周分组」下方根据开关状态说明按周或按天排序的规则。「按优先级自动排序」下方始终说明进行中待办的置顶和拖动规则。 [#41](https://github.com/SeaZhusp/LiteNote/pull/41)
- 修复重启后从顶部菜单恢复隐藏清单时可能卡住的问题。顶部菜单和托盘恢复清单时会尽量避开挡住标题栏的其他清单。
- 托盘「退出」直接请求关闭应用，无需等待后台窗口操作。
- 清单编辑、提醒操作、置顶和专注模式在后台读写数据库。等待写锁时仍可操作其他窗口和托盘。背景图片的文件操作和编码也移到后台。
- 每张清单独立处理显示和隐藏请求，窗口操作最多等待 15 秒。合并重复的托盘刷新，窗口位置和大小改在正常退出时统一保存。
- 修复深色和毛玻璃主题下两段排序说明文字颜色不一致的问题。

已合入上游 · 2026-12-31 · [#42](https://github.com/SeaZhusp/LiteNote/pull/42) · [完整代码对比](https://github.com/morty6688/LiteNote/compare/v1.6.4...v1.6.5)

## [v1.6.4](https://github.com/morty6688/LiteNote/releases/tag/v1.6.4) · 2026-12-20

- 设置中的「已完成按周分组」默认开启，每周从周一到周日，最近一周在前。开启优先级排序后，整周按优先级从高到低排列，同级按完成时间倒序。关闭优先级排序后，组内只按完成时间倒序。

已合并 · 2026-12-21 · [#41](https://github.com/SeaZhusp/LiteNote/pull/41)

## [v1.6.3](https://github.com/morty6688/LiteNote/releases/tag/v1.6.3) · 2026-12-20

- 已完成列表也支持「按优先级自动排序」。各时间组内最近完成的日期在前，同一天内优先级高的在前，同级按完成时间倒序。关闭后仅按完成时间倒序。

已合并 · 2026-12-21 · [#41](https://github.com/SeaZhusp/LiteNote/pull/41)

## [v1.6.2](https://github.com/morty6688/LiteNote/releases/tag/v1.6.2) · 2026-12-12

| 改动 | 上游 PR | 状态 |
| --- | --- | --- |
| 点击桌面或切换窗口时，取消待办选中高亮，收起从行内图标或右键菜单打开的「备注与进度」面板。 | [#40](https://github.com/SeaZhusp/LiteNote/pull/40) | 已合并 · 2026-12-21 |
| 窗口失焦时收起顶部清单菜单、移动待办或删除清单时的下拉框、设置下拉框和「稍后提醒」菜单。对话框和提醒窗口保持打开。 | [#40](https://github.com/SeaZhusp/LiteNote/pull/40) | 已合并 · 2026-12-21 |
| 新建或重命名清单时，窗口失焦后自动提交非空名称并收起菜单。未填写新清单名称时直接收起，提交失败时保留输入和错误提示。 | [#40](https://github.com/SeaZhusp/LiteNote/pull/40) | 已合并 · 2026-12-21 |

[完整代码对比](https://github.com/morty6688/LiteNote/compare/v1.6.1...v1.6.2)

## [v1.6.1](https://github.com/morty6688/LiteNote/releases/tag/v1.6.1) · 2026-12-11

这是首个 Windows 维护版，以下改动以上游 v1.6.0 为基准。

| 改动 | 上游 PR | 状态 |
| --- | --- | --- |
| 在完整模式下，可将进行中或已完成的待办拖到另一个清单窗口。 | [#36](https://github.com/SeaZhusp/LiteNote/pull/36) | 已合并 · 2026-12-21 |
| 专注模式和置顶快捷键仅在清单窗口获得焦点时生效。修复解绑置顶快捷键后意外触发打印的问题。 | [#38](https://github.com/SeaZhusp/LiteNote/pull/38) | 已合并 · 2026-12-21 |
| 在「设置 → 常规」调整优先级圆环粗细，为四档优先级选择预设色或自定义颜色。WebDAV 同步外观设置和恢复默认的操作。 | [#39](https://github.com/SeaZhusp/LiteNote/pull/39) | 已合并 · 2026-12-21 |
| 固定设置选项卡的点击位置，矮窗口可滚动到设置底部，下拉菜单根据可用空间展开。 | [#39](https://github.com/SeaZhusp/LiteNote/pull/39) | 已合并 · 2026-12-21 |
| 窗口失焦时自动关闭待办右键菜单。 | [#40](https://github.com/SeaZhusp/LiteNote/pull/40) | 已合并 · 2026-12-21 |
| 支持按优先级自动排序，也可以拖动置顶状态和优先级相同的待办调整顺序。 | [#28](https://github.com/SeaZhusp/LiteNote/pull/28) | 已合并 · 2026-12-07 |
| 恢复多显示器上的清单位置，重启或退出专注模式后保留手动调整的窗口尺寸。 | [#30](https://github.com/SeaZhusp/LiteNote/pull/30) | 已合并 · 2026-12-07 |
| WebDAV 按设备保存快照，双向合并待办、清单和删除记录，并与兼容的 Android 端同步清单显隐。保存改动或切回轻签时尝试同步。 | [#32](https://github.com/SeaZhusp/LiteNote/pull/32) | 已合并 · 2026-12-07 |
| 新待办在按 Enter 或移开焦点后保存，空白草稿自动丢弃。使用输入法选字时可继续编辑。 | [#32](https://github.com/SeaZhusp/LiteNote/pull/32) | 已合并 · 2026-12-07 |
| 矮窗口中的清单菜单可以滚动，底部的「新建清单」入口保持可见。 | [#33](https://github.com/SeaZhusp/LiteNote/pull/33) | 已合并 · 2026-12-07 |

多显示器位置修复最初通过 [#21](https://github.com/SeaZhusp/LiteNote/pull/21) 合并，随后由 [#22](https://github.com/SeaZhusp/LiteNote/pull/22) 回退。上表记录的是经 [#30](https://github.com/SeaZhusp/LiteNote/pull/30) 恢复并完善的版本。

[完整代码对比](https://github.com/SeaZhusp/LiteNote/compare/v1.6.0...morty6688:v1.6.1)

## 上游基线 · [v1.6.0](https://github.com/SeaZhusp/LiteNote/releases/tag/v1.6.0) · 2026-12-01

| 改动 | 上游 PR | 状态 |
| --- | --- | --- |
| 支持同时打开多个命名清单，可从托盘创建、显示或删除清单。 | [#26](https://github.com/SeaZhusp/LiteNote/pull/26) | 已合并 · 2026-11-30 |
