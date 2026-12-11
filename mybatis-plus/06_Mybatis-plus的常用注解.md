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