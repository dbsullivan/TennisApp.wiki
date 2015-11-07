Friday 20151106:
Although custom tags work in my TennisApp, like the week labs.  I found that I needed to add taglib dependencies from Tomcat 8.0.28 in order for Intellij to resolve the path for jstl. This was red, 
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %> 
Unless I added External libs from tomcat, for taglibs-standard... (4 of these added to TennisApp Ext Libs).

Got the lab all working for custom tag libs.  Decided to put these into my Welcome.java servlet. Struggling with the fact that I can't get the j_username from the WBAuth form, into my User bean, using either JSTL ExpLang EL, nor using the Welcome servlet to capture the parameter from the form.
Want WBA FORM, parameter j_username, POST --> Entity.User bean --> set in Welcome.java / or login.jsp --> displayable at template_main_content.jsp.

Startup web application flow is controlled initially in web.xml as follows:
1. login.jsp is set in web.xml FBA
2. Welcome servlet, rather than index.jsp is set in web.xml as the next landing point after FBA:
    <welcome-file-list>
        <!--welcome-file>index.jsp</welcome-file -->
        <welcome-file>Welcome</welcome-file>
3. Although auth, does run Welcome.java, which forwards to index.jsp (imports to display user Welcome message in the main content,  template_main_content.jsp)

I've tried several approaches thus far to try and get user name saved from login.jsp and available to template_main_content.jsp:
Approach 1. EL in the login.jsp:

```
<jsp:useBean id="User" class="com.TennisApp.java.entity.User" scope="session" >
    <jsp:setProperty name="User" property="*" />
</jsp:useBean>
```

Approach 2. in Welcome.java servlet
        String  j_username  = String.valueOf(session.getAttribute("username"));  //session Attribute
        session.setAttribute("username", j_username);
//        String  j_username  = request.getParameter("j_username");  // parameter Attribute
//        request.setAttribute("parameterUserNameValue",j_username);
        logger.info("User Logged in is: " + j_username);

Approach 3. in Welcome.java servlet
```
        // try another approach, since no parameter seems to be available above
//        Principal principal = request.getUserPrincipal(); // is null
//        if (principal != null) {
//            String username= principal.getName(); // Find User by j_username.
//            request.setAttribute("parameterUserNameValue",username);
//            System.out.println("User Logged in is: " + username);
//        }
```
If any of the Servlet java works, it would load the bean:
```
        // User bean to hold the user name logged in. Set bean here, or using EL in login.jsp??? ASK
        User user = new User();
        user.setName(j_username);
```
... as of now, the user name remains, null
```
2015-11-07 13:01:24,762 1192 [http-apr-8080-exec-4] INFO  com.TennisApp.java.Welcome  - User Logged in is: null
```

Sunday 20151108:
