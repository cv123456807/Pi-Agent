# 实践课3：源码获取、依赖安装与本地编译

姓名：欧健（Ou Jian）　学号：202430224088　小组：`SAD-OpenStudy`
个人仓库：<https://github.com/cv123456807/Pi-Agent>

## 任务一　检查和准备开发工具

| 工具 | 版本 |
|---|---|
| Node.js | v24.14.0 |
| npm | 11.9.0 |
| Git | 2.56.1.windows.1 |

![图 S1 三个工具的版本](asset/s1-versions.png)

*图 S1　npm 那两行黄色是仓库 `.npmrc` 里有 npm 还不认识的配置项，不影响结果。*

根 `package.json` 要求 `node >=22.19.0`，我用的是 24，所以没有出现 `EBADENGINE`。

## 任务二　下载课程仓库源码

```powershell
git clone --branch main https://github.com/SAD-OpenStudy/pi-hunnu-2026.git
cd pi-hunnu-2026
```

![图 S2 仓库信息](asset/s2-repo.png)

*图 S2　`origin` 是小组仓库 `SAD-OpenStudy/pi-hunnu-2026`，分支 `main`，提交 `32bbaf65e2218fc3407880ab1221aae0f8be2cea`，`git status --short` 没输出。*

## 任务三　阅读配置，确认安装与编译的依据

![图 S3 engines 和 scripts.build](asset/s3-config.png)

- Node.js 版本要求在根 `package.json` 的 `engines.node`，值是 `>=22.19.0`。
- `npm run build` 的命令来自根 `package.json` 的 `scripts.build`。它自己不编译，只是按顺序 `cd` 进各个子包执行 `npm run build`，用 `&&` 串起来，前一个失败就停。

## 任务四　安装项目依赖

```powershell
npm install --ignore-scripts
```

它按 `package.json` 和 `package-lock.json` 下载依赖，生成 `node_modules`，把 `packages/` 下的子包互相链接，顺带装上 `typescript`、`esbuild` 这些工具。`--ignore-scripts` 只跳过安装期的自动脚本，不影响后面自己跑 `npm run build`。没加 `-g`，全局的 `pi` 命令没变。

![图 S4 安装结束](asset/s4-install.png)

*图 S4　`added 331 packages in 1m`，只有警告没有 error。两条 `deprecated` 是依赖包过时提示，`Unknown project config` 是 `.npmrc` 里两个当前版本不认识的键。*

没有图 4 里的 `found 0 vulnerabilities`：npm 用的是 `registry.npmmirror.com`，这个镜像没实现审计接口，`npm audit` 返回 `NOT_IMPLEMENTED`，所以不打印审计结果。

## 任务五　本地编译与构建产物验证

```powershell
npm run build
```

![图 S5-1 构建结尾](asset/s5-build-progress.png)

*图 S5-1　最后进到 `packages/coding-agent`，先 `tsc` 再打包，末行 `Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)`。*

![图 S5-2 退出码和产物验证](asset/s5-build.png)

*图 S5-2　`$LASTEXITCODE` 是 0，`Test-Path` 返回 `True`，运行产物得到 `1.5.2`，和 `package.json` 的版本一致。*

`dist` 是产物，改代码要改 `src`，下次构建会覆盖 `dist`。这次还生成了模型目录数据，在 `packages/ai/src/providers/data` 下有 43 个 JSON，是模型列表、价格这类配置，不是模型权重。

## 任务六　启动本地源码版本并完成一次会话

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

![图 S6-1 本地源码启动](asset/s6-pi-start.png)

*图 S6-1　加载了 `AGENTS.md`、4 个 skill、7 个 prompt、5 个扩展，底部显示模型和当前目录。*

![图 S6-2 提问和回复](asset/s6-pi-answer.png)

*图 S6-2　提示词「请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。」和模型的回复。*

怎么确认跑的是本地源码：用的是 `.\pi-test.bat`，不是 `pi`。这个 bat 走 `pi-test.ps1`，用 Node 跑 `packages/coding-agent/src/cli.ts`，也就是仓库里的源码。

两个入口的用途：`src` 入口适合开发和调试，改完直接看效果，不用构建；`dist/bundle/cli.js` 适合验证构建结果，或者在没有源码的机器上跑。

## 遇到的困难

**1. 第一次 `npm run build` 报 `fetch failed`。** 卡在 `packages/ai` 的 `generate-models`，错误是 `ConnectTimeoutError`，地址是 IPv6 的 `2606:4700:3033::6815:3e43:443`。我先用 curl 试了 `models.dev` 和 `openrouter.ai` 的接口，都能返回 200，说明网络没问题，是 Node 优先走 IPv6、而本机 IPv6 出站超时。解决：

```powershell
$env:NODE_OPTIONS="--dns-result-order=ipv4first"
npm run build
```

**2. `npm run build:offline` 报模型数据缺失。** 提示 `packages/ai/src/providers/data/amazon-bedrock.json` 不存在。我一开始理解反了：`build:offline` 是复用已经生成的数据，而这份数据本身要靠 `npm run build` 联网生成。仓库里 `src/providers/data` 是空的，生成物不进 Git，所以第一次必须跑完整的 `npm run build`。

**3. 打包时报 `@esbuild/win32-x64` 找不到。** 因为装依赖时加了 `--ignore-scripts`，esbuild 的平台包没装上。补装同版本解决：

```powershell
npm install --ignore-scripts --no-save @esbuild/win32-x64@0.28.2
npm --prefix packages/coding-agent run build
```

版本号要和 `node_modules/esbuild/package.json` 里的一致（这里是 0.28.2），不然 esbuild 起不来。

这三个问题解决后，`npm run build` 退出码 0，产物和版本号都对得上。
