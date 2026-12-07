# 实践课4：Pi Agent 的模型调用与运行流程

姓名：欧健　学号：202430224088　小组：SAD-OpenStudy
个人仓库：<https://github.com/cv123456807/Pi-Agent>

## 任务一　加两行日志

改的文件是 `packages/agent/src/agent-loop.ts`。原第 412、284 行，插入后是第 413、285 行。

**S1　模型调用前**

![图 S1](assets/s1-editor.png)

*图 S1　第 413 行是新增日志，下一行就是 `await streamFunction(...)`。*

```diff
+	console.error("[P4] Agent 即将请求模型"); // 新增
 	const response = await streamFunction(config.model, llmContext, {
```

**S2　工具结果写回上下文后**

![图 S2](assets/s2-editor.png)

*图 S2　日志在 `for` 循环里，紧跟 `currentContext.messages.push(result)`。*

```diff
 	for (const result of toolResults) {
 		currentContext.messages.push(result);
+		console.error("[P4] 工具结果已加入上下文"); // 新增
 		newMessages.push(result);
 	}
```

## 任务二　重新编译并启动

**S3　构建**

![图 S3a](assets/s3a-build.png)

![图 S3b](assets/s3b-build.png)

*图 S3　`npm run build` 跑完，`$LASTEXITCODE` 返回 0。*

本机连不上 NVIDIA 和 radius 两个模型源，生成模型目录时用上次构建的数据顶替这两次查询，其余步骤没动。

**S4　启动编译产物**

![图 S4](assets/s4-tui.png)

*图 S4　用 `node .\packages\coding-agent\dist\cli.js` 打开的界面，模型 deepseek-v4-pro，思考级别 high。*

## 任务三　两次会话对比

`practice4.txt` 里写的是 `P4-OUJIAN-7K2`。

| 项目 | A：直接问答 | B：读取文件 |
| --- | --- | --- |
| 输入给 Pi | 请直接用一句话解释什么是 Git 分支。 | 请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。 |
| 工具调用 | 没有 | 调用一次 `read` |
| 模型调用轮数 | 1 轮 | 2 轮 |
| [P4] 日志 | 1 条 | 3 条 |
| 回复 | Git 分支是一条独立于主线的开发线路…… | 文件中的实验代号是 P4-OUJIAN-7K2。 |

**S5　会话 A**

![图 S5](assets/s5-sessionA.png)

*图 S5　没有工具调用，只有一条“即将请求模型”，然后直接回答。*

**S6　会话 B**

![图 S6a](assets/s6a-sessionB.png)

![图 S6b](assets/s6b-logs.png)

*图 S6a 是界面里的 `read` 记录和回复；图 S6b 是同一次运行的 stderr 日志，顺序为：请求模型 → 工具结果入上下文 → 再请求模型。*

### 流程说明

A 只有一轮：输入进上下文，agent 请求一次模型，模型直接回答。

B 有两轮。第一轮模型返回 `read` 工具调用；工具在本地执行，结果写进 `currentContext.messages`，这时打印“工具结果已加入上下文”；循环回到模型调用，第二次请求就多带了这条文件内容，模型据此说出代号。真正读文件的是 `read` 工具，模型只负责发起调用、读取结果。

```mermaid
flowchart LR
    U[用户输入] --> C[coding-agent<br/>CLI 与会话]
    C --> A[agent<br/>agent-loop 循环]
    A -->|上下文| I[ai<br/>streamFunction]
    I -->|HTTPS| M[(远程模型服务<br/>DeepSeek)]
    M -->|回复或工具调用| I
    I --> A
    A -->|工具结果写回上下文| A
    A --> C
```

两类日志的分工：`Agent 即将请求模型` 标出一轮模型调用的起点；`工具结果已加入上下文` 标出工具结果进入上下文的时刻，也就是循环的后半段。
