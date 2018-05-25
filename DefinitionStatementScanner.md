注册MappedStatement,基于注解,仅支持Insert和Update。

解析规则：

+ 名称匹配默认为驼峰(Java Field)与下划线(SQL Column)

+ 使用@Column注解中name属性指定SQL Column

+ 使用@Column注解中insertable和updateable属性指定 不需要SQL构建的字段

类型处理:

+ Boolean-->BooleanTypeHandler

+ Enum默认为EnumTypeHandler
  使用@Enumerated(EnumType.ORDINAL) 指定为 EnumOrdinalTypeHandler

+ Enum实现ICodeEnum接口实现自定义枚举值

  使用@CodeEnum(CodeType.INT) 指定为 IntCodeEnumTypeHandler

  或@CodeEnum(CodeType.STRING) 指定为 StringCodeEnumTypeHandler

+ @CodeEnum 优先级 高于 @Enumerated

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