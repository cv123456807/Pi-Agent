# 实践课1：Pi Agent 安装与使用

| 项目 | 内容 |
| --- | --- |
| 姓名 / 拼音 | 【姓名】 / 【zhangsan】 |
| 学号 | 【学号】 |
| 班级 | 【班级】 |
| 完成日期 | 2026-12-02 |
| 作业仓库 | 待填 |
| Issue | 待填 |

---

## 一、实验环境

| 项目 | 值 |
| --- | --- |
| 操作系统 | Windows 10 家庭中文版 25H2 |
| 终端 | Windows Terminal（PowerShell） |
| Node.js | v24.14.0 |
| npm | 11.9.0 |
| Git | 2.55.0 (windows) |
| Pi | **v1.7.0**（官方安装脚本安装，安装目录 `C:\Users\oujian\.pi\agent\install\releases\1.7.0`） |
| 模型提供商 | DeepSeek |
| 使用模型 | `deepseek-v4-pro`、`deepseek-flash` |
| 练习目录 | `D:\Desktop\github\github\1~5\01\pi-test` |

---

## 二、任务一　本地安装并启动 Pi

### 2.1 操作过程

1. 在 Windows Terminal 中执行官方安装命令：

   ```powershell
   powershell -c "irm https://pi.dev/install.ps1 | iex"
   ```

2. 按安装器提示确认安装；安装完成后**关闭所有旧终端并重新打开**（PATH 的修改只对之后启动的进程生效）。
3. 新建练习目录并在其中启动：

   ```powershell
   mkdir pi-test
   cd pi-test
   pi
   ```

### 2.2 验收截图 S1

![图 S1 Pi 已启动，尚未配置模型](assets/s1-start.png)

*图 S1　Pi v1.7.0 在 `D:\Desktop\github\github\1~5\01\pi-test` 启动成功：窗口标题为 `pi - pi-test`，底部状态栏显示当前工作目录，右上角模型状态为 `unknown`，并提示 `No models available`。*

### 2.3 结果说明

截图中的三处信息共同证明"安装完成并成功启动"，而不是只下载了一半：

| 证据 | 位置 | 说明 |
| --- | --- | --- |
| 版本号 `v1.7.0` | 左上角启动横幅 | 客户端本体已安装完成 |
| 工作目录 `D:\Desktop\github\github\1~5\01\pi-test` | 底部状态栏 | Pi 运行在指定的练习目录中 |
| `No models available` | 黄色警告 | 客户端已正常启动，只差模型认证——这正是任务一的预期终点 |

另外两条 `Warning: Failed to download fd / ripgrep` 是本机证书校验导致的**可选工具**下载失败（企业代理的根证书未被 Node 信任），不影响启动与后续会话。

---

## 三、任务二　配置模型并完成一次会话

### 3.1 操作过程

1. 进入 DeepSeek 开放平台，在 `API keys` 页面创建密钥。
2. 回到 Pi，输入 `/login` → `Sign in with an API key` → 选择 `DeepSeek` → 粘贴密钥。
3. 选择模型 `deepseek-v4-pro`，发送第一条消息：`你好`。

凭据由 Pi 保存在 `C:\Users\oujian\.pi\agent\auth.json`，本报告不含任何密钥内容。

### 3.2 验收截图 S2

![图 S2 配置成功后完成的一次会话](assets/s2-session.png)

*图 S2　认证成功提示 `Saved API key for DeepSeek. Selected deepseek-v4-pro.`；发出提示词 `你好` 后模型正常返回中文回复；底部状态栏显示 `deepseek-v4-pro • thinking off`，并显示本次用量 `↑1.6k ↓43 $0.002`、上下文窗口 `1.0M`。*

### 3.3 结果说明

S2 一张图同时满足三项要求：

| 要求 | 对应证据 |
| --- | --- |
| 自己发出的提示词 | 高亮块中的 `你好` |
| 模型的实际回复 | 下方完整中文答复（说明可查看/修改代码、运行命令排查问题等） |
| 当前模型信息 | 状态栏 `deepseek-v4-pro • thinking off` |

状态栏的 `↑1.6k ↓43 $0.002` 是真实的 token 用量与计费，说明这是一次真实 API 调用。

---

## 四、任务三　切换模型与模型思考级别

### 4.1 切换模型

用 `/model` 打开模型选择器，列表中当前模型 `deepseek-v4-pro` 带 `✓` 与 `default` 标记，同提供商下另有 `deepseek-flash (DeepSeek V4.1 Flash)`。选择 `deepseek-flash` 后发送短问题验证。

![图 S3-1 模型选择器](assets/s3-model.png)

*图 S3-1　`/model` 选择器：顶部提示 `Only showing models from configured providers`；当前模型 `deepseek-v4-pro [deepseek] · default`，另一可选模型 `deepseek-flash (DeepSeek V4.1 Flash) [deepseek]`。*

![图 S3-2 切换后模型正常作答](assets/s3-model-after.png)

*图 S3-2　`Model: deepseek-flash`，发出「请用一句话解释持续集成」后正常返回答案；底部状态栏已变为 `deepseek-flash • thinking off`，用量 `↑3.2k ↓76 $0.003`。*

### 4.2 切换思考级别

在 `deepseek-flash` 上用 `/thinking` 把思考级别调为 `low`，再问同一个问题，确认仍能正常回复。

![图 S3-3 思考级别切换为 low](assets/s3-thinking.png)

*图 S3-3　同一问题的两次回答下方均显示 `Thinking level: low`；对比 S3-2 底部状态栏的 `thinking off`，可见思考级别已由默认（off）切换为 low。*

### 4.3 记录表

| 项目 | 切换前 | 切换后 |
| --- | --- | --- |
| 模型 | `deepseek-v4-pro` | `deepseek-flash` |
| 思考级别 | `off`（状态栏 `thinking off`） | `low` |

**选择理由**：这次验证的是"用一句话解释持续集成"这类简单问答，不需要多步推理，所以换成响应更快的 `deepseek-flash` 并把思考级别从 `off` 提到 `low`，用很小的额外等待换取更完整的表述；如果任务变成"分析一段报错的原因"，我会保留 `deepseek-v4-pro` 并继续提高思考级别，因为那类问题需要多步推理，慢一点也值得。需要说明的是，思考级别是模型的推理参数，不是更换模型，也不是显示/隐藏思考文本；更高的级别并不保证答案一定更好，只会增加等待时间和用量。

---

## 五、任务四　引用代码并粘贴小图片

### 5.1 A　使用 `@` 引用代码文件

在 `pi-test` 目录创建 `hello.py`（`add` 函数 + `print(add(2, 3))`），启动 Pi 后输入 `@`，在候选列表中选中 `hello.py`，再发送提示词。

![图 S4-1 @ 引用 hello.py 并得到解释](assets/s4-python.png)

*图 S4-1　输入框中引用了 `@hello.py`，问题为"请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件"；回复逐行解释了 `def add(a, b)`、`return a + b`、`print(add(2, 3))`，并给出运行输出 `5`，同时未修改文件。*

**验收核对**：回复解释了 `add` 为两数相加 ✅；指出输出为 `5` ✅；文件未被修改 ✅。

### 5.2 B　粘贴小图片并测试

准备一张小图片（约 200×200，绿色圆形 + 白色数字 7），在输入区附加图片后提问。

![图 S4-2 原始测试小图](assets/s4-image.png)

*图 S4-2　本次测试用的原始小图（195×226，绿色圆形背景 + 白色数字 7），用于核对模型识别结果。*

![图 S4-3 图片识别结果](assets/s4-answer.png)

*图 S4-3　输入区已带出图片 `D:\Desktop\github\github\1~5\01\pi-test\7.png` 并提问"请描述图片中的颜色、形状和数字"；模型回复：主体为绿色（近似 `#00C853`）、形状为绿色圆角方块（接近圆形）、中央是白色阿拉伯数字 7。*

**验收核对**：颜色＝绿 ✅；形状＝圆形/圆角方块 ✅；数字＝7 ✅。

**补充说明**：本次是通过在输入区引用本地图片文件 `7.png` 的方式把图像附加给模型的（截图中路径与提问显示在同一行）。图片确实进入了上下文——模型的回复中出现了只有看到图才会知道的细节（如颜色近似 `#00C853`、四角为白色背景），而不是靠猜。

---

## 六、任务五　安装并使用一个插件

### 6.1 插件信息

| 项目 | 内容 |
| --- | --- |
| 名称 | `pi-web-access` |
| 来源 | `npm:pi-web-access`（<https://pi.dev/packages>） |
| 安装命令 | `pi install npm:pi-web-access` |
| 作用 | 为 Pi 增加联网抓取网页内容的能力（`fetch` / `fetch_content` 工具） |
| 所需配置 | 无需额外 API Key |

### 6.2 加载证据（重启后）

安装完成后**退出原会话**，在终端重新运行 `pi`，启动信息中出现 `[Extensions]` 区块（安装命令本身的成功输出未单独截图，以下面的加载结果为准）：

![图 S6-1 重新启动后插件已加载](assets/s5-extension.png)

*图 S6-1　重新运行 `pi` 后，启动横幅下方 `[Extensions]` 区域显示 `pi-web-access:dist`，说明包已被 Pi 扫描并加载。*

### 6.3 功能试用

![图 S6-2 插件功能调用结果](assets/s6-use.png)

*图 S6-2　发出"请获取 https://example.com 的页面标题"后，Pi 调用 `fetch` 工具（`mode: raw`，返回 577 chars，HTML 中可见 `<title>Example Domain</title>`），并回答"页面标题是 Example Domain，来源：https://example.com 的 `<title>` 标签内容"。*

### 6.4 三点区分

- **安装成功**：`pi install` 命令执行完成；
- **加载成功**：重启后 `[Extensions]` 中出现 `pi-web-access:dist`；
- **功能可用**：`fetch` 工具真实返回网页内容并给出标题。

三者是递进关系，只有第三层才证明插件真的能干活。

---

## 七、任务六　让 AI 安装一个 PPT Skill

### 7.1 安装结果

让 AI 从 `anthropics/skills` 仓库把 `skills/pptx` 完整目录下载到项目的 `.pi/skills/pptx`，保留 `SKILL.md`、`LICENSE.txt` 和 `scripts` 等支持文件，并记录来源。

![图 S7 pptx 目录结构](assets/s7-folder.png)

*图 S7　`D:\Desktop\github\github\1~5\01\pi-test\.pi\skills\pptx` 目录内容：`scripts`（文件夹）、`LICENSE.txt`、`SKILL.md`、`SOURCE.txt`（记录来源信息）。说明下载的是完整 Skill 目录，而不是只有 `SKILL.md` 一个文件。*

### 7.2 启动发现

退出会话，在项目目录重新运行 `pi`，`Ctrl+O` 的资源列表中同时出现该项目的 Skill 与 Extension：

![图 S8-1 重新启动后发现 pptx](assets/s8-discover.png)

*图 S8-1　启动信息中 `[Skills] → project` 指向 `D:\Desktop\github\github\1~5\01\pi-test\.pi\skills\pptx\SKILL.md`；`[Extensions] → project` 指向 `npm:pi-web-access`。工作目录即本次安装所在项目。*

### 7.3 显式调用

![图 S8-2 调用 /skill:pptx 的回复](assets/s8-invoke.png)

*图 S8-2　输入 `/skill:pptx 请说明这个 Skill 的名称、用途和所在目录` 后，Pi 依据技能内容回答：名称 `pptx`；所在目录 `D:\Desktop\github\github\1~5\01\pi-test\.pi\skills\pptx\SKILL.md`；用途为处理 `.pptx` 文件的创建、编辑、读取、视觉预览与质量检查，并列出 `pptxgenjs`、解包改 XML、幻灯片缩略图、`validate.py` 校验等具体做法。*

### 7.4 四个层次自评

| 层次 | 是否达成 | 证据 |
| --- | --- | --- |
| 安装成功 | ✅ | 磁盘上存在完整目录（S7） |
| 发现成功 | ✅ | 启动资源列表 `[Skills]` 出现 `pptx`（S8-1） |
| 调用成功 | ✅ | `/skill:pptx` 返回名称、用途、路径（S8-2） |
| 生成 PPT | 未做（选做） | 本机未安装 `pptxgenjs` 等依赖，未强行生成 |

---

## 八、遇到的问题与解决

| 问题 | 现象 | 原因与处理 |
| --- | --- | --- |
| 装完命令找不到 | 新开的终端才可用 | PATH 只对之后启动的进程生效，安装后必须重开终端 |
| `fd` / `ripgrep` 下载失败 | 启动时黄色 Warning | 企业代理根证书未被 Node 信任，属于可选工具；不影响启动与会话 |
| 模型列表只有 DeepSeek | `/model` 只列出已配置提供商的模型 | 属正常行为，提示 `Only showing models from configured providers` |
| 图片识别第一次答"看不到图" | 模型误判自身能力 | 重新附加图片后正常识别，S4-3 可见其自我纠正过程 |

---

## 九、提交信息

### Issue 标题

```text
实践课1： Pi Agent安装与使用 [姓名拼音]
```

### Issue 正文

```markdown
## 实践课1：Pi Agent 安装与使用

- 姓名：【姓名】
- 学号：【学号】
- 班级：【班级】
- 仓库：【仓库链接】
- 报告：【README.md 链接】

## 完成情况

| 任务 | 状态 | 证据 |
| --- | --- | --- |
| 任务一 本地安装并启动 | ✅ | S1 |
| 任务二 配置模型 + 首次会话 | ✅ | S2 |
| 任务三 切换模型与思考级别 | ✅ | S3-1 ~ S3-3 |
| 任务四 @ 引用代码 + 粘贴图片 | ✅ | S4-1 ~ S4-3 |
| 任务五 安装并使用插件 | ✅ | S6-1、S6-2 |
| 任务六 安装 PPT Skill（选做） | ✅（前三层） | S7、S8-1、S8-2 |

环境：Windows 10 · Windows Terminal · Node v24.14.0 · Pi v1.7.0 · DeepSeek deepseek-v4-pro / deepseek-flash

> 报告与截图中不含任何 API Key 或凭据信息。
```

---

## 附：附件清单

| 文件 | 对应任务 | 内容 |
| --- | --- | --- |
| `assets/s1-start.png` | 任务一 S1 | 启动成功、版本与工作目录 |
| `assets/s2-session.png` | 任务二 S2 | 配置成功后的首次会话 |
| `assets/s3-model.png` | 任务三 S3-1 | 模型选择器（v4-pro / flash） |
| `assets/s3-model-after.png` | 任务三 S3-2 | 切换为 flash 后的正常回复 |
| `assets/s3-thinking.png` | 任务三 S3-3 | 思考级别 `low` |
| `assets/s4-python.png` | 任务四 S4-1 | `@hello.py` 引用与解释 |
| `assets/s4-image.png` | 任务四 S4-2 | 原始测试小图 |
| `assets/s4-answer.png` | 任务四 S4-3 | 图片识别结果 |
| `assets/s5-extension.png` | 任务五 S6-1 | 重启后 `[Extensions]` 已加载 |
| `assets/s6-use.png` | 任务五 S6-2 | `fetch` 工具调用结果 |
| `assets/s7-folder.png` | 任务六 S7 | `pptx` 目录结构 |
| `assets/s8-discover.png` | 任务六 S8-1 | 启动发现 `[Skills] pptx` |
| `assets/s8-invoke.png` | 任务六 S8-2 | `/skill:pptx` 调用与回复 |
