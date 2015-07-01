This project is developed under the [GSoC program](https://www.google-melange.com/gsoc/project/details/google/gsoc2015/vaioco/5741031244955648) and with the supervision of the [Honeynet project](https://www.honeynet.org/node/1213).  

Simple and easy to use toolkit for intercept virtual-method calls. Hooking is based on library injection (using code from ADBI by Collin Mulliner) and tampering the vtable in-memory. This toolkit can be used on the Android emulator and on a real-world device as well.

ART is the new Android application runtime. It is based on Ahead-of-time approach, instead of Just-in-Time approach used by Dalvik Virtual Machine. 
From the Android version 4.4.4 users can switch to ART runtime, from the lollipop version it is the default runtime.

The Android applications are now compiled into native code, so when an application is installed the Android system calls the binary "dex2oat" in order to convert the DEX file into an OAT file (the new file format used by ART). The new OAT file is saved into the dalvik-cache directory, and it will loaded as a dynamic object into the application virtual memory.
  
This project aims to implement an old technique against the new Android runtime ART. Tampering the vtable's pointer we can detour a call to a virtual-method. The ART vtable is used for lookup a virtual-method inside a Java Class type, in order to implement things like polymorphism.
At the following [link](https://steelcode.github.io) you can find more technical information about how the vtable is used inside the ART runtime.

[Test App repository](https://github.com/steelcode/TestingMalwareApp)

[ART hook Java-bridge](https://github.com/steelcode/art-hook-bridge-gsoc15)

## Getting started
All the info you need to know before starting the ART-journey are described inside the [[getting started]] page.


## How it works

This toolkit is loaded as shared library into the target virtual memory using the hijack injection tool.

In order to detour a virtual-method call, we need to define the alternative method (address) to call (the _patch code_). This toolkit permits to define the patch code using the Java programming language, it will be loaded (using the system class loader) at runtime as DEX file.  

There are two examples hook defined in the code, against the **getDeviceId** and **openFileOutput** API methods.

The following paragraphs describe how the hooking engine works

### java patch code definition

The following code define two *patch methods*. Each patch function must have as first argument an Object, it represent the **this** Object (we are intercepting virtual-methods call). The toolkit permits to call the original method implementation from the Java world using the JNI facilities.  
The following method *callOriginalMethod* has a native implementation inside the toolkit.

```
public static native Object callOriginalMethod(String key, Object o, String s);

public static String getDeviceId(Object o) {
    System.out.println("FAKE GETDEVICEID!!");
    System.out.println("obj =: " + o.toString() + o.getClass().getName());
    //return "w00t";
    return callOriginalMethod(hooked_key, o, "unused") + "!!!w000t!!!!";
}
public static FileOutputStream openFileOutput(Object o, String s, int i) {
    System.out.println("FAKE OPEN FILE OUTPUT !!!!");
    System.out.println("obj =: " + o.toString() + o.getClass().getName());
    return (FileOutputStream) callOriginalMethod(hooked_key2, o, s);
}

```
The patch code must be compiled as DEX file, it will be loaded at runtime from the library.  

To follow this DEMO presentation you can find the an DEX file at "examples/target.dex" which containts the above Java code. The source code is available at this [repo]().  
All the logs are tagged with "ARTHOOKDEMO" string.

### hooking engine


+ fun and profit

* [Intro](https://steelcode.github.io/2015/06/21/android-art-internals---1/)
* [ART - internals](http://steelcode.github.io/2015/06/21/android-art-internals---classes-and-methods---2/)
* [ART - vtable hooking](https://steelcode.github.io/android/2015/06/21/art-hooking-vtable-for-fun-and-profit/)


## How to use
in order to use this tool, you need to through the following steps:

1. compile the code running the script *build.sh* (use *clean.sh* to clean)
2. push the files to the device/emulator using the script *pusher.sh*
3. push the DEX file which contains the Java patch code using the script *push_dex.sh*
4. connect to the device using ADB, and run the *init.sh* script to prepare the environment:
    4. `cd /data/local/tmp`
    4. `chmod 777 init.sh`
    4. `sh init.sh`
5. use ps to identify the target process PID
6. run *hijack* binary to inject the shared library into the target process memory. it will start the hooking engine.
