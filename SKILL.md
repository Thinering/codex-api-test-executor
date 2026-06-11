# API Test Executor

> AI 驱动的 HTTP 接口测试执行器。支持单接口调用、多步骤场景测试、参数自动继承、Swagger 响应校验、数据库辅助查询。

---

## 核心能力

| 能力 | 说明 |
|------|------|
| 单接口执行 | 调用一个 HTTP 接口，校验响应 |
| 多步骤场景 | 前序步骤的响应字段自动注入后续步骤的请求参数 |
| Swagger 校验 | 自动比对响应字段与 Swagger 定义的差异 |
| 数据库查询 | 支持 MySQL/Oracle/PostgreSQL，用于数据准备或结果校验 |
| 智能数据查询 | 参数缺失时自动从数据库探索可用值，并记忆到知识库 |
| 交互式排错 | 接口失败时与用户交互排查，而非直接放弃 |

---

## 快速开始

### 前置条件

- 有一个可用的 API Gateway（提供 Swagger 文档）
- 有数据库查询权限（可选，用于数据准备和结果校验）

### 最小示例

告诉 AI：

```
帮我测试 POST /api/user/create 接口，
参数：name="test", email="test@example.com"
```

AI 会：
1. 从 Swagger 获取接口定义
2. 构造请求并调用
3. 比对响应与 Swagger 定义的差异
4. 输出结构化的测试报告

---

## 使用方式

### 输入格式

```json
{
  "project_code": "my-project",
  "test_case_sequence": [
    {
      "test_case_id": "TC001",
      "test_case_title": "创建用户",
      "test_steps": [
        {
          "step_number": 1,
          "interface_info": {
            "interface_name": "createUser"
          },
          "factor_values": [
            {"factor_code": "name", "factor_value": "test"},
            {"factor_code": "email", "factor_value": "test@example.com"}
          ]
        }
      ]
    }
  ]
}
```

### 多步骤场景（参数自动继承）

```json
{
  "test_case_sequence": [
    {
      "test_case_id": "TC002",
      "test_case_title": "创建用户后查询",
      "test_steps": [
        {
          "step_number": 1,
          "interface_info": {"interface_name": "createUser"},
          "factor_values": [
            {"factor_code": "name", "factor_value": "张三"}
          ]
        },
        {
          "step_number": 2,
          "interface_info": {"interface_name": "getUser"},
          "factor_values": []
        }
      ]
    }
  ]
}
```

Step 1 返回的 `userId` 会自动传递给 Step 2 的请求参数。

---

## 输出格式

```json
{
  "execution_summary": {
    "total_cases": 1,
    "success_cases": 1,
    "failed_cases": 0,
    "total_duration": "1.2s",
    "summary": "全部通过"
  },
  "test_cases": [
    {
      "case_id": "TC001",
      "case_name": "创建用户",
      "execution_result": "success",
      "execution_duration": "1.2s",
      "interfaces": [
        {
          "step_number": 1,
          "interface_name": "createUser",
          "request": {
            "method": "POST",
            "url": "https://api.example.com/user/create",
            "body": {"name": "test", "email": "test@example.com"}
          },
          "response": {
            "status_code": 200,
            "body": {"resultCode": "0000", "userId": "12345"}
          },
          "swagger_validation": {
            "result": "pass",
            "findings_summary": {
              "field_missing_required": 0,
              "type_mismatch": 0,
              "enum_out_of_range": 0
            }
          }
        }
      ]
    }
  ]
}
```

---

## 配置

### 项目配置（projects-config.json）

在 Skill 目录下创建 `projects-config.json`：

```json
{
  "my-project": {
    "gateway_url": "https://api.example.com",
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

| 字段 | 必填 | 说明 |
|------|------|------|
| gateway_url | 是 | API 网关地址，Swagger 文档在 `{gateway_url}/api/doc/swagger/public` |
| database | 否 | 数据库配置，不填则跳过数据准备和 DB 校验 |

### 数据库支持

| 数据库 | type 值 | 额外参数 |
|--------|---------|---------|
| MySQL | mysql | host, port, user, password, database |
| Oracle | oracle | user, password, dsn |
| PostgreSQL | postgresql | host, port, user, password, database |

---

## Swagger 响应校验规则

对 2xx 响应自动执行以下校验（软校验，不阻断流程）：

| # | 检查项 | 级别 |
|---|--------|------|
| 1 | 必填字段缺失 | error |
| 2 | 类型不匹配 | error |
| 3 | 枚举值越界 | error |
| 4 | 业务结果码异常 | error |
| 5 | 格式校验（date-time/date等） | error |
| 6 | 可选字段缺失 | warning |
| 7 | 必填字段为 null | warning |
| 8 | 响应结构与历史记录不一致 | warning |
| 9 | 入参反参一致性 | warning |
| 10 | 数据库反查失败 | error |
| 11 | 可选字段为 null | info |
| 12 | 未定义字段 | info |
| 13 | 空数组 | info |

---

## 智能数据查询

当所有参数来源（前序响应、factor_values、preset_data、Swagger 默认值）都无法提供参数时，自动触发智能搜索：

1. **项目知识库** → 查找该接口该参数的历史 SQL（毫秒级）
2. **公共知识库** → 跨项目通用参数映射
3. **元数据动态探索** → 从数据库 Schema 自动生成 SQL 探针

查询成功后自动写入知识库，下次同类查询直接命中。

---

## 错误处理

| 错误类型 | 处理方式 |
|----------|----------|
| project_code 缺失 | 询问用户提供项目编码 |
| 接口信息获取失败 | 告知用户，确认是否跳过 |
| SQL 执行失败 | 告知用户，确认处理方式 |
| HTTP 调用失败 | 与用户交互排查 |
| 参数缺失 | 询问用户提供或确认使用默认值 |

---

## 目录结构

```
api-test-executor/
├── SKILL.md                    # 本文件
├── projects-config.json        # 项目连接配置
├── references/
│   ├── output-schema.md        # 输出结构规范
│   ├── swagger-validation.md   # Swagger 校验规则
│   └── smart-data-query.md     # 智能数据查询流程
└── examples/
    ├── single-api.md           # 单接口示例
    └── multi-step-scenario.md  # 多步骤场景示例
```

---

## License

MIT

---

*这是一个 Codex Skill。关于 Codex Skill 的更多信息，请参考 Codex 文档。*
