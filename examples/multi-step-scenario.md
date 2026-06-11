# 多步骤场景示例：创建用户后查询

## 输入

```json
{
  "project_code": "my-project",
  "test_case_sequence": [
    {
      "test_case_id": "TC002",
      "test_case_title": "创建用户后查询-验证数据一致性",
      "test_steps": [
        {
          "step_number": 1,
          "interface_info": {
            "interface_name": "createUser"
          },
          "factor_values": [
            {"factor_code": "name", "factor_value": "张三"},
            {"factor_code": "email", "factor_value": "zhangsan@example.com"}
          ]
        },
        {
          "step_number": 2,
          "interface_info": {
            "interface_name": "getUser"
          },
          "factor_values": []
        }
      ]
    }
  ]
}
```

## 参数自动继承

Step 1 返回：
```json
{
  "resultCode": "0000",
  "userId": "U20240101001",
  "name": "张三"
}
```

Step 2 自动使用：
- `userId` = "U20240101001"（从 Step 1 响应继承）

Step 2 请求：
```json
{
  "method": "GET",
  "url": "https://api.example.com/user/get",
  "params": {
    "userId": "U20240101001"
  }
}
```

## 预期输出

```json
{
  "execution_summary": {
    "total_cases": 1,
    "success_cases": 1,
    "failed_cases": 0,
    "total_duration": "1.5s",
    "summary": "全部通过"
  },
  "test_cases": [
    {
      "case_id": "TC002",
      "case_name": "创建用户后查询-验证数据一致性",
      "execution_result": "success",
      "execution_duration": "1.5s",
      "interfaces": [
        {
          "step_number": 1,
          "interface_name": "createUser",
          "request": { "...": "..." },
          "response": {
            "status_code": 200,
            "body": {
              "resultCode": "0000",
              "userId": "U20240101001",
              "name": "张三",
              "email": "zhangsan@example.com"
            }
          },
          "swagger_validation": { "result": "pass" }
        },
        {
          "step_number": 2,
          "interface_name": "getUser",
          "request": {
            "method": "GET",
            "url": "https://api.example.com/user/get",
            "params": { "userId": "U20240101001" }
          },
          "response": {
            "status_code": 200,
            "body": {
              "resultCode": "0000",
              "userId": "U20240101001",
              "name": "张三",
              "email": "zhangsan@example.com"
            }
          },
          "result_analysis": "入参反参一致性校验通过：Step1返回的userId、name、email与Step2查询结果完全一致",
          "swagger_validation": {
            "result": "pass",
            "findings_summary": {
              "input_output_inconsistent": 0
            }
          }
        }
      ]
    }
  ]
}
```

## 继承规则

| 来源 | 目标 | 匹配规则 |
|------|------|---------|
| Step N 响应的字段 | Step N+1 的请求参数 | 字段名完全匹配 |
| Step N 响应的字段 | Step N+2 的请求参数 | 只要未被覆盖，持续继承 |
| 用户显式传入的参数 | 任意 Step | 优先级高于继承 |

如果继承的参数与 factor_values 冲突，**用户显式传入的值优先**。
