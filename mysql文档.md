## ssh登录mysql

```sh
mysql -u [用户名] -p
mysql -u root -p

```

```sql
1、DDL操作之数据库操作
--查看所有数据库
show databases;
--创建数据库
create database mydb1;
create database if not exists mydb1;
--选择使用哪一个数据库
use mydb1;
--删除数据库
drop database mydb1;
drop database if exists mydb1;
--修改数据库编码
alter database mydb1 character set utf8;
```

## 一、DDL 数据库操作

### 1、数据库操作

```sql
-- 查看所有数据库
show databases;
-- 创建数据库
create database if not exists mydb1 charset=utf8;
create database [if not exists] mydb1 [charset=utf8];
-- 使用数据库
use mydb1;
-- 查看当前数据库的所有表名称
show tables;
-- 查看指定某个表的创建语句
show create table 表名;
-- 查看表结构
desc 表名;
-- 删除数据库
drop database [if exists] mydb1;
-- 修改数据库编码
alter database mydb1 character set utf8;
```

### 2、表结构操作

#### a. 新建表

```sql
create table if not exists student(
  sid int,  -- 字段名1 类型[(宽度)] [约束条件] [comment '字段说明']
  name varchar(20),
  birth date,
  score double
);  -- )[表的一些设置];
```

##### 1）数值类型

```sql
create table if not exists student(
  sid int unsigned, -- unsigned 表示无符号
  sid tinyint unsigned, -- unsigned 表示无符号
);
```

| 类型           | 大小    | 范围（有符号）                                               | 范围（无符号）                                               | 用途           |
| -------------- | ------- | ------------------------------------------------------------ | :----------------------------------------------------------- | -------------- |
| TINYINT        | 1 byte  | (-128，127)                                                  | (0，255)                                                     | 小整数值       |
| SMALLINT       | 2 bytes | (-32 768，32 767)                                            | (0，65 535)                                                  | 大整数值       |
| MEDIUMINT      | 3 bytes | (-8 388 608，8 388 607)                                      | (0，16 777 215)                                              | 大整数值       |
| INT 或 INTEGER | 4 bytes | (-2 147 483 648，2 147 483 647)                              | (0，4 294 967 295)                                           | 大整数值       |
| BIGINT         | 8 bytes | (-9,223,372,036,854,775,808，9 223 372 036 854 775 807)      | (0，18 446 744 073 709 551 615)                              | 极大整数值     |
| FLOAT          | 4 bytes | (-3.402 823 466 E+38，3.402 823 466 351 E+38)                | 0，(1.175 494 351 E-38，3.402 823 466 E+38)                  | 单精度浮点数值 |
| DOUBLE         | 8 bytes | (-1.797 693 134 862 315 7 E+308，1.797 693 134 862 315 7 E+308) | 0，(2.225 073 858 507 201 4 E-308，1.797 693 134 862 315 7 E+308) | 双精度浮点数值 |
| DECIMAL        |         | 依赖于 M 和 D 的值                                           | 依赖于 M 和 D 的值                                           | 小数值         |

```sql
decimal(5,2) --> 123.45
```

##### 2）字符串类型

| 类型       | 大小                    | 用途                            |
| ---------- | ----------------------- | ------------------------------- |
| CHAR       | 0 - 255 bytes           | 定长字符串                      |
| VARCHAR    | 0 - 65535 bytes         | 变长字符串                      |
| TINYBLOB   | 0 - 255 bytes           | 不超过 255 个字符的二进制字符串 |
| TINYTEXT   | 0 - 255 bytes           | 短文本字符串                    |
| BLOB       | 0 - 65535 bytes         | 二进制形式的长文本数据          |
| TEXT       | 0 - 65535 bytes         | 长文本数据                      |
| MEDIUMBLOB | 0 - 16 777 215 bytes    | 二进制形式的中等长度文本数据    |
| MEDIUMTEXT | 0 - 16 777 215 bytes    | 中等长度文本数据                |
| LONGBLOB   | 0 - 4 294 967 295 bytes | 二进制形式的极大文本数据        |
| LONGTEXT   | 0 - 4 294 967 295 bytes | 极大文本数据                    |

##### 3）日期类型

| 类型      | 大小（bytes） | 范围                                                         | 格式                | 用途                     |
| --------- | ------------- | ------------------------------------------------------------ | ------------------- | ------------------------ |
| DATE      | 3             | 1000-01-01/9999-12-31                                        | YYYY-MM-DD          | 日期值                   |
| TIME      | 3             | '-838:59:59'/'838:59:59'                                     | HH:MM:SS            | 时间值或持续时间         |
| YEAR      | 1             | 1901/2155                                                    | YYYY                | 年份值                   |
| DATETIME  | 8             | 1000-01-01 00:00:00/9999-12-31 23:59:59                      | YYYY-MM-DD HH:MM:SS | 混合日期和时间值         |
| TIMESTAMP | 4             | 1970-01-01 00:00:00/2038结束时间是第 2147483647 秒，北京时间 2038-1-19 11:14:07，格林尼治时间 2038 年 1 月 19 日 凌晨 03:14:07 | YYYYMMDD HHMMSS     | 混合日期和时间值，时间戳 |

#### b. 修改表：添加列

```sql
alter table 表名 add 列名 类型(长度) [约束];
alter table student add dept varchar(20);
```

#### c. 修改列名和类型

```sql
alter table 表名 change 旧列名 新列名 类型(长度) 约束;
alter table student change dept department varchar(20);
alter table student change department department varchar(30);
```

#### d. 修改表：删除列

```sql
alter table 表名 drop 列名;
alter table student drop department;
```

#### e. 修改表名

```sql
rename table 表名 to 新表名;
rename table student to stu;
```

#### f. 删除表

```sql
drop table 表名;
```

## 二、DML 数据表操作

### 1、数据的插入

- 法1

```sql
-- 格式：
insert into 表 (列名1,列名2,列名3...) values (值1,值2,值3...); //向表中在指定列插入值，一一对应

-- 案例：
insert into student (sid, name, gender, age, birth, address, score)
values(1001, "张三", "男", 18, "2001-12-23", "北京", 85.5);

insert into student (sid, name, gender, age, birth, address, score)
values
(1002, "李四", "男", 18, "2001-12-23", "北京", 85.5),
(1003, "小五", "男", 18, "2001-12-23", "北京", 85.5);

insert into student (sid) values(1004);

```

- 法2

```sql
-- 格式：
insert into 表 values (值1,值2,值3...); //向表中插入所有列

-- 案例：
insert into student values(1006, "张六", "男", 18, "2001-12-23", "北京", 85.5);

insert into student values
(1005, "李四", "男", 18, "2001-12-23", "北京", 85.5),
(1006, "小五", "男", 18, "2001-12-23", "北京", 85.5);
```

### 2、数据修改

```sql
-- 格式：
update 表名 set 字段名=值,字段名=值...;
update 表名 set 字段名=值,字段名=值... where 条件;

-- 案例：
-- 1、将所有学生的地址修改为重庆
update student set address = "重庆";

-- 2、将id为1004的学生的地址修改为北京
update student set address = "北京" where sid = 1004;
update student set address = "上海" where sid > 1004;

-- 3、将id为1005的学生的地址修改为北京，成绩修改为100
update student set address="上海",score=100 where sid=1005;
-- 把成绩再加上100
update student set address="上海",score=score + 100 where sid=1005;
```

### 3、数据删除

```sql
-- 格式：
delete from 表名 [where 条件];
truncate table 表名 或者 truncate 表名

-- 案例：
-- 1、删除sid为1004的学生数据
delete from student where sid = 1004;

-- 2、删除表所有数据
delete from student;

-- 3、清空表数据
truncate table student;
truncate student;  -- table可省略
-- 注意：delete和truncate原理不同，delete只删除内容，而truncate类似于drop table ，可以理解为是将整个表删除，然后再创建该表；
```

## 三、约束

```sql
-- 主键约束(primary key) PK
每个表只允许一个主键，可以多列联合成为一个主键，【非空 + 唯一】
-- 自增长约束(auto_increment)
针对于[主键约束]的附加功能
-- 非空约束(not null)
-- 唯一性约束(unique)
-- 默认约束(default)
-- 零填充约束(zerofill)
-- 外键约束(foreign key) FK
```

### 1、主键约束(primary key) 

- 单列主键

```sql
-- 创建单列主键有两种方法：
-- 方法一
create table emp1(
  eid int primary key, -- <字段名> <数据类型> primary key
  name varchar(20),
  deptid int,
  salary double
);

-- 方法二
create table emp2(
eid int,
name varchar(20),
deptid int,
salary double,
constraint pk1 primary key(id)  -- [constraint <约束名>] primary key [字段名]
); 
  -- [constraint pk1] 可以省略
```

- 多列主键（联合主键）

```sql
create table emp3(
  name varchar(20),
  deptid int,
  salary double,
  constraint pk2 primary key(name,deptid)  -- name 和 deptid 联合作为主键
);
  -- [constraint pk2] 可以省略
  -- 联合主键的每一列，不能为空null
```

- 修改表结构添加主键

```sql
create table emp4(
  eid int,
  name varchar(20),
  salary double
);
-- 添加主键
alter table emp4 add primary key (eid);
```

```sql
create table emp5(
  eid int,
  name varchar(20),
  deptID int,
  salary double
);
-- 添加主键
alter table emp5 add primary key (eid, deptID);
```

- 删除主键约束

```sql
-- 删除单列主键
alter table emp1 drop primary key;
-- 删除联合主键
alter table emp5 drop primary key;
```

### 2、自增长约束(auto_increment)

- 通过添加`auto_increment`属性实现主键自增长，由数据库系统根据定义自动赋值
- 这个是主键的专有约束

```sql
create table t_user1(
    id int primary key auto_increment,
    name varchar(20)
);
-- 默认情况，auto_increment初始值为1，每新增一条记录，字段值自动加1
-- 一个表中只能有一个字段使用 auto_increment约束，且该字段必须有唯一索引，以避免序号重复（即为主键或主键的一部分）。
-- auto_increment约束的字段必须具备 NOT NULL 属性。
-- auto_increment约束的字段只能是整数类型（TINYINT、SMALLINT、INT、BIGINT 等。
-- auto_increment约束字段的最大值受该字段的数据类型约束，如果达到上限，auto_increment就会失效。
```

```sql
insert into t_user1 values(null,'张三');
insert into t_user1(name) values('张三');

insert into t_user1 values(5,'张三');  -- 指定id，在不冲突情况下可写入
```

- 指定自增字段初始值(auto_increment=100)

```sql
-- 方式1，创建表时指定
create table t_user2 (
	id int primary key auto_increment,
	name varchar(20)
)auto_increment=100;

-- 方式2，创建表之后指定
create table t_user3 (
	id int primary key auto_increment,
	name varchar(20)
);
alter table t_user3 auto_increment=100;
```

- `delete`和`truncate`在删除后自增列的变化

```sql
-- delete数据之后自动增长的值被保留，继续添加数据会从上一个断点开始
delete from t_user2;
-- truncate数据之后自动增长从1开始(就算指定了自增字段初始值，也会从1开始，等于重新建表)
truncate t_user2;
```

### 3、非空约束(not null)

- 添加非空约束

```sql
方式1：<字段名><数据类型> not null;
方式2：alter table 表名 modify 字段 类型not null;

-- 方式1，创建表时指定
create table t_user6 (
    id int,
    name varchar(20) not null,
    address varchar(20) not null
);

-- 方式2，创建表之后指定
create table t_user7 (
    id int,
    name varchar(20), -- 指定非空约束
    address varchar(20) -- 指定非空约束
);
alter table t_user7 modify name varchar(20) not null;
alter table t_user7 modify address varchar(20) not null;
```

- 删除非空约束

```sql
-- alter table 表名 modify 字段类型
alter table t_user7 modify name varchar(20);
alter table t_user7 modify address varchar(20);
```

### 4、唯一约束(unique) 

- 添加唯一约束

```sql
-- 方式1，创建表时指定
方式1：<字段名> <数据类型> unique

create table t_user8 (
    id int,
    name varchar(20),
    phone_number varchar(20) unique -- 指定唯一约束
);
```

```sql
-- 方式2，创建表后指定
方式2： alter table 表名 add constraint 约束名 unique(列);

create table t_user9 (
    id int,
    name varchar(20),
    phone_number varchar(20) -- 指定唯一约束
);
alter table t_user9 add constraint unique_ph unique(phone_number);  -- 指定<唯一约束名>：unique_ph
alter table t_user9 add unique(phone_number);  -- 不指定<唯一约束名>
```

- 注意

```sql
-- 插入数据
insert into t_user8 values(1001,'张三',138);
insert into t_user8 values(1002,'张三',139);
insert into t_user8 values(1003,'张三',NULL);
insert into t_user8 values(1004,'张三',NULL);  -- 在mysql中，NULL和任何值都不相同，甚至和自己都不相同，所以不报【字段重复】的错误
```

- 删除唯一约束

```sql
-- alter table <表名> drop index <唯一约束名>;
alter table t_user9 drop index unique_ph;
-- 如果没指定<唯一约束名>，则写入<字段名>
alter table t_user9 drop index phone_number;
```

### 5、默认约束(default)

- 添加默认约束

```sql
-- 方法1，创建表时指定
create table t_user10 (
	id int,
	name varchar(20),
    address varchar(20) default '北京'
);
-- 插入数据
insert into t_user10(id,name) values(1001,'张三');
insert into t_user10(id,name,address) values(1001,'张三','上海');
insert into t_user10 values(1001,'张三', null);
-- 表中数据
1001	张三	北京
1001	张三	上海
1001	张三	null
```

```sql
-- 方法2，创建表后指定
create table t_user11 (
	id int,
	name varchar(20),
	address varchar(20)
);
alter table t_user11 modify address varchar(20) default '深圳';
-- 插入数据
insert into t_user11(id,name) values(1001,'张三');
insert into t_user11(id,name,address) values(1001,'张三','上海');
insert into t_user11 values(1001,'张三', null);
-- 表中数据
1001	张三	深圳
1001	张三	上海
1001	张三	null
```

- 删除默认约束(default null)

```sql
alter table t_user11 modify address varchar(20) default null;
```

### 6、零填充约束(zerofill)

1、插入数据时，当该字段的值的长度小于定义的长度时，会在该值的前面补上相应的0
2、zerofill默认为int(10)
3、当使用zerofill 时，默认会自动加unsigned（无符号）属性，使用unsigned属性后，数值范围是原值的2倍，例如，有符号为-128~+127，无符号为0~256。

- 添加零填充约束

```sql
create table t_user12 (
    id int zerofill , -- 零填充约束，默认为int(10)，会自动加unsigned（无符号）属性
    name varchar(20)
);

insert into t_user12 values(123, 'asd');
insert into t_user12 values(-11, 'asd');  -- 会报错，超出正整数范围

-- 表数据
0000000123	asd  -- id长度为10

```

- 删除零填充约束

```sql
alter table t_user12 modify id int;  -- 变回默认int 普通类型
alter table t_user12 modify id int(6) ZEROFILL;  -- 或修改成6位长度
```

> 注意：这个填充**只是显示上的效果**，实际存储中没有前导 0。
>
> 作用和意义：统一格式显示、避免字符串处理、排序兼容性。
>
> `ZEROFILL` 从 MySQL 8.0 开始被标记为**不推荐使用（Deprecated）**，将来可能被移除。



## 四、DQL 数据查询

```sql
-- 语法
select
[all|distinct]
<目标列的表达式1> [别名],
<目标列的表达式2> [别名]...
from <表名或视图名> [别名],<表名或视图名> [别名]...
[where<条件表达式>]
[group by <列名>
[having <条件表达式>]]
[order by <列名> [asc|desc]]
[limit <数字或者列表>];

-- 简化
select *| 列名 from 表 where 条件
```

### 1、简单查询

- 1.查询所有的商品

```sql
SELECT * FROM product;
```

- 2.查询商品名和商品价格

```sql
SELECT pname,price FROM product;
```

- 3.别名查询，使用的关键字是as（as可以省略的）

```sql
-- 3.1表别名:
SELECT * FROM product as p;
SELECT * FROM product p;
	-- 意义：当多表查询时起简化作用
    SELECT product.id,product.id FROM product, user;
    SELECT p.id,u.id FROM product p, user u;
-- 3.2列别名：
SELECT pname as '商品名',price as '商品价格' from product; -- 表数据显示as的别名。
```

- 4.去掉重复值

```sql
SELECT DISTINCT price FROM product;
SELECT DISTINCT * FROM product; -- 表中所有列都重复，会去重。
```

- 5.查询结果是表达式（运算查询）

```sql
-- 将所有商品的价格+10元进行显示
SELECT pname,price+10 as new_price FROM product;
```

### 2、运算符

> 通过MySQL运算符进行运算，就可以获取到表结构以外的另一种数据。

```sql
-- MySQL支持4种运算符
-- 1、算术运算符
-- 2、比较运算符
-- 3、逻辑运算符
-- 4、位运算符
```

- 算术运算符

> ```sql
> -- 【+】【-】【*】
> -- 【/】除，返回商
> -- 【%】求余，返回余数
> ```
>

- 比较运算符

> | 比较运算符        | 说明                                                         |
> | ----------------- | :----------------------------------------------------------- |
> | =                 | 等于                                                         |
> | < 和 <=           | 小于和小于等于                                               |
> | > 和 >=           | 大于和大于等于                                               |
> | <=>               | 安全的等于，两个操作码均为 NULL 时，其所得值为 1；而当一个操作码为 NULL 时，其所得值为 0 |
> | <> 或 !=          | 不等于                                                       |
> | IS NULL 或 ISNULL | 判断一个值是否为 NULL                                        |
> | IS NOT NULL       | 判断一个值是否不为 NULL                                      |
> | LEAST             | 当有两个或多个参数时，返回最小值                             |
> | GREATEST          | 当有两个或多个参数时，返回最大值                             |
> | BETWEEN AND       | 判断一个值是否落在两个值之间                                 |
> | IN                | 判断一个值是 IN 列表中的任意一个值                           |
> | NOT IN            | 判断一个值不是 IN 列表中的任意一个值                         |
> | LIKE              | 通配符匹配【只适合简单查询，速度快】【%，_】                 |
> | REGEXP            | 正则表达式匹配【复杂查询，速度较慢】                         |
>

- 逻辑运算符

> | 逻辑运算符   | 说明     |
> | ------------ | -------- |
> | NOT 或者！   | 逻辑非   |
> | AND 或者 &&  | 逻辑与   |
> | OR 或者 \|\| | 逻辑或   |
> | XOR          | 逻辑异或 |

- 位运算符（了解即可）

> 位运算符是在二进制数上进行计算的运算符。位运算会先将操作数变成二进制数，进行位运算。然后再将计算结果从二进制数变回十进制数。
>
> | 位运算符 | 说明                   |
> | -------- | ---------------------- |
> | \|       | 按位或                 |
> | &        | 按位与                 |
> | ^        | 按位异或               |
> | <<       | 按位左移               |
> | >>       | 按位右移               |
> | ~        | 按位取反，反转所有比特 |

### 3、运算符操作

#### （1）算数运算符

```sql
select 6 + 2;
select 6 - 2;
select 6 * 2;
select 6 / 2;
select 6 % 2;
-- 将每件商品的价格加10
select name,price + 10 as new_price from product;
-- 将所有商品的价格上调10%
select pname,price * 1.1 as new_price from product;
```

#### （2）条件查询

```sql
-- 查询商品名称为“海尔洗衣机”的商品所有信息：
SELECT * FROM product WHERE pname='海尔洗衣机';
-- 查询价格为800商品
SELECT * FROM product WHERE price=800;
-- 查询价格不是800的所有商品
SELECT * FROM product WHERE price!=800;
SELECT * FROM product WHERE price<>800;
SELECT * FROM product WHERE NOT(price=800);
-- 查询商品价格大于60元的所有商品信息
SELECT * FROM product WHERE price>=60;
-- 查询商品价格在200到1000之间所有商品
SELECT * FROM product WHERE price BETWEEN 200 AND 1000;
SELECT * FROM product WHERE price >= 200 AND price <= 1000;
SELECT * FROM product WHERE price >= 200 && price <= 1000;
-- 查询商品价格是200或800的所有商品
SELECT * FROM product WHERE price IN(200,800);
SELECT * FROM product WHERE price=200 OR price=800;
SELECT * FROM product WHERE price=200 || price=800;
-- 查询含有‘裤'字的所有商品
SELECT * FROM product WHERE pname LIKE '%裤%'; -- %用来匹配任意字符
-- 查询以'海'开头的所有商品
SELECT * FROM product WHERE pname LIKE '海%';
-- 查询第二个字为'蔻'的所有商品
SELECT * FROM product WHERE pname LIKE '_蔻%'; -- 下划线匹配单个字符
-- 查询category_id为null的商品
SELECT * FROM product WHERE category_id IS NULL;
SELECT * FROM product WHERE category_id = NULL; -- 错误示范：这个不能查询出数据
-- 查询category_id不为null分类的商品
SELECT * FROM product WHERE category_id IS NOT NULL;
```

| 关键字   | 用途                                         | 示例              | 是否通用              |
| -------- | -------------------------------------------- | ----------------- | --------------------- |
| `NOT`    | 对任意布尔条件取反                           | `NOT (age > 18)`  | ✅                     |
| `IS NOT` | 判断值是否不为某种状态（主要是 NULL/布尔值） | `age IS NOT NULL` | ❌（只能用在特定场景） |

- 求最大值、最小值函数

```sql
-- 使用least求最小值
SELECT LEAST(10,5,20);
SELECT LEAST(10,5,20) as small_number;
5
SELECT LEAST(10,NULL,20) as small_number;
NULL  -- 有个值为null，则不会进行比较，直接返回null

-- 使用greatest求最大值
SELECT GREATEST(10,20,30)
30
SELECT GREATEST(10,NULL,30)
NULL  -- 有个值为null，则不会进行比较，直接返回null

```

#### （3）位运算符（了解）

```sql
select 3&5; -- 位与
1  -- 结果
0011
0101
--------
0001

select 3|5; -- 位或
7  -- 结果
0011
0101
--------
0111

select 3^5; -- 位异或
6  -- 结果
0011
0101
--------
0110

select 3<<1; -- 位左移
6  -- 结果
0011  >> 0110

select 3>>1; -- 位右移
1  -- 结果
0011  >> 0001

select ~3; -- 位取反
18446744073709551612  -- 结果
00000000000011 ~ 11111111111100

```

### 4、排序查询(order by [asc | desc] )

```sql
select
字段名1，字段名2，……
from 表名
order by 字段名1 [asc|desc]，字段名2[asc|desc]……

-- 上面查询，优先排[字段名1]，[字段名1]相同情况下再排[字段名2]
```

> 1.asc升序(默认)，desc降序
> 2.order by用于子句中可以支持单个字段，多个字段，表达式，函数，别名
> 3.order by子句，放在查询语句的最后面。LIMIT子句除外

```sql
-- 1.使用价格排序(降序)
select * from product order by price desc;
-- 2.在价格排序(降序)的基础上，以分类排序(降序)
select * from product order by price desc, category_id desc;
-- 3.只显示商品的价格(去重复)，并排序(降序)
select distinct price from product order by price desc;
```

### 5、聚合查询

#### （1）聚合查询操作

| 聚合函数 | 作用                                                         |
| -------- | ------------------------------------------------------------ |
| count()  | 统计指定列不为 NULL 的记录行数；                             |
| sum()    | 计算指定列的数值和，如果指定列类型不是数值类型，那么计算结果为 0 |
| max()    | 计算指定列的最大值，如果指定列是字符串类型，那么使用字符串排序运算； |
| min()    | 计算指定列的最小值，如果指定列是字符串类型，那么使用字符串排序运算； |
| avg()    | 计算指定列的平均值，如果指定列类型不是数值类型，那么计算结果为 0 |

```sql
-- 1 查询商品的总条数
select count(*) from product;
select count(pid) from product;
-- 2 查询价格大于200商品的总条数
SELECT count(*) FROM product WHERE price > 200;
-- 3 查询分类为'c001'的所有商品的价格总和
SELECT SUM(price) FROM product WHERE category_id = 'c001';
-- 4 查询商品的最大价格
SELECT MAX(price) FROM product;
-- 5 查询商品的最小价格
SELECT MIN(price) FROM product;
-- 6 查询分类为'c002'所有商品的平均价格
SELECT AVG(price) FROM product WHERE category_id = 'c002';
```

#### （2）NULL值的处理

- 1、count函数，对null值的处理
  如果count函数的参数为星号（*），则统计所有记录的个数。而如果参数为某字段，不统计含null值的记录个数。
  
- 2、sum和avg函数，对null值的处理
  这两个函数忽略null值的存在，就好像该条记录不存在一样。

- 3、max和min函数，对null值的处理
  max和min两个函数同样忽略null值的存在。

### 6、分组查询(group by)

```sql
select 字段1,字段2… from 表名 group by 分组字段 having 分组条件;
```

```sql
-- 1 统计各个分类商品的个数
select category_id,count(*) from product group by category_id;
-- 如果要进行分组的话，则SELECT子句之后，只能出现分组的字段和统计函数，其他的字段不能出现：
```

#### （1）分组之后的条件筛选(having)

- 分组之后对统计结果进行筛选的话必须使用having，不能使用where
- where子句用来筛选 FROM 子句中指定的操作所产生的行
- group by 子句用来分组 WHERE 子句的输出。
- having 子句用来从分组的结果中筛选行

```sql
select 字段1,字段2… 
from 表名 
where <条件表达式>
group by 分组字段 
having 分组筛选条件;
```

```sql
-- 2.统计各个分类商品的个数,且只显示个数大于4的信息，并且按个数升序排序
select category_id,count(*) 
from product 
group by category_id 
having count(*) > 4
order by count(*);
-- SQL执行顺序: from -> group by -> count(pid) -> select -> having -> order by
--                        分组         统计       筛选列     表筛选      表排序
```

### 7、分页查询

```sql
-- 方式1-显示前n条
select 字段1，字段2... from 表明 limit n
-- 方式2-分页显示
select 字段1，字段2... from 表明 limit m,n
m: 整数，表示从第几条索引开始，计算方式 （当前页-1）*每页显示条数
n: 整数，表示查询多少条数据
```

```sql
-- 查询product表的前5条记录
select * from product limit 5;
-- 从第4条开始显示，显示5条
select * from product limit 3,5;
```

```sql
select * from product limit 0,60;        -- 第1页，显示60条数据
select * from product limit 60,60;       -- 第2页
select * from product limit 120,60;      -- 第3页
select * from product limit (n-1)*60,60; -- 第n页
```

### 8、INSERT INTO SELECT语句

（1）将一张表的数据导入到另一张表中，可以使用INSERT INTO SELECT语句 。

```sql
-- 要求目标表Table2必须存在。
-- (field1,field2,…)和(value1,value2,…)字段要一致，类型也要一致。

insert into Table2(field1,field2,…) select value1,value2,… from Table1
-- 或者：
-- Table2和Table1的列必须要一致。
insert into Table2 select * from Table1
```

```sql
-- 例子：把聚合查询的表导入到新建的表
CREATE TABLE product3(
  category_id VARCHAR(20),
  product_count DOUBLE
);

INSERT INTO product3 SELECT category_id,count(*) FROM product GROUP BY category_id;
```

 （2）将一张表的数据导入到另一张表中，方法二：SELECT INTO。

```sql
-- 要求目标表Table2不存在，因为在插入时会自动创建表Table2，并将Table1中指定字段数据复制到Table2中。
select vale1, value2 into Table2 from Table1
```



### 9、DQL 正则表达式

#### 1、介绍

MySQL通过`REGEXP`关键字支持正则表达式进行字符串匹配。

#### 2、格式

| 模式       | 描述                                                         |
| :--------- | :----------------------------------------------------------- |
| ^          | 匹配输入字符串的开始位置。                                   |
| $          | 匹配输入字符串的结束位置。                                   |
| .          | 匹配除 "\n" 之外的任何单个字符。                             |
| `[...]`      | 字符集合。匹配所包含的任意一个字符。例如，`[abc]` 可以匹配 "plain" 中的 'a'。 |
| `[^...]`     | 负值字符集合。匹配未包含的任意字符。例如，`[^abc]` 可以匹配 "plain" 中的 'p'。即：除了abc都可以匹配。 |
| p1\|p2\|p3 | 匹配 p1 或 p2 或 p3。例如，'z\|food' 能匹配 "z" 或 "food"。'(z\|f) ood' 则匹配 "zood" 或 "food"。 |

| 模式  | 描述                                                         |
| :---- | :----------------------------------------------------------- |
| *     | 匹配前面的子表达式零次或多次。例如，zo* 能匹配 "z" 以及 "zoo"。* 等价于 {0,}。 |
| +     | 匹配前面的子表达式一次或多次。例如，'zo+' 能匹配 "zo" 以及 "zoo"，但不能匹配 "z"。+ 等价于 {1,}。 |
| {n}   | n 是一个非负整数。匹配确定的 n 次。例如，'o {2}' 不能匹配 "Bob" 中的 'o'，但是能匹配 "food" 中的两个 o。 |
| {n,m} | m 和 n 均为非负整数，其中 n <= m。最少匹配 n 次且最多匹配 m 次。 |

#### 3、使用方法

```sql
-- ^ 在字符串开始处进行匹配（匹配开头是否为a）
SELECT 'abc' REGEXP '^a';  -- 1 ，即为真值，匹配成功
select * from product where pname REGEXP '^海';  -- 匹配首字“海”：“海尔冰箱”

-- $ 在字符串末尾开始匹配（匹配结尾是否为a）
SELECT 'abc' REGEXP 'a$';  -- 0
SELECT 'abc' REGEXP 'c$';  -- 1
select * from product where pname REGEXP '水$';  -- 匹配：“香奈儿神仙水”

-- . 匹配任意单个字符，可以匹配除了换行符之外的任意字符
SELECT 'abc' REGEXP '.a';  -- 0 , 【a前面没字符，false】
SELECT 'abc' REGEXP '.b';  -- 1
SELECT 'abc' REGEXP '.c';  -- 1
SELECT 'abc' REGEXP 'a.';  -- 1
SELECT 'abc' REGEXP 'a...';  -- 0 , 【a后面没有3个字符，false】
```

```sql
-- [...] 匹配括号内的任意单个字符
SELECT 'abc' REGEXP '[xyz]';  -- 0 , 【没有单个字符能匹配x|y|z】
SELECT 'abc' REGEXP '[xaz]'; -- 1 , 【a匹配上括号内的字符】

-- [^...] 注意^符合只有在[]内才是取反的意思，在别的地方都是表示开始处匹配
SELECT 'a' REGEXP '[^abc]';  -- 0 , 【a匹配不上括号取反】
SELECT 'x' REGEXP '[^abc]';  -- 1
SELECT 'abc' REGEXP '[^a]';  -- 1 , 【b、c都能匹配上】
```

```sql
-- a* (0,无穷) 匹配0个或多个a,包括空字符串。 可以作为占位符使用.有没有指定字符都可以匹配到数据
SELECT 'stab' REGEXP '.ta*b';  -- 1 , 【a可以出现0次或多次】
SELECT 'stab' REGEXP '.(ta)*b';  -- 1 , 【ta可以出现0次或多次】
SELECT 'stb' REGEXP '.ta*b';  -- 1 , 【a可以出现0次或多次】
SELECT '' REGEXP 'a*';  -- 1 , 【a可以出现0次或多次】

-- a+ (1,无穷) 匹配1个或者多个a,但是不包括空字符
SELECT 'stab' REGEXP '.ta+b';  -- 1 , 【a可以出现1次或多次】
SELECT 'stb' REGEXP '.ta+b';  -- 0 , 【a可以出现1次或多次】

-- a? (0,1) 匹配0个或者1个a
SELECT 'stb' REGEXP '.ta?b';  -- 1 , 【a可以出现0次或1次】
SELECT 'stab' REGEXP '.ta?b';  -- 1 , 【a可以出现0次或1次】
SELECT 'staab' REGEXP '.ta?b';  -- 0 , 【a可以出现0次或1次】
```

```sql
-- a1|a2 匹配a1或者a2，
SELECT 'a' REGEXP 'a|b';  -- 1 ，【匹配a或b】
SELECT 'b' REGEXP 'a|b';  -- 1 ，【匹配a或b】
SELECT 'b' REGEXP '^(a|b)';  -- 1 ，【匹配开头a或b】
SELECT 'a' REGEXP '^(a|b)';  -- 1 ，【匹配开头a或b】
SELECT 'c' REGEXP '^(a|b)';  -- 0 ，【匹配开头a或b】
```

```sql
-- a{m} 匹配m个a
SELECT 'auuuuc' REGEXP 'au{4}c';  -- 1 ，【匹配4个u】
SELECT 'auuuuc' REGEXP 'au{3}c';  -- 0 ，【匹配3个u，c排在第4个没匹配上】

-- a{m,} 匹配m个或者更多个a
SELECT 'auuuuc' REGEXP 'au{3,}c';  -- 1 ，【匹配3到无穷个u】

-- a{m,n} 匹配m到n个a,包含m和n
SELECT 'auuuuc' REGEXP 'au{3,5}c';  -- 1 ，【匹配3~5个u】
SELECT 'auuuuc' REGEXP 'au{4,5}c';  -- 1 ，【匹配4~5个u】
SELECT 'auuuuc' REGEXP 'au{5,10}c';  -- 0 ，【匹配5~10个u】
```

```sql
-- (abc) abc作为一个序列匹配，不用括号括起来都是用单个字符去匹配，如果要把多个字符作为一个整体去匹配就需要用到括号，所以括号适合上面的所有情况。
SELECT 'xababy' REGEXP 'x(abab)y';  -- 1 ，【匹配1个(abab)】
SELECT 'xababy' REGEXP 'x(ab)*y';  -- 1 ，【匹配0~无穷个(ab)】
SELECT 'xababy' REGEXP 'x(ab){1,2}y';  -- 1 ，【匹配1~2个(ab)】
```

## 六、多表操作

### 1、多表关系

#### a. 一对一关系

```sql
-- 没意义，直接合并列就行
```

#### b. 一对多关系

```sql
-- 在多的地方建立外键，指向一的一方的主键
```

> | deptno   | name   |
> | -------- | ------ |
> | **1001** | 研发部 |
> | **1002** | 销售部 |
> | **1003** | 财务部 |

> | eid   | name   | age  | dept id  |
> | ----- | ------ | ---- | -------- |
> | **1** | 乔峰   | 20   | **1001** |
> | **2** | 段誉   | 21   | **1001** |
> | **3** | 虚竹   | 23   | **1001** |
> | **4** | 阿紫   | 18   | **1002** |
> | **5** | 扫地僧 | 35   | **1002** |

#### c. 多对多关系

```sql
-- 每个人都可以选多门课，每门课都可以被多人选
-- 原则：多对多关系实现需要借助第三张中间表。中间表至少包含两个字段，将多对多的关系，拆成一对多的关系，中间表至少要有两个外键，这两个外键分别指向原来的那两张表的主键
```

> **学生表（主表）**
>
> | sid  | name   | age  |
> | ---- | ------ | ---- |
> | 1    | 小龙女 | 18   |
> | 2    | 阿紫   | 19   |
> | 3    | 周芷若 | 20   |

> **科目表（主表）**
>
> | cid  | cname |
> | ---- | ----- |
> | 1    | 语文  |
> | 2    | 数学  |
> | 3    | 英语  |

> **中间表（从表），两个外键分别指向2张表的主键**
>
> （可以在这个表新增一些功能列，例如：分数）
>
> | sid（外键列） | cid（外键列） | score（普通列） |
> | ------------- | ------------- | --------------- |
> | 1             | 1             | 75              |
> | 1             | 2             | 83              |
> | 2             | 1             | 67              |
> | 2             | 3             | 80              |
> | 3             | 2             | 90              |
> | 3             | 3             | 88              |


### 2、外键约束（一对多）

#### a. 创建外键约束（创建表）

```sql
# 首选创建一个主表
create table dept(
  deptno varchar(20) primary key, -- 部门号
  name varchar(20) -- 部门名
);

# 然后创建一个从表，并设置上外键约束
CREATE TABLE emp(
  eid VARCHAR(20) PRIMARY KEY,
  ename VARCHAR(20),
  age int,
  dept_id VARCHAR(20),
  [CONSTRAINT emp_fk] FOREIGN KEY(dept_id) REFERENCES dept(deptno) -- 外键约束
);

[CONSTRAINT emp_fk] # 给外键命名（不可重复），可忽略，系统自动命名
```

####  b.  创建外键约束（修改表）

```sql
alter table <数据表名> add constraint <外键名> foreign key(<从表列名>) references
<主表名> (<列名>);
-- 添加外键约束的前提是：从表中外键列中的数据必须与主表中主键列中的数据一致或者是没有数据。

# 重新创建一个从表
CREATE TABLE emp2(
  eid VARCHAR(20) PRIMARY KEY,
  ename VARCHAR(20),
  age int,
  dept_id VARCHAR(20)
);

# 在从表上创建一个外键约束
ALTER TABLE emp2 add [constraint emp2_fk] foreign key(dept_id) references dept(deptno)

[CONSTRAINT emp_fk] # 给外键命名（不可重复），可忽略，系统自动命名
```

#### c. 数据插入

```sql
-- 1、添加主表数据
-- 注意必须先给主表添加数据
insert into dept values('1001','研发部');
insert into dept values('1002','销售部');
insert into dept values('1003','财务部');
insert into dept values('1004','人事部');

-- 2、添加从表数据
-- 注意给从表添加数据时，外键列的值不能随便写，必须依赖主表的主键列
insert into emp values('1','乔峰',20, '1001');
insert into emp values('2','段誉',21, '1001');
insert into emp values('3','虚竹',23, '1001');
insert into emp values('4','阿紫',18, '1002');
insert into emp values('5','扫地僧',35, '1002');
insert into emp values('6','李秋水',33, '1003');
insert into emp values('7','鸠摩智',50, '1003');
insert into emp values('8','天山童姥',60, '1005'); -- 不可以
```

#### d. 数据删除

```sql
-- 3、删除数据，注意：
-- 1：主表的数据被从表依赖时，不能删除，否则可以删除
delete from dept where deptno = '1001'; -- 不可以删除
delete from dept where deptno = '1004'; -- 可以删除，从表没依赖主表的这行数据

-- 2: 从表的数据可以随便删除
delete from emp where eid = '7'; -- 可以删除，从表上数据可任意删除
delete from emp; -- 可以删除，从表上数据可任意删除
```

#### e.删除外键约束

```sql
-- 当一个表中不需要外键约束时，就需要从表中将其删除。外键一旦删除，就会解除主表和从表间的关联关系。
alter table <表名> drop foreign key <外键约束名>;

alter table emp2 drop foreign key emp2_fk;

-- 查外键约束名，可以右键表《设计表》或者右键数据库《你逆向数据库到模型》查看
```

### 3、外键约束（多对多）

```sql
-- 学生表和课程表(多对多)
-- 1 创建学生表student(左侧主表)
create table student(
sid int primary key auto_increment,
name varchar(20),
age int,
gender varchar(20)
);

-- 2 创建课程表course(右侧主表)
create table course(
cid int primary key auto_increment,
cidname varchar(20)
);

-- 3 创建中间表student_course/score(从表)
create table score(
sid int,
cid int,
score double
);

-- 4 建立外键约束(2次)
ALTER TABLE score add foreign key(sid) references student(sid);
ALTER TABLE score add foreign key(cid) references course(cid);-- 已忽略给外键命名

-- 5 给学生表添加数据
insert into student values(1,'小龙女',18,'女'),(2,'阿紫',19,'女'),(3,'周芷若',20,'男');

-- 6 给课程表添加数据
insert into course values(1,'语文'),(2,'数学'),(3,'英语');

-- 7 给中间表添加数据
insert into score values(1,1,78),(1,2,88),(2,1,75),(2,3,60),(3,2,53),(3,3,93);
insert into score values(4,3,100);  -- 不可添加，学生表（主表）没有sid=4的学生
```

```sql
-- 删除数据，注意：
-- 1、中间从表数据可以随意删除、修改。
-- 2、两边主表受从表依赖的数据不能删除、修改。
```

## 七、多表联合查询

- 注意，外键约束对多表查询并无影响。

### 1、交叉连接查询

```sql
-- 简单解释：两张表相乘
select * from 表1,表2,表3….;
• 交叉连接查询返回被连接的两个表所有数据行的"笛卡尔积"。
• 笛卡尔积可以理解为一张表的每一行去和另外一张表的任意一行进行匹配。
• 假如A表有m行数据，B表有n行数据，则返回"m*n行数据"。
• 笛卡尔积会产生很多冗余的数据，后期的其他查询可以在该集合的基础上进行条件筛选。
-- 这个只是过渡表，因为外键列已经合并在一张表了，后面可以通过外键列匹配来筛选有效数据。
```

### 2、内连接查询

```sql
-- 求多张表的交集
隐式内连接（SQL92标准）：select * from A,B where 条件;
显示内连接（SQL99标准）：select * from A inner join B on 条件;
显示内连接（SQL99标准）：select * from A join B on 条件; -- 或者（SQL99标准）
"inner 单词可省略不写"
```

```sql
-- 查询每个部门的所属员工（通过外键约束匹配，筛选掉无效的数据）
select * from dept3,emp3 where dept3.deptno = emp3.dept_id;
select * from dept3 inner join emp3 on dept3.deptno = emp3.dept_id; -- 或者

-- 查询每个部门的员工数,并升序排序
select dept3.name,count(*) 
from dept3, emp3 
where dept3.deptno = emp3.dept_id 
group by dept3.name 
order by count(*);

-- 查询人数大于等于3的部门，并按照人数降序排序
select dept3.name,count(*) 
from dept3, emp3 
where dept3.deptno = emp3.dept_id 
group by dept3.name 
having count(*) >= 3 
order by count(*) desc;
```

### 3、外连接查询

```sql
-- 外连接分为左外连接（left outer join）、右外连接(right outer join)，满外连接(full outer join)。
"注意：oracle里面有full join,可是在mysql对full join支持的不好。我们可以使用union来达到目的。"

-- 左外连接：left outer join
select * from A left outer join B on 条件;
-- 右外连接：right outer join
select * from A right outer join B on 条件;
-- 满外连接: full outer join （左外连接 ∪ 右外连接）
select * from A full outer join B on 条件;
"满外连接：（mysql不支持，oracle支持），只能用union并集来合并左外、右外连接"
"outer 单词可省略不写"
```

```sql
-- 查询哪些部门有员工，哪些部门没有员工
select * from dept3 left join emp3 on dept3.deptno = emp3.dept_id;
-- 查询哪些员工有对应的部门，哪些员工没有
select * from dept3 right join emp3 on dept3.deptno = emp3.dept_id;
-- 使用union关键字实现左外连接和右外连接的并集
select * from dept3 left join emp3 on dept3.deptno = emp3.dept_id
union
select * from dept3 right join emp3 on dept3.deptno = emp3.dept_id;
"【union】合并后去重，【union all】合并不去重"
-- 如果有多张表要外连接，可以这么写
select * from A
  left join B on 条件1
  left join C on 条件2
  left join D on 条件3;

select * from A
  right join B on 条件1
  right join C on 条件2
  right join D on 条件3;
```

### 4、子查询

- 子查询：即，select嵌套查询

#### a. 单行单列

```sql
`单行单列：返回一个单值`
-- 题目：查询年研发部和销售部的员工信息，包含员工号、员工名字
-- 1、查询最大年龄:
select max(age) from emp3;
-- 2、用最大年龄来筛选列表:
select * from emp3 where age = (select max(age) from emp3);
```

#### b. 单行多列

```sql
"单行多列子查询 在实际工作中比较少见"
`返回一行数据中多个列的内容`
-- 部门表 dept(id, dept_name, manager_id)
-- 员工表 emp(id, name, email)
-- 查出销售部门的经理的姓名和邮箱
SELECT *
FROM emp
WHERE (emp.name, emp.email) = (
    SELECT emp.name, emp.email
    FROM emp,dept 
    WHERE emp.id = dept.manager_id
    AND dept.dept_name = 'Sales'
);
```

#### c. 多行单列

```sql
`返回多行记录之中同一列的内容，相当于给出了一个操作范围；`
-- 查询年研发部和销售部的员工信息，包含员工号、员工名字
-- 1、查询研发部、销售部的id:
SELECT deptno FROM dept3 where name in ('研发部', '销售部')
-- 2、用部门id筛选出对应员工:
select * from emp3 where dept_id in (SELECT deptno FROM dept3 where name in ('研发部', '销售部'));
```

```sql
-- 其他方法（内连接查询）：【推荐使用关联查询，效率更高】
select * from dept3 a,emp3 b where a.deptno=b.dept_id and a.name in ('研发部', '销售部');
```

#### d. 多行多列

```sql
`查询返回的结果是一张临时表`
select *
from 
	(select*from dept3 where name='研发部') t1,
	(select*from emp3 where age< 30) t2 -- 派生表(子查询作为FROM来源)必须有别名
where t1.deptno=t2.dept_id;
```

```sql
-- 其他方法（内连接查询）：【推荐使用关联查询，效率更高】
select * from emp3,dept3 where dept_id=deptno and (age < 30 and name = '研发部');  -- 没有括号都可以
```

### 5、子查询关键字

#### a. all 关键字

```sql
select …from …where c > all(查询语句)
-- 等价于：
select ...from ... where c > result1 and c > result2 and c > result3
"ALL可以与=、>、>=、<、<=、<>结合是来使用"

-- 查询年龄大于‘1003’部门所有年龄的员工信息
select * from emp3 where age > all(SELECT age FROM emp3 WHERE dept_id='1003');
-- 查询不属于任何一个部门的员工信息
select * from emp3 where dept_id != all(select deptno from dept3);
```

#### b. any 关键字（或some）

```sql
select …from …where c > any(查询语句)
-- 等价于：
select ...from ... where c > result1 or c > result2 or c > result3
"ALL可以与=、>、>=、<、<=、<>结合是来使用"

-- 查询年龄大于‘1003’部门任意一个员工年龄的员工信息
select * from emp3 where age > all(select age from emp3 where dept_id = '1003');
```

#### c. in 关键字

```sql
select …from …where c in(查询语句)
-- 等价于：
select ...from ... where c = result1 or c = result2 or c = result3
"[not in], 取反"

-- 查询研发部和销售部的id
SELECT deptno FROM dept3 where name in('研发部', '销售部');
```

#### d. exists 关键字

```sql
select …from …where exists(查询语句)
• 该子查询如果“有数据结果”(至少返回一行数据),则该 EXISTS() 的结果为“true”，外层查询执行
• 该子查询如果“没有数据结果”(没有任何数据返回),则该 EXISTS()的结果为“false”，外层查询不执行
• EXISTS后面的子查询不返回任何实际数据，只返回真或假，当返回真时 where条件成立
• 注意: EXISTS关键字，比 IN关键字的运算效率高，因此，在实际开发中，特别是大数据量时，推荐使用 EXISTS关键字

-- 测试（外层每行查询，exists有结果，则执行）
select * from emp3 where exists(select 1);

-- 查询公司是否有大于60岁的员工，有则输出
select * from emp3 a where exists(select * from emp3 where a.age > 60);

-- 查询有所属部门的员工信息（排除没有部门的员工）
select * from emp3 a where exists(select * from dept3 b where a.dept_id=b.deptno);
select * from emp3 where dept_id in(select deptno from dept3); -- 或者in等价
"exists比in效率更高"
```

###     6、自关联表（创建、查询）

```sql
-- 一张表自己和自己关联，一张表当成多张表来用。
"注意自关联时表必须给表起别名"
select 字段列表 from 表1 a , 表1 b where 条件;
-- 或者
select 字段列表 from 表1 a [left|right] join 表1 b on 条件;
```

```sql
-- 创建表,并建立自关联约束
create table t_sanguo(
    eid int primary key ,
    ename varchar(20),
    manager_id int,  -- 外键列（manager_id表示上级领导，要填已经存在的领导id）
foreign key (manager_id) references t_sanguo (eid) -- 添加自关联约束
);

-- 添加数据
insert into t_sanguo values(1,'刘协',NULL);
insert into t_sanguo values(2,'刘备',1);
insert into t_sanguo values(3,'关羽',2);
insert into t_sanguo values(4,'张飞',2);
insert into t_sanguo values(5,'曹操',1);
insert into t_sanguo values(6,'许褚',5);
insert into t_sanguo values(7,'典韦',5);
insert into t_sanguo values(8,'孙权',1);
insert into t_sanguo values(9,'周瑜',8);
insert into t_sanguo values(10,'鲁肃',8);  -- manager_id体现了谁是谁的上级
```

```sql
-- 1.查询每个三国人物及他的上级信息，如: 关羽对应的上级是刘备，制作一个对应表
select * from t_sanguo a, t_sanguo b where a.manager_id = b.eid;
select * from t_sanguo a join t_sanguo b on a.manager_id = b.eid;

-- 只显示人名列
select a.ename,b.ename from t_sanguo a, t_sanguo b where a.manager_id = b.eid;

-- 2、董事长“刘协”虚空上级的数据行保留
select a.ename,b.ename from t_sanguo a left join t_sanguo b on a.manager_id = b.eid;

-- 3、查询所有人物、上级、上上级，制作对应表：
select
	a.ename,b.ename,c.ename
from
	t_sanguo a
    left join t_sanguo b on a.manager_id = b.eid
    left join t_sanguo c on b.manager_id = c.eid;
```



## 八、函数

### 1、聚合函数

```sql
在MySQL中，聚合函数主要由: count,sum,min,max,avg,这些聚合函数我们之前都学过，不再重复。这里我们学习另外一个函数:group_concat()，该函数用户实现行的合并。

group_concat()函数，首先根据 group by 指定的列进行分组，并且用分隔符分隔，将同一个分组中的值连接起来，返回一个字符串结果。
-- 可以理解为[group by]分组后，每组的数据列，合并成一行显示，并用[分隔符]分隔
```

```sql
group_concat([distinct] 字段名 [order by 排序字段 asc/desc] [separator '分隔符'])

（1）使用 distinct 可以排除重复值；
（2）如果需要对结果中的值进行排序，可以使用 order by 子句；
（3） separator 是一个字符串值，默认为[,]。
```

```sql
-- 将所有员工的名字合并成一行
select group_concat(emp_name) from emp;
-- 指定分隔符合并
select department,group_concat(emp_name separator ';') from emp group by department;
-- 指定排序方式和分隔符
select department,group_concat(emp_name order by salary desc separator ';') from emp group by department;
```

### 2、数学函数

```sql
-- 返回最大值
select max(price) as largestprice from products;
-- 返回最小值
select min(price) as minprice from products;

-- 绝对值
select abs(-10); -- 10
select abs(money) from emp;
-- 向上取整
select ceil(1.1); -- 2
select ceil(1.0); -- 1
-- 向下取整
select floor(1.9); -- 1
select floor(1.0); -- 1
-- 取列表最大值
select greatest(1,2,3) -- 3
select greatest("Google", "Runoob", "Apple"); -- Runoob（第一个字母R最大）
-- 取列表最小值
select least(1,2,3) -- 1
select least("Google", "Runoob", "Apple"); -- Apple（第一个字母A最小）

-- 取模
select mod(5,2); -- 1（余数）
-- 圆周率
select pi(); -- 3.141593
-- 取x的y次方
select power(2,3); -- 8
select pow(2,3); -- 8

-- 取随机数
select rand(); -- 0~1的浮点数
select floor(rand() * 100); -- 0~100的整数
-- 取小数的四舍五入取整
select round(3.5415); -- 4
-- 取小数的四舍五入，保留3为小数
select round(3.5415 , 3); -- 3.542
-- 将小数直接截取
select truncate(3.5415 , 3); -- 3.541
```

### 3、字符串函数

```sql
-- 1、获取字符串个数
select char_length('hello'); -- 5  等价于 character_length('hello')
select char_length('你好吗'); -- 3
-- length取长度，返回的单位是字节
select length('hello'); -- 5
select length('你好吗'); -- 9

-- 2、字符串合并
select concat(s1,s2...sn);
select concat('hello','world'); -- helloworld
select concat(c1,c2) from emp; -- 将两列合并
-- 字符串合并，指定分隔符
select concat_ws(x, s1,s2...sn);
select concat_ws('-','hello','world'); -- hello-world

-- 3、返回字符串c在列表值中的位置
select field(s,s1,s2...);
select field("c", "a", "b", "c", "d", "e"); -- 3
              s    s1   s2   s3   s4   s5

-- 4、去除字符串左边空格
select ltrim('  aaa'); -- aaa
select rtrim('aaa  '); -- aaa（去除字符串右边空格）
select trim('   aaa  '); -- aaa（去除字符串两端空格）
-- 5、字符串截取
select mid('helloworld',2,3) -- ell（从第二个字符开始截取，截取长度为3）
-- 6、获取字符串A在字符串中出现的位置
select position('abc' in 'habcelloabcworld'); -- 2
-- 7、字符串替换
select replace('aaahelloaaaworld','aaa','bbb'); -- bbbhellobbbworld
-- 8、字符串翻转
select reverse('abc') -- cba
-- 9、返回字符串的后几个字符
select right('hello',3); -- llo（返回后3个字符）
select left('hello',3); -- hel（返回前3个字符）
-- 10、字符串比较
select strcmp(s1,s2); -- （如果 s1>s2 返回 1，如果 s1<s2 返回 -1，相等返回 0）
select strcmp('hello','world'); -- -1（先从第一个字符比较，h比w小，判断-1）
-- 11、字符串截取
select substr('hello',2,3); -- ell（从第二个字符开始截取，截取长度为3）
select substring('hello',2,3); -- ell（等价于substr）
-- 12、小写转大写（推荐使用upper）
select upper('HelloWorld'); -- HELLOWORLD
select ucase('HelloWorld'); -- HELLOWORLD
-- 13、大写转小写（推荐使用lower）
select lower('HelloWorld'); -- helloworld
select lcase('HelloWorld'); -- helloworld
```

### 4、日期函数

更详细请看PDF

```sql
-- 1、获取时间戳（毫秒值）
select unix_timestamp(); -- 1759567303
-- 2、将一个日期字符串转为毫秒值
select unix_timestamp('2021-12-21 08:08:08'); -- 1640074088
-- 3、将时间戳毫秒值转为指定格式的日期
select from_unixtime(1640045288,'%Y-%m-%d %H:%i:%s'); -- 2021-12-21 00:08:08
-- 4、获取当前的年月日
select current_date(); -- 2025-10-04
select curdate(); -- 2025-10-04
-- 5、获取当前的时分秒
select current_time(); -- 08:42:16
select curtime(); -- 08:42:16
-- 6、获取年月日 和 时分秒
select current_timestamp(); -- 2025-10-04 08:43:22
-- 7、从日期字符串中获取年月日
select date('2025-10-04 08:43:22'); -- 2025-10-04
-- 8、获取日期之间的差值
select datediff('2025-10-04','2025-10-01'); -- 3
select datediff(curdate(),'2025-10-01'); -- 3（获取当前日期是2025-10-04）
-- 9、获取时间的差值（秒级）
select timediff('12:45:55','08:43:22'); -- 04:02:33
-- 10、日期格式化
select date_format('2021-1-1 1:1:1','%Y-%m-%d %H:%i:%s'); -- 2021-01-01 01:01:01
-- 11、将字符串转为日期
select str_to_date('2021-1-1','%Y-%m-%d'); -- 2021-01-01
-- 12、将日期进行减法（日期向前跳转）
select date_sub('2021-10-01',interval 2 day); -- 2021-09-29
-- 13、将日期进行加法（日期向后跳转）
select date_add('2021-10-01',interval 2 month); -- 2021-12-01
'可用单位：year、month、week、day、hour、minute、second、microsecond 等等'
-- 14、从日期中获取年月日，时分秒
select extract(hour from '2025-10-04 08:43:22'); -- 8
select extract(second from '2025-10-04 08:43:22'); -- 22
'可用单位：year、month、week、day、hour、minute、second、microsecond 等等'
-- 15、获取指定日期的该月最后一天
select last_day('2021-08-13'); -- 2021-08-31
-- 16、获取指定年份和天数的日期（第几年的第几天，对应日期）
select makedate('2021',53); -- 2021-02-22
-- 17、从日期获取年月日，时分秒
select hour('2025-10-04 08:43:22'); -- 8
select year('2025-10-04 08:43:22'); -- 2025
select quarter('2025-10-04 08:43:22'); -- 4（第4季度）
-- 18、根据日期获取信息
select monthname('2025-10-04 08:43:22'); -- October
select dayname('2025-10-04 08:43:22'); -- Saturday
select dayofmonth('2025-10-04 08:43:22'); -- 4（这个月的第几天）
select dayofweek('2025-10-04 08:43:22'); -- 7（1星期日，2星期一，以此类推）
select dayofyear('2025-10-04 08:43:22'); -- 277（这年的第几天）

select week('2025-10-04 08:43:22'); -- 39（这年的第几周）
select weekday('2025-10-04 08:43:22'); -- 5（0星期一，1星期二，以此类推）
select yearweek('2025-10-04 08:43:22'); -- 202539（2025年第39周）

select now(); -- 2025-10-09 02:17:51（获取当前日期时间）
```

### 5、控制流函数

#### a. if 逻辑判断

```sql
-- if逻辑判断
-- if
select if(expr,v1,v2); -- （如果expr成立，返回v1，否则返回v2）
select if(5>3,"大于","小于"); -- 大于
select name,if(score >= 85,'优秀','及格') from student; -- 实例
-- ifnull
IFNULL(v1,v2); -- （如果v1的值不为 NULL，则返回v1，否则返回v2）
select ifnull('aaa','bbb'); -- aaa 
select ifnull(null,'bbb'); -- bbb 
select name,ifnull(money,0) from emp; -- 判断员工奖金为空，补充0
-- isnull
select isnull(5); -- 0
select isnull(null); -- 1
-- nullif
select nullif(expr1, expr2); -- （相同返回null，不同返回expr1）
select nullif(12,12) -- null
select nullif(12,25) -- 12
```

#### b. case when 语句

```sql
case expression
  when condition1 then result1
  when condition2 then result2
  ...
  when conditionn then resultn
  else result
end
```

```sql
-- 示例
select 
  case 5
    when 1 then '你好'
    when 2 then 'hello'
    when 5 then '正确'
    else
      '其它'
  end as info

-- | info |
-- | ---- |
-- | 正确 |
```

```sql
-- 示例，case可以不写具体值，变成if判断语句
select 
  case 
    when 1>0 then '你好'
    when 2<1 then 'hello'
    when 5>2 then '正确'
    else
      '其它'
  end as info

-- | info |
-- | ---- |
-- | 你好 |
```

- 实例

```sql
use mydb4;
-- 创建订单表
create table orders(
oid int primary key, -- 订单id
price double, -- 订单价格
payType int -- 支付类型(1:微信支付 2:支付宝支付 3:银行卡支付 4：其他)
);

insert into orders values(1,1200,1);
insert into orders values(2,1000,2);
insert into orders values(3,200,3);
insert into orders values(4,3000,1);
insert into orders values(5,1500,2);

SELECT * FROM orders;
```

```sql
-- 方式1
select
  * ,
  case
    when payType=1 then '微信支付'
    when payType=2 then '支付宝支付'
    when payType=3 then '银行卡支付'
    else '其他支付方式'
  end as payTypeStr
from orders;

-- 方式2
select
  * ,
  case payType
    when 1 then '微信支付'
    when 2 then '支付宝支付'
    when 3 then '银行卡支付'
    else '其他支付方式'
  end as payTypeStr
from orders;
```

```
"oid"	"price"	"payType"	"payTypeStr"
"1"		"1200"		"1"		"微信支付"
"2"		"1000"		"2"		"支付宝支付"
"3"		"200"		"3"		"银行卡支付"
"4"		"3000"		"1"		"微信支付"
"5"		"1500"		"2"		"支付宝支付"
```



### 6、窗口函数（mysql 8.0）

```sql
window_function(expr) OVER (
    PARTITION BY ...
    ORDER BY ...
    frame_clause)

其中，'window_function' 是窗口函数的名称；'expr' 是参数，有些函数不需要参数；
-- OVER子句包含三个选项：
-- 1、分区（PARTITION BY）
PARTITION BY，用于将数据行拆分成多个分区（组），它的作用类似于 GROUP BY分组。如果省略了 PARTITION BY，所有的数据作为一个组进行计算
-- 2、排序（ORDER BY）
ORDER BY，用于指定分区内的排序方式，与 ORDER BY 子句的作用类似
-- 3、以及窗口大小（frame_clause）。
frame_clause，用于在当前分区内指定一个计算窗口，也就是一个与当前行相关的数据子集。
```

```sql
-- 实例
use mydb4;
create table employee(
  dname varchar(20), -- 部门名
  eid varchar(20),
  ename varchar(20),
  hiredate date, -- 入职日期
  salary double -- 薪资
);

insert into employee values('研发部','1001','刘备','2021-11-01',3000);
insert into employee values('研发部','1002','关羽','2021-11-02',5000);
insert into employee values('研发部','1003','张飞','2021-11-03',7000);
insert into employee values('研发部','1004','赵云','2021-11-04',7000);
insert into employee values('研发部','1005','马超','2021-11-05',4000);
insert into employee values('研发部','1006','黄忠','2021-11-06',4000);
insert into employee values('销售部','1007','曹操','2021-11-01',2000);
insert into employee values('销售部','1008','许褚','2021-11-02',3000);
insert into employee values('销售部','1009','典韦','2021-11-03',5000);
insert into employee values('销售部','1010','张辽','2021-11-04',6000);
insert into employee values('销售部','1011','徐晃','2021-11-05',9000);
insert into employee values('销售部','1012','曹洪','2021-11-06',6000);
```

#### a. 序号函数

```sql
-- 以dname部门作为分组，将每个部门员工工资进行排名
select 
  dname,
  ename,
  salary,
  row_number() over(partition by dname order by salary desc) as rn1,
  rank() over(partition by dname order by salary desc) as rn2,
  dense_rank() over(partition by dname order by salary desc) as rn3
from employee;

-- ROW_NUMBER()、RANK()、DENSE_RANK()，可以用来实现分组排序，并添加序号。
-- 以上是3个模式的排名方法

"dname"	"ename"		"salary"	"rn1"	"rn2"	"rn3"
"研发部"	"张飞"	"7000"		"1"		"1"		"1"
"研发部"	"赵云"	"7000"		"2"		"1"		"1"
"研发部"	"关羽"	"5000"		"3"		"3"		"2"
"研发部"	"马超"	"4000"		"4"		"4"		"3"
"研发部"	"黄忠"	"4000"		"5"		"4"		"3"
"研发部"	"刘备"	"3000"		"6"		"6"		"4"
"销售部"	"徐晃"	"9000"		"1"		"1"		"1"
"销售部"	"张辽"	"6000"		"2"		"2"		"2"
"销售部"	"曹洪"	"6000"		"3"		"2"		"2"
"销售部"	"典韦"	"5000"		"4"		"4"		"3"
"销售部"	"许褚"	"3000"		"5"		"5"		"4"
"销售部"	"曹操"	"2000"		"6"		"6"		"5"
```

```sql
-- 求出每个部门薪资排在前三名的员工，分组求TOPN
select * from (
  select 
    dname,
    ename,
    salary,
    dense_rank() over(partition by dname order by salary desc) as rn3
  from employee
) as t1 
where t1.rn3 <=3;
```

```sql
-- 对所有员工薪资进行全局排序（不分组），即去掉over内的partition by dname 
select 
  dname,
  ename,
  salary,
  dense_rank() over(order by salary desc) as rn3
from employee;
```

#### b. 开窗聚合函数

```sql
在窗口中每条记录动态地应用聚合函数【SUM()、AVG()、MAX()、MIN()、COUNT()】，可以动态计算在指定的窗口内的各种聚合函数值。
```

##### 1）sum 累加

```sql
-- 按部门分组，员工入职日期进行排序，部门内员工的薪资做累加
select 
  dname,
  ename,
  salary,
  sum(salary) over(partition by dname order by hiredate) as rn1
from employee;

"dname"	"ename"	"salary"	"rn1"
"研发部"	"刘备"	"3000"	"3000"
"研发部"	"关羽"	"5000"	"8000"
"研发部"	"张飞"	"7000"	"15000"
"研发部"	"赵云"	"7000"	"22000"
"研发部"	"马超"	"4000"	"26000"
"研发部"	"黄忠"	"4000"	"30000"
"销售部"	"曹操"	"2000"	"2000"
"销售部"	"许褚"	"3000"	"5000"
"销售部"	"典韦"	"5000"	"10000"
"销售部"	"张辽"	"6000"	"16000"
"销售部"	"徐晃"	"9000"	"25000"
"销售部"	"曹洪"	"6000"	"31000"

-- 如果没有order by排序语句，默认把分组内的所有数据进行sum操作
select 
  dname,
  ename,
  salary,
  sum(salary) over(partition by dname) as rn1
from employee;

"dname"	"ename"	"salary"	"rn1"
"研发部"	"刘备"	"3000"	"30000"
"研发部"	"关羽"	"5000"	"30000"
"研发部"	"张飞"	"7000"	"30000"
"研发部"	"赵云"	"7000"	"30000"
"研发部"	"马超"	"4000"	"30000"
"研发部"	"黄忠"	"4000"	"30000"
"销售部"	"曹操"	"2000"	"31000"
"销售部"	"许褚"	"3000"	"31000"
"销售部"	"典韦"	"5000"	"31000"
"销售部"	"张辽"	"6000"	"31000"
"销售部"	"徐晃"	"9000"	"31000"
"销售部"	"曹洪"	"6000"	"31000"
```

##### 2）rows between 区间统计

```sql
-- 区间统计
-- 1、从开头加到当前行（rows between unbounded preceding and current row）
select
  dname,
  ename,
  salary,
  sum(salary) over(partition by dname order by hiredate 
  rows between unbounded preceding and current row) as c1
from employee;

-- 2、前3行加到当前行（rows between 3 preceding and current row）
select
  dname,
  ename,
  salary,
  sum(salary) over(partition by dname order by hiredate
  rows between 3 preceding and current row) as c1
from employee;

"dname"	"ename"	"salary"	"c1"
"研发部"	"刘备"	"3000"	"3000"
"研发部"	"关羽"	"5000"	"8000"
"研发部"	"张飞"	"7000"	"15000"
"研发部"	"赵云"	"7000"	"22000"
"研发部"	"马超"	"4000"	"23000"
"研发部"	"黄忠"	"4000"	"22000"
"销售部"	"曹操"	"2000"	"2000"
"销售部"	"许褚"	"3000"	"5000"
"销售部"	"典韦"	"5000"	"10000"
"销售部"	"张辽"	"6000"	"16000"
"销售部"	"徐晃"	"9000"	"23000"
"销售部"	"曹洪"	"6000"	"26000"

-- 3、前3行加到当前后1行（rows between 3 preceding and 1 following）
select
  dname,
  ename,
  salary,
  sum(salary) over(partition by dname order by hiredate
  rows between 3 preceding and 1 following) as c1
from employee;

-- 4、当前行加到最后（rows between current row and unbounded following）
select
  dname,
  ename,
  salary,
  sum(salary) over(partition by dname order by hiredate
  rows between current row and unbounded following) as c1
from employee;
```

#### c. 分布函数

##### 1）cume_dist

```sql
用途：'分组内小于、等于当前rank值的行数' 除以 '分组内总行数'
应用场景：查询小于等于当前薪资（salary）的比例
```

```sql
-- 列出员工薪资水平在全公司/部门内的比例
select
  dname,
  ename,
  salary,
  cume_dist() over(order by salary) as rn1,  -- 没有分组
  cume_dist() over(partition by dname order by salary) as rn2  -- 按部门分组
from employee;

-- 刘备3000元，≤3000元的有3人，总人数为12人，所以 3 / 12 = 0.25
-- 刘备3000元，组内≤3000元的有1人，组内人数为6人，所以 1 / 6 = 0.166667

"dname"	"ename"		"salary"	"rn1"					"rn2"
"研发部"	"刘备"	"3000"	"0.25              "	"0.16666666666666666"
"研发部"	"马超"	"4000"	"0.4166666666666667"	"0.5"
"研发部"	"黄忠"	"4000"	"0.4166666666666667"	"0.5"
"研发部"	"关羽"	"5000"	"0.5833333333333334"	"0.6666666666666666"
"研发部"	"张飞"	"7000"	"0.9166666666666666"	"1"
"研发部"	"赵云"	"7000"	"0.9166666666666666"	"1"
"销售部"	"曹操"	"2000"	"0.08333333333333333"	"0.16666666666666666"
"销售部"	"许褚"	"3000"	"0.25              "	"0.3333333333333333"
"销售部"	"典韦"	"5000"	"0.5833333333333334"	"0.5"
"销售部"	"张辽"	"6000"	"0.75              "	"0.8333333333333334"
"销售部"	"曹洪"	"6000"	"0.75              "	"0.8333333333333334"
"销售部"	"徐晃"	"9000"	"1                 "		"1"
```

##### 2）percent_rank

```sql
用途：每行按照公式(rank-1) / (rows-1)进行计算。其中，rank为RANK()函数产生的序号，rows为当前窗口的记录总行数
应用场景：'不常用'
```

```sql
select
  dname,
  ename,
  salary,
  rank() over(partition by dname order by salary desc) as rn,
  percent_rank() over(partition by dname order by salary desc) as rn2
from employee;

-- 张飞：薪资配名第1，组内人数6人，(1-1)/(6-1)=0
-- 关羽：薪资配名第3，组内人数6人，(3-1)/(6-1)=0.4

"dname"	"ename"	"salary"	"rn"	"rn2"
"研发部"	"张飞"	"7000"	"1"		"0"
"研发部"	"赵云"	"7000"	"1"		"0"
"研发部"	"关羽"	"5000"	"3"		"0.4"
"研发部"	"马超"	"4000"	"4"		"0.6"
"研发部"	"黄忠"	"4000"	"4"		"0.6"
"研发部"	"刘备"	"3000"	"6"		"1"
"销售部"	"徐晃"	"9000"	"1"		"0"
"销售部"	"张辽"	"6000"	"2"		"0.2"
"销售部"	"曹洪"	"6000"	"2"		"0.2"
"销售部"	"典韦"	"5000"	"4"		"0.6"
"销售部"	"许褚"	"3000"	"5"		"0.8"
"销售部"	"曹操"	"2000"	"6"		"1"
```

#### d. 前后函数

```sql
用途：返回位于当前行的前n行（LAG(expr,n)）或后n行（LEAD(expr,n)）的expr的值
应用场景：查询前1名同学的成绩和当前同学成绩的差值
```

##### 1）lag(expr,n) 滞后n行

```sql
-- lag(expr,n,默认值)
select
  dname,
  ename,
  hiredate,
  lag(hiredate,1,'2000-01-01') over(partition by dname order by hiredate) as last_1_time, -- 入职日期前1行，默认值为'2000-01-01'
  lag(hiredate,2) over(partition by dname order by hiredate) as last_2_time
  -- 入职日期前2行，默认值为null
from employee;
--                       空值填2000-01-01     空值填null
'dname'	'ename'	'hiredate'	'last_1_time'	'last_2_time'
研发部		刘备	2021-11-1	2000-01-01		null
研发部		关羽	2021-11-2	2021-11-01		null
研发部		张飞	2021-11-3	2021-11-02		2021-11-1
研发部		赵云	2021-11-4	2021-11-03		2021-11-2
研发部		马超	2021-11-5	2021-11-04		2021-11-3
研发部		黄忠	2021-11-6	2021-11-05		2021-11-4
销售部		曹操	2021-11-1	2000-01-01		null
销售部		许褚	2021-11-2	2021-11-01		null
销售部		典韦	2021-11-3	2021-11-02		2021-11-1
销售部		张辽	2021-11-4	2021-11-03		2021-11-2
销售部		徐晃	2021-11-5	2021-11-04		2021-11-3
销售部		曹洪	2021-11-6	2021-11-05		2021-11-4

' ename '	'hiredate'	'last_1_time'	'last_2_time'
   关羽   	2021-11-2	2021-11-01		null
-- 在hiredate的排序下，关羽的上一个员工的入职日期为2021-11-01，上两个没有员工，为空。
```

##### 2）lead(expr,n) 领先n行

```sql
-- lead(expr,n,默认值)
select
  dname,
  ename,
  hiredate,
  lead(hiredate,1,'2000-01-01') over(partition by dname order by hiredate) as last_1_time, -- 入职日期后1行，默认值为'2000-01-01'
  lead(hiredate,2) over(partition by dname order by hiredate) as last_2_time
    -- 入职日期后2行，默认值为null
from employee;

'dname'	'ename'	'hiredate'	'last_1_time'	'last_2_time'
研发部		刘备	2021-11-1	2021-11-02		2021-11-3
研发部		关羽	2021-11-2	2021-11-03		2021-11-4
研发部		张飞	2021-11-3	2021-11-04		2021-11-5
研发部		赵云	2021-11-4	2021-11-05		2021-11-6
研发部		马超	2021-11-5	2021-11-06		null
研发部		黄忠	2021-11-6	2000-01-01		null
销售部		曹操	2021-11-1	2021-11-02		2021-11-3
销售部		许褚	2021-11-2	2021-11-03		2021-11-4
销售部		典韦	2021-11-3	2021-11-04		2021-11-5
销售部		张辽	2021-11-4	2021-11-05		2021-11-6
销售部		徐晃	2021-11-5	2021-11-06		null
销售部		曹洪	2021-11-6	2000-01-01		null

'dname'	'ename'	'hiredate'	'last_1_time'	'last_2_time'
研发部		马超	2021-11-5	2021-11-06		null
-- 在hiredate的排序下，关羽的下一个员工的入职日期为2021-11-06，下两个没有员工，为空。
```

##### 3）first_value(expr) 头行

##### 4）last_value(expr) 尾行

```sql
用途：返回第一个【FIRST_VALUE(expr)】或最后一个【LAST_VALUE(expr)】expr的值
应用场景：截止到当前，按照日期排序查询第1个入职和最后1个入职员工的薪资
```

```sql
-- first_value(expr) -- 头函数
-- last_value(expr) -- 尾函数
-- 按照入职日期排序，查询第1个入职和最后1个入职员工的薪资
select
  dname,
  ename,
  hiredate,
  salary,
  first_value(salary) over(partition by dname order by hiredate) as first_salary, -- 查询第1个入职员工的薪资
  last_value(salary) over(partition by dname order by hiredate) as last_salary
   -- 查询最后1个入职员工的薪资
from employee;

'dname'	'ename'	'hiredate'	'salary'	'first_salary'	'last_salary'
研发部		刘备	2021-11-1	3000		3000		3000
研发部		关羽	2021-11-2	5000		3000		5000
研发部		张飞	2021-11-3	7000		3000		7000
研发部		赵云	2021-11-4	7000		3000		7000
研发部		马超	2021-11-5	4000		3000		4000
研发部		黄忠	2021-11-6	4000		3000		4000
销售部		曹操	2021-11-1	2000		2000		2000
销售部		许褚	2021-11-2	3000		2000		3000
销售部		典韦	2021-11-3	5000		2000		5000
销售部		张辽	2021-11-4	6000		2000		6000
销售部		徐晃	2021-11-5	9000		2000		9000
销售部		曹洪	2021-11-6	6000		2000		6000

-- 若删除【order by hiredate】，last_salary全部显示组内最后一个员工的薪资
```

##### 5）nth_value(expr,n) 第n行

```sql
-- nth_value(expr,n)、ntile(n)
用途：返回窗口中第n个expr的值。expr可以是表达式，也可以是列名
应用场景：截止到当前薪资，显示每个员工的薪资中排名第2或者第3的薪资
```

```sql
-- 查询每个部门薪资排在第二和第三的员工信息
select
  dname,
  ename,
  hiredate,
  salary,
  nth_value(salary,2) over(partition by dname order by hiredate) as second_score,
  nth_value(salary,3) over(partition by dname order by hiredate) as third_score
from employee;

'dname'	'ename'	'hiredate'	'salary'	'second_score'	'third_score'
研发部		刘备	2021-11-1	3000		null		null
研发部		关羽	2021-11-2	5000		5000		null
研发部		张飞	2021-11-3	7000		5000		7000
研发部		赵云	2021-11-4	7000		5000		7000
研发部		马超	2021-11-5	4000		5000		7000
研发部		黄忠	2021-11-6	4000		5000		7000
销售部		曹操	2021-11-1	2000		null		null
销售部		许褚	2021-11-2	3000		3000		null
销售部		典韦	2021-11-3	5000		3000		5000
销售部		张辽	2021-11-4	6000		3000		5000
销售部		徐晃	2021-11-5	9000		3000		5000
销售部		曹洪	2021-11-6	6000		3000		5000

-- 列表中，【关羽】第二名，【张飞】第三名
-- 出现null，是因为还没遍历到第二行或第三行
```

##### 5）ntile(n) 平均分n组

```sql
用途：将分区中的有序数据分为n个等级，记录等级数
应用场景：将每个部门员工按照入职日期分成4组
```

```sql
-- 将每个部门员工按照入职日期平均分成4组
select
  dname,
  ename,
  hiredate,
  salary,
  ntile(4) over(partition by dname order by hiredate) as second_score
from employee;

'dname'	'ename'	'hiredate'	'salary'	'second_score'
研发部		刘备	2021-11-1	3000		1
研发部		关羽	2021-11-2	5000		1
研发部		张飞	2021-11-3	7000		2
研发部		赵云	2021-11-4	7000		2
研发部		马超	2021-11-5	4000		3
研发部		黄忠	2021-11-6	4000		4
销售部		曹操	2021-11-1	2000		1
销售部		许褚	2021-11-2	3000		1
销售部		典韦	2021-11-3	5000		2
销售部		张辽	2021-11-4	6000		2
销售部		徐晃	2021-11-5	9000		3
销售部		曹洪	2021-11-6	6000		4

-- 遇到不均分，优先把余数分给前面的组
```



## 九、视图

视图（view）是一个虚拟表，数据库中只存放了视图的定义，而并没有存放视图中的数据。

【安全特性】如：社会保险基金表，可以用视图只显示姓名

### 0、语法

```sql
create [or replace] [algorithm = {undefined | merge | temptable}]
view view_name [(column_list)]
as select_statement
[with [cascaded | local] check option]
-- 参数说明：
（0）[or replace]：可选，若视图已存在，执行覆盖。
（1）algorithm：可选项，表示视图选择的算法。
（2）view_name ：表示要创建的视图名称。
（3）column_list：可选项，指定视图中各个属性的名词，默认情况下与SELECT语句中的查询的属性相同。
（4）select_statement：表示⼀个完整的查询语句，将查询记录导⼊视图中。
（5）[with [cascaded | local] check option]：可选项，表示更新视图时要保证在该视图的权限范围之内。
```

### 1、视图的创建

```sql
-- 创建一个数据库
create database mydb6_view;
-- 导入数据表dept、emp
...
-- 创建视图
create view view1_emp 
as 
select ename,job from emp;

-- 查看表和视图
show tables;
show full tables; -- 显示表格类型列[Table_type]

'Tables_in_mydb6_view'	'Table_type'
dept                	BASE TABLE
emp                 	BASE TABLE
view1_emp           	VIEW

-- 使用视图
select * from view1_emp;
```

### 2、视图的修改

```sql
alter view 视图名 as select语句
create or replace view 视图名 as select语句 -- 或者用 create or replace 覆盖

-- 示例
alter view view1_emp
as
select a.deptno,a.dname,a.loc,b.ename,b.sal from dept a, emp b where
a.deptno = b.deptno;
```

### 3、视图的更新（不推荐）

```sql
某些视图是可更新的。也就是说，可以在 UPDATE,DELETE,INSERT等语句中使用它们，以更新基表的内容。
-- 对于可更新的视图，在视图中的行和基表中的行之间必须具有一对一的关系。
-- 如果视图包含下述结构中的任何一种，那么它就是不可更新的：
• 聚合函数 SUM(), MIN(), MAX(), COUNT()等
• DISTINCT
• GROUP BY
• HAVING
• UNION（并集去重） 或 UNION ALL （并集不去重）
• 位于选择列表中的子查询
• JOIN
• FROM 子句中的不可更新视图
• WHERE 子句中的子查询，引用 FROM 子句中的表。
• 仅引用文字值（在该情况下，没有要更新的基本表）
```

- 示例

```sql
-- -------创建视图-------
create or replace view view1_emp
as
select ename,job from emp;
-- -------更新视图-------
update view1_emp set ename = '周瑜' where ename = '鲁肃'; -- 可以修改
insert into view1_emp values('孙权','文员'); -- 不可以插入（基表的其它列不能为空值）
```

```sql
-- -------视图包含聚合函数不可更新-------
create or replace view view2_emp
as
select count(*) cnt from emp;

insert into view2_emp values(100); -- 不可以插入
update view2_emp set cnt = 100; -- 不可以更新
```

```sql
-- 总结：统计后的视图是不能更新进基表的，无意义。
"视图中虽然可以更新数据，但是有很多的限制。一般情况下，最好将视图作为查询数据的虚拟表，而不要通过视图更新数据。"
```

### 4、视图的重命名、删除

```sql
-- 1、重命名
-- rename table 视图名 to 新视图名;
rename table view1_emp to my_view1

-- 2、删除视图
-- drop view 视图名[,视图名…];
drop view if exists view_student;
```



## 十、存储过程（自定义函数）

### 0、介绍及语法

```sql
-- 什么是存储过程（可理解为自定义函数）
• MySQL 5.0 版本开始支持存储过程。
• 简单的说，存储过程就是一组SQL语句集，功能强大，可以实现一些比较复杂的逻辑功能，类似于JAVA语言中的方法；
• 存储过就是数据库 SQL 语言层面的代码封装与重用。

-- 有哪些特性
• 有输入输出参数，可以声明变量，有if/else, case,while等控制语句，通过编写存储过程，可以实现复杂的逻辑功能；
• 函数的普遍特性：模块化，封装，代码复用；
• 速度快，只有首次执行需经过编译和优化步骤，后续被调用可以直接执行，省去以上步骤；
```

- #### 语法

```sql
delimiter 自定义结束符号
create procedure 储存名([ in ,out ,inout ] 参数名数据类形...)
begin
sql语句
end 自定义的结束符合
delimiter ; -- 将结束符号恢复到;
```

```sql
-- 示例
delimiter $$  -- 自定义结束符号为$$
create procedure proc01()
begin
  select empno,ename from emp;
end $$ -- 从$$到end $$，是存储过程的开始和结束
delimiter ;  -- 将结束符号从[$$]恢复到[;]

-- 调用存储过程
call proc01();
```

### 1、变量定义

#### a. 局部变量

```sql
-- 用户自定义，在begin/end块中有效
语法： declare var_name type [default var_value];
        声明    变量名   类型     声明默认值
举例： declare nickname varchar(32);
```

```sql
-- 示例1
delimiter $$
create procedure proc02()
begin
  declare var_name01 varchar(20) default ‘aaa’; -- 定义局部变量
  set var_name01 = ‘zhangsan’; -- 为局部变量赋值
  select var_name01; -- 查询该变量
end $$
delimiter ;

-- 调用存储过程
call proc02();
```

```sql
-- 示例2：还可以使用 SELECT..INTO 语句为变量赋值
delimiter $$
create procedure proc03()
begin
  declare new_name varchar(20) ;
  select ename into new_name from emp where empno=1001;
  select new_name;
end $$
delimiter ;

'注意：当将查询结果赋值给变量时，该查询语句的返回结果只能是单行单列'
-- 调用存储过程
call proc03();
```

#### b. 用户变量

```sql
-- 用户自定义，当前会话（连接）有效。类比java的成员变量
语法： @var_name 
不需要提前声明，使用即声明
```

```sql
delimiter $$
create procedure proc04()
begin
  set @var_name01 = 'ZS';
end $$
delimiter ;

-- 调用存储过程
call proc04(); -- 执行【自定义用户变量】程序
select @var_name01 ; -- 外面也可以看到结果
```

#### c. 系统变量

```sql
• 系统变量又分为'全局变量'与'会话变量'。
• '全局变量'在MYSQL启动的时候由服务器自动将它们初始化为'默认值'，这些默认值可以通过更改my.ini这个文件来更改。
• '会话变量'在每次建立一个新的连接的时候，由MYSQL来初始化。'MYSQL会将当前所有全局变量的值复制一份，来做为会话变量。'
• 也就是说，如果在建立会话以后，没有手动更改过会话变量与全局变量的值，那所有这些变量的值都是一样的。
• 全局变量与会话变量的区别：对全局变量的修改会影响到整个服务器，但是对会话变量的修改，只会影响到当前的会话（也就是当前的数据库连接）。
• 有些系统变量的值是可以利用语句来动态进行更改的，但是有些系统变量的值却是只读的，对于那些可以更改的系统变量，我们可以利用set语句进行更改。
```

##### 1）全局变量

```sql
-- 由系统提供，在整个数据库有效。
语法：
@@global.var_name
```

```sql
-- 查看全局变量
show global variables;
-- 查看某全局变量
select @@global.auto_increment_increment; -- 查看自增长字段初始值
-- 修改全局变量的值
set global sort_buffer_size = 40000;
set @@global.sort_buffer_size = 40000;
```

##### 2）会话变量

```sql
-- 由系统提供，当前会话（连接）有效
语法：
@@session.var_name
```

```sql
-- 查看会话变量
show session variables;
-- 查看某会话变量
select @@session.auto_increment_increment;
-- 修改会话变量的值
set session sort_buffer_size = 50000;
set @@session.sort_buffer_size = 50000;

'重新连接mysql后，全局变量会重新覆盖会话变量'
```

### 2、参数传递

#### 1）in 传入参数

```sql
in 表示传入的参数， 可以传入数值或者变量，即使传入变量，并不会更改变量的值，可以内部更改，仅仅作用在函数范围内。
```

```sql
-- 封装有参数的存储过程，传入员工编号，查找员工信息
delimiter $$
create procedure dec_param01(in var01 int)
begin
  select * from emp where empno = var01;
end $$
delimiter ;

-- 调用存储过程，并传入参数
call dec_param01('1001');
```

```sql
-- 封装有参数的存储过程，可以通过传入部门名和薪资，查询指定部门，并且薪资大于指定值的员工信息
delimiter $$
create procedure dec_param0x(in dname varchar(50),in sal decimal(7,2))
begin
  select * 
  from dept a, emp b 
  where a.dname = dname and b.sal > sal;
end $$
delimiter;

-- 调用存储过程，并传入参数
call dec_param0x('学工部',20000);
```

#### 2）out 传出参数

```sql
-- ---------传出参数：out（类似return）------------------------
use mysql7_procedure;
-- 封装有参数的存储过程，传入员工编号，返回员工名字
delimiter $$
create procedure proc08(in empno int, out out_ename varchar(50) )
begin
  select ename into out_ename 
  from emp 
  where emp.empno = empno;
end $$
delimiter ;

-- 调用存储过程，并传入参数，传出参数
call proc08(1001, @o_ename); -- 给用户变量@o_ename赋值
select @o_ename;
```

```sql
-- 封装有参数的存储过程，传入员工编号，返回员工名字和薪资
delimiter $$
create procedure proc09(in empno int ,out out_ename varchar(50) ,out out_sal
decimal(7,2))
begin
  select ename,sal into out_ename,out_sal -- 分别传参
  from emp 
  where emp.empno = empno;
end $$
delimiter ;

-- 调用存储过程，并传入参数，传出参数
call proc09(1001, @o_dname,@o_sal);
select @o_dname;
select @o_sal;
```

#### 3）inout 传入传出

```sql
inout 表示从外部传入的参数经过修改后可以返回的变量，既可以使用传入变量的值也可以
修改变量的值（即使函数执行完）
```

```sql
-- 传入员工名，拼接部门号，传入薪资，求出年薪
delimiter $$
create procedure proc10(
    inout inout_ename varchar(50),
    inout inout_sal int
)
begin
  select concat(deptno,"_",inout_ename) into inout_ename -- 拼接：部门号_员工
  from emp 
  where ename = inout_ename;
  set inout_sal = inout_sal * 12; -- 求出年薪
end $$
delimiter ;

-- 设置用户变量
set @inout_ename = '关羽';
set @inout_sal = 3000;
-- 调用存储过程，并传入参数，函数自动修改并传出参数
call proc10(@inout_ename, @inout_sal) ;
select @inout_ename; -- 30_关羽（关羽在id为30的部门）
select @inout_sal; -- 36000
```

### 3、控制流程

#### a. IF 语句

```sql
if [真] then [执行语句]
-- 语法
if search_condition_1 then statement_list_1
  [elseif search_condition_2 then statement_list_2] ...
  [else statement_list_n]
end if
```

```sql
-- 输入学生的成绩，来判断成绩的级别：
/*
score < 60 :不及格
score >= 60 , score <80 :及格
score >= 80 , score < 90 :良好
score >= 90 , score <= 100 :优秀
score > 100 :成绩错误
*/
delimiter $$
create procedure proc_12_if(in score int)
begin
  if score < 60 then
    select '不及格';
  elseif score < 80 then
    select '及格' ;
  elseif score >= 80 and score < 90 then
    select '良好';
  elseif score >= 90 and score <= 100 then
    select '优秀';
  else
    select '成绩错误';
  end if;
end $$
delimiter ;

-- 调用存储过程
call proc_12_if(120);
```



