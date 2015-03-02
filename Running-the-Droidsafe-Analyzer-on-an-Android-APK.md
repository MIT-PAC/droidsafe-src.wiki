There is a simple Android App with only an APK in the Droidsafe repository:
  ```
  $DROIDSAFE_SRC_HOME/android-apps/examples/PickContacts_apk
  ```
We will use this app as an example to walk through the steps of the running the Droidsafe analyzer on an Android APK.

1. **Preparing the Android App with APK**

  * Directory Structure - Only an APK is required. It can be placed anywhere in the app's directory tree. In this example, we have the APK in the app's root directory.

    ```
    PickContacts_apk.apk
    ```

  * Create a makefile by

    * Copying a makefile template from the Droidsafe repository to the root directory of the app

      ```
      cd $DROIDSAFE_SRC_HOME/android-apps/examples/PickContacts_apk
      cp $DROIDSAFE_SRC_HOME/android-apps/Makefile_apk Makefile
      ```
    * Changing the first line of the makefile from
      ```
      NAME := APPNAME
      ```
      to

      ```
      NAME := PickContacts_apk
      ```
      so that ```NAME``` is set to the name of the Android app.

      If the APK is not in the app's root directory, you will also have to change the second line of the makefile
      ```
      APK := $(NAME).apk
      ```
      so that ```APK``` is set to the correct relative path to the Android APK.

2. **Running the Droidsafe static analyzer on the Android APK using make command**

    ```
    make specdump-apk
    ```

   The run takes about 10 minutes to finish.  (For large application, the running time may be two hours or more.)

3. **Droidsafe output files**

   The Droidsafe analyzer places the analysis results in an output directory named ```droidsafe-gen``` directly under the app's root directory.
These analysis results will be presented by the Droidsafe Eclipse plugin to the analyst.  In the next section 
[Running the Droidsafe Eclipse Plugin](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Running-the-Droidsafe-Eclipse-Plugin) 
we will show how to use the Droidsafe Eclipse Plugin to view the Droidsafe analysis result.

   The analyst can also choose to inspect the following output files in a text editor:
   * **\<app_name\>_\<configuration\>_pta-report.txt**: various statistics for the points-to analysis and information flow analysis

   * **template-spec.ssl**: Organized by event handler blocks, for each block, all the reachable sensitive sinks and their information flows.

   * **info-flow-results.txt**: Information flow results in terms of source-to-sink flows.

***

Previous section: [Running the Droidsafe Analyzer on an Android Source](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Running-the-Droidsafe-Analyzer-on-an-Android-Source)

Next section: [Running the Droidsafe Eclipse Plugin](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Running-the-Droidsafe-Eclipse-Plugin)