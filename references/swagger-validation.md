# Swagger 响应校验规则

> 仅对 2xx 响应执行，软校验不阻断执行流程。

## 断言规则

| # | 断言项 | 检查逻辑 | 级别 |
|---|--------|----------|------|
| 1 | 必填字段缺失 | `required` 中的字段在响应 JSON 中 key 不存在 | error |
| 2 | 类型不匹配 | 实际 JSON 类型与 swagger 定义不符（null 跳过） | error |
| 3 | 枚举值越界 | swagger `x-enum` 定义了允许值，实际值不在其中 | error |
| 4 | 业务结果码 | 2xx 响应中 resultCode 应为 "0000" | error |
| 5 | 格式校验 | `format: date-time/date/int64/int32` 与实际不符 | error |
| 6 | 可选字段缺失 | swagger 定义了但响应 key 不存在（非 required） | warning |
| 7 | 必填字段为 null | `required` 字段存在但值为 null | warning |
| 8 | 响应结构不一致 | 与该接口历史成功记录的字段结构不同 | warning |
| 9 | 入参反参一致性 | 入参与反参中字段名完全相同的 ID 类字段值不一致 | warning |
| 10 | 数据库反查 | 响应中 ID 字段在对应数据库表中查不到记录 | error |
| 11 | 可选字段为 null | 非 required 字段值为 null | info |
| 12 | 未定义字段 | 响应中有但 swagger 未定义的字段 | info |
| 13 | 空数组 | swagger 定义数组但实际返回空数组 | info |

## 类型映射

| Swagger 类型 | JSON 实际类型 |
|-------------|--------------|
| string | string |
| integer | number |
| number | number |
| boolean | boolean |
| array | array |
| object | object |

## 格式校验规则

| Swagger format | 校验逻辑 |
|----------------|---------|
| date-time | 包含 `T` 且符合 ISO 8601 |
| date | 符合 `yyyy-MM-dd` 格式 |
| int64 | 值为整数且在 JS 安全范围内 |
| int32 | 值为整数且 ≤ 2^31 |

## 特殊处理规则

- **null 跳过**：null 值跳过类型检查和格式校验（null 是合法值）
- **数组**：仅检查第一个元素；空数组记 info，跳过元素级检查
- **枚举**：仅对 swagger 中定义了 `x-enum` 的字段执行断言3
- **格式**：仅对非 null 的 string 类型字段执行断言5
- **业务结果码**：如果响应不包含 resultCode 字段则跳过

## $ref 递归解析规则

1. 从 `schema.$ref` 提取定义名（如 `#/definitions/FooResponse` → `FooResponse`）
2. 从 `api_swagger.definitions[定义名]` 获取属性
3. 对属性中每个 `$ref` 递归解析，最大深度 5 层
4. 循环引用检测：维护已解析的 definition 名集合，重复引用时停止递归
5. 缺失引用：`definitions` 中找不到引用名时，该字段标记为 `unknown_type`
6. `array.items.$ref`：解析数组元素类型后，对元素属性递归应用相同规则
