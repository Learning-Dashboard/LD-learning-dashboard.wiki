:rewind: [[User Guide]] >> 7. Configuration >> 7.6 How to manage User Profiles <br>
:arrow_backward: 7.5 [[How to configure Categories]] 

***

User profiles are used to define the information to be visualised, profiles define the allowed projects, strategic indicators, accessible views and default visualization for views with several options.

The user profile management is available in the **Configuration** menu, **Profiles** option. 

# New Profile

The **New Profile** button allows to create a new user profile. The view guides the user through the needed steps (fields including a asterisk are mandatory).

![Profile Creation Steps](https://user-images.githubusercontent.com/48628943/100224975-da6bff80-2f1d-11eb-9602-729d761f44b6.png)

* **Quality Level**: Each option specify the level or levels of the Quality Model visible through the dashboard.
* **Allowed Projects**: Projects that are allowed to visualise. In order to select the allowed projects, the user should click on the button with edit icon (pencil). The allowed projects should be selected from the **Available Projects** column and moved to the **Allowed Projects** column.

<p align="center">
<img src="https://user-images.githubusercontent.com/48628943/92582008-b559e000-f290-11ea-9e7e-d5c8bac6c8e0.png" width="40%" height="40%">
</p>

* **Allowed Strategic Indicators**: Strategic indicators, defined for the concrete project, that are allowed ot visualise. In order to select the strategic indicators, first the user should select one project from **Allowed Projects** column, then she/he should click on the corresponding button with edit icon (pencil). In the same way as for the projects, the user can specify concreteallowed strategic indicators (by default all strategic indicators are allowed).

<p align="center">
<img src="https://user-images.githubusercontent.com/48628943/92583457-a116e280-f292-11ea-997f-f1d4c889aef9.png" width="60%" height="60%">
</p>

The following options of Step 3 depend of previously selected **Quality Level**, for _All_ level the user is available to select a default visualization for every one of next options. In case of _Factors & Metrics_ level, it's possible to define **Detailed Factors view**. Finally, for _Metrics_ level all options are disabled. 

* **Detailed Strategic Indicators view**: Each option specifies one of possible visualizations (_Radar_, _Stacked Bar_ or _Polar_ chart) for Detailed Strategic Indicators view, that can be selected as default.
* **Detailed Factors view**: Each option specifies one of possible visualizations (_Radar_, _Stacked Bar_ or _Polar_ chart) for Detailed Factors view, that can be selected as default.
* **Quality Model view**: Each option specifies one of possible visualizations (_Graph_ or _Sunburst_ chart) for Quality Model view, that can be selected as default.

Finally the user must click on the **Save Profile** button in order to save the new user profile in the system.

# Edit Profile

In order to modify a profile, the user should select the profile from list (on the left), and use the **Save Profile** button (at the bottom) to persist the changes.

![Edit Profile](https://user-images.githubusercontent.com/48628943/100228949-c925f180-2f23-11eb-80eb-7bda932c7984.png)

# Delete Profile

In order to delete a concrete profile, the user should select the profile from the list (on the left), and use the **Delete Profile** button (at the bottom). After that you have to confirm your action, if you accept so this profile will be deleted from data base and you won't be able to use it on dashboard.
