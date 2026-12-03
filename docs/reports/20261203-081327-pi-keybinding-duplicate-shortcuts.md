# 调研报告：pi 本体在快捷键重复判定上的缺陷

> 状态：**调研完成**（结论：pi 本体存在同类缺陷，且未公开「同一物理键」判定 API —— 插件无法依赖 pi，只能自己规范化）
> 调研日期：2026-12-03 08:13:27（UTC）
> 调研对象：`/media/wpw/D/ubuntu_docs/Codes/To-Study/pi`（pi monorepo，`@earendil-works/pi-tui` / `@earendil-works/pi-coding-agent` **1.5.1**，2026-11-09 发布）
> 运行对照版：本项目 `node_modules/@earendil-works/*` = **0.84.4**
> 关联：issue（[20261110-025156-shortcut-modifier-order-clash.md](../issues/20261110-025156-shortcut-modifier-order-clash.md)）、已搁置的修复计划（[20261110-025747-shortcut-modifier-order-clash.md](../plan/20261110-025747-shortcut-modifier-order-clash.md)）

## 0. 摘要

pi 的键 id 语义是**修饰键顺序无关**的（`ctrl+alt+x` ≡ `alt+ctrl+x`），但 pi 自己**所有**「两个键是不是同一个键」的判断都是**原样字符串比较**，因此同一个物理键可以：

| # | pi 侧缺陷 | 后果 | 位置 |
|---|---|---|---|
| 1 | 扩展快捷键注册表以**小写原文**为 Map 键 | 顺序变体占两条，派发时「首个匹配即返回」，第二条静默失效 | `core/extensions/runner.ts:680-719`、`modes/interactive/interactive-mode.ts:2422` |
| 2 | 内置保留键比对同样是原样字符串 | `tab+shift` 绕过 `shift+tab` 的保留判定（0.84.4 会劫持思考强度键，1.5.1 变成死键） | `core/extensions/runner.ts:98-140` |
| 3 | `KeybindingsManager.getConflicts()` 也是原样字符串，且 **coding-agent 从不调用它** | 用户永远看不到任何重复键提示 | `tui/src/keybindings.ts:217/250/286` |
| 4 | `keybindings.json` 里的非法键**静默丢弃**（无诊断） | `f120`、`中`、`x+alt` 等键无声消失，用户以为配好了 | `core/keybindings.ts:267-277`、`:352` |
| 5 | 校验用的 schema 与匹配器**大小写不一致** | `ctrl+pageup` 被 schema 丢弃，但 matcher 本来能匹配 | `core/key-id-schema.ts:6-16` vs `tui/src/keys.ts:870` |
| 6 | 显示层不规范化 | `/hotkeys` 按用户写的顺序原样回显，同一物理键显示成两种样子 | `interactive-mode.ts:7103` → `components/keybinding-hints.ts:17` |

并且 **pi 没有公开任何可用于「规范化 / 校验 / 同一物理键判定」的 API**：`parseKeyId` 是 `pi-tui` 内部函数，`KeyIdSchema` 在 `pi-coding-agent` 的 core 里且未从包入口导出，`pi-tui` 只导出 `Key`、`KeyId`、`matchesKey`、`parseKey`。

## 1. 调研方法

- 直接读 monorepo 源码（`packages/tui/src`、`packages/coding-agent/src`、`apps/p2/src`、`packages/coding-agent/schemas`），未安装任何依赖。
- 与已安装的 0.84.4 dist（`node_modules/@earendil-works/pi-tui/dist/keys.js` 等）逐条对照，确认「源码版本」与「实际运行版本」的语义差异。
- 依赖面核查：`packages/tui` 的第三方依赖只有 `get-east-asian-width`、`marked`、`marked-cjk-friendly`（`packages/tui/package.json:54-58`）；`@earendil-works/pi-tui` 是 workspace 包（`package.json:2-3`），所以 `npm install` 不会额外暴露任何键处理逻辑。

## 2. 缺陷一：扩展快捷键注册表按原样字符串去重

pi 的扩展快捷键流程是「`registerShortcut(key)` → 存进 `Map<KeyId, ExtensionShortcut>` → 启动时汇总 → 编辑器的 `onExtensionShortcut` 逐个 `matchesKey`」。

- 注册：`core/extensions/loader.ts:330-337` 只把字符串塞进 Map，**不做任何校验**（类型上是 `KeyId`，但那是编译期约束；运行时来自 `as KeyId` 强转）。
- 汇总：`core/extensions/runner.ts:680-719`，Map 键为 `key.toLowerCase()`：
  - 只在「与内置保留键字面相同」或「与其他扩展的键字面相同」时给 diagnostic；
  - `ctrl+alt+x` 与 `alt+ctrl+x` 字面不同 → 两条都进 Map，**没有任何警告**。
- 派发：`modes/interactive/interactive-mode.ts:2422-2436`：

  ```ts
  for (const [shortcutStr, shortcut] of shortcuts) {
      if (matchesKey(data, shortcutStr as KeyId)) {
          Promise.resolve(shortcut.handler(createContext()))...
          return true   // 首个匹配即返回
      }
  }
  ```

  `matchesKey` 对这两个字符串**都返回 true**（`parseKeyId` 顺序无关），所以只有 Map 里先出现的那条会执行，另一条永远轮不到。
- 显示：`interactive-mode.ts:7103` `/hotkeys` 用 `formatKeyText(key, { capitalize: true })` 原样回显，于是同一个物理键在 `/hotkeys` 里显示成两行（一行有效、一行死键），用户无从分辨。

0.84.4 的实现相同（`dist/core/extensions/runner.js:363-391`、`dist/modes/interactive/interactive-mode.js:1644`）。

## 3. 缺陷二：内置保留键比对也是原样字符串

`core/extensions/runner.ts:98-140`：`RESERVED_KEYBINDINGS_FOR_EXTENSION_CONFLICTS` 里的动作（含 `app.thinking.cycle` = `shift+tab`）会被建成 `Record<小写键字符串, {keybinding, restrictOverride}>`，扩展注册时用 `builtinKeybindings[key.toLowerCase()]` 查表。

于是 `tab+shift` 查不到 `shift+tab` 这一项 → 不被拦截：

- **0.84.4**：`parseKeyId("tab+shift")` 用 `split("+")` + `parts.includes()`，得到「主键 `tab` + shift」→ `matchesKey` 命中 `shift+tab` 的字节序列 → **扩展真的劫持了 pi 的思考强度循环键**，且没有诊断。
- **1.5.1**：`parseKeyId` 改成前缀剥离，`tab+shift` 残留 `+` → 返回 `null` → 永不匹配 → 变成一个**死键**，仍然没有诊断。

两种结局都不理想：一个是静默劫持，一个是静默失效。

## 4. 缺陷三：`getConflicts()` 存在但没人用，且同样是原样字符串

`packages/tui/src/keybindings.ts`：

- `:217` `normalizeKeys()` 只去掉**完全相同的**重复字符串；
- `:250-263` `userClaims` 是 `Map<KeyId, Set<Keybinding>>`，键是原字符串 → `ctrl+alt+x` 与 `alt+ctrl+x` 不会相撞；
- `:286` `getConflicts()` 返回上述结果。

更关键的是：**`coding-agent` 全仓没有任何地方调用 `getConflicts()`**（`grep getConflicts` 只命中 `tui/src/keybindings.ts` 与 `tui/test/keybindings.test.ts`）。也就是说，pi 的 `keybindings.json` 出现重复键时，用户**不会收到任何提示** —— 冲突检测能力存在于库里，却没有接到产品上。`tui/test/keybindings.test.ts:73` 的用例也只验证了「同一字符串」这一种情况。

## 5. 缺陷四：`keybindings.json` 的非法键静默丢弃

`core/keybindings.ts`：

- `:267` `const validateKeybindingValue = Compile(KeybindingValueSchema)`；
- `:269-277` `toKeybindingsConfig()`：`if (validateKeybindingValue.Check(binding)) config[key] = binding` —— **不合法就跳过，不报错、不警告**；
- `:352` `loadFromFile()` 直接返回清洗后的配置。

后果：`"app.interrupt": "f120"`、`"app.interrupt": "中"`、`"app.model.select": "x+alt"` 这类写法会被**无声删除**，对应动作静默退回默认键。用户看到的现象是「我改了 keybindings.json，pi 没反应」，且没有任何线索。

对比：同仓库的另一个前端 `apps/p2/src/tui/keybindings.ts:191-201` 把同一套正则复刻成 `isKeyId()`，并在 `:203` `sanitizeKeybindings()` 里**返回 `invalid[]` 报告被丢弃的键** —— 说明「报告」是可行且已被采用的范式，只是主程序没做。

## 6. 缺陷五：schema 与 matcher 大小写不一致

- 校验（`core/key-id-schema.ts:6-16`，权威副本 `packages/coding-agent/schemas/keybindings.schema.json:379`）用 `Object.values(Key)` 拼白名单，**大小写敏感**，只接受 `pageUp` / `pageDown`；
- 匹配（`tui/src/keys.ts:870` `parseKeyId` 第一行 `keyId.toLowerCase()`）**大小写不敏感**，`switch` 分支是 `case "pageup"`。

因此 `"app.interrupt": "ctrl+pageup"` 会被 schema 丢弃（用户以为生效），而 `matchesKey(data, "ctrl+pageup")` 本来能匹配。同一套语义在两处实现里不一致。

## 7. 缺陷六：显示层不规范化

`components/keybinding-hints.ts:17-27` 的 `formatKeyText()`（`/hotkeys`、页脚提示、`/help` 都用它）只做「按 `/` 拆多键、按 `+` 拆片段、首字母大写、macOS `alt`→`option`」，**不重排修饰键**。所以 `alt+ctrl+x` 与 `ctrl+alt+x` 在 UI 里是两种写法，进一步掩盖了「它们是同一个键」这个事实。

## 8. 版本漂移：0.84.4 vs 1.5.1（`parseKeyId` 两代实现）

| 键 id | 0.84.4（本项目实际运行） | 1.5.1（当前源码） |
|---|---|---|
| `ctrl+alt+x` / `alt+ctrl+x` | 同一个键 | 同一个键 |
| `ctrl+ctrl+x` | 等价 `ctrl+x`（`parts.includes` 天然去重） | **非法**（`if (modifiers.has(modifier)) return null`） |
| `x+alt` | 主键变成 `"alt"` + alt 修饰 → 死键 | **非法**（残留 `+`） |
| `ctrl++` / `+` | 主键为空 → `null` → 死键 | **合法**（`key.includes("+") && key !== "+"` 例外） |
| `ctrl+f1` | `if (modifier !== 0) return false` → 死键（`dist/keys.js:888`） | 走 Kitty 序列匹配 → 可用（`src/keys.ts:1217-1227`） |

方向是收敛到「前缀修饰键 + 禁止重复 + 主键必须在白名单内」，但**已经发布的 0.84.4 与源码语义不同**，任何依赖 pi 行为的插件都必须自己承担这一层差异。

## 9. 缺陷七（API 面）：pi 没有公开可用的判定/规范化工具

| 能力 | pi 是否公开 |
|---|---|
| 主键白名单 | ✅ `Key`（`pi-tui` 导出，33 符号 + 24 特殊键含 `f1`–`f12`） |
| 键 id → 结构化解析（`parseKeyId`） | ❌ 私有函数（`tui/src/keys.ts:870`） |
| 键 id 校验（`KeyIdSchema`） | ❌ 在 `coding-agent/src/core/` 内，**未从包入口导出**（`src/index.ts` 不含 keybindings），且依赖 `typebox` |
| 键 id 规范化（顺序） | ❌ 任何版本都没有 |
| 「同一物理键」判定 | ❌ 任何版本都没有（pi 自己也是字符串比较） |
| 显示格式化 | ❌ `formatKeyText` 在 `coding-agent` 的 UI 目录内，未导出 |

`apps/p2` 作为仓库内另一个前端，直接**复制**了 `KeyIdSchema` 的正则（`apps/p2/src/tui/keybindings.ts:191`）—— 侧面证明「外部无法复用，只能复刻」。

## 10. 复现

**A. 扩展快捷键顺序变体（pi 本体，与任何插件无关）**

1. 两个扩展分别 `pi.registerShortcut("ctrl+alt+x", …)` 与 `pi.registerShortcut("alt+ctrl+x", …)`；
2. 启动后 `/hotkeys` → `**Extensions**` 表里出现两行，键分别显示为 `Ctrl+Alt+X` 与 `Alt+Ctrl+X`；
3. 按下 <kbd>Ctrl+Alt+X</kbd>：只有先注册的那个 handler 执行，另一个永远不触发；
4. 启动日志/诊断里没有任何冲突提示。

**B. 保留键绕过（0.84.4 与 1.5.1 表现不同）**

1. `~/.pi/agent/keybindings.json` 写入 `{"app.model.select": "tab+shift"}`；
2. 0.84.4：`/hotkeys` 显示 `app.model.select` = `Tab+Shift`，按 <kbd>Shift+Tab</kbd> 打开模型选择器（思考强度循环被劫持），无警告；
3. 1.5.1：该键被当作非法键静默丢弃，`app.model.select` 退回默认 `ctrl+l`，同样无警告。

**C. 非法键静默消失**

1. `~/.pi/agent/keybindings.json` 写入 `{"app.interrupt": "f120"}` 或 `{"app.interrupt": "ctrl+pageup"}`；
2. 启动后 `/hotkeys` 显示 `app.interrupt` 仍是默认 `Escape`；
3. 无任何诊断信息说明这两个值被丢弃、为什么被丢弃。

**D. keybindings.json 里的顺序变体（pi 不报警）**

1. `{"tui.input.submit": "ctrl+alt+x", "tui.select.confirm": "alt+ctrl+x"}`；
2. 两个动作都拿到「同一个物理键」；`getConflicts()` 也认为没有冲突（且它根本没被调用）。

## 11. 影响

- **对用户**：配了两个「看起来不同」的键，实际只有一个生效；配了非法键则无声消失。两类现象都表现为「快捷键时灵时不灵」，且 pi 不给任何线索。
- **对插件作者**：不能把「重复检测」交给 pi（pi 只做字面比较，且不做校验）。想要正确行为，只能在自己的配置层做「规范化 + 校验 + 报告」，这也正是本仓库 issue 的处理方向。
- **对 pi 本体**：`tui` 已有 `KeybindingsManager`，但缺少一层「键 id 规范化」；只要在 `parseKeyId` 之上暴露一个 `normalizeKeyId()`，并把 runner/KeybindingsManager 的 Map 键换成规范化结果，上面 1/2/3/4 类问题可以一起消掉。

## 12. 上游建议（若要提 issue）

1. 在 `@earendil-works/pi-tui` 导出 `normalizeKeyId(keyId): KeyId | null`（前缀剥离 + 规范顺序 + 白名单校验），作为唯一语义来源；
2. `runner.getShortcuts()` 与 `KeybindingsManager.rebuild()` 用规范化结果做 Map 键，并对「规范化后相同」的重复给出 diagnostic（复用现有 `shortcutDiagnostics` 通道）；
3. `keybindings.json` 的非法键改为「丢弃 + diagnostic」，而不是静默丢弃（可参考 `apps/p2` 的 `sanitizeKeybindings()`）；
4. 统一 schema 与 matcher 的大小写（schema 侧先 `toLowerCase()`）；
5. `/hotkeys` 显示规范化后的键。

## 13. 对本项目的影响

- 本仓库 issue「快捷键冲突检测区分修饰键顺序」**搁置**（见关联 issue 与计划文档），相关实现代码已整体废弃。
- 搁置理由：正确实现需要先对齐 pi 的键 id 语义（前缀剥离模型 + `Key` 白名单 + 规范化顺序），而这套语义在 0.84.4 / 1.5.1 之间仍在变化；在上游提供 `normalizeKeyId()` 之前，插件侧的规范化属于「跟随式复刻」，维护成本高于收益。
- 重启条件见 issue 文档。
