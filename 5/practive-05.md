# 实践课5：Pi Agent 工具调用与会话恢复

姓名：欧健（Ou Jian）　学号：202430224088　小组：`SAD-OpenStudy`
个人仓库：[https://github.com/cv123456807/Pi-Agent](https://github.com/cv123456807/Pi-Agent)

实验用的是本地构建的那份源码：`pi-hunnu-2026 @ 32bbaf6`（v1.5.2），模型 `deepseek-v4-pro`（provider `deepseek`），实验目录 `5/demo`。原始留痕都在 `assets/`：三次运行的事件流 `events-A/B1/B2.jsonl`，会话文件 `sessions/`，两张图的 `fig1/fig2` 的 `.mmd` 源文件和 `.png`。

A、B 两次实验都是用 `--mode json` 跑的。这么做是为了把事件流原样存下来，和 TUI 里看到的是同一条链路：`interactive-mode.ts:1296` 和 `print-mode.ts:139` 都是调用 `session.prompt()`，往下完全一样。

## A. 单轮交互与工具调用

交接单 `demo/handoff.txt` 两行，profile 换成本组的 `kite-482`：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile kite-482
```

新会话里只发一句话：

```powershell
cd D:\Desktop\github\github\1~5\5\demo
node <repo>\packages\coding-agent\dist\cli.js --mode json `
  "请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。" > ..\assets\events-A.jsonl
```

**一次回车，两次模型调用，一次工具执行。** `events-A.jsonl` 里能数出来（行号从 0 起）：


| 行   | 事件                     | 说明                                                            |
| --- | ---------------------- | ------------------------------------------------------------- |
| 2   | `turn_start`           | 第 1 回合开始                                                      |
| 46  | `tool_execution_start` | `read` 参数 `{"path":"handoff.txt","offset":null,"limit":null}` |
| 47  | `tool_execution_end`   | 返回两行文本                                                        |
| 50  | `turn_end`             | 第 1 回合结束（只交出了一个 toolCall）                                     |
| 51  | `turn_start`           | 第 2 回合，带着 toolResult 再问模型                                     |
| 93  | `agent_end`            | 这一轮交互结束                                                       |


最终答复原文：

> handoff.txt 内容如下：
> **待办**：补充 README 的启动说明
> **启动命令**：`npm run demo -- --profile kite-482`

会话文件记下的消息顺序也一致：`system → user → assistant(toolCall read) → toolResult → assistant(答复)`。

![图 1 单轮工具调用的代码级时序图](assets/fig1-sequence.png)

*图 1　五条生命线按职责分：用户、交互与会话层、Agent 执行层、模型请求层、*`read` *工具。箭头上的都是真实函数名和行号。*

几个容易看漏的点：

- **"一个回合"不是"一轮交互"**。`turn_end` 出现在 toolResult 之后，第 2 个 `turn_start` 是同一个循环里转了一圈，`runLoop` 的 `while (true)`（`agent-loop.ts:188`）每圈对应一次模型请求。
- **read 是流式读，不是整块 buffer**。`read.ts:301` 判断 `createReadStream` 存在且 `isStreamableRange(offset, limit)` 成立，就走 `selectLinesFromStream`；本次没给 offset/limit，属于可流式区间，所以走的是流（`read.ts:88` 的 `handle.createReadStream`）。只有不可流式的区间才会退到 `selectLinesFromBuffer`（`read.ts:308`）。
- **回复显示在** `message_update` **/** `message_end` **分支**。事件经 `session.subscribe`（`interactive-mode.ts:3526`）进 `handleEvent`（3531），`case "message_update"`（3649）里交给 `StreamingMessageComponent.updateContent` 边收边画，`message_end`（3685）收尾，最后 `ui.requestRender`。



## B. 恢复上次会话，继续写 README

同一个目录，加 `-c` 重新启动，问同一句话：

```powershell
node <repo>\packages\coding-agent\dist\cli.js -c --mode json `
  "接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。" > ..\assets\events-B1.jsonl
```

答出来了，而且**没有调工具**：

> README 启动说明（草稿）：… 在项目根目录执行以下命令：
>
> ```bash
> npm run demo -- --profile kite-482
> ```
>
> 说明：以上启动命令直接取自交接单（handoff.txt）中的完整命令…

不带 `-c`（等于 `/new`）跑一遍完全相同的提问：

```powershell
node <repo>\packages\coding-agent\dist\cli.js --mode json "同一句话" > ..\assets\events-B2.jsonl
```

这次它说没有信息：

> 我这边没有可用于起草的信息。这次会话里我并没有看到：上次的待办内容、交接单（交接单里的完整启动命令）、项目 README 或相关脚本内容 … 请把交接单里的启动命令原文贴给我。


|        | 恢复（`-c`）                                                          | 新建会话                                    |
| ------ | ----------------------------------------------------------------- | --------------------------------------- |
| 会话文件   | `01a24e90-3284…`（和 A 同一个）                                         | `01a24e90-b14c…`（新文件）                   |
| 会话里的消息 | `system, user, assistant, toolResult, assistant, user, assistant` | `system, user, assistant`               |
| 发给模型的  | 6 条：system + 上次问句 + toolCall + toolResult + 上次答复 + 本次提问           | 2 条：system + 本次提问                       |
| 工具调用   | 0 次                                                               | 0 次                                     |
| 结果     | 答出 `kite-482`，input 77 / cacheRead 3200 tokens                    | 说缺少命令，input 144 / cacheRead 2944 tokens |


![图 2 恢复旧会话与新建会话的对照图](assets/fig2-session-compare.png)

*图 2　两条分支都是同一个问题、同一个模型，差别只在启动时有没有把磁盘上的历史消息装回去。*

对应到源码：`-c` 在 `cli/args.ts:111` 解析，`findMostRecentSession`（`session-manager.ts:750`）按工作目录找最近一次的会话文件，流式读 jsonl 后由 `buildSessionProjection` 还原，最后 `this.agent.state.messages = projection.messages`（`agent-session.ts:1006`）塞回 Agent。`/new` 就是另开一个空文件，什么也不用还原。

结论一句话：**模型本身没有记忆。**`-c` **不是让它"记得"，只是把磁盘上的历史消息重新拼进这次请求。**

