Imagine you are developing a web application which consumes multiple APIs. One may encounter multiple scenarios which requires application management on the fly.

* Application has dependency on different APIs and its features needs to be released in dark and turned on once the relevant API is available in production environment.
* Application feature should be turned on/off depending on business decision.
* Application cache or resource bundles needs to be refreshed.

In each of the above scenarios, one needs an efficient, stable and reusable way to manage your application. Additionally the management should be accessible through web/email interface or through an api via different protocols so that Business or System administrators should be able to manage. Fortunately JMX provides one such way.

_**How to Manage?**_

Assume an internet banking application. It may have features such as Balance check, Mini Statement, Monthly Statement, Online Payments, Standing Instructions, Fund Transfers. Each of these features can be enabled or disabled and such management can be achieved through JMX.


Step 1: Create a JMX MBean with its boolean variables representing each of the above features.

Step 2: Since these values need to be persisted, use serialization to persist them and provide setter and getter methods on these variables.

Step 3: Use a MBean Server to export and make MBeans available for remote management. Generally servlet containers like Tomcat have MBean Server included in it.

Step 4: Depending on further requirement, using connectors/adaptors expose MBeans either through a web interface, or they can be accessed remotely through JConsole.

Step 5: Wire MBean into application to enable/disable features.

_**Food for thought:**_

* MX4J, Jolokia and OpenDMK implements JMX specification and provide much better tools to expose JMX MBeans through Web and REST interfaces.
* Reloading Cache/Resource bundles is often a managed operation and needs to be dealt differently.
* The Management gets tricky when the application is in a cluster, making it redundant to manage it in each of the instances. Similar to Weblogic admin console one can put up a wrapper which multi-casts the changes to each of the MBeans in different instances.
* While exposing application features through JMX is easy, security is another aspect, that needs to be taken as to who and how can these features be managed.

_**Further Resources:**_

[JMX Wiki](https://en.wikipedia.org/wiki/Java_Management_Extensions)

[JMX Specification](http://www.oracle.com/technetwork/articles/javase/jmx-138825.html)

[JMX for dummies](http://mathdotrandom.blogspot.com/2010/09/jmx-tutorial-for-dummies.html)