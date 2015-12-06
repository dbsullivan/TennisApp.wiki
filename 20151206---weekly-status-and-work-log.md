### 2015/12/06
Split time between configuration and deployment efforts on OpenShift, and employing Restful Jersey, and Jackson for consuming the new version of the group webservice JSON rather than string results. It was rewritten to house XML or JSON in an Email object. Will let Eric and Mitch know I could call it, and share code/readme update?

TennisApp - effort this week was in trying to deploy to OpenShift.
First Issue:Needed to upgrade Tomcat OpenShift to make compatible with my TennisAPP.  Several days effort, not 30 minutes.
Finally got JVM 1.8, and to Tomcat 8.0.28. applied using various commands on OpenShift in the writeable directory.
A great deal of difficulty in getting java 1.8 JVM change applied, correct folder structure etc...

Once I got OpenShift to the correct db/jvm.  I couldn't get the FormBasedAuth to start my app Welcome Servlet at the login.jsp, instead it went to the index.jsp.  Seems to be bypassing FBA, even though the web.xml at the app level works locally as expected:  FBA --> Welcome jsp (login.jsp) --> index.jsp (application after login)

Good part of the Saturday/Sunday trying to get the JSON version of our Group webservice to be called from my TennisApp.
Researched Jackson, and found the jars needed:
```
import com.fasterxml.jackson.core.JsonParseException;
import com.fasterxml.jackson.databind.JsonMappingException;
import com.fasterxml.jackson.databind.ObjectMapper;
```
Jars expected were not getting into the artifacts, so runtime got missing class def errors. Resolved only after reloading jars and efforts to rewrite this class: WebServiceEmailValidationJSON several times.  Occurred to me the jars werent' getting into the artifact, since this occurred at runtime in the class that instantiated WebServiceEmailValidationJSON, 
and calls the edit as this:
```
//Now validate using WebService call, since email has passed as Not NULL or blank, call method passing email string
        } else if (!webServiceEmailValidation.isValidEmail(email)) {
            AddMessage = "Please enter valid email.";
            ErrorType="emailErr";
```
This is the class I've now plugged in to return JSON instead of string.  got this working by including the jersey Client and ClientBuilder jars 
```
import javax.ws.rs.client.Client;
import javax.ws.rs.client.ClientBuilder;
import javax.ws.rs.core.MediaType;
```
running it local for now, spent way too much time configuring OpenShift to jvm 1.8, this would probably need to configure OpenShift for a 1.7 JVM to get this running as a webservice hosted out there. for now
http://localhost:9012/EmailValidation

```
package com.TennisApp.java.utilities;

import com.TennisApp.java.entity.Email;
import com.fasterxml.jackson.core.JsonParseException;
import com.fasterxml.jackson.databind.JsonMappingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.apache.log4j.Logger;
import java.io.IOException;
import javax.ws.rs.client.Client;
import javax.ws.rs.client.ClientBuilder;
import javax.ws.rs.core.MediaType;

/**
 * Created by Dave on 12/06/2015.
 * This class uses a webservice developed internally, indicated in the URL, to validate the email passed.
 * Requires the Email object imported in the class that handle either JSON or XML webservice return types.
 * An Example JSON result: {"emailAdress":"dbsullivan@madisoncollege.edu","isValid":true}
 */
public class WebServiceEmailValidationJSON {
    private final Logger logger = Logger.getLogger(this.getClass());

    private Client client;
    private String REST_SERVICE_URL = "http://localhost:9012/EmailValidation";
    Email email = new Email();

    /**
     * This method will return a Boolean result, returnValue after calling the webservice to validate the
     * email input parameter, emailToTest.
     * @param emailToTest
     * @return returnValue
     */
    public Boolean isValidEmail (String emailToTest)  {

        Boolean returnValue=false;

        this.client = ClientBuilder.newClient();
        String callResponse = client
                .target(REST_SERVICE_URL)
                .path("/json/{emailAddress}")
                .resolveTemplate("emailAddress", emailToTest)
                .request(MediaType.APPLICATION_JSON)
                .get(String.class);


        ObjectMapper jsonMapper = new ObjectMapper();
        try {
            this.email = jsonMapper.readValue(callResponse, Email.class);
        } catch (JsonMappingException e) {
            logger.error("Exception:", e);
        } catch (JsonParseException e) {
            logger.error("Exception:", e);
        } catch (IOException e) {
            logger.error("Exception:", e);
        }

        returnValue = email.getIsValid();

        return returnValue;
    }
}
```

TO DO:
Week12 homework with TOMEE and EJB message bean.

Will need TennisApp configured / running on VM - lots of jars/dependencies to resolve. In future, Maven would help this!

May try to now get to adding League_Assignment to display, maybe create a Player_Maintenance Servlet as hoped, maybe too late now to develop out more functionality.

Thin out test db examples, and reload minimum records for the VM version as well.

Will let Eric and Mitch know I could call new version of Group webservice, and share code/readme update to document the example call/result string.

If time, try OpenShift hosting again?
