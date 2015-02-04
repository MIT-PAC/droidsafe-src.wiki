## How to install the Droidsafe Eclipse Plugin

This process uses ant to build and install the plugin. It requires editing a **build.properties** file.
* If you have installed a previous version of the Droidsafe plugin using **HELP > Install new Software > Add **, uninstall that version first:
  * Click on the **About Eclipse** menu item. In Windows and Linux this menu item is under **Help**, in MacOS, it is under the **Eclipse** menu.
  * Click on the **Installation Details** button in the **About Eclipse** dialog. 
  * Look for the Droidsafe plugin. Select it and click on the **Uninstall** button. 
  * The plugin will be removed from your Eclipse installation.
* If Eclipse is currently running, exit Eclipse.
* I assume your are using Eclipse 4.2 (Juno) or 4.3 (Kepler). The plugin should also work on previous versions but I have not tested it in any other versions. 
* Build and install the droidsafe plugin using command:
  cd $APAC_HOME; ant clean compile plugin-deploy
* The first time you run this command you will get an error message telling you need to configure an ant property related to paths to eclipse installation.
* Edit file **APAC_HOME/src/eclipse/build.properties** and set correct values for **target.eclipse.platform** property at the top of the file. The value of this property should be the root of your eclipse installation -- the parent folder of the eclipse **plugins** folder.
  target.eclipse.platform=/home/my-eclipse-location/eclipse43/eclipse
* Run **ant plugin-deploy** again. 
* If ant succeeds, you should have a new eclipse plugin installed in the **plugins** directory of your eclipse installation.
* Start your eclipse.
