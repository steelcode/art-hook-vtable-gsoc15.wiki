## How to use the library

*please first define your _patch methods_, refer to [[java patch code]] page*

An example of how to use the library is included  in  "examples/arthook_demo/jni/"

Users can change the *.c* file adding new hooks. As said before ARTDroid is composed by two components (native and Java). Hooks must be registered in the native component and implemented as Java code (the _patch method_).

+ change the *MYHOOKCLASS* value from "arthook_demo.h" with the name of your Class which contains the _patch methods_

```
#define MYHOOKCLASS "org/sid/arthookbridge/HookCls"
```

+ Open *arthook_demo.c* to add the methods you want to hook into the "methodsToHook" array. 

Suppose the following (note the JNI type signatures is used) :

- MYMETHOD : the target method name (i.e: "GetDeviceid" ) 
- MYSIGNATURE : the method's signature (i.e: "()Ljava/lang/String;"" )
- MYPCKNAME : MYCLASS' packagename (i.e:  "android/telephony/TelephonyManager" )
- MYPATCHMETHOD : patch method name = MYMETHOD
- MYPATCHSIGNATURE : patch method's signature with the Object type as extra argument (i.e: "(**Ljava/lang/Object;**)Ljava/lang/String;" )

add the following element to the "methodsToHook" array to define this hook in the native component

```
static WrapMethodsToHook methodsToHook[] = {
    {MYPCKNAME, MYMETHOD, MYSIGNATURE,
        MYHOOKCLASS, MYPATCHMETHOD, MYPATCHSIGNATURE }
}
```


For instance, if you have defined your _patch method_ inside the Java class "MyhookClass" defined in the package "org.example", and you want to hook the "getDeviceId" API's method,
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


ALL DONE!! happy hooking!