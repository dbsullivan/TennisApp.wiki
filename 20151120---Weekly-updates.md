### 2015/11/20
Called email validation webservice running locally by using the EmailValidationBetaClient restful version, with a built-in Jersey server.  Need to clarify how this, vs the EmailValidationBeta class are not both Restful - is some ambiguity there to fix in refactoring this group project.

However, I can call it from my TennisApp in the PlayerAddServlet.java class and it is returning a boolean String.

Next tasks: 
* Add League form.

* Search views to allow an "All" radio button, option for hibernate to bring all back, put * in "term".

* Change view to show less details, but have a link to an update/delete details page for league and players when only 1 is selected from href link.  

* Create table and entry for LeagueAssignment.

*  Search results page should be simpler display player/id, then list an Leagues assigned (after league Assignment table is built)
### 2015/11/21


Coded LeagueAdd page, servlet.  Not updating the database however.  Need to resolve this.

Reason Hibernate isn't working, I need to add validation class for INT, DATE datatypes, since I have all String
FORM data that will need to convert prior to db as the matching datatypes.  

Try to write one validator.

Read Step-by-Step JavaScript to understand JQuery, and JQuery UI to add possible date-picker for the League Add page.  Would like to install the JQuery UI and use a datepicker.