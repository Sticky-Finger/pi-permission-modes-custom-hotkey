# 快捷键冲突检测区分修饰键顺序（同一物理键可被注册两次）

> 状态：**已知，暂不修复（已搁置）**（2026-12-03：曾实现并通过 429 个测试，因与 pi 本体语义漂移而整体废弃）
> 记录日期：2026-11-10 02:51:56（UTC）
> 关联：可配置快捷键（[20260829-2239-configurable-shortcuts.md](../plan/20260829-2239-configurable-shortcuts.md)）、反向模式循环（[20261109-1301-reverse-mode-cycle.md](../plan/20261109-1301-reverse-mode-cycle.md)）、已搁置的修复计划（[20261110-025747-shortcut-modifier-order-clash.md](../plan/20261110-025747-shortcut-modifier-order-clash.md)）、pi 本体调研报告（[20261203-081327-pi-keybinding-duplicate-shortcuts.md](../reports/20261203-081327-pi-keybinding-duplicate-shortcuts.md)）

## 问题

插件判断「两个快捷键是不是同一个键」用的是**原始字符串比较**，只做了 `trim + 小写`：

- `config.ts:58` `normalizeShortcutKey()`：`key.trim().toLowerCase()`，不重排修饰键；
- `index.ts:1452-1454` 冲突检测：`otherKey === key` 直接比字符串。

而 pi 的匹配器是**修饰键顺序无关**的：`node_modules/@earendil-works/pi-tui/dist/keys.js:603` 的 `parseKeyId()` 按 `+` 切开后，只用 `parts.includes("ctrl" / "alt" / "shift" / "super")` 判定修饰键、取最后一段当主键。因此 `ctrl+alt+x` 与 `alt+ctrl+x` 在 pi 眼里是同一个键，在插件眼里却是两个不同的键。

> 版本补充（2026-12-03 调研）：pi 1.5.1 把 `parseKeyId()` 改为**前缀剥离**（`packages/tui/src/keys.ts:870`），顺序仍然无关，但重复修饰键、尾随修饰键改为直接非法；两版差异见[调研报告](../reports/20261203-081327-pi-keybinding-duplicate-shortcuts.md) §8。

实测（`@earendil-works/pi-tui` 的 `matchesKey`）：

```
modifyOtherKeys ESC[27;7;120~  → ctrl+alt+x: true, alt+ctrl+x: true, alt+x: false
kitty CSI-u      ESC[120;7u   → ctrl+alt+x: true, alt+ctrl+x: true
```

## 影响

- 配置 `cycleMode: "ctrl+alt+x"` + `cycleModeReverse: "alt+ctrl+x"`（或反之）时，两者都会被注册——「not registered (same as cycleMode)」的警告**不会触发**，用户以为两个键都在。
- pi 只派发其中一个（扩展快捷键在编辑器里按注册顺序**首个匹配即返回**，见 `interactive-mode.ts:2422`），于是后注册的那个永远轮不到——不会「一次切两格」，但会静默失效。
- 同一物理键存在多种合法写法，`/mode-hotkeys` 表格与页脚提示会**按用户写的顺序原样回显**（`index.ts:1363` `formatShortcutKey()` 不重排修饰键），`Ctrl+Alt+X` 与 `Alt+Ctrl+X` 显示不一致，容易让用户误以为是两个不同的键。
- （`isUnsafeShortcutKey()` 不受影响：它的拒绝列表里全是 ≤ 1 个修饰键的键，无顺序可换。）

## 复现

1. `~/.pi/agent/permission-modes.json` 写入：

   ```json
   { "shortcuts": { "cycleMode": "ctrl+alt+x", "cycleModeReverse": "alt+ctrl+x" } }
   ```

2. `/reload`（或重启 pi）；
3. `/mode-hotkeys`：两行都显示 `active`，没有冲突提示；
4. 按一次 <kbd>Ctrl+Alt+X</kbd>：只有一个方向生效（后注册的那个静默失效）。

当前用户本机配置 `"cycleModeReverse": "alt+ctrl+x"` 与 `"cycleMode": "alt+x"` 不冲突，只是显示顺序为 `Alt+Ctrl+X`，功能正常。

## 修复方向（已搁置，未排期）

> 原计划：[20261110-025747-shortcut-modifier-order-clash.md](../plan/20261110-025747-shortcut-modifier-order-clash.md)（实现代码已全部废弃，计划文档仅作记录）
> 调研报告：[20261203-081327-pi-keybinding-duplicate-shortcuts.md](../reports/20261203-081327-pi-keybinding-duplicate-shortcuts.md)

曾落地的方案（已废弃）：在注册前把键规范化为固定顺序（`ctrl → alt → shift → super → 主键`）、冲突检测与显示统一使用规范化结果、补测试。放弃原因：

1. **pi 的键 id 语义自身在变**：0.84.4（本项目实际运行）用 `split("+")` + `parts.includes()`，1.5.1（当前源码）改成前缀剥离——`ctrl+ctrl+x`、`x+alt`、`ctrl++`、`ctrl+f1` 四类写法在两版之间结果不同，插件侧无论按哪版实现都会与另一版不一致；
2. **pi 不提供可复用的 API**：`parseKeyId` 私有、`KeyIdSchema` 在 `coding-agent` core 且未导出，只有 `Key`（主键白名单）可用；
3. **pi 本体也有同类缺陷**（扩展快捷键 Map 用小写原文、保留键比对用原样字符串、`getConflicts()` 无人调用、非法键静默丢弃），说明这是上游问题，插件侧修补属于跟随式复刻。

若日后重启，方向是：解析模型照抄 pi 1.5.1 的 `parseKeyId`（前缀剥离）、主键白名单用 `Object.values(Key)`、规范顺序用 `parseKey()` 的 `shift → ctrl → alt → super`、非法键给 `refused (unknown key)`。

## 重启条件

- pi 在 `@earendil-works/pi-tui` 公开 `normalizeKeyId()` / 键 id 校验器（上游采纳调研报告 §12 的建议）时；
- 或本项目升级到 pi ≥ 1.5.1 并稳定后，再评估是否需要插件侧规范化；
- 或用户反馈「快捷键配了不生效 / 一次按键切两格」且确认与修饰键顺序有关时。
