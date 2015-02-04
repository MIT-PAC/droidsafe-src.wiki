## How to run the Droidsafe Eclipse Plugin
* In Eclipse, open the Droidsafe perspective.
  * Click on Window > Open Perspective > Other... > Droidsafe 
* Create a new Android project.
  * Click on File > New > Project > Other > Android > Android Project from Existing Code. 
  * Select one of the Android apps in the android-apps/engagements/**/apps folder and click finish. 
  * The Android project should build in Eclipse without errors. If not, check the Android version of the app. Right click on the app in the project explorer and under the '''Android Tools''' context menu, try using '''Fix Project Properties'''.
* Generate a security spec for the Android app.
  * Right click on the Android project, and under the Droidsafe menu you should see a Generate Security Spec command. 
  * Run the command. See the progress either on the status bar on the bottom right corner or on the dialog window that opens asking if you want to run the process on the background. 
  * Once the process finishes, the generated security spec will be displayed in the view tabbed '''Security Spec Outline''' and the high-level info flow summary will be displayed in the view tabbed '''Info Flow Summary'''.
* Inspect the security spec.
  * Click on the tab '''Security Spec Outline''' to open the spec outline view. You can move the window around by clicking on the tab and dragging it into another panel. 
  * The Outline view has a drop down menu on the top right corner of the view that allows to sort the view in different ways and to create outlines with different structures. 
  * You can switch between *long* and *short* method signatures in the outline view. 
  * The "+" and "-" icons on the window expands or collapses the views.
  * Clicking on an outline node representing a method (call), will cause three other views to be updated accordingly.
    * '''Info Flow Details''' view shows detailed info flow analysis results computed for this method. Clicking on an outline node with source information opens the corresponding file location in the editor.
    * '''Values''' view shows the value analysis results computed for this method.
    * '''Points To Info''' view shows the pointer analysis results computed for this method. Clicking on an outline node with source information opens the corresponding file location in the editor. 
  * Double clicking on the outline nodes opens the file location corresponding to that node in the editor. 
  * From the context menu for an outline item, you can set the status of the node to '''SAFE''', or '''UNSAFE'''. The label if the node changes according to the node status.
  * You can also add a method as a '''hotspot''' if the method has one or more arguments of type '''java.lang.String.'''  
* Inspect the high-level info flow summary.
  * Click on the tab '''Info Flow Summary''' to open the high-level info flow summary view.
  * The top level nodes contain source -> sink pairs for the selected Android app.
  * Expanding a top level node, you will get a list of method calls with the corresponding source -> sink info flow.
  * Clicking on a method call will update the contents of '''Info Flow Details''' view, ''' Values''' view, and '''Points To Info''' view to the corresponding information on the selected method call. The file location for the method call will also be opened in the editor.
* Droidsafe Persistence 
  * After you run Droidsafe for the first time, a serialized version of the spec is saved in the droidsafe directory under the application root folder. 
  * Hotspots and method status are also persistent.
  * The next time you want to inspect the spec, just select the project, and click on the '''Security Spec Outline''' tab or the '''Info Flow Summary''' tab
* Droidsafe Preferences
  * Under Windows > Preference > Droidsafe, you can set all of the options available through the command line.
* Remove the saved Droidsafe state for an app. 
  * To reset the state of an application spec, just remove the '''droidsafe-gen''' folder in the application root folder and re-run droidsafe for the app. All method status and manually added hotspots will be removed.

