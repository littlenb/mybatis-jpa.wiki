注册MappedStatement,基于注解,仅支持Insert和Update。

解析规则：

+ 使用@Column注解中insertable和updateable属性指定 不需要SQL构建的字段

匹配规则与类型处理:

与ResultTypePlugin规则相同。

#### InsertDefinition:

+ selective: 默认值false(处理null属性)

#### updateDefinition:

+ selective: 默认值false(处理null属性)

+ where: SQL condition

e.g.

Spring 容器初始化完成后执行

```java
@Service
public class DefinitionStatementInit {

    @Autowired
    private SqlSessionFactory sqlSessionFactory;

    @PostConstruct
    public void init() {
        Configuration configuration = sqlSessionFactory.getConfiguration();
        StatementBuildable statementBuildable = new DefinitionStatementBuilder(configuration);
        DefinitionStatementScanner.Builder builder = new DefinitionStatementScanner.Builder();
        DefinitionStatementScanner definitionStatementScanner = builder.configuration(configuration).basePackages(new String[]{"com.mybatis.jpa.mapper"})
                .statementBuilder(statementBuildable).build();
        definitionStatementScanner.scan();
    }
}
```

Mapper

```Java
@Mapper
@Repository
public interface UserUpdateMapper {

    @InsertDefinition(selective = true)
    int insert(User user);

    @UpdateDefinition(selective = true, where = " user_id = #{userId}")
    int updateById(User user);
}
```