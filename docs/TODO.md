# TODO

> 待办事项清单。勾选格式：`- [ ]` 未完成 / `- [x]` 已完成。
> 每项任务如有实现计划，在子项中以链接形式引入 `docs/plan/` 下的计划文档。
> 各段落内条目按计划时间从先到后排列。

## 进行中

（暂无）

## 已知问题（Bug）

> 已确认、暂不修复的缺陷。修复时移入 `## 进行中`，补实现计划与分支信息。

- [ ] [Fix] 未对 powershell 工具做权限适配
  - 详情：[docs/issues/20261107-powershell-not-gated.md](issues/20261107-powershell-not-gated.md)
  - 状态：⏸ 已知，暂不修（2026-11-07）

- [ ] [Fix] 快捷键冲突检测区分修饰键顺序（`ctrl+alt+x` 与 `alt+ctrl+x` 是同一物理键，却会被双双注册）
  - 详情：[docs/issues/20261110-025156-shortcut-modifier-order-clash.md](issues/20261110-025156-shortcut-modifier-order-clash.md)
  - 调研报告：[docs/reports/20261203-081327-pi-keybinding-duplicate-shortcuts.md](reports/20261203-081327-pi-keybinding-duplicate-shortcuts.md)
  - 状态：⏸ 已知，暂不修（2026-11-10 登记；2026-12-03 修复实现已整体废弃并搁置，计划见 [docs/plan/20261110-025747-shortcut-modifier-order-clash.md](plan/20261110-025747-shortcut-modifier-order-clash.md)）

## 已完成

- [x] [Refactor] 移除 `alt+t` 思考强度循环快捷键（思考强度交还 pi 原生；`shortcuts.cycleThinking` 不再生效但旧配置静默兼容）
  - 实现计划：[docs/plan/20261109-1559-remove-thinking-cycle-shortcut.md](plan/20261109-1559-remove-thinking-cycle-shortcut.md)
  - 分支：`refactor/remove-thinking-cycle-shortcut`（自 `fix/wrap-around-selector` 最新提交 `9f02f60` 切出）
  - 状态：✅ 完成（2026-11-09）——418 个测试全绿（新增 4 例）；产物 90,798 B / 31,474 B gzip，三道构建门禁全过；已由用户实机 `pi -ne -e ./dist/index.js` 手动验收通过

- [x] [Feature] 支持自定义快捷键（`shortcuts` 配置段；默认保持 `shift+tab` / `alt+t` / `alt+i` 不变）
  - 实现计划：[docs/plan/20260829-2239-configurable-shortcuts.md](plan/20260829-2239-configurable-shortcuts.md)
  - 分支：`feat/configurable-shortcuts`（已提交，未推送远程，待用户推到 fork）
  - 状态：✅ 编码实现完成，新增 12 个测试全部通过（Windows 基线上既有的 24 个失败与本次改动无关，已用基线对照确认）

- [x] [Refactor] 彻底移除 model-profile 功能（切权限模式不再切换模型与思考强度；v3.0.0）
  - 实现计划：[docs/plan/20261007-1840-remove-model-profiles.md](plan/20261007-1840-remove-model-profiles.md)
  - 分支：`feat/remove-model-profiles`（自 `feat/configurable-shortcuts` 最新提交 `d038ffc` 切出）
  - 状态：✅ 编码实现完成，298 个测试全部通过（含修复一个在 pi 会话内跑套件时暴露的 mode-inherit 测试隔离问题）；待推送远程（fork + origin）

- [x] [Build] 插件代码打包压缩：pi 改为加载单文件 `dist/index.js`（零转译，22 个 TS → 1 个 bundle）
  - 实现计划：[docs/plan/20261007-2115-dist-bundle.md](plan/20261007-2115-dist-bundle.md)
  - 分支：`feat/dist-bundle`（自 `feat/remove-model-profiles` 最新提交 `ce4cd4d` 切出）
  - 状态：✅ 编码完成，307 个测试全部通过（新增 `dist.test.ts` 9 项产物守卫）；产物 83,197 B / gzip 28,994 B，三道构建门禁全过；待提交推送

- [x] [Feature] 所有权限门禁的选项列表末尾追加「No, and tell the agent what to do differently」（UI 沿用原有选择器，仅加选项）
  - 实现计划：[docs/plan/20261030-0401-permission-feedback-dialog.md](plan/20261030-0401-permission-feedback-dialog.md)
  - 分支：`feat/permission-feedback-dialog`（已提交 `381cc67`）
  - 状态：✅ 已完成（新增 `permission-feedback.ts` + 单测 11 例；三处门禁集成测试 14 例；转发协议零改动）

- [x] [Fix] 权限选择器首尾循环导航（首项 ↑ 回末项 / 末项 ↓ 回首项；改用 `SelectList` 自绘选择器，计划批准对话框同步循环）
  - 实现计划：[docs/plan/20261107-0330-wrap-around-selector.md](plan/20261107-0330-wrap-around-selector.md)
  - 分支：`fix/wrap-around-selector`（已提交 `93f3fd1`）
  - 状态：✅ 已完成（新增 `permission-selector.ts` + 15 例单测；5 处门禁迁移到 custom 选择器入口并补回绕集成用例；352 个测试全绿）

- [x] [Feature] 新增只读（咨询）模式：只读权限 + 无计划流水线（写入工具移出工具集、allow 规则不可放宽、bash 复用只读白名单、扩展工具默认拒绝 + `allowPlugins` 插件级放行、子代理继承）
  - 实现计划：[docs/plan/20261107-0847-readonly-mode.md](plan/20261107-0847-readonly-mode.md)
  - 分支：`feat/readonly-mode`（自 `dsh-78b2c2c9-3206` 最新提交 `1433f5e` 切出，该提交含本计划文档）
  - 状态：✅ 编码完成，396 个测试全部通过（新增 `readonly-plugins.test.ts` 18 例 + 集成 20 例 + 配置/继承/提示 6 例，共 44 例）；产物已重建 89,157 B / 30,980 B gzip，三道构建门禁全过；待实机验收与提交

- [x] [Refactor] 模式循环顺序改为 `ask → readonly → plan → auto → bypass`（排序依据由「权限从紧到松」改为「无人干预下的自主度」；仅改顺序与文案，门控零变化）
  - 实现计划：[docs/plan/20261109-0855-mode-cycle-order.md](plan/20261109-0855-mode-cycle-order.md)
  - 分支：`refactor/mode-cycle-order`（自 `fix/wrap-around-selector` 最新提交 `b891232` 切出）
  - 状态：✅ 编码完成，402 个测试全部通过（新增 `mode cycle order` 段 6 例 + 修正既有首跳用例 1 例）；产物已重建 89,351 B / 30,989 B gzip，三道构建门禁全过；待实机验收与提交

- [x] [Feature] 权限模式支持逆序循环（可选反向快捷键 `shortcuts.cycleModeReverse`，默认关闭不告警；双向对称环绕；只加快捷键、不新增切换命令；新增只读 `/mode-hotkeys` 查看快捷键及注册状态）
  - 实现计划：[docs/plan/20261109-1301-reverse-mode-cycle.md](plan/20261109-1301-reverse-mode-cycle.md)
  - 分支：`feat/reverse-mode-cycle`（自 `fix/wrap-around-selector` 最新提交 `b055648` 切出）
  - 状态：✅ 完成（414 个测试全绿，新增 12 例；产物 91,576 B / 31,731 B gzip，三道构建门禁全过）；已由用户实机手动验收通过（2026-11-09）；待用户手动提交
