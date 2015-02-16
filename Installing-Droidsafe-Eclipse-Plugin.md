## Installing the Droidsafe Eclipse Plugin

* If Eclipse is currently running, exit Eclipse. 

* Edit the file **APAC_HOME/src/eclipse/build.properties** and set correct values for **target.eclipse.platform** property at the top of the file. The value of this property should be the root of your eclipse installation -- the parent folder of the eclipse **plugins** folder.
  ```
  target.eclipse.platform=<root directory of your eclipse installation>
  ```

* Build and install the Droidsafe plugin using commands:
  ```
  cd $DROIDSAFE_SRC_HOME
  ant plugin-deploy
  ```

  If ant succeeds, you should have a new eclipse plugin installed in the **plugins** directory of your eclipse installation.

Next section: [Using Droidsafe](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Using-Droidsafe)
