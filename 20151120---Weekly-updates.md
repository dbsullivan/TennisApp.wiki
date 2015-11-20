### 2015/11/20
Called email validation webservice running locally by using the EmailValidationBetaClient restful version, with a built-in Jersey server.  Need to clarify how this, vs the EmailValidationBeta class are not both Restful - is some ambiguity there to fix in refactoring this group project.

However, I can call it from my TennisApp in the PlayerAddServlet.java class and it is returning a boolean String.

Next tasks: 
* Add League form.

* Search views to allow an "All" radio button, option for hibernate to bring all back, put * in "term".

* Change view to show less details, but have a link to an update/delete details page for league and players when only 1 is selected from href link.  

* Create table and entry for LeagueAssignment.

*  Search results page should be simpler display player/id, then list an Leagues assigned (after league Assignment table is built)