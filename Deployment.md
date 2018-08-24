This section doesn't really cover how to deploy this application but provides information on how to run the application.

## Prerequisites ##

Before installing the project, you'll need to have [node][node].

## Project Setup ## 

1. To run the application, register for a [SMART Sandbox account][smart-sandbox]. 

2. Register a new app manually as shown below in SMART DSTU2 Sandbox.

![SMART app configuration][smart-app-config]

Click "Save" to register the app. This will add the app to your account and create a client id for app authorization. 

The new OAuth 2 client id will be displayed in a banner at the top of the page and can be viewed at any time by clicking on the application icon to view more details.

> **`launch.html`**
<br />launch.html is the SMART app’s initial entry point, would be invoked by the application launching the SMART app. In the SMART documentation, this is the app’s “launch URL”. As the entry point into the SMART app, this page will kick-off the SMART authorization workflow.

> **`index.html`**
<br />This page will be invoked via redirect from the Authorization server at the conclusion of the SMART authorization workflow. When this page is invoked, the SMART app will have everything it needs to run and access the FHIR API.


3. Click on the app and set the app scopes to `launch online_access patient/*.* openid profile` and save.

| Scope           | Grants         |
| -------------   |:-------------|
| `launch`          | Permission to obtain launch context when app is launched from an EHR. Required for EHR launch. |
| `online_access`   | Request a refresh_token that can be used to obtain a new access token to replace an expired one, and that will be usable for as long as the end-user remains online. Required for EHR launch.      |
| `openid, profile` | Permission to retrieve information about the current logged-in user. Required for EHR launch.  |
| `patient/*.*` | Permission to read and write Patient and Observation resource for the current patient. |

4. Navigate to the project folder and install the project by running the following from the command line:

       $ npm install


5. And start the application by passing the client id generated in the step 2 to `CLIENT_ID`.

     ```shell
     CLIENT_ID=<client_id> NODE_ENV=<node-environment> npm start
     ```

6. Now to run the app, log back to [SMART Sandbox][smart-sandbox] and click on the app
you have registered and click on "Launch" button. The console will ask if the app you’re launching requires a patient in context. The app requires a patient, so select yes and choose a patient. Finally, click launch and the console will redirect to the application.



***
**Note:**

New launch URL: https://launch.smarthealthit.org/?auth_error=&fhir_version_1=r2&fhir_version_2=r2&iss=&launch_ehr=1&launch_url=http%3A%2F%2Flocalhost%3A3000%2Flaunch&patient=&prov_skip_auth=1&provider=&pt_skip_auth=1&public_key=&sb=&sde=&sim_ehr=1&token_lifetime=15&user_pt=

***

[node]: https://nodejs.org/en/
[smart-sandbox]: https://sandbox.smarthealthit.org/#/start
[smart-app-config]: 
