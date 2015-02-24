##### Contents

1. [Open the security spec outline view](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#1-open-the-security-spec-outline-view)
2. [Expand or collapse the security spec outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#2-expand-or-collapse-the-security-spec-outline)
3. [Nodes in the security spec outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#3-nodes-in-the-security-spec-outline)
4. [The information flow indicator in the security spec outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#4-the-information-flow-indicator-in-the-security-spec-outline)
5. [Select a node from the security spec outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#5-select-a-node-from-the-security-spec-outline)
6. [Multiple occurrences of an entry point or a API method call](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#6-multiple-occurrences-of-an-entry-point-or-a-api-method-call)
7. [Change the node labels in the security spec outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#7-change-the-node-labels-in-the-security-spec-outline)
8. [Sort the security spec outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#8-sort-the-security-spec-outline)
9. [Change the type of nodes to display at the top level of the security spec outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#9-change-the-type-of-nodes-to-display-at-the-top-level-of-the-security-spec-outline)
10. [Search the security spec outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Security-Specification#10-search-the-security-spec-outline)


***

#### 1. Open the security spec outline view

1. Click on the tab **Security Spec Outline** in the left window pane to open the security spec outline view. 

    You can move the window around by clicking on the tab and dragging it into another panel.

  ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-spec.png)
  [**Figure 2**](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-infoflow.png)

  In [**Figure 2**](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-infoflow.png), the left window pane displays the security specification for the app PickContacts. 


***

#### 2. Expand or collapse the security spec outline

1. Click on the following icons in the toolbar to expand or collapse the security spec outline:

* ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/expandall.png) - expanding the outline to show all the levels

* ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/collapseall.png) - collapsing the outline to show only the top level


***

#### 3. Nodes in the security spec outline

* **Entry points**

  The security specifications is organized by security relevant Android events (**entry points**) that could fire during the execution of the application. By default, the display places the **entry points** at the top level. For example, a top level node

      ```
      PickContact onActivityResult (int, int, Intent)
      ```
  represents an **entry point** that is an event handler method.

* **API method calls**

  For each **entry point** in the security spec, there is a set of security relevant Android **API method calls** that can be made from code reachable from the entry point. These **API method calls** are displayed at the second level under the corresponding **entry point**. For example, a second level node under the top level node above

      ```
      AbstractHttpClient execute (HttpUriRequest)
      ```
  represents an API method call reachable from the entry point ```PickContact onActivityResult(int, int, Intent)```.


***

#### 4. The information flow indicator in the security spec outline

  When the image associated with a node is ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/red-android-with-info.png), it indicates that there is potentially tainted information flowing through this node.  For example, the following entry point and a corresponding API method call both have information flowing through them.

* ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/red-android-with-info.png) PickContact onActivityResult (int, int, Intent)

  * ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/red-android-with-info.png) AbstractHttpClient execute (HttpUriRequest)


***

#### 5. Select a node from the security spec outline

  Clicking on an outline node representing an entry point or an API method call will cause the other Droidsafe views and the editor to be updated accordingly.
* **Info Flow Details** view - shows detailed info flow analysis results computed for this entry point or API method call. 
* **Values** view - shows the value analysis results computed for this entry point or API method call.
* **Points To Info** view - shows the points-to analysis results computed for this entry point or API method call.
* **Editor** - reveals and highlights the file location corresponding to this entry point or API method call.

  [**Figure 2**](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-infoflow.png) shows the updated contents in the other Droidsafe views and in the editor when an API method call
  ```
  AbstractHttpClient execute (HttpUriRequest)
  ```
  in the security spec is selected.


***

#### 6. Multiple occurrences of an entry point or a API method call

  Droidsafe performs various context-sensitive analyses. When the analysis results (e.g. resolved values) differ in different contexts, there will be multiple entries to denote the node in different contexts.  For example, there are four nodes on the top level for the entry point
  ```
  PickContact$ResultDisplayer onClick (View)
  ```
  Clicking on each of these nodes and examining the contents in the Values view, we can see that they represents ```onClick``` events from four different buttons: ```Pick an Address```, ```Pick a Phone```, ```Pick a Person```, and ```Pick a Contact```.


***

#### 7. Change the node labels in the security spec outline

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Method Label** > **Long Label**

  This will change the node labels in the security spec outline to the *long* version of the method signatures.


***

#### 8. Sort the security spec outline

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Sort** > **Sort by Class Name**

  This will sort the nodes at each level according to the class names of the corresponding entry points or API method calls.


***

#### 9. Change the type of nodes to display at the top level of the security spec outline

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Top Level Node** > **API Methods (Output)**

    This will re-organize the outline so that the API method calls (output events) will be placed at the top level and the entry points (input events) will be placed at the second level.


***

#### 10. Search the security spec outline

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/search.png) in the toolbar

  A search dialog will appear on the top of the security spec outline, allowing you to enter search strings and to navigate among the search results.

    ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/search-dialog.png)

2. Enter a search string ```onclick``` in the Search input box and then press ```return```

  A case-insensitive search will be performed on the security spec outline. 

  When the search status shows ```(1 of 8)```, it means that eight occurrences of ```onclick``` in the outline are found and the current search position is at the first occurrence. The current occurrence is highlighted red, and the remaining occurrences are highlighted yellow.

3. Press ```return``` or click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/next.png) to navigate to the next occurrence

4. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/prev.png) to navigate to the previous occurrence

5. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/close.gif) to exit search.

***

Previous section: [Create or Select an Android Project](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Create-or-Select-an-Android-Project)

Next section: [Inspect the Info Flow summary](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Information-Flow-Summary)