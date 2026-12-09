<p align="center">
  <a href="https://lightpanda.io"><img src="https://cdn.lightpanda.io/assets/images/logo/lpd-logo.png" alt="Logo" height=170></a>
</p>
<h1 align="center">Lightpanda 浏览器</h1>
<p align="center">
<strong>专为 AI Agent 和自动化从头构建的无头浏览器。</strong><br>
不是 Chromium 的分支，不是 WebKit 的补丁。一个全新的浏览器，用 Zig 编写。<br>
比 Chromium 轻 16 倍，快 9 倍。
</p>

<div align="center">

[![License](https://img.shields.io/github/license/lightpanda-io/browser)](https://github.com/lightpanda-io/browser/blob/main/LICENSE)
[![Twitter Follow](https://img.shields.io/twitter/follow/lightpanda_io)](https://twitter.com/lightpanda_io)
[![GitHub stars](https://img.shields.io/github/stars/lightpanda-io/browser)](https://github.com/lightpanda-io/browser)
[![Discord](https://img.shields.io/discord/1391984864894521354?style=flat-square&label=discord)](https://discord.gg/K63XeymfB5)

</div>
<div align="center">

[<img width="350px" alt="执行时间：Lightpanda 比无头 Chrome 快 9 倍" src="https://cdn.lightpanda.io/assets/images/github/execution-time-v2.svg">
](https://github.com/lightpanda-io/demo)
&emsp;
[<img width="350px" alt="内存峰值：Lightpanda 比无头 Chrome 少用 16 倍" src="https://cdn.lightpanda.io/assets/images/github/memory-frame-v2.svg">
](https://github.com/lightpanda-io/demo)
</div>

## 基准测试

在 AWS EC2 m5.large 实例上，通过网络请求 933 个真实网页。
详见[基准测试详情](https://github.com/lightpanda-io/demo/blob/main/BENCHMARKS.md#crawler-benchmark)。

| 指标 | Lightpanda | 无头 Chrome | 差异 |
| :---- | :---- | :---- | :---- |
| 内存（100 页峰值） | 123MB | 2GB | 约少 16 倍 |
| 执行时间（100 页） | 5s | 46s | 约快 9 倍 |

## 快速开始

> [!TIP]
> 正在使用 Claude Code、Codex、Cursor 或其他编码 Agent？添加
> [Lightpanda skill](https://github.com/lightpanda-io/agent-skill)：Agent 会安装
> Lightpanda 并选择合适的接口（MCP、`fetch`、CDP 或 Agent 模式）。
>
> ```console
> npx skills add lightpanda-io/agent-skill
> ```

### 安装

**包管理器**

通过 Homebrew 安装最新 nightly 版本：
```console
brew install lightpanda-io/browser/lightpanda
```

通过 Arch Linux 用户仓库（AUR）安装最新 nightly 版本：
```console
yay -S lightpanda-nightly-bin
```

**从 nightly 构建下载**

您可以从 [nightly 构建](https://github.com/lightpanda-io/browser/releases/tag/nightly)
下载最新的 Linux 和 MacOS 二进制文件，涵盖 x86_64 与 aarch64 架构。

*Linux 系统*
```console
curl -L -o lightpanda https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-x86_64-linux && \
chmod a+x ./lightpanda
```

运行任何命令之前，先验证二进制文件：
```console
./lightpanda version
```

[Linux aarch64 版本也可用](https://github.com/lightpanda-io/browser/releases/tag/nightly)

如果您使用 [**Nix**](https://nixos.org/download/)，可以直接从 flake 运行 Lightpanda，无需下载二进制文件：
```console
nix run github:lightpanda-io/browser -- --help
```

或者将其固定为您自己 flake 的输入：
```nix
{
  inputs.lightpanda.url = "github:lightpanda-io/browser";
}
```

> **注意：** Linux 发布版二进制文件链接的是 glibc。在基于 musl 的 Linux 发行版（Alpine 等）上，二进制文件会因缺少 glibc 动态链接器而报错 `cannot execute: required file not found`。请使用基于 glibc 的基础镜像：当前发布版二进制文件需要 glibc **2.35**（`x86_64`）或 **2.38**（`arm64`），因此 `debian:bookworm-slim`（2.36）在 `x86_64` 上可用，但在 `arm64` 上版本过低——请改用 `FROM ubuntu:24.04`、`FROM debian:trixie-slim` 或 `FROM debian:forky-slim`——或者[从源码构建](#从源码构建)。
>
> **Android / Termux：** 没有原生 Android 构建。Linux aarch64 二进制文件需要 glibc 加载器（`/lib/ld-linux-aarch64.so.1`），而 Android 的 Bionic libc 不提供它，因此会报同样的 `cannot execute: required file not found` 错误。

*MacOS 系统*
```console
curl -L -o lightpanda https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-aarch64-macos && \
chmod a+x ./lightpanda
```

[MacOS x86_64 版本也可用](https://github.com/lightpanda-io/browser/releases/tag/nightly)

*Windows + WSL2 系统*

Lightpanda 没有原生 Windows 二进制文件。请按照上面的 Linux 步骤在 WSL 内安装。

尚未安装 WSL？在管理员终端中运行 `wsl --install`，重启后打开 `wsl`。
详见[微软 WSL 安装指南](https://learn.microsoft.com/en-us/windows/wsl/install)。

您的自动化客户端（Puppeteer、Playwright 等）既可以在 WSL 内运行，也可以在 Windows 主机上运行。WSL 会自动转发 `localhost:9222`。

**从 Docker 安装**

Lightpanda 为 Linux amd64 和 arm64 架构提供[官方 Docker 镜像](https://hub.docker.com/r/lightpanda/browser)。
以下命令获取 Docker 镜像并启动一个新容器，在端口 `9222` 上暴露 Lightpanda 的 CDP 服务器。
```console
docker run -d --name lightpanda -p 127.0.0.1:9222:9222 lightpanda/browser:latest
```

### 转储 URL

```console
./lightpanda fetch --obey-robots --dump html --log-format pretty  --log-level info https://demo-browser.lightpanda.io/campfire-commerce/
```

您可以使用 `--dump markdown` 直接转换为 markdown，或使用 `--dump png > page.png`、`--dump pdf > page.pdf` 获得页面的纯文本渲染结果。`--dump structured_data` 会将页面的 JSON-LD、OpenGraph、Twitter card、meta 和 link 标签以 JSON 形式打印出来，效果类似 MCP 的 `structuredData` 工具。
`--wait-until`、`--wait-ms`、`--wait-selector` 和 `--wait-script` 可用于调整转储前的等待时间。

### 启动 CDP 服务器

```console
./lightpanda serve --obey-robots --log-format pretty  --log-level info --host 127.0.0.1 --port 9222
```

如需监听 Unix 域套接字（仅所有者可访问，权限 0600）而不是 TCP：
```console
./lightpanda serve --unix-socket /run/user/1000/lightpanda.sock
```

CDP 服务器启动后，您可以通过配置 `browserWSEndpoint` 来运行 Puppeteer 脚本。

<details>
<summary>Puppeteer 脚本示例</summary>

```js
import puppeteer from 'puppeteer-core';

// 使用 browserWSEndpoint 来传递 Lightpanda 的 CDP 服务器地址。
const browser = await puppeteer.connect({
  browserWSEndpoint: "ws://127.0.0.1:9222",
});

// 页面的其余脚本保持不变。
const context = await browser.createBrowserContext();
const page = await context.newPage();

// 转储页面中的所有链接。
await page.goto('https://demo-browser.lightpanda.io/amiibo/', {waitUntil: "networkidle0"});

const links = await page.evaluate(() => {
  return Array.from(document.querySelectorAll('a')).map(row => {
    return row.getAttribute('href');
  });
});

console.log(links);

await page.close();
await context.close();
await browser.disconnect();
```
</details>

#### 启动 WebDriver Bidi 服务器

使用 `--protocol webdriver` 启用 Bidi 支持。
您可以通过 `--protocol webdriver --protocol cdp` 同时启动 CDP 和 Bidi。

```console
./lightpanda serve --obey-robots --log-format pretty  --log-level info --host 127.0.0.1 --port 9222 --protocol webdriver
```

### Agent 模式

`lightpanda agent` 让您用原生 agent 驱动浏览器。用自然语言或斜杠命令描述您的需求，它就会控制浏览器：
导航页面、点击流程、填写表单、提取结构化数据。可以把它理解为一个听您指挥去使用 Web 的机器人，而不是一个与您聊天的聊天机器人。

由于 agent 与浏览器运行在同一进程中，每次工具调用都是直接操作，您能保留 Lightpanda 的速度和内存优势。

agent 会话的输出是一个
[PandaScript](https://lightpanda.io/docs/usage/pandascript)：原生 JavaScript，内置一小组直接构建在 Lightpanda 中的原生浏览器原语。
运行 `/save` 从当前会话导出脚本，然后用 `lightpanda run <script>.js` 重放。脚本是确定性的且不消耗 token，
因此您可以用 LLM 做原型，再把输出发布到生产环境，运行时无需模型。

它支持 Anthropic、OpenAI、Gemini、Google Vertex AI、Mistral、Hugging
Face，以及多模型网关 [Vercel AI Gateway](https://vercel.com/ai-gateway)
和 [OpenRouter](https://openrouter.ai)（一个密钥访问数百个模型）；通过
`OPENAI_BASE_URL` 支持任何 OpenAI 兼容端点；通过 Ollama、llama.cpp 或 [LLMD](https://zml.ai/llmd) 支持本地模型；
以及用 ChatGPT 订阅代替 API 密钥的 OpenAI Codex（在 REPL 中运行
`/provider codex` 登录）。您也可以使用 `--no-llm` 在没有 LLM 的情况下进入 REPL。
完整参考请见 [agent 文档](https://lightpanda.io/docs/usage/agent)。

```console
./lightpanda agent                                    # 从环境变量自动检测 API 密钥
./lightpanda agent --task "top story on news.ycombinator.com?"
./lightpanda agent --no-llm                           # 基础 REPL，不使用 LLM
./lightpanda run session.js                           # 运行录制好的脚本
cat session.js | ./lightpanda run -                   # ……或通过 stdin 传入
./lightpanda agent --provider gemini --task "..."     # 强制指定提供商
./lightpanda agent --list-models                      # 检测到的提供商可用的模型
VERTEX_API_KEY=... ./lightpanda agent --provider vertex             # Vertex AI，express 模式
GOOGLE_CLOUD_PROJECT=my-proj ./lightpanda agent --provider vertex   # Vertex AI，通过 gcloud auth 获取 token
AI_GATEWAY_API_KEY=... ./lightpanda agent --provider vercel --model moonshotai/kimi-k2   # Vercel AI Gateway 后的任意模型
OPENROUTER_API_KEY=... ./lightpanda agent --provider openrouter --model anthropic/claude-sonnet-5   # OpenRouter 后的任意模型
OPENAI_BASE_URL=https://my-gateway/v1 OPENAI_API_KEY=... ./lightpanda agent            # 任何 OpenAI 兼容服务器
```

### 原生 MCP 和 Skill

MCP 服务器通过 stdio 上的 MCP JSON-RPC 2.0 通信。

添加到您的 MCP 配置：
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

如需将工具定义排除在客户端上下文之外，可用 `--tools goto,tree,click` 只暴露您需要的工具。
`lightpanda mcp --list-tools` 会以该格式打印所有工具名称。

#### HTTP 传输与独立会话

要在一个进程中服务多个 agent，请为 MCP 服务器指定端口，改用 HTTP 而不是 stdio（添加 `--host x.x.x.x` 可指定监听的接口）：

```bash
lightpanda mcp --port 9223
```

客户端向 `http://host:9223/mcp` POST JSON-RPC 请求。每个连接都会路由到自己的
**浏览会话**——拥有自己的页面、Cookie 和内存——因此 agent 之间不再互相覆盖页面：

- 未携带 `Mcp-Session-Id` 头就执行 `initialize` 的客户端会被分配一个新会话；
  该 id 会通过响应的 `Mcp-Session-Id` 头返回。
  在后续请求中携带它即可保持在该会话上（**隔离**）。
- 两个 agent 发送**相同**的 `Mcp-Session-Id` 时会共享同一个浏览上下文
  （**共享**——例如多个 agent 协作处理同一页面的工作流）。
- `session_new`、`session_list` 和 `session_close` 工具可以显式管理会话。发送带
  `Mcp-Session-Id` 的 `DELETE /mcp` 可关闭该会话。

`run` 工具会在调用者的会话中运行 [PandaScript](https://lightpanda.io/docs/usage/pandascript)，
与 `lightpanda run` 一样，并返回其控制台输出和返回值。它接受源码作为 `script`，或接受 `save`
写出的文件路径作为 `path`。脚本打开的页面在脚本结束时关闭；
Cookie 和存储会保留，因此登录状态可以延续到下一次 `run`。可选的
`timeout`（毫秒，默认 60000）用于停止卡住的脚本。后端可以用一次 POST 驱动 Lightpanda：

```bash
curl -s http://127.0.0.1:9223/mcp -H 'Content-Type: application/json' -d '{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": { "name": "run", "arguments": { "script":
    "const page = new Page();\nawait page.goto(\"https://example.com\");\nreturn page.extract({ title: \"title\", links: [\"a\"] });" } }
}'
```

[阅读完整文档](https://lightpanda.io/docs/usage/mcp)

Skill 位于 [lightpanda-io/agent-skill](https://github.com/lightpanda-io/agent-skill)。

### Shell 补全

`lightpanda completion <bash | fish | zsh>` 会打印命令、参数及其值的补全脚本：

```console
lightpanda completion fish > ~/.config/fish/completions/lightpanda.fish
lightpanda completion bash > ~/.local/share/bash-completion/completions/lightpanda
lightpanda completion zsh > ~/.zfunc/_lightpanda  # 并在 compinit 之前设置 fpath=(~/.zfunc $fpath)
```

### 遥测

默认情况下，Lightpanda 收集并发送使用遥测数据。可以通过设置环境变量 `LIGHTPANDA_DISABLE_TELEMETRY=true` 来禁用此功能。您可以在以下网址阅读 Lightpanda 的隐私政策：[https://lightpanda.io/privacy-policy](https://lightpanda.io/privacy-policy)。

### 核心转储

设置 `LIGHTPANDA_DISABLE_CORE_DUMP`（任意值）即可在启动时将软 `RLIMIT_CORE` 置零，从而禁止崩溃核心转储。

## 状态

以下是我们已实现的主要功能。
完整详情请见我们的 [Web Platform Tests 结果](https://perf.lightpanda.io/wpt)。

- [x] CORS
- [x] HTTP 加载器 ([Libcurl](https://curl.se/libcurl/))
- [x] HTML 解析器 ([html5ever](https://github.com/servo/html5ever))
- [x] DOM 树
- [x] JavaScript 支持 ([v8](https://v8.dev/))
- [x] DOM APIs
- [x] Ajax
  - [x] XHR API
  - [x] Fetch API
- [x] DOM 与 Markdown 转储
- [x] CDP/websockets 服务器
- [x] 点击
- [x] 表单输入
- [x] Cookies
- [x] 自定义 HTTP 头
- [x] 代理支持
- [x] 网络拦截
- [x] 使用 `--obey-robots` 选项尊重 `robots.txt`
- [x] CDP 与 WebDriver Bidi
- [x] 广告拦截器
- [x] 为 agent 构建的布局（持续改进中）

## 从源码构建

### 前置条件

Lightpanda 使用 [Zig](https://ziglang.org/) `0.17.0` 编写。您需要安装正确版本才能构建项目。

Lightpanda 还依赖于
[v8](https://chromium.googlesource.com/v8/v8.git)、
[Libcurl](https://curl.se/libcurl/) 和 [html5ever](https://github.com/servo/html5ever)。

对于 **基于 Debian/Ubuntu 的 Linux**：

```
sudo apt install xz-utils ca-certificates \
    pkg-config libglib2.0-dev \
    clang make curl git
```
`pkg-config` 和 `libglib2.0-dev` 仅在从源码构建 V8 时需要（见下文）。
您还需要[安装 Rust](https://rust-lang.org/tools/install/)。

对于使用 [**Nix**](https://nixos.org/download/) 的系统，您可以使用 devShell：
```
nix develop
```

对于 **MacOS**，您需要 cmake 和 [Rust](https://rust-lang.org/tools/install/)。
```
brew install cmake
```

### 构建和运行

先运行一次 `make download-v8` 以获取预编译的 V8 归档文件；`make` 和 `zig build` 都会使用它。
如果没有执行该命令，或平台没有已发布的归档文件（下载会失败），构建过程会从源码编译 V8，
这会花费数分钟。详见 [CONTRIBUTING.md](https://github.com/lightpanda-io/browser/blob/main/CONTRIBUTING.md#skip-the-v8-source-build)。

然后使用 `make build` 或 `make build-dev`（用于调试环境）构建整个浏览器。

但您也可以直接使用 zig 命令：`zig build run`。

#### 嵌入 v8 快照

Lightpanda 使用 v8 快照。`make build` 会构建并嵌入它。使用普通的
`zig build` 时，快照会在启动时创建，除非您通过以下命令嵌入它：

生成快照。
```
zig build snapshot_creator -- src/snapshot.bin
```

使用快照二进制文件构建。
```
zig build -Dsnapshot_path=../../snapshot.bin
```

详见 [#1279](https://github.com/lightpanda-io/browser/pull/1279)。

## 测试

### 单元测试

您可以通过运行 `make test` 来测试 Lightpanda。

```bash
make test                                       # 运行所有测试
make test F="server"                            # 按子字符串过滤
TEST_FILTER="WebApi: #selector_all" make test   # 过滤主测试 + 子测试（分隔符：#）
TEST_VERBOSE=true make test
TEST_FAIL_FIRST=true make test
METRICS=true make test                          # 以 JSON 捕获分配/耗时指标
TEST_JOBS=1 make test                           # 在单个进程中运行（默认：最多 4 个，过滤时 1 个）
```

### 端到端测试

要运行端到端测试，您需要克隆 [demo
仓库](https://github.com/lightpanda-io/demo) 到 `../demo` 目录。

您需要安装 [demo 的 node
依赖](https://github.com/lightpanda-io/demo?tab=readme-ov-file#dependencies-1)

您还需要安装 [Go](https://go.dev) > v1.24。

```
make end2end
```

### Web 平台测试

Lightpanda 针对标准化的 [Web 平台
测试](https://web-platform-tests.org/) 进行测试。

我们使用了一个 [fork](https://github.com/lightpanda-io/wpt/tree/fork)，其中包括自定义的
[`testharnessreport.js`](https://github.com/lightpanda-io/wpt/blob/fork/resources/testharnessreport.js)。结果[每日发布](https://perf.lightpanda.io/wpt)。

作为参考，您可以通过浏览器在
[wpt.live](https://wpt.live) 上轻松执行 WPT 测试用例。

#### 配置 WPT HTTP 服务器

要运行测试，您必须克隆仓库、配置自定义主机并生成
`MANIFEST.json` 文件。

克隆 `fork` 分支的仓库。
```
git clone -b fork --depth=1 git@github.com:lightpanda-io/wpt.git
```

进入 `wpt/` 目录。

在您的 `/etc/hosts` 中安装自定义域名
```
./wpt make-hosts-file | sudo tee -a /etc/hosts
```

生成 `MANIFEST.json`
```
./wpt manifest
```
使用 [WPT 的设置
指南](https://web-platform-tests.org/running-tests/from-local-system.html) 了解详情。

#### 运行 WPT 测试套件

外部 [Go](https://go.dev) 运行器由
[github.com/lightpanda-io/demo/](https://github.com/lightpanda-io/demo/) 仓库提供，位于 `wptrunner/` 目录。
您需要先克隆该项目。

首先从您的 `wpt/` 克隆目录启动 WPT 的 HTTP 服务器。
```
./wpt serve
```

运行 Lightpanda 浏览器

```
zig build -Dwpt_extensions run -- serve \
    --ws-max-concurrent 64 \
    --insecure-disable-tls-host-verification \
    --load-resources iframe \
    --load-resources image \
    --load-resources worker \
    --load-resources stylesheet
```

然后您可以从 Demo 的克隆目录启动 wptrunner：
```
cd wptrunner && go run .
```

或者运行特定测试：

```
cd wptrunner && go run . Node-childNodes.html
```

`wptrunner` 命令接受 `--summary` 和 `--json` 选项来修改输出。
此外 `--concurrency` 定义并发限制。

如需不使用运行器检查单个测试用例，`fetch --dump wpt` 会将其结果以 JSON 打印：
harness 状态、通过/失败摘要以及未通过的用例。它依赖 fork 的 `testharnessreport.js`。

```
zig build -Dwpt_extensions run -- fetch \
    --insecure-disable-tls-host-verification \
    --load-resources worker \
    --load-resources iframe \
    --dump wpt \
    --wait-script "window.report && report.complete" \
    "http://web-platform.test:8000/dom/nodes/Node-childNodes.html"
```

:warning: 运行整个测试套件将花费很长时间。在这种情况下，以 `releaseFast` 模式构建可以使测试更快。

```
zig build -Dwpt_extensions -Doptimize=fast run -- serve ...
```

## 贡献

请参阅 [CONTRIBUTING.md](https://github.com/lightpanda-io/browser/blob/main/CONTRIBUTING.md) 了解指南。
在 pull request 过程中，您必须签署我们的 [CLA](https://github.com/lightpanda-io/browser/blob/main/CLA.md)。
- [Discord](https://discord.gg/K63XeymfB5)

## 为什么选择 Lightpanda？

### JavaScript 执行对现代 Web 是必需的

过去，简单的 HTTP 请求就足以完成 Web 自动化。但情况已经不同了。如今 JavaScript 驱动着大部分 Web：

- Ajax、单页应用、无限加载、即时搜索
- JS 框架：React、Vue、Angular 等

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
