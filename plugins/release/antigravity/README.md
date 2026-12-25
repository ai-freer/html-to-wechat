# HTML-to-WeChat

把 Agent 生成的 HTML 文章交付为公众号富文本、图集、口播稿或飞书文档。

Turn an HTML article into WeChat Official Account rich text, an image-card set, a spoken script, or a Feishu document. A single skill (`skills/html-to-wechat/SKILL.md`) routes each request to the right workflow in `modes/*/MODE.md`, checks the source first, and runs the conversion locally.

## Install

From GitHub (once pushed to `main`):

```bash
agy plugin install https://github.com/ai-freer/html-to-wechat/tree/main/plugins/release/antigravity
```

From a local checkout:

```bash
agy plugin install ./plugins/release/antigravity
```

In an interactive `agy` session, you can also run `/plugin install /path/to/plugins/release/antigravity`, or place this folder at `~/.gemini/config/plugins/html-to-wechat` (global) or `.agents/plugins/html-to-wechat` (workspace-only).

## Use it

Give Antigravity an HTML file and say what you want (for example "把这篇 HTML 转成公众号富文本" or "turn this article into a spoken script"), click a starter prompt chip in **Customizations > Installed**, or invoke `/html-to-wechat`.

## Requirements

Node.js 20.19+ and npm. Install locked dependencies on first use inside the installed plugin directory (for global installs, `~/.gemini/config/plugins/html-to-wechat`):

```bash
node skills/html-to-wechat/scripts/setup.mjs
```

Lifecycle scripts are disabled during installation (`--ignore-scripts`). Optional screenshot and width measurement require `--with-browser` and an existing browser pointed to via `PUPPETEER_EXECUTABLE_PATH`.

## What it runs and sends

- **Local conversion:** bundled Node.js scripts read your HTML and write results to your active workspace. The plugin adds no telemetry, credentials, or background services.
- **npm:** first-time setup downloads locked packages from the npm registry.
- **Preview links:** image-set and spoken-script links open static pages on `ai-freer.github.io`, with the content carried in the link's `#` fragment.
- **Image generation:** the plugin bundles no image service; it uses your host's image tool only after you authorize it, sending prompts to that service.
- **Feishu:** local XML export needs no login. Creating or updating cloud documents and uploading media go through your own `lark-cli` account only after you authorize it.

## License

[MITNC v1.0](skills/html-to-wechat/LICENSE) ([MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc/blob/v1.0/LICENSE)). Bundled JSZip keeps its own license.

Source: https://github.com/ai-freer/html-to-wechat
