# 基本CRUD操作

## 1. 插入

```java
// 演示数据插入操作
@Test
public void test02() {
    User user = new User(null, "张三", 18, "zhangsan.com");
    int result = userMapper.insert(user);
    System.out.println("影响的行数是：" + result);
    // 2131299598288621570，主键的生成策略，默认情况下mybatis-plus通过雪花算法的策略生成
    // 如果想要按照自增的方式生成主键，需要注解TableId
    System.out.println("自动生成的id是" + user.getId());
}
```



## 2. 删除

```java
// 根据id删除记录
@Test
public void test03() {
    // 影响的行数
    int row = userMapper.deleteById(2131299598288621570L);
    System.out.println("删除影响的行数是:" + row);
}

// 根据id批量删除记录
@Test
public void test04() {
    List<Long> ids = new ArrayList<>();
    ids.add(4L);
    ids.add(5L);
    int row = userMapper.deleteBatchIds(ids);
    System.out.println("删除影响的行数是:" + row);
}

// 根据条件进行删除（基于map集合封装条件）
@Test
public void test05() {
    Map<String, Object> map = new HashMap<>();
    map.put("name", "Tom");
    map.put("age", 28);
    int row = userMapper.deleteByMap(map);
    System.out.println("删除影响的行数是:" + row);
}
```



## 3. 修改

```java
// 根据id更新记录
@Test
public void test06() {
    User user = new User(2L, "张三", 20, "zhangsan@qq.com");
    int row = userMapper.updateById(user);
    System.out.println("更新影响的行数是:" + row);
}

// 根据条件进行更新
@Test
public void test07() {
    User user = new User();
    user.setAge(20);
    user.setEmail("admin163.com");
    // 封装更新条件/
    QueryWrapper<User> queryWrapper = new QueryWrapper<>();
    queryWrapper.eq("id", 2L);
    // Preparing: UPDATE user SET age=?, email=? WHERE (id = ?)
    int row = this.userMapper.update(user, queryWrapper);
    System.out.println("更新影响的行数是:" + row);
}

@Test
public void test08() {
    UpdateWrapper<User> wrapper = new UpdateWrapper<>();
    wrapper.eq("id", 2L).set("age", 28).set("email", "zhangsan163.com");
    // Preparing: UPDATE user SET age=?,email=? WHERE (id = ?)
    int row = this.userMapper.update(null, wrapper);
    System.out.println("更新影响的行数是:" + row);
}
```



## 4. 查询

```java
// 根据主键id查询操作
@Test
public void test09() {
    // Preparing: SELECT id,name,age,email FROM user WHERE id=?
    User user = userMapper.selectById(2L);
    System.out.println(user);
}

// 根据主键批量查询
@Test
public void test10() {
    List<Long> ids = new ArrayList<>();
    ids.add(2L);
    ids.add(1L);
    // SELECT id,name,age,email FROM user WHERE id IN ( ? , ? )
    List<User> userList = userMapper.selectBatchIds(ids);
    userList.forEach(System.out::println);
}

// 使用map封装查询条件
@Test
public void test11() {
    Map<String, Object> map = new HashMap<>();
    map.put("name", "张三");
    // SELECT id,name,age,email FROM user WHERE name = ?
    List<User> userList = userMapper.selectByMap(map);
    userList.forEach(System.out::println);
}

// 查询所有记录
@Test
public void test12() {
    // Preparing: SELECT id,name,age,email FROM user
    List<User> userList = userMapper.selectList(null);
    userList.forEach(System.out::println);
}

@Test
public void test13() {
    QueryWrapper<User> queryWrapper = new QueryWrapper<>();
    queryWrapper.eq("name", "张三");
    // Preparing: SELECT id,name,age,email FROM user WHERE (name = ?)
    User user = userMapper.selectOne(queryWrapper);
    System.out.println(user);
}
```