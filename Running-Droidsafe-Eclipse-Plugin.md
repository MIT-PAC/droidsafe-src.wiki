## Runing the Droidsafe Eclipse Plugin

In this section, we will show how to run the Droidsafe Eclipse Plugin to navigate, inspect, and drill down the analysis results produced by the Droidsafe static analyzer.  Again, we will use the simple app

  ```
  $DROIDSAFE_SRC_HOME/android-apps/examples/PickContacts
  ```
as our walkthrough example.  If you have not yet run the Droidsafe analyzer on this app, please do so by following the instructions in the section [Running the Droidsafe Analyzer on an Android App with Source](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Running-Droidsafe-on-an-Android-Source).

* In Eclipse, open the **Droidsafe** perspective.

  * Click on **Window** > **Open Perspective** > **Other...** > **Droidsafe** 

  The **Droidsafe** perspective is designed for working with Android apps that have been analyzed by the Droidsafe static analyzer.  It consists of a Package Explorer, an editor area, an Java Outline, and the following views for displaying Droidsafe analysis results:

    * Security Spec - displaying the security spec generated for the app 
    * Info Flow Summary - displaying the high level info flows
    * Info Flow Details - displaying the categorized source statements for info flows
    * Values - displaying the resolved program values 
    * Points To Info - displaying the points-to results
    * Indicator - displaying results from various tools that indicate areas of the code that should be examines

* Create a new Android project for the Android app.

  * Click on **File** > **New** > **Project** > **Other** > **Android** > **Android Project from Existing Code**. 
  * Select the Android apps ```$DROIDSAFE_SRC_HOME/android-apps/examples/PickContacts``` and click finish. 
  * The Android project should build in Eclipse without errors. If not, check the Android version of the app. Right click on the app in the project explorer and under the **Android Tools** context menu, try using **Fix Project Properties**.

* Inspect the security spec.

  * Click on the tab **Security Spec Outline** to open the spec outline view. You can move the window around by clicking on the tab and dragging it into another panel. 
  * The Outline view has a drop down menu on the top right corner of the view that allows to sort the view in different ways and to create outlines with different structures. 
  * You can switch between *long* and *short* method signatures in the outline view. 
  * The ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/expandall.png) and ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/collapseall.png) icons on the window expands or collapses the views.
  * Clicking on an outline node representing a method (call), will cause three other views and the editor to be updated accordingly.
    * The **Info Flow Details** view shows detailed info flow analysis results computed for this method. Clicking on an outline node with source information opens the corresponding file location in the editor.
    * The **Values** view shows the value analysis results computed for this method.
    * The **Points To Info** view shows the pointer analysis results computed for this method. Clicking on an outline node with source information opens the corresponding file location in the editor. 
    * The **Editor** reveals and highlights the file location corresponding to this method (call).

![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-spec.png)

* Inspect the high-level info flow summary.

  * Click on the tab **Info Flow Summary** to open the high-level info flow summary view.
  * The top level nodes contain source -> sink pairs for the selected Android app.
  * Expanding a top level node, you will get a list of method calls with the corresponding source -> sink info flow.
  * Clicking on a method call will update the contents of **Info Flow Details** view, ** Values** view, and **Points To Info** view to the corresponding information on the selected method call. The file location for the method call will also be opened in the editor.

![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-infoflow.png)

