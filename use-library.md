## How to use the library

*please first create your _patch methods_, refer to [[java patch code]] page*

An example of how to use the library is included  in  "examples/arthook_demo/jni/"

Users can change the *.c* file adding new hooks. As said before ARTDroid is composed by two components (native and Java). Hooks must be defined in the native component and implemented as Java code (the _patch method_).

The following are the steps to follow to add new hooks:

+ change the *MYHOOKCLASS* value from "arthook_demo.h" with the name of your Class which contains the _patch methods_

```
#define MYHOOKCLASS "org/sid/arthookbridge/HookCls"
```

+ "methodsToHook" array declared into "arthook_demo.c", contains the methods to hook.

Suppose the following (note the JNI type signatures is used) :

- MYMETHOD : the target method name (i.e: "GetDeviceid" ) 
- MYSIGNATURE : the method's signature (i.e: "()Ljava/lang/String;"" )
- MYPCKNAME : MYCLASS' packagename (i.e:  "android/telephony/TelephonyManager" )
- MYPATCHMETHOD : patch method name = MYMETHOD
- MYPATCHSIGNATURE : patch method's signature with the Object type as extra argument (i.e: "(**Ljava/lang/Object;**)Ljava/lang/String;" )

adding the following element to the "methodsToHook" array we register a new hook into the native component

```
static WrapMethodsToHook methodsToHook[] = {
    {MYPCKNAME, MYMETHOD, MYSIGNATURE,
        MYHOOKCLASS, MYPATCHMETHOD, MYPATCHSIGNATURE }
}
```

For instance, if you have defined your _patch method_ inside the "MyhookClass" Java class, defined into the "org.example" package and you want to hook the "getDeviceId" API's method,
your configuration will be like the following:


```
#define MYHOOKCLASS "org/example/MyhookClass"
```

```
static WrapMethodsToHook methodsToHook[] = {
    {"android/telephony/TelephonyManager","getDeviceId","()Ljava/lang/String;",
        MYHOOKCLASS, "getDeviceId", "(**Ljava/lang/Object;**)Ljava/lang/String;"},
    
    /* another hook */
    {MYPCKNAME, MYMETHOD, MYSIGNATURE,
        MYHOOKCLASS, MYPATCHMETHOD, MYPATCHSIGNATURE },
    
    /* another hook */
    {MYPCKNAME, MYMETHOD, MYSIGNATURE,
    	MYHOOKCLASS, MYPATCHMETHOD, MYPATCHSIGNATURE },
    [...]
}
```

* first item: target class name
* second: target method name
* 3: target method signature
* 5: patch method name (same name of the target method's name)
* 6: patch method signature (remind the extra argument)

Now compile your new "arthook_demo.c" using ndk-build (or the scripts) and load the compiled shared library into the emu/device

ALL DONE!! happy hooking!