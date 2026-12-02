---
title: 【MAF】Microsoft Agent Framework
date: 2026-12-02
draft: false
categories:
  - Agent Dev
tags:
  - 工作流编排
  - 智能体
  - 微软
  - DotNet
description: 介绍微软开源的 Microsoft Agent Framework，并用报销审批案例说明 Agent、普通函数和 Workflow 如何分工。
---

## Microsoft Agent Framework 是什么

Microsoft Agent Framework（简称 MAF）是微软开源的开发框架，用于构建 AI 智能体（Agent）和工作流（Workflow）。它把模型调用、工具接入、会话状态和流程编排放进同一套编程模型。微软在 2026 年 4 月发布了 .NET 和 Python 的 1.0 正式版，Go 版目前处于公开预览阶段。 [框架概览](https://learn.microsoft.com/agent-framework/overview) · [1.0 发布公告](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/)

如果你用过 AutoGen 或 Semantic Kernel，可以把 MAF 理解为这两个项目在智能体开发方向上的后继框架。它延续了 AutoGen 的智能体协作思路，也吸收了 Semantic Kernel 的类型安全、中间件和遥测能力。MAF 用工作流把执行顺序、分支和人工审批显式定义出来。已有项目可以按官方指南逐步迁移。 [AutoGen 迁移指南](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/) · [Semantic Kernel 迁移指南](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-semantic-kernel/)

## Agent 和 Workflow 怎么分工

**Agent 负责理解输入和选择工具。** 开发者为它配置模型、指令和可用工具。比如，用户问“这笔报销需要哪些材料”，Agent 可以根据问题调用查询报销制度的工具，再组织答案。工具可以是应用自己的函数，也可以来自 MCP 服务器。多轮对话可以通过会话保存上下文。框架可以接入 Azure OpenAI、OpenAI、Anthropic、Ollama 等模型服务，实际能力取决于所用的集成。 [框架概览](https://learn.microsoft.com/agent-framework/overview)

**Workflow 负责执行顺序、分支和交接。** 开发者把普通函数和 Agent 组合成一个流程，指定哪些步骤串行、哪些可以并行，以及需要人工确认时在哪里暂停。流程可以配置检查点，在恢复时从已保存的状态继续。 [工作流概念](https://learn.microsoft.com/en-us/agent-framework/concepts/workflows/) · [人工参与](https://learn.microsoft.com/en-us/agent-framework/workflows/human-in-the-loop)

| 任务 | 适合的实现 |
| --- | --- |
| 校验报销金额是否超过制度上限 | 普通函数，根据明确规则给出结果 |
| 理解员工的说明，并从制度中找出相关条款 | Agent，根据输入选择查询工具并整理结果 |
| 串起材料检查、规则校验、人工审批和状态更新 | Workflow，由代码控制各步骤及其执行顺序 |

## 用报销审批举个例子

1. 员工提交报销单后，程序检查必填字段，缺少材料就退回补充。
2. Agent 阅读费用说明，查询相关制度，生成一份供审批人参考的摘要。
3. 程序按金额上限和费用类别等规则校验，工作流把申请送给对应的审批人。
4. 工作流等待审批结果，收到结果后调用业务系统更新申请状态。

这个例子里，一张报销单只需要一个 Agent 来处理文字。审批路线、金额规则和状态变更都可以明确写进流程。以后如果需要同时整理发票信息和检索制度，也可以把这两项工作安排为并行步骤，再汇总给审批人。 [工作流编排模式](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/)

## MAF 的主要包

开发时可以先选一个模型接入包。需要用代码串起多个步骤时，再加工作流能力。托管和调试包按项目需要引入。

### .NET（NuGet）

| 包 | 用途 |
| --- | --- |
| [`Microsoft.Agents.AI.Abstractions`](https://www.nuget.org/packages/Microsoft.Agents.AI.Abstractions) | 定义 `AIAgent` 等基础类型，供框架和集成包共享。 |
| [`Microsoft.Agents.AI`](https://www.nuget.org/packages/Microsoft.Agents.AI) | 提供核心 Agent 实现。已有 `IChatClient` 时，可以用它创建 `ChatClientAgent`。 |
| [`Microsoft.Agents.AI.OpenAI`](https://www.nuget.org/packages/Microsoft.Agents.AI.OpenAI) | 把 OpenAI 客户端接入 MAF，支持 Responses 和 Chat Completions。接入 Azure OpenAI 时可搭配 Azure SDK 的 `Azure.AI.OpenAI`。 |
| [`Microsoft.Agents.AI.Foundry`](https://www.nuget.org/packages/Microsoft.Agents.AI.Foundry) | 通过 Microsoft Foundry 项目端点创建和使用 Agent。 |
| [`Microsoft.Agents.AI.Workflows`](https://www.nuget.org/packages/Microsoft.Agents.AI.Workflows) | 将函数和 Agent 组成工作流，控制步骤、分支和交接。 |
| [`Microsoft.Agents.AI.Hosting`](https://learn.microsoft.com/agent-framework/hosting/self-hosting/) | 将 Agent 和 Workflow 注册到 .NET 宿主。需要兼容 OpenAI Responses 的 HTTP 端点时，可选用 `Microsoft.Agents.AI.Hosting.OpenAI`。 |
| [`Microsoft.Agents.AI.DevUI`](https://learn.microsoft.com/en-us/agent-framework/user-guide/devui/) | 提供开发期 Web 界面，用来交互测试和调试 Agent 与 Workflow。 |

`Microsoft.Extensions.AI.Abstractions` 是 MAF 使用的 .NET 基础依赖之一，提供 `IChatClient` 等通用 AI 抽象。比如，用 OpenAI 做一个单 Agent，可以从 `Microsoft.Agents.AI.OpenAI` 开始。把它接入前面的报销审批流程时，再加入 `Microsoft.Agents.AI.Workflows`。 [模型提供方文档](https://learn.microsoft.com/en-us/agent-framework/agents/providers/) · [OpenAI 接入示例](https://learn.microsoft.com/en-us/agent-framework/agents/providers/openai/)

### .NET 应用配置和 YAML 定义

模型端点、部署名等值由应用通过 `IConfiguration` 读取，再传给模型客户端。Agent 的名称、指令和工作流的执行步骤也可以单独写成 YAML，由 MAF 的声明式包读取。两种方式可以一起用。比如，报销助手的指令放在 `agent.yaml`，而开发和生产环境各自的模型部署名从环境变量读取。 [微软的 Azure App Configuration 集成示例](https://learn.microsoft.com/en-us/azure/azure-app-configuration/howto-ai-agent-config-dotnet)

| 包                                                                                                                                                          | 用途                                                                                                                                                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`Microsoft.Extensions.Configuration`](https://learn.microsoft.com/en-us/dotnet/core/extensions/configuration)                                             | .NET 应用配置基础包。<br>按运行环境使用 `Microsoft.Extensions.Configuration.Json` 读取 `appsettings.json`、`Microsoft.Extensions.Configuration.EnvironmentVariables` 读取环境变量，或 `Microsoft.Extensions.Configuration.UserSecrets` 读取本地开发机上的 User Secrets。 |
| [`Microsoft.Extensions.Configuration.AzureAppConfiguration`](https://learn.microsoft.com/en-us/azure/azure-app-configuration/howto-ai-agent-config-dotnet) | 从 Azure App Configuration 读取和集中管理应用配置，也可存放 Agent 的 YAML 定义。                                                                                                                                                                          |
| [`Microsoft.Agents.AI.Declarative`](https://learn.microsoft.com/en-us/agent-framework/agents/declarative)                                                  | 读取 Agent 的 YAML 定义，可通过 `CreateFromYamlAsync` 创建 Agent。                                                                                                                                                                               |
| [`Microsoft.Agents.AI.Workflows.Declarative`](https://www.nuget.org/packages/Microsoft.Agents.AI.Workflows.Declarative)                                    | 将 YAML 工作流定义转换为可执行的流程。需要调用 Foundry Agent 或 MCP 工具时，可分别使用 `Microsoft.Agents.AI.Workflows.Declarative.Foundry` 或 `Microsoft.Agents.AI.Workflows.Declarative.Mcp`。                                                                      |


## 从哪里开始

可以从一个只读工具开始，比如让 Agent 查询内部知识库。先验证它在什么情况下会调用工具、怎样使用返回结果，再加入多轮对话。等到业务确实需要固定步骤、人工确认或中断恢复时，再把这些步骤组合成 Workflow。微软的入门教程按这个顺序提供了示例。 [入门教程](https://learn.microsoft.com/en-us/agent-framework/get-started/) · [官方 GitHub 仓库](https://github.com/microsoft/agent-framework)
