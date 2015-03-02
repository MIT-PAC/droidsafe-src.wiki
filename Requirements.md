* Platforms - Droidsafe can be run on

  * Mac OS X, or

  * Linux

* Memory

  * minimum memory requirement for Droidsafe is 16 GB

  * 64 GB might be required for analyzing large applications

* Software Dependencies
  * Git

  * Ant

  * Python 2.6+

  * Java 1.7

  * Android SDK 19

  * Eclipse 4.3+ with the Android ADT Plugin installed. See [Installing the ADT Plugin](http://developer.android.com/sdk/installing/installing-adt.html) for instructions on installing the ADT plugin.
    
    We recommend that you change the memory requirements in the Eclipse initialization file which is
    * ```<Eclipse installation directory>/Eclipse app/Contents/MacOS/eclipse.ini``` on Mac
    * ```<Eclipse installation directory>/eclipse.ini``` on Linux
    
    to the following:
    ```
    -Xms1g
    -Xmx16g
    ```

* Required Environment Variables
  * `ANDROID_SDK_HOME` - set to the root of the android sdk
    * DroidSafe currently requires Android API 19

  * `DROIDSAFE_SRC_HOME` - This environment variable should be set after you have cloned the Droidsafe repository. It should be set to the root directory of the local Droidsafe repository. See [Installing the Droidsafe Analyzer](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Installing-Droidsafe) for further details.

***

Previous section: [Overview](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Home)

Next section: [Installing Droidsafe](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Installing-Droidsafe)