## Installing Droidsafe

To install Droidsafe you need git and ant.

1. Clone the Droidsafe repository from GitHub to a local directory.

2. Set the environment variables
  * `ANDROID_SDK_HOME` - the root of the android sdk
    * DroidSafe currently requires Android API 19
  * `DROIDSAFE_SRC_HOME` - the root directory of the local Droidsafe repository.

3. Build Droidsafe by execute the following ant command from the Droidsafe installation directory.
```
  ant compile
```