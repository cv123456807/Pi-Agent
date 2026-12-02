# 实践课3：Pi Agent 源码获取、依赖安装与本地编译

姓名：欧健（Ou Jian）　学号：202430224088　小组：`SAD-OpenStudy`
个人仓库：<https://github.com/cv123456807/Pi-Agent>

## 任务一　环境检查

| 工具 | 实际版本 | 说明 |
|---|---|---|
| Node.js | v24.14.0 | 根 `package.json` 要求 `>=22.19.0`，满足 |
| npm | 11.9.0 | 随 Node.js 安装，没单独装 |
| Git | 2.56.1.windows.1 | Git Bash 和 PowerShell 都能调 |

![图 S1 Node.js、npm、Git 版本](asset/s1-versions.png)

*图 S1　三条版本命令和输出。npm 那两行黄色是提示仓库 `.npmrc` 里有 npm 不认识的新配置项，不影响命令结果。*

任务一里说的 `EBADENGINE` 我这边没有出现，因为用的就是 Node.js 24，没有走 Node.js 22 那条路。

## 任务二　源码位置与版本

源码用的是小组组织里的仓库：

```
https://github.com/SAD-OpenStudy/pi-hunnu-2026.git
```

```powershell
git clone --branch main https://github.com/SAD-OpenStudy/pi-hunnu-2026.git
cd pi-hunnu-2026
```

![图 S2 仓库路径、远端、分支与提交编号](asset/s2-repo.png)

*图 S2　当前目录 `D:\Desktop\github\github\pi-hunnu-2026\pi-hunnu-2026-main\pi-hunnu-2026-main`；`origin` 是小组仓库；分支 `main`；提交 `32bbaf65e2218fc3407880ab1221aae0f8be2cea`；`git status --short` 没有输出，说明工作区干净。*

## 任务三　读配置确认依据

![图 S3 engines.node 与 scripts.build](asset/s3-config.png)

*图 S3　直接用 PowerShell 把 `package.json` 读成对象，打印 `engines` 和 `scripts.build`。*

两个问题的回答：

- **Node.js 版本要求在哪？** 在仓库根 `package.json` 的 `engines.node`，值是 `>=22.19.0`。这是仓库自己声明的，不是我按截图的版本推的。
- **`npm run build` 从哪读命令？** 命令写在根 `package.json` 的 `scripts.build` 里。它本身不做编译，只是一串 `cd packages/xxx && npm run build`，用 `&&` 串起来，前一个失败就停。真正编译什么，由每个子包自己的 `scripts` 和 `tsconfig.build.json` 决定。

安装依赖和构建都要在根目录做，这个仓库用 npm workspaces 管子包，不要跑进每个子包单独 `npm install`。

## 任务四　安装依赖

```powershell
npm install --ignore-scripts
```

这条命令干的事：

- 按 `package.json` 和 `package-lock.json` 下载依赖，按锁文件里的版本装
- 生成 `node_modules`，把 `packages/` 下的子包互相软链起来
- 装好编译器、打包器这些开发工具（`typescript`、`esbuild`）
- `--ignore-scripts` 跳过安装期的 `postinstall`、`prepare` 等脚本；后面自己做 `npm run build` 不受影响

因为没加 `-g`，装的是项目本地依赖，不会改掉全局的 `pi` 命令。

![图 S4 安装结束输出](asset/s4-install.png)

*图 S4　`added 331 packages in 1m`，只有警告没有 error。两条 `deprecated` 是 `prebuild-install@7.1.3` 和 `node-domexception@1.0.0`，属于依赖包过时提示，不影响安装；`Unknown project config` 是仓库 `.npmrc` 里 `min-release-age` 这两个新键，当前 npm 版本还不认识。*

这里没有图 4 那样的 `found 0 vulnerabilities`。原因是 npm 用的镜像源 `registry.npmmirror.com` 没有实现审计接口，`npm audit` 会直接返回 `NOT_IMPLEMENTED`，所以安装汇总里就不打印审计结果了。

## 任务五　编译与构建产物验证

```powershell
npm run build
```

第一次跑之前要先解决联网问题（见下面困难 1 和困难 3），解决后构建能走完：

![图 S5-1 构建结尾](asset/s5-build-progress.png)

*图 S5-1　最后进到 `packages/coding-agent`，先 `tsc` 再跑打包脚本，最后一行 `Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)`，然后回到提示符。*

![图 S5-2 退出码、产物存在、版本号](asset/s5-build.png)

*图 S5-2　`$LASTEXITCODE` 是 `0`；`Test-Path` 返回 `True`；直接跑本地入口 `node .\packages\coding-agent\dist\bundle\cli.js --version` 输出 `1.5.2`，和 `package.json` 里的版本一致。*

关于 `dist`：`dist` 是构建产物，改代码要改 `src`，再重新构建。直接改 `dist` 里的文件，下次构建会被覆盖。这次的 `dist/bundle` 有 84 个文件、9.3 MiB。

模型目录数据也被生成出来了，`packages/ai/src/providers/data` 下有 43 个 JSON。这些是模型列表、能力、价格这类配置，不是模型权重。

## 任务六　启动本地源码并完成一次会话

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

![图 S6-1 本地源码启动](asset/s6-pi-start.png)

*图 S6-1　`.\pi-test.bat` 启动后的界面：加载了 `AGENTS.md`、4 个 skill、7 个 prompt 模板和 5 个扩展，底部状态栏显示模型 `deepseek-v4-pro` 和当前目录。*

![图 S6-2 提问与模型回复](asset/s6-pi-answer.png)

*图 S6-2　提示词「请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。」以及模型的实际回复，最后是本次用量统计。*

两个问题的回答：

- **怎么确认跑的是本地源码？** 用的是 `.\pi-test.bat`，不是 `pi`。这个 bat 会走 `pi-test.ps1`，用 Node 加载源码解析器去跑 `packages/coding-agent/src/cli.ts`，也就是仓库里的源码，不是全局安装的那个版本。
- **两个入口各适合什么场景？** `src` 入口适合开发和调试，改了代码立刻能看效果，不用构建；`dist/bundle/cli.js` 是打包后的产物，适合验证构建结果、或者在没有源码的机器上运行，包内文件已经是压缩合并过的，跑得快但改不了。

## 遇到的困难（重点）

### 困难 1：首次 `npm run build` 卡在联网，报 `fetch failed`

第一遍构建在 `packages/ai` 的 `generate-models` 阶段就挂了：

![图 S7 构建因网络超时失败](asset/s5-fail2-network.png)

*图 S7　报 `TypeError: fetch failed`、`ConnectTimeoutError`，地址是 IPv6 的 `2606:4700:3033::6815:3e43:443`，之后 `npm error Lifecycle script 'generate-models' failed`。*

先手动试了 `curl https://models.dev/models.json`、`https://openrouter.ai/api/v1/models`，都能返回 200，说明网络本身通。问题在于 Node 解析域名时优先拿 AAAA 记录走 IPv6，而本机 IPv6 出站是超时的，于是每次连接都等 10 秒后失败。

解决办法是让 Node 优先用 IPv4，在同一个终端里先设环境变量再构建：

```powershell
$env:NODE_OPTIONS="--dns-result-order=ipv4first"
npm run build
```

设完再跑，`generate-models` 就过去了，后面一路编到 `coding-agent`。

### 困难 2：`npm run build:offline` 也失败，说模型数据缺失

我以为跳过联网那步用 `build:offline` 就行，结果它直接报 `packages/ai/src/providers/data/amazon-bedrock.json` 不存在：

![图 S8 模型数据缺失](asset/s5-fail1-model-data.png)

*图 S8　`check:model-data` 报 `amazon-bedrock.json is not valid JSON: ENOENT`，提示 `Model data is missing or stale. Run npm run hydrate:model-data`。*

原因是我理解错了顺序：`build:offline` 只是复用已有的模型数据，而这份数据本身要靠 `generate-models` 联网生成。仓库里 `src/providers/data` 是空的（生成的产物不进 Git），所以第一次必须先跑完整的 `npm run build`，`build:offline` 只能用在数据已经生成好之后。

### 困难 3：打包阶段报 `@esbuild/win32-x64` 找不到

数据问题解决后，`telemetry` 到 `agent` 都编完了，轮到 `coding-agent` 打包时又断了：

```
Error: The package "@esbuild/win32-x64" could not be found, and is needed by esbuild.
```

这是我装依赖时加了 `--ignore-scripts` 的代价：esbuild 的平台二进制包没被装上。补装一下就好：

```powershell
npm install --ignore-scripts --no-save @esbuild/win32-x64@0.28.2
npm --prefix packages/coding-agent run build
```

版本号要和 `node_modules/esbuild/package.json` 里的 `version` 对齐（这里是 0.28.2），不然 esbuild 会拒绝启动。

三条加起来，最终 `npm run build` 退出码是 0，产物、版本号都对得上。

## 小结

- 源码在本地哪个目录、`origin` 指向哪个仓库、当前提交是哪个，截图里都有
- 依赖装在仓库根的 `node_modules`，是本地依赖，没动全局
- 构建读的是根 `package.json` 的 `scripts.build`，逐个进子包跑 `tsc`
- 跑起来用的是 `.\pi-test.bat`，也就是 `packages/coding-agent/src` 这份源码，版本 1.5.2
