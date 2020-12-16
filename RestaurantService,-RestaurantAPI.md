## Пример конфига в Consul KV
### ВНИМАНИЕ! Тут нужен PostgreSQL, также конфиг может быть дополнен/расширен по усмотрению/по необходимости
```yaml
spring:  
  datasource:
    url: jdbc:mysql://localhost:3306/test
    username: dbuser  
    password: dbpass  
    driver-class-name: com.mysql.jdbc.Driver  
  jpa.database-platform: org.hibernate.dialect.MySQL5InnoDBDialect  
```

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
1. Flyway для миграции структуры БД

Все сервисы ресторанов должны уметь работать как в одной и той же базе данных, так и в отдельных (настраивается в конфиге Консул КВ).  
Конфиг не обязательно должен подтягиваться в рантайме без рестарта.