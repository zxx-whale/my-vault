# MyBatis

> 共 4 篇 · 整理于 2026-12-28

## 目录

- [[#002. MyBatis 的一级缓存和二级缓存有什么区别？何时失效？]]
- [[#003. MyBatis 中 #{} 和 ${} 的区别是什么？分别在什么场景下使用？]]
- [[#004. MyBatis 动态 SQL 有哪些标签？`<where>` 和 `<trim>` 的原理是什么？]]
- [[#005. Mapper 接口没有实现类，为什么能执行 SQL？MyBatis 的完整执行流程是什么？]]

---

## 002. MyBatis 的一级缓存和二级缓存有什么区别？何时失效？

> **模块**：MyBatis | **难度**：⭐⭐ | **日期**：2026-09-23

### 📋 题目
MyBatis 有两级缓存机制，请问：
1. 一级缓存和二级缓存分别作用在什么范围？
2. 它们各自在什么情况下会失效？
3. 一级缓存在 Spring 环境中为什么经常"感觉不到"？

---

### ✍️ 参考答案

**一句话讲透本质**：一级缓存是 **SqlSession 级别**的默认缓存（自动生效），二级缓存是 **Mapper（namespace）级别**的共享缓存（需手动开启）。两者都是减少数据库查询的性能优化手段。

#### 关键点

| 对比项 | 一级缓存 | 二级缓存 |
|--------|---------|---------|
| 作用范围 | 单个 SqlSession | 同一个 Mapper namespace 下的多个 SqlSession |
| 是否默认开启 | ✅ 默认开启 | ❌ 需手动配置 |
| 生命周期 | 随 SqlSession 关闭而销毁 | 随 Spring 容器管理，可跨 SqlSession |
| 存储位置 | SqlSession 内部的 HashMap | 需配置 cache 实现（默认 PerpetualCache） |
| 跨会话共享 | ❌ 不共享 | ✅ 同 namespace 下共享 |

#### 一级缓存详解

```java
// 同一个 SqlSession 中，第二次查询不会发 SQL
SqlSession session = sqlSessionFactory.openSession();
UserMapper mapper = session.getMapper(UserMapper.class);

User u1 = mapper.findById(1L);  // 发送 SQL
User u2 = mapper.findById(1L);  // 直接从一级缓存取，不发 SQL
// u1 == u2 → true（同一个对象引用）
```

**一级缓存失效场景**：
- 执行了 `insert` / `update` / `delete` 操作（会清空整个一级缓存）
- 调用了 `session.clearCache()`
- SqlSession 被关闭
- 配置了 `flushCache="true"`

#### 二级缓存详解

```xml
<!-- 在 Mapper XML 中开启二级缓存 -->
<mapper namespace="com.example.mapper.UserMapper">
    <cache/>  <!-- 开启二级缓存 -->

    <!-- 也可以自定义实现 -->
    <!-- <cache type="org.mybatis.caches.redis.RedisCache"/> -->
</mapper>
```

```java
// 二级缓存跨 SqlSession 共享
SqlSession s1 = sqlSessionFactory.openSession();
UserMapper m1 = s1.getMapper(UserMapper.class);
m1.findById(1L);       // 查数据库，结果写入一级缓存 + 二级缓存
s1.close();             // 一级缓存销毁，数据刷入二级缓存

SqlSession s2 = sqlSessionFactory.openSession();
UserMapper m2 = s2.getMapper(UserMapper.class);
m2.findById(1L);       // 从二级缓存取，不发 SQL
s2.close();
```

**二级缓存失效场景**：
- 执行了 `insert` / `update` / `delete` 操作（清空该 namespace 下所有二级缓存）
- 配置了 `flushCache="true"`
- 查询结果涉及的实体类没有实现 `Serializable` 接口（写入二级缓存会报错）

#### Spring 环境中一级缓存为什么"感觉不到"？

这是**高频追问点**。原因：

```java
// Spring 默认使用 SqlSessionTemplate（动态代理）
// 每次调用 Mapper 方法时，Spring 会：
// 1. 获取 SqlSession
// 2. 执行方法
// 3. 正常情况下：commit 并关闭 SqlSession
// 4. 异常情况下：rollback 并关闭 SqlSession

// 结果：每次方法调用后 SqlSession 就关闭了，一级缓存随之销毁
// 所以在 Spring 中，同一个 SqlSession 通常只对应一次方法调用
```

**解决办法**：在同一个 `@Transactional` 事务中，一级缓存才会真正生效。

```java
@Transactional
public void doSomething() {
    User u1 = userMapper.findById(1L);  // 查数据库
    User u2 = userMapper.findById(1L);  // 走一级缓存 ✅
    // 因为整个方法在同一个 SqlSession 中
}
```

#### 深入理解

用图书馆来类比：
- **一级缓存** = 你手里正在翻的书（个人专属，离开图书馆就没了）
- **二级缓存** = 图书馆的"热门书架"（所有人共享，谁借了放回来别人还能看到）

在 Spring 中，你每次只看一页就还回去了（SqlSession 关闭），所以"手里的书"形同虚设。只有在 `@Transactional` 里你才能"一直拿着书"。

#### 代码示例

```java
// 实体类必须实现 Serializable 才能用二级缓存
@Data
public class User implements Serializable {
    private static final long serialVersionUID = 1L;
    private Long id;
    private String name;
    private Integer age;
}
```

```xml
<!-- 自定义二级缓存实现（如 Redis） -->
<cache type="org.mybatis.caches.redis.RedisCache"
       eviction="LRU"
       flushInterval="60000"
       size="1024"
       readOnly="true"/>
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| Spring 中一级缓存自动生效 | Spring 的 SqlSessionTemplate 每次调用后关闭 SqlSession，一级缓存几乎无效 | 必须在 `@Transactional` 中才能用到一级缓存 |
| 二级缓存默认开启 | 需要在 Mapper XML 中配置 `<cache/>` 才会开启 | 不配置就没有二级缓存 |
| 二级缓存能跨 Mapper 使用 | 二级缓存只在同一个 namespace 下共享 | 不同 Mapper 的缓存互不相通 |
| 实体类不实现 Serializable 也没关系 | 二级缓存要求实体类实现 `Serializable`，否则写入时抛异常 | 不实现 Serializable 二级缓存会报错 |

---

### 🔗 关联知识
- **`#{}` vs `${}`（第001题）**：参数绑定方式影响 SQL 执行，进而影响缓存命中
- **Spring 事务管理**：`@Transactional` 决定 SqlSession 生命周期，间接影响一级缓存
- **Redis 缓存**：MyBatis 可通过实现 `Cache` 接口将二级缓存存入 Redis，实现真正的分布式缓存
- **分布式环境下的缓存一致性**：二级缓存在分布式部署时有数据不一致问题（每个节点各自维护缓存），生产环境通常用 Redis 替代


---

## 003. MyBatis 中 #{} 和 ${} 的区别是什么？分别在什么场景下使用？

> **模块**：MyBatis | **难度**：⭐⭐ | **日期**：2026-09-25

### 📋 题目

MyBatis 中的参数占位符 `#{}` 和 `${}` 都可以用来接收传入的参数，但它们的底层实现、安全性和使用场景完全不同。请详细说明它们的区别，并举例说明各自的应用场景。

---

### ✍️ 参考答案

**一句话讲透本质**：`#{}` 是预编译参数（PreparedStatement），防 SQL 注入；`${}` 是字符串直接拼接，有注入风险但灵活性更高。

#### 关键点

| 对比项 | `#{}` | `${}` |
|--------|-------|-------|
| 底层实现 | PreparedStatement 预编译，参数用 `?` 占位 | 字符串直接拼接到 SQL 中 |
| SQL 注入 | ✅ **安全**，参数会被转义 | ❌ **不安全**，直接拼接，可能被注入 |
| 类型处理 | 自动类型转换（根据 Java 类型） | 纯字符串替换，无类型处理 |
| 使用场景 | WHERE 条件、INSERT 值等参数传递 | 动态表名、动态列名、ORDER BY 排序字段等 |

#### 深入理解

**类比理解**：把 SQL 想象成一封信——

- `#{}` 相当于把参数装在信封里寄出去，邮局（数据库）拆信封时会做安全检查；
- `${}` 相当于把参数直接写在信的内容里，收件人直接看到原始内容，没有安全屏障。

#### 代码示例

```java
// ✅ 正确用法：#{}
// Mapper XML
<select id="findUserById" resultType="User">
    SELECT * FROM user WHERE id = #{id}
</select>
// 编译后：SELECT * FROM user WHERE id = ?
// 参数：id = 1 → 最终：WHERE id = 1

// ❌ 危险用法：${} 用于 WHERE 条件
<select id="findUserByName" resultType="User">
    SELECT * FROM user WHERE name = '${name}'
</select>
// 编译后：SELECT * FROM user WHERE name = 'Tom'
// 如果 name = "'; DROP TABLE user; --"
// 最终：WHERE name = ''; DROP TABLE user; --'  ← SQL 注入！

// ✅ 合理用法：${} 用于动态表名/列名
<select id="findAll" resultType="Map">
    SELECT * FROM ${tableName}
</select>
// 因为表名不能用 ? 占位符，所以必须用 ${}

// ✅ 合理用法：${} 用于 ORDER BY
<select id="findUsers" resultType="User">
    SELECT * FROM user ORDER BY ${columnName} ${order}
</select>
// 例：ORDER BY create_time DESC
// 注意：这种场景需要在代码层做白名单校验！
```

#### 安全实践：ORDER BY 场景下的防护

```java
// 在 Service 层做白名单校验
public List<User> findUsers(String sortField, String sortOrder) {
    // 白名单校验
    Set<String> allowedFields = Set.of("id", "name", "create_time");
    if (!allowedFields.contains(sortField)) {
        throw new IllegalArgumentException("非法排序字段");
    }
    Set<String> allowedOrders = Set.of("ASC", "DESC");
    if (!allowedOrders.contains(sortOrder.toUpperCase())) {
        throw new IllegalArgumentException("非法排序方向");
    }
    return userMapper.findUsers(sortField, sortOrder);
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| `#{}` 和 `${}` 只是写法不同，效果一样 | `#{}` 预编译防注入，`${}` 拼接有风险 | 一个是信封装参数，一个是直接写信里 |
| `${}` 完全不能用 | `${}` 用于表名、列名等无法预编译的位置 | 表名/列名必须用 `${}`，但要加白名单 |
| `#{}` 不需要关心类型 | `#{}` 会自动做类型转换，有时需要指定 `jdbcType` | 默认类型可能不对，复杂类型要手动指定 |
| 用 `${}` 写 ORDER BY 没问题 | ORDER BY 用 `${}` 必须在代码层做白名单校验 | `${}` 的灵活性要用代码安全来补偿 |

---

### 🔗 关联知识

- **PreparedStatement**：JDBC 层面的预编译机制，是 `#{}` 安全性的底层支撑
- **SQL 注入**：OWASP Top 10 常见漏洞，`${}` 不加防护就是典型注入入口
- **MyBatis 动态 SQL**：`<if>`、`<choose>`、`<foreach>` 等标签常与 `#{}` 配合使用
- **JDBCType 枚举**：当 Java 类型和数据库类型不完全对应时，用 `#{param, jdbcType=VARCHAR}` 显式指定


---

## 004. MyBatis 动态 SQL 有哪些标签？`<where>` 和 `<trim>` 的原理是什么？

> **模块**：MyBatis | **难度**：⭐⭐ | **日期**：2026-09-27

### 📋 题目
MyBatis 提供了丰富的动态 SQL 标签，可以在 XML 中根据不同条件动态拼接 SQL。请回答：
1. MyBatis 动态 SQL 常用的标签有哪些？各自的作用是什么？
2. `<where>` 标签的底层原理是什么？它是如何智能去掉多余 `AND`/`OR` 的？
3. `<trim>` 标签和 `<where>` 标签有什么关系？`<where>` 本质上等价于哪种 `<trim>` 配置？

---

### ✍️ 参考答案

**一句话讲透本质**：动态 SQL 是 MyBatis 最强大的特性之一，让你不再需要手动拼接 SQL 字符串；`<where>` 的底层就是 `<trim>`，通过自动去除前缀/后缀来智能处理 `AND`/`OR`。

#### 关键点

##### 1. 常用动态 SQL 标签一览

| 标签 | 作用 | 典型场景 |
|------|------|---------|
| `<if>` | 条件判断，满足条件才拼入 SQL | 按条件查询、更新 |
| `<choose>/<when>/<otherwise>` | 多条件互斥，类似 switch-case | 多种查询条件取其一 |
| `<where>` | 自动添加 WHERE 关键字，去掉多余的 AND/OR | 所有动态条件查询 |
| `<set>` | 自动添加 SET 关键字，去掉多余的逗号 | 动态更新字段 |
| `<foreach>` | 遍历集合，拼接 IN 查询或批量操作 | IN 查询、批量插入 |
| `<trim>` | 自定义添加/去除前缀和后缀 | 万能标签，上述标签的底层 |
| `<sql>/<include>` | 定义可复用的 SQL 片段 | 公共查询列、公共条件 |

##### 2. `<where>` 标签原理

```xml
<!-- 传统写法的痛点 -->
SELECT * FROM user
WHERE
<if test="name != null">AND name = #{name}</if>
<if test="age != null">AND age = #{age}</if>
<!-- 如果 name 和 age 都为 null，SQL 变成：SELECT * FROM user WHERE → 语法错误！ -->
```

```xml
<!-- 使用 <where> 标签 -->
SELECT * FROM user
<where>
    <if test="name != null">AND name = #{name}</if>
    <if test="age != null">AND age = #{age}</if>
</where>
<!-- 如果 name 和 age 都为 null → 自动去掉 WHERE，变成：SELECT * FROM user → 正确 -->
<!-- 如果 name != null → 自动去掉第一个 AND：WHERE name = ? AND age = ? → 正确 -->
```

**`<where>` 的三个核心行为**：
- ✅ 仅当**至少有一个子元素返回内容**时才插入 `WHERE` 关键字
- ✅ 自动去除**开头**的多余 `AND` 或 `OR`
- ✅ 自动去除**开头**的多余空格

##### 3. `<trim>` 与 `<where>` 的关系

`<where>` 是 `<trim>` 的一个**语法糖**，它本质上等价于：

```xml
<!-- <where> 的本质 -->
<trim prefix="WHERE" prefixOverrides="AND |OR ">
    <!-- AND |OR 注意后面的空格 -->
</trim>
```

同样的，`<set>` 也等价于一个 `<trim>`：

```xml
<!-- <set> 的本质 -->
<trim prefix="SET" suffixOverrides=",">
</trim>
```

#### 深入理解

**类比理解**：

- `<if>` = 你往购物车里放东西，但只有符合条件才放
- `<choose>` = 菜单点餐，A、B、C 三个套餐只能选一个
- `<where>` = 智能裁缝——衣服（SQL）做好后自动剪掉多余的线头（多余的 AND/OR）
- `<trim>` = 裁缝的工具箱——可以自定义剪哪里（前缀/后缀/覆盖规则）
- `<foreach>` = 打包快递——把一堆东西（集合元素）按统一格式包装

**为什么 `<where>` 只去掉开头的 `AND`/`OR`？**

```xml
<!-- 不会出现中间有 AND 但没有前缀的情况 -->
<!-- 因为条件的逻辑一定是：
     WHERE 条件1 AND 条件2 AND 条件3 ...
     不可能出现：
     WHERE AND 条件1 AND 条件2
-->
```

动态 SQL 的拼接逻辑决定了：只有**第一个**有效条件前面可能有多余的 `AND`/`OR`。

#### 代码示例

##### 复杂动态查询实战

```xml
<select id="findUsers" resultType="User">
    SELECT * FROM user
    <where>
        <!-- 动态条件：只有非空的参数才参与查询 -->
        <if test="name != null and name != ''">
            AND name = #{name}
        </if>
        <if test="age != null">
            AND age = #{age}
        </if>
        <if test="ids != null and ids.size() > 0">
            AND id IN
            <foreach collection="ids" item="id" open="(" separator="," close=")">
                #{id}
            </foreach>
        </if>
    </where>
    ORDER BY create_time DESC
</select>
```

```java
// Mapper 接口
List<User> findUsers(@Param("name") String name,
                     @Param("age") Integer age,
                     @Param("ids") List<Long> ids);
```

```java
// 使用示例
// 场景1：按姓名查
mapper.findUsers("张三", null, null);
// SQL: SELECT * FROM user WHERE name = '张三' ORDER BY create_time DESC

// 场景2：按年龄和ID列表查
mapper.findUsers(null, 25, Arrays.asList(1L, 2L, 3L));
// SQL: SELECT * FROM user WHERE age = 25 AND id IN (1,2,3) ORDER BY create_time DESC

// 场景3：不传任何条件 → 查全表
mapper.findUsers(null, null, null);
// SQL: SELECT * FROM user ORDER BY create_time DESC
```

##### `<choose>` 互斥条件

```xml
<update id="updateUser">
    UPDATE user
    <set>
        <choose>
            <when test="nickname != null">
                nickname = #{nickname},
            </when>
            <when test="email != null">
                email = #{email},
            </when>
            <otherwise>
                <!-- 都不为空时的默认值 -->
            </otherwise>
        </choose>
        <if test="age != null">
            age = #{age},
        </if>
    </set>
    WHERE id = #{id}
</update>
```

##### `<foreach>` 批量插入

```xml
<insert id="batchInsert">
    INSERT INTO user (name, age) VALUES
    <foreach collection="list" item="user" separator=",">
        (#{user.name}, #{user.age})
    </foreach>
</insert>
<!-- 最终生成：
     INSERT INTO user (name, age) VALUES ('张三', 20), ('李四', 25), ('王五', 30) -->
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| `<where>` 只是加个 WHERE 关键字 | `<where>` 还会自动去掉开头多余的 AND/OR | 不只是添加，还有智能去除 |
| `<where>` 会去掉所有多余的 AND | 只去掉**开头**的 AND/OR，不影响中间的 | 裁缝只剪线头，不剪衣服 |
| `<trim>` 和 `<where>` 功能不同 | `<where>` 是 `<trim>` 的语法糖，本质一样 | 知道原理就能自己写自定义 trim |
| 动态 SQL 都用 `<if>` 就够了 | `<choose>` 处理互斥条件，`<foreach>` 处理集合 | 不同场景选不同标签 |

---

### 🔗 关联知识
- **`#{}` vs `${}`（第001/003题）**：动态 SQL 标签内部的参数绑定全部使用 `#{}`，保证安全
- **MyBatis 拦截器/插件**：可以拦截动态 SQL 的解析过程，做统一的分页或权限控制
- **SQL 拼接的性能**：动态 SQL 的拼接在 MyBatis 启动时完成解析，运行时不会额外开销
- **SQL 注入防护**：`<if>` 中如果用 `${}` 做条件判断就有注入风险，动态 SQL 也要用 `#{}`


---

## 005. Mapper 接口没有实现类，为什么能执行 SQL？MyBatis 的完整执行流程是什么？

> **模块**：MyBatis | **难度**：⭐⭐⭐ | **日期**：2026-10-03

### 📋 题目
MyBatis 的 Mapper 接口只是接口，没有任何实现类，但在 Spring 中却可以直接 `@Autowired` 注入并调用方法执行 SQL。请回答：
1. Mapper 接口没有实现类也能工作，底层用了什么技术？请说明代理对象是如何创建的。
2. 调用 `userMapper.findById(1L)` 后，MyBatis 内部从代理到返回结果的完整执行流程是什么？经过哪些核心组件？
3. `@Param` 注解的作用是什么？如果 Mapper 方法有多个参数但不加 `@Param`，在 XML 中应该怎么取值？

---

### ✍️ 参考答案

**一句话讲透本质**：MyBatis 用 **JDK 动态代理**在运行时为 Mapper 接口生成实现类，方法调用被 `MapperProxy` 拦截后，委托给 `SqlSession` 按"解析 SQL → 编译 SQL → 执行 SQL → 映射结果"的固定流水线完成数据库操作。

#### 关键点

##### 1. 为什么没有实现类也能工作？——JDK 动态代理

```java
// MyBatis 核心源码（简化）：MapperProxyFactory.java
public class MapperProxyFactory<T> {
    // 缓存已创建的代理对象，保证同一个 Mapper 只代理一次
    private final Map<Method, MapperMethodInvoker> methodCache = new ConcurrentHashMap<>();

    public T newInstance(MapperProxy<T> mapperProxy) {
        // 核心：JDK 动态代理，只支持接口
        return (T) Proxy.newProxyInstance(
                mapperInterface.getClassLoader(),
                new Class[]{mapperInterface},  // 代理的是 Mapper 接口
                mapperProxy                     // InvocationHandler
        );
    }
}
```

- `@MapperScan` 或 `@Mapper` 注解扫描到 Mapper 接口 → 注册进 `MapperRegistry`
- 调用 `getMapper(UserMapper.class)` 时，用 JDK 动态代理生成实现类
- **必须是接口**：JDK 动态代理只能代理接口（CGLIB 才能代理类），这也是为什么 Mapper 不能写成抽象类

##### 2. 完整执行流程（面试必背的组件链）

```
userMapper.findById(1L)
   ↓
① MapperProxy.invoke()          动态代理拦截，判断方法是否在 Object 中
   ↓
② MapperMethod.execute()         将接口方法映射为 MapperStatement
   ↓
③ DefaultSqlSession.selectOne() SqlSession 门面，统一入口
   ↓
④ Executor.query()               执行器：先查一级缓存 → miss 则查数据库
   ↓  （缓存见第 002 题）
⑤ StatementHandler              处理器：创建 PreparedStatement，绑定参数
   ↓
⑥ ParameterHandler              参数处理器：把 Java 参数写入 SQL 的 ? 占位符
   ↓
⑦ JDBC 执行 SQL                 数据库真正执行
   ↓
⑧ ResultSetHandler              结果集处理器：把 ResultSet 映射成 Java 对象
   ↓
返回 User 对象
```

**关键结论**：MyBatis 的一切扩展都围绕这条链路上的 4 大对象——`Executor`、`StatementHandler`、`ParameterHandler`、`ResultSetHandler`（插件机制就是拦截这 4 个对象，见关联知识）。

##### 3. `@Param` 的作用

| 场景 | 是否需要 @Param | XML 中的取值方式 |
|------|----------------|-----------------|
| 单参数（且非 Map/集合） | 可不加 | `#{id}` |
| 多参数 | **必须加** | `#{id}`、`#{name}` |
| 不加 @Param 的多参数 | — | 只能用 `#{arg0}`、`#{arg1}` 或 `#{param1}`、`#{param2}` |
| 参数是 List/数组 | List 可不加 | 集合用 `#{list}`，数组用 `#{array}` |
| 参数是 Map | 不需要，Key 即名字 | `#{mapKey}` |

`@Param` 的本质：MyBatis 把方法参数封装成 `ParamNameResolver` 的参数集合，`@Param("id")` 就是给参数起一个可读的别名。

#### 深入理解

**类比理解**：
- Mapper 接口 = **点菜单**（只写菜名，不做菜）
- MapperProxy = **餐厅经理**（拦下你的点单，翻译成后厨能懂的订单）
- SqlSession = **后厨总管**（协调流程）
- Executor = **炒菜的厨师**（真正干活，还带"记菜谱"——缓存）
- StatementHandler / ResultSetHandler = **配菜员和传菜员**（进出数据库的两端）

菜单本身不会做菜，但经理+后厨的流水线让"点菜"这个动作能完整执行——这就是代理模式的意义：**接口定义契约，代理完成实现**。

#### 代码示例

```java
// 手写一个简化版 MapperProxy，理解代理原理
public class MyMapperProxy<T> implements InvocationHandler {
    private final Class<T> mapperInterface;

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        // 1. 如果调用的是 Object 类的方法（toString/equals/hashCode），直接走反射
        if (method.getDeclaringClass() == Object.class) {
            return method.invoke(this, args);
        }
        // 2. 否则：交给 SqlSession 执行真正的数据库操作
        //    - 读取 Mapper XML 中对应的 SQL 语句
        //    - 通过 Executor 执行
        //    - 映射结果并返回
        return sqlSession.selectOne(
                mapperInterface.getName() + "." + method.getName(), args[0]);
    }
}

// 使用 JDK 动态代理生成 Mapper 实现类
UserMapper mapper = (UserMapper) Proxy.newProxyInstance(
        UserMapper.class.getClassLoader(),
        new Class[]{UserMapper.class},
        new MyMapperProxy<>(UserMapper.class)
);
// 此刻 mapper 有"实现类"了——它是运行时生成的代理对象
User user = mapper.findById(1L);
```

```xml
<!-- 多参数在 XML 中的取值写法 -->
<select id="findUser" resultType="User">
    <!-- 推荐：加 @Param 后用可读的名字 -->
    SELECT * FROM user WHERE name = #{name} AND age = #{age}
</select>
<!-- 不加 @Param 时的等价写法：#{arg0}/#{arg1} 或 #{param1}/#{param2} -->
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 没有实现类说明用了 CGLIB | Mapper 代理用的是 **JDK 动态代理**，因为 Mapper 只能是接口 | 接口走 JDK 代理，类才能走 CGLIB |
| Mapper 接口随便怎么写都能工作 | 必须是 public 接口且方法不能是 private/final（JDK 代理限制） | 动态代理对签名有要求 |
| MapperMethod 直接执行 SQL | MapperMethod 只负责"方法→MapperStatement"的映射，真正执行在 Executor | 一个是翻译官，一个是执行者 |
| @Param 加不加无所谓 | 多参数不加 @Param，XML 里用 `#{id}` 这种名字取不到值 | 多参数必加，单参数可省 |
| Executor 只有一种 | 有 SimpleExecutor（默认）、ReuseExecutor（复用 Statement）、BatchExecutor（批处理） | 三种执行器对应三种执行策略 |

---

### 🔗 关联知识
- **JDK 动态代理 vs CGLIB**：Java 基础中动态代理章节，MyBatis 用前者、Spring AOP 两者都用
- **第 002 题 一级缓存**：执行流程中 Executor.query() 的第一步就是查一级缓存，两题可以串起来答
- **Spring 集成（MapperScan 原理）**：Spring 通过 `MapperFactoryBean` + `SqlSessionTemplate` 完成 Mapper 注入，SqlSessionTemplate 用代理保证线程安全——和本题的代理思想一脉相承
- **MyBatis 插件（拦截器）**：拦截 Executor、StatementHandler、ParameterHandler、ResultSetHandler 这 4 大对象，典型应用就是 PageHelper 分页插件
- **ParamNameResolver**：MyBatis 源码中专门负责解析 `@Param` 和参数名映射的类，源码面试可深入


---
