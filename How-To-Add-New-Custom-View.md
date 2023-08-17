![Cornerstone Low-Code Framework Wiki](https://www.adaptableapps.net/images/Cornerstone_Logo_v6_White_On_Black.svg)
  
## How To

### Add a New Custom View
* In your `Systems Cornerstone Workbook`:
  *  Add a new row to the `CsView` sheet:
    * Ensure to choose a unique `Id` and `Code` for it
    * Ensure to `PrimaryCsConceptCode` is set to the `Code` of the `CsConcept` being added
    * `AppViewName` is the name the user will see in the Ui
    * `AppMultipleViewName` is the name the user will see in the Ui when there are multiple rows of this type
    * `AppNavigationName` is the name of the view in the navigation system - so on web targets you will see in the url bar
    * `AppViewBackgroundImageUrl` is the url to the image that will be used as the background for the view
    * `IsPreGeneratedView` set this to `true` if this is a `normal` model that will be used for `CRUD` in your system and `false` if its a `helper` model
    * `IsDynamicView` set this to `false`
    * `IsInitialView` set this to `false`
    * `IsPostLoginView` set this to `false`
    * `IsAppBarAvailable` determines whether the App Bar is shown when on this view
    * `IsAppMenuAvailable` determines whether the App Menu is shown when on this view
    * `IsLoginRequiredToAccess` determines whether you have to be logged in to see this view
    * `CsUiMaxWidthEnum` determines the maximum width of the view when rendered on the Ui according to responsive design - possible values are:
      * ExtraSmall
      * Small
      * Medium
      * Large
      * ExtraLarge
      * ExtraExtraLarge
    * `IsActive` determines if the view is active or not - if not active then it will not be shown in the Ui regardless of other settings
    * `IsNew` determines if the row is new to to the system in this version or not - if this is false it will generate a update call in the version migration rather than a create call
  * Save the workbook
* Run your systems Source Dynamo script to generate the code for all the above
* Open systems client solution `{{SystemCode}}.client.{{ClientPlatformTarget}}.net` in your chosen `ide` - here after referred to as the `client` solution
  * If the `CsConcept` this view is for is a `normal` model that will be used for `CRUD`:
    * In the `client` solution open the `{{SystemCode}}.client.{{ClientPlatformTarget}}.net` project in the solution explorer open the `PreGeneratedLayoutCsViews` folder:
      * For `Blazor` Targets:
        * You will see the following files:
        * `{{CsConceptCode}}PreGeneratedLayoutCsViewT.razor`
          * This is the view that will be rendered when the user navigates to this view
        * `{{CsConceptCode}}PreGeneratedLayoutCsViewTBase.cs`
          * This is the base class for the code behind for the view that will be rendered when the user navigates to this view
          * Here you can put any additional code that is needed for this view - e.g. methods to handle events from the razor page
        * `MOVE` those into the `LayoutCsViews` folder
        * Update the namespace of the files to be `{{SystemCode}}.client.{{ClientPlatformTarget}}.net.LayoutCsViews`
        * Rename those files and there classes into the following format:
          * `{{CsConceptCode}}LayoutCsViewT.razor`
          * `{{CsConceptCode}}LayoutCsViewTBase.cs`
        * Open the `{{CsConceptCode}}LayoutCsViewT.razor` file and update the `@inherits` line to be:
          * `@inherits {{CsConceptCode}}LayoutCsViewTBase`
        * Now you can make any further custom changes to the generated view that you wish to make
    * In your `Systems Cornerstone Workbook`:
      *  Add a edit the row in the `CsView` sheet:
        * `IsPreGeneratedView` set this to `false`
      * Save the workbook
    * Run your systems Source Dynamo script to see that it doesn't generate the code for all the above any more as its no longer configured as a generated view
  * If the `CsConcept` this view is for is a helper model:
    * In the `client` solution open the `{{SystemCode}}.client.{{ClientPlatformTarget}}.net` project in the solution explorer open the `LayoutCsViews` folder:
      * For `Blazor` Targets:
        * You will see the following files:
        * `{{CsConceptCode}}LayoutCsViewT.razor`
          * This is the view that will be rendered when the user navigates to this view
        * `{{CsConceptCode}}LayoutCsViewTBase.cs`
          * This is the base class for the code behind for the view that will be rendered when the user navigates to this view
          * Here you can put any additional code that is needed for this view - e.g. methods to handle events from the razor page
