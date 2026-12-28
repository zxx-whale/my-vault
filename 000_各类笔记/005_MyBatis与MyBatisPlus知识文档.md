---
title: MyBatis 与 MyBatis-Plus 知识文档
tags: [MyBatis, MyBatis-Plus, ORM, 持久层, SQL注入, 面试]
created: 2026-12-28
---

# MyBatis 与 MyBatis-Plus 知识文档

> 版本基准：**MyBatis 3.5.x**、mybatis-spring-boot-starter 2.3.x（Boot 3 用 3.0.x）、**MyBatis-Plus 3.5.x**。
> 学习目标：能画出 MyBatis 执行流程、能把 `#{}` 与 `${}` 讲透到原理层、能选对 ResultMap / 动态 SQL / 缓存策略、能把 MP 的坑说成面试答案。

---

# 第一部分 MyBatis

## 一、MyBatis 是什么

MyBatis 是一个**半自动的 ORM 框架**（准确说是"SQL 映射框架"）：**SQL 由你写，映射由它做**。

- 你写 SQL（XML 或注解），它负责：参数绑定、执行、结果集转对象、事务、缓存、插件。
- 它不生成 SQL，不猜你的意图，所以你写的 SQL 就是最终跑的 SQL —— 完全可控、可优化。

**对比原生 JDBC 的样板代码**

```java
// 原生 JDBC 查一个用户，20 行起步
Connection conn = null;
PreparedStatement ps = null;
ResultSet rs = null;
try {
    conn = DriverManager.getConnection(url, user, pwd);
    ps = conn.prepareStatement("select id, name, age from t_user where id = ?");
    ps.setLong(1, id);
    rs = ps.executeQuery();
    if (rs.next()) {
        User u = new User();
        u.setId(rs.getLong("id"));       // 列名和属性名得自己对应
        u.setName(rs.getString("name")); // 加一列就要改一次代码
        u.setAge(rs.getInt("age"));
        return u;
    }
} catch (SQLException e) {
    throw new RuntimeException(e);
} finally {
    if (rs != null) try { rs.close(); } catch (SQLException ignored) {}
    if (ps != null) try { ps.close(); } catch (SQLException ignored) {}
    if (conn != null) try { conn.close(); } catch (SQLException ignored) {}
}
return null;
```

同样的事，MyBatis 只要两处：

```java
User user = userMapper.selectById(1L);          // 一行调用
```

```xml
<select id="selectById" resultType="User">
    select id, name, age from t_user where id = #{id}
</select>
```

**JDBC 的六个痛点与 MyBatis 的对应解法**

| JDBC 痛点 | 后果 | MyBatis 的解法 |
| --- | --- | --- |
| 获取/释放连接、Statement、ResultSet 一堆 try-finally | 忘关就连接泄漏 | SqlSession / 连接池统一管理，自动关闭 |
| SQL 硬编码在 Java 里 | 改 SQL 要重新编译 | SQL 放 XML，改完不用编译 |
| 参数手写 `ps.setXxx(1, ...)` | 下标写错、类型写错 | `#{}` + TypeHandler 自动绑定 |
| 结果集手写 `rs.getXxx("列")` | 加字段就要改代码 | ResultMap / 自动驼峰映射 |
| 列名与属性名不一致要手动转 | 大量重复代码 | `mapUnderscoreToCamelCase` 一行配好 |
| 没有缓存、没有插件、没有动态 SQL | 重复查询、手拼字符串 | 一级/二级缓存、Interceptor、`<if>/<foreach>` |

**MyBatis 和 Hibernate/JPA 的根本区别**

| 维度 | MyBatis | JPA / Hibernate |
| --- | --- | --- |
| 定位 | 半自动，SQL 手写 | 全自动，对象模型生成 SQL |
| SQL 控制 | 100% 可控，易调优 | 生成的 SQL 常不可控，调优靠猜 |
| 移植性 | 差（SQL 绑数据库方言） | 好（换库基本不改） |
| 单表 CRUD | 要写 SQL，繁琐 | 一行 `save` / `findById` 搞定 |
| 复杂多表报表 | 手写 SQL 很爽 | 很难写、很别扭 |
| 学习成本 | 低（会 SQL 就会） | 高（会话、脏检查、延迟加载一堆概念） |

> 国内的现实选择：**MyBatis 为主流，单表 CRUD 的重复劳动由 MyBatis-Plus 补掉**。

---

## 二、核心组件与执行流程

### 2.1 六大核心组件

| 组件 | 职责 | 是否线程安全 |
| --- | --- | --- |
| `SqlSessionFactoryBuilder` | 读配置，构建工厂。**用完即丢** | — |
| `SqlSessionFactory` | 生产 SqlSession，全局单例 | ✅ 安全 |
| `SqlSession` | 一次会话：执行 SQL、拿 Mapper、管事务、管一级缓存 | ❌ 非线程安全 |
| `Executor` | 执行器：调度 StatementHandler + 一/二级缓存 | ❌ 绑定在 SqlSession 上 |
| `StatementHandler` | 拿 Connection、创建 PreparedStatement、执行 | ❌ |
| `ParameterHandler` / `ResultSetHandler` | 参数绑定 / 结果集映射 | ❌ |

**Configuration 是隐藏的主角**：一个应用只有一份，里面装着全部 `MappedStatement`（每条 SQL 一个）、`TypeHandlerRegistry`、`MapperRegistry`、`InterceptorChain`、`Environment`。所有 XML 解析的终点就是往它里面塞对象。

### 2.2 执行流程图

```
① 启动阶段（一次）
   mybatis-config.xml + Mapper.xml + 注解
            │  XMLConfigBuilder / XMLMapperBuilder 解析
            ▼
      Configuration  ←── 装着 MappedStatement(每条SQL一个)、TypeHandler、插件链、Environment
            │  new SqlSessionFactoryBuilder().build(in)
            ▼
      SqlSessionFactory（单例，线程安全）

② 运行阶段（每次请求）
      SqlSessionFactory.openSession()
            ▼
      SqlSession（一次请求 / 一个事务一个，非线程安全）
            │ getMapper(UserMapper.class)
            ▼
      MapperProxy（JDK 动态代理，不需要实现类）
            │ 拼 statementId = "全限定接口名" + "." + "方法名"
            ▼
③    Executor（CachingExecutor 装饰 SimpleExecutor/ReuseExecutor/BatchExecutor）
            │  ├─ 查一级缓存 localCache（PerpetualCache，SqlSession 级）
            │  ├─ 查二级缓存（TransactionalCache，namespace 级）
            │  └─ ★ 插件织入点 1：Executor.query / update
            ▼
④    StatementHandler（RoutingStatementHandler → PreparedStatementHandler）
            │  ★ 插件织入点 2：prepare / parameterize / query
            │  applyPlugin 生成 BoundSql（把 #{} 变成 ?）
            │  connection.prepareStatement(sql)
            ├──▶ ParameterHandler  ★ 插件织入点 3：setParameters
            │        用 TypeHandler 把参数塞进 1..N 号占位符
            ▼
⑤    ps.execute()  ──▶  数据库
            ▼
⑥    ResultSetHandler  ★ 插件织入点 4：handleResultSets
            │  按 ResultMap 的映射规则 / 自动映射（驼峰）组装成对象
            ▼
      返回 List<T> 或 T  ──▶  MapperProxy 返回给调用方
            ▼
      SqlSession.close()（Spring 下由 SqlSessionTemplate 管，事务内延后到事务结束）
```

**一句话记流程**：`Factory → Session → Executor → StatementHandler → (ParameterHandler | ResultSetHandler) → 数据库`。

### 2.3 Executor 的三种实现

| 实现 | 特点 | 何时用 |
| --- | --- | --- |
| `SimpleExecutor` | 每次执行新建 Statement，用完关（**默认**） | 一般场景 |
| `ReuseExecutor` | 按 SQL 文本复用 Statement | 同 SQL 高频执行 |
| `BatchExecutor` | 攒着，`flushStatements()` 一次性提交 | 批量 insert/update |
| `CachingExecutor` | **装饰器**，套在上面三者外面，负责二级缓存 | 始终存在 |

---

## 三、mybatis-config.xml 核心配置

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>

    <!-- 1. 属性：可外部化，优先级 properties 文件 < property < 方法参数 -->
    <properties resource="db.properties"/>

    <!-- 2. 设置：全部行为开关都在这 -->
    <settings>
        <!-- 下划线列名自动映射到驼峰属性：user_name -> userName -->
        <setting name="mapUnderscoreToCamelCase" value="true"/>
        <!-- 二级缓存总开关，默认 true（但要生效还得在 mapper 里加 <cache/>） -->
        <setting name="cacheEnabled" value="true"/>
        <!-- 全局懒加载开关，默认 false -->
        <setting name="lazyLoadingEnabled" value="true"/>
        <!-- 3.4.5 起默认 false：只加载被调用的属性，不把整个对象的所有延迟属性一起加载 -->
        <setting name="aggressiveLazyLoading" value="false"/>
        <!-- 拿自增主键：INSERT 后把主键回填到对象属性 -->
        <setting name="useGeneratedKeys" value="true"/>
        <!-- 一级缓存范围：SESSION(默认) / STATEMENT(等于关掉一级缓存) -->
        <setting name="localCacheScope" value="SESSION"/>
        <!-- 值为 null 时也调用 setNull，需配合 jdbcType（Oracle 必须） -->
        <setting name="jdbcTypeForNull" value="NULL"/>
        <!-- 打印 SQL，仅开发环境 -->
        <setting name="logImpl" value="STDOUT_LOGGING"/>
        <!-- 允许任意方法返回多结果集（存储过程用） -->
        <setting name="callSettersOnNulls" value="true"/>
        <!-- 延迟加载的代理工具 -->
        <setting name="proxyFactory" value="JAVASSIST"/>
    </settings>

    <!-- 3. 类型别名：XML 里就能写 User 而不是 com.x.demo.entity.User -->
    <typeAliases>
        <!-- 单个别名，默认别名是类名首字母小写 user -->
        <typeAlias alias="User" type="com.x.demo.entity.User"/>
        <!-- 包扫描（推荐）：包下所有类以类名(大小写不敏感)为别名 -->
        <package name="com.x.demo.entity"/>
    </typeAliases>

    <!-- 4. 类型处理器：自定义枚举/JJSON/加密字段的转换 -->
    <typeHandlers>
        <typeHandler handler="com.x.demo.handler.EncryptTypeHandler"
                     javaType="java.lang.String" jdbcType="VARCHAR"/>
    </typeHandlers>

    <!-- 5. 环境：可配多套（开发/测试/生产），default 选中哪套 -->
    <environments default="dev">
        <environment id="dev">
            <!-- 事务管理器：JDBC = 用 Connection 的 commit/rollback；MANAGED = 交给容器 -->
            <transactionManager type="JDBC"/>
            <!-- 数据源：POOLED(连接池) / UNPOOLED / JNDI -->
            <dataSource type="POOLED">
                <property name="driver" value="${jdbc.driver}"/>
                <property name="url" value="${jdbc.url}"/>
                <property name="username" value="${jdbc.username}"/>
                <property name="password" value="${jdbc.password}"/>
                <property name="poolMaximumActiveConnections" value="10"/>
            </dataSource>
        </environment>
    </environments>

    <!-- 6. 映射器：三种注册方式，任选其一 -->
    <mappers>
        <!-- resource：走 classpath，最常用 -->
        <mapper resource="mapper/UserMapper.xml"/>
        <!-- class：注册接口，要求 XML 与接口同包同名 -->
        <mapper class="com.x.demo.mapper.UserMapper"/>
        <!-- package 批量扫描（推荐）：同名 XML 自动被加载 -->
        <package name="com.x.demo.mapper"/>
    </mappers>

</configuration>
```

### 3.1 三个最常被问的 setting

| 配置 | 默认值 | 作用 | 关了会怎样 |
| --- | --- | --- | --- |
| `mapUnderscoreToCamelCase` | `false` | `user_name` → `userName` 自动映射 | 每个下划线字段都得手写 `<resultMap>`，否则字段全是 null |
| `cacheEnabled` | `true` | 二级缓存总开关 | 光配了 `<cache/>` 也不生效（一级缓存不受它控制） |
| `lazyLoadingEnabled` | `false` | 关联对象延迟加载 | `association`/`collection` 全都一次性查出来，N+1 更严重 |

> **配置优先级**（从低到高）：`<properties>` 里引用的外部文件 → `<properties>` 内联 property → `SqlSessionFactoryBuilder.build(reader, props)` 传入 → 代码里 `configuration.setXxx()`。

### 3.2 SpringBoot 里的等价写法（实际项目基本不用 xml）

```yaml
mybatis:
  mapper-locations: classpath*:/mapper/**/*.xml
  type-aliases-package: com.example.demo.entity
  configuration:
    map-underscore-to-camel-case: true
    cache-enabled: false        # 项目里基本不用二级缓存
    lazy-loading-enabled: false
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```

**SpringBoot 下 `environments` 整段都不用配**，数据源由 Spring 的 `DataSource` 接管，MyBatis 只是从容器里拿现成的。

---

## 四、Mapper 接口 + XML

### 4.1 最小完整例子

```java
public interface UserMapper {
    User selectById(Long id);
    List<User> selectByAge(@Param("age") Integer age);
    int insert(User user);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<!-- namespace 必须 = 接口的全限定名，这是绑定的唯一凭据 -->
<mapper namespace="com.x.demo.mapper.UserMapper">

    <select id="selectById" resultType="com.x.demo.entity.User">
        select id, name, age, create_time from t_user where id = #{id}
    </select>

    <select id="selectByAge" resultType="com.x.demo.entity.User">
        select id, name, age from t_user where age = #{age}
    </select>

    <insert id="insert" useGeneratedKeys="true" keyProperty="id">
        insert into t_user(name, age, create_time) values(#{name}, #{age}, #{createTime})
    </insert>

</mapper>
```

### 4.2 绑定规则：三处必须对上

| 位置 | 必须等于 |
| --- | --- |
| XML 的 `namespace` | Mapper 接口的**全限定名** |
| XML 每个标签的 `id` | 接口的**方法名** |
| 方法的参数/返回值 | `parameterType`（可省）/`resultType`（必填或 resultMap） |

真正的 **statementId = `namespace + "." + id`**，例如 `com.x.demo.mapper.UserMapper.selectById`。`MapperProxy` 就是靠这个方法名拼出来的字符串去 `Configuration` 里找 `MappedStatement`。

### 4.3 为什么不用写实现类

启动时（`MapperRegistry.addMapper`）对每个 Mapper 接口做一次：

```java
// 伪代码，源码在 org.apache.ibatis.binding.MapperProxyFactory
MapperProxy<T> proxy = new MapperProxy<>(sqlSession, mapperInterface, methodCache);
return (T) Proxy.newProxyInstance(mapperInterface.getClassLoader(), new Class[]{mapperInterface}, proxy);
```

调用 `userMapper.selectById(1L)` 时，实际走 `MapperProxy.invoke()`：

1. 方法来自 `Object`（toString/hashCode）→ 直接反射调用，不查库。
2. 是 default 方法 → 走 `invokeDefaultMethod`。
3. 否则 → 取出/创建 `MapperMethod`（缓存到 `methodCache`，一个方法只解析一次）。
4. `MapperMethod.execute()` 里根据 `SqlCommand.getType()`（SELECT/INSERT/UPDATE/DELETE）分派到 `sqlSession.selectOne / insert / update / delete`。
5. `SqlCommand` 的名字就是 `接口全限定名.方法名`，用它在 Configuration 里找 MappedStatement。

所以：**接口是契约，XML 是实现，动态代理是粘合剂**。你不需要写实现类，也写不了（写了会冲突/代理不生效）。

### 4.4 常见启动错误

```
org.apache.ibatis.binding.BindingException:
Invalid bound statement (not found): com.x.demo.mapper.UserMapper.selectById
```

**必查五项**：

| 检查点 | 常见错法 |
| --- | --- |
| `namespace` 是否等于接口全限定名 | 只写了 `UserMapper` |
| XML 的 `id` 是否等于方法名 | 大小写不一致、拼错 |
| `mapper-locations` 是否扫到 XML | yml 没配，或 XML 放在 `src/main/java` 下没配 resources |
| Maven 是否把 XML 打进 jar | 放 java 目录下必须在 pom 里配 `<resources>` 包含 `**/*.xml` |
| 方法是否重载 | MyBatis **不支持方法重载**（statementId 只能有一个） |

---

## 五、参数传递

### 5.1 五种情况

| 场景 | 接口写法 | XML 取值 |
| --- | --- | --- |
| **单个简单参数** | `User selectById(Long id)` | `#{id}`、`#{value}`、`#{随便什么}` 都能取到（只有一个参数时不校验名字） |
| **多个参数** | `(User u, Integer age)` 不用注解 | 只能 `#{param1}`/`#{param2}` 或 `#{arg0}`/`#{arg1}` |
| **多个参数 + @Param** | `(@Param("name") String n, @Param("age") Integer a)` | `#{name}`、`#{age}` ✅ 推荐 |
| **Map** | `selectByMap(Map<String,Object> map)` | `#{任意key}` |
| **POJO** | `insert(User user)` | `#{name}`（属性名）、`#{dept.deptName}`（级联） |
| **集合/数组** | `selectByIds(List<Long> ids)` | `<foreach collection="list">`；数组用 `collection="array"`；配了 `@Param("ids")` 就用 `ids` |

### 5.2 为什么多参不加 @Param 就只能写 param1

`ParamNameResolver` 的逻辑：

- 方法只有 **1 个参数且没有 @Param** → 直接把该参数作为整个 `parameterObject`，`#{}` 里写啥都行。
- 参数 **≥2 个** → 打包成 `ParamMap`，key 是 `@Param` 的值；没加注解的补上 `param1..paramN` 和 `arg0..argN-1`。

```java
// 没加 @Param：XML 里写 #{name} 会报
// BindingException: Parameter 'name' not found. Available parameters are [arg1, arg0, param1, param2]
List<User> select(String name, Integer age);
```

**结论：多参数一律加 `@Param`**，可读性 + 稳定性双赢。

### 5.3 parameterType 为什么可以省

MyBatis 3.x 内部靠 `ParamNameResolver` + `TypeHandlerRegistry` 在运行时拿到参数的实际类型，然后按类型挑 `TypeHandler` 去 `setXxx`。所以 `parameterType` 是**冗余信息**。

| 什么时候必须写 | 例子 |
| --- | --- |
| 需要指定 `jdbcType`（Oracle null 值报错） | 直接在 `#{}` 里写：`#{name,jdbcType=VARCHAR}` |
| 需要指定 `typeHandler`（枚举/JSON/加密字段） | `#{config,typeHandler=com.x.JsonTypeHandler}` |
| 存储过程 `mode=OUT` 参数 | `#{result,mode=OUT,jdbcType=CURSOR,javaType=ResultSet,resultMap=xxx}` |

### 5.4 `#{}` 里能写的完整属性

```
#{property, javaType=int, jdbcType=NUMERIC, typeHandler=MyHandler, mode=IN, resultMap=xxx, numericScale=2}
```

| 属性 | 作用 |
| --- | --- |
| `javaType` | Java 侧类型，一般自动推断 |
| `jdbcType` | 数据库类型，值可能为 null 时必须给（Oracle） |
| `typeHandler` | 指定自定义处理器，覆盖全局注册 |
| `numericScale` | 保留小数位 |

---

## 六、【重点】`#{}` 与 `${}` 的区别

这是 MyBatis 面试出现频率最高的一题，也是真实项目里最常见的安全漏洞来源。

### 6.1 一句话结论

> `#{}` 是 **PreparedStatement 的占位符 `?`**，参数作为**值**传过去，SQL 语法固定；
> `${}` 是 **字符串原样拼接**，参数成为 **SQL 文本的一部分**，会参与语法解析。

### 6.2 源码层面的差别

**`#{}` 的路径**

```
XML:  where id = #{id}
  ↓ XMLScriptBuilder 生成 StaticTextSqlNode / 动态节点
  ↓ SqlSourceBuilder（关键）
    GenericTokenParser 把 #{id} 换成 "?"
    同时生成 ParameterMapping{property="id", javaType=Long, typeHandler=LongTypeHandler}
  ↓ 得到 ParameterMappingTokenHandler 结果 + StaticSqlSource
  ↓ 执行时 BoundSql{sql="where id = ?", parameterMappings=[...]}
  ↓ ParameterHandler.setParameters()
    ps.setLong(1, 值)     ← 值在这一步才进入 JDBC，永远不参与 SQL 解析
```

**`${}` 的路径**

```
XML:  order by ${sortColumn}
  ↓ XMLScriptBuilder 遇到 ${} 生成 TextSqlNode（注意：不是 StaticTextSqlNode）
  ↓ TextSqlNode.apply(dynamicContext)
    GenericTokenParser 直接取出参数值，String 拼进去
  ↓ 结果：sql = "order by create_time"（字符串，参数已经是 SQL 的一部分）
  ↓ 没有任何 ParameterMapping，没有占位符
  ↓ 直接把这段文本交给数据库编译
```

**核心点**：`${}` 发生在**构建 SQL 文本**阶段（早于编译）；`#{}` 发生在 **设置参数**阶段（晚于编译）。前者污染语法，后者只是数据。

### 6.3 对比表（背这张表就够）

| 对比项 | `#{}` | `${}` |
| --- | --- | --- |
| 底层机制 | PreparedStatement 的 `?` 占位符 | 字符串拼接（`TextSqlNode`） |
| 处理时机 | 执行时由 `ParameterHandler` 绑定 | 解析时由 `GenericTokenParser` 替换 |
| 是否预编译 | ✅ SQL 结构先编译，值后绑定 | ❌ 拼完再整体编译 |
| 是否自动加引号 | ✅ 字符串自动带 `'` | ❌ 要自己写引号 |
| 类型处理 | ✅ 走 TypeHandler，自动转类型 | ❌ 全靠 toString |
| SQL 注入 | ✅ 免疫 | ❌ 有注入风险 |
| 能否复用执行计划 | ✅ 同结构 SQL 可复用 | ❌ 每次文本不同，无法复用 |
| 能否用于表名/列名 | ❌ 不支持（`?` 只能当值） | ✅ 唯一选择 |
| 常见用途 | 99% 的 where 条件值、insert 值 | 动态表名、动态列名、order by、分表后缀 |

### 6.4 SQL 注入演示

**① 字符串型注入（最经典）**

```java
// 危险写法
@Select("select id, name, balance from t_account where name = '${name}'")
Account findByName(@Param("name") String name);
```

传 `name = ' or '1'='1`，最终 SQL 变成：

```sql
select id, name, balance from t_account where name = '' or '1'='1'
-- 条件恒真，全表返回
```

传 `name = x' union select 1,user(),database() -- `：

```sql
select id, name, balance from t_account where name = 'x' union select 1,user(),database() -- '
-- 直接把数据库名、当前用户拖出来
```

**② 数字型注入**

```xml
<select id="findById" resultType="Account">
    select * from t_account where id = ${id}
</select>
```

传 `id = 1 or 1=1`：

```sql
select * from t_account where id = 1 or 1=1   -- 全表
```

> 注意：数字型连引号都不用闭合，`${}` 更危险。

**③ order by 注入（`${}` 的"必须用"场景，也是重灾区）**

```xml
<select id="page" resultType="User">
    select * from t_user order by ${sortColumn} ${sortOrder}
</select>
```

正常传 `create_time desc`。攻击者传 `sortColumn = (select 1 from (select sleep(3))x)`：

```sql
select * from t_user order by (select 1 from (select sleep(3))x) asc
-- 每个请求延迟 3 秒 → 时间盲注，可以一位一位猜数据
```

再如 `sortColumn = id,(case when substr(database(),1,1)='t' then id else name end)` → 布尔盲注；`extractvalue(1,concat(0x7e,(select user())))` → 报错注入。

> MySQL 默认不开多语句，所以 `;drop table` 一般打不进去；但**盲注、报错注入、union 拖库**完全够用，别以为"不能 drop 就没事"。

**④ 为什么 `#{}` 能防住**

```sql
-- 最终执行的 SQL 结构，编译期就固定了
select id, name, balance from t_account where name = ?
```

`' or '1'='1` 这串东西在编译完成后才作为**一个字符串值**塞进第 1 个占位符。数据库已经知道"第 1 个问号是个字符串值"，它再长、再带引号也只是字符串内容，不会重新变成语法。

> 加固话术：PreparedStatement 的安全来自**「值不参与语法解析」**，预编译缓存只是顺带的性能收益。

### 6.5 什么时候必须用 `${}`

| 场景 | 例子 | 为什么 `#{}` 不行 |
| --- | --- | --- |
| 动态表名 | `select * from ${tableName} where id = #{id}` | 表名不是"值"，`?` 不能当表名 |
| 分表后缀 | `select * from t_order_${year}` | 同上，表名结构 |
| 动态列名 | `select ${columns} from t_user` | 列名不能参数化 |
| order by / group by 字段 | `order by ${sortColumn} ${sortOrder}` | 排序字段是标识符，不是值 |
| SQL 片段整体拼接 | `where ${condition}` | 整段语法 |
| MP 多表自定义 SQL | `where ${ew.customSqlSegment}` | Wrapper 生成的 `where` 片段（其内部值已是 `#{}`，安全） |

### 6.6 如何安全地使用 `${}`

**原则：`${}` 里的值绝不能直接来自前端，必须经过服务端白名单。**

**① 枚举/常量白名单（最推荐，最简单）**

```java
private static final Set<String> SORT_WHITELIST =
        Set.of("id", "name", "age", "create_time");

public List<User> page(String sortColumn, String sortOrder) {
    String column = SORT_WHITELIST.contains(sortColumn) ? sortColumn : "id";
    String order = "desc".equalsIgnoreCase(sortOrder) ? "desc" : "asc";
    return userMapper.page(column, order);
}
```

**② 枚举映射（业务语义更清晰）**

```java
public enum SortField {
    ID("id"), NAME("name"), CREATE_TIME("create_time");
    private final String column;
    SortField(String column) { this.column = column; }
    public String column() { return column; }
}
// 前端传 ID/NAME/CREATE_TIME，服务端 SortField.valueOf(x).column()
```

**③ 正则白名单（表名/列名兜底）**

```java
private static final Pattern SAFE_IDENTIFIER = Pattern.compile("^[A-Za-z_][A-Za-z0-9_]{0,63}$");

public String safeTable(String table) {
    if (!SAFE_IDENTIFIER.matcher(table).matches()) {
        throw new IllegalArgumentException("非法表名");
    }
    return table;
}
```

**④ MyBatis-Plus 自带的注入检查**

```java
import com.baomidou.mybatisplus.core.toolkit.SqlInjectionUtils;

// 命中 sql 关键字(select|update|delete|insert|where|union|sleep|extractvalue ...) 直接抛异常
SqlInjectionUtils.check(sortColumn);
```

**⑤ 反例清单**

| 反例 | 正确做法 |
| --- | --- |
| `where name = '${name}'` | `where name = #{name}` |
| `where name like '%${name}%'` | `where name like concat('%', #{name}, '%')` |
| `where id in (${ids})` | `<foreach collection="ids" item="id" open="(" separator="," close=")">#{id}</foreach>` |
| `limit ${offset}, ${size}` | `limit #{offset}, #{size}`（limit 的值可以是参数） |
| 把 `${}` 放在引号内 `'${x}'` | 引号 + `${}` 是双重错误：既有注入，又会被拼成 `''` |

### 6.7 一个高频追问：`${}` 一定不安全吗？

不是。判定标准是**值的来源可控性**：

| 值的来源 | 是否安全 |
| --- | --- |
| 硬编码常量、枚举、白名单校验后的值 | ✅ 安全 |
| 数据库里读出来的、可信配置 | ⚠️ 基本安全（但配置被改也危险） |
| 前端参数、HTTP header、URL path | ❌ 绝对不安全 |
| 第三方接口返回值 | ❌ 不可信 |

---

## 七、ResultMap

### 7.1 为什么需要 ResultMap

- 列名与属性名不一致（`user_name` → `userName`）→ 靠 `mapUnderscoreToCamelCase` 能救，但**不一致命名**（`u_name`）救不了。
- 需要一对一/一对多关联映射。
- 需要类型处理器、`discriminator` 多态映射。
- 需要复用映射规则（`<resultMap>` + `<include>`/继承 `extends`）。

### 7.2 基础字段映射

```xml
<resultMap id="BaseMap" type="com.x.demo.entity.User">
    <!-- id：主键。一对多嵌套时必须有，靠它去重否则主表数据会重复 -->
    <id column="id" property="id"/>
    <result column="user_name" property="userName"/>
    <result column="create_time" property="createTime"/>
    <!-- 列不存在于对象里，也能塞进 Map 属性 -->
    <result column="ext_info" property="extInfo" typeHandler="com.x.JsonTypeHandler"/>
</resultMap>

<select id="selectById" resultMap="BaseMap">
    select id, user_name, create_time from t_user where id = #{id}
</select>
```

**`resultType` vs `resultMap`**：二选一，不能同时用（同时写 `resultMap` 生效，`resultType` 被忽略）。

### 7.3 association 一对一（两种写法）

**写法 A：嵌套结果映射（一条 SQL，推荐）**

```xml
<resultMap id="UserWithDept" type="User" extends="BaseMap">
    <association property="dept" javaType="Dept" columnPrefix="d_">
        <id column="id" property="id"/>
        <result column="dept_name" property="deptName"/>
    </association>
</resultMap>

<select id="selectWithDept" resultMap="UserWithDept">
    select u.*, d.id as d_id, d.dept_name as d_dept_name
    from t_user u left join t_dept d on u.dept_id = d.id
    where u.id = #{id}
</select>
```

**写法 B：嵌套查询（两条 SQL，默认会 N+1）**

```xml
<resultMap id="UserWithDept2" type="User">
    <id column="id" property="id"/>
    <association property="dept" column="dept_id"
                 select="com.x.demo.mapper.DeptMapper.selectById"
                 fetchType="lazy"/>
</resultMap>
```

| 写法 | SQL 条数 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 嵌套结果（join） | 1 | 快，无 N+1 | SQL 复杂，列名要防冲突 |
| 嵌套查询（select） | 1 + N | SQL 简单、可复用 | **N+1**，需配懒加载 |

### 7.4 collection 一对多

```xml
<resultMap id="DeptWithUsers" type="Dept">
    <id column="id" property="id"/>
    <result column="dept_name" property="deptName"/>
    <collection property="users" ofType="User" columnPrefix="u_">
        <id column="id" property="id"/>
        <result column="name" property="name"/>
    </collection>
</resultMap>

<select id="selectWithUsers" resultMap="DeptWithUsers">
    select d.id, d.dept_name,
           u.id as u_id, u.name as u_name, u.dept_id as u_dept_id
    from t_dept d left join t_user u on u.dept_id = d.id
    where d.id = #{id}
</select>
```

**必踩的坑**：`<collection>` 里不写 `<id>`，或者主表 `<id>` 漏写 → MyBatis 无法判断哪几行属于同一个 Dept，结果就是 **Dept 对象重复 N 份，每份塞一个 User**。

> 原理：MyBatis 判断"是否同一行主对象"靠 `<id>` 标记的列值。没有 `<id>` 时退化为比较整个对象的属性，字段一多就容易判定失败。

### 7.5 懒加载

```xml
<!-- 全局 -->
<setting name="lazyLoadingEnabled" value="true"/>
<setting name="aggressiveLazyLoading" value="false"/>
```

```xml
<!-- 单个关联上覆盖 -->
<association property="dept" column="dept_id"
             select="com.x.demo.mapper.DeptMapper.selectById"
             fetchType="lazy"/>
```

| 概念 | 说明 |
| --- | --- |
| `lazyLoadingEnabled` | 总开关，默认 false |
| `aggressiveLazyLoading` | true = 访问任意属性就把**所有**延迟属性都加载；false（3.4.5+ 默认）= 只加载被访问的那个 |
| `fetchType` | 单个关联上覆盖全局，`lazy` / `eager` |
| 实现 | JAVASSIST / CGLIB 生成代理对象，第一次调 getter 时才查库 |

**坑**：懒加载要求 SqlSession 还活着。Service 层返回实体给 Controller，Jackson 序列化时触发 getter → SqlSession 已关 → `LazyInitializationException`（或直接拿不到数据）。**所以 Web 项目基本不开懒加载，宁可 join 一次查完。**

### 7.6 N+1 问题

```
1 条 SQL 查出 N 个部门  +  每个部门各 1 条 SQL 查用户  =  1 + N 条
```

| 解决方案 | 做法 | 适用 |
| --- | --- | --- |
| 嵌套结果映射 | 用 join 一次查完，`<collection>` 内嵌 resultMap | ✅ 首选 |
| 懒加载 | 只有真正用到才查 | 列表页用不上关联时 |
| 二级缓存 | 关联查询命中缓存 | 关联数据基本不变 |
| 手写两次查询 + 内存组装 | 先查主表 ids，再 `where dept_id in (...)`，代码里 group by | 复杂场景、数据量大 |

**面试话术**：N+1 的根因是"逐条触发关联查询"，本质是 RPC/IO 次数放大。解决靠把 N 次查询合成 1 次（join 或 in 批量）。

---

## 八、动态 SQL

### 8.1 标签总览

| 标签 | 作用 | 典型用法 |
| --- | --- | --- |
| `<if>` | 条件拼接 | `test="name != null and name != ''"` |
| `<choose>/<when>/<otherwise>` | 多选一（switch） | 只命中一个分支 |
| `<where>` | 自动加 `where`，并**去掉开头多余的 AND/OR** | 替代手写 `where 1=1` |
| `<set>` | 自动加 `set`，并**去掉末尾多余的逗号** | update 动态字段 |
| `<trim>` | 通用版 where/set，自定义前后缀与裁剪 | `prefix="(" suffix=")" prefixOverrides="AND |OR "` |
| `<foreach>` | 遍历集合 | in 查询、批量 insert |
| `<sql>` + `<include>` | SQL 片段复用 | 列名列表、公共条件 |
| `<bind>` | 在 OGNL 上下文里创建变量 | `like` 拼接 |

### 8.2 if + where

```xml
<select id="search" resultType="User">
    select * from t_user
    <where>
        <if test="name != null and name != ''">
            and name like concat('%', #{name}, '%')
        </if>
        <if test="minAge != null">
            and age &gt;= #{minAge}
        </if>
        <if test="maxAge != null">
            and age &lt;= #{maxAge}
        </if>
    </where>
</select>
```

- `<where>` 只在一个条件都没命中时不输出 `where`（避免 `select * from t_user where` 语法错）。
- `&gt;` `&lt;` 是 XML 转义；也可以整段包 `<![CDATA[ age >= #{minAge} ]]>`。

### 8.3 choose / when / otherwise

```xml
<select id="find" resultType="User">
    select * from t_user
    <where>
        <choose>
            <when test="id != null">id = #{id}</when>
            <when test="name != null">name = #{name}</when>
            <otherwise>age &gt; 0</otherwise>
        </choose>
    </where>
</select>
```

### 8.4 set（动态 update）

```xml
<update id="updateSelective">
    update t_user
    <set>
        <if test="name != null">name = #{name},</if>
        <if test="age != null">age = #{age},</if>
        <if test="updateTime != null">update_time = #{updateTime},</if>
    </set>
    where id = #{id}
</update>
```

`<set>` 会自动删掉最后一个多余的逗号，一个字段都没命中时会生成 `update t_user where id=?`（语法错误）—— 所以业务层要保证至少传一个字段。

### 8.5 trim（where/set 的通用版）

```xml
<!-- 等价于 <where> -->
<trim prefix="WHERE" prefixOverrides="AND |OR ">
    <if test="name != null">and name = #{name}</if>
</trim>

<!-- 等价于 <set> -->
<trim prefix="SET" suffixOverrides=",">
    <if test="name != null">name = #{name},</if>
</trim>
```

### 8.6 foreach（三种场景）

```xml
<!-- ① in 查询：注意不能写 in (${ids}) -->
<select id="selectByIds" resultType="User">
    select * from t_user where id in
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
</select>

<!-- ② 批量 insert（一条 SQL，比循环 insert 快得多） -->
<insert id="insertBatch">
    insert into t_user(name, age) values
    <foreach collection="list" item="u" separator=",">
        (#{u.name}, #{u.age})
    </foreach>
</insert>

<!-- ③ 动态 or 条件 -->
<select id="searchOr" resultType="User">
    select * from t_user where
    <foreach collection="names" item="n" separator=" or ">
        name = #{n}
    </foreach>
</select>
```

| `collection` 取值 | 场景 |
| --- | --- |
| `list` | 参数是 `List` 且没加 `@Param` |
| `array` | 参数是数组且没加 `@Param` |
| 自定义名 | 加了 `@Param("ids")` 就用 `ids`；对象属性用 `user.ids` |
| `map` | 参数是 Map，取 `map` 或用包名 |

**`@Param` + 属性名冲突坑**：方法参数只有 `List` 时用 `list`；一旦加了 `@Param("ids")`，`list` 就取不到了。

### 8.7 sql + include

```xml
<sql id="Base_Column_List">
    id, name, age, create_time, update_time
</sql>

<sql id="Page_Where">
    <where>
        <if test="name != null">and name like concat('%', #{name}, '%')</if>
    </where>
</sql>

<select id="selectList" resultMap="BaseMap">
    select <include refid="Base_Column_List"/> from t_user
    <include refid="Page_Where"/>
</select>
```

`<include>` 里可以传参给片段内的 `${}`（**这是 `${}` 的合法用法之一**）：

```xml
<sql id="col">${alias}.id, ${alias}.name</sql>
<select id="x" resultMap="BaseMap">
    select <include refid="col"><property name="alias" value="u"/></include> from t_user u
</select>
```

### 8.8 bind（解决 like 通配符）

```xml
<select id="searchByName" resultType="User">
    <bind name="pattern" value="'%' + name + '%'"/>
    select * from t_user where name like #{pattern}
</select>
```

等价于 `concat('%', #{name}, '%')`，两者都用 `#{}`，安全。

---

## 九、一级缓存与二级缓存

### 9.1 对比表

| 维度 | 一级缓存 | 二级缓存 |
| --- | --- | --- |
| 作用域 | **SqlSession 级**（一次会话/一个事务） | **namespace 级**（一个 Mapper，跨 SqlSession、跨线程） |
| 默认开关 | **默认开启**，无法完全关闭只能改范围 | 默认 `cacheEnabled=true`，但**还需在 XML 里加 `<cache/>`** |
| 实现类 | `PerpetualCache`（内部一个 HashMap） | `TransactionalCacheManager` → `PerpetualCache` |
| 存储位置 | 内存，SqlSession 对象里 | 内存（可换 Redis/EhCache 实现 `Cache` 接口） |
| 是否需序列化 | ❌ 存对象引用 | ✅ 实体必须 `implements Serializable` |
| 命中顺序 | 先查二级，再查一级，都没有才查库 | — |
| 集群风险 | 无（本地会话内） | ❌ **多节点不共享，必然脏数据** |

### 9.2 一级缓存生效条件

同一个 SqlSession + **完全相同的 statementId + 完全相同的参数** + 中间没有增删改。

```java
try (SqlSession session = factory.openSession()) {
    UserMapper m = session.getMapper(UserMapper.class);
    User u1 = m.selectById(1L);   // 查库，结果放进 localCache
    User u2 = m.selectById(1L);   // 不查库，直接返回 u1（同一个对象引用）
    System.out.println(u1 == u2); // true
}
```

### 9.3 一级缓存失效的 7 种情况

| 触发条件 | 原因 |
| --- | --- |
| 不同的 SqlSession | 缓存挂在 session 上，换个 session 就没有 |
| 执行了 `insert/update/delete` | 增删改会调 `clearLocalCache()`（默认 `flushCache=true`） |
| 手动 `sqlSession.clearCache()` | 直接清空 |
| `sqlSession.commit()` / `close()` | 提交后清缓存 |
| 查询条件（参数）不同 | key 是 `CacheKey(statementId + offset + limit + sql + 参数)` |
| 两次查询之间配置了 `flushCache="true"` 的语句 | 同增删改 |
| `localCacheScope=STATEMENT` | 配置成语句级，等于关掉 |

**经典坑**：Spring 无事务时，每次 mapper 调用都会新建并关闭 SqlSession → **一级缓存形同不存在**。有 `@Transactional` 时整个方法共用一个 SqlSession → 一级缓存生效，于是出现"同一个事务里先改后查，查到的还是旧值"的诡异现象（因为 update 清缓存了，但如果是在别的 session 改的，就查不到）。

### 9.4 二级缓存开启步骤

```xml
<!-- ① mapper XML 里加 -->
<cache eviction="LRU"
       flushInterval="60000"
       size="1024"
       readOnly="false"
       blocking="false"/>
```

```yaml
# ② 全局开关（默认就是 true，确认没关）
mybatis:
  configuration:
    cache-enabled: true
```

```java
// ③ 实体实现 Serializable
public class User implements Serializable { }
```

```xml
<!-- ④ 需要时逐条语句控制 -->
<select id="selectById" useCache="true" flushCache="false">
<insert id="insert" flushCache="true">
```

| 属性 | 含义 |
| --- | --- |
| `eviction` | 回收策略：LRU（默认）、FIFO、SOFT、WEAK |
| `flushInterval` | 定时清空毫秒数，不配则只在增删改时清 |
| `size` | 最多缓存对象数，默认 1024 |
| `readOnly` | true = 返回同一实例（快，但调用方改了会影响缓存）；false = 序列化副本（安全） |
| `type` | 自定义 `Cache` 实现类（接 Redis/RedisCache） |

**关键细节**：二级缓存**只在事务提交时才真正写入**（`TransactionalCache` 暂存，commit 才 flush）。所以在 `@Transactional` 方法内部先查后查，命中不了刚写入的二级缓存。

### 9.5 为什么线上集群不用二级缓存

| 问题 | 说明 |
| --- | --- |
| **数据不一致** | A 节点改库并清自己缓存，B 节点缓存还是旧的 → 用户读到脏数据 |
| 写操作不能跨节点广播 | MyBatis 的 `Cache` 接口没有集群失效通知机制 |
| 粒度太粗 | 一个 namespace 下任一表变更就整块 flush，命中率低 |
| 序列化成本 | `readOnly=false` 每次都要深拷贝 |
| 事务中不可见 | commit 前不写入，容易出现"同事务内读不到缓存"的困惑 |

**正确做法**：缓存交给 Redis（Spring Cache / 手写），键值粒度可控、有失效通知、能做一致性方案。MyBatis 只负责 SQL。

---

## 十、插件机制与分页原理

### 十.1 四大可拦截对象

| 对象 | 可拦截的方法（常用） | 典型用途 |
| --- | --- | --- |
| `Executor` | `update`、`query`、`queryCursor`、`flushStatements`、`commit`、`rollback`、`createCacheKey` | 分页、SQL 审计、强制走主库 |
| `StatementHandler` | `prepare`、`parameterize`、`batch`、`update`、`query` | 分页改写、加 hint、改写 SQL |
| `ParameterHandler` | `getParameterObject`、`setParameters` | 参数加密/脱敏 |
| `ResultSetHandler` | `handleResultSets`、`handleOutputParameters` | 敏感字段解密、字典翻译 |

### 十.2 插件写法

```java
@Intercepts({
    @Signature(type = Executor.class, method = "query",
               args = {MappedStatement.class, Object.class, RowBounds.class, ResultHandler.class})
})
public class SqlCostInterceptor implements Interceptor {

    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return invocation.proceed();          // 放行，执行原方法
        } finally {
            System.out.println("SQL 耗时 " + (System.currentTimeMillis() - start) + "ms");
        }
    }

    @Override
    public Object plugin(Object target) {
        return Plugin.wrap(target, this);          // 生成 JDK 动态代理
    }
}
```

```xml
<plugins>
    <plugin interceptor="com.x.demo.plugin.SqlCostInterceptor">
        <property name="threshold" value="1000"/>
    </plugin>
</plugins>
```

**注册原理**：启动时 `InterceptorChain.pluginAll(target)` 遍历所有插件，逐个 `plugin()` 包一层动态代理，形成**责任链**：`Executor(插件A(插件B(SimpleExecutor)))`。所以插件是"洋葱"结构，`invocation.proceed()` 就是剥一层。

**注意**：同一个方法被多个插件拦截，执行顺序按 `<plugins>` 声明顺序**由外到内**。

### 十.3 分页插件原理（SQL 改写）

MyBatis 本身**没有分页**（`RowBounds` 是逻辑分页，全查回来再丢，数据量大直接 OOM）。分页要靠插件。**PageHelper** 和 **MP 的 PaginationInnerInterceptor** 原理一致：

```
① 拦截 Executor.query
② 从参数里取出 Page / IPage 对象（PageHelper 是 ThreadLocal，MP 是方法参数）
③ 谈 SQL：
   - 有 count 需求 → 把原 SQL 包成 select count(*) from (原SQL) total
   - 生成分页 SQL：MySQL 加 limit offset,size；Oracle 包 rownum；PG 用 limit offset
④ 用 ms.copyFrom(...) 造一个新的 MappedStatement（不能改原来的，它是全局共享的）
⑤ 执行 count SQL（可选，有的场景跳过优化）
⑥ 执行分页 SQL，把结果塞进 page.setRecords()，total 塞进 page.setTotal()
⑦ return page
```

**PageHelper 的注意点**：`PageHelper.startPage()` 是 ThreadLocal，**只对紧接着的第一条查询生效**，中间不能插别的查询，否则分页参数错位。

**MP 分页与 MyBatis 原生区别**：MP 要求把分页参数当方法参数传，不用 ThreadLocal，所以没有"上下文污染"问题。

---

## 十一、事务与 SqlSession

### 11.1 原生方式

```java
try (SqlSession session = factory.openSession()) {        // 默认 autocommit=false
    UserMapper mapper = session.getMapper(UserMapper.class);
    mapper.insert(u1);
    mapper.insert(u2);
    session.commit();                                     // 一起提交
} // 自动 close，未 commit 则回滚
```

| 方法 | 说明 |
| --- | --- |
| `openSession()` | 手动提交，需 `commit()` |
| `openSession(true)` | 自动提交，每个语句独立事务 |
| `openSession(ExecutorType.BATCH)` | 批量执行器，`flushStatements()` 一次性发 |
| `session.rollback()` | 回滚 |

### 11.2 Spring 整合后为什么需要 SqlSessionTemplate

**`DefaultSqlSession` 是非线程安全的**（内部持有 Executor、缓存、事务状态），单例注入到 Service 里多线程并发必炸。

`SqlSessionTemplate` 的做法：**它自己是线程安全的单例，内部持有一个 JDK 动态代理 `SqlSessionInterceptor`**。

```
Service 调 sqlSessionTemplate.selectOne(...)
   ↓
SqlSessionInterceptor.invoke()
   ↓ ① 从 TransactionSynchronizationManager 取"当前线程绑定的 SqlSession"
      getSqlSession(SqlSessionFactory, ExecutorType, ExceptionTranslator)
   ↓ ② 有（说明在 @Transactional 事务里）→ 用这个，方法结束不关
      没有 → 新建一个，方法结束 close，用完归还
   ↓ ③ 把调用转发给真实 SqlSession
```

| 场景 | 行为 | 一级缓存 |
| --- | --- | --- |
| 无 `@Transactional` | 每次调用新建+关闭 SqlSession | ❌ 不生效 |
| 有 `@Transactional` | 整个事务共用一个 SqlSession，事务由 `DataSourceTransactionManager` 提交/回滚 | ✅ 生效 |

**所以**：Service 层不写 `@Transactional` 时，"一级缓存"实际上没用；同一个事务里连续查两次才可能命中。

### 11.3 `@Mapper` 与 `@MapperScan`

```java
@Mapper                                  // 单个接口，编译期生成代理 bean
public interface UserMapper { }
```

```java
@SpringBootApplication
@MapperScan("com.x.demo.mapper")          // 批量扫描，推荐
public class App { }
```

**注意**：`@MapperScan` 的 basePackages 别配太宽（比如配成 `com.x.demo`），会把非 Mapper 接口也注册成 SqlSession 代理，启动时报 "No statement"。

---

## 十二、MyBatis 常见坑

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| `${}` 用在 where 条件上 | SQL 注入 | 一律 `#{}`；`${}` 只用于表名/列名且必须白名单 |
| 多参数不加 `@Param` | `Parameter 'name' not found` | 多参数全加 `@Param` |
| 方法重载 | 启动报 statement 冲突 / 调用错 SQL | MyBatis 不支持重载，改方法名 |
| `namespace` 写错 | `Invalid bound statement (not found)` | namespace = 接口全限定名 |
| XML 没打进 jar | 本地能跑、打包后 not found | pom 里配 `<resources>` 包含 `**/*.xml` |
| `<collection>` 没写 `<id>` | 主对象重复 N 份 | 主表和子表都写 `<id>` |
| `resultType` 与 `resultMap` 同用 | resultType 被忽略 | 二选一 |
| 一级缓存读到旧数据 | 同一 session 里看到别人改的旧值 | 关键查询加 `flushCache="true"` 或换 session |
| 二级缓存集群脏读 | 多节点数据不一致 | 别用二级缓存，用 Redis |
| 懒加载 + 序列化 | `LazyInitializationException` | 关懒加载，或用 join 一次查 |
| 循环里 insert 1 万条 | 几十秒甚至超时 | `<foreach>` 批量 insert 或 `ExecutorType.BATCH` |
| 插入后拿不到主键 | id 为 null | `useGeneratedKeys="true" keyProperty="id"` |
| `like` 手拼 `'%${x}%'` | 注入 | `concat('%', #{x}, '%')` 或 `<bind>` |
| `<` `>` 不转义 | XML 解析报错 | `&lt;` `&gt;` 或 CDATA |
| `select *` 全表带大字段 | 慢、内存爆 | 明确列名，大字段单独查 |
| foreach 里 `collection="list"` 但加了 `@Param` | 报参数找不到 | 加了 `@Param("ids")` 就写 `ids` |
| 事务方法内 try-catch 吞异常 | 不回滚 | 抛出去，或 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()` |

---

# 第二部分 MyBatis-Plus

## 十三、与 MyBatis 的关系

> **官方定位：只做增强，不做改变。**

| 维度 | 说明 |
| --- | --- |
| 依赖关系 | MP 依赖 MyBatis，是它的**上层封装**（`mybatis-plus-boot-starter` 里带了 mybatis） |
| 共存性 | 引入 MP 后，原来的 `mybatis-config.xml`、Mapper XML、动态 SQL **全部照常工作** |
| 增强点 | 通用 CRUD（BaseMapper）、条件构造器（Wrapper）、分页、代码生成、自动填充、逻辑删除、乐观锁 |
| 不改变 | SQL 执行流程、SqlSession 机制、插件机制、ResultMap —— 全都是 MyBatis 原生的 |
| 原理 | 启动时扫到 `BaseMapper` 子接口，用 `AbstractSqlInjector` 把 17 个通用方法的 `MappedStatement` **动态注册**进 Configuration（相当于帮你自动"写"了 XML） |

**核心包结构**（3.5.x）：

| artifact | 作用 |
| --- | --- |
| `mybatis-plus-boot-starter` | Boot 2.x 用 |
| `mybatis-plus-spring-boot3-starter` | Boot 3.x 用（3.5.5 起提供） |
| `mybatis-plus-core` | `BaseMapper`、`Wrapper`、`TableInfo` |
| `mybatis-plus-extension` | `IService`、分页插件、`MetaObjectHandler` |
| `mybatis-plus-generator` | 代码生成器（需额外引模板引擎） |
| `mybatis-plus-annotation` | `@TableName` 等全部注解 |

---

## 十四、BaseMapper 通用 CRUD

```java
public interface UserMapper extends BaseMapper<User> {
    // 什么都不用写，就有 17 个方法
}
```

| 分类 | 方法 | 说明 |
| --- | --- | --- |
| 增 | `insert(T entity)` | 主键按 `IdType` 策略生成并回填 |
| 删 | `deleteById(Serializable id)` | 有 `@TableLogic` 时变逻辑删除 |
| | `deleteByIds(Collection<?> ids)` | 3.5.4+ 用 `deleteBatchIds` 已过时 |
| | `deleteByMap(Map<String,Object> columnMap)` | 用 Map 拼条件（**值是 `#{#}`，安全**） |
| | `delete(Wrapper<T> wrapper)` | 条件删除 |
| 改 | `updateById(T entity)` | **null 字段不更新**（见坑 22.2） |
| | `update(T entity, Wrapper<T> wrapper)` | 条件更新 |
| 查 | `selectById(Serializable id)` | |
| | `selectBatchIds(Collection<?> ids)` | |
| | `selectByMap(Map<String,Object> columnMap)` | |
| | `selectOne(Wrapper<T>)` | **查不到返回 null，查多条抛异常** |
| | `selectCount(Wrapper<T>)` | 返回 `Long` |
| | `selectList(Wrapper<T>)` | |
| | `selectMaps(Wrapper<T>)` | 返回 `List<Map<String,Object>>` |
| | `selectObjs(Wrapper<T>)` | 只返回第一列 |
| 分页 | `selectPage(IPage<T>, Wrapper<T>)` | 必须配分页插件 |
| | `selectMapsPage(IPage<Map<String,Object>>, Wrapper<T>)` | 返回 Map 的分页 |

> `selectBatchIds`/`deleteBatchIds` 在 3.5.4 起标记为过时，官方推荐 `selectByIds`/`deleteByIds`（3.5.7+ 提供），写代码时看下自己的版本。

---

## 十五、IService / ServiceImpl

```java
public interface IUserService extends IService<User> {
    void register(User user);
}

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
    @Override
    public void register(User user) {
        save(user);                       // 来自 IService
    }
}
```

| 方法 | 说明 |
| --- | --- |
| `save(T)` / `saveBatch(list)` / `saveBatch(list, batchSize)` | 单条 / 批量（默认 1000 一批） |
| `saveOrUpdate(T)` | 有 id 且库里有就 update，否则 insert |
| `saveOrUpdateBatch(list)` | 同上，批量 |
| `removeById` / `removeByIds` / `remove(wrapper)` | |
| `updateById` / `update(entity, wrapper)` / `update(wrapper)` | |
| `getById` / `listByIds` / `list(wrapper)` / `getOne(wrapper)` / `getOne(wrapper, false)` | 后者查多条不抛异常，取第一条 |
| `page(IPage, wrapper)` / `count(wrapper)` | |
| `lambdaQuery()` / `lambdaUpdate()` | 链式入口，返回 `LambdaQueryChainWrapper` |
| `getBaseMapper()` | 拿到底层 Mapper，写自定义 SQL 时用 |

### 15.1 `saveBatch` 的真实行为（面试常问）

```java
// 源码路径：com.baomidou.mybatisplus.extension.toolkit.SqlHelper#executeBatch
public static <E> boolean executeBatch(Class<?> entityClass, Log log,
                                       Collection<E> list, int batchSize,
                                       BiConsumer<E, SqlSession> consumer) {
    // 1. 开一个 ExecutorType.BATCH 的 SqlSession
    // 2. 循环 consumer.accept(entity, sqlSession)，此时只是 addBatch，不执行
    // 3. 累计到 batchSize(默认1000) 就 sqlSession.flushStatements() 发一批
    // 4. 最后统一 flush + commit
}
```

| 关键事实 | 说明 |
| --- | --- |
| 不是一条 SQL 多 values | 是 **JDBC 批量**（`addBatch`/`executeBatch`） |
| 必须加 `rewriteBatchedStatements=true` | MySQL 驱动默认**不合并**，不加这个参数等于逐条发，性能提升很有限 |
| 默认 `batchSize=1000` | 太大容易 OOM，太小网络往返多 |
| 想真·一条 SQL | 用 `InsertBatchSomeColumn`（3.5.x 需自定义 `DefaultSqlInjector` 注册） |

```yaml
# MySQL 连接串一定要带
url: jdbc:mysql://localhost:3306/demo?rewriteBatchedStatements=true&useUnicode=true&characterEncoding=utf8
```

---

## 十六、条件构造器 Wrapper

### 16.1 继承体系

```
Wrapper<T>（抽象类，顶层）
 └── AbstractWrapper<T, R, Children>
      ├── AbstractLambdaWrapper
      │    ├── LambdaQueryWrapper<T>
      │    └── LambdaUpdateWrapper<T>
      ├── QueryWrapper<T>        （字符串列名）
      └── UpdateWrapper<T>       （字符串列名 + set）
```

| 类 | 用途 | 示例 |
| --- | --- | --- |
| `QueryWrapper<T>` | 查询，列名写字符串 | `.eq("name", "东哥")` |
| `LambdaQueryWrapper<T>` | 查询，列名用方法引用 | `.eq(User::getName, "东哥")` |
| `UpdateWrapper<T>` | 更新，支持 `set` | `.set("age", 18).eq("id", 1)` |
| `LambdaUpdateWrapper<T>` | 更新，方法引用 | `.set(User::getAge, 18).eq(User::getId, 1)` |
| 链式 | `Wrappers.<User>lambdaQuery()` / `service.lambdaQuery()` | 直接 `.list()` 出结果 |

### 16.2 常用方法

```java
LambdaQueryWrapper<User> qw = Wrappers.lambdaQuery(User.class)
    .select(User::getId, User::getName)          // 只查两列
    .eq(User::getStatus, 1)
    .ne(User::getDeleted, 0)
    .gt(User::getAge, 18)
    .ge(User::getAge, 18).lt(User::getAge, 60)
    .between(User::getCreateTime, start, end)
    .like(User::getName, "东")                    // like '%东%'
    .likeLeft(User::getName, "东")                // like '%东'
    .likeRight(User::getName, "东")               // like '东%'
    .in(User::getId, List.of(1L, 2L, 3L))
    .notIn(User::getId, ids)
    .isNull(User::getPhone)
    .isNotNull(User::getPhone)
    .and(w -> w.eq(User::getA, 1).or().eq(User::getB, 2))   // 嵌套括号，防条件污染
    .or()
    .orderByDesc(User::getCreateTime)
    .orderByAsc(User::getId)
    .groupBy(User::getDeptId).having("count(*) > 1")
    .last("limit 1")                              // 直接拼到 SQL 末尾，慎用
```

| 方法 | 生成 SQL |
| --- | --- |
| `eq(User::getName, "东")` | `name = '东'` |
| `in(User::getId, ids)` | `id IN (?,?,?)` |
| `like(User::getName, "东")` | `name LIKE ?`，参数是 `%东%` |
| `orderByDesc(User::getCreateTime)` | `ORDER BY create_time DESC` |
| `last("limit 1")` | 追加 `limit 1`（**不可信输入别放这里，等价于 `${}`**） |
| `apply("date_format(create_time,'%Y') = {0}", "2026")` | 自定义 SQL 片段，`{0}` 是 `#{}` 参数化，安全 |

### 16.3 为什么用 Lambda 版

| 对比 | `QueryWrapper`（字符串） | `LambdaQueryWrapper`（方法引用） |
| --- | --- | --- |
| 列名写错 | 编译通过，**运行时 SQL 报错** | ❌ 编译不过（方法不存在） |
| 重构字段名 | IDE 改不动字符串，静默出错 | ✅ IDE 自动重命名 |
| 关联映射 | 要自己记住数据库列名 | 写属性名即可，框架转列名 |
| 性能 | 略快（无解析） | 首次多一次 Lambda 解析（之后走缓存） |
| 可读性 | `"create_time"` | `User::getCreateTime` |

**原理**：`User::getName` 在编译期被 `SerializedLambda` 捕获，`LambdaUtils` 从中取 `implMethodName = "getName"`，`PropertyNamer.methodToProperty()` 去掉 `get` → `name`，再查 `TableInfo.getFieldList()` 拿到 `@TableField` 配的**真实列名**。解析结果按 class 缓存到 `COLUMN_CACHE_MAP`，所以只慢第一次。

**结论：项目里禁止用字符串版 Wrapper**（至少新代码禁止）。

### 16.4 条件动态拼接（不用写 `if`）

```java
// 第一个参数是 boolean，false 时整个条件被跳过
qw.eq(StringUtils.hasText(name), User::getName, name)
  .ge(minAge != null, User::getAge, minAge);
```

### 16.5 Wrapper 复用坑

`eq()` 是**累加**的，不是赋值。同一个 Wrapper 对象在循环里反复用，条件会越加越多：

```java
// ❌ 错误
LambdaQueryWrapper<User> qw = new LambdaQueryWrapper<>();
for (Long id : ids) {
    qw.eq(User::getId, id).list();     // 条件累积，最后一个 id 才是唯一有效条件
}

// ✅ 正确：每次 new，或 .clear()
```

---

## 十七、核心注解

### 17.1 注解总表

| 注解 | 作用 | 关键属性 |
| --- | --- | --- |
| `@TableName` | 指定表名 | `value`、`schema`、`keepGlobalPrefix`、`excludeProperty` |
| `@TableId` | 指定主键 | `value`（列名）、`type`（`IdType`） |
| `@TableField` | 指定普通字段 | `value`、`exist`、`select`、`fill`、`updateStrategy`、`insertStrategy`、`whereStrategy`、`typeHandler`、`jdbcType` |
| `@TableLogic` | 逻辑删除字段 | `value`（未删值）、`delval`（已删值） |
| `@Version` | 乐观锁字段 | 无（需配 `OptimisticLockerInnerInterceptor`） |
| `@KeySequence` | Oracle/序列主键 | `value`、`clazz` |
| `@OrderBy` | 默认排序 | `sort`、`asc` |
| `@EnumValue` | 枚举入库值 | 标在枚举字段上 |
| `@TableName(autoResultMap = true)` | 开启字段级 typeHandler | 用 JSON 字段时必须开 |

### 17.2 `@TableId` 五种 IdType 对比

| IdType | 谁生成 | 生成形式 | 类型建议 | 特点 |
| --- | --- | --- | --- | --- |
| `AUTO` | **数据库自增** | 由 DB 分配 | `Integer`/`Long` | 简单；分库分表难；暴露数据量；批量插入时要靠 DB |
| `NONE` | 跟随全局配置 | 默认等同 `ASSIGN_ID` | 任意 | 未显式指定时用这个，别依赖它 |
| `INPUT` | **自己填** | 手动 set | 任意 | 完全可控；忘了 set 就报错 |
| `ASSIGN_ID` | MP（雪花算法） | 19 位 Long / String | `Long`/`String` | **默认策略**；趋势递增、分布式唯一；Long 返前端要转 String 防精度丢失 |
| `ASSIGN_UUID` | MP（UUID） | 32 位无横线字符串 | `String` | 无序，做聚簇索引插入性能差 |

```java
@TableId(type = IdType.ASSIGN_ID)
private Long id;
```

```yaml
# 全局默认策略
mybatis-plus:
  global-config:
    db-config:
      id-type: assign_id
```

**选型建议**：单库小表 → `AUTO`；分布式/分库分表 → `ASSIGN_ID`；导入历史数据 → `INPUT`；真不关心有序且主键必须字符串 → `ASSIGN_UUID`。

### 17.3 `@TableField` 的四个关键属性

```java
@TableField(value = "`order`")                 // ① 列名（关键字加反引号）
private Integer order;

@TableField(exist = false)                     // ② 数据库里没这列，查询不映射
private List<String> tags;

@TableField(select = false)                    // ③ 默认 select 不查这列（大字段、密码）
private String password;

@TableField(fill = FieldFill.INSERT)           // ④ 自动填充
private LocalDateTime createTime;

@TableField(fill = FieldFill.INSERT_UPDATE)
private LocalDateTime updateTime;

@TableField(updateStrategy = FieldStrategy.IGNORED)   // null 也更新（见 22.2）
private String remark;
```

| 属性 | 值 | 含义 |
| --- | --- | --- |
| `exist` | `true`/`false` | false = 不是表字段，CRUD 忽略 |
| `select` | `true`/`false` | false = 默认查询不包含该列（`select *` 会被展开成明确列名） |
| `fill` | `INSERT` / `UPDATE` / `INSERT_UPDATE` | 触发 `MetaObjectHandler` |
| `updateStrategy` | `NOT_NULL`(默认) / `IGNORED` / `NOT_EMPTY` / `NEVER` | update 时的空值策略 |

### 17.4 `@TableLogic`

```java
@TableLogic(value = "0", delval = "1")
private Integer deleted;
```

| 行为 | 效果 |
| --- | --- |
| `deleteById` | 变成 `update t_user set deleted=1 where id=? and deleted=0` |
| `select*` / `update*` | 自动追加 `and deleted=0` |
| 自定义 XML | **不追加**，要自己写 `and deleted = 0` |
| 查已删除数据 | 得自己写 SQL 或用 `@TableField(select=...)` 绕过 |

```yaml
mybatis-plus:
  global-config:
    db-config:
      logic-delete-field: deleted     # 全局字段名，配了就不用每个实体加注解
      logic-delete-value: 1
      logic-not-delete-value: 0
```

### 17.5 `@Version` 乐观锁

```java
@Version
private Integer version;
```

```java
@Bean
public MybatisPlusInterceptor mybatisPlusInterceptor() {
    MybatisPlusInterceptor i = new MybatisPlusInterceptor();
    i.addInnerInterceptor(new OptimisticLockerInnerInterceptor());
    return i;
}
```

执行 `updateById` 时自动变成：

```sql
update t_user set name=?, version = version + 1 where id=? and version=?
```

**不回滚的坑**：`updateById` 返回 `false` 不代表异常，只代表"版本号没匹配上"，要自己判断返回值并抛业务异常。

---

## 十八、自动填充 MetaObjectHandler

```java
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {

    @Override
    public void insertFill(MetaObject metaObject) {
        // strictInsertFill：字段已有值时不覆盖
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
        this.strictInsertFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
        this.strictInsertFill(metaObject, "createBy", Long.class, currentUserId());
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
    }
}
```

| 方法 | 说明 |
| --- | --- |
| `strictInsertFill(metaObject, fieldName, Class, value)` | 类型匹配 + 值为空才填（3.3.0+，推荐） |
| `setFieldValByName(fieldName, value, metaObject)` | 无脑覆盖，慎用 |
| `getFieldValByName(fieldName, metaObject)` | 取值 |

**生效前提（三条缺一不可）**：

1. 实体字段有 `@TableField(fill = FieldFill.INSERT / UPDATE / INSERT_UPDATE)`
2. `MetaObjectHandler` 是 Spring Bean
3. 走的是 MP 的 `insert` / `updateById` 方法

**坑**：`update(entity, wrapper)` 或 `update(wrapper)` 时 **entity 可能为 null**，`updateFill` 根本不会触发 → `update_time` 不更新。解决：传一个 `new User()` 当占位，或改用 `LambdaUpdateWrapper.set(User::getUpdateTime, now)`。

---

## 十九、分页插件

### 19.1 配置（3.5.x 新版必须这样写）

```java
@Configuration
public class MybatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();

        // ① 分页插件（务必指定 DbType，否则可能识别不出方言）
        PaginationInnerInterceptor page = new PaginationInnerInterceptor(DbType.MYSQL);
        page.setMaxLimit(500L);        // 单页最大条数，防止 size=99999 拖垮数据库
        page.setOverflow(false);       // 页码超出总页数时：false=返回空，true=回到首页
        page.setOptimizeJoin(true);    // count 时去掉无用的 left join
        interceptor.addInnerInterceptor(page);

        // ② 防全表更新/删除（顺序有讲究，分页一般放最前）
        interceptor.addInnerInterceptor(new BlockAttackInnerInterceptor());

        // ③ 乐观锁
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());

        return interceptor;
    }
}
```

| 注意点 | 说明 |
| --- | --- |
| 旧版 `PaginationInterceptor` 已废弃 | 3.4.0 起改用 `MybatisPlusInterceptor` + 内部拦截器 |
| **多个 InnerInterceptor 顺序** | 分页放最后会影响 count 优化，官方建议：多租户 → 动态表名 → 分页 → 乐观锁 → 防攻击 |
| `DbType` 必须显式指定 | 不指定时靠 JDBC URL 推断，多数据源或代理环境下会失效 |
| `maxLimit` | 不设的话前端传 `size=999999` 就是全表扫描 |

### 19.2 IPage / Page 用法

```java
// 分页查询
IPage<User> page = new Page<>(1, 10);                 // 当前页, 每页条数
page = userMapper.selectPage(page, Wrappers.<User>lambdaQuery().eq(User::getStatus, 1));

long total = page.getTotal();        // 总记录数（由 count SQL 得到）
long pages = page.getPages();        // 总页数
List<User> records = page.getRecords();
boolean hasNext = page.hasNext();

// 不查 count（下拉加载等场景，性能更好）
Page<User> noCount = new Page<>(1, 10, false);        // 第三个参数 searchCount=false
```

| 类/方法 | 说明 |
| --- | --- |
| `IPage<T>` | 分页结果接口 |
| `Page<T>` | 默认实现，`new Page<>(current, size)` |
| `Page.of(current, size)` | 静态工厂（3.5.x） |
| `setSearchCount(false)` | 不执行 count SQL，`getTotal()` 返回 0 |
| `setOptimizeCountSql(true)` | 默认 true，自动简化 count SQL（去掉 order by、无用 join） |

---

## 二十、代码生成器 FastAutoGenerator

3.5.1 起提供链式 API（旧版 `AutoGenerator` 仍可用但已不推荐）。

**依赖**（生成器不进生产包，`scope=test` 或独立模块）：

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-generator</artifactId>
    <version>3.5.5</version>
</dependency>
<!-- 默认 Velocity 模板引擎，用别的就换 freemarker / beetl -->
<dependency>
    <groupId>org.apache.velocity</groupId>
    <artifactId>velocity-engine-core</artifactId>
    <version>2.3</version>
</dependency>
```

```java
public class CodeGen {
    public static void main(String[] args) {
        FastAutoGenerator.create(
                "jdbc:mysql://localhost:3306/demo?useUnicode=true&characterEncoding=utf8",
                "root", "123456")
            // ① 全局配置
            .globalConfig(b -> b
                .author("东哥")
                .outputDir(System.getProperty("user.dir") + "/src/main/java")
                .disableOpenDir()                       // 生成后不自动打开目录
                .commentDate("yyyy-MM-dd"))
            // ② 包配置
            .packageConfig(b -> b
                .parent("com.example.demo")
                .moduleName("system")                   // 生成到 demo/system/ 下
                .entity("entity").mapper("mapper")
                .service("service").serviceImpl("service.impl")
                .controller("controller")
                .xml("mapper"))                          // XML 输出位置
            // ③ 策略配置
            .strategyConfig(b -> b
                .addInclude("t_user", "t_order")         // 只生成这两张表
                .addTablePrefix("t_")                    // t_user -> User
                .entityBuilder()
                    .enableLombok()
                    .enableTableFieldAnnotation()
                    .logicDeleteColumnName("deleted")
                    .versionColumnName("version")
                .mapperBuilder()
                    .enableBaseResultMap()
                    .enableBaseColumnList()
                .controllerBuilder()
                    .enableRestStyle())
            .execute();
    }
}
```

| 注意 | 说明 |
| --- | --- |
| `outputDir` 必须是绝对路径 | 相对路径会生成到奇怪的地方 |
| 生成的 XML 要挪到 `resources/mapper` | 默认生成到 java 目录下，得配合 pom resources 或手工移动 |
| `addTablePrefix("t_")` | 去掉表前缀，`t_user` → `User` |
| 生成的是脚手架 | `@TableField` 的 `fill`、逻辑删除值、Swagger 注解都要自己补 |

---

## 二十一、多数据源 与 安全插件

### 21.1 多数据源（dynamic-datasource）

MP 官方推荐用 **baomidou 的 `dynamic-datasource-spring-boot-starter`**（独立项目，不在 MP 里）。

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>dynamic-datasource-spring-boot-starter</artifactId>
    <version>3.6.1</version>
</dependency>
```

```yaml
spring:
  datasource:
    dynamic:
      primary: master                # 默认数据源
      strict: false                  # true = 找不到指定数据源就报错
      datasource:
        master:
          url: jdbc:mysql://localhost:3306/demo
          username: root
          password: 123456
          driver-class-name: com.mysql.cj.jdbc.Driver
        slave_1:
          url: jdbc:mysql://localhost:3307/demo
          username: root
          password: 123456
          driver-class-name: com.mysql.cj.jdbc.Driver
```

```java
@DS("slave_1")                                   // 类级：整个类走从库
@Service
public class ReportServiceImpl implements ReportService {

    @DS("master")                                 // 方法级优先于类级
    @Override
    public void refresh() { }
}
```

| 坑 | 说明 |
| --- | --- |
| 同类内部方法自调用 | AOP 代理不生效，`@DS` 失效；要拆到另一个 Bean |
| `@DS` 与 `@Transactional` 顺序 | 事务开启时就绑定了连接，之后切数据源无效 → **`@DS` 必须在事务外层**（放到 Controller 或事务方法调用的最外层方法上） |
| 跨库事务 | dynamic-datasource 不支持分布式事务，需 Seata |

### 21.2 BlockAttackInnerInterceptor（防全表更新/删除）

```java
interceptor.addInnerInterceptor(new BlockAttackInnerInterceptor());
```

```java
// 下面两句会直接抛异常，而不是把整张表改掉/删掉
userMapper.update(null, new UpdateWrapper<>());          // 没有 where
userMapper.delete(new QueryWrapper<>());
```

异常信息大致是：`Prohibition of table update operation` / `Prohibition of full table deletion`。

| 注意 | 说明 |
| --- | --- |
| 它只拦 `update`/`delete` | 不拦 `select` |
| 它拦的是"无 where 条件" | `update ... where 1=1` 这种逻辑上全表的拦不住 |

---

## 二十二、MP 常见坑

### 22.1 逻辑删除 + 唯一索引冲突（最坑）

**现象**：`t_user` 上 `username` 有唯一索引，删了 `zhangsan` 再新建 `zhangsan` → `Duplicate entry 'zhangsan' for key 'uk_username'`。

**原因**：逻辑删除只是把 `deleted` 改成 1，行还在表里，唯一索引仍然拦着。

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| ① 唯一索引带上删除标记 | `UNIQUE KEY uk_name(username, deleted)` | 只能删一次（删第二次 deleted 还是 1，又冲突） |
| ② **删除时把删除值改成主键/时间戳** | `@TableLogic(delval = "id")` 或用 `UUID_SHORT()`，让每行删除值唯一 | 需自定义 SQL 或改 `MetaObjectHandler` 逻辑 |
| ③ 删除时把唯一字段改名 | `update set username = concat(username,'_del_',id), deleted=1` | 需自己写 update 语句 |
| ④ 这张表改物理删除 | 直接删行 | 丢失审计能力 |

**推荐 ②**：`delval` 用能唯一的值，唯一索引再带上 `deleted` 列，就彻底不冲突了。**这是面试加分点，很多人只会说方案①然后被追问"删两次怎么办"。**

### 22.2 `updateById` 不更新 null

**现象**：`user.setPhone(null); userMapper.updateById(user);` → SQL 里没有 `phone` 字段，null 没写进去。

**原因**：默认 `updateStrategy = FieldStrategy.NOT_NULL`，null 字段直接跳过（这是为了避免"只想改一个字段，结果把其他字段全清空"）。

**三种解决方式**：

```java
// 方案一（推荐）：用 LambdaUpdateWrapper 显式 set null
userMapper.update(null, Wrappers.<User>lambdaUpdate()
        .set(User::getPhone, null)
        .eq(User::getId, id));
```

```java
// 方案二：字段级放开策略
@TableField(updateStrategy = FieldStrategy.IGNORED)   // 3.5.3.2+ 也可写 FieldStrategy.ALWAYS
private String phone;
```

```yaml
# 方案三：全局放开（不推荐，等于关掉所有字段的 null 保护）
mybatis-plus:
  global-config:
    db-config:
      update-strategy: ignored
```

| 方案 | 粒度 | 评价 |
| --- | --- | --- |
| Wrapper.set | 单次调用 | ✅ 最精确，无副作用 |
| 字段注解 | 单字段全局 | 该字段以后永远能被 null 覆盖，注意风险 |
| 全局配置 | 全表全字段 | ❌ 不推荐，容易误清空数据 |

### 22.3 分页插件未配

| 现象 | 原因 |
| --- | --- |
| `selectPage` 返回全表数据，`total` 是 0 或等于 `records.size()` | 没注册 `PaginationInnerInterceptor` |
| count SQL 报错 | 原 SQL 里有 `order by` 或复杂子查询，`optimizeCountSql=false` 试一下 |
| 分页参数不生效 | 用了旧版 `PaginationInterceptor`（已废弃）或忘记 `@Bean` |
| 多数据源下分页失效 | 没指定 `DbType`，方言识别失败 |

### 22.4 Lambda 缓存相关

```
MybatisPlusException: Can not find lambda cache for this entity [xxx]
```

| 原因 | 解决 |
| --- | --- |
| 实体没被 MP 管理（没 `@TableName`、不在 `type-aliases-package` 下） | 补注解 / 确认扫描路径 |
| 用非实体类做方法引用（如 DTO、VO） | 换用实体类，或用字符串版 Wrapper |
| 实体被代理/继承（CGLIB、MapStruct 生成类） | 用原生实体类 |
| 动态表名场景，同一实体对应多张表 | 4.x 前 lambda 缓存按 class 存表信息，会串表 → 改用字符串 Wrapper |

**顺手的性能提示**：Lambda 解析只在首次发生，之后走 `COLUMN_CACHE_MAP`，不用担心性能。

### 22.5 其他高频坑

| 坑 | 现象 | 解决 |
| --- | --- | --- |
| `selectOne` 查到多条 | `TooManyResultsException` | 用 `getOne(wrapper, false)` 或 `last("limit 1")` 或 `selectList` 取第一条 |
| 多表 join | Wrapper 不支持 | 自己写 XML，参数用 `${ew.customSqlSegment}` |
| 主键 Long 精度丢失 | 前端 id 末两位变 0 | Jackson 配 `Long`/`long` 序列化为 String |
| 字段名是 SQL 关键字 | `order`、`desc`、`key` 报语法错 | `@TableField("`order`")`（MySQL 反引号） |
| 自定义 XML 没走逻辑删除 | 查到了已删除数据 | XML 里手写 `and deleted = 0` |
| `saveBatch` 慢 | 1 万条要几十秒 | 加 `rewriteBatchedStatements=true`，或 `InsertBatchSomeColumn` |
| 条件构造器复用 | 条件累加，结果不对 | 每次 `new`，或 `wrapper.clear()` |
| `@TableField(select=false)` 后 `updateById` | 该字段被当成 null 忽略 | 正常现象，字段本来就不该被整体更新 |
| `@Version` 更新失败静默 | `updateById` 返回 false | 判断返回值并抛业务异常 |
| `exist=false` 字段参与 Wrapper | SQL 报未知列 | 不会出现在 SQL 里，但自己 `apply` 手写会出错 |

---

# 第三部分 收尾

## 二十三、MyBatis / MyBatis-Plus / JPA 对比

| 维度 | MyBatis | MyBatis-Plus | JPA (Hibernate) |
| --- | --- | --- | --- |
| 定位 | SQL 映射框架（半自动） | MyBatis 的增强工具 | 全自动 ORM 标准 |
| SQL 控制力 | ⭐⭐⭐⭐⭐ 完全手写 | ⭐⭐⭐⭐⭐ 手写 + 自动生成 | ⭐⭐ 框架生成，难以干预 |
| 单表 CRUD | 每条都要写 | ✅ 零 SQL | ✅ 零 SQL |
| 复杂查询/报表 | ✅ 手写 SQL 最舒服 | ✅ Wrapper + 自定义 XML | ❌ 难写、可读性差 |
| 学习成本 | 低 | 低（会 MyBatis 就会） | 高（脏检查、一级缓存、延迟加载、N+1） |
| 数据库移植性 | 差（方言绑 SQL） | 差 | 好 |
| 分页 | 靠插件（PageHelper） | 内置插件 | 内置 `Pageable` |
| 缓存 | 一/二级缓存（弱） | 同 MyBatis | 一/二级 + 查询缓存（更强） |
| 动态 SQL | XML 标签 / 注解 | Wrapper + XML | Criteria API（难用） |
| 生态/社区 | 国内主流 | 国内主流 | 国外主流、Spring Data 体系 |
| 典型场景 | 老项目、复杂 SQL | **国内新项目默认选择** | 领域模型复杂、换库需求强 |

**一句话选型**：国内业务系统（大量报表 + 单表 CRUD）→ **MP**；纯 DDD 领域模型、要屏蔽数据库差异 → JPA；只想要极致 SQL 控制 → 裸 MyBatis。

---

## 二十四、SpringBoot + MP 完整 CRUD 示例

### 24.1 pom.xml（Boot 3.x）

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.5</version>
</parent>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <!-- Boot 3 必须用 spring-boot3-starter，Boot 2 用 mybatis-plus-boot-starter -->
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
        <version>3.5.5</version>
    </dependency>
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

### 24.2 application.yml

```yaml
server:
  port: 8080

spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    # rewriteBatchedStatements=true：saveBatch 性能关键
    url: jdbc:mysql://localhost:3306/demo?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai&rewriteBatchedStatements=true
    username: root
    password: 123456

mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  type-aliases-package: com.example.demo.entity
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  global-config:
    banner: false
    db-config:
      id-type: assign_id
      logic-delete-field: deleted
      logic-delete-value: 1
      logic-not-delete-value: 0
```

### 24.3 建表 SQL

```sql
create table t_user (
    id          bigint       not null comment '主键(雪花)',
    name        varchar(32)  not null comment '姓名',
    age         int          default null,
    phone       varchar(20)  default null,
    version     int          not null default 0 comment '乐观锁',
    deleted     tinyint      not null default 0 comment '0未删 1已删',
    create_time datetime     default null,
    update_time datetime     default null,
    primary key (id),
    key idx_name (name)
) engine = innodb default charset = utf8mb4 comment '用户表';
```

### 24.4 实体

```java
@Data
@TableName("t_user")
public class User {

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;

    private String name;

    private Integer age;

    private String phone;

    @Version
    private Integer version;

    @TableLogic
    private Integer deleted;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;

    /** 非表字段，仅用于接口传输 */
    @TableField(exist = false)
    private String keyword;
}
```

### 24.5 Mapper

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {

    /** 多表/复杂查询走自定义 XML，注意逻辑删除要自己加 */
    List<User> selectByDept(@Param("deptId") Long deptId);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.demo.mapper.UserMapper">
    <select id="selectByDept" resultType="com.example.demo.entity.User">
        select u.* from t_user u
        inner join t_user_dept ud on ud.user_id = u.id
        where ud.dept_id = #{deptId} and u.deleted = 0
    </select>
</mapper>
```

### 24.6 Service

```java
public interface IUserService extends IService<User> {
    IPage<User> pageQuery(long current, long size, String name);
    void changePhone(Long id, String phone);   // 演示把字段改成 null
}

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {

    @Override
    public IPage<User> pageQuery(long current, long size, String name) {
        return page(new Page<>(current, size),
                Wrappers.<User>lambdaQuery()
                        .like(StringUtils.hasText(name), User::getName, name)
                        .orderByDesc(User::getCreateTime));
    }

    @Override
    public void changePhone(Long id, String phone) {
        // updateById 不会把 null 写进去，要清空必须用 Wrapper.set
        update(Wrappers.<User>lambdaUpdate()
                .set(User::getPhone, phone)
                .eq(User::getId, id));
    }
}
```

### 24.7 Controller

```java
@RestController
@RequestMapping("/user")
@RequiredArgsConstructor
public class UserController {

    private final IUserService userService;

    @GetMapping("/{id}")
    public User get(@PathVariable Long id) {
        return userService.getById(id);
    }

    @GetMapping("/page")
    public IPage<User> page(@RequestParam(defaultValue = "1") long current,
                            @RequestParam(defaultValue = "10") long size,
                            @RequestParam(required = false) String name) {
        return userService.pageQuery(current, size, name);
    }

    @PostMapping
    public boolean save(@RequestBody User user) {
        return userService.save(user);            // createTime/updateTime 自动填充
    }

    @PutMapping
    public boolean update(@RequestBody User user) {
        return userService.updateById(user);      // 乐观锁 version 自动 +1
    }

    @DeleteMapping("/{id}")
    public boolean delete(@PathVariable Long id) {
        return userService.removeById(id);        // 逻辑删除
    }

    @PostMapping("/batch")
    public boolean batch(@RequestBody List<User> users) {
        return userService.saveBatch(users, 500);
    }
}
```

### 24.8 启动类 + 配置类

```java
@SpringBootApplication
@MapperScan("com.example.demo.mapper")
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

```java
@Configuration
public class MybatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor i = new MybatisPlusInterceptor();
        i.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        i.addInnerInterceptor(new OptimisticLockerInnerInterceptor());
        i.addInnerInterceptor(new BlockAttackInnerInterceptor());
        return i;
    }
}

@Component
class MyMetaObjectHandler implements MetaObjectHandler {
    @Override
    public void insertFill(MetaObject metaObject) {
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
        this.strictInsertFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
    }
    @Override
    public void updateFill(MetaObject metaObject) {
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
    }
}
```

### 24.9 关键请求/响应

```
POST /user   {"name":"东哥","age":30}
→ true
实际执行 SQL（控制台可见）：
INSERT INTO t_user ( id, name, age, version, deleted, create_time, update_time )
VALUES ( 1723456789012345678, '东哥', 30, 0, 0, '2026-12-28 10:00:00', '2026-12-28 10:00:00' )

GET /user/page?current=1&size=10&name=东
→ {"records":[...],"total":1,"size":10,"current":1,"pages":1}

DELETE /user/1723456789012345678
→ 实际执行：UPDATE t_user SET deleted=1 WHERE id=? AND deleted=0
```

---

## 二十五、面试必答清单

1. **MyBatis 执行流程**：Factory → SqlSession → Executor → StatementHandler → ParameterHandler/ResultSetHandler。能画出六层并说清每层干啥。
2. **`#{}` 和 `${}` 的区别**：预编译占位符 vs 字符串拼接；`#{}` 走 TypeHandler 绑定 `?`，`${}` 在解析阶段就拼进 SQL；`${}` 有注入风险，只能用于表名/列名/order by 且必须白名单。
3. **为什么 Mapper 接口不用写实现类**：JDK 动态代理 `MapperProxy`，按 `namespace + 方法名` 找 `MappedStatement`，按 SqlCommand 类型分派到 selectOne/insert/update/delete。
4. **`parameterType` 为什么能省**：`ParamNameResolver` + `TypeHandlerRegistry` 运行时推断；只有要指定 `jdbcType`/`typeHandler` 时才写。
5. **多参数为什么要 `@Param`**：不加注解时参数被打包成 `param1..N`/`arg0..N-1`，`#{}` 里写真实参数名会 `BindingException`。
6. **一级缓存和二级缓存**：SqlSession 级 vs namespace 级；一级默认开、增删改清空；二级要 `<cache/>` + Serializable + commit 才写入；集群不用二级缓存（跨节点不一致）。
7. **`resultType` 和 `resultMap`**：前者自动映射，后者手写映射规则；不能同时用；`<collection>` 必须写 `<id>` 否则主对象重复。
8. **N+1 问题**：嵌套查询逐条触发；解决靠 join 一次查完 / `in` 批量查 / 关懒加载。
9. **动态 SQL 标签**：`<if>/<choose>/<where>/<set>/<trim>/<foreach>/<sql>+<include>`，以及 `<where>` 自动去 AND、`<set>` 自动去逗号。
10. **插件原理**：`Interceptor` + `@Intercepts`/`@Signature`，`InterceptorChain.pluginAll` 生成 JDK 动态代理责任链，包在四大对象外面。
11. **分页插件原理**：拦截 `Executor.query`，生成 count SQL + 方言分页 SQL（limit/rownum），用 `ms.copyFrom()` 造新 MappedStatement，结果塞回 IPage。
12. **`SqlSession` 为什么线程不安全 / `SqlSessionTemplate` 怎么做**：DefaultSqlSession 持有 Executor 和事务状态；Template 是单例，内部代理从 `TransactionSynchronizationManager` 取当前线程绑定的 SqlSession。
13. **MP 和 MyBatis 的关系**：只做增强不做改变；BaseMapper 的 SQL 是启动时通过 `AbstractSqlInjector` 动态注册进 Configuration 的。
14. **`IdType` 五种策略**：AUTO / NONE / INPUT / ASSIGN_ID（雪花，默认）/ ASSIGN_UUID，各自适用场景。
15. **`saveBatch` 原理**：`ExecutorType.BATCH` + `flushStatements` 分批提交，不是一条 SQL 多 values；必须开 `rewriteBatchedStatements`。
16. **为什么用 `LambdaQueryWrapper`**：字符串列名编译期无法校验、重构易错；lambda 靠 `SerializedLambda` 解析属性名再查 `TableInfo` 得列名，首次解析后缓存。
17. **`updateById` 为什么不更新 null**：默认 `FieldStrategy.NOT_NULL`；三种解决（Wrapper.set / 字段注解 / 全局配置），推荐第一种。
18. **逻辑删除的唯一索引冲突**：删除值用主键/时间戳保证唯一，唯一索引带上删除列；只加 `(username, deleted)` 只能删一次。
19. **`@Version` 乐观锁怎么工作**：`update ... set version=version+1 where id=? and version=?`，返回 false 要自己抛异常。
20. **MP 分页插件怎么配**：`MybatisPlusInterceptor` + `PaginationInnerInterceptor(DbType.MYSQL)`，多个 InnerInterceptor 的顺序有讲究。

---

## 二十六、常见坑总表（跨两部分）

| 坑 | 归属 | 后果 | 修法 |
| --- | --- | --- | --- |
| `${}` 用在 where 条件 | MyBatis | SQL 注入 | 改 `#{}` |
| `order by ${}` 不做白名单 | MyBatis | 盲注 | 枚举/集合白名单 + 正则 |
| `like '%${x}%'` | MyBatis | 注入 | `concat('%', #{x}, '%')` |
| `in (${ids})` | MyBatis | 注入 | `<foreach>` |
| 多参不加 `@Param` | MyBatis | BindingException | 全加 `@Param` |
| `namespace` 不等于接口全名 | MyBatis | Invalid bound statement | 对齐 |
| XML 未打进 jar | MyBatis | 打包后 404 | pom `<resources>` |
| `<collection>` 缺 `<id>` | MyBatis | 主对象重复 | 补 `<id>` |
| 方法重载 | MyBatis | statement 冲突 | 改方法名 |
| 循环单条 insert | MyBatis | 慢到超时 | `<foreach>` / BATCH |
| 生产开二级缓存 | MyBatis | 集群脏读 | 用 Redis |
| 懒加载跨层序列化 | MyBatis | LazyInitializationException | 关懒加载、join 查完 |
| 一级缓存读到旧值 | MyBatis | 数据不一致 | 换 session / flushCache |
| 事务里 try-catch 吞异常 | MyBatis | 不回滚 | 抛出或 setRollbackOnly |
| 分页插件未配 | MP | 全表返回、total=0 | 注册 `PaginationInnerInterceptor` |
| 分页不设 `maxLimit` | MP | 前端传 size=99999 拖垮库 | `setMaxLimit(500)` |
| `updateById` 不更新 null | MP | 清空字段失败 | `LambdaUpdateWrapper.set` |
| 逻辑删除 + 唯一索引 | MP | Duplicate entry | 删除值用主键/唯一值 |
| Lambda 缓存异常 | MP | Can not find lambda cache | 用真实体类、补 `@TableName` |
| `saveBatch` 没开批量重写 | MP | 批量插入慢 | `rewriteBatchedStatements=true` |
| Wrapper 复用累加条件 | MP | 查询结果错 | 每次 `new` |
| `@DS` 与 `@Transactional` 顺序错 | MP | 切库失效 | `@DS` 放事务外层 |
| 自定义 XML 不自动逻辑删除 | MP | 查到已删数据 | 手写 `and deleted=0` |
| Long 主键返前端 | MP | 精度丢失 | 序列化为 String |
| 字段名撞 SQL 关键字 | MP | 语法错误 | `@TableField("`order`")` |
| `@MapperScan` 范围过大 | MP | 启动报错 | 只扫 mapper 包 |

---

## 二十七、注解与配置速查表

### 27.1 MyBatis 配置项

| 配置 | 默认 | 建议 |
| --- | --- | --- |
| `mapUnderscoreToCamelCase` | false | **true**（必开） |
| `cacheEnabled` | true | 视情况，集群建议 false 且不用二级缓存 |
| `lazyLoadingEnabled` | false | Web 项目保持 false |
| `aggressiveLazyLoading` | false（3.4.5+） | 保持 false |
| `localCacheScope` | SESSION | 有并发困惑时改 STATEMENT |
| `defaultStatementTimeout` | 无 | 设 30，防慢 SQL 挂死 |
| `logImpl` | 无 | 开发 STDOUT_LOGGING，生产 SLF4J |
| `useGeneratedKeys` | false | 需要自增主键回填时开 |

### 27.2 MP 配置项（`mybatis-plus.*`）

| 配置 | 说明 |
| --- | --- |
| `mapper-locations` | XML 位置，`classpath*:/mapper/**/*.xml` |
| `type-aliases-package` | 实体包，XML 里可写简名 |
| `configuration.map-underscore-to-camel-case` | 驼峰映射 |
| `global-config.banner` | 关闭启动 banner |
| `global-config.db-config.id-type` | 全局主键策略 |
| `global-config.db-config.logic-delete-field` | 逻辑删除字段名 |
| `global-config.db-config.logic-delete-value` / `logic-not-delete-value` | 删除/未删除值 |
| `global-config.db-config.update-strategy` | update 空值策略（慎改） |
| `global-config.db-config.table-prefix` | 全局表前缀，如 `t_` |

### 27.3 注解速查

| 注解 | 一句话 |
| --- | --- |
| `@TableName("t_user")` | 表名 |
| `@TableId(type = IdType.ASSIGN_ID)` | 主键 + 生成策略 |
| `@TableField(value="`order`")` | 列名（关键字加反引号） |
| `@TableField(exist = false)` | 不是表字段 |
| `@TableField(select = false)` | 默认不查该列 |
| `@TableField(fill = FieldFill.INSERT)` | 插入时自动填充 |
| `@TableField(updateStrategy = FieldStrategy.IGNORED)` | null 也更新 |
| `@TableLogic` | 逻辑删除字段 |
| `@Version` | 乐观锁字段 |
| `@EnumValue` | 枚举入库值 |
| `@Mapper` / `@MapperScan` | 注册 Mapper |
| `@Param("x")` | 命名参数（多参必加） |

### 27.4 拦截器注册顺序（MybatisPlusInterceptor）

```java
interceptor.addInnerInterceptor(new TenantLineInnerInterceptor(...));      // 1 多租户
interceptor.addInnerInterceptor(new DynamicTableNameInnerInterceptor());   // 2 动态表名
interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL)); // 3 分页
interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());   // 4 乐观锁
interceptor.addInnerInterceptor(new BlockAttackInnerInterceptor());        // 5 防全表
```

> 顺序错了会出玄学问题：分页放在动态表名**前面**，count SQL 用的还是旧表名；分页放在多租户**前面**，count 会统计到别的租户的数据。

---

> **一句话总结**
> MyBatis = SQL 由你写、映射它来做；`#{}` 是值、`${}` 是语法，值能参数化就绝不拼接。
> MyBatis-Plus = 把单表 CRUD 的重复劳动自动化，但它**不能替你判断**什么时候该写 SQL、什么时候该白名单校验。
