### https://github.com/leadedge/Spout2
***
_NOTE: The integration seems sporadic. If you are not able to connect to Spout consistently please get in touch with me._
***
Spout is a common application in the video pipeline similar to Syphon on OSX (but for the Windows operating system). Integrating Spout with Motion requires a bit of configuration to get it working with Motion (though you can reference one of the releases where this work is already done.

First, Spout has two branches and they both share the "JSpout" DLL. Here's the problem:

```java
public class JSpout
{

  static
  {
    System.loadLibrary("lib/JSpout");
  }
...
```
JSpout just assumes you're using JSpout.DLL and doesn't really look at the underlying platform. For this to work with Motion you need to include the right DLL and this code has been changed to be the following:

```java
static
  {
    //https://github.com/leadedge/Spout2
    //https://github.com/leadedge/Spout2/tree/master/PROCESSING
    //32 or 64 bit
    String arch = System.getProperty("sun.arch.data.model");
    //example: lib/JSpout32.dll or JSpout64.dll
    try
    {
      System.loadLibrary("lib/JSpout" + arch);  
    }
    catch(SecurityException | UnsatisfiedLinkError e)
    {
      //Fallback for people who don't follow instructions
      e.printStackTrace();
      System.err.println("[CRITICAL] ^^^ Library was not loaded per the architecture and Spout may not work!");
      System.loadLibrary("lib/JSpout");
    }
  }
```
Secondly, the Spout library isn't functioning properly (probably because Motion uses several different graphics contexts and the methods rely on SETTING a context at construction. This is a known issue and is high priority in the list. 

Syphon works beautifully at the moment. (OSX only)
