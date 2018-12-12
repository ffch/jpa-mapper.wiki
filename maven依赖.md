 **springboot启动：** 
```xml
<dependency>
    <groupId>com.cff</groupId>
    <artifactId>jpa-mapper-spring-boot-starter</artifactId>
    <version>1.2.1</version>
</dependency>
```

 **非AutoConfiguration:** 
```xml
<dependency>
    <groupId>com.cff</groupId>
    <artifactId>jpa-mapper-core</artifactId>
    <version>1.2.1</version>
</dependency>
```
1.2版本jar包引入存在bug,使用1.2.1最好。
***
使用@Autowired注入List<SqlSessionFactory\> sqlSessionFactoryList;
调用：
```
MapperScanner mapperScanner = new MapperScanner();
mapperScanner.scanAndRegisterJpaMethod(sqlSessionFactoryList);
```