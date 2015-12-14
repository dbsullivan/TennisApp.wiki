### 2015/12/12
This week focused on getting the Player to League assignment functionality.  This is unique in that I have an intermediate table, League_Assignments that will contain the player's slot in a specific league.  It does not contain anything but Id's and therefore I will use HQL to join to the League table for display items like League.leagueName in the HQL results.

Complex, but still going to use an intermediate object to "control" the search for League_Assignments, called LeagueAssignSearch.java.  I don't really need the hibernate entity <League_Assignment>, instead it will be a joined query using HQL from multiple tables.  Maybe even allow bi-directional choice from either Player_Maintenance, or League_Maintenance directions for a list of League_Assignments.  Also, tricky will be that a player must not be allowed to be assigned where they have an existing League_Assign currently, and the player slot must be derived using HQL to get at the min(player_slot) under the player_slot league limit. 

More hibernate learning here. Lessons learned while trying to build out League_Assignment:

1. HQL is object oriented, in the HQL query string we use the entity table and column names NOT the MySQL names!

2. The return from the following HQL is working, but I will need to package the List results as an Object (12/14/2015)
since the List will need to be passed to the EL in the PlayerToLeagueAssignment.jsp.  I currently get the error:

```
 14-Dec-2015 10:51:55.722 SEVERE [http-apr-8080-exec-10] org.apache.catalina.core.ApplicationDispatcher.invoke Servlet.service() for servlet jsp threw exception
 org.apache.jasper.el.JspPropertyNotFoundException: /playerToLeagueAssignment.jsp(58,8) '${leagueAssignStatusSearch.leagueAssignListResults}' Property 'leagueAssignListResults' not found on type com.TennisApp.java.LeagueAssignSearch
```
This HQL result set will need to get returned to a LeagueAssignDisplayResult object I need to create, since the List of Objects is not what the .jsp can loop thru
```
 league_assignments = (List<League_Assignment>) hqlQuery.list(); 
instead
 league_assignments = (List<LeagueAssignDisplayResult>) hqlQuery.list(); 

from

            String hqlString =
                    "SELECT LA.leagueAssignId, L.leagueName, L.level, L.typeSinglesDoubles, L.numPlayerSlots  " +
                            " FROM League_Assignment LA, League L " +
                            " WHERE LA.leagueId = L.leagueId " +
                            " AND LA.playerId = :player_id " ;


```
jsp
```
       <c:forEach var="leagueassign" items="${leagueAssignStatusSearch.leagueAssignListResults}">
          <tr>
            <td><a href="/league-assign-delete-action?leagueAssignID=${leagueassign.getLeagueAssignId()}" id="${leagueassign.getLeagueAssignId()}" > Remove Assignment  ${leagueassign.getLeagueAssignId()} </a></td>
              <%-- just show player ID,  names with row as a link, passing the selected ID, to PlayerMaint.java to populate playerMaint.jsp --%>
            <td> ${leagueassign.toString()}</td>
          </tr>
        </c:forEach>

```

