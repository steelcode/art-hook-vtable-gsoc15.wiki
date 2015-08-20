## How to use the library

*actually adding the _patch_code require your interaction*

Creating new _patch code_ is really a step "up-to-you". 
You have to write your code in Java, you can use Android API's methods as "normal", create a DEX file and push it to "/data/local/tmp/dex" directory.

Open *arthook_demo.h* in "examples/arthook_demo/jni" and change the *MYHOOKCLASS* value with your.
Open *arthook_demo.c* and add the methods you want to hook following the structure below: 

```
{"android/telephony/TelephonyManager","getDeviceId","()Ljava/lang/String;",
        MYHOOKCLASS, "getDeviceId", "(Ljava/lang/Object;)Ljava/lang/String;", NULL},
```

* first item: target class name
* second: target method name
* 3: target method signature
* 5: patch method name
* 6: patch method signature (remind the extra argument)

ALL DONE!! happy hooking!