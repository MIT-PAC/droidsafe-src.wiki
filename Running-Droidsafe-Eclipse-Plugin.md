## Runing the Droidsafe Eclipse Plugin

In this section, we will show how to run the Droidsafe Eclipse Plugin to navigate, inspect, and drill down the analysis results produced by the Droidsafe static analyzer.  Again, we will use the simple app

  ```
  $DROIDSAFE_SRC_HOME/android-apps/examples/PickContacts
  ```
as our walkthrough example.  If you have not yet run the Droidsafe analyzer on this app, please do so by following the instructions in the section [Running the Droidsafe Analyzer on an Android App with Source](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Running-Droidsafe-on-an-Android-Source).

#### 1. Open the Droidsafe Perspective

In Eclipse, open the **Droidsafe** perspective:

* Click on **Window** > **Open Perspective** > **Other...** > **Droidsafe** 

  The **Droidsafe** perspective is designed for working with Android apps that have been analyzed by the Droidsafe static analyzer.  It consists of a Package Explorer, an editor area, an Java Outline, and the following views for displaying Droidsafe analysis results:

  * Security Spec - displaying the security spec generated for the app 
  * Info Flow Summary - displaying the high level info flows
  * Info Flow Details - displaying the categorized source statements for info flows
  * Values - displaying the resolved program values 
  * Points To Info - displaying the points-to results
  * Indicator - displaying results from various tools that indicate areas of the code that should be examines

#### 2. Create a new Android project for the Android app.

  * Click on **File** > **New** > **Project** > **Other** > **Android** > **Android Project from Existing Code**. 
  * Browse and select the Android apps ```$DROIDSAFE_SRC_HOME/android-apps/examples/PickContacts``` and click finish. 
  * The Android project should build in Eclipse without errors. If not, check the Android version of the app. Right click on the app in the project explorer and under the **Android Tools** context menu, try using **Fix Project Properties**.

#### 3. Inspect the security specification.

* Click on the tab **Security Spec Outline** in the left window pane to open the security spec outline view. You can move the window around by clicking on the tab and dragging it into another panel.

![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-spec.png)
**[Figure 1]**

  In **[Figure 1]**, the left window pane displays the security specification for the app PickContacts. 

* Nodes in the security spec outline - entry points and API Calls

  The security specifications is organized by security relevant Android events (**entry points**) that could fire during the execution of the application. By default, the display places the **entry points** at the top level. For example, a top level node

  ```
  PickContact onActivityResult (int, int, Intent)
  ```
  represents an **entry point** that is an event handler method.

  For each **entry point** in the security spec, there is a set of security relevant Android **API calls** that can be made from code reachable from the event handler. These **API calls** are displayed at the second level under the corresponding **entry point**. For example, a second level node under the top level node above

  ```
  AbstractHttpClient execute (HttpUriRequest)
  ```
  represents an API method call reachable from the entry point ```PickContact onActivityResult(int, int, Intent)```.

* The information flow indicator

  When the image associated with a node is ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/red-android-with-info.png), it indicates that there is potentially tainted information flowing through this node.  

* Selecting a node from the Security Spec outline

  Clicking on an outline node representing an entry point or an API call, will cause the other Droidsafe views and the editor to be updated accordingly.
  * The **Info Flow Details** view shows detailed info flow analysis results computed for this method. 
  * The **Values** view shows the value analysis results computed for this method.
  * The **Points To Info** view shows the pointer analysis results computed for this method.
  * The **Editor** reveals and highlights the file location corresponding to this entry point or API call.

  **[Figure 1]** shows the updated contents in the other Droidsafe views and in the editor when an API call
  ```
  AbstractHttpClient execute (HttpUriRequest)
  ```
  in the security spec is selected.

* Multiple occurrences of an entry point or API call denotes the node with different contexts

  Droidsafe performs various context-sensitive analyses. When the analysis results (e.g. resolved values) differ in different contexts, there will be multiple entries to denote the node in different contexts.  For example, there are four nodes on the top level for the entry point
  ```
  PickContact$ResultDisplayer onClick (View)
  ```
  Clicking on each of these nodes and examining the contents in the Values view, we can see that they represents ```onClick``` events on four different buttons: ```Pick an Address```, ```Pick a Phone```, ```Pick a Persion```, and ```Pick a Contact```.

* Using the tool bar

  * ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/expandall.png) - expand the outline to show all the levels

  * ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/collapseall.png) - to collapse the outline to show only the top level

  * ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/search.png) - to search the outline for occurrences of an input string

  * ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) - a drop down menu including the following items:

    * Sort - to sort the outline in different ways
    * Method Label - to switch between *long* and *short* method signatures in the outline view
    * Top Level Node - to re-organize the outline in different structures by changing the top level nodes to a different type

#### 4. Inspect the high-level info flow summary.

* Click on the tab **Info Flow Summary** to open the high-level info flow summary view.
* The top level nodes contain source -> sink pairs for the selected Android app.
* Expanding a top level node, you will get a list of method calls with the corresponding source -> sink info flow.
* Clicking on a method call will update the contents of **Info Flow Details** view, ** Values** view, and **Points To Info** view to the corresponding information on the selected method call. The file location for the method call will also be opened in the editor.

![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-infoflow.png)
