# 通用Service

```tex
通用Service层的操作
	1. IService接口 提供了通用Service的操作 ServiceImpl 对于IService接口中的方法进行了实现
	2. 我们自己定义业务接口的时候
		UserServiceImpl extends ServiceImpl implement userService
```



什么是通用Service，官方给出的解释是：

通用 Service CRUD 封装**IService接口**，进一步封装 CRUD **采用get 查询单行 remove 删除 list 查询集合page 分页**前缀命名方式区分 Mapper 层避免混淆。

1、泛型 T 为任意实体对象

2、建议如果存在自定义通用 Service 方法的可能，请创建自己的 IBaseService 继承 Mybatis-Plus 提供的基类

![](img/service1.png)

IService接口被ServiceImpl所实现：

![](img/service2.png)



第一步：创建业务接口

```java
package com.sonnet.service;

import com.baomidou.mybatisplus.extension.service.IService;
import com.sonnet.pojo.User;

/**
 * UserService业务接口继承了IService通用Service的所有方法（基础功能）
 */
public interface UserService extends IService<User> {
}
```

第二步：创建业务接口实现类

```java
package com.sonnet.service.impl;

import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.sonnet.mapper.UserMapper;
import com.sonnet.pojo.User;
import com.sonnet.service.UserService;
import org.springframework.stereotype.Service;

/**
 * ServiceImpl 实现了IService接口，提供了IService接口中的所有基础方法
 * 如果ServiceImpl不能满足我们的业务需求，我们也可以自定义业务接口，放在UserService中，
 * 这样我们就可以在UserServiceImpl里面进行实现
 */
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {
}
```

第三步：测试

```java
// 测试通用接口
@Autowired
private UserService userService;

@Test
public void testGetCount() {
    System.out.println("总记录是：" + userService.count());
}

@Test
public void saveBatch() {
    List<User> userList = new ArrayList<>();
    for (int i = 0; i < 5; i++) {
        User user = new User();
        user.setName("李四" + i);
        user.setAge(50 + i);
        user.setEmail("" + i + i + i + i + i + "@qq.com");
        userList.add(user);
    }
    userService.saveBatch(userList);
}

@Test
public void testUpdate() {
    User user = new User(2131314875885756417L, "王五", 54, "wangwu@163.com");
    userService.updateById(user);
}

@Test
public void testDelete() {
    List<Long> ids = new ArrayList<>();
    ids.add(2131314875885756417L);
    ids.add(2131314875957059585L);
    ids.add(2131314875957059586L);
    ids.add(2131314875957059587L);
    ids.add(2131314875957059588L);
    userService.removeByIds(ids);
}
```