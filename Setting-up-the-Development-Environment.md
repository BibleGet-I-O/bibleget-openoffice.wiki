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
1. Install a **Java Development Kit, 32 bit**. AOO on Windows is only 32 bit and will only support a 32bit JRE, so for all round compatibility the BibleGet plugin is built only with a 32bit JDK. This means that the highest possible version is **JDK 8**, because later versions are only 64bit. Also a version of at least JDK 8 is required for the other libraries that are needed. So please install **JDK 8 32 bit**.
1. _Optional: Install a Glassfish server instance in your Netbeans:_
    * _Select **Tools -> Servers** (or Server Manager) to open the Servers dialog_
    * _Click **Add Server**_
    * _Under Server, select **GlassFish v5** (or Glassfish v3, or whatever version is available) and click **Next**_
    * _Under **Platform Location**, browse to or enter the location of your GlassFish Server installation (default on Windows is_
  _`C:\Users\yourusername\GlassFish_Server\glassfish` , I just left the default)_
    * _Click **Next**_
    * _Under **Domain**, use the drop-down list to select an existing domain, type in the path to the domain directly in the field, or type the name of a new domain to create (default on Windows was **domain1** for me, I just left the default)_
    * _Click Finish (you don’t need to enter username or password)_
    
    _Once the Glassfish Server is setup, you should be able to find “JAVA DB” among the available libraries._
    _This can be useful if you want to be able to connect to the Derby database from the Netbeans interface (under `Services -> Servers` and `Services -> Databases`)._
1. As for using the embedded database driver in the actual codebase, I don't believe a version any higher than 10.14.2.0 can be used with JRE 1.8, so the embedded driver found in the `derby.jar` from [Apache Derby 10.14.2.0 here](https://downloads.apache.org/db/derby/db-derby-10.14.2.0/db-derby-10.14.2.0-bin.zip) has been included already in the project libraries. Please verify that it is in fact present.
1. Fork your own copy of the Github url https://github.com/BibleGet-I-O/bibleget-openoffice.git  
1. Clone your forked copy into Netbeans: **Team -> Clone** and under **Remote Repository -> Repository URL** paste your forked copy’s repo url, along with your Github user credentials.
1. Once the project is finished synchronizing from the remote repository, you will have to make sure the necessary libraries are installed. Right click on the project and select **Properties -> Libraries** (or if there is a **Libraries** folder in the project you can right click there and select **Properties**, it should open **Project Properties -> Libraries** directly). Make sure that the **OpenOffice SDK** library is present under Classpath, if not click on the ` + ` to the right of **Classpath** and select **Add library…** , you should find **OpenOffice 4.1.7** there. Some libraries will need to be downloaded (they should be packaged into the libraries folder in the repository already):
    * https://repo1.maven.org/maven2/com/glazedlists/glazedlists/1.11.0/glazedlists-1.11.0.jar 
    * https://downloads.apache.org/commons/lang/binaries/commons-lang3-3.11-bin.zip 
    * https://downloads.apache.org/commons/text/binaries/commons-text-1.9-bin.zip 
    * https://repo1.maven.org/maven2/javax/json/javax.json-api/1.1.4/javax.json-api-1.1.4.jar
    * https://repo1.maven.org/maven2/org/apache/derby/derby/10.14.2.0/derby-10.14.2.0.jar
    
    Once these are downloaded and unzipped you can you can simply drag the corresponding JAR files onto the **Libraries** section of the project outline. 
1. The Development environment should now be complete. Right clicking on the project, there should be some context menu items from the AOO extension for Netbeans (probably near the bottom of the list):
    * Debug the extension in Apache Open Office
    * Install the extension in Apache Open Office
    * Create the OXT file
    * Publish the extension on the Apache OpenOffice website
    
    For development purposes, the most useful context menu item will be *Debug the extension in Apache Open Office*. This will temporarily install the current build of the plugin in Open Office (it will replace any existing installation of the plugin, at least temporarily). Allow it to do so, accept the license agreement, and then once the installation is complete go ahead and close the extensions window. Open Office should open (or at least the initial suite interface, where you can choose to create a new document). You should now find the new BibleGet menu! And a floating toolbar with the same items as in the top level menu. And any debug information (such as `System.out.println` calls) will be output to the Netbeans console.

## Development branch
Since the HTMLEditorKit in Java Swing is quite outdated (doesn't allow for CSS3 or HTML5), I would like to find an alternative. I'm looking into the Java Chrome Embedded Framework, which should support all of the latest web technologies, seeing that it brings the Chrome browser to a Swing / AWT application. The attempt to implement JCEF was started under a `JCEF` branch, which was pulled into the `master` and `development` branches on October 22nd 2020 seeing that development for the JCEF functionalities was at a good point.

### Steps to take to make sure the development environment is ready for JCEF
This development process is taking for granted a Windows environment. The final integration should contemplate compatibility with Linux (both x86 and x64) and MacOS (x64). For development purposes, seeing I mostly have access to Windows machines, I'm testing JCEF integration in a Windows environment (which is only x86 for OpenOffice).
In the development branch, the necessary `JAR`s for an x86 Windows build should already be included in the `Libraries` folder; make sure they are also referenced in the project's classpath (in Netbeans, right-click on **Libraries** -> **Properties** and make sure the JARs are in the Classpath). These are the necessary JARs:
* `gluegen-rt.jar`
* `gluegen-rt-natives-windows-i586.jar`
* `jcef.jar`
* `jcef-tests.jar`
* `jogl-all.jar`
* `jogl-all-natives-windows-i586.jar`

It is not however sufficient to include the JARs in the classpath, the native libraries also need to be included. To be honest I have not yet succeeded in referencing them using the `RUN -> VMOptions -> -Djava.library.path=path/to/JCEF/native/libraries` or trying to set `java.library.path` at runtime from within the code, I have only succeeded by including the path to the native libraries in my system path.
The necessary build can be obtained from here: https://github.com/jcefbuild/jcefbuild/releases/download/v1.0.10-84.3.8%2Bgc8a556f%2Bchromium-84.0.4147.105/win32.zip . If you are referencing the JAR's included in the Libraries folder in the Classpath, please make sure you use this version of the jcefbuild, those JAR files come from exactly this **jcefbuild**.
Extract this zip file to a folder on your computer and add that folder to the System PATH variable. If you have a User PATH variable you will probably need to add the folder to the User PATH variable (which takes precedence over the System PATH variable, I was still getting an error until  I added the folder to my User PATH variable). The folder to include is `jcef_win32_1-0-10-84\java-cef-build-bin\bin\lib\win32` which contains the native libraries (`.pak` and `.dll` files). I would like to find a way to package these files with the plugin and make sure they are within the `java.library.path` on runtime, but one step at a time. First step is simply getting it to work.

The code where I am testing an implementation of JCEF is in `Source Packages -> io.bibleget -> OptionsFrame.java`, which creates the Preferences window / frame for the BibleGet plugin. The frame is created both by the `.java` file and the corresponding `.form` file which is hidden at least in the Netbeans IDE, since it is dealt with in the **Design** view (when you open the source file you can switch between `source` and `design`). I added a `JInternalFrame` swing component in design view which has a name of `jInternalFrame1`, and a `POST creation code` of `jInternalFrame1.getContentPane().add(browserUI, BorderLayout.CENTER);`. The creation of `browserUI` is handled in the source java:
* lines 42-26
```java
import org.cef.CefApp;
import org.cef.CefClient;
import org.cef.CefSettings;
import org.cef.OS;
import org.cef.browser.CefBrowser;
```
* lines 83-86
```java
    private final CefApp cefApp;
    private final CefClient client;
    private final CefBrowser browser;
    private final Component browserUI;
```
* lines 453-459
```java
        CefSettings settings = new CefSettings();
        settings.windowless_rendering_enabled = OS.isLinux();
        cefApp = CefApp.getInstance(settings);
        client = cefApp.createClient();
        browser = client.createBrowser( DataUri.create("text/html",previewDocument), OS.isLinux(), false);
        browserUI = browser.getUIComponent();
```
* and finally lines 462-463, after `initComponents()` (which handles the creation of all of the swing components in the design view with the relative creation codes)
```java
        jInternalFrame1.setLayout(new BorderLayout());
        jInternalFrame1.getContentPane().add(browserUI, BorderLayout.CENTER);
```

* note: no need to `pack()` because it is done within `initComponents()`*
* note: `setLayout(new BorderLayout())` is not required in the jcefbuild sample applications, apparently it is required when building with Netbeans according to the results of my testing. Without this, the component will not initialize correctly...*

This test was created following examples found [here](https://medium.com/@daniel.bischoff/integrating-chromium-as-a-web-renderer-in-a-java-application-with-jcef-72f67a677db6) and [here](https://www.magpcss.org/ceforum/viewtopic.php?f=17&t=14713). There are a few similar examples around the web, along with the sample applications included in the jcefbuild (such as `jcef_win32_1-0-10-84\java-cef-build-bin\bin\tests\simple`).
