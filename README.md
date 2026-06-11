# API Test Executor - Codex Skill

> 让 AI 帮你执行接口测试。支持多步骤场景、参数自动继承、Swagger 响应校验、数据库辅助查询。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-blue)](https://github.com/openai/codex)

---

## 它能做什么

你用自然语言告诉 AI "帮我测一下创建用户接口"，AI 会自动：

1. **获取接口定义** — 从 Swagger/OpenAPI 文档读取请求参数和响应结构
2. **构造请求** — 自动填充参数，缺失的参数从数据库智能查询
3. **调用接口** — 发送 HTTP 请求，接收真实响应
4. **校验结果** — 比对响应与 Swagger 定义，13 项自动化断言
5. **输出报告** — 结构化的测试报告，包含请求、响应、校验结果

```
你：帮我测 POST /user/create，name=张三，email=test@example.com

AI：✅ 接口调用成功
    ├── resultCode: "0000" ✓
    ├── userId: "U12345" (integer) ✓
    ├── 响应字段与 Swagger 定义完全匹配
    └── 数据库反查：USERS 表中记录已写入
```

---

## 快速开始

### 1. 配置项目

创建 `projects-config.json`：

```json
{
  "my-project": {
    "gateway_url": "https://your-api.com",
    "database": {
      "type": "mysql",
      "host": "localhost",
      "port": 3306,
      "user": "readonly",
      "password": "xxx",
      "database": "test_db"
    }
  }
}
```

### 2. 告诉 AI 你要测什么

```
测试 my-project 项目的 createUser 接口
参数：name=张三，email=test@example.com
```

### 3. 查看结果

AI 自动执行并输出结构化报告。

---

## 核心能力

| 能力 | 说明 |
|------|------|
| 🧪 **单接口测试** | 调用一个接口，校验响应 |
| 🔗 **多步骤场景** | 前序响应自动注入后续请求，支持参数继承链 |
| ✅ **Swagger 校验** | 13 项自动化断言，覆盖类型/必填/枚举/格式/业务码 |
| 🗄️ **数据库辅助** | 支持 MySQL/Oracle/PostgreSQL，用于数据准备和结果校验 |
| 🔍 **智能数据查询** | 参数缺失时自动从数据库探索可用值，并记忆到知识库 |
| 🐛 **交互式排错** | 失败时自动分析原因、与用户交互排查、支持重试 |

---

## 示例场景

### 单接口测试

```json
{
  "project_code": "my-project",
  "test_case_sequence": [{
    "test_case_id": "TC001",
    "test_case_title": "创建用户-正常流程",
    "test_steps": [{
      "step_number": 1,
      "interface_info": {"interface_name": "createUser"},
      "factor_values": [
        {"factor_code": "name", "factor_value": "张三"}
      ]
    }]
  }]
}
```

### 多步骤场景（参数自动继承）

Step 1 创建用户 → Step 2 查询用户（自动继承 userId）→ Step 3 更新用户（自动继承 userId + name）

详见 [examples/multi-step-scenario.md](examples/multi-step-scenario.md)

---

## 目录结构

```
api-test-executor/
├── SKILL.md                        # Skill 主文件
├── projects-config.example.json    # 项目配置示例
├── LICENSE                         # MIT
├── references/
│   ├── output-schema.md            # 输出结构规范
│   ├── swagger-validation.md       # 13 项校验规则详解
│   └── smart-data-query.md         # 智能数据查询流程
└── examples/
    ├── single-api.md               # 单接口完整示例
    └── multi-step-scenario.md      # 多步骤完整示例
```

---

## 数据库支持

| 数据库 | 状态 | 配置示例 |
|--------|------|---------|
| MySQL | ✅ 支持 | `"type": "mysql"` |
| Oracle | ✅ 支持 | `"type": "oracle"` |
| PostgreSQL | ✅ 支持 | `"type": "postgresql"` |

---

## 常见问题

**Q: 和 Postman/curl 有什么区别？**

Postman 帮你手动调接口。这个 Skill 让 AI 替你调接口——自动从 Swagger 读定义、自动填参数、自动校验13项规则、自动写报告。你只需要说"帮我测一下XX接口"。

**Q: 需要写代码吗？**

不需要。这是一个 Codex Skill，你只需要用自然语言告诉 AI 你要测什么。

**Q: 支持哪些 API 风格？**

只要你的 API Gateway 提供了 Swagger/OpenAPI 文档（`/api/doc/swagger/public`），就支持。

**Q: 响应校验会阻断测试吗？**

不会。Swagger 校验是软校验——发现问题会记录到报告，但不会中断后续步骤的执行。

---

## 贡献

欢迎提 Issue 和 PR。目前优先支持：
- 更多数据库类型（MongoDB、Redis等）
- GraphQL 接口支持
- 性能测试指标集成

---

## License

MIT © 2026


---

## 作者

**Thinering** — 10年电信BSS老兵，正在用AI Agent重构测试流程。

- 📝 知乎：[https://www.zhihu.com/people/0ec30729f62c6e8290396b9888a702ea](https://www.zhihu.com/people/0ec30729f62c6e8290396b9888a702ea)
- 💻 GitHub：[https://github.com/Thinering](https://github.com/Thinering)
- 📧 Email：zw19910730@163.com
- 🔗 另一个开源项目：[codex-db-query-assistant](https://github.com/Thinering/codex-db-query-assistant)

---

*这是一个 [Codex](https://github.com/openai/codex) Skill。*