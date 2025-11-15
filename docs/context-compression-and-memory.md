# 上下文压缩与持久化记忆详解

> 本文档详细介绍 Translator Agent 项目中的上下文压缩和持久化记忆机制，帮助初学者由浅入深地理解其设计思想和实现方式。

## 目录

- [第一部分：基础概念](#第一部分基础概念)
- [第二部分：为什么需要这些机制](#第二部分为什么需要这些机制)
- [第三部分：上下文压缩详解](#第三部分上下文压缩详解)
- [第四部分：持久化记忆详解](#第四部分持久化记忆详解)
- [第五部分：完整工作流程](#第五部分完整工作流程)
- [第六部分：代码实现细节](#第六部分代码实现细节)
- [第七部分：实际使用案例](#第七部分实际使用案例)

---

## 第一部分：基础概念

### 1.1 什么是上下文 (Context)?

在 AI 对话系统中，**上下文**就是 AI 与用户之间的对话历史记录。

**简单例子：**
```
👤 用户: 帮我翻译 "Hello World"
🤖 AI: 翻译结果是 "你好世界"
👤 用户: 把它改成更正式的说法
🤖 AI: 翻译结果是 "您好，世界"
```

在这个例子中，AI 需要记住：
- 第一句对话（翻译请求）
- 第二句对话（修改请求）
- "它" 指的是什么（"Hello World"）

这些记录就是**上下文**。

### 1.2 什么是上下文压缩 (Context Compression)?

随着对话进行，上下文会越来越长：

```
消息 1: 用户请求翻译...
消息 2: AI 回复翻译结果...
消息 3: 用户修改建议...
消息 4: AI 更新翻译...
...
消息 100: ???
```

**问题**：
- ❌ 发送给 AI 的文本越来越长
- ❌ API 调用费用越来越高（按 token 计费）
- ❌ 响应速度越来越慢
- ❌ 可能超出 AI 模型的上下文长度限制

**解决方案**：上下文压缩

将长对话压缩成简短摘要，保留关键信息，删除冗余内容。

**类比**：就像把一本厚书压缩成"读书笔记"📝

### 1.3 什么是持久化记忆 (Persistent Memory)?

**问题场景**：

```
第一天:
👤 用户: 我喜欢用 "应用程序" 而不是 "应用"
🤖 AI: 好的，记住了

第二天 (重启程序):
👤 用户: 帮我翻译 "app"
🤖 AI: 翻译为 "应用"
👤 用户: 😡 我不是说过要用 "应用程序" 吗？
```

**持久化记忆**就是把用户的长期偏好保存到文件中，下次启动程序时自动加载。

**类比**：就像在笔记本上记录用户的喜好 📓

---

## 第二部分：为什么需要这些机制

### 2.1 实际成本问题

假设一个翻译对话：

| 轮次 | 累计消息数 | 估算 Tokens | API 成本 (假设 $0.01/1K tokens) |
|------|-----------|-------------|--------------------------------|
| 1    | 2         | 500         | $0.005                         |
| 10   | 20        | 5,000       | $0.05                          |
| 50   | 100       | 25,000      | $0.25                          |
| 100  | 200       | 50,000      | $0.50                          |

**使用压缩后**：

| 轮次 | 压缩前 Tokens | 压缩后 Tokens | 节省成本 |
|------|--------------|--------------|---------|
| 50   | 25,000       | 3,000        | 88% ⬇️  |
| 100  | 50,000       | 3,500        | 93% ⬇️  |

### 2.2 用户体验问题

**没有记忆系统**：
```
👤 用户: 翻译 "Settings" 为 "设置"
🤖 AI: ✅ 完成
👤 用户: 翻译 "User Settings"
🤖 AI: 翻译为 "用户设定"  ❌ (应该用 "设置")
```

**有记忆系统**：
```
👤 用户: 翻译 "Settings" 为 "设置"
🤖 AI: ✅ 完成 [记忆: Settings → 设置]
👤 用户: 翻译 "User Settings"
🤖 AI: 翻译为 "用户设置" ✅ (从记忆中读取偏好)
```

---

## 第三部分：上下文压缩详解

### 3.1 压缩流程图

```
┌─────────────────────────────────────────────────────────┐
│                     开始对话                              │
└─────────────────────────────────────────────────────────┘
                          ⬇️
┌─────────────────────────────────────────────────────────┐
│  消息列表 (messages)                                      │
│  ┌───────────────────────────────────────────┐          │
│  │ [1] 用户: 翻译 "Hello"                      │          │
│  │ [2] AI: "你好"                             │          │
│  │ [3] 用户: 改成正式的                        │          │
│  │ [4] AI: "您好"                             │          │
│  │ [5] 用户: 翻译 "Goodbye"                   │          │
│  │ [6] AI: "再见"                             │          │
│  │ ... (越来越多)                              │          │
│  └───────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────┘
                          ⬇️
                  ⚠️  上下文过长触发压缩
                          ⬇️
┌─────────────────────────────────────────────────────────┐
│              调用 compact() 函数                          │
│  1️⃣  发送完整对话给 Compactor AI                         │
│  2️⃣  Compactor 分析并生成摘要                            │
│  3️⃣  用摘要替换原始消息列表                               │
└─────────────────────────────────────────────────────────┘
                          ⬇️
┌─────────────────────────────────────────────────────────┐
│  压缩后的消息列表 (activeMessages)                        │
│  ┌───────────────────────────────────────────┐          │
│  │ [摘要] 用户请求翻译多个词汇，要求正式风格。  │          │
│  │       已完成: Hello→您好, Goodbye→再见     │          │
│  └───────────────────────────────────────────┘          │
│                                                          │
│  💾 原始消息仍保存在 messages 中（完整历史）              │
└─────────────────────────────────────────────────────────┘
                          ⬇️
                    继续新对话...
```

### 3.2 代码实现

**核心类：`Context` (packages/core/src/context.ts)**

```typescript
export class Context<T extends ModelMessage = ModelMessage> {
  private messages: T[] = [];           // 📚 完整历史（永久保存）
  private activeMessages: T[] = [];     // 🔥 当前活跃消息（发送给 AI）

  // 添加新消息
  addMessages(messages: T[]) {
    this.messages.push(...messages);        // 加入完整历史
    this.activeMessages.push(...messages);  // 同时加入活跃列表
  }

  // 获取发送给 AI 的消息
  toModelMessages(): ModelMessage[] {
    return this.activeMessages;  // ⚡ 只发送活跃消息，节省成本
  }

  // 压缩上下文
  async compact() {
    // 1️⃣ 调用 AI 生成摘要
    const { text } = await generateText({
      model: models.compactor,              // 使用轻量级模型
      system: SYSTEM_COMPACT(),             // 压缩专用提示词
      prompt: [
        ...this.toModelMessages(),          // 当前所有消息
        { role: "user", content: COMPACT_INSTRUCTION() }  // 压缩指令
      ],
    });

    // 2️⃣ 解析摘要
    const { analysis, summary } = parseAnalysisSummary(text);

    // 3️⃣ 用摘要替换活跃消息
    this.activeMessages = [{
      role: "assistant",
      content: [{ type: "text", text: summary.trim() }]
    } as T];

    // ✅ messages 保持不变，完整历史仍在
    return { analysis, summary };
  }
}
```

### 3.3 压缩提示词策略

**文件：`packages/core/src/prompts/system.compact.ts`**

AI 被要求生成结构化摘要，包含 8 个部分：

```markdown
<summary>
1. 主要请求和意图：
   用户想要翻译一系列英文单词到中文，要求使用正式语气

2. 关键概念：
   - 翻译风格：正式
   - 目标语言：中文
   - 术语一致性要求

3. 错误和修复：
   - 初次翻译 "Hello" 为 "你好" 被用户要求改为更正式的 "您好"
   - 已修正翻译风格

4. 问题解决：
   已完成 3 个词汇的翻译：Hello, Goodbye, Settings

5. 所有用户消息：
   - "翻译 Hello"
   - "改成正式的"
   - "翻译 Goodbye"

6. 待办任务：
   无

7. 当前工作：
   等待用户下一个翻译请求

8. 可选下一步：
   继续处理用户的翻译需求
</summary>
```

### 3.4 压缩前后对比示例

**压缩前（发送给 AI 的完整对话）**：
```json
[
  { "role": "user", "content": "请帮我翻译 'Hello'" },
  { "role": "assistant", "content": "翻译结果：你好" },
  { "role": "user", "content": "不对，我要更正式的" },
  { "role": "assistant", "content": "已更新：您好" },
  { "role": "user", "content": "很好，现在翻译 'Goodbye'" },
  { "role": "assistant", "content": "翻译结果：再见" },
  { "role": "user", "content": "翻译 'Settings'" },
  { "role": "assistant", "content": "翻译结果：设置" },
  ... (更多消息)
]
```
**Token 数量**: ~1,200 tokens

**压缩后（发送给 AI 的摘要）**：
```json
[
  {
    "role": "assistant",
    "content": "用户要求正式风格的中文翻译。已完成翻译：Hello→您好（初次为'你好'，用户要求改正式），Goodbye→再见，Settings→设置。等待下一个翻译请求。"
  }
]
```
**Token 数量**: ~150 tokens （节省 87.5%）

---

## 第四部分：持久化记忆详解

### 4.1 记忆系统架构图

```
┌──────────────────────────────────────────────────────────┐
│                      翻译会话                              │
└──────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────┐
│  用户反馈事件                                              │
│  ┌────────────────────────────────────────┐              │
│  │ 类型: refined (用户修改了翻译)          │              │
│  │ 原文: "app"                            │              │
│  │ AI 翻译: "应用"                         │              │
│  │ 用户改为: "应用程序"                    │              │
│  └────────────────────────────────────────┘              │
└──────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────┐
│              Memory.extractMemory()                       │
│  发送给 Memory AI:                                         │
│  - 当前反馈内容                                            │
│  - 现有记忆列表                                            │
└──────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────┐
│  Memory AI 分析并返回操作                                  │
│  {                                                        │
│    "ops": [                                              │
│      {                                                   │
│        "action": "add",                                  │
│        "index": -1,                                      │
│        "text": "翻译'app'时使用'应用程序'而非'应用'",     │
│        "tags": ["terminology"]                           │
│      }                                                   │
│    ]                                                     │
│  }                                                       │
└──────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────┐
│              更新内存并持久化                              │
│  this.current.push(newMemoryItem)                        │
│  writeFile("./memory.json", ...)                         │
└──────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────┐
│  📄 memory.json (磁盘文件)                                 │
│  [                                                        │
│    {                                                     │
│      "index": 0,                                         │
│      "text": "翻译'app'时使用'应用程序'而非'应用'",        │
│      "tags": ["terminology"]                             │
│    },                                                    │
│    {                                                     │
│      "index": 1,                                         │
│      "text": "翻译风格要求正式、专业",                     │
│      "tags": ["style"]                                   │
│    }                                                     │
│  ]                                                       │
└──────────────────────────────────────────────────────────┘
                          ⬇️
                  下次启动自动加载 ♻️
```

### 4.2 记忆数据结构

**类型定义**：
```typescript
type MemoryItem = {
  index: number;        // 记忆项索引
  text: string;         // 记忆内容（≤120 字符，简洁明了）
  tags: string[];       // 分类标签
};
```

**标签分类**：
- `terminology`：术语映射（如：app → 应用程序）
- `style`：风格偏好（如：正式、口语化）
- `preference`：其他偏好（如：使用简体中文）

**示例记忆文件 (memory.json)**：
```json
[
  {
    "index": 0,
    "text": "翻译 'Settings' 统一使用 '设置'，不用 '设定'",
    "tags": ["terminology"]
  },
  {
    "index": 1,
    "text": "翻译风格要求正式，使用 '您' 而非 '你'",
    "tags": ["style"]
  },
  {
    "index": 2,
    "text": "专业术语保持英文，如 API、SDK",
    "tags": ["preference"]
  }
]
```

### 4.3 记忆提取逻辑

**文件：`packages/core/src/memory.ts`**

```typescript
export class Memory {
  current: MemoryItem[] = [];

  // 初始化：从文件加载记忆
  async init() {
    try {
      const data = await readFile("./memory.json", "utf-8");
      this.current = JSON.parse(data);
      console.log(`✅ 加载了 ${this.current.length} 条记忆`);
    } catch (error) {
      this.current = [];
      console.log("📝 初始化空记忆");
    }
  }

  // 从用户反馈中提取记忆
  async extractMemory({ req, res }) {
    // 1️⃣ 构建提示词
    const prompt = SYSTEM_MEMORY({
      req,                                      // 用户请求
      res,                                      // AI 响应
      currentMemory: JSON.stringify(this.current)  // 现有记忆
    });

    // 2️⃣ 调用 AI 分析
    const { text } = await generateText({
      model: models.memory,  // 使用轻量级模型
      prompt
    });

    // 3️⃣ 解析 JSON 操作
    const output = extractJson(text);  // { ops: [...] }

    // 4️⃣ 执行操作
    for (const op of output.ops) {
      switch (op.action) {
        case "add":
          this.current.push({
            index: this.current.length,
            text: op.text,
            tags: op.tags
          });
          break;

        case "update":
          const idx = this.current.findIndex(item => item.index === op.index);
          if (idx !== -1) {
            this.current[idx] = { index: idx, text: op.text, tags: op.tags };
          }
          break;

        case "delete":
          this.current = this.current.filter(item => item.index !== op.index);
          break;
      }
    }

    // 5️⃣ 持久化到文件
    await writeFile("./memory.json", JSON.stringify(this.current, null, 2));
  }

  // 提供记忆给 AI（在系统提示词中注入）
  provideMemory() {
    return this.current
      .map(item => `${item.text} (${item.tags.join(",")})`)
      .join("\n");
  }
}
```

### 4.4 记忆提取提示词

**文件：`packages/core/src/prompts/system.memory.ts`**

```typescript
export const SYSTEM_MEMORY = ({ req, res, currentMemory }) => `
你是一个记忆引擎，从用户反馈中提取持久性偏好。

输入反馈：
状态: ${res.status}
文件ID: ${req.file_id}
${res.status === "refined" ? `
用户调整了翻译：
原始: ${req.translate_string}
改为: ${res.translated_string}
` : ""}

当前记忆：
${currentMemory}

规则：
- 只提取持久性、可复用的偏好（术语映射、风格规则）
- 忽略临时性、一次性的内容
- 每条记忆要自包含，包含应用场景和示例
- 保持简洁（≤120 字符）
- 使用固定标签：["terminology", "style", "preference"]

输出格式（严格 JSON）：
{
  "ops": [
    {
      "action": "add" | "update" | "delete",
      "index": number,
      "text": "string",
      "tags": ["terminology" | "style" | "preference"]
    }
  ]
}
`;
```

### 4.5 记忆使用示例

**场景 1：用户修改术语翻译**

```
👤 用户请求翻译: "app" → "应用"
🤖 AI 翻译: "应用"
👤 用户修改为: "应用程序"
```

**Memory AI 分析**：
```json
{
  "ops": [
    {
      "action": "add",
      "index": -1,
      "text": "翻译 'app' 及其复合词时使用 '应用程序'，例如 'mobile app' → '移动应用程序'",
      "tags": ["terminology"]
    }
  ]
}
```

**场景 2：用户拒绝翻译并说明原因**

```
👤 用户请求翻译: "click here"
🤖 AI 翻译: "点击这里"
👤 用户拒绝: "太口语化，要专业一点"
```

**Memory AI 分析**：
```json
{
  "ops": [
    {
      "action": "add",
      "index": -1,
      "text": "使用正式、专业的翻译风格，避免口语化表达",
      "tags": ["style"]
    }
  ]
}
```

### 4.6 记忆在翻译中的应用

当用户发起新的翻译请求时：

```typescript
// Agent 生成翻译时，系统提示词中会注入记忆
const systemPrompt = `
你是一个专业翻译助手。

用户偏好记忆：
${memory.provideMemory()}
// 输出:
// 翻译 'app' 及其复合词时使用 '应用程序' (terminology)
// 使用正式、专业的翻译风格 (style)

请根据这些偏好进行翻译。
`;
```

**效果**：

```
👤 用户: 翻译 "mobile app settings"
🤖 AI:
   从记忆中读取：
   - app → 应用程序 ✅
   - 正式风格 ✅

   最终翻译: "移动应用程序设置"
```

---

## 第五部分：完整工作流程

### 5.1 系统整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         用户界面层                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ CLI 命令      │  │ UI 组件       │  │ Hook 层      │         │
│  │ /memory      │  │ Message      │  │ use-agent    │         │
│  │ /compact     │  │ CopilotReq   │  │              │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                          ⬇️  调用
┌─────────────────────────────────────────────────────────────────┐
│                         核心 Agent 层                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  AgentLoop 类                                             │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │  │
│  │  │ next()       │  │ compact()    │  │ userInput()  │  │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
         ⬇️                    ⬇️                    ⬇️
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Context 类     │  │   Memory 类      │  │   Tool 层       │
│                 │  │                 │  │                 │
│ • messages      │  │ • current[]     │  │ • translate     │
│ • activeMessages│  │ • init()        │  │ • read          │
│ • compact()     │  │ • extractMemory │  │ • ls            │
│                 │  │ • provideMemory │  │ • thinking      │
└─────────────────┘  └─────────────────┘  └─────────────────┘
         ⬇️                    ⬇️
┌─────────────────┐  ┌─────────────────┐
│  LLM 调用层      │  │  文件系统       │
│                 │  │                 │
│ • translator    │  │ memory.json     │
│ • compactor     │  │                 │
│ • memory        │  │                 │
└─────────────────┘  └─────────────────┘
         ⬇️
┌─────────────────────────────────────────┐
│        OpenRouter API                   │
│  • gemini-2.5-flash (translator)        │
│  • gemini-2.5-flash-lite (compactor)    │
│  • gemini-2.5-flash-lite (memory)       │
└─────────────────────────────────────────┘
```

### 5.2 完整对话流程（包含压缩和记忆）

```
┌──────────────────────────────────────────────────────────────┐
│  第 1 轮对话                                                   │
├──────────────────────────────────────────────────────────────┤
│  👤 用户: 翻译 "Hello World"                                  │
│  🤖 AI: 你好世界                                              │
│  💾 Context.messages: [msg1, msg2]                           │
│  💾 Context.activeMessages: [msg1, msg2]                     │
└──────────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────────┐
│  第 2 轮对话                                                   │
├──────────────────────────────────────────────────────────────┤
│  👤 用户: 改成更正式的                                         │
│  🤖 AI: 您好，世界                                            │
│  💾 Context.messages: [msg1, msg2, msg3, msg4]               │
│  💾 Context.activeMessages: [msg1, msg2, msg3, msg4]         │
│                                                              │
│  ⚡ 触发记忆提取 (用户修改了翻译)                               │
│  📝 Memory.extractMemory()                                   │
│  ✅ 新增记忆: "使用正式语气，'你'→'您'" [style]                │
│  💾 写入 memory.json                                          │
└──────────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────────┐
│  第 3-20 轮对话 (省略)                                         │
│  💾 Context.messages 持续增长...                              │
└──────────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────────┐
│  第 21 轮：用户触发压缩                                         │
├──────────────────────────────────────────────────────────────┤
│  👤 用户输入命令: /compact                                     │
│  🔄 调用 AgentLoop.compact()                                 │
│     ⬇️                                                       │
│  🔄 调用 Context.compact()                                   │
│     ⬇️                                                       │
│  🤖 Compactor AI 分析 20 轮对话                               │
│     生成摘要: "用户要求正式风格翻译，已完成10个词汇..."        │
│     ⬇️                                                       │
│  ✅ Context.activeMessages = [摘要消息]                       │
│  💾 Context.messages 保持完整（40条消息）                      │
└──────────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────────┐
│  第 22 轮对话（压缩后）                                         │
├──────────────────────────────────────────────────────────────┤
│  👤 用户: 翻译 "Goodbye"                                      │
│                                                              │
│  📤 发送给 Translator AI:                                     │
│     • 系统提示词 (包含 Memory.provideMemory())                │
│     • Context.activeMessages (仅摘要 + 新消息)                │
│     ⬇️                                                       │
│  🤖 AI 读取记忆: "使用正式语气"                                │
│     生成翻译: "再会" (正式)                                    │
│     ⬇️                                                       │
│  ✅ 响应: "再会"                                              │
│  💾 Context.messages: [msg1...msg40, msg41, msg42]           │
│  💾 Context.activeMessages: [摘要, msg41, msg42]             │
└──────────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────────┐
│  程序关闭                                                      │
│  💾 memory.json 已保存在磁盘                                  │
└──────────────────────────────────────────────────────────────┘
                          ⬇️
┌──────────────────────────────────────────────────────────────┐
│  下次启动                                                      │
│  📂 Memory.init() 从 memory.json 加载记忆                     │
│  ✅ 用户偏好自动恢复                                           │
└──────────────────────────────────────────────────────────────┘
```

---

## 第六部分：代码实现细节

### 6.1 项目文件结构

```
packages/core/src/
├── agent.ts                    # Agent 主循环
├── context.ts                  # 上下文管理 ⭐
├── memory.ts                   # 记忆管理 ⭐
├── llm.ts                      # LLM 模型配置
├── types.ts                    # 类型定义
├── prompts/
│   ├── system.compact.ts       # 压缩提示词 ⭐
│   ├── system.memory.ts        # 记忆提示词 ⭐
│   └── system.workflow.ts      # 工作流提示词
└── tools/
    ├── translate-tool.ts       # 翻译工具
    ├── read-tool.ts
    ├── ls-tool.ts
    └── thinking-tool.ts
```

### 6.2 Context 类完整实现

**文件路径**: `packages/core/src/context.ts`

```typescript
import { generateText, type ModelMessage } from "ai";
import { models, parseAnalysisSummary } from "./llm.js";
import { COMPACT_INSTRUCTION, SYSTEM_COMPACT } from "./prompts/system.compact.js";
import type { CopilotResponse } from "./types.js";

export class Context<T extends ModelMessage = ModelMessage> {
  // 📚 完整历史记录（永不删除）
  private messages: T[] = [];

  // 📊 Copilot 响应记录（用于工具调用）
  private copilotResponses: CopilotResponse[] = [];

  // 🔥 当前活跃消息（发送给 LLM，可被压缩）
  private activeMessages: T[] = [];

  constructor(messages: T[] = []) {
    this.messages = messages.slice();
    this.activeMessages = messages.slice();
  }

  // ➕ 添加新消息（同时加入两个列表）
  addMessages(messages: T[]) {
    this.messages.push(...messages);
    this.activeMessages.push(...messages);
  }

  // ➕ 添加 Copilot 响应
  addCopilotResponses(responses: CopilotResponse[]) {
    this.copilotResponses.push(...responses);
  }

  // 📖 获取完整历史
  getMessages(): T[] {
    return this.messages;
  }

  // 🔍 根据工具调用 ID 查找 Copilot 响应
  getCopilotResponses(toolCallIds: string[]): CopilotResponse[] {
    return this.copilotResponses.filter((resp) =>
      toolCallIds.includes(resp.tool.callId)
    );
  }

  // 📤 获取发送给 LLM 的消息（只返回活跃消息）
  toModelMessages(): ModelMessage[] {
    return this.activeMessages;
  }

  // 🗜️ 压缩上下文
  async compact() {
    // 1️⃣ 构建压缩请求
    const { text } = await generateText({
      model: models.compactor,              // 使用轻量级模型
      system: SYSTEM_COMPACT(),             // 压缩系统提示词
      prompt: [
        ...this.toModelMessages(),          // 当前所有活跃消息
        {
          role: "user",
          content: COMPACT_INSTRUCTION()    // 压缩指令
        },
      ],
    });

    // 2️⃣ 解析 AI 返回的分析和摘要
    const { analysis, summary } = parseAnalysisSummary(text);

    // 3️⃣ 用摘要替换活跃消息列表
    this.activeMessages = [
      {
        role: "assistant",
        content: [
          {
            type: "text",
            text: summary.trim(),
          },
        ],
      } as T,
    ];

    // 4️⃣ 返回分析和摘要（用于显示给用户）
    return {
      analysis,
      summary,
    };
  }
}
```

**关键设计点**：
1. ✅ **双列表设计**：`messages` 保留完整历史，`activeMessages` 可被压缩
2. ✅ **节省成本**：只发送 `activeMessages` 给 LLM
3. ✅ **可追溯性**：完整历史永久保存在 `messages` 中

### 6.3 Memory 类完整实现

**文件路径**: `packages/core/src/memory.ts`

```typescript
import { readFile, writeFile } from "node:fs/promises";
import { generateText } from "ai";
import { extractJson, models } from "./llm.js";
import { SYSTEM_MEMORY } from "./prompts/system.memory.js";
import type { CopilotRequest, CopilotResponse } from "./types.js";

const persistentFile = "./memory.json";

type MemoryItem = {
  index: number;
  text: string;
  tags: string[];
};

export class Memory {
  current: MemoryItem[] = [];

  // 🚀 初始化：从文件加载记忆
  async init() {
    try {
      const data = await readFile(persistentFile, "utf-8");
      this.current = JSON.parse(data);
    } catch (error) {
      // 文件不存在或解析失败，初始化为空数组
      this.current = [];
    }
  }

  // 🧠 从用户反馈中提取记忆
  async extractMemory({
    req,
    res,
  }: {
    req: CopilotRequest;
    res: CopilotResponse;
  }) {
    // 1️⃣ 调用 Memory AI 分析
    const { text } = await generateText({
      model: models.memory,
      prompt: SYSTEM_MEMORY({
        req,
        res,
        currentMemory: JSON.stringify(this.current),
      }),
    });

    try {
      // 2️⃣ 解析 JSON 操作指令
      const output: {
        ops: Array<MemoryItem & { action: "add" | "update" | "delete" }>;
      } = extractJson(text);

      // 3️⃣ 执行操作
      for (const op of output.ops) {
        switch (op.action) {
          case "add":
            this.current.push({
              index: this.current.length,
              text: op.text,
              tags: op.tags,
            });
            break;

          case "delete":
            this.current = this.current.filter(
              (item) => item.index !== op.index
            );
            break;

          case "update": {
            const index = this.current.findIndex(
              (item) => item.index === op.index
            );
            if (index !== -1) {
              this.current[index] = {
                index,
                text: op.text,
                tags: op.tags,
              };
            }
            break;
          }

          default:
        }
      }

      // 4️⃣ 持久化到文件
      await writeFile(persistentFile, JSON.stringify(this.current, null, 2));
    } catch (error) {
      console.error("Failed to parse memory:", error);
    }
  }

  // 📤 提供记忆给 AI（格式化为文本）
  provideMemory() {
    return this.current
      .map((item) => `${item.text} (${item.tags.join(",")})`)
      .join("\n");
  }
}
```

**关键设计点**：
1. ✅ **文件持久化**：记忆保存在 `memory.json` 文件中
2. ✅ **AI 驱动提取**：使用 LLM 智能分析用户反馈
3. ✅ **增量更新**：支持 add/update/delete 操作
4. ✅ **标签分类**：便于管理和检索

### 6.4 AgentLoop 集成

**文件路径**: `packages/core/src/agent.ts`

```typescript
export class AgentLoop {
  private options: AgentLoopOptions;
  private context: Context;        // 上下文管理器
  private toolDefs: ToolSet;
  private toolExecutors: Record<string, ToolExecutor>;

  constructor(options: AgentLoopOptions = {}, messages: ModelMessage[] = []) {
    this.options = options;
    this.context = new Context(messages);  // 初始化 Context
    // ... 初始化工具
  }

  // 🔄 主循环
  public async next(): Promise<{
    actor: NextActor;
    unprocessedToolCalls: ToolCallPart[];
    copilotRequests: CopilotRequest[];
    messages: ModelMessage[];
    finishReason?: FinishReason;
  }> {
    const { messages, actor, finishReason, copilotRequests } =
      await this._next();
    this.context.addMessages(messages);  // 添加到上下文
    // ...
  }

  // 🗜️ 暴露压缩接口
  public async compact() {
    return await this.context.compact();
  }

  private async _next() {
    // ...

    // 🧠 在生成时注入记忆
    const { response, toolCalls, finishReason } = await generateText({
      system: SYSTEM_WORKFLOW({
        currentMemory: this.options.memory?.provideMemory() || "",  // ⭐ 注入记忆
      }),
      model: models.translator,
      messages: this.context.toModelMessages(),  // ⭐ 使用活跃消息
      tools: this.toolDefs,
      // ...
    });

    // ...
  }
}
```

### 6.5 LLM 模型配置

**文件路径**: `packages/core/src/llm.ts`

```typescript
import { createOpenAICompatible } from "@ai-sdk/openai-compatible";
import { getEnvVariable } from "./env.js";

const openrouter = createOpenAICompatible({
  name: "openrouter",
  apiKey: getEnvVariable("OPENROUTER_API_KEY"),
  baseURL: `https://openrouter.ai/api/v1`,
});

export const models = {
  translator: openrouter("google/gemini-2.5-flash"),        // 主翻译任务
  memory: openrouter("google/gemini-2.5-flash-lite"),       // 记忆提取（轻量）
  compactor: openrouter("google/gemini-2.5-flash-lite"),    // 上下文压缩（轻量）
};
```

**设计思路**：
- 🔥 **主任务**使用强大模型（gemini-2.5-flash）
- ⚡ **辅助任务**使用轻量模型（flash-lite），降低成本

---

## 第七部分：实际使用案例

### 7.1 案例 1：长对话翻译项目

**场景**：用户需要翻译一个包含 100 个字符串的项目

**没有压缩和记忆的问题**：

```
第 1 次翻译:
👤 "翻译 'Home'"
🤖 "主页"
✅ 费用: $0.001

第 50 次翻译:
👤 "翻译 'Home Page'"
🤖 发送 100+ 条历史消息
   翻译为 "首页" ❌ (不一致！)
💸 费用: $0.05

第 100 次翻译:
👤 "翻译 'Back to Home'"
🤖 发送 200+ 条历史消息
   翻译为 "返回主页"
💸 费用: $0.10

总计: $3.50 (假设)
问题: 术语不一致，成本高昂
```

**使用压缩和记忆后**：

```
第 1 次翻译:
👤 "翻译 'Home' 为 '主页'"
🤖 "主页"
📝 记忆: "Home → 主页" [terminology]
✅ 费用: $0.001

第 20 次: 触发压缩
🗜️ 压缩上下文: 40 条消息 → 1 条摘要
✅ 费用: $0.002

第 50 次翻译:
👤 "翻译 'Home Page'"
🤖 读取记忆: "Home → 主页"
   发送: 摘要 + 最近 10 条消息
   翻译为 "主页" ✅ (一致！)
✅ 费用: $0.003

第 100 次翻译:
👤 "翻译 'Back to Home'"
🤖 读取记忆: "Home → 主页"
   翻译为 "返回主页" ✅
✅ 费用: $0.003

总计: $0.50 (节省 85%)
优势: 术语一致，成本低廉
```

### 7.2 案例 2：跨会话记忆

**第一天**：

```
👤 用户: 翻译 "Settings"
🤖 AI: "设置"
👤 用户: 不对，在我们的项目中统一用 "设定"
🤖 AI: 好的，已更新为 "设定"
📝 Memory 记录: "Settings → 设定" [terminology]
💾 保存到 memory.json
```

**第二天（重启程序）**：

```
🚀 程序启动
📂 Memory.init() 加载 memory.json
✅ 恢复记忆: "Settings → 设定"

👤 用户: 翻译 "User Settings"
🤖 AI: (读取记忆)
   "用户设定" ✅ (自动应用了偏好！)
```

### 7.3 案例 3：风格一致性

**对话过程**：

```
第 1 轮:
👤 "翻译 'Hello'"
🤖 "你好"
👤 "太随意了，要正式一点"
🤖 "您好"
📝 记忆: "使用正式语气，'你'→'您'" [style]

第 10 轮:
👤 "翻译 'How are you?'"
🤖 (读取记忆: 正式语气)
   "您好吗？" ✅

第 30 轮 (压缩后):
👤 "翻译 'Can you help me?'"
🤖 (从摘要 + 记忆中读取风格)
   "您能帮助我吗？" ✅
```

### 7.4 命令行使用示例

**查看当前记忆**：

```bash
$ /memory

┌─────────────────────────────────────────────┐
│ 翻译 'app' 使用 '应用程序' (terminology)      │
│ 使用正式语气 (style)                         │
│ 专业术语保持英文 (preference)                 │
└─────────────────────────────────────────────┘
```

**触发上下文压缩**：

```bash
$ /compact

⏳ Compacting...

┌─────────────────────────────────────────────┐
│ 分析:                                        │
│ 用户请求翻译了 15 个词汇，要求正式风格...     │
│                                              │
│ 摘要:                                        │
│ 用户要求正式风格翻译。已完成词汇：            │
│ - Home → 主页                                │
│ - Settings → 设定                            │
│ - ...                                        │
└─────────────────────────────────────────────┘
```

---

## 附录：关键概念速查表

### A. 核心类对比

| 类名 | 职责 | 关键方法 | 持久化 |
|------|------|----------|--------|
| `Context` | 管理对话上下文 | `addMessages()`, `compact()`, `toModelMessages()` | ❌ 内存中 |
| `Memory` | 管理用户偏好 | `init()`, `extractMemory()`, `provideMemory()` | ✅ memory.json |
| `AgentLoop` | 协调整体流程 | `next()`, `compact()`, `userInput()` | ❌ 内存中 |

### B. 数据流对比

**Context 数据流**：
```
用户消息 → addMessages() → messages[] (完整)
                        → activeMessages[] (可压缩)
                        → toModelMessages() → LLM
```

**Memory 数据流**：
```
用户反馈 → extractMemory() → Memory AI 分析
                          → current[] (内存)
                          → memory.json (磁盘)
启动时 → init() → 加载 memory.json → current[]
使用时 → provideMemory() → 格式化文本 → 系统提示词
```

### C. 成本优化对比

| 对话轮次 | 无压缩成本 | 有压缩成本 | 节省 |
|---------|-----------|-----------|------|
| 10      | $0.05     | $0.05     | 0%   |
| 50      | $1.25     | $0.15     | 88%  |
| 100     | $5.00     | $0.25     | 95%  |
| 500     | $125.00   | $1.00     | 99%  |

### D. 提示词策略对比

| 用途 | 模型 | 输入 | 输出 | 目标 |
|------|------|------|------|------|
| 翻译 | gemini-2.5-flash | 原文 + 记忆 + 上下文 | 译文 | 高质量翻译 |
| 压缩 | gemini-2.5-flash-lite | 完整对话历史 | 结构化摘要 | 降低 token 数 |
| 记忆 | gemini-2.5-flash-lite | 用户反馈 + 现有记忆 | JSON 操作 | 提取偏好 |

---

## 总结

### 上下文压缩的核心价值：
1. ✅ **降低成本**：节省 85-95% 的 API 费用
2. ✅ **提升速度**：减少输入 token，加快响应
3. ✅ **保持可用性**：摘要保留关键信息，不影响对话质量
4. ✅ **可追溯性**：完整历史仍保存，可随时回溯

### 持久化记忆的核心价值：
1. ✅ **跨会话一致性**：偏好在重启后仍然生效
2. ✅ **术语统一**：自动应用用户定义的翻译规则
3. ✅ **风格延续**：长期保持用户要求的风格
4. ✅ **智能提取**：AI 自动识别哪些是值得记住的偏好

### 两者结合的威力：
- 🎯 **短期**：上下文压缩优化当前会话
- 🎯 **长期**：持久化记忆优化跨会话体验
- 🎯 **成本**：显著降低大规模翻译项目的成本
- 🎯 **质量**：保证翻译的一致性和专业性

---

**下一步学习建议**：
1. 阅读源码：`packages/core/src/context.ts` 和 `packages/core/src/memory.ts`
2. 实践：在项目中实际使用 `/memory` 和 `/compact` 命令
3. 定制：修改提示词 `system.compact.ts` 和 `system.memory.ts` 来适应你的需求
4. 扩展：尝试添加新的记忆标签类型或压缩策略

希望这份文档能帮助你深入理解上下文压缩和持久化记忆的设计思想！🚀
