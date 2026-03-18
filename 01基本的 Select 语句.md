# 1. SQL 概述

## 1.2 SQL 的分类

- DDL：数据定义语言。`create`、`alter`、`drop`、`rename`、`truncate`
- DML：数据操作语言。`insert`、`delete`、`update`、`select`
- DCL：数据控制语言。`commit`、`rollback`、`savepoint`、`grant`、`revoke`

也有分为 5 类的

# 2. SQL 语言的规则和规范

## 2.1 基本规则

- 可以是一行或多行
- 一个命令以 `;`、`\g`、`\G` 结束
- 关键字不能被缩写和分行
- 标点符号
  - 日字符串和日期时间类型可以用 `''（单引号）` 表示
  - 列的别名，尽量用 `""（双引号）`，而且不建议省略 `as`

## 2.2 SQL 大小写规范

- 在 win 上是不敏感的（包括库名、表名等）
- 在 linux 上关键字、函数名、列名、字段名、列的别名、字段的别名不敏感，但是库名、表明名、表别名这些是敏感的
- 推荐规范
  - 数据库名、表名、字段名、字段别名都小写
  - SQL 关键字、函数名、绑定变量都大写

## 2.3 注释

`#`：单行注释
`/* */`：多行注释
`-- `：单行注释，注意有一个空格

## 2.4 命名的规则

- 库名、表名不超过 30 个字符，变量名不超过 29 个
- 只能在 `A-Z`，`a-z`,`0-9`,`_` 中选择组合
- 不要有空格
- 库不能同名，库中表不能同名、表中字段不能重名
- 字段不要取关键字和保留字，一定取的话，用 ` 引起来
- 宝石字段和类型的一致性（例如两个表之间的同一个字段应该是同一个类型）

# 3. 基本的 SELECT 语句

## 3.1 SELECT

```sql
# 这些都是可以执行的语句
SELECT 1;
SELECT 9/2;
```

## 3.2 SELECT ... FROM ...

```sql
# SELECT 字段 FROM 表;
SELECT * FROM jobs;

# SELECCT 字段,字段... FROM 表;
SELECT first_name,last_name FROM employees;
```

## 3.3 字段的别名

```sql
# SELECCT 字段 别名 FROM 表;
SELECT first_name fir From employees;

# SELECCT 字段 AS 别名 FROM 表;
SELECT first_name AS fir From employees;

# SELECCT 字段 "别名" FROM 表;
# 如果别名本身就有空格的时候就是用这个
SELECT first_name "first name" From employees;
SELECT salary * 12 "salary for year" FROM employees;
SELECT CONCAT(last_name, ' ', first_name)  "name", salary * 12 "salary for year" FROM employees;
```

## 3.4 去除重复行

使用 `DISTINCT` 关键字，可以出去重复行

```sql
SELECT DISINCT 字段 FROM 表;
SELECT DISTINCT department_id FROM employees;
```

## 3.5 空值参与运算

对 `null` 进行特殊处理
有的时候，虽然数据库中存储的是 `null`，但是我们在运算的时候要对其做特殊处理，将其当成一个有用的值

```sql
# IFNULL(字段, 值)
SELECT CONCAT(last_name, ' ', first_name) AS "姓名", salary AS "月薪", salary * (1 + IFNULL(commission_pct, 0)* 12) AS "年工资"
  FROM employees;
# 在这里 commission_pct 的值可能是 null，如果不使用 `IFNULL()` 的话，年工资有些计算出来会为 null，这明显是错的
```

## 3.6 着重符

有些表名字段名会和关键字或保留字相同，这个时候就可以使用 `` 将其包裹起来，但是最好的做法是避免命名的时候使用这个关键字

```sql
SELECT * FROM `ORDER`;
# ORDER 是关键字，不用 `` 会报错
```

## 3.7 查询常数

```sql
# SELECT '常量' FROM 表;
SELECT '常量1', first_name FROM employees;
# 查询回来的结果中其中一列名为“常量1”，值也是“常量1”
```

# 4 显示表的结构

```sql
DESCRIBE employees;

DESC employees;
```

# 5 过滤数据（WHERE）

查询满足某些条件的数据
**`WHERE` 后面的结果有可能是 `true`、`false`、`null`，只返回结果为 `true` 的**
**注意别名不能在 WHERE 中使用，但是可以在 ORDER BY 中使用**

```sql
# SELECT 字段 FROM 表 WHERE 条件;
SELECT first_name from employees WHERE last_name = 'King';
# WHERE 一定要紧挨着 FROM
```

# 6 引号的使用

1. 数据值：永远用 单引号 ' '
2. 列名/表名：平时不加引号。如果名字里有空格或者是保留字，用 反引号 \` \`
3. 别名（AS后面）：为了美观和标准，用 双引号 " "，更符合迁移标准，但是在 MySQL 中习惯使用反引号
