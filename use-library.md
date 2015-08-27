## How to use the library

An example of how to use the library included in ARTDroid in  "examples/arthook_demo/jni/"

Users can change this file to create new hooks, as said before ARTDroid is composed by two components (native and Java). Hooks must be registered inside the native component and implemented as Java code (the _patch method_).

1.  change the *MYHOOKCLASS* value from "arthook_demo.h" with the name of your Class which contains the _patc'h methods_

```
#define MYHOOKCLASS "org/sid/arthookbridge/HookCls"
```

2.  Open *arthook_demo.c* and add the methods you want to hook into the "methodsToHook" array, following the structure below: 

```
static WrapMethodsToHook methodsToHook[] = {
    {"android/telephony/TelephonyManager","getDeviceId","()Ljava/lang/String;",
        MYHOOKCLASS, "getDeviceId", "(Ljava/lang/Object;)Ljava/lang/String;"}
}
```

* first item: target class name
* second: target method name
* 3: target method signature
* 5: patch method name (same name of the target method's name)
* 6: patch method signature (remind the extra argument)


For instance, if you have defined your _path methods_ inside the Java class "MyhookClass" inside the package "org.example", your configuration will be like the following:

```
#define MYHOOKCLASS "org/example/MyhookClass"
```
Suppose the following:

- MYMETHOD : the target method name (i.e: GetDeviceid) 
- MYSIGNATURE : the method's signature (i.e: ()Ljava/lang/String; )
- MYPCKNAME : MYCLASS' packagename (i.e:  android/telephony/TelephonyManager )
- MYPATCHMETHOD : patch method name = MYMETHOD
- MYPATCHSIGNATURE : patch method's signature with the Object extra argument (i.e: (*Ljava/lang/Object;*)Ljava/lang/String; )

to add this hook definition into the native component you have to add the following element to the "methodsToHook" array:

```
static WrapMethodsToHook methodsToHook[] = {
    {MYPCKNAME, MYMETHOD, MYSIGNATURE,
        MYHOOKCLASS, MYPATCHMETHOD, MYPATCHSIGNATURE }
}
```
please, note the JNI type signatures is used 
