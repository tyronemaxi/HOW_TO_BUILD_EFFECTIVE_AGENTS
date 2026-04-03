# 演进路径指南 (Evolution Playbook)

> 用途：当用户需要规划从简单架构到复杂架构的渐进式升级时，加载此文件。

---

## 核心理念

> 好架构都是被逼出来的。每一步升级都应该由真实业务场景驱动，而不是技术追求。
>
> Start with simple prompts, optimize them with comprehensive evaluation, and add multi-step agentic systems only when simpler solutions fall short. —— Anthropic

---

## 五阶段演进路线

```
Phase 1: 单体 Agent（验证价值）
    ↓ 信号：请求类别超过 3 种，准确率开始下降
Phase 2: 路由分流（按类别分发）
    ↓ 信号：单个类别内需要深度专业能力
Phase 3: 专属 Agent + 共享上下文
    ↓ 信号：多个领域需要同时协调运作
Phase 4: 多智能体协作
    ↓ 信号：质量需要额外保障
Phase 5: 评估 Agent + 质量保证
```

**注意：** 不是每个系统都需要走到 Phase 5。大多数系统在 Phase 1-2 就能满足业务需求。

---

## Phase 1: 单体 Agent

### 定义
一个 LLM + 检索 + 工具，处理所有类型的请求。

### 架构
```mermaid
graph LR
    User[用户] --> Agent[单体 Agent]
    Agent --> Tools[工具集]
    Agent --> RAG[知识检索]
    Agent --> User
```

### 适合的场景
- 产品 MVP / POC 阶段
- 请求类别不超过 3 种
- 每种类别的处理逻辑相似
- 团队规模 1-2 人

### 设计要点
- **预留扩展接口：** 即便是单体，也要模块化设计
  - 工具注册机制（而非硬编码）
  - 知识源可插拔
  - Prompt 模板外部化（非内联字符串）
- **建立度量基线：** 准确率、延迟、用户满意度
- **日志和可观测性：** 为后续分析瓶颈做准备

### 退出信号（该演进了）
- [ ] 请求类别超过 3 种，且类别间的 prompt 冲突导致准确率下降
- [ ] 为一个类别优化 prompt 后，其他类别的表现变差
- [ ] 系统 prompt 膨胀，超过有效上下文管理能力
- [ ] 不同类别需要的工具集差异很大

---

## Phase 2: 路由分流

### 定义
添加分类层，将请求路由到不同的处理分支。每个分支可以是简单的 prompt + 工具组合。

### 架构
```mermaid
graph TD
    User[用户] --> Router[路由分类器]
    Router -->|类别A| AgentA[Agent A]
    Router -->|类别B| AgentB[Agent B]
    Router -->|类别C| AgentC[Agent C]
    AgentA --> User
    AgentB --> User
    AgentC --> User
```

### 从 Phase 1 迁移的最小改动
1. 提取当前系统 prompt 中各类别的处理逻辑
2. 为每个类别创建独立的 prompt 和工具配置
3. 添加分类器（可以是 LLM 调用或规则引擎）
4. 保持用户接口不变

### 设计要点
- 分类器的准确率是系统上限——分类错了，后面再好也没用
- 考虑使用小模型做分类以降低成本和延迟
- 设置 fallback 类别处理未知请求
- 各分支可以独立迭代和优化

### 退出信号（该演进了）
- [ ] 单个类别内部的处理流程变复杂，需要多步骤
- [ ] 某些类别需要深度专业能力（特定领域知识/工具）
- [ ] 类别间开始有交叉需求

---

## Phase 3: 专属 Agent + 共享上下文

### 定义
每个分支升级为具有专业能力 (Skills) 的独立 Agent，共享用户上下文和会话状态。

### 架构
```mermaid
graph TD
    User[用户] --> Router[路由 + 上下文管理]
    Router -->|类别A| AgentA[Agent A + Skills A]
    Router -->|类别B| AgentB[Agent B + Skills B]
    Router -->|类别C| AgentC[Agent C + Skills C]
    AgentA -.->|共享上下文| Context[共享上下文层]
    AgentB -.->|共享上下文| Context
    AgentC -.->|共享上下文| Context
    AgentA --> User
    AgentB --> User
    AgentC --> User
```

### 从 Phase 2 迁移的最小改动
1. 为每个分支 Agent 添加专属 Skills（特定工具、知识库、prompt 模板）
2. 建立共享上下文层（会话历史、用户画像）
3. 设计上下文传递协议（Agent 之间如何共享信息）

### 设计要点
- Skills 是关键差异化——深度专业能力而不增加架构复杂度
- 共享上下文需要明确边界：哪些信息共享，哪些是 Agent 私有的
- 考虑上下文窗口管理：避免共享上下文膨胀

### 退出信号（该演进了）
- [ ] 多个 Agent 需要协调完成同一个任务
- [ ] 用户请求跨越多个领域且需要同时处理
- [ ] 单个 Agent 的输出需要被其他 Agent 评估或补充
- [ ] 出现了无法通过共享上下文解决的协调需求

---

## Phase 4: 多智能体协作

### 定义
多个 Agent 在协调机制下协作完成复杂任务。

### 架构
```mermaid
graph TD
    User[用户] --> Orchestrator[编排 Agent]
    Orchestrator -->|分配| AgentA[Agent A + Skills]
    Orchestrator -->|分配| AgentB[Agent B + Skills]
    Orchestrator -->|分配| AgentC[Agent C + Skills]
    AgentA -->|结果| Orchestrator
    AgentB -->|结果| Orchestrator
    AgentC -->|结果| Orchestrator
    Orchestrator -->|综合| User
```

### 从 Phase 3 迁移的最小改动
1. 将路由层升级为编排 Agent（具有任务规划能力）
2. 设计 Agent 间通信协议
3. 定义任务分配和结果综合策略
4. 添加协调层的错误处理和超时机制

### 设计要点
- 编排 Agent 本身不做具体工作，只做规划、分配和综合
- 定义清晰的 Agent 间接口契约
- 考虑并行 vs 串行的执行策略
- 设计降级策略：协调失败时如何回退

### 退出信号（该演进了）
- [ ] 输出质量不稳定，需要额外的质量保障机制
- [ ] 高价值场景需要更高的准确率和可靠性
- [ ] 用户反馈显示系统输出有时不够深入或有遗漏

---

## Phase 5: 评估 Agent + 质量保证

### 定义
在多智能体协作的基础上，增加专门的评估 Agent，对输出进行质量检查和优化循环。

### 架构
```mermaid
graph TD
    User[用户] --> Orchestrator[编排 Agent]
    Orchestrator --> AgentA[Agent A]
    Orchestrator --> AgentB[Agent B]
    AgentA --> Orchestrator
    AgentB --> Orchestrator
    Orchestrator --> Evaluator[评估 Agent]
    Evaluator -->|通过| User
    Evaluator -->|不通过/反馈| Orchestrator
```

### 从 Phase 4 迁移的最小改动
1. 添加评估 Agent，定义评估标准
2. 在编排 Agent 和输出之间插入评估循环
3. 设计反馈路径和最大迭代次数
4. 定义质量基线和通过条件

### 设计要点
- 评估标准必须明确、可度量
- 设置最大迭代次数防止无限循环
- 评估 Agent 不应使用与生成 Agent 相同的 prompt 策略
- 考虑是否需要人工审核环节

---

## 回退策略

**演进不等于只能前进。** 如果高阶架构带来的复杂度回报不足，应该有勇气回退。

### 回退信号

| 信号 | 可能的回退方向 |
|------|-------------|
| 多智能体协调开销大于收益 | Phase 4 → Phase 3（去掉编排层，回到独立 Agent） |
| 评估循环未显著提升质量 | Phase 5 → Phase 4（移除评估 Agent） |
| 路由分类准确率低 | Phase 2 → Phase 1（合并回单体，用 Skills 替代分支） |
| 团队缩减，维护成本过高 | 任意阶段 → Phase 1-2 |
| Token 成本不可接受 | 降级到成本更低的阶段 |

### 回退执行原则

1. 保留模块化接口——方便未来再次演进
2. 保留度量数据——证明回退决策的合理性
3. 同时保留用户体验——架构回退不应让用户感知到降级

---

## 常见反模式

### 1. 过早多体化
**症状：** 系统还在 MVP 阶段就设计了 5 个协作 Agent
**问题：** 还没验证价值就承担了 10x 的成本和复杂度
**正确做法：** 先用单体验证 PMF，再根据瓶颈演进

### 2. 为炫技而复杂
**症状：** 「多智能体听起来很酷」「我们要用最前沿的架构」
**问题：** 架构服务于业务，不是简历
**正确做法：** 问自己：这个复杂度解决了什么具体的业务问题？

### 3. 一步到位
**症状：** 花 6 个月设计"完美架构"，还没上线
**问题：** 没有用户反馈的架构都是假设
**正确做法：** 2 周上线 Phase 1，然后快速迭代

### 4. 忽略成本
**症状：** Demo 效果很好 → 直接上线 → 月底收到 10x 的 API 账单
**问题：** Demo 的调用量和生产环境差几个数量级
**正确做法：** 上线前做成本估算，每个 Phase 都重新评估

### 5. 架构不纯洁焦虑
**症状：** 「我的系统不是纯粹的 xxx 模式，感觉不对」
**问题：** 生产系统几乎都是多种模式的混合
**正确做法：** Anthropic 原文明确说——自由组合和定制这些模式

---

## 迁移清单模板

每次演进时，使用此清单确保平稳过渡：

```markdown
## 从 Phase [N] 演进到 Phase [N+1]

### 前置条件
- [ ] 当前阶段的度量基线已建立
- [ ] 退出信号中至少 2 项已触发
- [ ] 团队有能力支撑新架构的开发和运维
- [ ] 成本预估已完成，在预算范围内

### 迁移步骤
- [ ] 设计新架构，明确模块边界
- [ ] 实现最小可行改动（不是重写）
- [ ] 在灰度环境验证
- [ ] A/B 测试对比新旧架构
- [ ] 建立新架构的度量基线
- [ ] 全量切换
- [ ] 清理旧代码（保留回退能力）

### 回退预案
- [ ] 回退触发条件已定义
- [ ] 回退操作已验证
- [ ] 监控报警已设置
```
