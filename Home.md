This project is developed under the [GSoC program](https://www.google-melange.com/gsoc/project/details/google/gsoc2015/vaioco/5741031244955648) and with the supervision of the [Honeynet project](https://www.honeynet.org/node/1213).  

### ARTDroid: Simple and easy to use framework to intercept virtual-method calls under the Android ART runtime.  
This framework can be used on the Android emulator and on a real-world device as well.

ART is the new Android application runtime. It is based on compilation Ahead-of-time, instead of Just-in-Time approach used by Dalvik Virtual Machine. 
From the Android version 4.4.4 users can switch to ART runtime, from the lollipop version it is the default runtime.

Using ART runtime Android applications are compiled into native code. When an application is installed the binary "dex2oat" is used to convert the DEX file into an OAT file (the new file format used by ART). The new OAT file is saved under the *dalvik-cache* directory and it will loaded as a dynamic object when the application is executed.
  
This project aims to implement an old technique (vtable hijacking) against the new Android runtime ART. Tampering the ART vtable's pointers we can detour calls to virtual-methods. The ART vtable is used for lookup a virtual-method inside a Java Class type, in order to implement things like Java polymorphism.  
At the following [link](https://steelcode.github.io) you can find more technical information about how the vtable is used inside the ART runtime.

ARTDroid includes as git-submodule the *hijack* source code taken from [ADBI](https://github.com/crmulliner/adbi) project by Collin Mulliner.

[Test App repository](https://github.com/steelcode/TestingMalwareApp)

[ARTDroid demo](https://github.com/steelcode/art-hook-vtable-gsoc15/tree/master/examples/arthook_demo)


## Getting started and dependencies
All the info you need to know to run ARTDroid are described inside the [[getting started]] page.


## How it works


### libarthook

The library provides the hooking functionality, it is compiled as a static library (libarthook.a). You need to link it in you code and compile as a shared library.
The shared library must be injected inside the target process using the "hijack" tool. In "examples/arthook_demo" directory there is a demo to show how the framework works.


In order to detour a virtual-method call, we need to define the (address of) alternative method to call (the _patch code_). The framework permits to define the _patch code_ using the Java programming language, it will be loaded (using the system class loader) at runtime using the DEX file.  

As demo, the DEX file "examples/classes.dex" provides the _patch code_ written in Java. It defines two demo hooks against **getDeviceId** and **openFileOutput** API methods.

The following paragraphs describe how the hooking engine works:

### java patch code definition

Users can write their _path code_ in Java language, specifing the "control logic" and which methods they want to hook, it will be loaded at runtime by the framework.

The following code define two *patch methods*. Each patch method must have as first argument an Object (it represent the reference to the **this** Object), following by the original method's arguments. The framework permits to call the original method implementation from the Java world using Java reflection. (for tech details see the blog posts)

```
public static String getDeviceId(Object thiz) {
    String imeistring = "";
    Log.d(TAG, "FAKE GETDEVICEID !!");
    Log.d(TAG, "obj =: " + thiz.toString() + thiz.getClass().getName());
    Method m = null;
    try {
        m = thiz.getClass().getMethod("getDeviceId", null);
        imeistring = (String) m.invoke(thiz, null);
        return imeistring + "!!!w00t!!!!";
    } catch (Exception e) {
        [...]
    } 
    
}

public  static FileOutputStream openFileOutput(Object thiz, String s, int i) {
    Log.d(TAG, "FAKE OPEN FILE OUTPUT name : " + s + " mode: " + i);
    Log.d(TAG, "obj =: " + thiz.toString() + thiz.getClass().getName());
    Method m = null;
    FileOutputStream res = null;
    try {
        m = thiz.getClass().getMethod("openFileOutput",String.class, int.class);
        res = (FileOutputStream) m.invoke(thiz,s,i);
    } catch (Exception e) {
		[...]	
	}
    return res;
}
```

## How to use

*please, first read [[getting started]] page!*

The following are easy to follow step-by-step instructions for howto build and use ARTDroid.

The are one DEX example included in the library, it hooks "getDeviceID" and "openFileOutput" API methods. The included example _patch code_, provided as DEX file ("examples/classes.dex"), log the call arguments inside logcat and modify the value returned by "getDeviceID".

There is an "all-in-one" script to automate the demo execution, 
please run emu or connect the phone and type the following commands:

```
cd scripts
bash rundemo.sh

```
The following are the steps executed by the above script.


++ build all ++

Use "install.sh" script to automate the building of ADBI and ARTDroid. It builds the projects and push the results files to the device/emu calling the script "pusher.sh"

```
cd scripts
bash install.sh
```

If you want to compile the project manually, please look at the build/clean scripts inside the root project dir.

++ push patch code ++

Use "push_path_code.sh" script to push the _patch code_ to the device/emu.  It takes the _patch code_ as DEX or APK file format.

++ how to run the example  ++


```
adb shell
su
cd /data/local/tmp
chmod 777 init.sh
sh init.sh
# GET PID and USER from target process
chown USER:USER dex/opt
```

if you have all the files in the right place, the /data/local/tmp dir will look like the following:

```
root@serranoltexx:/data/local/tmp # ls -lR
.:
-rwxrwxrwx root     root           72 2015-08-18 14:10 arm_arthook.log
-rwxrwxrwx root     root        16431 2015-08-18 14:10 arthook.log
-rwxrwxrwx root     root      2530532 2015-08-17 14:23 classes.dex
-rwxrwxrwx root     root           83 2015-07-26 17:53 cleaner.sh
drwxrwxrwx root     root              2015-08-18 13:12 dex
-rwxrwxrwx root     root        21900 2015-08-18 13:54 hijack
-rwxrwxrwx root     root          868 2015-08-18 13:17 init.sh
-rwxrwxrwx root     root        46320 2015-08-18 14:10 libarthookdemo.so
-rwxrwxrwx root     root         1436 2015-08-18 13:19 runhijack.sh

./dex:
drwxrwxrwx USER     USER              2015-08-18 13:20 opt
-rwxrwxrwx root     root      2530532 2015-08-18 14:10 target.dex
```

now running the following script: 

```
sh runhijack.sh -h
```

the hijack tool is called and the shared library is injected into the target process.

All examples are distributed with full source code.


### vtable hooking for fun and profit

* [Intro](https://steelcode.github.io/2015/06/21/android-art-internals---1/)
* [ART - internals](http://steelcode.github.io/2015/06/21/android-art-internals---classes-and-methods---2/)
* [ART - vtable hooking](https://steelcode.github.io/android/2015/06/21/art-hooking-vtable-for-fun-and-profit/)


 