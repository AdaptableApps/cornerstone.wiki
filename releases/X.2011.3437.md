  ![Cornerstone Low-Code Framework Wiki](./images/Cornerstone_Logo_White_On_Black.png)
  
  # Release X.2011.3437 Notes

  ## The following changes are included in this release

  ### New feature/improvements

  #### Add Support for modifying tables in Persistence Manager and Helper
  ```
  This doesn’t require you to do anything special - the system handles it automatically whenever there is an upgrade.

  NB: make sure for your 2nd version and onwards that in your systems Cornerstone workbook you change the IsNew column 
  in all your sheets to false for the existing items that were there in the previous version, 
  and to true for anything that is new in this version
  ```

  ### Breaking changes

  #### Version Numbers are stored as decimal now instead of double
  ```
  How to resolve:

  In your {{CsSystemCode}}CsServerCsActionManagerT class change the following properties type from double to decimal:

  ServerVersion

  LatestAppVersion

  LowestSupportedAppVersion

  Change the type of where you are getting those values in the property as well from double to decimal

  NB:

  1. if you are converting a version number from a string to a decimal make sure you are using a full stop as the number separator, and that when you convert to decimal you do so with CultureInfo.InvariantCulture

  2. Also anywhere else you were storing or returning a value to do with version numbers change the type from double to decimal
  ```

  ### Bug fixes

  #### None