# blazwitcher

## 1.6.4

### Patch Changes

- fix: upgrade text-search-engine to 1.6.4 for heteronym initials and lower-scored pinyin continuation @cjinhuo · 2026-12-27 · [#c66f8483](https://github.com/cjinhuo/blazwitcher/commit/c66f848334a54d5b270e62f56b8d6410942ac6a8)
- fix: 升级 text-search-engine 至 1.6.4，修复多音字读音起跳与低分拼音命中后的连续匹配 @cjinhuo · 2026-12-27 · [#c66f8483](https://github.com/cjinhuo/blazwitcher/commit/c66f848334a54d5b270e62f56b8d6410942ac6a8)

## 1.6.3

### Patch Changes

- fix: upgrade text-search-engine to 1.6.2 for Unicode ranges and common heteronym pinyin matching @cjinhuo · 2026-11-17 · [#8b1dc30b](https://github.com/cjinhuo/blazwitcher/commit/8b1dc30b1beca5894363ac4ff1ea3e4158ce105e)
- fix: 升级 text-search-engine 至 1.6.2，修复 Unicode 命中范围并完善常见多音字拼音匹配 @cjinhuo · 2026-11-17 · [#8b1dc30b](https://github.com/cjinhuo/blazwitcher/commit/8b1dc30b1beca5894363ac4ff1ea3e4158ce105e)

## 1.6.2

### Patch Changes

- chore: show AI grouping duration for three seconds in development @cjinhuo@qq.com · 2026-10-20 · [#2cc3dcc9](https://github.com/cjinhuo/blazwitcher/commit/2cc3dcc952cd8cddc2a256d2307cf47ff120147c)
- chore: 在开发环境展示 AI 分组耗时并于 3 秒后隐藏 @cjinhuo@qq.com · 2026-10-20 · [#2cc3dcc9](https://github.com/cjinhuo/blazwitcher/commit/2cc3dcc952cd8cddc2a256d2307cf47ff120147c)
- fix: create development tab groups in their source window @cjinhuo@qq.com · 2026-10-20 · [#2cc3dcc9](https://github.com/cjinhuo/blazwitcher/commit/2cc3dcc952cd8cddc2a256d2307cf47ff120147c)
- fix: 在开发环境将标签分组创建到原窗口 @cjinhuo@qq.com · 2026-10-20 · [#2cc3dcc9](https://github.com/cjinhuo/blazwitcher/commit/2cc3dcc952cd8cddc2a256d2307cf47ff120147c)

## 1.6.1

### Patch Changes

- perf: reuse multi-field searchers and reduce background message payloads @cjinhuo · 2026-10-09 · [#69d4e27e](https://github.com/cjinhuo/blazwitcher/commit/69d4e27eae6c3fa775b54eb313572e484a1f2e5e)
- perf: 复用多字段搜索器并减少后台消息体积 @cjinhuo · 2026-10-09 · [#69d4e27e](https://github.com/cjinhuo/blazwitcher/commit/69d4e27eae6c3fa775b54eb313572e484a1f2e5e)
- fix: preserve post-merge strictness and restore trimmed title highlight offsets @cjinhuo · 2026-10-09 · [#69d4e27e](https://github.com/cjinhuo/blazwitcher/commit/69d4e27eae6c3fa775b54eb313572e484a1f2e5e)
- fix: 保留合并范围后的严格度检查并还原标题裁剪后的高亮偏移 @cjinhuo · 2026-10-09 · [#69d4e27e](https://github.com/cjinhuo/blazwitcher/commit/69d4e27eae6c3fa775b54eb313572e484a1f2e5e)

## 1.6.0

### Minor Changes

- feat: add engine selection to /e and unmatched searches @cjinhuo · 2026-10-05 · [#e56f7bac](https://github.com/cjinhuo/blazwitcher/commit/e56f7bac8cc8f03cd6f36be9e70dfcc1299f9dd1)
- feat: 为 /e 和无匹配搜索添加搜索引擎选择 @cjinhuo · 2026-10-05 · [#e56f7bac](https://github.com/cjinhuo/blazwitcher/commit/e56f7bac8cc8f03cd6f36be9e70dfcc1299f9dd1)
- fix: show /e input guidance and preserve query case @cjinhuo · 2026-10-05 · [#e56f7bac](https://github.com/cjinhuo/blazwitcher/commit/e56f7bac8cc8f03cd6f36be9e70dfcc1299f9dd1)
- fix: 为 /e 显示输入引导并保留查询大小写 @cjinhuo · 2026-10-05 · [#e56f7bac](https://github.com/cjinhuo/blazwitcher/commit/e56f7bac8cc8f03cd6f36be9e70dfcc1299f9dd1)
- feat: add the /e shortcut for the default search engine @deretame · 2026-10-04 · [#221d8c64](https://github.com/cjinhuo/blazwitcher/commit/221d8c64b52c4cb340010ca3c0821358e7aefa5b)
- feat: 新增 /e 默认搜索引擎搜索快捷键 @deretame · 2026-10-04 · [#221d8c64](https://github.com/cjinhuo/blazwitcher/commit/221d8c64b52c4cb340010ca3c0821358e7aefa5b)
- fix: show a hint when /e has no search term @deretame · 2026-10-04 · [#221d8c64](https://github.com/cjinhuo/blazwitcher/commit/221d8c64b52c4cb340010ca3c0821358e7aefa5b)
- fix: 为缺少搜索内容的 /e 显示使用提示 @deretame · 2026-10-04 · [#221d8c64](https://github.com/cjinhuo/blazwitcher/commit/221d8c64b52c4cb340010ca3c0821358e7aefa5b)
- fix: use a consistent Jotai import path in the sidepanel @deretame · 2026-10-04 · [#221d8c64](https://github.com/cjinhuo/blazwitcher/commit/221d8c64b52c4cb340010ca3c0821358e7aefa5b)
- fix: 统一 sidepanel 中的 Jotai 导入路径 @deretame · 2026-10-04 · [#221d8c64](https://github.com/cjinhuo/blazwitcher/commit/221d8c64b52c4cb340010ca3c0821358e7aefa5b)

## 1.5.0

### Minor Changes

- feat: add bookmark deletion with an undo notification @cjinhuo · 2026-09-11 · [#7e24e586](https://github.com/cjinhuo/blazwitcher/commit/7e24e58662d11bb4158ead64946fc4e7067e0cac)
- feat: 新增书签删除及通知撤销功能 @cjinhuo · 2026-09-11 · [#7e24e586](https://github.com/cjinhuo/blazwitcher/commit/7e24e58662d11bb4158ead64946fc4e7067e0cac)

## 1.4.1

### Patch Changes

- chore: upgrade text-search-engine from 1.5.0 to 1.5.3 @cjinhuo · 2026-08-15 · [#affa6291](https://github.com/cjinhuo/blazwitcher/commit/affa629125a9427a381f7ae191d76913e4e20b39)
- chore: 升级 text-search-engine 从 1.5.0 到 1.5.3 @cjinhuo · 2026-08-15 · [#affa6291](https://github.com/cjinhuo/blazwitcher/commit/affa629125a9427a381f7ae191d76913e4e20b39)

## 1.4.0

### Minor Changes

- feat: add search action items that show URL navigation and search engine shortcuts when no results match the input @kwen.siu@gmail.com · 2026-05-26 · [#0b8061fd](https://github.com/cjinhuo/blazwitcher/commit/0b8061fd51b87a537b4f8fca396a643f0e030a69)
- feat: 新增搜索操作项展示类型，当输入内容无匹配结果时显示快捷链接跳转和搜索引擎跳转选项 @kwen.siu@gmail.com · 2026-05-26 · [#0b8061fd](https://github.com/cjinhuo/blazwitcher/commit/0b8061fd51b87a537b4f8fca396a643f0e030a69)

### Patch Changes

- fix: correct extension startup shortcut display formatting in keyboard settings on Windows @kwen.siu@gmail.com · 2026-05-26 · [#ba9f0064](https://github.com/cjinhuo/blazwitcher/commit/ba9f006461d48f15bc6eb3747780ee39c1a6ea29)
- fix: 修复 Windows 下键盘设置页扩展启动快捷键显示格式错误的问题 @kwen.siu@gmail.com · 2026-05-26 · [#ba9f0064](https://github.com/cjinhuo/blazwitcher/commit/ba9f006461d48f15bc6eb3747780ee39c1a6ea29)

## 1.3.0

### Minor Changes

- feat: add font family setting in appearance panel with system font options and persisted preference. @Kwensiu · 2026-05-04 · [#81a6f0f3](https://github.com/cjinhuo/blazwitcher/commit/81a6f0f376f99e627d795441623a9574ed06eef5)
- feat: 在外观设置面板新增字体选择，支持系统字体选项并持久化用户偏好。 @Kwensiu · 2026-05-04 · [#81a6f0f3](https://github.com/cjinhuo/blazwitcher/commit/81a6f0f376f99e627d795441623a9574ed06eef5)

### Patch Changes

- fix: preserve legacy settings by lazily migrating sync values per key @Julian0197 · 2026-04-21 · [#c6521ea3](https://github.com/cjinhuo/blazwitcher/commit/c6521ea3158c39d3066388f30095e3e96faa30ed)
- fix: 通过按 key 懒迁移 sync 配置来保留旧版本设置 @Julian0197 · 2026-04-21 · [#c6521ea3](https://github.com/cjinhuo/blazwitcher/commit/c6521ea3158c39d3066388f30095e3e96faa30ed)
- fix: support using Chinese dunhao as slash command prefix in sidepanel search @cjinhuo · 2026-03-08 · [#0e413de1](https://github.com/cjinhuo/blazwitcher/commit/0e413de16d6a86176eee5190ebe875584c01b734)
- fix: 在侧边栏搜索中支持将中文顿号识别为斜杠命令前缀 @cjinhuo · 2026-03-08 · [#0e413de1](https://github.com/cjinhuo/blazwitcher/commit/0e413de16d6a86176eee5190ebe875584c01b734)

## 1.2.0

### Minor Changes

- feat: add /pin and /duplicate commands to toggle pin status and duplicate current tab @cjinhuo · 2026-02-24 · [#59ae6970](https://github.com/cjinhuo/blazwitcher/commit/59ae6970afaeb04ea8e1336731a49f51085e4c96)
- feat: 新增 /pin 和 /duplicate 命令，用于切换当前标签页的固定状态和复制当前标签页 @cjinhuo · 2026-02-24 · [#59ae6970](https://github.com/cjinhuo/blazwitcher/commit/59ae6970afaeb04ea8e1336731a49f51085e4c96)

## 1.1.2

### Patch Changes

- fix: ignore keyboard shortcuts during IME composition, prevents Enter key from opening tabs while typing Chinese @cjinhuo · 2026-02-24 · [#3b32669f](https://github.com/cjinhuo/pure-search/commit/3b32669f04d68e5097f66f1545bfe126be110e2d)
- fix: 忽略 IME 输入法组合期间的键盘快捷键，防止在输入中文时按 Enter 键打开标签页 @cjinhuo · 2026-02-24 · [#3b32669f](https://github.com/cjinhuo/pure-search/commit/3b32669f04d68e5097f66f1545bfe126be110e2d)

## 1.1.1

### Patch Changes

- perf: Process and transmit data in shards to reduce the occurrence of long tasks and improve fluency under extreme circumstances. @Julian0197 · 2026-02-03 · [#9cd7c0f9](https://github.com/cjinhuo/pure-search/commit/9cd7c0f99162a898dbd27c1e03b42c28103296c9)
- perf: 首次安装和启动时，分片处理和传输数据，在极端情况下减少长任务的出现，提升流畅性 @Julian0197 · 2026-02-03 · [#9cd7c0f9](https://github.com/cjinhuo/pure-search/commit/9cd7c0f99162a898dbd27c1e03b42c28103296c9)

## 1.1.0

### Minor Changes

- feat: new two separate shortcut for tab,bookmark and history to control whether to create a new tab or open it on the current page @Julian0197 · 2025-12-25 · [#703e1605](https://github.com/cjinhuo/pure-search/commit/703e1605263dba76c36cd845589d65df8ae9ee31)
- feat: 给标签页,书签和历史记录各新增两个独立的快捷键来控制是否新建标签页还是在当前页面打开 @Julian0197 · 2025-12-25 · [#703e1605](https://github.com/cjinhuo/pure-search/commit/703e1605263dba76c36cd845589d65df8ae9ee31)

## 1.0.1

### Patch Changes

- perf: optimize history retrieval which can reduce startup time @cjinhuo · 2025-10-14 · [#93765217](https://github.com/cjinhuo/pure-search/commit/937652179f33b5fd52c58b31b3345b2cb0a94b8e)
- perf: 优化历史记录检索以减少启动耗时 @cjinhuo · 2025-10-14 · [#93765217](https://github.com/cjinhuo/pure-search/commit/937652179f33b5fd52c58b31b3345b2cb0a94b8e)

## 1.0.0

### Major Changes

- feat: add button and /ai command to grouping tabs by AI @cjinhuo · 2025-10-06 · [#abcd86a0](https://github.com/cjinhuo/pure-search/commit/abcd86a0e476668395fc04f0df37a754de37a364)
- feat: 新增按钮和 /ai 命令进行 AI 标签分组 @cjinhuo · 2025-10-06 · [#abcd86a0](https://github.com/cjinhuo/pure-search/commit/abcd86a0e476668395fc04f0df37a754de37a364)

### Minor Changes

- feat: new operation button for pin/unpin opened tab @cjinhuo · 2025-08-29 · [#70d5161e](https://github.com/cjinhuo/pure-search/commit/70d5161e16999ab33abb30e079b7b3b51f22c30e)
- feat: 新增按钮可以 pin/unpin 已打开的标签页 @cjinhuo · 2025-08-29 · [#70d5161e](https://github.com/cjinhuo/pure-search/commit/70d5161e16999ab33abb30e079b7b3b51f22c30e)

## 0.7.0

### Minor Changes

- feat: refactor plugins module structure and add keyboard navigation @Julian0197 · 2025-08-07 · [#aa8bfaff](https://github.com/cjinhuo/pure-search/commit/aa8bfaffb8f76ed452af07ba1e036ae5edbffd5f)
- feat: 重构 plugins 模块结构并添加键盘导航功能 @Julian0197 · 2025-08-07 · [#aa8bfaff](https://github.com/cjinhuo/pure-search/commit/aa8bfaffb8f76ed452af07ba1e036ae5edbffd5f)

### Patch Changes

- chore: change suggested_key from Command+. to Command+Shift+K @cjinhuo · 2025-08-25 · [#cfc5e70b](https://github.com/cjinhuo/pure-search/commit/cfc5e70b2e53fcaa3757b59ce4ac7b798e95e26c)
- fix: get system theme from current tab via excuteScript to solve window is undefined in background env @cjinhuo · 2025-08-25 · [#cfc5e70b](https://github.com/cjinhuo/pure-search/commit/cfc5e70b2e53fcaa3757b59ce4ac7b798e95e26c)
- chore: 默认快捷键从 cmd+. 改成 Command+Shift+k @cjinhuo · 2025-08-25 · [#cfc5e70b](https://github.com/cjinhuo/pure-search/commit/cfc5e70b2e53fcaa3757b59ce4ac7b798e95e26c)
- fix: 通过注入脚本获取系统主题来解决在 background 下拿不到 window 对象 @cjinhuo · 2025-08-25 · [#cfc5e70b](https://github.com/cjinhuo/pure-search/commit/cfc5e70b2e53fcaa3757b59ce4ac7b798e95e26c)
- feat: reduce the flickering of body background-color when open window in iframe mode @cjinhuo · 2025-08-25 · [#816dc4f6](https://github.com/cjinhuo/pure-search/commit/816dc4f67da26a06cf20628b5644528bee94bf36)
- feat: 当以 iframe 模式打开时减少背景颜色闪烁 @cjinhuo · 2025-08-25 · [#816dc4f6](https://github.com/cjinhuo/pure-search/commit/816dc4f67da26a06cf20628b5644528bee94bf36)
- feat: dynamically set html lang attribute with jotai atom @cjinhuo · 2025-08-23 · [#4df9653c](https://github.com/cjinhuo/pure-search/commit/4df9653ca977493ee9204e5610502971ed981ee5)
- feat: 根据 jotai 原子动态设置 html 语言属性 @cjinhuo · 2025-08-23 · [#4df9653c](https://github.com/cjinhuo/pure-search/commit/4df9653ca977493ee9204e5610502971ed981ee5)

## 0.6.0

### Minor Changes

- feat: add changelog panel and enhance footer with update notifications @Julian0197 · 2025-07-29 · [#b626f03e](https://github.com/cjinhuo/pure-search/commit/b626f03edce0e0b51b73568e0d7324816d77d794)
- feat: 添加更新日志面板并增强底部栏功能 @Julian0197 · 2025-07-29 · [#b626f03e](https://github.com/cjinhuo/pure-search/commit/b626f03edce0e0b51b73568e0d7324816d77d794)

### Patch Changes

- upgrade text-search-engine@1.5.0 to support isConsecutiveForChar @cjinhuo · 2025-06-25 · [#ca2558b9](https://github.com/cjinhuo/pure-search/commit/ca2558b95d3b354cec8ddb29f4696e2c97cfdc3e)
- feat: show more information in footer,includes Setting command shortcut and the description of the enter operation for the currently active item @cjinhuo · 2025-07-22 · [#00ec5212](https://github.com/cjinhuo/pure-search/commit/00ec5212ba2e39a449ce156c6bcb4f9f1a3357ac)
- feat: 在 footer 展示更多信息,包括进入设置页的快捷方式和当前选中条目的 enter 操作描述 @cjinhuo · 2025-07-22 · [#00ec5212](https://github.com/cjinhuo/pure-search/commit/00ec5212ba2e39a449ce156c6bcb4f9f1a3357ac)

## 0.5.4

### Patch Changes

- feat: filter the history that is not a valid url or is a chrome-extension url @cjinhuo · 2025-03-12 · [#b20f451](https://github.com/cjinhuo/blazwitcher/commit/b20f451)
- feat: 过滤无效 URL 和 chrome-extension URL 的历史记录 @cjinhuo · 2025-03-12 · [#b20f451](https://github.com/cjinhuo/blazwitcher/commit/b20f451)

## 0.5.3

### Patch Changes

- feat: new panel for showing contact and new icon for creating issue @MSK · 2025-03-12 · [#8d20cc0](https://github.com/cjinhuo/blazwitcher/commit/8d20cc0)
- feat: 新增联系面板和创建问题的新图标 @MSK · 2025-03-12 · [#8d20cc0](https://github.com/cjinhuo/blazwitcher/commit/8d20cc0)

## 0.5.2

### Patch Changes

- feat: improve display mode in iframe window @MSK · 2025-03-12 · [#b23cfdf](https://github.com/cjinhuo/blazwitcher/commit/b23cfdf)
- feat: 改进 iframe 窗口中的显示模式 @MSK · 2025-03-12 · [#b23cfdf](https://github.com/cjinhuo/blazwitcher/commit/b23cfdf)

## 0.5.1

### Patch Changes

- feat: new icon for setting entrance and separate css for options page @MSK · 2025-03-12 · [#9e2a53f](https://github.com/cjinhuo/blazwitcher/commit/9e2a53f)
- feat: 设置入口新图标和选项页面独立 CSS @MSK · 2025-03-12 · [#9e2a53f](https://github.com/cjinhuo/blazwitcher/commit/9e2a53f)

## 0.5.0

### Minor Changes

- feat: release setting page and upgrade text-search-engine to 1.4.4 @MSK · 2025-03-12 · [#1f37b82](https://github.com/cjinhuo/blazwitcher/commit/1f37b82)
- feat: 发布设置页面并升级 text-search-engine 到 1.4.4 @MSK · 2025-03-12 · [#1f37b82](https://github.com/cjinhuo/blazwitcher/commit/1f37b82)

### Patch Changes

- feat: setting page @MSK · 2025-03-12 · [#1f37b82](https://github.com/cjinhuo/blazwitcher/commit/1f37b82)
- feat: add search panel & window config @MSK · 2025-03-12 · [#4ee54c9](https://github.com/cjinhuo/blazwitcher/commit/4ee54c9)
- feat: get windowConfig from extension storage and apply it when restart it @MSK · 2025-03-12 · [#a7e02a5](https://github.com/cjinhuo/blazwitcher/commit/a7e02a5)
- feat: add language setting plugin @MSK · 2025-02-18 · [#002fd17f4e3e46af659d87fc0e968ebe520ddeb9](https://github.com/cjinhuo/blazwitcher/commit/002fd17f4e3e46af659d87fc0e968ebe520ddeb9)
- feat: add monorepo @MSK · 2025-03-10 · [#149f406a26c775e1ee52a6c4961525d4e7118a29](https://github.com/cjinhuo/blazwitcher/commit/149f406a26c775e1ee52a6c4961525d4e7118a29)
- feat: move history param from web storage to extension storage @Shanks · 2025-03-10 · [#b952ee26c2f78022b9d73b7c2d3890f17a4c8990](https://github.com/cjinhuo/blazwitcher/commit/b952ee26c2f78022b9d73b7c2d3890f17a4c8990)
- feat: fix js error @MSK · 2025-03-12 · [#930af334ca0e9ae91df61495d718a655534c8d47](https://github.com/cjinhuo/blazwitcher/commit/930af334ca0e9ae91df61495d718a655534c8d47)
- feat: 设置页面 @MSK · 2025-03-12 · [#1f37b82](https://github.com/cjinhuo/blazwitcher/commit/1f37b82)
- feat: 添加搜索面板和窗口配置 @MSK · 2025-03-12 · [#4ee54c9](https://github.com/cjinhuo/blazwitcher/commit/4ee54c9)
- feat: 从扩展存储获取窗口配置并在重启时应用 @MSK · 2025-03-12 · [#a7e02a5](https://github.com/cjinhuo/blazwitcher/commit/a7e02a5)
- feat: 添加语言设置插件 @MSK · 2025-02-18 · [#002fd17f4e3e46af659d87fc0e968ebe520ddeb9](https://github.com/cjinhuo/blazwitcher/commit/002fd17f4e3e46af659d87fc0e968ebe520ddeb9)
- feat: 添加 monorepo @MSK · 2025-03-10 · [#149f406a26c775e1ee52a6c4961525d4e7118a29](https://github.com/cjinhuo/blazwitcher/commit/149f406a26c775e1ee52a6c4961525d4e7118a29)
- feat: 将历史参数从 web 存储移动到扩展存储 @Shanks · 2025-03-10 · [#b952ee26c2f78022b9d73b7c2d3890f17a4c8990](https://github.com/cjinhuo/blazwitcher/commit/b952ee26c2f78022b9d73b7c2d3890f17a4c8990)
- feat: 修复 JS 错误 @MSK · 2025-03-12 · [#930af334ca0e9ae91df61495d718a655534c8d47](https://github.com/cjinhuo/blazwitcher/commit/930af334ca0e9ae91df61495d718a655534c8d47)

## 0.4.2

### Patch Changes

- feat: add search panel & window config @MSK · 2025-01-15 · [#7c29b56](https://github.com/cjinhuo/blazwitcher/commit/7c29b56)
- feat: 添加搜索面板和窗口配置 @MSK · 2025-01-15 · [#7c29b56](https://github.com/cjinhuo/blazwitcher/commit/7c29b56)
- feat: readjust the window size opened @Shanks · 2025-02-17 · [#98f7b3bca7b5802b2e4de380dfdda49e72d093b0](https://github.com/cjinhuo/blazwitcher/commit/98f7b3bca7b5802b2e4de380dfdda49e72d093b0)
- feat: 重新调整打开的窗口大小 @Shanks · 2025-02-17 · [#98f7b3bca7b5802b2e4de380dfdda49e72d093b0](https://github.com/cjinhuo/blazwitcher/commit/98f7b3bca7b5802b2e4de380dfdda49e72d093b0)

## 0.4.1

### Patch Changes

- feat: update languageAtom from navigator.language when launch and optimize contants for i18n atom @cjinhuo · 2025-01-15 · [#98fdfbb](https://github.com/cjinhuo/blazwitcher/commit/98fdfbb)
- feat: refine ts type and optimize css for divide item @cjinhuo · 2025-01-15 · [#2b8d646](https://github.com/cjinhuo/blazwitcher/commit/2b8d646)
- feat: 启动时从 navigator.language 更新 languageAtom 并优化 i18n atom 常量 @cjinhuo · 2025-01-15 · [#98fdfbb](https://github.com/cjinhuo/blazwitcher/commit/98fdfbb)
- feat: 完善 TS 类型并优化分割项的 CSS @cjinhuo · 2025-01-15 · [#2b8d646](https://github.com/cjinhuo/blazwitcher/commit/2b8d646)

## 0.4.0

### Minor Changes

- feat: new feature for top suggestions and display empty status when no data found @cjinhuo · 2025-01-10 · [#d026c0c](https://github.com/cjinhuo/blazwitcher/commit/d026c0c)
- feat: 顶部建议新功能，无数据时显示空状态 @cjinhuo · 2025-01-10 · [#d026c0c](https://github.com/cjinhuo/blazwitcher/commit/d026c0c)

### Patch Changes

- feat: optimize type hints for i18n @cjinhuo · 2025-01-10 · [#3dbe00d](https://github.com/cjinhuo/blazwitcher/commit/3dbe00d)
- feat: init setting page and use chrome i18n @cjinhuo · 2025-01-10 · [#6fa3efc](https://github.com/cjinhuo/blazwitcher/commit/6fa3efc)
- feat: 优化 i18n 类型提示 @cjinhuo · 2025-01-10 · [#3dbe00d](https://github.com/cjinhuo/blazwitcher/commit/3dbe00d)
- feat: 初始化设置页面并使用 chrome i18n @cjinhuo · 2025-01-10 · [#6fa3efc](https://github.com/cjinhuo/blazwitcher/commit/6fa3efc)

## 0.3.2

### Patch Changes

- feat: fix active tab in sidePanel @cjinhuo · 2025-01-05 · [#ea00224](https://github.com/cjinhuo/blazwitcher/commit/ea00224)
- feat: add i18n with jotai @cjinhuo · 2025-01-05 · [#1b0ac8b](https://github.com/cjinhuo/blazwitcher/commit/1b0ac8b)
- feat: 修复侧边面板中的活动标签 @cjinhuo · 2025-01-05 · [#ea00224](https://github.com/cjinhuo/blazwitcher/commit/ea00224)
- feat: 使用 jotai 添加 i18n @cjinhuo · 2025-01-05 · [#1b0ac8b](https://github.com/cjinhuo/blazwitcher/commit/1b0ac8b)

## 0.3.1

### Patch Changes

- feat: support open a modal when current tab is in fullscreen state @cjinhuo · 2024-12-30 · [#26ba805](https://github.com/cjinhuo/blazwitcher/commit/26ba805)
- feat: 支持在全屏状态下打开一个模态框 @cjinhuo · 2024-12-30 · [#26ba805](https://github.com/cjinhuo/blazwitcher/commit/26ba805)

## 0.3.0

### Minor Changes

- feat: add plugin system to integrate commands @cjinhuo · 2024-12-25 · [#c40830f](https://github.com/cjinhuo/blazwitcher/commit/c40830f)
- feat: 添加插件系统以集成命令 @cjinhuo · 2024-12-25 · [#c40830f](https://github.com/cjinhuo/blazwitcher/commit/c40830f)

## 0.2.3

### Patch Changes

- feat: upgrade text-search-engine to 1.4.2 @cjinhuo · 2024-12-20 · [#upgrade-text-search-engine](https://github.com/cjinhuo/blazwitcher/commit/upgrade-text-search-engine)
- feat: 升级 text-search-engine 到 1.4.2 版本 @cjinhuo · 2024-12-20 · [#upgrade-text-search-engine](https://github.com/cjinhuo/blazwitcher/commit/upgrade-text-search-engine)

## 0.2.2

### Patch Changes

- feat: add debounce when change active tab @cjinhuo · 2024-12-15 · [#6ab84e8](https://github.com/cjinhuo/blazwitcher/commit/6ab84e8)
- feat: Determine if chrome.tabGroups exists to adapt for 360 Browser @cjinhuo · 2024-12-15 · [#487b209](https://github.com/cjinhuo/blazwitcher/commit/487b209)
- feat: 切换活动标签页时添加防抖 @cjinhuo · 2024-12-15 · [#6ab84e8](https://github.com/cjinhuo/blazwitcher/commit/6ab84e8)
- feat: 检测 chrome.tabGroups 是否存在以适配 360 浏览器 @cjinhuo · 2024-12-15 · [#487b209](https://github.com/cjinhuo/blazwitcher/commit/487b209)

## 0.2.1

### Patch Changes

- feat: add tabGroup title and color @cjinhuo · 2024-12-10 · [#50bb1b6](https://github.com/cjinhuo/blazwitcher/commit/50bb1b6)
- feat: 添加标签组标题和颜色 @cjinhuo · 2024-12-10 · [#50bb1b6](https://github.com/cjinhuo/blazwitcher/commit/50bb1b6)

## 0.2.0

### Minor Changes

- feat: support hybrid searching which include host and title @cjinhuo · 2024-12-05 · [#27d2199](https://github.com/cjinhuo/blazwitcher/commit/27d2199)
- feat: 支持包含域名和标题的混合搜索 @cjinhuo · 2024-12-05 · [#27d2199](https://github.com/cjinhuo/blazwitcher/commit/27d2199)

## 0.1.10

### Patch Changes

- feat: optimize operation button styles @cjinhuo · 2024-11-30 · [#4598a09](https://github.com/cjinhuo/blazwitcher/commit/4598a09)
- feat: only listen to keydown event when not in composition(typing chinese in pinyin) @cjinhuo · 2024-11-30 · [#8c56975](https://github.com/cjinhuo/blazwitcher/commit/8c56975)
- feat: 优化操作按钮样式 @cjinhuo · 2024-11-30 · [#4598a09](https://github.com/cjinhuo/blazwitcher/commit/4598a09)
- feat: 仅在非输入法组合状态下监听键盘按下事件（使用拼音输入中文时） @cjinhuo · 2024-11-30 · [#8c56975](https://github.com/cjinhuo/blazwitcher/commit/8c56975)

## 0.1.9

### Patch Changes

- feat: add strictness coefficient to filter out results that are not highly relevant to the search value @cjinhuo · 2024-11-25 · [#977844c](https://github.com/cjinhuo/blazwitcher/commit/977844c)
- feat: 添加严格系数以过滤掉与搜索值相关度不高的结果 @cjinhuo · 2024-11-25 · [#977844c](https://github.com/cjinhuo/blazwitcher/commit/977844c)

## 0.1.7

### Patch Changes

- feat: Optimize pinyin search under Chinese input method state @cjinhuo · 2024-11-20 · [#efa9a0f](https://github.com/cjinhuo/blazwitcher/commit/efa9a0f)
- feat: 优化中文输入法状态下通过拼音搜索 @cjinhuo · 2024-11-20 · [#efa9a0f](https://github.com/cjinhuo/blazwitcher/commit/efa9a0f)

## 0.1.6

### Patch Changes

- feat: add operations for each item which includes query, delete, close and so on @cjinhuo · 2024-11-15 · [#9df10bb](https://github.com/cjinhuo/blazwitcher/commit/9df10bb)
- feat: 为每个项目添加操作，包括查询、删除、关闭等 @cjinhuo · 2024-11-15 · [#9df10bb](https://github.com/cjinhuo/blazwitcher/commit/9df10bb)
