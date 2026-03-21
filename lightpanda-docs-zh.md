# Lightpanda 文档

## 什么是 Lightpanda？

Lightpanda是一款从头开始为机器构建的 AI 原生 Web 浏览器。它具有快速、可扩展的 Web 自动化能力，以及最小的内存占用。

专为无头（headless）使用场景设计：

- **JavaScript 执行**：完整的 JavaScript 支持
- **Web API 支持**：支持 Web APIs（部分支持，持续开发中）
- **兼容性**：通过 CDP 协议兼容 Playwright、Puppeteer

适用于 AI 代理、LLM 训练、网页抓取和测试的快速 Web 自动化：

- **超低内存占用**：比 Chrome 少 10 倍内存
- **超快执行速度**：比 Chrome 快 10 倍
- **即时启动**：无需等待浏览器启动

> ⚠️ **注意**：使用 Lightpanda 时，请尊重网站的 robots.txt 文件，避免高频请求。DDoS 攻击可能会对小规模基础设施造成影响。
> 
> Lightpanda 可以为您遵守 robots.txt，只需传递 `--obey_robots` 选项。

---

## 快速开始

在本快速入门指南中，您将在 10 分钟内设置好第一个 Lightpanda 项目并运行它。

完成本指南后，您将拥有：

- 一个配置好 Lightpanda 的 Node.js 项目
- 一个可以编程启动和停止的浏览器实例
- 使用 Puppeteer 或 Playwright 控制浏览器的自动化脚本基础

### 目录

1. [安装和设置](#1-安装和设置)
2. [您的第一个测试](#2-您的第一个测试)
3. [提取数据](#3-提取数据)
4. [投入生产](#4-投入生产与-lightpanda-云)

---

## 1. 安装和设置

### 前置要求

您需要在计算机上安装 Node.js。

### 初始化 Node.js 项目

创建一个 hn-scraper 目录并初始化一个新的 Node.js 项目：

```bash
mkdir hn-scraper && \
cd hn-scraper && \
npm init
```

您可以接受 npm init 提示中的所有默认值。完成后，您的目录应该如下所示：

```
hn-scraper/
└── package.json
```

### 安装 Lightpanda 依赖

使用官方 npm 包安装 Lightpanda：

#### npm

```bash
npm install --save @lightpanda/browser
```

#### yarn

```bash
yarn add @lightpanda/browser
```

#### pnpm

```bash
pnpm add @lightpanda/browser
```

创建一个 `index.js` 文件，内容如下：

```javascript
'use strict'

import { lightpanda } from '@lightpanda/browser';

const lpdopts = {
  host: '127.0.0.1',
  port: 9222,
};

(async () => {
  // 在独立进程中启动 Lightpanda 浏览器
  const proc = await lightpanda.serve(lpdopts);

  // 在这里执行您的魔法 ✨

  // 停止 Lightpanda 浏览器进程
  proc.stdout.destroy();
  proc.stderr.destroy();
  proc.kill();
})();
```

运行脚本来启动和停止 Lightpanda 浏览器：

```bash
node index.js
```

启动和停止浏览器几乎是瞬间完成的：

```bash
$ node index.js
🐼 Running Lightpanda's CDP server... { pid: 4084512 }
```

---

## 2. 您的第一个测试

Lightpanda是一款从头开始构建的无头浏览器。与 Headless Chrome 不同，它没有 UI 或图形渲染，这使其能够即时启动并以高达 10 倍的速度执行页面。

与仅获取原始 HTML 的 curl 不同，Lightpanda 可以执行 JavaScript 并直接在浏览器中运行查询选择器。

它非常适合需要与动态网页交互的爬虫、测试和运行 AI 代理，并且完全兼容 Puppeteer 和 Playwright 等库。

在这个示例中，您将连接 CDP 客户端、Puppeteer 或 Playwright 到 Lightpanda，并从 Wikipedia 页面提取所有参考链接。

### 连接 CDP 客户端到 Lightpanda

安装 puppeteer-core 或 playwright-core npm 包：

> 与 puppeteer 和 playwright npm 包不同，`puppeteer-core` 和 `playwright-core` 不会下载 Chromium 浏览器。

#### 安装 Puppeteer

```bash
npm install -save puppeteer-core
```

#### 安装 Playwright

```bash
npm install -save playwright-core
```

编辑您的 `index.js` 连接到 Lightpanda：

#### 使用 Puppeteer

```javascript
'use strict'

import { lightpanda } from '@lightpanda/browser';
import puppeteer from 'puppeteer-core';

const lpdopts = {
  host: '127.0.0.1',
  port: 9222,
};

const puppeteeropts = {
  browserWSEndpoint: 'ws://' + lpdopts.host + ':' + lpdopts.port,
};

(async () => {
  // 在独立进程中启动 Lightpanda 浏览器
  const proc = await lightpanda.serve(lpdopts);

  // 连接 Puppeteer 到浏览器
  const browser = await puppeteer.connect(puppeteeropts);
  const context = await browser.createBrowserContext();
  const page = await context.newPage();

  // 在这里执行您的魔法 ✨
  console.log("CDP connection is working");

  // 断开 Puppeteer 连接
  await page.close();
  await context.close();
  await browser.disconnect();

  // 停止 Lightpanda 浏览器进程
  proc.stdout.destroy();
  proc.stderr.destroy();
  proc.kill();
})();
```

#### 使用 Playwright

```javascript
'use strict'

import { lightpanda } from '@lightpanda/browser';
import { chromium } from 'playwright-core';

const lpdopts = {
  host: '127.0.0.1',
  port: 9222,
};

const playwrightopts = {
  endpointURL: 'ws://' + lpdopts.host + ':' + lpdopts.port,
};

(async () => {
  // 在独立进程中启动 Lightpanda 浏览器
  const proc = await lightpanda.serve(lpdopts);

  // 使用 Playwright 的 chromium 驱动连接到浏览器
  const browser = await chromium.connectOverCDP(playwrightopts);
  const context = await browser.newContext({});
  const page = await context.newPage();

  // 在这里执行您的魔法 ✨
  console.log("CDP connection is working");

  // 断开 Playwright 连接
  await page.close();
  await context.close();
  await browser.close();

  // 停止 Lightpanda 浏览器进程
  proc.stdout.destroy();
  proc.stderr.destroy();
  proc.kill();
})();
```

运行脚本来测试 Puppeteer 或 Playwright 与 Lightpanda 之间的连接：

```bash
node index.js
```

输出：

```bash
$ node index.js
🐼 Running Lightpanda's CDP server... { pid: 31371 }
CDP connection is working
```

### 从 Wikipedia 提取所有参考链接

更新 `index.js` 使用 `page.goto` 导航到 Wikipedia 页面并提取所有参考链接：

#### Puppeteer 版本

```javascript
// 访问 Wikipedia 页面
await page.goto("https://en.wikipedia.org/wiki/Web_browser");
```

#### Playwright 版本

```javascript
// 访问 Wikipedia 页面
await page.goto("https://en.wikipedia.org/wiki/Web_browser");
```

在浏览器中执行查询选择器来提取链接：

#### Puppeteer 版本

```javascript
// 从页面的参考文献列表中提取所有链接
const reflist = await page.evaluate(() => {
  return Array.from(document.querySelectorAll('.references a.external')).map(row => {
    return row.getAttribute('href');
  });
});
```

#### Playwright 版本

```javascript
// 从页面的参考文献列表中提取所有链接
const reflist = await page.locator('.references a.external').evaluateAll(links =>
  links.map(link => link.getAttribute('href'))
);
```

这是完整的 `index.js` 文件：

#### Puppeteer 完整示例

```javascript
'use strict'

import { lightpanda } from '@lightpanda/browser';
import puppeteer from 'puppeteer-core';

const lpdopts = {
  host: '127.0.0.1',
  port: 9222,
};

const puppeteeropts = {
  browserWSEndpoint: 'ws://' + lpdopts.host + ':' + lpdopts.port,
};

(async () => {
  // 在独立进程中启动 Lightpanda 浏览器
  const proc = await lightpanda.serve(lpdopts);

  // 连接 Puppeteer 到浏览器
  const browser = await puppeteer.connect(puppeteeropts);
  const context = await browser.createBrowserContext();
  const page = await context.newPage();

  // 访问 Wikipedia 页面
  await page.goto("https://en.wikipedia.org/wiki/Web_browser");

  // 从页面的参考文献列表中提取所有链接
  const reflist = await page.evaluate(() => {
    return Array.from(document.querySelectorAll('.references a.external')).map(row => {
      return row.getAttribute('href');
    });
  });

  // 显示结果
  console.log("all reference links", reflist);

  // 断开 Puppeteer 连接
  await page.close();
  await context.close();
  await browser.disconnect();

  // 停止 Lightpanda 浏览器进程
  proc.stdout.destroy();
  proc.stderr.destroy();
  proc.kill();
})();
```

#### Playwright 完整示例

```javascript
'use strict'

import { lightpanda } from '@lightpanda/browser';
import { chromium } from 'playwright-core';

const lpdopts = {
  host: '127.0.0.1',
  port: 9222,
};

const playwrightopts = {
  endpointURL: 'ws://' + lpdopts.host + ':' + lpdopts.port,
};

(async () => {
  // 在独立进程中启动 Lightpanda 浏览器
  const proc = await lightpanda.serve(lpdopts);

  // 使用 Playwright 的 chromium 驱动连接到浏览器
  const browser = await chromium.connectOverCDP(playwrightopts);
  const context = await browser.newContext({});
  const page = await context.newPage();

  // 访问 Wikipedia 页面
  await page.goto("https://en.wikipedia.org/wiki/Web_browser");

  // 从页面的参考文献列表中提取所有链接
  const reflist = await page.locator('.references a.external').evaluateAll(links =>
    links.map(link => link.getAttribute('href'))
  );

  // 显示结果
  console.log("all reference links", reflist);

  // 断开 Playwright 连接
  await page.close();
  await context.close();
  await browser.close();

  // 停止 Lightpanda 浏览器进程
  proc.stdout.destroy();
  proc.stderr.destroy();
  proc.kill();
})();
```

### 执行链接提取

执行 `index.js` 直接在控制台查看链接：

```bash
node index.js
```

输出示例：

```bash
$ node index.js
🐼 Running Lightpanda's CDP server... { pid: 34389 }
all reference links [
  'https://gs.statcounter.com/browser-market-share',
  'https://radar.cloudflare.com/reports/browser-market-share-2024-q1',
  'https://web.archive.org/web/20240523140912/https://www.internetworldstats.com/stats.htm',
  'https://www.internetworldstats.com/stats.htm',
  'https://www.reference.com/humanities-culture/purpose-browser-e61874e41999ede',
  ...
]
```

---

## 3. 提取数据

（此章节内容待补充，原网站返回 404）

---

## 4. 投入生产与 Lightpanda 云

（此章节内容待补充，原网站返回 404）

---

## 命令行使用

### 安装二进制文件

您可以从 nightly builds 下载最新二进制文件：

#### Linux x86_64

```bash
curl -L -o lightpanda https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-x86_64-linux && \
chmod a+x ./lightpanda
```

#### MacOS aarch64

```bash
curl -L -o lightpanda https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-aarch64-macos && \
chmod a+x ./lightpanda
```

#### Windows + WSL2

Lightpanda 浏览器可以在 WSL 中运行于 Windows 上。从 WSL 终端遵循 Linux 安装说明进行安装。建议在 Windows 主机上安装 Puppeteer 等客户端。

### 从 Docker 安装

Lightpanda 为 Linux amd64 和 arm64 架构提供了官方的 Docker 镜像。以下命令会获取 Docker 镜像并启动一个新的容器，在端口 9222 上暴露 Lightpanda 的 CDP服务器：

```bash
docker run -d --name lightpanda -p 9222:9222 lightpanda/browser:nightly
```

### 抓取 URL

使用 fetch 命令抓取网页内容：

```bash
./lightpanda fetch --obey_robots --log_format pretty --log_level info https://demo-browser.lightpanda.io/campfire-commerce/
```

输出示例：

```bash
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

### 启动CDP服务器

启动独立的 CDP服务器：

```bash
./lightpanda serve --obey_robots --log_format pretty --log_level info --host 127.0.0.1 --port 9222
```

输出：

```bash
INFO  telemetry : telemetry status . . . . . . . . . . . . .  [+0ms]
disabled = false

INFO  app : server running . . . . . . . . . . . . . . . . .  [+0ms]
address = 127.0.0.1:9222
```

CDP服务器启动后，您可以通过配置 `browserWSEndpoint` 运行 Puppeteer 脚本：

```javascript
'use strict'

import puppeteer from 'puppeteer-core';

// 使用 browserWSEndpoint 传递 Lightpanda 的 CDP服务器地址
const browser = await puppeteer.connect({
  browserWSEndpoint: "ws://127.0.0.1:9222",
});

// 其余脚本代码保持不变
const context = await browser.createBrowserContext();
const page = await context.newPage();

// 导航到页面
await page.goto('https://demo-browser.lightpanda.io/amiibo/', {waitUntil: "networkidle0"});

// 提取页面中的所有链接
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

---

## 配置选项

### 环境变量

Lightpanda 支持通过环境变量进行配置：

#### LIGHTPANDA_DISABLE_TELEMETRY

- **作用**：禁用数据收集功能
- **取值**：`true` / `false`
- **默认值**：`false`（启用数据收集）
- **示例**：

```bash
export LIGHTPANDA_DISABLE_TELEMETRY=true
./lightpanda serve --host 127.0.0.1 --port 9222
```

> 📋 默认情况下，Lightpanda 会收集并发送使用遥测数据。您可以通过设置环境变量 `LIGHTPANDA_DISABLE_TELEMETRY=true` 来禁用此功能。您可以在 Lightpanda 的隐私政策页面阅读更多信息：https://lightpanda.io/privacy-policy

#### MIMALLOC_SHOW_STATS

- **作用**：显示Mimalloc内存分配统计信息（开发模式）
- **取值**：`1`（启用）/ `0`（禁用）
- **默认值**：`0`
- **适用场景**：内存性能分析和调试

---

## 功能特性

### 已实现的核心功能

- ✅ HTTP 加载器（Libcurl）
- ✅ HTML 解析器（html5ever）
- ✅ DOM 树
- ✅ JavaScript 支持（V8 引擎）
- ✅ DOM APIs
- ✅ Ajax
  - ✅ XHR API
  - ✅ Fetch API
- ✅ DOM 输出
- ✅ CDP/WebSocket 服务器
- ✅ 点击操作
- ✅ 表单输入
- ✅ Cookies
- ✅ 自定义 HTTP 头部
- ✅ 代理支持
- ✅ 网络拦截
- ✅ 遵守 robots.txt（使用 `--obey_robots` 选项）

> 📝 **注意**：Web API 有数百个。开发浏览器（即使只是无头模式）是一项巨大的任务。功能覆盖范围将随着时间的推移而增加。

---

## 性能对比

### 执行时间对比

- **Lightpanda**: 2.3 秒
- **Chrome**: 25.2 秒
- **速度提升**: 11 倍更快

### 内存占用对比

- **Lightpanda**: 24 MB
- **Chrome**: 207 MB
- **内存减少**: 9 倍更少

> 测试环境：在 AWS EC2 m5.large 实例上使用 Puppeteer 请求 100 个本地网页。详见基准测试：https://github.com/lightpanda-io/demo

---

## 为什么选择 Lightpanda？

### JavaScript 执行在现代 Web 中必不可少

在过去的美好时光里，抓取网页就像发出 HTTP 请求一样简单，就像使用 curl 一样。但这已经不可能了，因为 JavaScript 无处不在，无论你喜欢与否：

- Ajax、单页应用、无限加载、"点击显示"、即时搜索等
- JS 框架：React、Vue、Angular 等等

### Chrome 不是正确的工具

如果我们需要 JavaScript，为什么不使用真正的 Web 浏览器呢？拿一个巨大的桌面应用程序，破解它，然后在服务器上运行。如果你大规模使用，会有数百或数千个 Chrome 实例。你确定这是个好主意吗？

- 占用大量 RAM 和 CPU，运行成本高
- 难以打包、部署和维护
- 臃肿，许多功能在无头使用中并不有用

### Lightpanda 为性能而生

如果我们想要 JavaScript 和高性能的真正无头浏览器，我们需要从头开始。不是 Chromium 的另一个分支，而是真正从零开始。很疯狂对吧？但我们做到了：

- 不基于 Chromium、Blink 或 WebKit
- 使用注重性能的低级系统编程语言（Zig）
- 专注且有针对性：没有图形渲染

---

## 技术栈

### 使用 Zig 构建

Lightpanda 使用 Zig 0.15.2 编写。您需要安装正确版本才能构建项目。

### 依赖项

Lightpanda 还依赖于：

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

您还需要安装 Rust。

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

您可以使用 `make build` 编译整个浏览器，或使用 `make build-dev` 进行调试构建。

您也可以直接使用 zig 命令：

```bash
zig build run
```

### 嵌入 V8 快照

Lightpanda 使用 V8 快照。默认情况下，它在启动时创建，但您可以嵌入它：

1. 生成快照：

```bash
zig build snapshot_creator -- src/snapshot.bin
```

2. 使用快照二进制文件构建：

```bash
zig build -Dsnapshot_path=../../snapshot.bin
```

详见 issue #1279。

---

## 测试

### 单元测试

运行 `make test` 来测试 Lightpanda。

### 端到端测试

要运行端到端测试，您需要将 demo 仓库克隆到 `../demo` 目录。

您需要安装 demo 的 Node.js 依赖项，还需要安装 Go > v1.24：

```bash
make end2end
```

### Web Platform Tests

Lightpanda 针对标准化的 Web Platform Tests 进行测试。

我们使用了一个包含自定义 `testharnessreport.js` 的 fork 版本。

作为参考，您可以通过浏览器在 wpt.live 轻松执行 WPT 测试用例。

#### 配置 WPT HTTP 服务器

要运行测试，您必须克隆仓库、配置自定义主机并生成 MANIFEST.json 文件。

1. 克隆包含 fork 分支的仓库：

```bash
git clone -b fork --depth=1 git@github.com:lightpanda-io/wpt.git
```

2. 进入 wpt/ 目录，在您的 `/etc/hosts` 中安装自定义域名：

```bash
./wpt make-hosts-file | sudo tee -a /etc/hosts
```

3. 生成 MANIFEST.json：

```bash
./wpt manifest
```

详见 WPT 设置指南。

#### 运行 WPT 测试套件

外部 Go 运行器由 github.com/lightpanda-io/demo/ 仓库提供，位于 wptrunner/ 目录。

1. 首先从您的 wpt/ 克隆目录启动 WPT 的 HTTP 服务器：

```bash
./wpt serve
```

2. 运行 Lightpanda 浏览器：

```bash
zig build run -- --insecure_disable_tls_host_verification
```

3. 然后从 Demo 的克隆目录启动 wptrunner：

```bash
cd wptrunner && go run .
```

或运行特定测试：

```bash
cd wptrunner && go run . Node-childNodes.html
```

wptrunner 命令接受 `--summary` 和 `--json` 选项来修改输出。`--concurrency` 定义并发限制。

> ⚠️ **警告**：运行整个测试套件将花费很长时间。在这种情况下，以 `ReleaseFast` 模式构建可以使测试更快：

```bash
zig build -Doptimize=ReleaseFast run
```

---

## 贡献

Lightpanda 接受通过 GitHub 提交的 pull requests。

在 pull request 过程中，您必须签署我们的 CLA（贡献者许可协议），否则我们将无法接受您的贡献。

### 如何贡献

贡献使开源社区成为一个学习、启发和创造的惊人地方。非常感谢您的任何贡献。

如果您有让这个项目变得更好的建议，请 fork 仓库并创建 pull request。您也可以简单地开启一个带有 "enhancement" 标签的 issue。别忘了给项目一颗星！再次感谢！

1. Fork 项目
2. 创建您的功能分支 (`git checkout -b feat/update-documentation`)
3. 提交您的更改 (`git commit -m 'feat: update documentation'`)
4. 推送到分支 (`git push origin feature/update-documentation`)
5. 开启 Pull Request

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

---

## 状态

Lightpanda 目前处于 Beta 阶段，正在进行中。稳定性和覆盖率正在 improving，许多网站现在已经可以正常工作。

您仍可能遇到错误或崩溃。如果是这样，请提交 issue 并附上具体细节。

---

*最后更新时间：2026 年 3 月 22 日*
