## Installing the Droidsafe Eclipse Plugin

* If Eclipse is currently running, exit Eclipse. Please note that the Droidsafe Eclipse Plugin should work with Eclipse 4.2 (Juno), 4.3 (Kepler), or 4.4 (Luna). It hasn't been tested in any other versions. 
* Edit file **APAC_HOME/src/eclipse/build.properties** and set correct values for **target.eclipse.platform** property at the top of the file. The value of this property should be the root of your eclipse installation -- the parent folder of the eclipse **plugins** folder.
  target.eclipse.platform=/home/my-eclipse-location/eclipse43/eclipse
* Build and install the Droidsafe plugin using command:
  cd $DROIDSAFE_SRC_HOME; ant plugin-deploy
* If ant succeeds, you should have a new eclipse plugin installed in the **plugins** directory of your eclipse installation.
