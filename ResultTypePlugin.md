映射规则：

+ 使用@Transient注解标记非持久化字段(不需要结果集映射的字段)

+ 使用@Table注解中name属性指定DB Table

+ 使用@Column注解中name属性指定DB Column

+ 默认名称匹配规则

```xml
    MybatisJapConfiguration conf = MybatisJapConfiguration.getInstance();
    // 驼峰(JavaBean)转下划线(DB)
    conf.setCamelToUnderline(true);
    // DB表名小写
    conf.setTableCaseMode(Constant.LOWER_CASE_MODE);
    // DB列名小写
    conf.setColumnCaseMode(Constant.LOWER_CASE_MODE);
```

类型处理:

+ Boolean-->BooleanTypeHandler

+ Enum-->EnumTypeHandler/EnumOrdinalTypeHandler，默认为EnumTypeHandler,使用@Enumerated(EnumType.ORDINAL) 指定为 EnumOrdinalTypeHandler

+ Enum实现ICodeEnum接口实现自定义枚举值

  使用@CodeEnum(CodeType.INT) 指定为 IntCodeEnumTypeHandler

  或@CodeEnum(CodeType.STRING) 指定为 StringCodeEnumTypeHandler

+ @CodeEnum 优先级 高于 @Enumerated

结果集嵌套:

+ 支持OneToOne

+ 支持OneToMany

e.g.

mybatis.xml

```xml
<configuration>
    <plugins>
	<plugin interceptor="com.mybatis.jpa.plugin.ResultTypePlugin">
	</plugin>
    </plugins>
</configuration>
```

JavaBean

```JAVA
package com.littlenb.mybatisjpa.demo.model;

@Entity
public class UserArchive {// <resultMap id="xxx" type="userArchive">

    @Id
    private Long id;// <id property="id" column="id" />
                           
    /** 默认驼峰与下划线转换 */
    private String userName;// <result property="username" column="user_name"/>

    /** 枚举类型 */
    @Enumerated(EnumType.ORDINAL)
    private SexEnum sex;// <result property="sex" column="sex" typeHandler=EnumOrdinalTypeHandler/>

    /** 枚举类型,自定义值 */
    @CodeEnum(CodeType.INT)
    private PoliticalEnum political;// <result property="political" column="political" typeHandler=IntCodeEnumTypeHandler/>

    /** 属性名与列名不一致 */
    @Column(name = "gmt_create")
    private Date createTime;// <result property="createTime" column="gmt_create"/>
}// </resultMap>
```

mapper.xml

```xml
<!-- in xml,declare the resultType -->
<select id="selectById" resultType="com.littlenb.mybatisjpa.demo.model.UserArchive">
	SELECT * FROM t_sys_user_archive WHERE id = #{id}
</select>
```