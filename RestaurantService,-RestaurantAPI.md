## Пример конфига в Consul KV
### ВНИМАНИЕ! Тут нужен PostgreSQL
spring.datasource.url=jdbc:mysql://localhost:3306/test  
spring.datasource.username=dbuser  
spring.datasource.password=dbpass  
spring.datasource.driver-class-name=com.mysql.jdbc.Driver  
spring.jpa.database-platform=org.hibernate.dialect.MySQL5InnoDBDialect  

## Стек
1. Java 11
1. Gradle
1. Spring Boot 2+
1. Spring Cloud
1. Spring retry
1. Spring open-feign
1. Spring-actuator
1. Spring-JDBC (никакого Hibernate!)
1. Спеки в OpenApi 3
1. Все конфиги только в yaml
1. PostgreSQL 12+
1. REST-интерфейс