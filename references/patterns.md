# Anthropic 七种 Agent 架构模式详解

> 来源：Anthropic「Building Effective Agents」(2024.12)
> 用途：当用户需要了解具体模式的定义、适用场景、实现要点时，加载此文件。

---

## 0. 基石：增强型 LLM (Augmented LLM)

所有 Agentic 系统的基本构建单元——一个配备了检索、工具和记忆增强能力的 LLM。

**关键实践：**
- 为你的具体用例定制增强能力
- 确保工具接口清晰、文档齐全（ACI 设计）
- 可通过 MCP (Model Context Protocol) 集成第三方工具生态

**设计原则：** 每个 LLM 调用都应默认具备这些增强能力。

---

## 1. 串行工作流 (Prompt Chaining)

### 定义
将任务分解为一系列固定步骤，每个 LLM 调用处理前一个的输出。可在中间步骤添加程序化检查（gate）确保流程正确。

```
[输入] → LLM₁ → gate → LLM₂ → gate → LLM₃ → [输出]
```

### 何时使用
- 任务可以**清晰地分解为固定子任务**
- 愿意用延迟换取更高准确率（每个 LLM 调用更简单 = 更准确）

### 典型案例
- 生成营销文案 → 翻译为目标语言
- 写文档大纲 → 检查大纲合规性 → 基于大纲生成文档
- 数据提取 → 数据验证 → 数据转换

### 何时不用
- 步骤之间高度独立，无需串行依赖（考虑并行化）
- 需要动态决定下一步做什么（考虑编排-执行或自主 Agent）

### 成本/延迟特征
- **Token 倍率：** 1.5-2x（每步独立调用）
- **延迟：** 线性累加（步骤数 × 单次延迟）
- **开发复杂度：** 低

### 代码结构特征
```python
# 典型实现：顺序调用链
result_1 = llm.call(prompt_1, input_data)
if not validate(result_1):  # gate
    raise Error("Step 1 validation failed")
result_2 = llm.call(prompt_2, result_1)
final = llm.call(prompt_3, result_2)
```

---

## 2. 路由工作流 (Routing)

### 定义
对输入进行分类，将其导向专门的后续处理流程。实现关注点分离，让每个分支拥有针对性更强的 prompt。

```
            ┌→ [专属流程 A]
[输入] → 分类 ├→ [专属流程 B]
            └→ [专属流程 C]
```

### 何时使用
- 复杂任务存在**明确的类别区分**
- 为一类输入优化 prompt 会损害其他类别的表现
- 分类可以被准确完成（LLM 或传统分类模型）

### 典型案例
- 客服查询分流：一般问题 / 退款请求 / 技术支持 → 不同流程和工具
- 模型能力分级：简单常见问题 → 小模型（如 Haiku），复杂罕见问题 → 大模型（如 Sonnet）
- 多语言内容处理：按语言路由到专属处理管道

### 何时不用
- 类别边界模糊，分类准确率低
- 各类别的处理逻辑差异不大（过度路由是浪费）

### 成本/延迟特征
- **Token 倍率：** 1.5-2x（分类 + 一条分支）
- **延迟：** 分类延迟 + 分支延迟
- **开发复杂度：** 中（需维护多个分支的 prompt）

### 代码结构特征
```python
# 典型实现：分类 + 分发
category = llm.classify(input_data)
match category:
    case "refund":
        result = handle_refund(input_data)
    case "technical":
        result = handle_technical(input_data)
    case "general":
        result = handle_general(input_data)
```

---

## 3. 并行工作流 (Parallelization)

### 定义
多个 LLM 同时工作，输出通过程序化方式聚合。有两种变体：

- **分段 (Sectioning)：** 将任务拆分为独立子任务并行执行
- **投票 (Voting)：** 对同一任务运行多次，获取多样化输出

```
        ┌→ LLM_A ─┐
[输入] ─├→ LLM_B ─├→ [聚合] → [输出]
        └→ LLM_C ─┘
```

### 何时使用
- **提速：** 子任务独立，可拆分同时执行
- **提质：** 需要多视角/多次尝试获得更高置信度
- 复杂任务有多个考量维度，分开处理效果更好

### 典型案例
- **分段：**
  - 安全护栏：一个实例处理用户请求，另一个筛查不当内容（比单 LLM 同时处理两者效果更好）
  - 自动化评估：每个 LLM 调用评估模型的不同方面
  - 多数据源同时查询和分析
- **投票：**
  - 代码安全审查：多个不同 prompt 审查同一代码
  - 内容合规判断：多角度评估，设置投票阈值平衡误判率

### 何时不用
- 子任务之间有强依赖关系
- 成本敏感场景（并行 = 多倍调用）

### 成本/延迟特征
- **Token 倍率：** 3-5x（并行分支数）
- **延迟：** 取决于最慢的分支（可显著低于串行）
- **开发复杂度：** 中（需设计聚合逻辑）

### 代码结构特征
```python
# 分段模式
import asyncio

async def parallel_process(input_data):
    tasks = [
        llm.call_async(prompt_security, input_data),
        llm.call_async(prompt_analysis, input_data),
        llm.call_async(prompt_summary, input_data),
    ]
    results = await asyncio.gather(*tasks)
    return aggregate(results)

# 投票模式
votes = [llm.call(prompt_variant_i, input_data) for i in range(3)]
final = majority_vote(votes)
```

---

## 4. 编排-执行 (Orchestrator-Workers)

### 定义
一个中央 LLM（编排者）动态拆解任务，委派给工作者 LLM 执行，最后综合结果。

```
[输入] → 编排者 LLM ─┬→ Worker₁ ─┐
                     ├→ Worker₂ ─├→ 编排者 LLM → [输出]
                     └→ Worker₃ ─┘
```

### 何时使用
- **无法预测所需子任务**（与并行化的关键区别）
- 子任务的数量和性质取决于具体输入
- 需要一个中心来动态决策和综合

### 典型案例
- 编程产品：每次修改涉及多个文件，具体改哪些文件取决于任务
- 搜索任务：从多个来源收集和分析信息，来源不固定
- 复杂项目分解：将大目标拆解为可执行的小任务

### 何时不用
- 子任务可以提前预定义（用并行化更简单）
- 任务简单到不需要动态分解

### 成本/延迟特征
- **Token 倍率：** 3-8x（编排 + 动态数量的 Workers）
- **延迟：** 编排延迟 + Workers 并行延迟 + 综合延迟
- **开发复杂度：** 中-高

### 代码结构特征
```python
# 典型实现
subtasks = orchestrator_llm.plan(task_description)
results = []
for subtask in subtasks:
    result = worker_llm.execute(subtask)
    results.append(result)
final = orchestrator_llm.synthesize(results)
```

---

## 5. 评估-优化 (Evaluator-Optimizer)

### 定义
一个 LLM 生成响应，另一个 LLM 提供评估和反馈，形成迭代循环。

```
[输入] → 生成 LLM ⇄ 评估 LLM → [当满足标准时输出]
```

### 何时使用
两个判断标准：
1. 人工反馈能**明显改善** LLM 的输出质量
2. LLM **有能力提供**类似人工的评估反馈

### 典型案例
- 文学翻译：译者 LLM 可能遗漏细微差别，评估 LLM 提供修改建议
- 复杂搜索：多轮搜索和分析，评估者判断是否需要继续搜索
- 代码生成：生成代码 → 运行测试 → 根据测试结果反馈优化

### 何时不用
- 没有明确的评估标准（评估 LLM 无从判断好坏）
- 迭代改进的边际收益很小
- 延迟不可接受（每轮迭代都是额外成本）

### 成本/延迟特征
- **Token 倍率：** 2-5x（取决于迭代次数）
- **延迟：** 迭代次数 × (生成延迟 + 评估延迟)
- **开发复杂度：** 中（需设计评估标准和终止条件）

### 代码结构特征
```python
# 典型实现
response = generator_llm.generate(input_data)
for _ in range(max_iterations):
    evaluation = evaluator_llm.evaluate(response, criteria)
    if evaluation.meets_criteria:
        break
    response = generator_llm.refine(response, evaluation.feedback)
```

---

## 6. 自主 Agent (Agents)

### 定义
LLM 基于环境反馈在循环中动态决定自己的流程和工具使用，自主完成任务。

```
[人类指令] → Agent ⇄ [环境/工具] → [检查点/完成]
                ↕
           [人类反馈]
```

### 何时使用
- **开放式问题**：无法预测所需步骤数
- 无法硬编码固定路径
- 需要对 LLM 的决策能力有一定信任度
- 在受信任的环境中扩展任务

### 典型案例
- 编码 Agent：解决 SWE-bench 任务，涉及基于任务描述编辑多个文件
- 计算机使用 Agent：使用计算机完成任务
- 研究 Agent：自主搜索、阅读、分析、综合

### 何时不用
- 可以用工作流解决（更可预测、更低成本）
- 错误容忍度低且缺乏有效的护栏
- 成本极度敏感

### 关键设计要素
1. **环境反馈（Ground Truth）：** 每步都从环境获取真实反馈（工具调用结果、代码执行结果）
2. **人类检查点：** 在关键节点暂停等待人类确认
3. **停止条件：** 设置最大迭代次数等防护机制
4. **工具设计（ACI）：** 投入与 HCI 同等的精力设计工具接口

### 成本/延迟特征
- **Token 倍率：** 5-15x（不可预测的迭代次数）
- **延迟：** 高度不确定（从秒级到分钟级）
- **开发复杂度：** 高（工具设计、护栏、测试）

### 代码结构特征
```python
# 典型实现
agent = Agent(tools=[...], max_iterations=50)
result = agent.run(task_description)

# Agent 内部循环
while not done and iterations < max_iterations:
    action = llm.decide(observation, history)
    observation = environment.execute(action)
    if needs_human_review(observation):
        observation = get_human_feedback()
    done = check_completion(observation)
```

---

## 模式组合指南

> 这些构建块不是规定性的。它们是常见模式，开发者可以根据不同用例塑造和组合。
> —— Anthropic

### 组合原则

1. **可以自由组合** — 实际生产系统往往是多种模式的混合体
2. **复杂度需要证明** — 只在它明显改善结果时才增加复杂度
3. **度量和迭代** — 对所有实现进行性能度量并持续迭代

### 常见组合模式

| 组合 | 场景 | 示例 |
|------|------|------|
| 路由 + 串行 | 分类后每个分支是一条流水线 | 客服：分类 → 对应类别的多步处理 |
| 串行 + 评估-优化 | 流水线某个步骤需要迭代优化 | 文档生成 → 质量评估循环 → 格式化 |
| 编排 + 并行 | 编排者拆解后 Workers 并行执行 | 代码 Agent 同时修改多个文件 |
| 路由 + 并行 | 分类后多个分支同时运行 | 多语言内容同时生成 |
| 串行 + 并行 | 流水线中某步并行执行 | 数据验证 → 多维度并行分析 → 汇总 |

### 真实系统案例：AI-PPT 生成

一个典型的混合架构：
- **Chat Graph：** 串行工作流 + 路由
  - Coordinator → BackgroundInvestigator → Planner → HumanFeedback（串行）
  - Coordinator 根据输入类型路由到不同处理路径
- **HumanFeedback 循环：** 评估-优化模式
  - 用户反馈 → regenerate → 重新规划
- **Generate Graph：** 并行化（Sectioning）
  - 逐页内容生成 + 异步图片生成并行

---

## 工具设计最佳实践 (ACI)

> 我们在 SWE-bench 上花在优化工具上的时间实际上比优化整体 prompt 更多。
> —— Anthropic

### 核心原则

1. **像设计 HCI 一样设计 ACI** — 投入同等精力
2. **换位思考** — 站在模型角度，工具描述和参数是否足够清晰？
3. **包含示例** — 好的工具定义应包含使用示例、边界情况、输入格式要求
4. **防错设计 (Poka-yoke)** — 修改参数设计使犯错更难（如用绝对路径替代相对路径）
5. **测试迭代** — 运行大量示例输入，观察模型犯什么错，然后迭代改进

### 格式选择原则

- 给模型足够 token 来"思考"，别还没写就把自己逼入死角
- 格式应接近模型在互联网文本中自然见到的形式
- 避免格式化开销（如精确计数行号、JSON 转义代码）
