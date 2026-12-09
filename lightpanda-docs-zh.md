# Lightpanda 文档

## 什么是 Lightpanda？

Lightpanda 是一款为自动化和 AI Agent 从头构建的 AI 原生无头浏览器，适用于爬虫、抓取、测试，以及需要与动态网页交互的 Agent。它不是 Chromium、Blink 或 WebKit 的分支：它是一个全新的浏览器，用 Zig 编写。

Lightpanda 跳过将页面绘制到屏幕，并围绕自动化构建其他一切：JavaScript 执行、DOM，以及脚本所需的 Web API。结果是执行速度比无头 Chrome 快约 **9 倍**，峰值内存少约 **16 倍**。

Lightpanda 在您已经熟悉的接口上工作：

- **CDP 或 WebDriver**：Puppeteer、Playwright 和 Chromedp 通过 CDP 连接，方式与连接 Chrome 相同；Selenium 通过 W3C WebDriver 标准（classic 或 BiDi）驱动，Puppeteer 也可以使用 WebDriver BiDi。把客户端指向 Lightpanda 的端点，现有脚本即可继续使用。
- **MCP**：通过模型上下文协议（Model Context Protocol）从 AI 应用中控制浏览器。
- **HTTP API**：直接通过 HTTP 获取结果，无需编写或运行 CDP 脚本。

除此之外，Lightpanda 还提供 `lightpanda agent`，它与浏览器运行在同一进程中，直接驱动浏览器。您可以先用自然语言或斜杠命令描述任务，再把结果导出为 PandaScript——一段普通 JavaScript，运行时不需要 LLM 和 API 密钥。

适用于 AI Agent、LLM 训练、网页抓取和测试的快速 Web 自动化：

- **超低内存占用**：比无头 Chrome 少约 16 倍
- **超快执行速度**：比无头 Chrome 快约 9 倍
- **即时启动**：无需等待浏览器启动

> ⚠️ **注意**：使用 Lightpanda 时，请尊重网站的 robots.txt 文件，避免高频请求。DDoS 攻击可能会对小规模基础设施造成影响。
>
> Lightpanda 可以为您遵守 robots.txt，只需传递 `--obey-robots` 选项。

---

## 快速开始

在本快速入门指南中，您将连接 Puppeteer、Playwright 或其他客户端到 Lightpanda，并在 10 分钟内读取由 JavaScript 渲染的内容。

### 前置要求

使用 Puppeteer / Playwright（JavaScript）需要 [Node.js](https://nodejs.org/en/download) 22.23.4 或更高版本。

### 安装 Lightpanda 与客户端库

#### Puppeteer

在一个新的项目目录中：

```bash
npm init -y
npm pkg set type=module
npm install --save puppeteer-core @lightpanda/browser
```

#### Playwright（JavaScript）

```bash
npm init -y
npm pkg set type=module
npm install --save playwright-core @lightpanda/browser
```

#### Playwright / Selenium（Python）

```bash
curl -fsSL https://pkg.lightpanda.io/install.sh | bash -s "1.0.7"
export PATH="$HOME/.local/bin:$PATH"
pip install playwright
```

Selenium 将 `playwright` 换成 `selenium` 即可。

#### Chromedp（Go）

```bash
curl -fsSL https://pkg.lightpanda.io/install.sh | bash -s "1.0.7"
export PATH="$HOME/.local/bin:$PATH"
go mod init quickstart
go get github.com/chromedp/chromedp
```

其他安装方式：[Windows + WSL2](#windows--wsl2)、[Docker](#docker)、[包管理器](#包管理器)。

### 连接并读取 JavaScript 渲染的内容

下面的脚本会打开 [quotes.toscrape.com/js](https://quotes.toscrape.com/js/) 并打印第一条名言。这些名言由 JavaScript 渲染，因此普通 HTTP 请求只能拿到空列表：Lightpanda 会在脚本读取页面前执行这些 JavaScript。

#### Puppeteer 版本

保存为 `index.js`：

```javascript
'use strict'

import { CDPServer } from '@lightpanda/browser'
import puppeteer from 'puppeteer-core'

// 在本地空闲端口启动 Lightpanda
const server = await CDPServer.launch()
const browser = await puppeteer.connect({
  browserWSEndpoint: server.wsEndpoint,
})

const context = await browser.createBrowserContext()
const page = await context.newPage()

await page.goto('https://quotes.toscrape.com/js/')

const quote = await page.$eval('.quote .text', el => el.textContent)
console.log(quote)

await page.close()
await context.close()
await browser.disconnect()
await server.close()
```

#### Playwright 版本

保存为 `index.js`：

```javascript
import { CDPServer } from '@lightpanda/browser';
import { chromium } from 'playwright-core';

// 在本地空闲端口启动 Lightpanda
const server = await CDPServer.launch();
const browser = await chromium.connectOverCDP(server.wsEndpoint);

const context = await browser.newContext({});
const page = await context.newPage();

await page.goto('https://quotes.toscrape.com/js/');

const quote = await page.locator('.quote .text').first().textContent();
console.log(quote);

await page.close();
await context.close();
await browser.close();
await server.close();
```

### 运行

```bash
node index.js
```

`CDPServer.launch()` 会为脚本启动 Lightpanda。如需传递 `serve` 参数，请在 `args` 中列出，例如 `CDPServer.launch({ args: ['--obey-robots'] })`。

您应该会在终端看到打印出的第一条名言。

> ℹ️ **提示**：请尊重 `robots.txt`，避免对小站点高频请求。传递 `--obey-robots` 可让 Lightpanda 自动遵守 `robots.txt`。

### 连接已有的 CDP 服务器

如果您已经运行了 `lightpanda serve`，可以跳过 `CDPServer.launch()`，直接连接默认地址 `ws://127.0.0.1:9222`：

```javascript
import puppeteer from 'puppeteer-core';

const browser = await puppeteer.connect({
  browserWSEndpoint: "ws://127.0.0.1:9222",
});
```

### 投入生产：Lightpanda Cloud

导出您的 token 即可切换到 [Lightpanda Cloud](https://lightpanda.io/docs/run-on-lightpanda-cloud/getting-started)：

```bash
export LPD_TOKEN="your token here"
```

然后去掉 `CDPServer.launch()` 和 `server.close()`，连接云端：

```javascript
const browser = await puppeteer.connect({
  browserWSEndpoint: 'wss://euwest.cloud.lightpanda.io/ws?token=' + process.env.LPD_TOKEN,
})
```

Playwright 使用：

```javascript
const browser = await chromium.connectOverCDP(
  'wss://euwest.cloud.lightpanda.io/ws?token=' + process.env.LPD_TOKEN,
);
```

> 注意：BiDi 目前仅支持本地，Lightpanda Cloud 尚未暴露 BiDi 端点。

---

## 安装方式

### 包管理器

#### Homebrew

```bash
brew install lightpanda-io/browser/lightpanda
```

也可以使用最新 nightly 版本：

```bash
brew install lightpanda-io/browser/lightpanda-nightly
```

#### Arch Linux 用户仓库（AUR）

```bash
yay -S lightpanda-bin
```

也可以使用最新 nightly 版本：

```bash
yay -S lightpanda-nightly-bin
```

#### Debian/Ubuntu（APT）

从 [APT 仓库](https://github.com/lightpanda-io/browser-apt)安装。以下命令需要 root 权限，并已安装 `ca-certificates` 和 `curl`：

```bash
install -m 0755 -d /etc/apt/keyrings

curl -fsSL -o /etc/apt/keyrings/lightpanda.asc \
  https://apt.lightpanda.io/lightpanda.asc
curl -fsSL -o /etc/apt/sources.list.d/lightpanda.sources \
  https://apt.lightpanda.io/lightpanda.sources
chmod 0644 /etc/apt/keyrings/lightpanda.asc /etc/apt/sources.list.d/lightpanda.sources

apt-get update && apt-get install -y lightpanda
```

此后新版本会随常规 APT 升级一起更新。

#### Nix

Lightpanda 仓库是一个适用于 Linux x86_64 和 aarch64 的 [Nix flake](https://wiki.nixos.org/wiki/Flakes)。首次运行时 Nix 会从源码构建浏览器。

运行发行版：

```bash
nix run github:lightpanda-io/browser/1.0.7 -- --help
```

不带版本号（`github:lightpanda-io/browser`）时，Nix 会构建 `main` 分支的最新提交。

将其加入您自己的 flake：

```nix
{
  inputs.lightpanda.url = "github:lightpanda-io/browser/1.0.7";
}
```

#### npm

前置要求：

- Node.js 22.23.4 或更高版本
- Linux（glibc）或 macOS，x64 或 arm64

在 Node.js 项目目录中安装 [`@lightpanda/browser`](https://www.npmjs.com/package/@lightpanda/browser)，对应平台的浏览器二进制文件会一并安装：

```bash
npm install @lightpanda/browser
```

在 Docker 中请使用基于 Debian 的 Node.js 镜像（如 `node:22-slim`）：Alpine 镜像使用 musl，而该包只提供 glibc 二进制文件。

该包会运行其捆绑的浏览器发行版。如需运行其他发行版，可在同一项目目录中执行：

```bash
npx @lightpanda/browser install 1.0.6
```

将 `1.0.6` 替换为您想要的版本，或省略它以获取最新 nightly。二进制文件会下载到 `~/.cache/lightpanda-node` 并替换捆绑版本。

如需继续使用通过其他方式安装的 Lightpanda 二进制文件，请在项目根目录的 `.env` 文件中设置 `LIGHTPANDA_EXECUTABLE_PATH`：

```bash
echo "LIGHTPANDA_EXECUTABLE_PATH=$(which lightpanda)" >> .env
```

运行脚本时加载该文件：

```bash
node --env-file=.env index.js
```

该二进制文件的优先级高于捆绑版本，也高于 `npx @lightpanda/browser install` 下载的版本。

### 下载 nightly 构建

最新二进制文件可从 [nightly 构建](https://github.com/lightpanda-io/browser/releases/tag/nightly)下载，涵盖 Linux 和 MacOS。

#### Linux x86_64

```bash
curl -L -o lightpanda \
  https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-x86_64-linux && \
  chmod a+x ./lightpanda
```

#### Linux aarch64

```bash
curl -L -o lightpanda \
  https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-aarch64-linux && \
  chmod a+x ./lightpanda
```

#### MacOS aarch64

```bash
curl -L -o lightpanda \
  https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-aarch64-macos && \
  chmod a+x ./lightpanda
```

#### MacOS x86_64

```bash
curl -L -o lightpanda \
  https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-x86_64-macos && \
  chmod a+x ./lightpanda
```

运行任何命令之前，先验证二进制文件：

```bash
./lightpanda version
```

> **glibc 说明**：Linux 发布版二进制文件链接的是 glibc。在基于 musl 的发行版（Alpine 等）上会因缺少 glibc 动态链接器而报错 `cannot execute: required file not found`。当前发布版需要 glibc **2.35**（`x86_64`）或 **2.38**（`arm64`）：`debian:bookworm-slim`（2.36）在 `x86_64` 上可用，但在 `arm64` 上过低，请改用 `ubuntu:24.04`、`debian:trixie-slim` 或 `debian:forky-slim`，或从源码构建。
>
> **Android / Termux**：没有原生 Android 构建。Linux aarch64 二进制文件需要 glibc 加载器，而 Android 的 Bionic libc 不提供它。

### Windows + WSL2

Lightpanda 没有原生 Windows 二进制文件。请在 WSL 内按照 Linux 步骤安装。尚未安装 WSL？在管理员终端运行 `wsl --install`，重启后打开 `wsl`。

您的自动化客户端（Puppeteer、Playwright 等）可以在 WSL 内或 Windows 主机上运行。WSL 会自动转发 `localhost:9222`。

### Docker

Lightpanda 为 Linux amd64 和 arm64 提供官方 Docker 镜像：

```bash
docker run -d --name lightpanda -p 127.0.0.1:9222:9222 lightpanda/browser:latest
```

容器以非 root 用户 `lightpanda`（uid `1000`）运行。如果挂载卷用于下载或缓存，请确保该 uid 可写，例如在主机上执行 `chown 1000 <dir>`。

---

## 命令行使用

### 抓取 URL（fetch）

抓取一个或多个 URL，并将渲染结果转储到 stdout。每个 URL 都在自己的页面中加载并执行 JavaScript，因此得到的是最终 DOM，而不是原始服务器响应：

```bash
lightpanda fetch --obey-robots --log-level info --dump html https://demo-browser.lightpanda.io/campfire-commerce/
```

输出示例：

```bash
$time=1792158244214 $scope=telemetry $level=info $msg="telemetry status" disabled=false
$time=1792158244217 $scope=frame $level=info $msg="navigation start" $page=1 url=https://demo-browser.lightpanda.io/campfire-commerce/ method=GET reason=address_bar body=false type=root
$time=1792158244341 $scope=browser $level=info $msg="executing script" $page=1 src=https://demo-browser.lightpanda.io/campfire-commerce/script.js kind=javascript
<!DOCTYPE html>
...
```

使用 `--dump` 选择输出格式：

- `--dump html`：最终 DOM
- `--dump markdown`：直接转换为 Markdown
- `--dump png` / `--dump pdf`：页面的纯文本渲染（如 `--dump png > page.png`）
- `--dump structured_data`：以 JSON 输出页面的 JSON-LD、OpenGraph、Twitter card、meta 和 link 标签
- `--dump wpt`：以 JSON 输出单个 WPT 测试结果

`--wait-until`、`--wait-ms`、`--wait-selector` 和 `--wait-script` 用于调整转储前的等待时间。

### 启动 CDP 服务器（serve）

以服务器模式启动 Lightpanda，供自动化客户端连接。默认使用 CDP（Chrome DevTools Protocol）：

```bash
lightpanda serve --obey-robots
```

```bash
$time=1792158249294 $scope=note $level=note $msg="server running" address=127.0.0.1:9222 max_connections=16208 max_browser_connections=16
```

默认监听 `127.0.0.1:9222`。

- 使用 `--protocol webdriver` 改为 WebDriver：HTTP 上的 classic，以及 WebSocket 上的 BiDi。
- 使用 `--protocol cdp --protocol webdriver` 在同一端口同时提供 CDP 和 WebDriver。
- 使用 `--unix-socket /path/to/lightpanda.sock` 监听 Unix 域套接字（仅所有者可访问，权限 0600）。

启动后可连接以下客户端：

- CDP：[Puppeteer](https://lightpanda.io/docs/usage/cdp/puppeteer)、[Playwright](https://lightpanda.io/docs/usage/cdp/playwright)、[Chromedp](https://lightpanda.io/docs/usage/cdp/chromedp)
- WebDriver（需 `--protocol webdriver`）：[Puppeteer](https://lightpanda.io/docs/usage/bidi/puppeteer)、[Selenium](https://lightpanda.io/docs/usage/bidi/selenium)

### Agent 模式（agent）

以交互式 AI agent 的方式启动 Lightpanda，用自然语言浏览 Web：

```bash
lightpanda agent
```

agent 会自动从环境变量检测 API 密钥，并打开 REPL。您也可以执行单个任务后退出：

```bash
lightpanda agent --task "top story on news.ycombinator.com?"
```

不使用 LLM（仅斜杠命令）：

```bash
lightpanda agent --no-llm
```

支持的提供商包括 Anthropic、OpenAI、Gemini、Google Vertex AI、Mistral、Hugging Face、Vercel AI Gateway、OpenRouter、任何 OpenAI 兼容端点（`OPENAI_BASE_URL`）、Ollama / llama.cpp / LLMD 本地模型，以及使用 ChatGPT 订阅的 OpenAI Codex。

常用命令：

```bash
lightpanda agent --provider gemini --task "..."            # 强制指定提供商
lightpanda agent --list-models                              # 列出可用模型
lightpanda agent --provider vertex --task "..."             # Vertex AI
lightpanda agent --provider vercel --model moonshotai/kimi-k2
lightpanda agent --provider openrouter --model anthropic/claude-sonnet-5
OPENAI_BASE_URL=https://my-gateway/v1 OPENAI_API_KEY=... lightpanda agent
```

在 REPL 中使用 `/save <script>.js` 可将当前会话保存为 PandaScript，之后无需 LLM 即可重放：

```bash
lightpanda run script.js
```

### MCP 服务器（mcp）

以 MCP（Model Context Protocol）服务器模式启动，用 LLM 控制浏览器：

```bash
lightpanda mcp
```

添加到 MCP 配置：

```json
{
  "mcpServers": {
    "lightpanda": {
      "command": "/path/to/lightpanda",
      "args": ["mcp"]
    }
  }
}
```

- `--tools goto,tree,click`：只暴露指定工具，避免工具定义占用客户端上下文。
- `lightpanda mcp --list-tools`：列出所有可用工具名称。

#### HTTP 传输与独立会话

要让一个进程服务多个 agent，为 MCP 服务器指定端口，改用 HTTP：

```bash
lightpanda mcp --port 9223
```

客户端向 `http://host:9223/mcp` POST JSON-RPC。每个连接路由到独立浏览会话（独立页面、Cookie 和内存）：

- 未携带 `Mcp-Session-Id` 执行 `initialize` 会分配新会话，id 通过响应头返回；后续请求携带该 id 即可保持隔离。
- 两个 agent 使用相同的 `Mcp-Session-Id` 会共享同一个浏览上下文。
- `session_new`、`session_list`、`session_close` 用于显式管理会话；`DELETE /mcp` 可关闭会话。

`run` 工具会在调用者会话中运行 PandaScript，返回控制台输出和返回值，支持可选的 `timeout`（毫秒，默认 60000）。例如：

```bash
curl -s http://127.0.0.1:9223/mcp -H 'Content-Type: application/json' -d '{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": { "name": "run", "arguments": { "script":
    "const page = new Page();\nawait page.goto(\"https://example.com\");\nreturn page.extract({ title: \"title\", links: [\"a\"] });" } }
}'
```

Agent skill 位于 [lightpanda-io/agent-skill](https://github.com/lightpanda-io/agent-skill)：

```bash
npx skills add lightpanda-io/agent-skill
```

### 运行脚本（run）

运行已保存的 PandaScript（`.js` 自动化脚本）后退出。不调用 LLM，也不需要 API 密钥：

```bash
lightpanda run script.js
```

或从 stdin 读取：

```bash
cat script.js | lightpanda run -
```

### Shell 补全（completion）

`lightpanda completion <bash | fish | zsh>` 会打印命令、参数及其值的补全脚本：

```bash
lightpanda completion fish > ~/.config/fish/completions/lightpanda.fish
lightpanda completion bash > ~/.local/share/bash-completion/completions/lightpanda
lightpanda completion zsh > ~/.zfunc/_lightpanda
```

对于 zsh，需要在 `compinit` 之前设置 `fpath=(~/.zfunc $fpath)`。更新 Lightpanda 后请重新生成补全脚本。

---

## 配置选项

### 环境变量

#### LIGHTPANDA_DISABLE_TELEMETRY

- **作用**：禁用使用遥测数据收集
- **取值**：`true` / `false`
- **默认值**：`false`（启用数据收集）
- **示例**：

```bash
export LIGHTPANDA_DISABLE_TELEMETRY=true
./lightpanda serve --host 127.0.0.1 --port 9222
```

> 📋 默认情况下，Lightpanda 会收集并发送使用遥测数据。您可以通过设置环境变量 `LIGHTPANDA_DISABLE_TELEMETRY=true` 来禁用此功能。隐私政策：https://lightpanda.io/privacy-policy

#### LIGHTPANDA_DISABLE_CORE_DUMP

- **作用**：在启动时将软 `RLIMIT_CORE` 置零，禁止崩溃核心转储
- **取值**：任意值
- **示例**：

```bash
export LIGHTPANDA_DISABLE_CORE_DUMP=1
```

#### LIGHTPANDA_EXECUTABLE_PATH

- **作用**：让 npm 包 `@lightpanda/browser` 使用指定路径的 Lightpanda 二进制文件
- **示例**：

```bash
echo "LIGHTPANDA_EXECUTABLE_PATH=$(which lightpanda)" >> .env
node --env-file=.env index.js
```

---

## 功能特性

### 已实现的核心功能

- ✅ CORS
- ✅ HTTP 加载器（Libcurl）
- ✅ HTML 解析器（html5ever）
- ✅ DOM 树
- ✅ JavaScript 支持（V8 引擎）
- ✅ DOM APIs
- ✅ Ajax
  - ✅ XHR API
  - ✅ Fetch API
- ✅ DOM 与 Markdown 输出
- ✅ CDP/WebSocket 服务器
- ✅ 点击操作
- ✅ 表单输入
- ✅ Cookies
- ✅ 自定义 HTTP 头部
- ✅ 代理支持
- ✅ 网络拦截
- ✅ 遵守 robots.txt（使用 `--obey-robots` 选项）
- ✅ CDP 与 WebDriver Bidi
- ✅ 广告拦截器
- ✅ 为 agent 构建的布局（持续改进中）

完整详情请见 [Web Platform Tests 结果](https://perf.lightpanda.io/wpt)。

> 📝 **注意**：Web API 有数百个。开发浏览器（即使只是无头模式）是一项巨大的任务。功能覆盖范围将随着时间的推移而增加。

### 主要接口

- **CDP**：Puppeteer、Playwright、Chromedp
- **WebDriver / BiDi**：Selenium、Puppeteer
- **MCP**：通过 stdio 或 HTTP 供 AI 应用调用
- **HTTP API**：直接通过 HTTP 获取结果
- **Agent**：`lightpanda agent`，在同一进程内用自然语言驱动浏览器，并可导出 PandaScript

---

## 性能对比

Lightpanda 发布了两项针对无头 Chrome 的基准测试。数据来自 [demo 仓库的 BENCHMARKS.md](https://github.com/lightpanda-io/demo/blob/main/BENCHMARKS.md)。

### 大规模爬取（933 个页面）

在 AWS m5.xlarge 实例上，用 chromedp 通过 CDP 驱动两种浏览器，抓取 933 个页面：

| 并行任务 | Lightpanda 耗时 | Lightpanda 内存峰值 | Chrome 耗时 | Chrome 内存峰值 |
| --- | --- | --- | --- | --- |
| 1 | 0:51.68 | 27.2M | 1:22.83 | 1.3G |
| 5 | 0:11.70 | 43.9M | 0:45.66 | 1.6G |
| 10 | 0:06.76 | 63.7M | 0:45.62 | 1.7G |
| 25 | 0:04.81 | 123.0M | 0:46.70 | 2.0G |
| 100 | 0:05.23 | 410.2M | 1:09.37 | 4.2G |

在 25 个并行任务时，Lightpanda 用 **4.81 秒 / 123MB** 完成，Chrome 则需要 **46.70 秒 / 2.0GB**：约 **9 倍更快、16 倍更轻**。

### 单页自动化（100 次加载与提取）

使用 Puppeteer 通过 CDP 重复执行相同的加载与提取任务 100 次：

| 浏览器 | 平均耗时 | 总耗时（100 次） | 内存峰值 | CPU 峰值 |
| --- | --- | --- | --- | --- |
| Lightpanda | 16ms | 1,698ms | 21.2M | 4.6% |
| Chrome 143.0.7499.109 | 185ms | 18,551ms | 402.1M | 158.6% |

Lightpanda 完成同样的 100 次运行约 **11 倍更快**，峰值内存约 **19 倍更少**。

### AI agent 任务完成度

在 AssistantBench 上，Lightpanda 的 MCP 工具得分 **66.7%**，而基于 Chromium 的 agent 工具 agent-browser 为 57.6%；在 GAIA Level 1 上，Lightpanda MCP 为 86.8%，agent-browser 为 84.9%。

---

## 为什么选择 Lightpanda？

### JavaScript 执行在现代 Web 中必不可少

过去，简单的 HTTP 请求就足以完成 Web 自动化。但情况已经不同了。如今 JavaScript 驱动着大部分 Web：

- Ajax、单页应用、无限加载、即时搜索
- JS 框架：React、Vue、Angular 等等

### Chrome 不是正确的工具

在服务器上运行完整的桌面浏览器可行，但扩展性很差。成百上千个 Chrome 实例非常昂贵：

- 对 RAM 和 CPU 要求高
- 难以大规模打包、部署和维护
- 许多功能在无头场景中并不必要

### Lightpanda 为性能而生

要让 JavaScript 拥有真正的性能，必须从头构建，而不是 fork Chromium：

- 不基于 Chromium、Blink 或 WebKit
- 使用 Zig 编写，这是一种具有显式内存控制的低级语言
- 以 agent 需要的方式理解页面，而不是人类的方式

---

## 技术栈

### 使用 Zig 构建

Lightpanda 使用 Zig **0.17.0** 编写。您需要安装正确版本才能构建项目。

### 依赖项

- **V8 引擎**：JavaScript 执行
- **Libcurl**：HTTP 请求
- **html5ever**：HTML 解析

### 构建前置要求

#### Debian/Ubuntu 系统

```bash
sudo apt install xz-utils ca-certificates \
pkg-config libglib2.0-dev \
clang make curl git
```

`pkg-config` 和 `libglib2.0-dev` 仅在从源码构建 V8 时需要。您还需要安装 Rust。

#### 使用 Nix 的系统

```bash
nix develop
```

#### MacOS

```bash
brew install cmake
```

---

## 从源码构建

### 编译和运行

先运行一次 `make download-v8` 获取预编译的 V8 归档文件；`make` 和 `zig build` 都会使用它。如果没有执行或下载失败，构建会从源码编译 V8，耗时数分钟。

然后使用 `make build` 构建整个浏览器，或使用 `make build-dev` 进行调试构建。您也可以直接使用 zig 命令：

```bash
zig build run
```

### 嵌入 V8 快照

Lightpanda 使用 V8 快照。`make build` 会构建并嵌入它。使用普通 `zig build` 时，快照会在启动时创建，除非您嵌入它：

1. 生成快照：

```bash
zig build snapshot_creator -- src/snapshot.bin
```

2. 使用快照二进制文件构建：

```bash
zig build -Dsnapshot_path=../../snapshot.bin
```

详见 [#1279](https://github.com/lightpanda-io/browser/pull/1279)。

---

## 测试

### 单元测试

```bash
make test                                       # 运行所有测试
make test F="server"                            # 按子字符串过滤
TEST_FILTER="WebApi: #selector_all" make test   # 过滤主测试 + 子测试（分隔符：#）
TEST_VERBOSE=true make test
TEST_FAIL_FIRST=true make test
METRICS=true make test                          # 以 JSON 捕获分配/耗时指标
TEST_JOBS=1 make test                           # 在单个进程中运行
```

### 端到端测试

将 demo 仓库克隆到 `../demo` 目录，安装 demo 的 Node.js 依赖，并安装 Go > v1.24：

```bash
make end2end
```

### Web Platform Tests

Lightpanda 针对标准化的 Web Platform Tests 进行测试，使用一个包含自定义 `testharnessreport.js` 的 fork 版本，结果每日发布在 https://perf.lightpanda.io/wpt。

#### 配置 WPT HTTP 服务器

1. 克隆包含 fork 分支的仓库：

```bash
git clone -b fork --depth=1 git@github.com:lightpanda-io/wpt.git
```

2. 进入 `wpt/` 目录，在您的 `/etc/hosts` 中安装自定义域名：

```bash
./wpt make-hosts-file | sudo tee -a /etc/hosts
```

3. 生成 `MANIFEST.json`：

```bash
./wpt manifest
```

#### 运行 WPT 测试套件

1. 从 `wpt/` 目录启动 HTTP 服务器：

```bash
./wpt serve
```

2. 运行 Lightpanda：

```bash
zig build -Dwpt_extensions run -- serve \
    --ws-max-concurrent 64 \
    --insecure-disable-tls-host-verification \
    --load-resources iframe \
    --load-resources image \
    --load-resources worker \
    --load-resources stylesheet
```

3. 从 Demo 的克隆目录启动 wptrunner：

```bash
cd wptrunner && go run .
```

或运行特定测试：

```bash
cd wptrunner && go run . Node-childNodes.html
```

`wptrunner` 命令接受 `--summary` 和 `--json` 选项来修改输出，`--concurrency` 定义并发限制。

不使用运行器检查单个测试用例：

```bash
zig build -Dwpt_extensions run -- fetch \
    --insecure-disable-tls-host-verification \
    --load-resources worker \
    --load-resources iframe \
    --dump wpt \
    --wait-script "window.report && report.complete" \
    "http://web-platform.test:8000/dom/nodes/Node-childNodes.html"
```

> ⚠️ **警告**：运行整个测试套件将花费很长时间。此时以 `fast` 模式构建可使测试更快：

```bash
zig build -Dwpt_extensions -Doptimize=fast run -- serve ...
```

---

## 贡献

请参阅 [CONTRIBUTING.md](https://github.com/lightpanda-io/browser/blob/main/CONTRIBUTING.md) 了解贡献指南。

在 pull request 过程中，您必须签署我们的 CLA（贡献者许可协议），否则我们将无法接受您的贡献。

- Discord：https://discord.gg/K63XeymfB5

---

## 许可证

本项目采用 AGPL-3.0 许可证分发。详见 LICENSE 文件。

---

## 关于 Lightpanda

从头开始构建 Web 浏览器是一个巨大的挑战，很少有人尝试过。

我们接受了这个挑战，因为自动化和 AI 需要一个新的基础，而不是对旧技术栈的包装。

在我们之前的公司，我们每天抓取数百万网页，花了数年时间忍受使用 Chrome 扩展爬虫基础设施的痛苦。

我们知道唯一的真正解决方案是重新开始。

Lightpanda 在这里改变游戏规则。我们希望让开发者和企业能够用更少的资源做更多的事情。

我们正在构建一些雄心勃勃且非传统的东西。

加入我们吧！

---

## 相关链接

- **官方网站**: https://lightpanda.io
- **GitHub 仓库**: https://github.com/lightpanda-io/browser
- **文档仓库**: https://github.com/lightpanda-io/docs
- **Docker 镜像**: https://hub.docker.com/r/lightpanda/browser
- **演示仓库**: https://github.com/lightpanda-io/demo
- **WPT Fork**: https://github.com/lightpanda-io/wpt
- **Agent Skill**: https://github.com/lightpanda-io/agent-skill
- **WPT 结果**: https://perf.lightpanda.io/wpt

---

## 状态

Lightpanda 正在积极开发中。稳定性和覆盖率持续提升，许多网站现在已经可以正常工作。

您仍可能遇到错误或崩溃。如果是这样，请提交 issue 并附上具体细节。

---

*最后更新时间：2026 年 12 月 9 日*
