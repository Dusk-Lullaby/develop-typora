# Mybatis-Plus的常用注解

```tex
mybatis-plus常用注解
	1. @TableName 如果数据表名称和实体名称不一致，那么可以使用@TableName进行手动关联映射
	2. @TableId 如果主键字段类型不一致，可以使用当前注解进行手动绑定
		value：描述手动绑定的主键名称
		type：描述主键的自增类型
	3. @TableField 如果数据表字段和实体类型前后不一致的话，可以使用当前注解进行手动绑定
	4. @TableLogic 逻辑删除注解 标识当前记录在逻辑删除的时候并不是执行delete语句，而是update语句
```



## 1. @TableName注解

经过以上的测试，在使用MyBatis-Plus实现基本的CRUD时，我们并没有指定要操作的表，只是在Mapper接口继承BaseMapper时，设置了泛型User，而操作的表为user表。由此得出结论，**MyBatis-Plus在确定操作的表时，由BaseMapper的泛型决定，即实体类型决定，且默认操作的表名和实体类型的类名一致。**



解决实体类类型的类名和要操作的表的表名不一致

### 方案一 @TableName

```java
package com.sonnet.pojo;

import com.baomidou.mybatisplus.annotation.TableName;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@TableName("tb_user") // 当实体类的名称和数据表的名称不一致的时候，使用@TableName注解，将实体类和数据表进行手动绑定
public class User {
    private Long id;
    private String name;
    private Integer age;
    private String email;
}
```

### 方案二 application.yml

```yml
# 配置MyBatis日志
mybatis-plus:
  mapper-locations: classpath*:/com.sonnet.mapper/*.xml
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  global-config:
    db-config:
      table-prefix: tb_ # mybatis全局设置，要求表的命名必须以 tb_ 开头
```



## 2. @TableId注解

MyBatis-Plus在实现CRUD时，会默认将id作为主键列，并在插入数据时，默认 基于雪花算法的策略生成id。

### 2.1 value属性

如果前后字段名称不一致呢，比如实体类字段为id，数据表主键字段为uid。此时需要指定@TableId的value属性。

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
// @TableName("tb_user")
public class User {
    @TableId(value = "uid") //如果前后字段不一致,可以添加@TableId注解,通过value属性指定uid的值
    private Long id;
    private String name;
    private Integer age;
    private String email;
}
```

### 2.2 type属性

type属性还可以指定主键的生成策略。在默认的情况下，我们主键基于雪花算法生成。如果此时我们不想使用雪花算法生成主键，比如想使用自增策略的主键。

```java
package com.sonnet.pojo;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableName;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@TableName("tb_user") // 当实体类的名称和数据表的名称不一致的时候，使用@TableName注解，将实体类和数据表进行手动绑定
public class User {
    /**
     * 在默认的情况下，mybatis-plus在数据插入的过程中，
     * 默认插入的主键对于的字段名称是id，
     * 如果字段 还有数据表主键字段不是id，
     * 此时必须使用 @TableId进行主键的手动绑定。
     *
     * 默认情况下主键，主键的生成策略是基于雪花算法生成的，
     * 如果我们想使用主键自增长的策略，可以用type = IdType.AUTO
     *
     * value：描述手动绑定的主键名称
     * type：指定主键的自增策略
     */
    @TableId(value = "uid", type = IdType.AUTO)
    private Long uid;
    private String name;
    private Integer age;
    private String email;
}
```

或者也可以通过修改application.yml解决

```yml
# 配置MyBatis日志
mybatis-plus:
  mapper-locations: classpath*:/com.sonnet.mapper/*.xml
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  global-config:
    db-config:
#      table-prefix: tb_ # mybatis全局设置，要求表的命名必须以 tb_ 开头
      id-type: auto # 配置全局的主键自增策略
```

常用的主键策略：

```java
public enum IdType {
    AUTO(0),
    NONE(1),
    INPUT(2),
    ASSIGN_ID(3),
    ASSIGN_UUID(4);
    private final int key;
    private IdType(int key) {
        this.key = key;
    }
    public int getKey() {
        return this.key;
    }
}
```

| 值          | 描述                                                         |
| ----------- | ------------------------------------------------------------ |
| AUTO        | 数据库 ID自增，这种情况下将表中主键设置为自增，否则，没有设置主动设置id值进行插入时会报错 |
| NONE        | 无状态，该类型为未设置主键类型（注解里等于跟随全局，全局里默认ASSIGN_ID） |
| INPUT       | insert 前自行 set 主键值，在采用IKeyGenerator类型的ID生成器时必须为INPUT |
| ASSIGN_ID   | 分配 ID(主键类型为 Number(Long 和 Integer)或 String)(since 3.3.0),使用接口IdentifierGenerator的方法nextId(默认实现类为DefaultIdentifierGenerator雪花算法) |
| ASSIGN_UUID | 分配 UUID,主键类型为 String(since 3.3.0),使用接口IdentifierGenerator的方法nextUUID(默认 default 方法) |



## 3. @TableField注解

实体类与数据表字段前后名称不一致

```java
package com.sonnet.pojo;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableField;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableName;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@TableName("tb_user") 
public class User {
    @TableId(value = "uid", type = IdType.AUTO)
    private Long uid;

    // 如果前后字段不一致，如果数据表使用了 _ 连接了两个单词，实体我们使用驼峰命名变量名称就可以了
    @TableField("name") // 如果数据表和实体类前后字段不一致吗，就可以使用@TableField来进行前后字段的绑定
    private String userName;

    private Integer age;

    private String email;
}
```



## 4. @TableLogic注解

该主键是实现逻辑删除的注解。对数据表中记录删除有两种。一种是物理删除，还有一种就是逻辑删除。

物理删除: 真实删除，将对应数据从数据库中删除，之后查询不到此条被删除的数据

逻辑删除：假删除，将对应数据中代表是否被删除字段的状态修改为“被删除状态”，之后在数据库 中仍旧能看到此条数据记录。

```java
package com.sonnet.pojo;

import com.baomidou.mybatisplus.annotation.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@TableName("tb_user") 
public class User {

    @TableId(value = "uid", type = IdType.AUTO)
    private Long uid;

    @TableField("name") 
    private String userName;

    private Integer age;

    private String email;

    @TableLogic // 标识当前字段是一个逻辑删除字段
    private Integer isDeleted;
}
```

![](img/logic.png)



## 5. 雪花算法简单介绍

**背景：**

需要选择合适的方案去应对数据规模的增长，以应对逐渐增长的访问压力和数据量。 数据库的扩展方式主要包括：**业务分库、主从复制，数据库分表。**

**数据库分表：**

将不同业务数据分散存储到不同的数据库服务器，能够支撑百万甚至千万用户规模的业务，但如果业务继续发展，同一业务的单表数据也会达到单台数据库服务器的处理瓶颈。例如，淘宝的几亿用户数据，如果全部存放在一台数据库服务器的一张表中，肯定是无法满足性能要求的，此时就需要对单表数据进行拆分。

**垂直分表：**

垂直分表适合将表中某些不常用且占了大量空间的列拆分出去。

例如，前面示意图中的 nickname 和 description 字段，假设我们是一个婚恋网站，用户在筛选其他用户的时候，主要是用 age 和 sex 两个字段进行查询，而 nickname 和 description 两个字段主要用于展示，一般不会在业务查询中用到。description 本身又比较长，因此我们可以将这两个字段独立到另外一张表中，这样在查询 age 和 sex 时，就能带来一定的性能提升。

**水平分表：**

水平分表适合表行数特别大的表，有的公司要求单表行数超过 5000 万就必须进行分表，这个数字可以作为参考，但并不是绝对标准，关键还是要看表的访问性能。对于一些比较复杂的表，可能超过 1000万就要分表了；而对于一些简单的表，即使存储数据超过 1 亿行，也可以不分表。

但不管怎样，当看到表的数据量达到千万级别时，作为架构师就要警觉起来，因为这很可能是架构的性能瓶颈或者隐患。

水平分表相比垂直分表，会引入更多的复杂性，例如要求全局唯一的数据id该如何处理

**(1)****：主键自增**

以最常见的用户 ID 为例，可以按照 1000000 的范围大小进行分段，1 ~ 999999 放到表 1中，1000000 ~ 1999999 放到表2中，以此类推。

① 复杂点：分段大小的选取。分段太小会导致切分后子表数量过多，增加维护复杂度；分段太大可能会导致单表依然存在性能问题，一般建议分段大小在 100 万至 2000 万之间，具体需要根据业务选取合适的分段大小。

② 优点：可以随着数据的增加平滑地扩充新的表。例如，现在的用户是 100 万，如果增加到 1000 万，只需要增加新的表就可以了，原有的数据不需要动。

③ 缺点：分布不均匀。假如按照 1000 万来进行分表，有可能某个分段实际存储的数据量只有 1 条，而

另外一个分段实际存储的数据量有 1000 万条。

**(2):** **取模**

同样以用户 ID 为例，假如我们一开始就规划了 10 个数据库表，可以简单地用 user_id % 10 的值来 表

示数据所属的数据库表编号，ID 为 985 的用户放到编号为 5 的子表中，ID 为 10086 的用户放到编号

为 6 的子表中。

① 复杂点：初始表数量的确定。表数量太多维护比较麻烦，表数量太少又可能导致单表性能存在问题。

② 优点：表分布比较均匀。

③ 缺点：扩充新的表很麻烦，所有数据都要重分布。

**(3):** **雪花算法**

雪花算法是由Twitter公布的分布式主键生成算法，它能够保证不同表的主键的不重复性，以及相同表的主键的有序性。

① 核心思想：

长度共64bit（一个long型）。 首先是一个符号位，1bit标识，由于long基本类型在Java中是带符号的，最高位是符号位，正数是0，负 数是1，所以id一般是正数，最高位是0。

41bit时间截(毫秒级)，存储的是时间截的差值（当前时间截 - 开始时间截)，结果约等于69.73年。

10bit作为机器的ID（5个bit是数据中心，5个bit的机器ID，可以部署在1024个节点）。

12bit作为毫秒内的流水号（意味着每个节点在每毫秒可以产生 4096 个 ID）。

![](img/雪花.png)

② 优点：整体上按照时间自增排序，并且整个分布式系统内不会产生ID碰撞，并且效率较高。