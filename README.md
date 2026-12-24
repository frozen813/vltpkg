![vlt 标志](https://github.com/user-attachments/assets/aec7c817-b83f-4d71-b34a-4e480b97e82c)

# vlt /vōlt/

![vlt 版本](https://img.shields.io/npm/v/vlt?logo=npm&label=Version)
![包下载量](https://img.shields.io/npm/dm/vlt?logo=npm&label=Downloads)
![GitHub 分支状态](https://img.shields.io/github/checks-status/vltpkg/vltpkg/main?logo=github&label=GitHub)
![Discord 服务器状态](https://img.shields.io/discord/1093366081067954178?logo=discord&label=Discord)
[![Socket 安全状态](https://socket.dev/api/badge/npm/package/vlt)](https://socket.dev/npm/package/vlt)

**开发、运行、分发。**

[vlt](https://www.vlt.io) 是面向 JavaScript 和 TypeScript
项目的包管理器。本仓库是它的源码 monorepo：包含 CLI、依赖
管理相关的可复用模块，以及构建工具和文档网站。

## 项目结构

仓库在 [`vlt.json`](./vlt.json) 中将以下目录声明为
workspace：

- [`src/`](./src/)：依赖图、缓存、配置、查询语言等包管理
  功能的源码，以及 [`cli-sdk`](./src/cli-sdk/) CLI 框架。
- [`infra/`](./infra/)：构建、基准测试和冒烟测试工具；
  [`infra/cli`](./infra/cli/) 与
  [`infra/cli-js`](./infra/cli-js/) 包含 CLI 的发布包。
- [`www/`](./www/)：[`www/docs`](./www/docs/) 文档网站。

完整文档、入门指南和 API 参考见
[docs.vlt.sh](https://docs.vlt.sh)。

## 快速启动（参与开发）

需要 Git、Node.js 22.22.x 和最新发布的 `vlt` CLI。
使用 `nvm` 时，仓库的 [`.nvmrc`](./.nvmrc)
指定 Node.js 的主版本。

```bash
# 克隆仓库
git clone https://github.com/vltpkg/vltpkg.git
cd vltpkg

# 安装并切换到 .nvmrc 指定的 Node.js 版本
nvm install
nvm use

# 安装用于初始化仓库的已发布 CLI
curl -fsSL https://install.vlt.sh | bash

# 安装依赖并生成 workspace 所需文件
vlt install
vlr --recursive prepare

# 直接运行源码中的 CLI
./scripts/bins/vlt --version
```

开发本仓库无需运行 `vlt setup`；该命令用于将 CLI 连接到
vlt.io 账户。仓库中的 [`vlt.json`](./vlt.json) 已配置依赖安装
所用的公共 npm 镜像。

更多开发命令和各 workspace 的说明见
[贡献指南](./CONTRIBUTING.md)。

## 贡献者

<a href="https://github.com/vltpkg/vltpkg/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=vltpkg/vltpkg" />
</a>

## 许可证

下表列出仓库中的各个 workspace 及其许可证：

### 可复用客户端模块（`src/*`）

| Workspace 名称                                     | 许可证                                              | 下载量                                                                            |
| -------------------------------------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------- |
| [@vltpkg/audit](./src/audit)                       | [BSD-2-Clause-Patent](./src/audit/LICENSE)            | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/audit?logo=npm)            |
| [@vltpkg/cache](./src/cache)                       | [BSD-2-Clause-Patent](./src/cache/LICENSE)            | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/cache?logo=npm)            |
| [@vltpkg/cache-unzip](./src/cache-unzip)           | [BSD-2-Clause-Patent](./src/cache-unzip/LICENSE)      | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/cache-unzip?logo=npm)      |
| [@vltpkg/cli-sdk](./src/cli-sdk)                   | [BSD-2-Clause-Patent](./src/cli-sdk/LICENSE)          | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/cli-sdk?logo=npm)          |
| [@vltpkg/cmd-shim](./src/cmd-shim)                 | [BSD-2-Clause-Patent](./src/cmd-shim/LICENSE)         | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/cmd-shim?logo=npm)         |
| [@vltpkg/config](./src/config)                     | [BSD-2-Clause-Patent](./src/config/LICENSE)           | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/config?logo=npm)           |
| [@vltpkg/dep-id](./src/dep-id)                     | [BSD-2-Clause-Patent](./src/dep-id/LICENSE)           | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/dep-id?logo=npm)           |
| [@vltpkg/dot-prop](./src/dot-prop)                 | [MIT](./src/dot-prop/LICENSE)                         | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/dot-prop?logo=npm)         |
| [@vltpkg/dss-breadcrumb](./src/dss-breadcrumb)     | [BSD-2-Clause-Patent](./src/dss-breadcrumb/LICENSE)   | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/dss-breadcrumb?logo=npm)   |
| [@vltpkg/dss-parser](./src/dss-parser)             | [BSD-2-Clause-Patent](./src/dss-parser/LICENSE)       | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/dss-parser?logo=npm)       |
| [@vltpkg/error-cause](./src/error-cause)           | [BSD-2-Clause-Patent](./src/error-cause/LICENSE)      | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/error-cause?logo=npm)      |
| [@vltpkg/fast-split](./src/fast-split)             | [BSD-2-Clause-Patent](./src/fast-split/LICENSE)       | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/fast-split?logo=npm)       |
| [@vltpkg/git](./src/git)                           | [ISC](./src/git/LICENSE)                              | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/git?logo=npm)              |
| [@vltpkg/git-scp-url](./src/git-scp-url)           | [BSD-2-Clause-Patent](./src/git-scp-url/LICENSE)      | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/git-scp-url?logo=npm)      |
| [@vltpkg/graph](./src/graph)                       | [BSD-2-Clause-Patent](./src/graph/LICENSE)            | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/graph?logo=npm)            |
| [@vltpkg/graph-run](./src/graph-run)               | [BSD-2-Clause-Patent](./src/graph-run/LICENSE)        | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/graph-run?logo=npm)        |
| [@vltpkg/init](./src/init)                         | [BSD-2-Clause-Patent](./src/init/LICENSE)             | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/init?logo=npm)             |
| [@vltpkg/keychain](./src/keychain)                 | [BSD-2-Clause-Patent](./src/keychain/LICENSE)         | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/keychain?logo=npm)         |
| [@vltpkg/output](./src/output)                     | [BSD-2-Clause-Patent](./src/output/LICENSE)           | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/output?logo=npm)           |
| [@vltpkg/package-info](./src/package-info)         | [BSD-2-Clause-Patent](./src/package-info/LICENSE)     | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/package-info?logo=npm)     |
| [@vltpkg/package-json](./src/package-json)         | [BSD-2-Clause-Patent](./src/package-json/LICENSE)     | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/package-json?logo=npm)     |
| [@vltpkg/pick-manifest](./src/pick-manifest)       | [BSD-2-Clause-Patent](./src/pick-manifest/LICENSE)    | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/pick-manifest?logo=npm)    |
| [@vltpkg/promise-spawn](./src/promise-spawn)       | [ISC](./src/promise-spawn/LICENSE)                    | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/promise-spawn?logo=npm)    |
| [@vltpkg/project](./src/project)                   | [BSD-2-Clause-Patent](./src/project/LICENSE)          | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/project?logo=npm)          |
| [@vltpkg/query](./src/query)                       | [BSD-2-Clause-Patent](./src/query/LICENSE)            | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/query?logo=npm)            |
| [@vltpkg/registry-client](./src/registry-client)   | [BSD-2-Clause-Patent](./src/registry-client/LICENSE)  | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/registry-client?logo=npm)  |
| [@vltpkg/rollback-remove](./src/rollback-remove)   | [BSD-2-Clause-Patent](./src/rollback-remove/LICENSE)  | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/rollback-remove?logo=npm)  |
| [@vltpkg/run](./src/run)                           | [BSD-2-Clause-Patent](./src/run/LICENSE)              | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/run?logo=npm)              |
| [@vltpkg/satisfies](./src/satisfies)               | [BSD-2-Clause-Patent](./src/satisfies/LICENSE)        | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/satisfies?logo=npm)        |
| [@vltpkg/security-archive](./src/security-archive) | [BSD-2-Clause-Patent](./src/security-archive/LICENSE) | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/security-archive?logo=npm) |
| [@vltpkg/semver](./src/semver)                     | [BSD-2-Clause-Patent](./src/semver/LICENSE)           | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/semver?logo=npm)           |
| [@vltpkg/skills](./src/skills)                     | [BSD-2-Clause-Patent](./src/skills/LICENSE)           | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/skills?logo=npm)           |
| [@vltpkg/spec](./src/spec)                         | [BSD-2-Clause-Patent](./src/spec/LICENSE)             | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/spec?logo=npm)             |
| [@vltpkg/tar](./src/tar)                           | [BSD-2-Clause-Patent](./src/tar/LICENSE)              | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/tar?logo=npm)              |
| [@vltpkg/types](./src/types)                       | [BSD-2-Clause-Patent](./src/types/LICENSE)            | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/types?logo=npm)            |
| [@vltpkg/user-agent](./src/user-agent)             | [BSD-2-Clause-Patent](./src/user-agent/LICENSE)     | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/user-agent?logo=npm)     |
| [@vltpkg/url-open](./src/url-open)                 | [BSD-2-Clause-Patent](./src/url-open/LICENSE)         | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/url-open?logo=npm)         |
| [@vltpkg/vlt-json](./src/vlt-json)                 | [BSD-2-Clause-Patent](./src/vlt-json/LICENSE)         | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/vlt-json?logo=npm)         |
| [@vltpkg/vlx](./src/vlx)                           | [BSD-2-Clause-Patent](./src/vlx/LICENSE)              | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/vlx?logo=npm)              |
| [@vltpkg/which](./src/which)                       | [ISC](./src/which/LICENSE)                            | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/which?logo=npm)            |
| [@vltpkg/workspaces](./src/workspaces)             | [BSD-2-Clause-Patent](./src/workspaces/LICENSE)       | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/workspaces?logo=npm)       |
| [@vltpkg/xdg](./src/xdg)                           | [BSD-2-Clause-Patent](./src/xdg/LICENSE)              | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/xdg?logo=npm)              |

### 基础设施（`infra/*`）

| Workspace 名称                           | 许可证                                           | 下载量                                                               |
| ---------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------- |
| [@vltpkg/benchmark](./infra/benchmark)   | [BSD-2-Clause-Patent](./infra/benchmark/LICENSE)  | N/A                                                                     |
| [@vltpkg/infra-build](./infra/build)     | [BSD-2-Clause-Patent](./infra/build/LICENSE)      | N/A                                                                     |
| [vlt](./infra/cli)                       | [BSD-2-Clause-Patent](./infra/cli/LICENSE)        | ![npm 下载量](https://img.shields.io/npm/dm/vlt?logo=npm)            |
| [@vltpkg/cli-js](./infra/cli-js)         | [BSD-2-Clause-Patent](./infra/cli-js/LICENSE)     | ![npm 下载量](https://img.shields.io/npm/dm/@vltpkg/cli-js?logo=npm) |
| [@vltpkg/smoke-test](./infra/smoke-test) | [BSD-2-Clause-Patent](./infra/smoke-test/LICENSE) | N/A                                                                     |

### 文档（`www/*`）

| Workspace 名称             | 许可证                                   |
| -------------------------- | ----------------------------------------- |
| [@vltpkg/docs](./www/docs) | [BSD-2-Clause-Patent](./www/docs/LICENSE) |
