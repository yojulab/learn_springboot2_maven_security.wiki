### SecurityFilterChain
![https://docs.spring.io/spring-security/reference/servlet/architecture.html](https://docs.spring.io/spring-security/reference/_images/servlet/architecture/securityfilterchain.png)

### setup configurations
- databases : https://www.erdcloud.com/d/5a4cwMAoBtkWEwBoe
   + https://github.com/yojulab/learn_springboot3_gradle_security/blob/main/Docs/Databases/DDL_Users_Auths.sql
   + https://github.com/yojulab/learn_springboot3_gradle_security/blob/main/Docs/Databases/DML_Users_Auths.sql

- build.gradle
```
dependencies {
 ...
	// spring-boot-security
	implementation 'org.springframework.boot:spring-boot-starter-security'
	implementation 'org.springframework.security:spring-security-taglibs'	
}
```

- application.properties
```
# Set log level for the Spring Security package
logging.level.org.springframework.security=DEBUG
```