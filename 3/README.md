# 实践课3：源码获取、依赖安装与本地编译

姓名：欧健（Ou Jian）　学号：202430224088　小组：`SAD-OpenStudy`
个人仓库：<https://github.com/cv123456807/Pi-Agent>

## 一、环境

| 工具 | 版本 |
|---|---|
| Node.js | v24.14.0 |
| npm | 11.9.0 |
| Git | 2.56.1.windows.1 |

![图 S1 三个工具的版本](asset/s1-versions.png)

*图 S1　npm 那两行黄色是仓库 `.npmrc` 里有 npm 不认识的新配置项，不影响结果。*

根 `package.json` 要求 `node >=22.19.0`，我用的是 24，所以没出现 `EBADENGINE`。

## 二、源码

用的是小组仓库：

```
https://github.com/SAD-OpenStudy/pi-hunnu-2026.git
```

```powershell
git clone --branch main https://github.com/SAD-OpenStudy/pi-hunnu-2026.git
cd pi-hunnu-2026
```

![图 S2 仓库信息](asset/s2-repo.png)

*图 S2　分支 `main`，提交 `32bbaf65e2218fc3407880ab1221aae0f8be2cea`，`git status --short` 没输出。*

## 三、配置

![图 S3 engines 和 scripts.build](asset/s3-config.png)

- 版本要求在根 `package.json` 的 `engines.node`，值是 `>=22.19.0`。
- 构建命令在根 `package.json` 的 `scripts.build`，内容是一串 `cd packages/xxx && npm run build`。它自己不编译，只是按顺序进子包，`&&` 保证前一个失败就停。

## 四、装依赖

```powershell
npm install --ignore-scripts
```

这条命令按 `package.json` 和 `package-lock.json` 下载依赖，生成 `node_modules`，把 `packages/` 下的子包互相链接，顺带装上 `typescript`、`esbuild` 这些开发工具。`--ignore-scripts` 只是跳过安装期的自动脚本，后面自己跑 `npm run build` 不受影响。没加 `-g`，所以装的是本地依赖，全局的 `pi` 命令没变。

![图 S4 安装结束](asset/s4-install.png)

*图 S4　`added 331 packages in 1m`，只有警告没有 error。两条 `deprecated` 是依赖包过时提示；`Unknown project config` 是 `.npmrc` 里两个当前 npm 还不认识的键。*

这里没有 `found 0 vulnerabilities`。npm 用的镜像是 `registry.npmmirror.com`，它没实现审计接口，`npm audit` 会返回 `NOT_IMPLEMENTED`，所以安装汇总里不打印审计结果。

## 五、编译

```powershell
npm run build
```

![图 S5-1 构建结尾](asset/s5-build-progress.png)

*图 S5-1　最后进到 `packages/coding-agent`，先 `tsc` 再打包，末行 `Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)`。*

![图 S5-2 退出码和产物验证](asset/s5-build.png)

*图 S5-2　`$LASTEXITCODE` 是 0，`Test-Path` 返回 `True`，直接运行产物得到 `1.5.2`，和 `package.json` 的版本一致。*

`dist` 是产物，改代码要改 `src`，下次 build 会覆盖 `dist`。这次还生成了模型目录数据，在 `packages/ai/src/providers/data` 下有 43 个 JSON，内容是模型列表、价格这类配置，不是模型权重。

## 六、跑源码

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

![图 S6-1 本地源码启动](asset/s6-pi-start.png)

*图 S6-1　加载了 `AGENTS.md`、4 个 skill、7 个 prompt、5 个扩展，底部显示模型和当前目录。*

![图 S6-2 提问和回复](asset/s6-pi-answer.png)

*图 S6-2　提示词「请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。」和模型的回复。*

怎么确认跑的是本地源码：命令是 `.\pi-test.bat`，不是 `pi`。这个 bat 走 `pi-test.ps1`，用 Node 跑 `packages/coding-agent/src/cli.ts`，也就是仓库里的源码。

两个入口的用途：`src` 入口适合开发和调试，改完直接看效果，不用构建；`dist/bundle/cli.js` 适合验证构建结果，或者在没有源码的机器上运行。

## 七、遇到的问题

### 1. 第一次 `npm run build` 报 `fetch failed`

![图 S7 网络超时](asset/s5-fail2-network.png)

*图 S7　报 `ConnectTimeoutError`，地址是 IPv6 的 `2606:4700:3033::6815:3e43:443`，然后 `generate-models` 失败。*

我先用 curl 试了 `models.dev` 和 `openrouter.ai` 的接口，都能返回 200，说明网络本身没问题。真正原因是 Node 解析域名时优先走 IPv6，而这台机器的 IPv6 出站是超时的，每次都等十秒再失败。

解决：让 Node 优先用 IPv4，在同一个终端里先设变量再构建。

```powershell
$env:NODE_OPTIONS="--dns-result-order=ipv4first"
npm run build
```

### 2. `npm run build:offline` 报模型数据缺失

![图 S8 数据缺失](asset/s5-fail1-model-data.png)

*图 S8　`check:model-data` 报 `amazon-bedrock.json` 不存在，提示先跑 `hydrate:model-data`。*

我一开始以为跳过联网那步用 `build:offline` 就行，其实反了：`build:offline` 是复用已经生成的模型数据，而这份数据本身要靠 `npm run build` 联网生成。仓库里 `src/providers/data` 是空的，生成物不进 Git，所以第一次必须跑完整的 `npm run build`。

### 3. 打包时报 `@esbuild/win32-x64` 找不到

```
Error: The package "@esbuild/win32-x64" could not be found, and is needed by esbuild.
```

这是因为装依赖时加了 `--ignore-scripts`，esbuild 的平台包没被装上。补装同版本就好：

```powershell
npm install --ignore-scripts --no-save @esbuild/win32-x64@0.28.2
npm --prefix packages/coding-agent run build
```

版本号要和 `node_modules/esbuild/package.json` 里的一致（这里是 0.28.2），不然 esbuild 起不来。

三个问题解决后，`npm run build` 退出码 0，产物和版本号都对得上。
