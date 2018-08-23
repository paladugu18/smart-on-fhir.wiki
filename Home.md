This application is a fully interactive SMART application-`Patient Medication Viewer` that connects to FHIR resources. 

When the application is launched from the SMART sandbox with the patient selected, it displays the patient information along with the list of patient's current medications and when a medication is selected it displays the medication details.


## Technical Structure ##

This application is built on react using redux and uses webpack-dev-server. The entry point to the application is `index.html` and since it's a SMART application, SMART apps are authorized through the specified URL launch. And in this application, `launch.html` serves as the application launch endpoint.

> **`launch.html`**
<br />launch.html is the SMART app’s initial entry point, would be invoked by the application launching the SMART app. In the SMART documentation, this is the app’s “launch URL”. As the entry point into the SMART app, this page will kick-off the SMART authorization workflow.

> **`index.html`**
<br />This page will be invoked via redirect from the Authorization server at the conclusion of the SMART authorization workflow. When this page is invoked, the SMART app will have everything it needs to run and access the FHIR API.

## Demo ##
* When there are active medications

![demo: patient medications exist][smart-app-medications-exist]

* When there are no active medications

![demo: No active medications][smart-app-no-medications]




[smart-app-medications-exist]: 
[smart-app-no-medications]: 


