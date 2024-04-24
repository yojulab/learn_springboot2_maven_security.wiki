- refer : https://docs.spring.io/spring-security/site/docs/4.2.x/reference/html/taglibs.html
- setup in JSP file
```
<%@ taglib prefix="sec" uri="http://www.springframework.org/security/tags" %>
<sec:authentication property="principal" var="userDetailsBean" />

```
- sec:authorize
```
<sec:authorize access="isAnonymous()">
 <div>
   Needs Auths ROLE_ADMIN or ROLE_MANAGER
 </div>
</sec:authorize>
<sec:authorize access="isAuthenticated()">
 <div>
  ID : ${userDetailsBean.username}, Name : ${userDetailsBean.memberName}, 
 </div>
</sec:authorize>
<sec:authorize access="hasRole('ROLE_ADMIN')">
 <div>
   role Admin
 </div>
</sec:authorize>
```
