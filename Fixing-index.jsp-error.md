If you're getting the "The superclass "javax.servlet.http.HttpServlet" was not found on the Java Build Path" error.

Go to the toolbar go to Project -> Properties
Click Project Facets on the left side panel and check the following:
- Dynamic Web Module
- Java
- JavaScript
Then open the Runtimes tab on the right side. Select your Apache Tomcat version and hit ok.
