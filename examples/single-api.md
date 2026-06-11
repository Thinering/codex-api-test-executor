# 单接口示例：创建用户

## 输入

```json
{
  "project_code": "my-project",
  "test_case_sequence": [
    {
      "test_case_id": "TC001",
      "test_case_title": "创建用户-正常流程",
      "test_steps": [
        {
          "step_number": 1,
          "interface_info": {
            "interface_name": "createUser"
          },
          "factor_values": [
            {"factor_code": "name", "factor_value": "张三"},
            {"factor_code": "email", "factor_value": "zhangsan@example.com"},
            {"factor_code": "phone", "factor_value": "13800138000"}
          ]
        }
      ]
    }
  ]
}
```

## 预期输出

```json
{
  "execution_summary": {
    "total_cases": 1,
    "success_cases": 1,
    "failed_cases": 0,
    "total_duration": "0.8s",
    "summary": "全部通过"
  },
  "test_cases": [
    {
      "case_id": "TC001",
      "case_name": "创建用户-正常流程",
      "execution_result": "success",
      "execution_duration": "0.8s",
      "interfaces": [
        {
          "step_number": 1,
          "interface_name": "createUser",
          "request": {
            "method": "POST",
            "url": "https://api.example.com/user/create",
            "body": {
              "name": "张三",
              "email": "zhangsan@example.com",
              "phone": "13800138000"
            }
          },
          "response": {
            "status_code": 200,
            "body": {
              "resultCode": "0000",
              "resultMsg": "success",
              "userId": "U20240101001"
            }
          },
          "swagger_validation": {
            "result": "pass",
            "findings_summary": {
              "field_missing_required": 0,
              "type_mismatch": 0
            }
          }
        }
      ]
    }
  ]
}
```

## 参数来源说明

| 参数 | 来源 | 说明 |
|------|------|------|
| name | factor_values | 用户直接提供 |
| email | factor_values | 用户直接提供 |
| phone | factor_values | 用户直接提供 |

如果 `phone` 未提供且无默认值，系统会触发智能数据查询：从数据库 PHONE_POOL 表中查询可用号码。
