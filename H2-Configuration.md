### src/main/resources/application-local.yml

`spring:` section:
```yaml
spring:
  datasource:
      url: jdbc:h2:~/mosaic.db:MODE=MySQL
      username: sa
      password:
      driverClassName: org.h2.Driver
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    show-sql: false
    generate-ddl: true
    hibernate:
      ddl-auto: update
```