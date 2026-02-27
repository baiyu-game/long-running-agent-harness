# Long-Running Agent Harness

[English](./README.md) | [中文](./README_CN.md)

一个用于管理跨多个上下文窗口的 AI 代理工作流程的系统。通过结构化的跟踪文件维护状态，使大型项目能够持续推进。

## 概述

本项目实现了 Anthropic 工程文章 [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) 中描述的框架系统。

## 问题所在

随着 AI 代理变得越来越强大，开发者越来越频繁地要求它们承担需要数小时甚至数天才能完成的复杂任务。然而，让代理在多个上下文窗口之间保持一致的进展仍然是一个未解决的难题。

核心挑战：**每个新会话都没有之前的记忆**。

## 解决方案

我们采用**双部分解决方案**：

### 1. 初始化代理
第一个代理会话使用专门的提示，要求模型设置初始环境：
- `init.sh` / `init.ps1` 脚本
- 包含全面功能需求的 `feature_list.json` 文件
- 记录代理所做工作的 `progress.txt` 文件
- 初始 git 提交

### 2. 编码代理
每个后续会话要求模型进行增量进展，然后留下结构化的更新：
- 一次处理一个功能
- 在标记功能完成前进行彻底测试
- 更新进度文件
- 使用描述性消息进行 git 提交

## 核心组件

### 功能列表 (feature_list.json)

跟踪所有功能的结构化 JSON 文件：

```json
{
  "project_name": "我的项目",
  "features": [
    {
      "id": "FEAT-001",
      "category": "functional",
      "priority": "high",
      "description": "用户可以创建新账户",
      "steps": [
        "导航到注册页面",
        "输入有效的电子邮件和密码",
        "点击提交按钮",
        "验证账户已创建"
      ],
      "passes": false
    }
  ]
}
```

### 进度日志 (progress.txt)

跟踪每个会话的进度：

```text
--------------------------------------------------------------------------------
Session: 1
Date: 2024-01-15
Agent Type: Coding
--------------------------------------------------------------------------------

ACTIONS TAKEN:
1. 实现了用户注册
2. 添加了邮箱验证
3. 创建了登录表单

FEATURE WORKED ON:
- FEAT-001: 用户可以创建新账户 - PASSING
--------------------------------------------------------------------------------
```

## 工作原理

### 会话启动

1. 运行 `pwd` 验证位置
2. 阅读 `progress.txt` 了解近期工作
3. 检查 `git log --oneline -20` 查看历史
4. 阅读 `feature_list.json` 找到下一个失败的功能

### 功能选择规则

1. 过滤：仅选择 `passes: false` 的功能
2. 优先级：high > medium > low
3. 一次一个：每个会话完成一个功能

### 会话结束

1. 彻底测试功能
2. 更新 `progress.txt`
3. 进行 git 提交
4. 保持代码库处于工作状态

## 常见失败模式

| 问题 | 解决方案 |
|------|----------|
| 代理一次做太多 | 每个会话只做一个功能 |
| 代理过早宣布胜利 | 使用功能列表，彻底测试 |
| 代理留下 bug | 标记通过前始终测试 |
| 代理丢失上下文 | 阅读 progress.txt 和 git 历史 |

## 文件结构

```
project-root/
├── feature_list.json     # 功能跟踪 (JSON)
├── progress.txt          # 进度日志 (文本)
├── init.ps1              # 环境初始化
├── src/                  # 源代码
├── tests/                # 测试文件
├── docs/                 # 文档
└── prompts/              # 代理提示
```

## 快速开始

1. **初始化项目**：运行初始化代理创建功能列表
2. **增量工作**：每个编码会话处理一个功能
3. **跟踪进度**：更新 feature_list.json 和 progress.txt
4. **验证**：在标记为通过前测试功能

## 资源

- [原始文章](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/overview)

## 许可证

MIT 许可证 - 详见 [LICENSE](./LICENSE)。

## 致谢

本实现基于 Anthropic 工程团队记录的研究和实践。
