1. If Eclipse is currently running, exit Eclipse. 

2. Edit the file **APAC_HOME/src/eclipse/build.properties** and set correct values for **target.eclipse.platform** property at the top of the file. The value of this property should be the root of your eclipse installation -- the parent folder of the eclipse **plugins** folder.
  ```
  target.eclipse.platform=<root directory of your eclipse installation>
  ```

3. Build and install the Droidsafe plugin using the shell commands:
  ```
  cd $DROIDSAFE_SRC_HOME
  ant plugin-deploy
  ```

  If ant succeeds, you should have a new eclipse plugin installed in the **plugins** directory of your eclipse installation.

***

Previous section: [Installing the Droidsafe Analyzer](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Installing-the-Droidsafe-static-Analyzer)

Next section: [Using Droidsafe to Analyze an Android Application](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Using-Droidsafe-to-Analyze-an-Android-Application)
