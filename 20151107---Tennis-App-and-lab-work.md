
Midweek 20151105: 
Got the logger output location nailed down after Paula dug in Monday night.  Since this is running on tomcat app server, the files are routed there.  I put my TennisApp log files out in tomcat, rather than in Intellij project as non-web project logs. Lowered level to debug - to get this error resolved as well, parameter username from form might be unavailable.  

```
07-Nov-2015 13:01:34.440 INFO [http-apr-8080-exec-4] org.apache.tomcat.util.http.Parameters.processParameters Invalid chunk starting at byte [36] and ending at byte [42] with a value of [=Enter] ignored
 Note: further occurrences of Parameter errors will be logged at DEBUG level.
```
Can get rid of this, if I give a name to my form auth, submit, OR remove name="" from input tag altogether:
```
<!--input type="submit" value="Enter" / -->
<!--input type="submit" name="submitLogin" value="Enter" / -->
```

```
log4j.rootLogger=DEBUG, CONSOLE, FILE

# FILE is set to be a FileAppender.
log4j.appender.FILE=org.apache.log4j.FileAppender
log4j.appender.FILE.File=${catalina.home}/logs/TennisAppLogs/TennisAppLog.out
#log4j.appender.FILE.File=log.out
```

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

I think I might need this atop each .jsp import into one to use taglibs as well, not sure:
```
    <%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
    <%@ taglib prefix="mycustomtags" uri="/WEB-INF/tlds/custom.tld" %>
```

SPENT WAY TOO MUCH TIME, ALMOST ALL OF SATURDAY EFFORTS, TRYING TO GET THE USER_NAME FROM EITHER THE PAGE, OR THE FORMS BASED AUTH,  STUCK ON THIS ONE.  FOR NOW, MIGHT REMOVE THE USER_NAME AND LEAVE THE CUSTOM TAG AM/PM.

Sunday 20151108:
Since Hibernate homework labs are now done, I've got CRUD for an Employee in Sample db working.  Will try the same for the Tennis player, league after inserting base records via a script.  

Have tables created: users, user_roles, player, league, league_assigment (app will insert), player_matches (app will insert).  

Monday 20151109:
Lessons learned today: 
PlayerID was set to EmployeeId.  Although players listed in tests, they all showed 0.  Found in the Player bean!

The complexity of PlayerSearchServlet controlling a PlayerSearch bean, are complex.
The PlayerSearch.java bean is the one that sets the "found" and loads a player array. This subtle finding came out using the TestDaoMethods standalone, and the need to be sure case of searchTerm and Type match.  I added code to avoid this.
```
    public PlayerSearch searchForPlayer(PlayerSearch playerSearch){

        logger.info("method searchForPlayer() in PlayerDao, with type: " + playerSearch.getSearchType());

        if (playerSearch.getSearchType().toLowerCase().equals("id")) {
            searchForPlayerID(playerSearch); // should return player
        }  else
        if (playerSearch.getSearchType().toLowerCase().equals("name")) {
            searchForPlayerName(playerSearch);  // returns an array players from like match
        }

        return playerSearch;
    }
```
In PlayerSearch.java, addFoundPlayer method must be called by the PlayerDao to add the found player
since we are returning void, and using the middle object PlayerSearch to respond to invalid/valid searches.
```
   public void addFoundPlayer(Player player) {

        logger.info("method PlayerSearch.addFoundPlayer(): " + player);
        playersList.add(player);
```
must be set by the PlayerDao, returning void, so the array must be accessed in the PlayerSearch object:
```
    /**
     *  Gets the playersList attribute of the PlayerSearch object
     *
     *@return The playersList value
     */
    public ArrayList<Player> getPlayersList() {
        return playersList;
    }
```
Also, removing array from ID search, unlike the Name search, instead return one Player. This might require code to change in PlayerSearchresults.jsp.  Ultimately, it winds up in the array via addFoundPlayer() in PlayerSearch.java.
```
    public void searchForPlayerID(PlayerSearch playerSearch) {
        Session session = SessionFactoryProvider.getSessionFactory().openSession();
        Player player = null;
        int playerId =  Integer.parseInt(playerSearch.getSearchTerm());
        try {
            player = (Player)session.get(Player.class, playerId);
            if (player != null) {
                playerSearch.addFoundPlayer(player);
                playerSearch.setPlayersFound(true);
            } else {
                playerSearch.setPlayersFound(false);
            }
        } catch (HibernateException e) {
            e.printStackTrace();
        } finally {
            session.close();
        }
    }
```


Monday 20151109
Status:
Might rework my homework SEE .git for EmployeeHibernate and EmployeeDAOExercise. Although done and working in my originals, Paula videos show better techniques using Prepared statements, and some other additional Hibernate.
Maybe create new versions incorporating class video concepts:
EmployeeHibernateBetter and EmployeeDAOExerciseBetter.

Player Search page. Created Hibernate test program for PlayerDao.  While methods in PlayerDao work standalone, I 
still have errors finding classes used while in PlayerSearchServlet.

```
09-Nov-2015 13:16:10.038 SEVERE [http-apr-8080-exec-8] org.apache.catalina.core.StandardWrapperValve.invoke Servlet.service() for servlet [PlayerSearchResults] in context with path [] threw exception [Servlet execution threw an exception] with root cause
 java.lang.ClassNotFoundException: org.hibernate.HibernateException
```
Fixed above error:
[Hibernate classes not found in Artifacts, but exist in project.](http://stackoverflow.com/questions/18188542/java-lang-classnotfoundexception-org-hibernate-hibernateexception)
```
Solution (using IntelliJ):

1- open up project structure

2- select Artifacts from the left side options

3- from your war file in the OutputLayout tab browse to WEB-INF/lib

4- add the library containing hibernateX.jar into the folder

5- redeploy your project.
```