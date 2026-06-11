# 智能数据查询

当所有参数来源（前序响应、factor_values、preset_data、Swagger 默认值）都无法提供参数时触发。

## 三层架构

```
┌─────────────────────────────────────────────┐
│ ① 项目知识库（热路径）                         │
│   查找该接口该参数的历史 SQL → 毫秒级响应       │
│   命中直接执行，不命中 → 降级到②               │
├─────────────────────────────────────────────┤
│ ② 公共知识库（热路径）                         │
│   跨项目通用参数映射 → 毫秒级响应               │
│   命中直接执行，不命中 → 降级到③               │
├─────────────────────────────────────────────┤
│ ③ 元数据动态探索（冷路径）                     │
│   从数据库 Schema 自动生成 SQL 探针            │
│   成功 → 写入①，下次即转为热路径               │
│   失败 → 更新失败计数，降低置信度              │
└─────────────────────────────────────────────┘
```

## 知识库结构

### 文件路径

`knowledge_base/parameter_knowledge.json`

### 存储内容

```json
{
  "my-project": {
    "createUser": {
      "userId": {
        "table": "USERS",
        "sql_template": "SELECT user_id FROM USERS WHERE state='A' ORDER BY created_date DESC LIMIT 10",
        "statistics": {
          "success_count": 15,
          "last_success": "2024-04-10 14:30:00",
          "confidence": 1.0
        }
      }
    }
  }
}
```

- 参数名 → 表名的映射关系
- SQL 查询模板
- 字段元数据（类型、主键、可空）
- 统计信息（成功次数、失败次数、置信度）

## 工作机制

1. **首次查询**参数 → 元数据探索 → 构造SQL → 执行成功 → 写入知识库
2. **后续查询**同一参数 → 直接从知识库读取SQL（毫秒级响应）
3. **查询失败** → 更新失败次数 → 降低置信度 → 触发重新探索

## 置信度阈值

- `>= 0.8`：直接使用历史SQL
- `< 0.8`：降级到元数据重新探索

## 维护操作

```bash
# 查看知识库
cat knowledge_base/parameter_knowledge.json | python -m json.tool

# 清空重学
echo '{}' > knowledge_base/parameter_knowledge.json

# 备份
cp parameter_knowledge.json parameter_knowledge_backup_$(date +%Y%m%d).json
```

## 初始化知识库

首次使用时知识库为空（`{}`），所有查询走冷路径（元数据探索），成功后的映射关系自动写入，逐步积累。
