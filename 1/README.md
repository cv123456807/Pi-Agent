# 实践课1：Pi Agent 安装与使用 实验报告

## 任务一　本地安装并启动 Pi

**验收截图 S1**

![图 S1 Pi 启动，尚未配置模型](assets/s1-start.png)

*图 S1　Pi v1.7.0 已启动，当前目录 `D:\Desktop\github\github\1~5\01\pi-test`；底部提示 `No models available`。*

---

## 任务二　配置模型并完成一次会话

**验收截图 S2**

![图 S2 配置成功后的一次会话](assets/s2-session.png)

*图 S2　配置成功后提示 `Saved API key for DeepSeek. Selected deepseek-v4-pro.`；发出提示词 `你好`，模型返回问候与能力说明；底部显示当前模型 `deepseek-v4-pro • thinking off`，用量 `↑1.6k ↓43 $0.002`。*

---

## 任务三　切换模型与思考级别

**验收截图 S3**

![图 S3-1 模型选择器](assets/s3-model.png)

*图 S3-1　`/model` 选择器：当前模型为 `deepseek-v4-pro [deepseek] · default`，同提供商下另有 `deepseek-flash (DeepSeek V4.1 Flash) [deepseek]`。*

![图 S3-2 切换后的模型正常作答](assets/s3-model-after.png)

*图 S3-2　选择 `deepseek-flash` 后显示 `Model: deepseek-flash`，发出「请用一句话解释持续集成」得到正常回复，状态栏变为 `deepseek-flash • thinking off`。*

![图 S3-3 思考级别切换](assets/s3-thinking.png)

*图 S3-3　思考级别显示 `Thinking level: low`，切换后重新提问，模型正常回复。*

**结果说明**

| 项目   | 切换前                 | 切换后              |
| ---- | ------------------- | ---------------- |
| 模型   | `deepseek-v4-pro`   | `deepseek-flash` |
| 思考级别 | 默认（`thinking off`） | `low`            |

选择理由：`deepseek-flash` 响应更快，适合"用一句话解释"这类简单问题；思考级别调至 `low` 以减少等待和用量。思考级别是模型的推理设置，不是更换模型，也不是显示/隐藏思考文本；高思考级别不保证每次答案更好。切换后模型均能正常作答。

---

## 任务四　引用代码并粘贴小图片

### A　使用 @ 引用代码文件

**验收截图 S4**

![图 S4-1 @ 引用 hello.py 的解释](assets/s4-python.png)

*图 S4-1　输入框中引用了 `@hello.py`，问题为"请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件"；回复逐行解释了 `add` 函数与 `print(add(2, 3))`，并给出运行输出 `5`，文件未被修改。*

### B　粘贴小图片并测试

**原始测试图片**（195×226，绿色圆形 + 白色数字 7）：

![图 S4-2 用于粘贴测试的小图片](assets/s4-image.png)

*图 S4-2　本次使用的原始小图片，供核对识别结果。*

![图 S4-3 图片识别结果](assets/s4-answer.png)

*图 S4-3　已附加图片的提示、问题和实际回复：模型答出主体为绿色（近似 `#00C853`）、形状为圆角方块（接近圆形）、中央是白色数字 `7`。*

---

## 任务五　安装并使用一个插件

**选用的插件**：`pi-web-access`（来源：<https://pi.dev/packages>）  
**作用**：为 Pi 增加联网抓取网页内容的能力（`fetch` / `fetch_content` 工具）。

**验收截图 S6**

![图 S6-1 重新启动后插件已加载](assets/s5-extension.png)

*图 S6-1　退出原会话后单独运行 `pi`，启动信息 `[Extensions]` 区域显示 `pi-web-access:dist`。*

![图 S6-2 插件功能调用结果](assets/s6-use.png)

*图 S6-2　发出「请获取 https://example.com 的页面标题」，Pi 调用 `fetch` 工具（`mode: raw`，577 chars）并回答"页面标题是 Example Domain"。*

---

## 任务六　让 AI 安装一个 PPT Skill

### 验收截图 S7 —— 目录结构

![图 S7-1 pptx 根目录](assets/s7-folder.png)

*图 S7-1　路径 `D:\Desktop\github\github\1~5\01\pi-test\.pi\skills\pptx`，可见 `scripts`（文件夹）、`LICENSE.txt`、`SKILL.md` 和记录来源的 `SOURCE.txt`。*

### 验收截图 S8 —— 启动发现与实际调用

![图 S8-1 重新启动后发现 pptx](assets/s8-discover.png)

*图 S8-1　在 `pi-test` 重新启动 Pi，`[Skills] project` 显示 `D:\Desktop\github\github\1~5\01\pi-test\.pi\skills\pptx\SKILL.md`；`[Extensions] project` 显示 `npm:pi-web-access`。*

![图 S8-2 显式调用 /skill:pptx](assets/s8-invoke.png)

*图 S8-2　调用 `/skill:pptx` 后，Pi 依据加载的技能内容给出回复：名称 `pptx`、用途（创建、编辑、读取与分析 `.pptx` 文件）、所在目录 `D:\Desktop\github\github\1~5\01\pi-test\.pi\skills\pptx\SKILL.md`。*
