## Quick Start
完整接入样例请参考 [goblin-demo](https://github.com/oitstack/goblin-demo)
### 接入整体流程
![](https://github.com/oitstack/goblin_material/blob/main/Access-steps.png)
### 引入依赖
引入主依赖
```xml
    <dependency>
        <groupId>io.github.oitstack</groupId>
        <artifactId>goblin-all</artifactId>
        <version>${goblin.version}</version>
    </dependency>
```
引入扩展依赖： 例如若项目中依赖到mysql，则引入mysql容器包，其他中间件类似
```xml
    <dependency>
        <groupId>io.github.oitstack</groupId>
        <artifactId>goblin-container-mysql</artifactId>
        <version>${goblin.version}</version>
    </dependency>
```
引入扩展依赖：例如需要使用mysql自动数据构建和断言工具，则引入mysql-unit包，其他类似
```xml
    <dependency>
        <groupId>io.github.oitstack</groupId>
        <artifactId>goblin-mysql-unit</artifactId>
        <version>${goblin.version}</version>
    </dependency>
```
### 编写单元测试
单元测试代码
```Java
@ExtendWith(SpringExtension.class)
@SpringBootTest
@GoblinTest //该注解用于启动Goblin运行环境
public class UserServiceTest {
    @Autowired
    private UserService userService;
 
    @Test
    @UsingDataSet //该注解用于给数据库预置数据，在用例执行之前会读取用于定义的对应用例的数据并插入到数据库.
    public void testGetUserById() {
        Long id = 1L;
        Integer age = 11;
        String name = "花花";
        User user = userService.getById(id);
 
        assertEquals(id, user.getId());
    }
}
```

数据断言工具配置

UserServiceTest#testGetUserById-mysql.xml
```xml
<?xml version='1.0' encoding='UTF-8'?>
<dataset>
    <User id="1" name="花花" age="11"/>
    <User id="2" name="草草" age="18"/>
</dataset>
```
---
## goblin.yml 配置说明