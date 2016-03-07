# JSypon (Processing Library)
> ##Notes on building from the source
> **if you have trouble with the dependencies consider copying the `/lib` folder from the release for your system.**

> Motion currently uses the last release for Processing 2.0 but this will be reworked to use Processing 3 in the near future. 
> ###Syphon issues

> It looks like there's a bug with the RC3 downloads missing some of the framework, RC1 seems to work fine.
> (https://github.com/Syphon/Processing/releases/tag/latestv2) 

> (Here's a post with a working download)

> https://socram484.wordpress.com/2013/09/12/using-syphon-with-processing-into-madmapper/

> **NOTE: This appears to be broken off this project, JSyphon isn't loading properly**
> You need the following files:
> * jsyphon.jar
> * libJSyphon.jnilib
> * Syphon
> * Syphon.jar

> These are available as a Zip and I've mirrored that here:

> https://onedrive.live.com/redir?resid=7CD1566E6B004D3B%2152334

> You can find the required libraries in the "library" folder. This is a build of the RC3 version (latest) with a different native library from JSyphon which appears to fix the issue of frames not sharing.

Motion shares frames via Syphon on Apple's OSX Operating System. Much like the JSpout implementation on Windows this frame sharing takes a native frame and shares it if the library is found.

The releases have the libraries included but this is as simple as dropping the following files into the library (Maven will complain if you don't have the libraries on the OSX build as Syphon or Spout are the most reasonable way to use Motion in an installation.

```xml
<!-- MAC x64 -->
		<profile>
			<id>mac</id>
			<activation>
				<os>
					<family>mac</family>
				</os>
			</activation>
			<properties>
				<motion.manifest>MAC.MF</motion.manifest>
				<motion.platform>OSX</motion.platform>
			</properties>
			<dependencies> 
				<dependency> 
					<groupId>gluegen-rt</groupId> 
					<artifactId>natives</artifactId> 
					<scope>system</scope> <version>2.1.1</version> <systemPath>${basedir}/lib/gluegen-rt-natives-macosx-universal.jar</systemPath> 
				</dependency>
				<dependency> 
					<groupId>jogl-all</groupId>
					<artifactId>natives</artifactId>
					<scope>system</scope> 
					<version>2.1.1</version> 
					<systemPath>${basedir}/lib/jogl-all-natives-macosx-universal.jar</systemPath> 
				</dependency>
				<!-- Syphon, this isn't a hard dependency, but the application is probably useless without it -->
				<dependency> 
					<groupId>Syphon</groupId> 
					<artifactId>natives</artifactId> 
					<scope>system</scope> 
					<version>1.0.0</version> 
					<systemPath>${basedir}/lib/Syphon.jar</systemPath> 
				</dependency> 
				<dependency> 
					<groupId>jsyphon</groupId> 
					<artifactId>natives</artifactId> 
					<scope>system</scope> 
					<version>1.0.0</version> 
					<systemPath>${basedir}/lib/jsyphon.jar</systemPath> 
				</dependency>
			</dependencies>
```

The simple way to include this is via the JSyphon libraries found here: https://github.com/Syphon/Java/tree/master/JSyphon
These have been packaged for use in Processing here: https://github.com/Syphon/Processing

As the excerpt from the `pom.xml` specified you need the Syphon.jar, jsyphon.jar, and the native libraries from the Processing project. 

