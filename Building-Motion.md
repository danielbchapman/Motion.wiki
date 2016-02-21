
### Building Motion

Motion is relatively easily built but there are some steps that go above and beyond. I'm assuming you're using Eclipse but you can build Motion directly using maven if you have some skill. Due to the structure of the external libraries and native dependencies this can get a bit complex for "pure Java" users. Don't be scared, most of this is 32-bit or 64-bit compatibility. Motion should work on Windows or Mac (I develop (mostly) on Windows and run shows on Mac OS).

###Step 1, download and install a relevant version of Processing

https://processing.org/download/?processing

For Windows users you may _**STRONGLY**_ consider using 32-bit as many of the native libraries (particularly video) are built for 32bit. Just look at what you're using in your projects and sketches and make a decision based on that. In general the core libraries are pretty flexible. I've had much better luck with 32-bit and I don't see a big performance boost from 64-bit as most of my sketches are optimized for speed, not complexity in textures.

###Step 2 Install a matching JDK (32 Bit or 64 bit) and configure your build environment to use it 

_**The project requires Java 1.8**_

###Step 3, Download Toxiclibs and other libraries

**Install directly into Eclipse by import**

https://bitbucket.org/postspectacular/

> NOTE: I'm working on integrating toxiclibs via Maven here. You can use this direct fork:

> https://bitbucket.org/danielbchapman/toxiclibs/

> With any luck I'll get this pulled into the main project once I've cleaned it up.

I also incorporate a couple utility libraries, Groups (a Mongo inspired low-impact Java DB, and a Utility project).

**STEP 3.5--Fix Eclipse Warnings against JavaFX**
Technically access to JavaFX 2.2 is restricted (for instance if you're on an IBM JVM or the OpenJDK). As the User Interface is running JavaFX 2.2 now (and planned support for Processing 3) you probably need an Oracle JVM. 

After updating your project in Eclipse (Maven -> Update Project) you'll need to locate your JVM in the Libraries tab of Motion Access Rules -> Edit -> Rule(Accessible, javafx/**) This will remove somewhere around 200 warnings. Technically this isn't required, but working with that many JavaFX warnings can quickly become a chore for bug-hunting as the policy is to get warnings down to zero.

**Install via Maven**

https://github.com/danielbchapman/Groups/ 1.1.0

https://github.com/danielbchapman/Utilities/ 1.0.0

https://github.com/danielbchapman/FxApplication (Development Branch, I may break this dependency later) 0.0.1

###Step 4, Attempt a maven install and then install Project Lombok.
What is project lombok? If you're asking you need to install it now. You'll thank this team for the rest of your enterprise development life: https://projectlombok.org/

This will require some IDE or compiler reconfiguring but it is worth it. The project is basically a set of Compiler annotations that take eliminate a lot of boilerplate from your projects. I've been using it for about five years in production and it makes Java significantly easier to read and less verbose. 

What more do you want?
 
###Step 5, Reconcile the libraries

Here's where things start to get tricky. Toxiclibs is a collection of projects and we're only interested in the parts we use (but you're probably interested in a lot more once you start creating your artwork). It has some hard dependencies in the repositories that will cause conflicts. These are the OpenGL libraries, core.jar (processing) and a few others. You can modify that project to suit your needs or you can compile the individual jars and add the dependencies via the Eclipse project.

Any feedback from users is appreciated here!

###Step 6
Add processing to your project. I have constructed the `pom.xml` to use a `${baseDir}` variable to make finding the requirements easier. Simply read through the list of required libraries and add them to {{motion}}/lib/

Example:

>   &lt;dependency&gt;     
>     &lt;groupId&gt;processing&lt;/groupId&gt;  
>        &lt;artifactId&gt;core&lt;/artifactId&gt;
>        &lt;scope&gt;system&lt;/scope&gt;
>        &lt;version&gt;2.1.1&lt;/version&gt;
>        &lt;systemPath&gt;${basedir}/lib/core.jar&lt;/systemPath&gt;    
>   &lt;/dependency&gt;

###Step 7
Run `com.danielbchapman.physics.toxiclibs.Main` and take you should be greeted with a blank gray screen and some frame-rate information. 

Best of luck! Please contact me with any useful information or updates to this guide. 

> Note: this step as been improved in the new Maven build. Please try **maven build:package** (currently Win32) which will > provide an executable jar. If you're running outside the IDE this should be the first place to start. A Mac build is on > the way as well as Windows 64.

> Written with [StackEdit](https://stackedit.io/).`enter code here