## Dependencies

* This project requires an Android emulator or a real-world device running Android 4.4.4 with ART runtime enabled. On real-world device the root privilege is required in order to be able to inject the shared object into the target process. 

* Please on real-world devices enable the *checkjni* property (see this [doc](http://developer.android.com/training/articles/perf-jni.html#extended_checking)). This dependence will be not required with the next release.

* Android NDK is required. Please add the NDK into your *$PATH*.  

* The Android SDK is required too, add it to your *$PATH*.

* adbd on the device/emu must run as root user (run command: "adb root")

* busybox need to be installed on the device/emu (a binary for armv7 is in the "examples" dir)

