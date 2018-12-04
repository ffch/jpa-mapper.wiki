 **springboot启动：** 
```xml
<dependency>
    <groupId>com.cff</groupId>
    <artifactId>jpa-mapper-spring-boot-starter</artifactId>
    <version>0.0.1</version>
</dependency>
```

 **非AutoConfiguration:** 
```xml
<dependency>
    <groupId>com.cff</groupId>
    <artifactId>jpa-mapper-core</artifactId>
    <version>0.0.1</version>
</dependency>
```
使用@Autowired注入List<SqlSessionFactory\> sqlSessionFactoryList;
调用：
```
MapperScanner mapperScanner = new MapperScanner();
mapperScanner.scanAndRegisterJpaMethod(sqlSessionFactoryList);
```