# auto-demo-recorder

[English](./README.md) | 简体中文

按需录制终端与浏览器演示视频并自动完成 AI 画面标注的 CLI 工具，既适合开发者手动调用，也能直接交给 Agent 驱动。

## 功能特性

- **终端录制**：基于 VHS 将 CLI/TUI 交互过程录制为 MP4 或 GIF
- **浏览器录制**：基于 Playwright（chromium/firefox/webkit）录制 Web UI 操作流程
- 基于 Claude Vision 的逐帧分析与标注
- 通过 YAML 灵活编排录制场景
- 同时提供 CLI 工具与 MCP Server，便于 Agent 集成
- 临时即席录制模式（无需提前写配置文件）
- 多次录制间的回归差异检测
- 会话总览报告：多场景运行自动生成汇总的 `session-report.json`
- 多语言标注支持（通过 `annotation.language` 配置）
- Watch 监听模式：源码变更时自动重录
- CI/CD GitHub Action：PR 自动录制 Demo、上传产物并回帖回归摘要

## 前置依赖

```bash
# 终端录制依赖
brew install vhs ffmpeg

# 浏览器录制依赖（安装 Playwright 浏览器）
npx playwright install
```

如需启用 AI 标注，设置 Anthropic API Key：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

若暂无 API Key，可通过 `--no-annotate` 关闭标注。

## 安装

```bash
npm install -g auto-demo-recorder
```

## 使用方式

### 初始化项目配置

```bash
demo-recorder init                 # 生成终端录制模板
demo-recorder init --browser       # 生成浏览器录制模板
demo-recorder init --from-existing # 自动探测当前项目类型
```

支持的自动探测类型：Node.js（`package.json`）、Rust（`Cargo.toml`）、Go（`go.mod`）、Python（`pyproject.toml`/`setup.py`）、Make（`Makefile`）。

### 终端录制

```bash
# 在包含 demo-recorder.yaml 的项目目录下运行
demo-recorder record
demo-recorder record --scenario basic-navigation
demo-recorder record --format gif          # 输出 GIF 方便嵌入 README
demo-recorder record --no-annotate         # 跳过 AI 标注
demo-recorder record --quiet               # 静默输出，隐藏进度信息
```

### 浏览器录制

```bash
# 使用配置中的 browser_scenarios
demo-recorder record --backend browser
demo-recorder record --backend browser --scenario homepage

# 临时即席浏览器录制
demo-recorder record --adhoc --backend browser \
  --url "http://localhost:3000" \
  --steps "click:#login-btn,fill:#email=user@test.com,click:#submit,sleep:2s"
```

### 临时即席终端录制

```bash
demo-recorder record --adhoc \
  --command "./my-tui" \
  --steps "j,j,j,Enter,sleep:2s,q"
```

### 对比两次录制以排查回归

```bash
demo-recorder diff path/to/baseline/report.json path/to/current/report.json
```

检测到回归时返回退出码 1，可直接接入 CI 流水线。

### Watch 监听模式

```bash
demo-recorder watch                        # 监听并重录全部场景
demo-recorder watch --scenario basic       # 仅监听指定场景
```

监控源码文件改动并自动重录，可在 `demo-recorder.yaml` 中配置匹配规则：

```yaml
watch:
  include: ["src/**/*"]
  exclude: ["node_modules/**", "dist/**", ".demo-recordings/**"]
  debounce_ms: 500
```

### 其他命令

```bash
demo-recorder list       # 列出可用场景（终端 + 浏览器）
demo-recorder validate   # 校验配置文件
demo-recorder last       # 查看最近一次录制信息
demo-recorder serve      # 启动 MCP Server 供 Agent 调用
```

## 配置说明

### 终端录制配置

```yaml
project:
  name: my-cli-tool
  description: "My CLI/TUI project"
  build_command: "make build"

recording:
  backend: vhs          # 默认后端
  width: 1200
  height: 800
  font_size: 16
  theme: "Catppuccin Mocha"
  fps: 25
  max_duration: 60

scenarios:
  - name: "basic"
    description: "Basic interaction"
    setup:
      - "./my-tool init"
    steps:
      - { action: "type", value: "./my-tool", pause: "2s" }
      - { action: "key", value: "j", pause: "500ms" }
      - { action: "key", value: "q", pause: "500ms" }
```

### 浏览器录制配置

```yaml
project:
  name: my-web-app
  description: "My web application"
  build_command: "npm run build"

recording:
  backend: browser
  browser:
    headless: true
    browser: chromium    # 可选 firefox、webkit
    viewport_width: 1280
    viewport_height: 720
    timeout_ms: 30000
    device_scale_factor: 1
    record_video: true

browser_scenarios:
  - name: "login-flow"
    description: "User login flow"
    url: "http://localhost:3000"
    steps:
      - { action: "click", value: "#login-btn", pause: "1s" }
      - { action: "fill", value: "#email", text: "user@test.com", pause: "500ms" }
      - { action: "fill", value: "#password", text: "secret", pause: "500ms" }
      - { action: "click", value: "#submit", pause: "2s" }
      - { action: "wait", value: ".dashboard", pause: "1s" }
      - { action: "screenshot", value: "dashboard.png" }
```

### 浏览器步骤动作

| Action | Value | Text | 说明 |
|--------|-------|------|------|
| `navigate` | URL | — | 跳转到指定 URL |
| `click` | CSS 选择器 | — | 点击元素 |
| `fill` | CSS 选择器 | 填入文本 | 向输入框填值 |
| `type` | 文本 | — | 模拟键盘输入文本 |
| `key` | 按键名 | — | 按下按键（如 Enter、Tab） |
| `sleep` | 时长 | — | 等待指定时间（如 `"2s"`、`"500ms"`） |
| `scroll` | 像素数 | — | 纵向滚动 |
| `hover` | CSS 选择器 | — | 悬停在元素上 |
| `select` | CSS 选择器 | 选项值 | 选择下拉框选项 |
| `screenshot` | 文件名 | — | 截取屏幕截图 |
| `wait` | CSS 选择器 | — | 等待元素出现 |

完整配置示例见 [examples/demo-recorder.yaml](examples/demo-recorder.yaml)。

## 输出产物

录制结果保存在 `.demo-recordings/` 目录下：

```
.demo-recordings/
├── latest -> 2026-04-11_14-30/
└── 2026-04-11_14-30/
    ├── session-report.json          # 多场景汇总报告
    ├── basic-navigation/
    │   ├── raw.mp4                  # 终端为 mp4/gif，浏览器为 webm
    │   ├── annotated.mp4
    │   ├── thumbnail.png
    │   └── report.json
    └── login-flow/
        ├── raw.webm
        ├── annotated.mp4
        ├── thumbnail.png
        └── report.json
```

单次录制多个场景时，会在时间戳目录根层生成 `session-report.json`，汇总整体状态、缺陷总数、总时长以及逐场景摘要。

自动回归对比：若同场景已有历史录制，`record` 会自动比对报告并在结果中附带回归信息。

## MCP Server

可直接接入 Claude Code、Cursor 等 Agent 客户端：

```json
{
  "mcpServers": {
    "demo-recorder": {
      "command": "npx",
      "args": ["auto-demo-recorder", "serve"],
      "env": {
        "ANTHROPIC_API_KEY": "sk-ant-..."
      }
    }
  }
}
```

MCP 工具 `demo_recorder_record` 通过 `backend` 参数同时支持 `vhs` 与 `browser` 两种后端。

## CI/CD 集成

仓库已内置开箱即用的 GitHub Actions 工作流：`.github/workflows/demo-record.yml`。

### 配置方式

1. 将 `ANTHROPIC_API_KEY` 添加为仓库 Secret（可选——缺省时自动跳过标注）
2. 工作流会在每次 PR 创建与同步时自动触发，也支持手动触发

### 执行内容

- 在 Ubuntu Runner 上安装 VHS + ffmpeg
- 运行 `demo-recorder record` 录制全部场景（或手动触发时指定单个场景）
- 与先前录制执行回归比对
- 将录制产物上传为 GitHub Actions Artifacts（保留 14 天）
- 在 PR 中维护一条置顶评论，汇总录制结果与回归情况

### 手动触发

进入 `Actions > Demo Recording > Run workflow`，可按需填写要录制的场景名。

## 编程接口（Programmatic API）

```typescript
import { record, recordBrowser, loadConfig } from 'auto-demo-recorder';

// 终端录制
const config = await loadConfig('demo-recorder.yaml');
const result = await record({ config, scenario: config.scenarios[0], projectDir: '.' });

// 浏览器录制
const browserResult = await recordBrowser({
  config,
  scenario: config.browser_scenarios[0],
  projectDir: '.',
});
```

## 许可

MIT
