# 多表关联测试数据SQL生成 Skill

## 目的
基于多表查询SQL语句，自动提取JOIN条件和WHERE约束，生成两类INSERT SQL：
1. 符合关联条件和查询约束的测试数据
2. 不符合关联条件或违反约束的异常测试数据

## 输入格式

### 1. 多表查询SQL及元数据
```json
{
  "queryId": "QUERY_001",
  "originalSQL": "SELECT u.id, u.username, o.id as order_id, o.total_amount FROM users u LEFT JOIN orders o ON u.id = o.user_id AND o.status = 'completed' WHERE u.status = 'active' AND o.total_amount > 0 AND o.created_at >= '2024-01-01'",
  "tables": [
    {
      "name": "users",
      "alias": "u",
      "type": "base"
    },
    {
      "name": "orders",
      "alias": "o",
      "type": "left_join",
      "joinOn": [
        {
          "leftTable": "u",
          "leftField": "id",
          "rightTable": "o",
          "rightField": "user_id"
        },
        {
          "field": "status",
          "value": "completed"
        }
      ]
    }
  ],
  "whereConstraints": [
    {
      "table": "users",
      "field": "status",
      "operator": "=",
      "value": "active"
    },
    {
      "table": "orders",
      "field": "total_amount",
      "operator": ">",
      "value": 0
    },
    {
      "table": "orders",
      "field": "created_at",
      "operator": ">=",
      "value": "2024-01-01"
    }
  ]
}
```

### 2. 表结构定义
```json
{
  "tableDefinitions": [
    {
      "name": "users",
      "fields": [
        {
          "name": "id",
          "type": "INT",
          "primaryKey": true,
          "autoIncrement": true
        },
        {
          "name": "username",
          "type": "VARCHAR(50)",
          "nullable": false,
          "unique": true
        },
        {
          "name": "status",
          "type": "ENUM('active','inactive','suspended')",
          "default": "active"
        }
      ]
    },
    {
      "name": "orders",
      "fields": [
        {
          "name": "id",
          "type": "INT",
          "primaryKey": true,
          "autoIncrement": true
        },
        {
          "name": "user_id",
          "type": "INT",
          "foreignKey": {
            "refTable": "users",
            "refField": "id"
          },
          "nullable": false
        },
        {
          "name": "status",
          "type": "ENUM('pending','completed','cancelled')",
          "default": "pending"
        },
        {
          "name": "total_amount",
          "type": "DECIMAL(10,2)",
          "nullable": false
        },
        {
          "name": "created_at",
          "type": "TIMESTAMP",
          "default": "CURRENT_TIMESTAMP"
        }
      ]
    }
  ]
}
```

## 输出格式

### 1. 符合条件的测试数据 (Matching Data)

```sql
-- ============================================
-- 多表关联测试数据集 - 符合条件的数据
-- ============================================

-- 测试场景: TC_RELATION_001 - 完整的多表关联场景
-- 说明: 创建活跃用户和已完成的订单
-- 预期结果: 查询能正确关联和返回所有相关数据

-- 第1步: 插入基础数据-用户表
INSERT INTO users (id, username, status) 
VALUES 
  (1, 'alice_active', 'active'),
  (2, 'bob_active', 'active');

-- 第2步: 插入关联数据-订单表(满足JOIN条件和WHERE条件)
INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES 
  (1, 1, 'completed', 150.50, '2024-01-15'),
  (2, 1, 'completed', 200.00, '2024-01-16'),
  (3, 2, 'completed', 89.99, '2024-02-01');

-- 预期查询结果:
-- 返回3条记录,正确关联用户和订单


-- ============================================
-- 测试场景: TC_RELATION_002 - 边界场景-最小金额订单
-- ============================================

INSERT INTO users (id, username, status) 
VALUES (3, 'charlie_active', 'active');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES (4, 3, 'completed', 0.01, '2024-03-01');

-- 预期: 能正确返回最小金额的订单


-- ============================================
-- 测试场景: TC_RELATION_003 - 大金额订单
-- ============================================

INSERT INTO users (id, username, status) 
VALUES (4, 'diana_active', 'active');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES (5, 4, 'completed', 9999.99, '2024-03-15');

-- 预期: 能正确处理大金额数据


-- ============================================
-- 测试场景: TC_RELATION_004 - 多个订单的单个用户
-- ============================================

INSERT INTO users (id, username, status) 
VALUES (5, 'eve_active', 'active');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES 
  (6, 5, 'completed', 100.00, '2024-02-01'),
  (7, 5, 'completed', 150.00, '2024-02-02'),
  (8, 5, 'completed', 200.00, '2024-02-03');

-- 预期: 返回正确的多行结果集
```

### 2. 不符合条件的测试数据 (Non-matching Data)

```sql
-- ============================================
-- 多表关联测试数据集 - 不符合条件的数据(异常场景)
-- ============================================

-- 测试场景: TC_RELATION_EXC_001 - 用户状态不满足WHERE条件
-- 说明: inactive用户不应该被查询返回
-- 预期结果: 查询不返回此用户的数据

INSERT INTO users (id, username, status) 
VALUES (10, 'frank_inactive', 'inactive');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES (10, 10, 'completed', 100.00, '2024-01-15');

-- 预期: 用户数据不出现在查询结果中


-- ============================================
-- 测试场景: TC_RELATION_EXC_002 - 订单状态不满足JOIN条件
-- ============================================

INSERT INTO users (id, username, status) 
VALUES (11, 'grace_active', 'active');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES 
  (11, 11, 'pending', 100.00, '2024-01-15'),
  (12, 11, 'cancelled', 200.00, '2024-01-16');

-- 预期: LEFT JOIN时订单部分为NULL


-- ============================================
-- 测试场景: TC_RELATION_EXC_003 - 订单金额不满足WHERE条件
-- ============================================

INSERT INTO users (id, username, status) 
VALUES (12, 'henry_active', 'active');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES 
  (13, 12, 'completed', 0.00, '2024-01-15'),
  (14, 12, 'completed', -10.00, '2024-01-16');

-- 预期: 这些订单不被返回(WHERE total_amount > 0)


-- ============================================
-- 测试场景: TC_RELATION_EXC_004 - 订单日期不满足WHERE条件
-- ============================================

INSERT INTO users (id, username, status) 
VALUES (13, 'iris_active', 'active');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES 
  (15, 13, 'completed', 100.00, '2023-12-31'),
  (16, 13, 'completed', 100.00, '2020-01-01');

-- 预期: 这些订单不被返回(日期太早)


-- ============================================
-- 测试场景: TC_RELATION_EXC_005 - 边界异常-负数金额
-- ============================================

INSERT INTO users (id, username, status) 
VALUES (14, 'jack_active', 'active');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES (17, 14, 'completed', -50.00, '2024-01-15');

-- 预期: 被WHERE条件过滤(total_amount > 0)


-- ============================================
-- 测试场景: TC_RELATION_EXC_006 - 多个异常条件组合
-- ============================================

INSERT INTO users (id, username, status) 
VALUES (15, 'kelly_suspended', 'suspended');

INSERT INTO orders (id, user_id, status, total_amount, created_at) 
VALUES (18, 15, 'pending', 0.00, '2023-12-31');

-- 预期: 同时违反多个条件,数据不返回
```

### 3. 结构化输出

```json
{
  "testDataSuite": {
    "queryId": "QUERY_001",
    "totalTestCases": 12,
    "matchingCases": {
      "count": 6,
      "description": "符合关联条件和查询约束的数据",
      "cases": [
        {
          "caseId": "TC_RELATION_001",
          "scenario": "完整的多表关联场景",
          "insertSequence": [
            {
              "table": "users",
              "sql": "INSERT INTO users (id, username, status) VALUES (1, 'alice_active', 'active')",
              "order": 1
            },
            {
              "table": "orders",
              "sql": "INSERT INTO orders (id, user_id, status, total_amount, created_at) VALUES (1, 1, 'completed', 150.50, '2024-01-15')",
              "order": 2
            }
          ],
          "expectedResult": "MATCH",
          "expectedRows": 1,
          "constraintsMetBy": [
            "u.status = 'active'",
            "o.status = 'completed'",
            "o.total_amount > 0",
            "o.created_at >= '2024-01-01'"
          ]
        }
      ]
    },
    "nonMatchingCases": {
      "count": 6,
      "description": "不符合关联条件或违反查询约束的数据",
      "cases": [
        {
          "caseId": "TC_RELATION_EXC_001",
          "scenario": "用户状态不满足WHERE条件",
          "insertSequence": [
            {
              "table": "users",
              "sql": "INSERT INTO users (id, username, status) VALUES (10, 'frank_inactive', 'inactive')"
            }
          ],
          "expectedResult": "NOT_MATCH",
          "violatedConstraints": ["u.status = 'active'"]
        }
      ]
    },
    "coverage": {
      "joinConditions": "100%",
      "whereConstraints": "100%",
      "boundaryValues": true,
      "negativeScenarios": true
    }
  }
}
```

## 生成规则

### 1. 提取关联规则
- **解析JOIN条件**: 识别INNER JOIN、LEFT JOIN、RIGHT JOIN、FULL OUTER JOIN
- **提取ON条件**: 分析外键关系和关联过滤条件
- **标识关键字段**: 识别用于关联的主键、外键、索引字段

### 2. 符合条件的数据生成 (Matching)
- 满足所有JOIN条件
- 满足所有WHERE约束条件
- 按正确的插入顺序生成SQL(父表→子表)
- 生成INSERT序列,确保外键完整性

### 3. 不符合条件的数据生成 (Non-matching)
- 违反WHERE约束条件
- 违反JOIN条件
- 外键关联异常
- 边界异常

### 4. 插入顺序策略
- 主表优先(base table)
- 从表次序(join table)
- 遵循外键约束顺序

## 使用流程

1. **解析查询SQL** - 提取表关系、JOIN条件、WHERE约束
2. **分析表结构** - 获取字段类型、约束、外键关系
3. **生成数据分类** - 符合条件 vs 不符合条件
4. **确定插入顺序** - 根据外键依赖关系排序
5. **生成SQL语句** - 创建INSERT脚本
6. **输出结果** - SQL脚本 + 结构化元数据
