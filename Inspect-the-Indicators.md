##### Contents

1. [Open the indicator view](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#1-open-the-indicator-view)
2. [Switch the indicator view](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#2-switch-the-indicator-view)
3. [Expand or collapse the indicator outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#3-expand-or-collapse-the-indicator-outline)
4. [Nodes in the indicator outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#4-nodes-in-the-indicator-outline)
5. [Select a method node from the indicator outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#5-select-a-method-node-from-the-indicator-outline)
6. [Change the node labels in the indicator outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#6-change-the-node-labels-in-the-indicator-outline)
7. [Change the node visibility using type visibility control](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#7-change-the-node-visibility-using-type-visibility-control)
8. [Change the node visibility using filters](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#8-change-the-node-visibility-using-filters)
9. [Sort the indicator outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#9-sort-the-indicator-outline)
10. [Search the indicator outline](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Indicators#10-search-the-indicator-outline)

***

#### 1. Open the indicator view

The Droidsafe analyzer includes a set of indicator tools that analyze various areas of the code that should be examined. Each indicator tool generates a JSON file that represents the analysis result and stores the file in the Droidsafe output directory. These JSON files are:

* catch_blocks.json - descriptions of what occurs in each catch block in the application code
* icc_entry_points.json - entry points for intercomponent communication
* iccmap.json - resolved interprocess communication map from sources to destinations
* ipc_calls_unresolved.json - unresolved interprocess communication calls
* ipc_entry_points.json - entry points for interprocess commnunication
* sensitive_sources.json - sensitive information sources
* user_call_graph.json - a forest with a call tree rooted at each user entry point.

All the indicators share the same tab (to the right of the **Info Flow Summary** tab) in the left window pane. When an Android project is loaded, the first indicator file found in the Droidsafe output directory will be loaded and displayed in the Indicator view. For our example, this indicator file is ```catch_blocks.json```.  The user can switch to other indicators when desired.

To open the current indicator view for the example, 

1. Click on the tab **Catch Blocks** in the left window pane to open the catch blocks indicator view

***

#### 2. Switch the indicator view

To switch to the "Call Graphs from Entry Points" indicator view,

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Switch Indicator** > **user_call_graph.json**

![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-indicator.png)
[**Figure 4**](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-indicator.png)

In [**Figure 4**](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-indicator.png), the left window pane displays the **Call Graphs from Entry Points** indicator outline for the app ```PickContacts```. 

***

#### 3. Expand or collapse the indicator outline

Click on the following icons in the toolbar to expand or collapse the indicator outline:

* ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/expandall.png) - expanding the outline to show all the levels

* ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/collapseall.png) - collapsing the outline to show only the top level

***

#### 4. Nodes in the indicator outline

All the indicator tools use JSON format to encode analysis results. Consequently, each node in the indicator outline is a JSON object that represents some analysis data.  In the **Call Graphs from Entry Points** indicator outline, the top level nodes are JSON objects that represent the entry points of the given Android app. The nodes in the subsequent levels represent method calls reachable from the corresponding parent method. The label of a method node is usually the method signature. When hovering over a node in the indicator outline, you will see a listing of the attribute values for the JSON object.  For example, hovering over the following node representing a method call

  ```
  AbstractHttpClient: HttpResponse execute(HttpUriRequest)
  ```
the following text will appear:

  ```
  { "type" : "syscall",
    "link" : "as_call",
    "signature" : "<org.apache.http.impl.client.AbstractHttpClient: org.apache.http.HttpResponse execute(org.apache.http.client.methods.HttpUriRequest)>",
    "syscalls" : 1,
    "calls" : 1,
    "score" : 6 }
  ```

***

#### 5. Select a method node from the indicator outline

Clicking on an outline node representing a method or method call will cause the other Droidsafe views and the editor to be updated accordingly.

* **Info Flow Details** view - shows detailed info flow analysis results computed for this method or method call. 
* **Values** view - shows the value analysis results computed for this method or method call.
* **Points To Info** view - shows the points-to analysis results computed for this method or method call.
* **Editor** - reveals and highlights the file location corresponding to this method or method call.

  [**Figure 4**](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/PickContacts-indicator.png)
 shows the updated contents in the other Droidsafe views and in the editor when a node representing the method call
  ```
  AbstractHttpClient: HttpResponse execute(HttpUriRequest)
  ```
  in the **Call Graphs from Entry Points** indicator outline is selected.

***

#### 6. Change the node labels in the indicator outline

The node labels in the indicator outline can be changed to use the *long* version of the method signatures and to show values of some selected attributes.

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Label** > **Use Long Label**

    This will change the method node labels in the indicator outline to the *long* version of the method signatures.

2. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Label** > **Show score**

    This will add the value of the ```score``` attribute, e.g. ```(score=6)```,
 to each node label.

***

#### 7. Change the node visibility using type visibility control

The node visibility in the indicator outline can be changed via the node type visibility control:

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Label** > **Visibility**

   The visibility menu contains two types : ```call-chain``` and ```syscall```, and both types are checked.

   ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/visibility.png)

   It means that the nodes of both types ```call-chain``` and ```syscall``` are currently visible.

2. Click on ***call-chain*** in the visibility menu

   This will uncheck the ```call-chain``` item, and remove all nodes of type ```call-chain``` from the indicator display.

3. Click on ***call-chain*** in the visibility menu again

   This will check the ```call-chain``` item, and make all nodes of type ```call-chain``` visible again.

***

#### 8. Change the node visibility using filters

**Filters** provide finer control on which nodes in the indicator outline should be displayed. 

Each **filter** has the following components:

* (optional) **name** - the name of the filter.

* **command** - controls how to use the predicate value to filter the indicator outline

  * **exclude** - exclude a node and its descendants if it satisfies the predicate

  * **include** - include a node if its parent is already included and it satisfies the predicate

  * **show** - include the node if it satisfies the predicate or if one of its descendant satisfies the predicate

* **predicate** - a restricted form of a boolean expression on attribute values of a JSON object 

  Each predicate is a conjunction or a disjunction of a set of boolean clauses.

  ```
  <boolean clause> and <boolean clause> and ...
  <boolean clause> or <boolean clause> or ...
  ```

  Each boolean clause is of form
  
  ```<attribute> <comparison operator> <value>```

  For example:

  ```
  exclude (type = syscall and signature = <java.lang.Object: void finalize()>)
  include (score >= 5)
  show (type = syscall)
  ```

1. **Create filters from the indicator outline's context menu**

  We will show how to create the three filters above from the context menu of selected indicator outline nodes.

  * **Create a filter**
    ```
    exclude (type = syscall and signature = <java.lang.Object: void finalize()>)
    ```

    1. Right click on a node with label ```Object: void finalize()``` to bring up a context menu

       Click on **Create Filter**

    2. Click on the *attribute name* box (containing **calls**) in the second boolean clause.

       This will bring up a menu of attribute names for the selected JSON object.

       ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/new-filter-1.png)

       Select **signature** from the attribute menu.

       The *value* box in the boolean clause will contain ```<java.lang.Object: void finalize()>```
       which is the signature value for the selected JSON object
 
       ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/new-filter-2.png)

    3. Click on **Finish**

       All the nodes satisfying the predicate, including the selected node, will be excluded from the indicator display.

  * **Create a filter**
    ```
    include (score >= 5)
    ```

    1. Right click on any node in the indicator to bring up a context menu

       Click on **Create Filter**

    2. Click on the second radio button ```include (if true for node and all parents)``` of the first radio button group to choose the *include* command

    3. Click on the *remove* button ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/remove-button.png) 
       at the end of the first boolean clause.

       This will remove the clause ```type = ...```

    4. Click on the *attribute name* box (containing **calls**) in the remaining boolean clause.

       Select **score** from the attribute menu.

    5. Click on the *comparison operator* box (containing **=**)

       This will bring up a menu of comparison operators.

       Select **>=** from the comparison menu.
 
    6. Click on the *value* box and change the value to 5.

    7. Click on **Finish**

       Only the nodes satisfying the predicate ```(score >= 5)``` will be included in the indicator display.  All others will be filtered out.

  * **Create a filter**
    ```
    show (type = syscall)
    ```
 
    1. Right click on a node of type **syscall** in the indicator to bring up a context menu

       Click on **Create Filter**

    2. Click on the third radio button **include (if true for any children)** of the first radio button group to choose the *show* command

    3. Click on the *remove* button ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/remove-button.png) 
       at the end of the second boolean clause.

       This will remove the clause ```calls = ...```

    4. Click on **Finish**

       All the nodes satisfying the predicate ```(type = syscall)``` and their ancestor nodes will be included in the indicator display.  
       All others will be filtered out.


2. **View or Edit filters from the indicator outline's top-level menu**

   After some filters have been created, we can view the current list of filters and edit, enable, disable, or delete any selected 
   filter on the list.

   * **View the filters**

     1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Filters...**

        This will display the current list of filters as shown below:

        ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/filters.png)

   * **Edit a filter**

     1. Click on the second filter
        ```
        include (score >= 5)
        ```
        on the list to select it. Then click on the **Edit** button.  

        A new window will pop up, allowing you to edit the filter.

        ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/edit-filter.png)

     2. Change the content of the *value* box from 5 to 6.

     3. Click on the *add* button ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/add-button.png) 
        at the end of the single boolean clause.

        This will add a new empty boolean clause to be entered.

     4. Click on the *attribute name* box  in the new boolean clause.

        Select **type** from the attribute menu.
 
     5. Click on the *value* box and enter **syscall**

     6. Click on **Finish**

        The filter spec for the edited filter will be changed to
        ```
        include (score >= 6) and (type = syscall)
        ```

   * **Disable a filter**

     1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/checked.gif) , the 
        the *Enabled* checkbox, for the first filter
        ```
        exclude (type = syscall and signature=<java.lang.Object: void finalize()>)
        ```
        to uncheck it.
 
        This will disable the first filter.


   * **Delete a filter**

     1. Click on the third filter
        ```
        show (type = syscall)
        ```
        on the list to select it. Then click on the **Delete** button.  

        This will remove the third filter from the list of filters.

     2. Click on **Finish** to complete the changes and exit.

        The indicator outline will be updated after the new filters have been applied to the the nodes.

***

#### 9. Sort the indicator outline

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Sort by** > **score**

    This will sort the nodes at each level in descending order of the ```score``` attribute values.

***

#### 10. Search the indicator outline

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/search.png) in the toolbar

    A search dialog will appear on the top of the info indicator outline, allowing you to enter search strings and to navigate among the search results.

    ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/search-dialog.png)

2. Enter a search string ```execute``` in the Search input box and then press ```return```

   When the search status shows ```(1 of 6)```, it means that six occurrences of ```execute``` in the outline are found and the current search position is at the first occurrence.  The current occurrence is highlighted red, and the remaining occurrence is highlighted yellow.

3. Press ```return``` or click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/next.png) to navigate to the next occurrence

4. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/prev.png) to navigate to the previous occurrence

5. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/close.gif) to exit search.

***

Previous section: [Inspect the Information Flow summary](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Information-Flow-summary)

Next section: [Inspect the Source Code](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Source-Code)