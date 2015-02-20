In Eclipse, open the **Droidsafe** perspective:

* Click on **Window** > **Open Perspective** > **Other...** > **Droidsafe** 

The **Droidsafe** perspective is designed for working with Android apps that have been analyzed by the Droidsafe static analyzer.  It consists of a Package Explorer, an editor area, a Java Outline, and some Droidsafe-specific views for displaying Droidsafe analysis results for the currently selected Android project.

  ![](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/images/droidsafe-perspective.png)
  **[Figure 1]**

**[Figure 1]** shows the Droidsafe perspective when no Android project has been selected.  

On the left window pane, there are three tabs for project-wise Droidsafe-specific views:
  * Security Spec Outline - displaying the security spec generated for the selected Android project
  * Info Flow Summary - displaying the high level info flows for the selected Android project
  * Indicator - displaying analysis results from various tools that indicate other areas of the selected Andorid project which should be examined

To the right of the left window pane, there are three window panes on the top for method-wise Droidsafe-specific views:
  * Info Flow Details - displaying the categorized source statements for the info flows in the selected method
  * Values - displaying the resolved program values for the selected method
  * Points To Info - displaying the points-to analysis results for the selected method

At the bottom, there are an editor area for displaying the source code and a Java outline for the Java source being displayed.

***

Previous section: [Running the Droidsafe Analyzer on an Android APK](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Running-the-Droidsafe-Analyzer-on-an-Android-APK)

Next section: [Create or Select an Android Project](https://github.mit.edu/PAC-DroidSafe/droidsafe-src/wiki/Create-or-Select-an-Android-Project)