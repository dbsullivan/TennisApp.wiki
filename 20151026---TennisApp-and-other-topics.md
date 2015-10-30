After many many hours, lots of struggle with the login.jsp vs startup servlet, how to get the navigation from a login to the controller servlet... 

Added log4j and Junit libraries to TennisApp to make sure I got any other dependency issue resolved in class Monday night.

While working on this... lost development time due to  many issues with tomcat libraries at first differnt on the VM than my PC. Wouldn't even launch app server, the appserver errors needed classes, after trying compiler changes, etc.  

Intellij license expiry on VM, see my Intellij student user account at their website to get key. VM reverted back to a former Intellij instance.  Got this current for now, again.  Tomcat downloaded 8.0.28 to standardize on, but still needed .jars added for jstl tag libs core.

Ultimately, Error not finding classes - tomcat needed .jars for jstl 1.2 or equivalent, annotations-jar for 
various tomcat flavors come with/without these jars.  I went poaching for jars, and got onto tomcat 8.0.28 for now on both vm and pc for the tennisApp.

Updated jars in both vm and pc to get TennisApp resources working in both. More time just configuring and clearing any errors that occur from changing between vm and pc.  Check artifacts for "fix" messages, some get resolved, others I had to get the Project Settings to use all .jars needed and where they are found seem to get forgotten when switching between VM and PC.  Need speed of my PC for dev, but will have to put on VM for demonstration. Remember to put data, database work into both environments via a sript if adding Players/Leagues in this way.

Scheduled office hours/class time:  I talked to Paula about how this should function - and discoverd that I can start from a Welcome.java servlet, but still kick the app off from an Index.jsp as I'd like. 

Added this to the following to WEB-INF/web.xml for the app. A welcome.java servlet that forwards to /index.jsp from the welcome servlet. (Should NOT need a welcome.jsp display for anything), the servlet Welcome.java is primary due to <welcome-file-list> here, then  login.jsp once FBA authorized, will be forwarded to by the Welcome.java servlet.

    <!-- Define the com.TennisApp.javaservlet class, giving it the name welcome -->
    <servlet>
        <servlet-name>WelcomeServlet</servlet-name>
        <servlet-class>com.TennisApp.java.Welcome</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>WelcomeServlet</servlet-name>
        <url-pattern>/Welcome</url-pattern>
    </servlet-mapping>

    <!-- The main page for the site will be the welcome servlet (http://website/welcome) -->
    <welcome-file-list>
        <!--welcome-file>index.jsp</welcome-file -->
        <welcome-file>Welcome</welcome-file>
    </welcome-file-list>

May need to revise my plan from original goals, to match the actual progress.  May want to build out the Players and Leagues in the db and see if viewing works, then maybe Add functionality... 

Currently, Log4j does not produce log.out (however it compiles, and finds the .jars, and setup in Intellij).
Research and fix this.
