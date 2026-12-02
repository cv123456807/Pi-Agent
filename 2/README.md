# 实践课2：组织建仓与 Pi Agent 源码分析

姓名：欧健（Ou Jian）　学号：202430224088　小组：`SAD-OpenStudy`
个人报告仓库：<https://github.com/cv123456807/Pi-Agent>
小组仓库：<https://github.com/SAD-OpenStudy/pi-hunnu-2026>
本人重点分析的模块：`ai`、`coding-agent`

## 一、源码获取

以文本形式记录 clone 地址，方便在 Issue 里检索：

```
https://github.com/SAD-OpenStudy/pi-hunnu-2026.git
```

```powershell
git clone --branch main https://github.com/SAD-OpenStudy/pi-hunnu-2026.git
cd pi-hunnu-2026
```

![图 S1 源码下载后的仓库信息](asset/1c645ca5d49544c5f6f7cec1947f38b1.png)

*图 S1　`origin` 指向小组仓库；分支 `main`；提交 `32bbaf65e2218fc3407880ab1221aae0f8be2cea`；`git status --short` 无输出。*

| 项目 | 值 |
|---|---|
| 本地仓库 | `D:\Desktop\github\github\pi-hunnu-2026\pi-hunnu-2026-main\pi-hunnu-2026-main` |
| origin | `https://github.com/SAD-OpenStudy/pi-hunnu-2026.git` |
| 分支 / 提交 | `main` / `32bbaf65e2218fc3407880ab1221aae0f8be2cea` |
| 工作区 | 干净（`status --short` 为空） |

## 二、任务三：模块功能与依赖

### 1. 构建顺序

根 `package.json` 的 `build` 按固定顺序进 11 个子包：

```
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

`build:offline` 和它一样，只把 `ai` 换成不联网生成模型目录的版本。

### 2. 模块分析表

| 子文件夹 | 功能 | build 做什么、生成什么 | 内部依赖 | 依据 |
|---|---|---|---|---|
| `telemetry` | 厂商无关的遥测接口：span、metrics、跨进程传播，附 NOOP 和内存实现，零依赖 | `tsc -p tsconfig.build.json`，`src` → `dist`，出 `index/render/testing` 三个入口 | 无 | `packages/telemetry/package.json`、`src/index.ts` |
| `schema` | JSON Schema 构建器 + 不用 `eval` 的校验器（编译成闭包），零依赖 | `tsc` → `dist/index.js`、`dist/formats/*` | 无 | `packages/schema/package.json`、`src/index.ts` |
| `chord` | 跨进程对象框架：契约、facet、活引用、文档事务、job、插件热重载 | `tsc` → `dist` 下 26 个子入口（`./context`、`./sqlite`、`./http`、`./react` 等） | schema、telemetry（peer：esbuild/react/ws，可选） | `package.json`、`src/contracts/schema.ts` |
| `tui` | 终端 UI 框架：差分渲染、同步输出、组件、markdown、CJK 宽度 | `tsc` → `dist/index.js`；原生插件另用 `build:native:*` 生成 `native/prebuilds/*.node` | 无（外部 marked 等） | `package.json`、`native/win32/build.mjs` |
| `codemode` | 在 QuickJS（WASM）里跑模型写的 JS，只能调用注入的 tool，嵌套调用不进上下文 | `tsc` → `dist`，子入口 `./`、`./declarations`、`./portable`、`./worker` | 无（外部 quickjs-wasi） | `package.json`、`src/runtime/host.ts` |
| `mcp` | 独立 MCP 客户端：stdio / HTTP / 管道 transport、OAuth、工具名与输出裁剪 | `tsc` → `dist`，子入口 `./`、`./oauth`、`./testing` | 无（外部 cross-spawn） | `package.json`、`src/client.ts` |
| `ai` | 统一 LLM 接口：各家 provider、认证、token 与费用统计、模型目录 | `generate-models` 由 `catalog/` 生成 `models.generated.ts` 和 `src/providers/data`；再 `check:model-data` + `tsc`，最后把数据复制进 `dist/providers` | schema、telemetry | `package.json` scripts、`catalog/generate.ts` |
| `durable` | 可恢复的 agent 运行时：会话与工具调用先落盘再展示，崩溃后可续跑 | `tsc` → `dist` 及 `./env`、`./tools`、`./storage/*` 等；`paths` 指向 `../chord/dist` | chord、ai、codemode、schema、telemetry | `tsconfig.build.json`、`src/harness/agent.ts` |
| `env` | 远程执行环境：工具在远端（SSH）跑，存储和凭据留本地；`daemon/` 是 Rust 程序 | `tsc` → `dist/index.js`；Rust daemon 用单独的 `build:daemon`（cargo），不在主链里 | durable、chord | `package.json` scripts、`daemon/Cargo.toml` |
| `agent` | agent 核心：agent loop、工具执行、事件流 | `tsc` → `dist/index.js`；`paths` 指向 `../ai/dist` | ai、schema | `src/agent-loop.ts`、`src/types.ts` |
| `coding-agent` | 成品 CLI/TUI（`bin: pi`）：参数、会话、四种模式、扩展与 skill、导出 HTML | `tsc` 后复制主题/图片/模板资源并加可执行位，再用 esbuild 打包到 `dist/bundle/`（含 OAuth、Bedrock、codemode worker） | agent、ai、tui、mcp、codemode | `package.json` scripts、`scripts/build-coding-agent-bundle.mjs` |

和作业表格的差异：`packages/` 实际有 12 个包，多一个 `evals`（无内部依赖，也不在 build 链里）；`apps/` 下还有 `p2`、`p2-mac`、`p3` 三个应用，同样不在 build 链里。表里 11 个模块与作业表格一一对应。

### 3. 依赖关系图

箭头是「使用方 → 被依赖方」。

![图 D1 模块层级与直接依赖](asset/module-dependency.png)

*图 D1　图源见 `asset/module-dependency.mmd`，另有 `asset/module-dependency.svg`。*

```mermaid
graph TD
  subgraph L3["L3 应用层"]
    CA["coding-agent"]
  end
  subgraph L2["L2 模型与运行时层"]
    AG["agent"]
    AI["ai"]
    DU["durable"]
    EN["env"]
  end
  subgraph L1["L1 框架与能力层"]
    CH["chord"]
    TUI["tui"]
    CM["codemode"]
    MCP["mcp"]
  end
  subgraph L0["L0 基础契约层"]
    SC["schema"]
    TE["telemetry"]
  end
  CA --> AG
  CA --> AI
  CA --> TUI
  CA --> MCP
  CA --> CM
  AG --> AI
  AG --> SC
  DU --> CH
  DU --> AI
  DU --> CM
  DU --> SC
  DU --> TE
  EN --> DU
  EN --> CH
  AI --> SC
  AI --> TE
  CH --> SC
  CH --> TE
```

分层依据按「内部依赖深度 + 运行时角色」：

| 层 | 模块 | 为什么在这一层 |
|---|---|---|
| L0 | schema、telemetry | 不依赖任何内部包，只提供契约，被所有人复用 |
| L1 | chord、tui、codemode、mcp | 能独立安装使用，向上提供框架或能力 |
| L2 | ai、durable、env、agent | 把下面几层组装成能跑 agent 的东西 |
| L3 | coding-agent | 唯一的成品 CLI，同时用 5 个包 |

图里只画 `dependencies`。`chord` 的 esbuild/react/ws 是可选 peer，根目录的 esbuild、typescript、biome、pnpm 是仓库开发工具，都不算模块运行依赖。

### 4. 三个问题

**问题 1：根目录和子模块的 `npm run build` 各读什么配置、做什么？**

根目录只读根 `package.json` 的 `scripts.build` 和 `workspaces`，不读任何 `tsconfig`，作用就是把 11 条 `cd packages/<x> && npm run build` 串成拓扑序。

子模块读本包 `package.json` 的 `scripts` 和 `tsconfig.build.json`（继承根 `tsconfig.base.json`：ES2024/Node16、strict、declaration + declarationMap + sourceMap、`rewriteRelativeImportExtensions`），执行 `tsc` 把 `src` 编成 `dist`，产物是 `.js` + `.d.ts` + 两种 `.map`。

三个例外：`ai` 前半段是生成模型目录并校验是否最新，不是编译；`coding-agent` 后半段是 esbuild 打包加复制资源、加可执行位；`env` 的 Rust daemon 和 `tui` 的 C 插件故意留在主链外，要单独跑 `build:daemon`、`build:native:*`。

**问题 2：构建顺序和依赖是什么关系？相邻的模块一定互相依赖吗？**

顺序就是拓扑序。包之间靠 `dist` 相连：`exports` 的 `types` 指向 `dist/*.d.ts`，各包 `tsconfig.build.json` 的 `paths` 也直接指向 `../<包>/dist/*.d.ts`，依赖没编就找不到类型，所以被依赖的必须排在前面。`coding-agent` 的打包脚本还直接写了检查，输入缺失就报 `Bundle input is missing … Build the workspace packages first.`

相邻不一定互相依赖，反例是 `chord → tui`、`tui → codemode`、`mcp → ai`、`env → agent`：`tui`、`codemode`、`mcp` 内部依赖为空，放在哪都行；`env` 只依赖 `durable` 和 `chord`，跟 `agent` 没关系。反过来不相邻也可能有依赖，`coding-agent` 依赖的 `codemode` 就排在它前面 5 个位置。

**问题 3：一条涉及三个以上模块的依赖路径，它们怎么分工？**

`coding-agent → agent → ai → schema`：

- `schema` 定契约。`ai` 用它写 provider 的参数结构，`agent` 用它定义工具参数和消息类型；编译成闭包不用 `eval`，所以沙箱里也能校验。
- `ai` 管模型。把各家 provider 的差异收成一个流式接口，处理认证、token 与费用统计、模型目录，上层只管按模型名发消息拿事件流。
- `agent` 跑循环。把系统提示、历史消息、工具定义交给 `ai`，收到工具调用就执行并写回上下文，循环到不再调工具，全程抛事件流。
- `coding-agent` 做交互。参数解析、会话持久化、用 `tui` 渲染事件流，另有 print/json/rpc 三种非交互模式，并通过 `mcp` 接外部工具、`codemode` 提供脚本沙箱。

## 三、文件清单

- `asset/1c645ca5d49544c5f6f7cec1947f38b1.png`：图 S1
- `asset/module-dependency.mmd`：依赖图源文件，可编辑
- `asset/module-dependency.png` / `.svg`：依赖图渲染结果
- `README.md`：本报告
