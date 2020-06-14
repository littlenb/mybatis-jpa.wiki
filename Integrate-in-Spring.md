创建mybatisjpa启动类，spring IOC加载完成后启动
```java
@Component
public class MybatisJpaInitializer {

  @Bean
  public AnnotationStatementScanner annotationStatementScanner(SqlSessionFactory sqlSessionFactory) {
    // 全局配置
    MybatisJapConfiguration conf = MybatisJapConfiguration.getInstance();
    conf.setTableNamingStrategy(NamingPolicy.LOWER_CASE_WITH_UNDERSCORES);
    conf.setColumnNamingStrategy(NamingPolicy.LOWER_CASE_WITH_UNDERSCORES)

        org.apache.ibatis.session.Configuration configuration = sqlSessionFactory.getConfiguration();
        KeyGenerator keyGenerator = new IdentityKeyGenerator(new IdGenerator() {
            @Override
            public Object nextId() {
                return IDGeneratorUtil.getLongId();
            }

            @Override
            public Object[] nextSegment(int i) {
                Object[] array = new Object[i];
                for (int j = 0; j < i; j++) {
                    array[j] = IDGeneratorUtil.getLongId();
                }
                return array;
            }
        });
        configuration.addKeyGenerator(Constant.DEFAULT_KEY_GENERATOR, keyGenerator);
        // 自动构建SQL 扫描
        AnnotationStatementScanner annotationStatementScanner = new AnnotationStatementScanner.Builder()
                .configuration(configuration)
                .basePackages(new String[]{"com.suntek.archive.mapper"})
                .annotationStatementRegistry(AnnotationStatementRegistry.getDefaultRegistry()).build();
        annotationStatementScanner.scan();
        return annotationStatementScanner;
    }
}
```

```java
public class MyIdGenerator implements IdGenerator {

  private com.twitter.snowflake.sequence.IdGenerator idGenerator;

  public MyIdGenerator() {
    SecondsIdGeneratorFactory idGeneratorFactory = new SecondsIdGeneratorFactory(1483200000L);
    idGenerator = idGeneratorFactory.create(1L);
  }

  @Override
  public synchronized Object nextId() {
    return idGenerator.nextId();
  }

  @Override
  public synchronized Object[] nextSegment(int size) {
    long[] segment = idGenerator.nextSegment(size);
    Object[] array = new Object[size];
    for (int i = 0; i < size; i++) {
      array[i] = segment[i];
    }
    return array;
  }

}
```

mybatis-config.xml
```xml
<plugins>
	<plugin interceptor="com.littlenb.mybatisjpa.rs.ResultTypePlugin">
	</plugin>
</plugins>
```