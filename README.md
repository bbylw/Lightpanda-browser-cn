<p align="center">
  <a href="https://lightpanda.io"><img src="https://cdn.lightpanda.io/assets/images/logo/lpd-logo.png" alt="Logo" height=170></a>
</p>
<h1 align="center">Lightpanda 浏览器</h1>
<p align="center">
<strong>专为 AI 代理和自动化打造的从头开始编写的无头浏览器。</strong><br>
不是 Chromium 的分支，不是 WebKit 的补丁。一个全新的浏览器，用 Zig 编写。
</p>

</div>
<div align="center">

[![License](https://img.shields.io/github/license/lightpanda-io/browser)](https://github.com/lightpanda-io/browser/blob/main/LICENSE)
[![Twitter Follow](https://img.shields.io/twitter/follow/lightpanda_io)](https://twitter.com/lightpanda_io)
[![GitHub stars](https://img.shields.io/github/stars/lightpanda-io/browser)](https://github.com/lightpanda-io/browser)
[![Discord](https://img.shields.io/discord/1391984864894521354?style=flat-square&label=discord)](https://discord.gg/K63XeymfB5)

</div>
<div align="center">

[<img width="350px" src="https://cdn.lightpanda.io/assets/images/github/execution-time.svg">
](https://github.com/lightpanda-io/demo)
&emsp;
[<img width="350px" src="https://cdn.lightpanda.io/assets/images/github/memory-frame.svg">
](https://github.com/lightpanda-io/demo)
</div>

_Puppeteer requesting 100 pages from a local website on a AWS EC2 m5.large instance.
See [benchmark details](https://github.com/lightpanda-io/demo)._

Lightpanda 是为无头使用场景打造的开源浏览器：

- JavaScript 执行
- Web API 支持（部分，进行中）
- 通过 [CDP](https://chromedevtools.github.io/devtools-protocol/) 与 Playwright[^1]、Puppeteer、chromedp 兼容

用于 AI 代理、LLM 训练、爬虫和测试的快速 Web 自动化：

- 超低内存占用（比 Chrome 少 9 倍）
- 异常快的执行速度（比 Chrome 快 11 倍）
- 瞬时启动

[^1]: **Playwright 支持免责声明：**
由于 Playwright 的特性，当前浏览器版本能正常运行的脚本可能在未来版本中无法正常工作。Playwright 使用中间 JavaScript 层，根据浏览器的可用功能选择执行策略。如果 Lightpanda 添加了新的 [Web API](https://developer.mozilla.org/en-US/docs/Web/API)，Playwright 可能会为相同的脚本选择不同的代码路径。这个新的代码路径可能会尝试使用尚未实现的功能。Lightpanda 努力添加兼容性测试，但我们无法覆盖所有场景。如果您遇到问题，请创建 [GitHub issue](https://github.com/lightpanda-io/browser/issues) 并提供最后已知正常的脚本版本。

## 快速开始

### 安装
**从每夜构建安装**

您可以从 [每夜构建](https://github.com/lightpanda-io/browser/releases/tag/nightly) 下载最新的 Linux x86_64 和 MacOS aarch64 二进制文件。

*Linux 系统*
```console
curl -L -o lightpanda https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-x86_64-linux && \
chmod a+x ./lightpanda
```

*MacOS 系统*
```console
curl -L -o lightpanda https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-aarch64-macos && \
chmod a+x ./lightpanda
```

*Windows + WSL2 系统*

Lightpanda 浏览器可以在 WSL 内的 Windows 上运行。请按照 Linux 的安装说明从 WSL 终端进行安装。
建议在 Windows 主机上安装 Puppeteer 等客户端。

**从 Docker 安装**

Lightpanda 提供 [官方 Docker
镜像](https://hub.docker.com/r/lightpanda/browser)，支持 Linux amd64 和
arm64 架构。
以下命令获取 Docker 镜像并启动一个新容器，在端口 `9222` 上暴露 Lightpanda 的 CDP 服务器。
```console
docker run -d --name lightpanda -p 9222:9222 lightpanda/browser:nightly
```

### 转储 URL

```console
./lightpanda fetch --obey_robots --log_format pretty  --log_level info https://demo-browser.lightpanda.io/campfire-commerce/
```
```console
INFO  telemetry : telemetry status . . . . . . . . . . . . .  [+0ms]
      disabled = false

INFO  page : navigate . . . . . . . . . . . . . . . . . . . . [+6ms]
      url = https://demo-browser.lightpanda.io/campfire-commerce/
      method = GET
      reason = address_bar
      body = false
      req_id = 1

INFO  browser : executing script . . . . . . . . . . . . . .  [+118ms]
      src = https://demo-browser.lightpanda.io/campfire-commerce/script.js
      kind = javascript
      cacheable = true

INFO  http : request complete . . . . . . . . . . . . . . . . [+140ms]
      source = xhr
      url = https://demo-browser.lightpanda.io/campfire-commerce/json/product.json
      status = 200
      len = 4770

INFO  http : request complete . . . . . . . . . . . . . . . . [+141ms]
      source = fetch
      url = https://demo-browser.lightpanda.io/campfire-commerce/json/reviews.json
      status = 200
      len = 1615
<!DOCTYPE html>
```

### 启动 CDP 服务器

```console
./lightpanda serve --obey_robots --log_format pretty  --log_level info --host 127.0.0.1 --port 9222
```
```console
INFO  telemetry : telemetry status . . . . . . . . . . . . .  [+0ms]
      disabled = false

INFO  app : server running . . . . . . . . . . . . . . . . .  [+0ms]
      address = 127.0.0.1:9222
```

启动 CDP 服务器后，您可以通过配置 `browserWSEndpoint` 来运行 Puppeteer 脚本。

```js
'use strict'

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

### 遥测
默认情况下，Lightpanda 收集并发送使用遥测数据。可以通过设置环境变量 `LIGHTPANDA_DISABLE_TELEMETRY=true` 来禁用此功能。您可以在以下网址阅读 Lightpanda 的隐私政策：[https://lightpanda.io/privacy-policy](https://lightpanda.io/privacy-policy)。

## 状态

Lightpanda 处于 Beta 阶段，目前正在开发中。稳定性和覆盖率正在提高，许多网站现在已经可以正常工作。
您仍可能遇到错误或崩溃。如果遇到，请提交问题并附上具体信息。

以下是我们已实现的主要功能：

- [x] HTTP 加载器 ([Libcurl](https://curl.se/libcurl/))
- [x] HTML 解析器 ([html5ever](https://github.com/servo/html5ever))
- [x] DOM 树
- [x] JavaScript 支持 ([v8](https://v8.dev/))
- [x] DOM APIs
- [x] Ajax
  - [x] XHR API
  - [x] Fetch API
- [x] DOM 转储
- [x] CDP/websockets 服务器
- [x] 点击
- [x] 表单输入
- [x] Cookies
- [x] 自定义 HTTP 头
- [x] 代理支持
- [x] 网络拦截
- [x] 使用 `--obey_robots` 选项尊重 `robots.txt`

注意：有数百种 Web API。开发浏览器（即使只是无头模式）是一项巨大的任务。覆盖率将随着时间的推移而提高。

## 从源代码构建

### 前置条件

Lightpanda 使用 [Zig](https://ziglang.org/) `0.15.2` 编写。您需要安装正确版本才能构建项目。

Lightpanda 还依赖于
[v8](https://chromium.googlesource.com/v8/v8.git)、
[Libcurl](https://curl.se/libcurl/) 和 [html5ever](https://github.com/servo/html5ever)。

为了能够构建 v8 引擎，您需要安装一些库：

对于 **基于 Debian/Ubuntu 的 Linux**：

```
sudo apt install xz-utils ca-certificates \
    pkg-config libglib2.0-dev \
    clang make curl git
```
您还需要 [安装 Rust](https://rust-lang.org/tools/install/)。

对于使用 [**Nix**](https://nixos.org/download/) 的系统，您可以使用 devShell：
```
nix develop
```

对于 **MacOS**，您需要 cmake 和 [Rust](https://rust-lang.org/tools/install/)。
```
brew install cmake
```

### 构建和运行

您可以使用 `make build` 或 `make build-dev`（用于调试环境）来构建整个浏览器。

但您也可以直接使用 zig 命令：`zig build run`。

#### 嵌入 v8 快照

Lightpanda 使用 v8 快照。默认情况下，它是在启动时创建的，但您可以通过以下命令嵌入它：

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
[`testharnessreport.js`](https://github.com/lightpanda-io/wpt/commit/01a3115c076a3ad0c84849dbbf77a6e3d199c56f)。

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
指南](https://web-platform-tests.org/running-tests/from-local-system.html) 了
解详情。

#### 运行 WPT 测试套件

外部 [Go](https://go.dev) 运行器由
[github.com/lightpanda-io/demo/](https://github.com/lightpanda-io/demo/) 仓
库提供，位于 `wptrunner/` 目录。
您需要先克隆该项目。

首先从您的 `wpt/` 克隆目录启动 WPT 的 HTTP 服务器。
```
./wpt serve
```

运行 Lightpanda 浏览器

```
zig build run -- --insecure_disable_tls_host_verification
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

:warning: 运行整个测试套件将花费很长时间。在这种情况下，以 `releaseFast` 模式构建可以使测试更快。

```
zig build -Doptimize=ReleaseFast run
```

## 贡献

Lightpanda 通过 GitHub 接受 pull request。

在 pull request 过程中，您必须签署我们的 [CLA](CLA.md)，否则
我们将无法接受您的贡献。

## 为什么？

### JavaScript 对现代网络是必需的

在过去，抓取网页就像发出 HTTP 请求一样简单，就像 cURL 一样。但现在不行了，因为 JavaScript 无处不在，无论你喜欢与否：

- Ajax、单页应用、无限加载、"点击显示"、即时搜索等
- JS 框架：React、Vue、Angular 等

### Chrome 不是正确的工具

如果我们需要 JavaScript，为什么不使用真正的 Web 浏览器呢？拿一个巨大的桌面应用程序，破解它，然后在服务器上运行。如果您大规模使用，成百上千个 Chrome 实例。您确定这是个好主意吗？

- 对 RAM 和 CPU 要求高，运行成本高
- 难以打包、部署和维护
- 臃肿，许多功能在无头使用中并不有用

### Lightpanda 为性能而生

如果我们想要在真正的无头浏览器中同时拥有 JavaScript 和高性能，我们需要从头开始。不是 Chromium 的另一个迭代，而是真正从零开始。疯狂吧？但这就是我们所做的：

- 不基于 Chromium、Blink 或 WebKit
- 使用低级系统编程语言 (Zig) 并进行优化
- 固执己见：没有图形渲染
