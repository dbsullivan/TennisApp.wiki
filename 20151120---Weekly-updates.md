### 2015/11/20
Called email validation webservice running locally by using the EmailValidationBetaClient restful version, with a built-in Jersey server.  Need to clarify how this, vs the EmailValidationBeta class are not both Restful - is some ambiguity there to fix in refactoring this group project.

However, I can call it from my TennisApp in the PlayerAddServlet.java class and it is returning a boolean String.

Next tasks: 
* Add League form.

* Search views to allow an "All" radio button, option for hibernate to bring all back, put * in "term".

* Change view to show less details, but have a link to an update/delete details page for league and players when only 1 is selected from href link.  

* Create table and entry for LeagueAssignment.

*  Search results page should be simpler display player/id, then list an Leagues assigned (after league Assignment table is built)

*  Need to find the way for a League_Assignment "select" from list, just make the results return a "link", that
would associate that League with the current Player presented the Leagues Available list.  Add the assignment.


### 2015/11/21


Coded LeagueAdd page, servlet.  Not updating the database however.  Need to resolve this.

Reason Hibernate isn't working, I need to add validation class for INT, DATE datatypes, since I have all String
FORM data that will need to convert prior to db as the matching datatypes.  

Created several validators, one for String to db numerics UserInputTypeCheck, and if passes, code to convert the string to the db Int, Double, Float datatype.

Read Step-by-Step JavaScript to understand JQuery, and JQuery UI to add possible date-picker for the League Add page.  Would like to install the JQuery UI and use a datepicker.

Created a datepicker using JQuery, theme, .css added to project web, found in theme: Smoothness.

Consider AJAX menuselect object to handle interaction between dropdowns for courts, players, etc. rather than hit the server, however the theme of the selectors might be applied to the object and look out of place.

Think about where best to handle this, maybe best for now to hardcode the dropdown values, or allow a servlet to make more intelligent prefilled logic:  

Singles: 8 players, = 4 courts calculated, 3 events for all to play each other once.

Doubles: haven't determined how/algorithm, 4 players on a court could play each other by rotating, but how
to work out remaining algorithm for others.  Doubles will be difficult to implement in this initial version.

### 2015/11/25

Resolved my OpenShift "rhc setup" error by reinstalling Git (with recommended settings by OpenShift)  and using an early version of ruby 2.1.6.

Resolved the use of Git and Ruby to try external hosting for Week12 exercise at OpenShift, after issues with "rhc setup". Reinstalled Git, and early Ruby version... however all projects in Intellij will need a root set to this new Git location. 
Also, noted that the cd tomcat was supposed to be a link to the git repo for the remote hosting - didn't get created the first time, so I had to get the link from the remote hosting page I created at OpenShift.
This took way longer than it should have - hours rather than 30 min. 

In order to do any JUNIT testing on form validation, I'm now refactoring code to pull edits out of the Servlet for Add, and passing the player object to a PlayerValidation.java class.  This is going to take some time, and might need to be done for League edits also, to allow JUNIT testing.



