**this is a beta version released for the gsoc mid-term evaluation**

This project requires an Android emulator or a real-world device running Android 4.4.4 with ART runtime enabled. On the real-world device the root privilege is required in order to be able to inject the shared object into the target process virtual memory. 

### Please on real-world devices enable the *checkjni* property (see this [doc](http://developer.android.com/training/articles/perf-jni.html#extended_checking))

This repository includes the *hijack* source code taken from the [ADBI](https://github.com/crmulliner/adbi) project by Collin Mulliner.

Android NDK is required to compile the native code into a shared library. Please add the NDK into your *$PATH*.  
The Android SDK is required too, add it to your *$PATH*.

ADBI and this toolkit must have the same root directory, otherwise you will see strange compilation error. (ADBI static library is accessed using a relative path)