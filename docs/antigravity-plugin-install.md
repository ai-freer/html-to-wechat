# 在 Antigravity 中安装 HTML-to-WeChat 插件

本页说明 Google Antigravity（App、IDE 与 `agy` CLI）的插件安装、依赖准备与边界。插件包含公众号富文本、图集、口播稿和飞书本地导出四个工作流，不内置生图服务、浏览器或飞书凭据。

## 安装方式

### 方式一：从 GitHub 子目录安装（推荐，推送后可用）

以下 GitHub 命令只有在对应提交已推送到公开仓库 `main` 分支后才能给其他人使用：

```bash
agy plugin install https://github.com/ai-freer/html-to-wechat/tree/main/plugins/release/antigravity
```

### 方式二：从本机目录安装（本地源码或尚未推送时）

```bash
agy plugin install /绝对路径/html-to-wechat/plugins/release/antigravity
```

也可以在交互式 `agy` 会话内运行 `/plugin install /绝对路径/html-to-wechat/plugins/release/antigravity`，或将完整插件目录直接放到以下位置之一：

- **全局生效**：`~/.gemini/config/plugins/html-to-wechat/`
- **仅当前工作区生效**：`<项目>/.agents/plugins/html-to-wechat/`

> 仓库根的 `.agents/plugins/marketplace.json` 仅供 Codex 使用，不会与 Antigravity 冲突：Antigravity 仅扫描 `.agents/plugins/<插件目录>/plugin.json` 子目录，忽略同级文件。

### 跨端同步与调用

Antigravity App、Antigravity IDE 与 `agy` CLI 共用 `~/.gemini/config/plugins/`。安装后：

- 在终端运行 `agy plugin list --json` 核对启用状态与发现的 Skill（`html-to-wechat`）。
- 在 Antigravity App 的 **Customizations > Installed** 可查看插件卡片、README、建议提示词（`suggestedPrompts`），并可直接开关插件。
- 对话中可通过自然语言触发，或输入 `/html-to-wechat` 显式调用。

## 依赖准备与升级行为

插件要求 **Node.js 20.19+** 和 **npm**。构建产物**不包含 `node_modules`**，全局安装会落位到 `~/.gemini/config/plugins/html-to-wechat/`。

首次使用时，按**实际安装的插件副本**内 `skills/html-to-wechat/SKILL.md` 的说明安装锁定依赖（安装过程默认禁用 npm lifecycle scripts）：

```bash
node ~/.gemini/config/plugins/html-to-wechat/skills/html-to-wechat/scripts/setup.mjs
```

> 若由工作区内的 Agent 代为执行上述命令，向工作区外的 `~/.gemini/config/plugins/` 写入 `node_modules` 需要用户确认（除非开启了 `allowNonWorkspaceAccess`）；也可以直接在本地终端执行该命令。

- **升级或重装**：更新插件会替换 `~/.gemini/config/plugins/html-to-wechat/` 目录内容，升级后需重新执行一次 `setup.mjs`。
- **可选能力与外部前提**：截图与测宽另需 `node .../scripts/setup.mjs --with-browser` 及本机已有浏览器（通过 `PUPPETEER_EXECUTABLE_PATH` 指定）；飞书本地 XML 导出无需登录，云端创建与上传另需 `lark-cli`、账号及单独授权；图集真出图需宿主生图工具及单独授权。

## 与独立同名 Skill 的优先级关系

按 Antigravity 的加载优先级（从高到低）：

1. 工作区发现（`<项目>/.agents/`）
2. 工作区声明配置（`<项目>/.agents/skills.json` / `plugins.json`）
3. 全局发现（`~/.gemini/config/plugins/`、`~/.gemini/config/skills/`）
4. 内置能力
5. 全局声明配置（`~/.gemini/config/skills.json`，例如挂载 `~/.agents/skills`）

因此，安装到 `~/.gemini/config/plugins/html-to-wechat/` 的插件优先级**高于**通过 `~/.gemini/config/skills.json` 引入的 `~/.agents/skills/html-to-wechat`，但**低于**当前项目工作区下的 `.agents/skills/html-to-wechat`。为避免版本混用，建议只保留单一来源（启用插件后可移除旧的独立副本，或在 `~/.gemini/config/skills.json` 的 `exclude` 中排除 `html-to-wechat`）。

## 已验证与待验收边界

- **仓库内已验证**：`agy plugin validate --strict --json plugins/release/antigravity` 零错误零警告（识别 1 个 Skill `html-to-wechat`）；`node plugins/test.mjs` 在隔离临时目录完成 `setup.mjs` 依赖安装及公众号富文本、图集 payload、口播提取、飞书本地 XML 四条本地路径冒烟。
- **尚未完成宿主实测**：尚未通过 `agy plugin install` 实际写入用户本机 `~/.gemini/config/plugins/`，尚未在新会话中实测 `/html-to-wechat` 与自然语言路由，也未执行真实生图、飞书云端写入、公众号后台保存或手机预览。用户未授权时不执行上传、发布、生图或云端写入。

## 维护发布包

`plugins/antigravity/` 是清单（`plugin.json`）、图标（`assets/icon.png`）与插件内 `README.md` 的源码目录；`plugins/release/antigravity/` 是提交到仓库供安装分发的完整构建产物；`skill/` 与共享转换实现是能力开发源。

更新源码或版本号后，统一修改版本号并刷新/校验产物：

```bash
node plugins/release.mjs
node plugins/release.mjs --check
node plugins/test.mjs
agy plugin validate --strict plugins/release/antigravity
```
