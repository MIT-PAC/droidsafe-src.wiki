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

#### 7. Sort the indicator outline

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/menu.png) in the toolbar, then **Sort by** > **score**

    This will sort the nodes at each level in descending order of the ```score``` attribute values.

***

#### 8. Search the indicator outline

1. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/search.png) in the toolbar

    A search dialog will appear on the top of the info indicator outline, allowing you to enter search strings and to navigate among the search results.

    ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/search-dialog.png)

2. Enter a search string ```execute``` in the Search input box and then press ```return```

   The search status will show ```(1 of 6)```, meaning that six occurrences of ```execute``` in the outline are found and the current search position is at the first occurrence.  The current occurrence is highlighted red, and the remaining occurrence is highlighted yellow.

3. Press ```return``` or click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/next.png) to navigate to the next occurrence

4. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/prev.png) to navigate to the previous occurrence

5. Click on ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/close.gif) to exit search.

***

Previous section: [Inspect the Information Flow summary](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Information-Flow-summary)

Next section: [Inspect the Source Code](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Inspect-the-Source-Code)