Welcome to the bibleget-openoffice wiki! Here developers can see how to setup the development environment in order to succeed in building locally the BibleGet plugin for Open Office, and thus proceed to contribute to the development themselves.

The process is pretty much the same for LibreOffice, which simply uses it's own SDK. I myself am using a Windows machine for development, so the examples used in this documentation will mostly make references to a Windows environment. Anyone using a different environment is welcome to contribute to this wiki and share the information about that environment for other developers.

1. Install **Apache Open Office** . As of the writing of this document, it is AOO 4.1.7. https://www.openoffice.org/download/index.html (click on Download Full Installation).
1. Install the corresponding **AOO SDK** (the version number should be the same as the Open Office installation). From the same page as above click on the "Software Development Kit" link in the right sidebar: https://openoffice.apache.org/downloads.html 
1. Install **Netbeans** (at the time of the plugin’s first release, this was Netbeans 8; at the time of writing this document it is Netbeans 12, and it seems to be compatible just the same)
1. Install the **AOO plugin for Netbeans**. In Netbeans 8 / 8.1 the plugin can be found in **Tools -> Plugins -> Available plugins**. In Netbeans 12 it will need to be installed manually, please refer to this page:
https://wiki.openoffice.org/wiki/OpenOffice_NetBeans_Integration#NetBeans_8.x_and_Apache_OpenOffice_4.1.x
    
    This page will forward to the download page: http://plugins.netbeans.org/plugin/57917/apache-openoffice-api-plugin
    
    From here you can download the NBM file which you can then drag onto the running instance of Netbeans in order to install the plugin.
    
    Once the plugin is installed, you will find the settings under **Tools -> Options -> Misc -> AOO API Plugin** , where you will have to point **Installation of Apache OpenOffice** to the path of your Open Office installation (on Windows this is typically  `C:\Program Files (x86)\OpenOffice 4` ), and **Installation of Apache OpenOffice SDK** to the path of your AOO SDK installation (on Windows this is typically  `C:\Program Files (x86)\OpenOffice_4.1.6_SDK\sdk` ).
Install a **Java Development Kit, 32 bit**. AOO on Windows is only 32 bit and will only support a 32bit JRE, so for all round compatibility the BibleGet plugin is built only with a 32bit JDK. This means that the highest possible version is **JDK 8**, because later versions are only 64bit. Also a version of at least JDK 8 is required for the other libraries that are needed. So please install **JDK 8 32 bit**.
1. Install a Glassfish server instance in your Netbeans:
    * Select **Tools -> Servers** (or Server Manager) to open the Servers dialog
    * Click **Add Server**
    * Under Server, select **GlassFish v5** (or Glassfish v3, or whatever version is available) and click **Next**
    * Under **Platform Location**, browse to or enter the location of your GlassFish Server installation (default on Windows is
  `C:\Users\yourusername\GlassFish_Server\glassfish` , I just left the default)
    * Click **Next**
    * Under **Domain**, use the drop-down list to select an existing domain, type in the path to the domain directly in the field, or type the name of a new domain to create (default on Windows was **domain1** for me, I just left the default)
    * Click Finish (you don’t need to enter username or password)
    
    Once the Glassfish Server is setup, you should be able to find “JAVA DB” among the available libraries.
1. Fork your own copy of the Github url https://github.com/BibleGet-I-O/bibleget-openoffice.git  
1. Clone your forked copy into Netbeans: **Team -> Clone** and under **Remote Repository -> Repository URL** paste your forked copy’s repo url, along with your Github user credentials.
1. Once the project is finished synchronizing from the remote repository, you will have to make sure the necessary libraries are installed. Right click on the project and select **Properties -> Libraries** (or if there is a **Libraries** folder in the project you can right click there and select **Properties**, it should open **Project Properties -> Libraries** directly). Make sure that the **OpenOffice SDK** and the **JAVA DB DRIVER** libraries are present under Classpath, if not click on the ` + ` to the right of **Classpath** and select **Add library…** , you should find **OpenOffice 4.1.7** there as well as **JAVA DB DRIVER** (if you have already set up the Glassfish Server instance). Some libraries will need to be downloaded:
    * https://repo1.maven.org/maven2/com/glazedlists/glazedlists/1.11.0/glazedlists-1.11.0.jar 
    * https://downloads.apache.org//commons/lang/binaries/commons-lang3-3.11-bin.zip 
    * https://downloads.apache.org//commons/text/binaries/commons-text-1.9-bin.zip 
    * https://repo1.maven.org/maven2/javax/json/javax.json-api/1.1.4/javax.json-api-1.1.4.jar 
    
    Once these are downloaded and unzipped you can you can simply drag the corresponding JAR files onto the **Libraries** section of the project outline. 
1. The Development environment should now be complete. Right clicking on the project, there should be some context menu items from the AOO extension for Netbeans (probably near the bottom of the list):
    * Debug the extension in Apache Open Office
    * Install the extension in Apache Open Office
    * Create the OXT file
    * Publish the extension on the Apache OpenOffice website
    For development purposes, the most useful context menu item will be *Debug the extension in Apache Open Office*. This will temporarily install the current build of the plugin in Open Office (it will replace any existing installation of the plugin, at least temporarily). Allow it to do so, accept the license agreement, and then once the installation is complete go ahead and close the extensions window. Open Office should open (or at least the initial suite interface, where you can choose to create a new document). You should now find the new BibleGet menu! And a floating toolbar with the same items as in the top level menu. And any debug information (such as `System.out.println` calls) will be output to the Netbeans console.

***

**NOTE 7 October 2020**: my initial development environment is working fine with the current setup. However, when trying to recreate the environment on my office PC by pulling from the repository, I am finding that the derby database is not being populated with the metadata information from the BibleGet servers. I have to dig into this and see what the issue is: was something not synched correctly with the repository? Is something missing in the secondary development environment? Is communication with the BibleGet server not succeeding in the secondary environment?

Here are a couple differences, I will test them tomorrow to see if they make a difference:
* the document [Extension_Development_with_IntelliJ_IDEA](https://wiki.openoffice.org/wiki/Extension_Development_with_IntelliJ_IDEA) mentions that, among the jar files needed, are `C:/Program Files/OpenOffice.org 2.2/program/classes/jut.jar` and `C:/Program Files/OpenOffice.org 2.2/program/classes/officebean.jar`. I don't believe this is the issue, for one thing I'm simply including the whole OpenOffice library as is, in both cases, and in both cases these two files don't seem to be present in the included library? Upon inspecting the library, I only see the following JAR files:
    * `C:/Program Files/OpenOffice.org 2.2/program/classes/juh.jar`
    * `C:/Program Files/OpenOffice.org 2.2/program/classes/jurt.jar`
    * `C:/Program Files/OpenOffice.org 2.2/program/classes/ridl.jar`
    * `C:/Program Files/OpenOffice.org 2.2/program/classes/unoil.jar`
    
    Even though those two files are present in the same path along with a whole bunch of other jars (`actually the path is D:\Program Files (x86)\OpenOffice 4\program\classes`).
* In my initial development environment, I'm including the whole `Java EE from Glassfish` library, and not just the `javax.json` jar file. I'm guessing this could very well be the issue. Will test tomorrow. If the library isn't available for any reason, I believe it can be downloaded here: https://www.oracle.com/java/technologies/java-ee-sdk-download.html

**NOTE 8 October 2020**: there is a library `JAVA EE from Glassfish` in the Netbeans 12 setup on my work PC, but it doesn't seem to have `javax.json` ? 
* If I try downloading Glassfish, and creating a new library from the download: adding the jars from `C:\Users\dorazio\Downloads\glassfish-5.0.1\glassfish5\mq\lib` seems to allow to compile correctly, and it has javax.json, but it still doesn't fix the underlying issue of the derby database not being populated from the online information...
* If I try creating a new library from the download: when adding the jars from `C:\Users\dorazio\Downloads\glassfish-5.0.1\glassfish5\glassfish\modules` , build goes into error for some reason...
* I made sure the derby server was not running within Netbeans, to make sure it wasn't keeping a lock on the tables... still didn't fix, even when deleting the tables and letting them get recreated
* I think I have made some progress, doing more debugging I'm getting this: 
```
    ott 08, 2020 2:25:21 PM io.bibleget.HTTPCaller installCert
    GRAVE: null
    there seems to have been some trouble installing the certificate
    Database is initialized too!
    getMetaData received a valid request for VERSIONS
    java.security.cert.CertificateException: Could not parse certificate: java.io.IOException: Stream closed
```
I had created a manual installation of the Let's Encrypt public certificate in the last release, since it wasn't recognized by my JRE. Theoretically it should be included in the keystore in JRE 1.8, but it still wasn't working on my machine so I created a function to manually install it. Check this function!
