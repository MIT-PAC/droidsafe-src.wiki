## Running the Droidsafe Analyzer on an Android App with Source

There is a simple Android App with source in the Droidsafe repository:
  ```
  $DROIDSAFE_SRC_HOME/android-apps/examples/PickContacts
  ```
We will use this app as an example to walk through the steps of the running the Droidsafe analyzer on an app with source.

* Preparing the Android App with Source

  * Directory Structure - The root directory of the app should contain at least the following:

    * AndroidManifest.xml
    * res directory - contains the resources for the app
    * src directory - contains the source code for the app

  * Create a makefile by

    * Copying a makefile template from the Droidsafe repository to the root directory of the app

      ```
      cd $DROIDSAFE_SRC_HOME/android-apps/examples/PickContacts
      cp $DROIDSAFE_SRC_HOME/android-apps/Makefile_source Makefile
      ```
    * Changing the first line of the makefile from
      ```
      NAME := APPNAME
      ```
      to

      ```
      NAME := PickContacts
      ```
      so that ```NAME``` is set to the name of the Android app.

* Running the Droidsafe static analyzer on the Android App with Source using a make command:

    ```
    make specdump
    ```

  The Droidsafe analyzer places the analysis results in an output directory named ```droidsafe-gen``` directly under the app's root directory.  These analysis results will be presented by the Droidsafe Eclipse plugin to the human analyst.  In the section [Running the Droidsafe Eclipse Plugin](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Running-Droidsafe-Eclipse-Plugin) we will show how to use the Droidsafe Eclipse Plugin to view the Droidsafe analysis result.

Next section: [Running the Droidsafe Analyzer on an Android App with APK](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Running-Droidsafe-on-an-Android-APK)