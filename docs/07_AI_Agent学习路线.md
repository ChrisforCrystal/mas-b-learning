# AI Agent 学习路线（交作业版）

## 1. 为什么必须单独学 AI Agent

AI Agent 现在很火，不是因为它只是“能调几个 tool”，而是因为它正在把传统 AI 应用升级成：

- 会规划
- 会调用工具
- 会分步执行
- 会读取上下文
- 会做一定程度的反思与纠错
- 会和外部系统协作

所以 AI Agent 值得单独学。

一句话理解：

> **RAG 更像“会查资料”，Agent 更像“会做任务”。**

你如果未来想做 AI 平台、AI 网关、AI 工作流、AI 开发平台、企业 AI 自动化，这条线必须补上。

---

## 2. AI Agent 最终目标

最终你不是“知道 Agent 是什么”，而是要做到：

- 能讲清楚 Agent 的基本结构
- 能搭一个最小 Agent demo
- 能让 Agent 调用工具完成任务
- 能理解 workflow 和真正 agentic 的差异
- 能理解 memory、planning、tool use、reflection 的基本作用
- 能从平台视角看 Agent runtime、治理、安全和评测
- 能把 Agent 教给别人

---

## 3. AI Agent 的核心心智模型

学 Agent 不要一上来就被概念绕晕，先记这个最小模型：

### 3.1 最小结构

一个 Agent 通常包含：

- 用户目标
- 大模型
- Prompt / 指令
- 上下文
- 工具集
- 记忆
- 规划 / 执行循环
- 输出结果

### 3.2 最简单理解

你可以把 Agent 理解成：

- **大模型 = 大脑**
- **Tool = 手脚**
- **Memory = 记忆**
- **Planner = 任务拆解能力**
- **Runtime = 让这套流程真正跑起来的操作系统**

### 3.3 你必须分清楚的几组概念

#### 1）Prompt App vs Agent

- Prompt App：一次提问，一次回答
- Agent：围绕目标连续执行，可能多步调用工具

#### 2）Workflow vs Agent

- Workflow：流程基本提前写死
- Agent：可以根据上下文动态决定下一步

#### 3）RAG vs Agent

- RAG：重点在检索外部知识
- Agent：重点在完成任务
- 很多真实系统里，RAG 是 Agent 的一个子能力

#### 4）Single Agent vs Multi-Agent

- Single Agent：一个 Agent 负责全部流程
- Multi-Agent：多个 Agent 分工协作

---

## 4. 学习阶段（建议 8~12 周）

- 第 1 阶段：Agent 基础概念与最小 demo
- 第 2 阶段：Tool Calling 与函数调用
- 第 3 阶段：Memory、Planning、Reflection
- 第 4 阶段：Agent Workflow 与 Runtime
- 第 5 阶段：Multi-Agent、治理、评测与平台化

---

## 5. 第 1 阶段：Agent 基础概念与最小 demo（建议 2 周）

### 学习目标

先不要搞复杂框架，先知道 Agent 到底是什么。

### 必学内容

- Agent 的定义
- Agent 和普通 Chat 的区别
- Agent 的最小运行闭环
- system prompt / instruction 的作用
- input / context / output 的关系

### 本阶段作业

#### 作业 1：画出 Agent 最小结构图

要求：

- 用你自己的话解释每一层
- 不能只贴网上图

#### 作业 2：做一个最小 Agent demo

功能要求：

- 输入一个目标
- 模型根据目标输出执行建议
- 至少体现出“不是普通问答，而是围绕任务目标组织回答”

### 提交物

- Agent 结构图
- 最小 demo 代码
- 一份说明：
  - Agent 是什么
  - 和 ChatBot 有什么区别
  - 和工作流有何不同

### 验收标准

你能清楚回答：

- 什么才算 Agent
- 为什么很多“套壳聊天”不算真正 Agent
- Agent 为什么对企业自动化有价值

### AI 辅助方式

- 让 AI 用通俗方式讲 Agent
- 让 AI 反过来追问你
- 让 AI 判断你的 demo 更像 chat app 还是 agent

---

## 6. 第 2 阶段：Tool Calling 与函数调用（建议 2 周）

### 学习目标

真正进入 Agent 核心：让模型不只是会说，还会调用工具。

### 必学内容

- Tool calling 基本原理
- function calling 基本原理
- 参数抽取
- tool schema 设计
- tool 返回结果如何进入下一轮上下文
- 工具失败时怎么处理

### 本阶段作业

#### 作业 1：做一个带 2~3 个工具的 Agent

工具示例：

- 天气查询
- 文本总结
- 简单数据库查询
- 文件检索

#### 作业 2：写一份 tool 设计说明

内容要求：

- tool 名称
- 输入参数
- 返回格式
- 错误处理
- 安全边界

### 提交物

- 代码
- tool schema 设计文档
- 一份调用链路说明

### 验收标准

你能回答：

- 为什么 tool schema 要明确
- 为什么 tool 返回结果不能乱设计
- tool 调用失败后如何恢复
- tool 多了以后怎么治理

### AI 辅助方式

- 让 AI 帮你 review schema
- 让 AI 模拟错误入参
- 让 AI 帮你分析调用链是否清楚

---

## 7. 第 3 阶段：Memory、Planning、Reflection（建议 2~3 周）

### 学习目标

理解 Agent 为什么不像普通 API 调用，它是会“持续围绕目标推进”的。

### 必学内容

- short-term memory
- long-term memory
- planning 基础
- task decomposition
- reflection / self-check 基础
- context window 约束
- memory 污染与错误累积

### 本阶段作业

#### 作业 1：给 Agent 增加 memory

要求：

- 记住用户偏好或上文状态
- 在下一轮调用里使用这些信息

#### 作业 2：给 Agent 增加 planning 输出

要求：

- 先输出任务分解
- 再逐步执行
- 最后汇总结果

#### 作业 3：设计一个 reflection 场景

要求：

- 执行后让 Agent 做一次结果检查
- 说明发现了什么问题

### 提交物

- 代码
- planning 样例
- memory 设计说明
- reflection 设计说明

### 验收标准

你能讲清楚：

- memory 为什么重要
- planning 在什么任务里最有价值
- reflection 为什么不一定总有收益
- Agent 为什么容易上下文漂移

### AI 辅助方式

- 让 AI 帮你分析 memory 设计是否太乱
- 让 AI 帮你设计计划输出模板
- 让 AI 模拟失败任务，测试 reflection 是否有帮助

---

## 8. 第 4 阶段：Agent Workflow 与 Runtime（建议 2~3 周）

### 学习目标

把 Agent 从 demo 提升到“像系统一样运行”。

### 必学内容

- Agent runtime 是什么
- 状态管理
- 任务编排
- 重试机制
- 超时控制
- 并发执行基础
- 事件记录
- 可观测性
- 人工介入点（human in the loop）

### 本阶段作业

#### 作业 1：做一个可多步执行的 Agent workflow

要求：

- 至少 3 个步骤
- 每步有输入和输出
- 有失败处理

#### 作业 2：补 runtime 观测能力

要求：

- 能看到每一步做了什么
- 能看到 tool 调用了什么
- 能看到失败在哪一步

### 提交物

- workflow 图
- 运行日志
- runtime 说明文档

### 验收标准

你能回答：

- 为什么 Agent 必须有 runtime 视角
- 为什么可观测性在 Agent 系统里更重要
- human in the loop 什么时候必须加

### AI 辅助方式

- 让 AI 帮你 review workflow 设计
- 让 AI 帮你补观察字段
- 让 AI 扮演用户，制造异常场景

---

## 9. 第 5 阶段：Multi-Agent、治理、评测与平台化（建议 2~3 周）

### 学习目标

站到平台和架构层看 Agent，而不只是玩 demo。

### 必学内容

- Multi-Agent 协作模型
- supervisor / router / worker 思路
- Agent 权限边界
- tool 安全治理
- prompt / memory 安全风险
- eval 基础
- success rate / latency / cost / tool success rate
- 平台化能力：配置、日志、回放、审计

### 本阶段作业

#### 作业 1：做一个双 Agent 或多 Agent demo

例如：

- Planner Agent 负责拆任务
- Worker Agent 负责执行
- Reviewer Agent 负责复核

#### 作业 2：输出一份 Agent 治理方案文档

至少包括：

- 身份与权限
- tool 白名单
- 审计日志
- 超时与重试
- 人工接管

#### 作业 3：输出一份 Agent Eval 方案

至少包括：

- 成功率
- 平均耗时
- 工具调用成功率
- 幻觉/误操作风险
- 成本

### 提交物

- 多 Agent demo 代码
- Agent 治理方案文档
- Eval 方案文档
- 一份平台化思考总结

### 验收标准

你能回答：

- 为什么多 Agent 不一定比单 Agent 更好
- 什么情况下应该用 router / planner / reviewer
- Agent 平台为什么必须做审计和回放
- Agent 系统和普通 AI Chat 系统最大的架构差异是什么

### AI 辅助方式

- 让 AI 帮你模拟多 Agent 分工
- 让 AI 帮你 review 治理方案
- 让 AI 帮你设计 eval case
- 让 AI 扮演架构评审官追问你

---

## 10. AI Agent 方向交作业模板

### 作业标题

例如：AI Agent 第 2 阶段作业 1：带 3 个工具的任务执行 Agent

### 本次目标

- 本次我要掌握什么
- 本次 demo 做到了什么

### 系统结构

- 模型部分
- tool 部分
- memory 部分
- workflow 部分

### 执行链路

- 用户输入了什么
- Agent 如何决策
- 调用了哪些工具
- 最终怎么输出

### 遇到的问题

- tool 调用失败
- 参数抽取错误
- 上下文污染
- 结果不稳定

### 我的理解

- 为什么这是 Agent，不只是聊天
- 为什么这个架构适合这个场景
- 如果要上生产，还缺什么

### AI 帮了什么

- 解释概念
- 设计 demo
- review workflow
- 模拟评审和追问

### 下一步

- 我准备怎么继续优化

---

## 11. 推荐资料与参考方向

### 官方 / 高质量资料

- LangGraph：<https://langchain-ai.github.io/langgraph/>
- OpenAI Agents / Responses 相关官方文档：<https://platform.openai.com/docs>
- Anthropic docs（tool use / agent patterns 可参考）：<https://docs.anthropic.com/>
- Microsoft AutoGen：<https://microsoft.github.io/autogen/>
- CrewAI：<https://docs.crewai.com/>
- OpenTelemetry：<https://opentelemetry.io/docs/>

### 学习顺序建议

1. 先理解 Agent 最小模型
2. 再做 tool calling
3. 再做 memory / planning
4. 再做 workflow/runtime
5. 最后再看 multi-agent、治理、eval、平台化

不要反过来，一上来就堆框架。

---

## 12. 一句话要求

> **AI Agent 这条线，重点不是“赶热点做个 demo”，而是理解任务执行、工具调用、运行时、治理、安全、评测与平台化。**
