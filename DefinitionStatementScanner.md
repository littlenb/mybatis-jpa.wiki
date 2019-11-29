注册MappedStatement,基于注解,仅支持Insert和Update。

解析规则：

+ 使用@Column注解中insertable和updateable属性指定 不需要SQL构建的字段

匹配规则与类型处理:

与ResultTypePlugin规则相同。

#### InsertDefinition:

+ strategy: 默认值SelectorStrategy.NONE(处理null属性)

#### updateDefinition:

+ strategy: 默认值SelectorStrategy.NONE(处理null属性)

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
        MybatisJapConfiguration conf = MybatisJapConfiguration.getInstance();
        conf.setCamelToUnderline(true);// 驼峰转下划线
        conf.setTableCaseMode(Constant.UPPER_CASE_MODE);// 表名 大写
        conf.setColumnCaseMode(Constant.UPPER_CASE_MODE);// Column 大写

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

    @InsertDefinition
    int insert(T t);

    @InsertDefinition(strategy = SelectorStrategy.IGNORE_NULL)
    int insertIgnoreNull(T t);

    @InsertDefinition(strategy = SelectorStrategy.CERTAIN)
    int insertCertain(Certainty<T> certainty);

    @UpdateDefinition
    int updateById(T t);

    @UpdateDefinition(strategy = SelectorStrategy.IGNORE_NULL)
    int updateByIdIgnoreNull(T t);

    @UpdateDefinition(strategy = SelectorStrategy.CERTAIN, where = " id= #{entity.id}")
    int updateByIdCertain(Certainty<T> certainty);
}
```