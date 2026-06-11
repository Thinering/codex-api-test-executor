# 输出结构规范

## 输入格式

```json
{
  "project_code": "my-project",
  "test_case_sequence": [
    {
      "test_case_id": "TC001",
      "test_case_title": "测试用例标题",
      "test_steps": [
        {
          "step_number": 1,
          "interface_info": {
            "interface_name": "interfaceName"
          },
          "factor_values": [
            {"factor_code": "paramName", "factor_value": "paramValue"}
          ]
        }
      ]
    }
  ]
}
```

## 输出格式

```json
{
  "execution_summary": {
    "total_cases": 1,
    "success_cases": 1,
    "failed_cases": 0,
    "total_duration": "2.5s",
    "summary": "全部通过"
  },
  "test_cases": [
    {
      "case_id": "TC001",
      "case_name": "测试用例标题",
      "case_description": "用例描述",
      "execution_result": "success | failed",
      "execution_duration": "1.2s",
      "failure_reason": null,
      "case_summary": "步骤1: createUser 成功",
      "interfaces": [
        {
          "step_number": 1,
          "interface_name": "createUser",
          "request": {
            "method": "POST",
            "url": "https://api.example.com/user/create",
            "headers": {},
            "body": {}
          },
          "response": {
            "status_code": 200,
            "body": {}
          },
          "duration": "1.2s",
          "result_analysis": "接口调用成功，响应符合预期",
          "swagger_validation": {
            "result": "pass | pass_with_findings | skipped",
            "schema_name": "UserResponse",
            "skip_reason": null,
            "findings_summary": {
              "field_missing_required": 0,
              "type_mismatch": 0,
              "enum_out_of_range": 0,
              "business_result_code": 0,
              "format_mismatch": 0,
              "field_missing_optional": 0,
              "field_required_but_null": 0,
              "structure_inconsistent": 0,
              "field_null_value": 0,
              "field_undocumented": 0,
              "empty_array": 0,
              "input_output_inconsistent": 0,
              "db_verify_failed": 0
            },
            "findings_detail": [
              {
                "field_path": "data.userId",
                "check_type": "type_mismatch",
                "severity": "error | warning | info",
                "swagger_type": "integer",
                "actual_value": "abc",
                "note": "Swagger 定义为 integer，实际返回 string"
              }
            ]
          }
        }
      ]
    }
  ]
}
```
