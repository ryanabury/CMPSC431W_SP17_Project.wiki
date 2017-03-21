This document will explain how to set up one's development environment. This document only explains how to set up the development environment for eclipse, because Ethan found it was a real bitch to set up eclipse so he doesn't want to do another IDE. If you manage to get it set up for another one, feel free to edit this document with that information.

# Required Software
* Eclipse Neon (Have not tested older versions, but they may work)
* Tomcat 8.5
* MySQL Community Server 5.7

# Configure MySQL Server
1. Download MySQL Server From [here](https://dev.mysql.com/downloads/mysql/).
2. Follow prompts to install for your OS.
3. Make a note of the port number for your system (usually 3306).

# Import Project
The eclipse project is called "Fusion Web Application".

# Setting Up Tomcat Server
Follow [this](https://www.eclipse.org/webtools/jst/components/ws/1.0/tutorials/InstallTomcat/InstallTomcat.html) tutorial.

# Testing Setup
There is a file in the project called `index.jsp`. Right click and run this file "on server" to see if it works. If it works the contents of the file should be displayed as a web page.
