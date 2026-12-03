# 快捷键冲突检测按 pi 的语义比较（修饰键顺序无关）

> 状态：**已搁置**（2026-12-03 用户决定暂缓；为实现本计划而写的代码已全部废弃，工作区回到提交 `f163994` 的状态；本文档仅作记录）
> 日期：2026-11-10 02:57:47（UTC）
> 计划分支：`fix/shortcut-modifier-order-clash`（自 `fix/wrap-around-selector` 最新提交 `f163994` 切出）
> 关联 issue：[docs/issues/20261110-025156-shortcut-modifier-order-clash.md](../issues/20261110-025156-shortcut-modifier-order-clash.md)
> 调研报告：[docs/reports/20261203-081327-pi-keybinding-duplicate-shortcuts.md](../reports/20261203-081327-pi-keybinding-duplicate-shortcuts.md)

## 搁置记录（2026-12-03）

- **代码全部废弃**：`config.ts` / `index.ts` / `config.test.ts` / `index.test.ts` / `dist/index.js` / `README.md` / `CHANGELOG.md` 均通过 `git restore --source=HEAD` 回到 `f163994`，`npm test` 回到 418 个测试全绿基线，`dist/index.js` 与源码一致。
- **曾完成到什么程度**：实现了 `canonicalizeShortcutKey()`（`ctrl → alt → shift → super → 主键`）+ 冲突检测/显示统一，429 个测试全绿，`dist` 重建通过三道门禁。
- **搁置原因**：后续调研发现 pi 本体的键 id 语义在 0.84.4 与 1.5.1 之间发生变更（前缀剥离、重复修饰键非法、`+` 主键合法、功能键可带修饰），且 pi 未公开任何可复用的规范化/校验 API，插件侧实现无法做到「与软件本体一致」。
- **重启时的方向**（已写入 issue 文档）：解析模型照拄 pi 1.5.1 `parseKeyId`、主键白名单用 `Object.values(Key)`、规范顺序用 `parseKey()` 的 `shift → ctrl → alt → super`、非法键给 `refused (unknown key)`。

## 0. 一页看懂

**做什么**：让插件判断「两个快捷键是不是同一个键」的语义与 pi 完全一致 —— 修饰键**顺序无关**（`ctrl+alt+x` 与 `alt+ctrl+x` 是同一个键），并把同一个键的**显示顺序**统一。

现状 / 改完后对照（用户视角）：

| 场景 | 现状 | 改完后 |
|---|---|---|
| `cycleMode: "ctrl+alt+x"` + `cycleModeReverse: "alt+ctrl+x"` | 两个都注册，冲突警告不触发；pi 按注册顺序只跑第一个，反向键静默失效（用户以为两个都在） | 反向键**不注册**，提示「not registered (same as cycleMode)」（stderr + 会话启动通知） |
| `/mode-hotkeys` 表格 | 按用户写法原样回显，`Ctrl+Alt+X` / `Alt+Ctrl+X` 两种写法看起来像两个键 | 一律按规范顺序显示（`Ctrl+Alt+X`） |
| 页脚模式提示 | 原样回显注册时用户写的顺序 | 与 `/mode-hotkeys` 同序（仍小写） |
| 与 pi 内置保留键的碰撞 | 只有字面完全一致的写法才会被 pi 拦下（`tab+shift` 可绕过 `shift+tab` 的保留判定） | 注册前已规范化，pi 的保留键判定也按规范形式生效 |

**关键铁律**

- 等价判定必须**照抄 pi 的语义**（只认 `ctrl` / `alt` / `shift` / `super`，取最后一个 `+` 段为主键），**不自造别名**（`cmd` / `meta` / `option` 都不是 pi 的修饰键）。
- 不改变任何既有行为：默认值、opt-in 的反向键、`null` / 空串禁用、未知字段忽略、不安全键拒绝集合，全部保持。
- 不做多组合键（`/` 分隔）支持。

## 1. 背景（已核实）

**pi 的匹配是顺序无关的**

- `node_modules/@earendil-works/pi-tui/dist/keys.js:603` `parseKeyId()`：`keyId.toLowerCase().split("+")`，取**最后一段**为主键，修饰键用 `parts.includes("ctrl" / "alt" / "shift" / "super")` 判定 —— 因此 `ctrl+alt+x`、`alt+ctrl+x`、`ctrl+ctrl+alt+x` 在 pi 眼里是同一个键；`cmd` / `meta` / `option` 不被识别（会被当成主键的一部分）。
- pi 官方文档 `docs/keybindings.md`「Key syntax」一节直接把 `alt+ctrl+x` 与 `ctrl+shift+x` 并列为合法写法，并声明修饰键为 `ctrl`、`shift`、`alt`、`super`。
- 派发是**首个匹配即返回**：`node_modules/@earendil-works/pi-coding-agent/dist/modes/interactive/interactive-mode.js:1644-1652` 遍历快捷键 Map，第一个 `matchesKey()` 命中就执行并 `return true`；而 Map 的键是**小写原文**（`dist/core/extensions/runner.js:363-391`），所以两种写法会各占一个条目 —— 后注册的那个永远轮不到。

**插件侧用的是原始字符串比较**

- `config.ts:58-66` `normalizeShortcutKey()`：只做 `trim().toLowerCase()`，不重排修饰键。
- `index.ts:1452-1460` 冲突检测：`otherKey === key` 直接比字符串。
- 显示：`index.ts:1363` `formatShortcutKey()` 不重排修饰键（仅切分 `/` 与 `+`、首字母大写、macOS 把 `alt` 显示为 `option`）；`index.ts:1396` 未注册项直接回显用户原文；`index.ts:777-778` 页脚直接用注册时的原始小写字符串。
- `isUnsafeShortcutKey()`（`config.ts:105-109`）不受本缺陷影响：拒绝列表里都是 ≤ 1 个修饰键的键，没有顺序可换。

**当前基线**：`npx vitest run` → 22 个文件 / 418 个测试全绿（Linux，本计划编写时实测，耗时 ~7.7s）。

**现有相关测试**

- `config.test.ts`：`resolveShortcuts` 默认值 / 覆盖 / `null` / 空串 / 未知字段；`isUnsafeShortcutKey` 拒绝集合。
- `index.test.ts:2032-2220`「reverse mode cycle」：默认不注册、配置后与正向共存、`/mode-hotkeys` 的四种状态、`alt+x` 重复时提示 `not registered (same as cycleMode)`。

## 2. 需求目标（验收标准）

1. **顺序无关的等价判定**：`shortcuts.cycleMode` 与 `shortcuts.cycleModeReverse` 若为同一个物理键的不同写法（修饰键顺序不同、或同一修饰键重复书写），视为冲突 —— 只注册**先出现**的那个（正向优先），另一个不注册，并给出与现有重复键一致的警告（stderr `console.warn` + 会话启动时一次 `notify`）。
2. **与 pi 语义一致**：等价关系必须与 pi 的匹配语义完全对齐 —— 修饰键集合为 `{ctrl, alt, shift, super}`、顺序无关、重复归一，主键为最后一个 `+` 段。不得把 `cmd` / `meta` / `option` 别名化为 `super` / `alt`（pi 不认，别名会让插件比 pi「更聪明」，从而漏判或错判）。
3. **非等价不得误判**：`ctrl+alt+x` 与 `alt+x`、`ctrl+x`、`ctrl+alt+y` 仍判定为不同键（既有的「两个键都注册」行为不变）。
4. **显示统一**：`/mode-hotkeys` 的 `active` 行与「配置了但未注册」行、以及页脚模式提示，对同一个物理键一律按同一规范顺序显示（`ctrl` → `alt` → `shift` → `super` → 主键）。页脚沿用现有小写风格，`/mode-hotkeys` 沿用现有标题式风格；两者顺序必须一致。
5. **注册值规范**：交给 pi 注册的键字符串本身即为规范形式，使 pi 的内置保留键判定同样按规范形式生效（例如 `tab+shift` 现在会被 pi 视作 `shift+tab`，从而按 `app.thinking.cycle` 保留规则跳过并给出 pi 的诊断信息）。
6. **既有行为零回归**：默认 `cycleMode: "shift+tab"` / `cycleModeReverse: null`；`null` 与空串禁用；未知字段忽略；不安全键（`ctrl+m` / `ctrl+i` / `ctrl+j` / `ctrl+h` / `ctrl+[` / `tab` / `backspace` / `space` / 裸或 `shift+` 的单个可打印字符）照旧拒绝并警告；`/reload` 后生效；切模式仍不动模型与思考强度。
7. **依赖与体积**：不新增任何依赖（`dependencies` 保持为空），`dist/index.js` 仍满足 `scripts/build.js` 的体积预算与全部构建门禁。

## 3. 验证

- `npm test` 全绿（当前基线 418 个测试，新增用例后总数应 > 418），新增覆盖：
  - 单测（`config.test.ts` 一类纯函数层）：`ctrl+alt+x` / `alt+ctrl+x` / `CTRL+ALT+X` / 重复修饰键归一为同一规范值；`alt+shift+x`、`shift+tab` 等已是规范顺序的写法保持不变；`cmd+x`、`meta+x` 不被别名化；空串 / `null` / 未知字段行为不变。
  - 集成（`index.test.ts` 一类）：两种顺序写法只注册一个（另一个不出现在 pi 的快捷键表里）、冲突警告文案与现有重复键一致、`/mode-hotkeys` 两行显示同一顺序且反向行状态为 `not registered (same as cycleMode)`、页脚提示的键顺序与 `/mode-hotkeys` 一致。
- `npm run build` 重建 `dist/index.js` 并**提交产物**；`dist.test.ts` 的逐字节新鲜度检查通过；构建门禁（外部依赖 / 内联第三方 / 体积预算）全过，产物大小与 gzip 数字记入 CHANGELOG 与 TODO。
- 手工验收（由用户执行）：`~/.pi/agent/permission-modes.json` 写入 `{"shortcuts": {"cycleMode": "ctrl+alt+x", "cycleModeReverse": "alt+ctrl+x"}}` → `/reload` → `/mode-hotkeys` 显示一行 `active`、一行 `not registered (same as cycleMode)`，会话启动时出现一次冲突警告；按 <kbd>Ctrl+Alt+X</kbd> 只切一格。

## 4. 文档同步

- `README.md` §Custom shortcuts：补一条 —— 修饰键顺序无关（`ctrl+alt+x` ≡ `alt+ctrl+x`），显示统一为 `ctrl → alt → shift → super` 顺序；冲突判定与 pi 的匹配语义一致。
- `CHANGELOG.md`：`[Unreleased]` → `### Fixed` 新增一条（说明等价判定对齐 pi、显示统一，以及「注册值规范化后 `tab+shift` 之类写法也会被 pi 的保留键规则拦下」这一预期副作用）。
- `docs/TODO.md`：条目从 `## 已知问题（Bug）` 移入 `## 进行中`，补 `实现计划` / `分支`，状态 `📋 计划待审阅` → 编码后 `🚧 编码中（待用户手动验收）`。
- issue 文档：头部状态改「修复中」并回链本计划；用户验收通过后再改「已修复并验收」并追加 `## 修复结果（<version>）` 与 `## 恢复条件（若日后需要）`。
- `docs/prompts/*.md`：**不涉及**（无模式行为变化）。
- `AGENTS.md` / `CLAUDE.md`：**不涉及**（仅在用户明确要求时才改）。

## 5. 明确不做的事

- 不引入 `cmd` / `meta` / `option` → `super` / `alt` 的别名（pi 不识别，别名会造成语义分叉）。
- 不支持 `/` 分隔的多组合键（`formatShortcutKey()` 里那段 `/` 处理保持现状）。
- 不改默认快捷键、不改模式循环顺序、不改任何权限门禁逻辑、不动模型 / 思考强度。
- 不新增「与 pi 内置键冲突」的预检查告警（那是另一个需求；本次只让 pi 现有的保留键判定能正常生效）。
- 不改页脚的大写风格（只统一顺序），不改 `/mode-hotkeys` 的表格结构与状态文案。
- 不 bump 版本号（修复进 `[Unreleased]`），除非用户明确要求发版。

## 6. 风险与备注

- **注册值变化是可感知的**：规范化后传给 pi 的字符串不再是用户原文（大小写 / 顺序可能变化）。对匹配无影响（pi 本身顺序无关、大小写无关），但 pi 的保留键比对是按小写原文做的，因此像 `tab+shift` 这种「绕过 `shift+tab` 保留规则」的写法会开始被 pi 拦下 —— 属预期改善，需在 CHANGELOG 注明。
- **可能新增冲突警告**：配置里存在 `ctrl+ctrl+x` 之类重复修饰键的写法时，规范化后会与 `ctrl+x` 判为同键并触发警告；属预期，README 说明即可。
- **退化写法**：`alt+ctrl`（末段本身是修饰键名）在 pi 里等价于「主键 `ctrl` + alt + ctrl 修饰」。按 pi 语义照抄即可，不额外特殊处理；该写法本身无实用价值，README 不宣传。
- **测试断言可能依赖原文**：现有断言（`alt+shift+x`、`shift+tab`）恰好都是规范顺序，预期无需改动；若出现依赖「非规范顺序原样保留」的断言，应按新语义更新并在 CHANGELOG/TODO 里说明。
- **分支上的未提交改动**：本分支从 `fix/wrap-around-selector` 切出时带着上一轮 issue 文档改名的未提交改动（`docs/issues/20261110-025156-*.md` 重命名 + `docs/TODO.md` 链接同步）；该改名后来已进入提交 `f163994`，与本计划的废弃无关。
