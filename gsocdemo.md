## Gsoc mid-term evaluation - DEMO time

**this is a beta version released for the gsoc mid-term evaluation**

*please, first read [[getting started]] page!*

To follow this demo you can find an example DEX file at "examples/target.dex" which containts the above Java code.  
The source code is available at this [repo](https://github.com/steelcode/art-hook-bridge-gsoc15).  
All the logs are tagged with "ARTvtablehook" string.

## How to use
in order to use this tool, you need to through the following steps:

1. compile the code running the script *build.sh* (use *clean.sh* to clean)
2. push the files to the device/emulator using the script *pusher.sh*
3. connect to the device using ADB, and run the *init.sh* script to prepare the environment:
    3. `cd /data/local/tmp`
    3. `chmod 777 init.sh`
    3. `sh init.sh`
4. use ps to identify the target process PID
5. run *hijack* binary to inject the shared library into the target process memory. it will start the hooking engine.

you can see the toolkit log using *adb* and filtering with *ARTvtablehook* and *gsocTestingApp*
