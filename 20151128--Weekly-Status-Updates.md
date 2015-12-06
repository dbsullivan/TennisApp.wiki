### 2015/11/28

Created packages to compartmentalize controllers, entity, persistance, utilities classes.
Refactored Player Add and League Add to allow JUnit testing which was embedded logic in the Servlets. Hard to test.
Created JUnit tests LeagueValidation and PlayerValidation making use of the classes refactored out of the Servlets.
Created a tests/coverage directory and ran coverage on as many scenarios as exist with code base as of 11/28/2015.

Next efforts:
Add the PlayerMaint Servlet, allowing Update, Delete, League Assign.  This is 3 major functional areas x player and league.  League Assign being the likely final functional piece that will fit in a 2 week period.

homework for week12,  got a test, but need to deploy TennisApp, maybe our webservice.
Group webservice needs to be revisited as refactoring by Eric, retest this new version in TennisApp maybe?

