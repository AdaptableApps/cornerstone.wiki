  ![Cornerstone Low-Code Framework Wiki](./images/Cornerstone_Logo_White_On_Black.png)
  
## How To

### Work with Custom Actions
* In your `Systems Cornerstone Workbook`:
  * Add new row(s) to `CsViewSectionCsAction` sheet
    * Ensure to choose a unique `Id` for it
    * The code column is already pre-configured with a formula to create a unique code for it
    * `CsViewSectionCode` should have the `Code` of the `CsViewSection` added above so that the action is linked to the section
    * `CsActionCode` should be set to `Custom`
    * `OverridedCsActionName` determines the overrided action name that will be shown on action button and will allow you add code to handle this action. Use `_` to separate words and Cornerstone will automatically remove the `_` when showing the text on the action button e.g. `Run_{{OverridedCsActionName}}` in the aspect will show as `Run {{OverridedCsActionName}}` on the button in the Ui
    * `CsActionHorizontalPositionEnum` determines the horizonal position of the action button - possible values are:
    * LayoutCsPageTopLeft
    * LayoutCsPageTopRight
    * LayoutCsViewTopLeft
    * LayoutCsViewTopRight
    * LayoutCsViewBottomLeft
    * LayoutCsViewBottomRight
    * LayoutCsViewSectionTopLeft
    * LayoutCsViewSectionTopRight
    * LayoutCsViewSectionBottomLeft
    * LayoutCsViewSectionBottomRight
    * `AppViewSectionCsActionOrder` determines the order that the action appears on the Ui within its section
    * `RestrictForCsActionCode` determines the action that must be the current action before this action is shown e.g. for the `Edit` action this would be `View` because you can't edit if you're not already viewing
    * `IsActive` determines if the action is active or not - if not active then it will not be shown in the Ui regardless of other settings
    * `IsNew` determines if the row is new to to the system in this version or not - if this is false it will generate a update call in the version migration rather than a create call
  * Run your systems Source Dynamo scri{{CsSystemCode::CamelCase}} to generate the code for all the above
  * Open your systems api solution `{{CsSystemCode}}.api.server.aspnetcore.net` in your chosen `ide` - here after referred to as the `server` solution
  * Open systems client solution `{{CsSystemCode}}.client.{{ClientPlatformTarget}}.net` in your chosen `ide` - here after referred to as the `client` solution
  
  * In either solution open the `{{CsSystemCode}}.core.net` project in the solution explorer:
    * Open the `Interfaces` folder:
      * Goto the `Interface` called `I{{CsSystemCode}}{{CsConceptCode}}CsActionManagerT.cs` that has been generated
      * Add a method definition for your new action:
        ```csharp
           Task {{OverridedCsActionName}}Async
           (
             I{{CsSystemCode}}CsContext {{CsSystemCode::CamelCase}}CsContext,
             Guid {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
             DateTime? utcNow = null
           );
        ```
    * Open the `Models` folder:
      * Open the `{{CsConceptCode}}.cs` file:
        * Add a public field for your new action method:
          ```csharp
          public const string EndpointName_{{OverridedCsActionName}}Async = "{{OverridedCsActionName}}Async";
          ```
  
  * If you want the code to run `server` side (either for security or because of needing to run the code in a transaction):
    * In the `server` solution open the `{{CsSystemCode}}.server.net` project in the solution explorer open the `CsActionManagers` folder:
      * Goto the `class` called `{{CsSystemCode}}{{CsConceptCode}}CsActionManagerT.cs` that has been generated
      * Add your custom action method to this class:
        ```csharp
           public async Task {{OverridedCsActionName}}Async
           (
             I{{CsSystemCode}}CsContext {{CsSystemCode::CamelCase}}CsContext,
             Guid {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
             DateTime? utcNow = null
           )
           {
             //TODO: Add your custom action code here
           }
        ```
      * Check for existing an override of the method `RunCsActionAsync` - if it doesn't exist add it:
        ```csharp
        public override async Task<RunCsActionResult> RunCsActionAsync
        (
          ICsContext csContext,
          Guid? id,
          ICsModel csModel,
          CsActionEnum csActionEnum,
          string csActionCustomText,
          object customPayload
        )
        {
          var {{CsSystemCode::CamelCase}}CsContext = (I{{CsSystemCode}}CsContext) csContext;
          var {{CsSystemCode::CamelCase}}{{CsConceptCode}} = csModel as {{CsSystemCode}}{{CsConceptCode}};

          if ({{CsSystemCode::CamelCase}}{{CsConceptCode}}?.IsIdNotEmpty() != true)
          {
            throw new CsBreakoutException("csModel is not of type {{CsSystemCode}}{{CsConceptCode}}!");
          }

          var runCsActionResult = new RunCsActionResult();

          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

              switch (csActionCustomText)
              {
                //TODO: Add custom actions cases here
              }
              break;
            default:

              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }

          return runCsActionResult;
        }
        ```
      * In the `RunCsActionAsync` method:
        * If there isn't a switch statement add one:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:
      
              //TODO: Add custom actions cases here
              break;
            default:
        
              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }
          ```
    
        * Add to the inner `switch` a case for your new custom action:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

            switch (csActionCustomText)
            {
              case nameof({{CsSystemCode}}CsEnums.{{CsSystemCode}}CsActionCustomEnum.{{OverridedCsActionName}}):

                await {{OverridedCsActionName}}Async
                (
                  {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode::CamelCase}}CsContext,
                  {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id: {{CsSystemCode::CamelCase}}{{CsConceptCode}}.Id,
                  utcNow: DateTime.UtcNow
                );
                runCsActionResult.IsSuccessful = true;
                break;
            }
            break;
          default:

            runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
            break;
          }
          ```
    * In the `server` solution open the `{{CsSystemCode}}.api.server.net` project in the solution explorer open the `Controllers` folder:
      * Goto the `class` called `{{CsSystemCode}}{{CsConceptCode}}Controller.cs` that has been generated
      * Add your controller custom action method to this class:
        ```csharp
        [HttpPost({{CsConceptCode}}.EndpointName_{{OverridedCsActionName}}Async)]
        public virtual async Task<string> {{OverridedCsActionName}}Async
        (
          Guid {{CsSystemCode::CamelCase}}Id,
        )
        {
          CsRestResult csRestResult;
          using var existingCsPersistenceConnectionWrappersContainer = SimpleIoc.Default.GetInstanceWithoutCaching<ICsPersistenceConnectionWrappersContainer>();
          using var serverCsActionManagerT = GetNewServerCsActionManagerT(existingCsPersistenceConnectionWrappersContainer: existingCsPersistenceConnectionWrappersContainer);

          using (var csContext = await this.GetNewCsContextAsync(serverCsActionManagerT))
          {
            try
            {
              try
              {
                var {{CsSystemCode::CamelCase}}CsContext = (I{{CsSystemCode}}CsContext) csContext;
    
                var csRestBodyString = await this.GetRequestBodyAsStringAsync();
    
                var csRestBody = await CsRestBody.CreateFromStringAsync
                (
                  csContext: csContext,
                  csServerConfiguration: csContext.CsServerConfiguration,
                  csRestBodyString: csRestBodyString
                );
    
                using var castServerCsActionManagerT = this.CastServerCsActionManagerT(serverCsActionManagerT: serverCsActionManagerT);
                
                await this.ProcessCsRestHeadersAsync
                (
                  csContext: csContext,
                  serverCsActionManagerT: castServerCsActionManagerT,
                  csRestHeader: csRestBody.GetCsRestHeader(csContext: csContext),
                  isDeviceValidationIdRequired: this.IsDeviceValidationIdRequired,
                  isUserLoginResponseValidationIdRequired: this.IsUserLoginResponseValidationIdRequired
                );
    
                var result{{OverridedCsActionName}} = await castServerCsActionManagerT.{{OverridedCsActionName}}Async
                (
                  {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode::CamelCase}}CsContext,
                  {{CsSystemCode::CamelCase}}Id: {{CsSystemCode::CamelCase}}Id
                );
    
                var successful = csContext.CsModelHelper.IsModelNotNullAndIdNotEmpty(result{{OverridedCsActionName}});
                var resultMessage = successful ? "Successful" : "Not found";
    
                csRestResult = await CsRestHelper.SharedInstance.EncryptResultAndReturnCsRestResultAsync
                (
                  csContext: csContext,
                  csServerConfiguration: csContext.CsServerConfiguration,
                  resultObject: successful ? result{{OverridedCsActionName}} : null,
                  result: true,
                  message: resultMessage
                );
              }
              finally
              {
                existingCsPersistenceConnectionWrappersContainer?.Dispose();
              }
            }
            catch (Exception exception)
            {
              csRestResult = await CsRestHelper.SharedInstance.ProcessExceptionAndReturnCsRestResultAsync
              (
                csContext: csContext,
                csServerConfiguration: csContext.CsServerConfiguration,
                exception: exception
              );
            } //catch
            finally
            {
              csContext?.Dispose();
            } //finally
          }
    
          return GetRestResultAsStringForResponse(csRestResult: csRestResult);
        }        
        ```
    * In the `client` solution open the `{{CsSystemCode}}.client.net` project in the solution explorer open the `CsActionManagers` folder:
      * Goto the `class` called `{{CsSystemCode}}{{CsConceptCode}}CsActionManagerT.cs` that has been generated
      * Add your custom action method to this class:
        ```csharp
           public async Task {{OverridedCsActionName}}Async
           (
             I{{CsSystemCode}}CsContext {{CsSystemCode::CamelCase}}CsContext,
             Guid {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
             DateTime? utcNow = null
           )
           {
             const string methodName = nameof({{OverridedCsActionName}}Async);
      
             try
             {
               CsLogHelper.Log
               (
                 csLogTypeEnum: CsLogTypeEnum.INFO,
                 isDebugging: csContext.IsDebugging,
                 className: ClassName,
                 methodName: methodName,
                 message: "ENTERED",
                 exception: null
               );

               using var existingCsPersistenceConnectionWrappersContainer = SimpleIoc.Default.GetInstanceWithoutCaching<ICsPersistenceConnectionWrappersContainer>();

               var resultString = await this.CsClientServiceT.PostCustomEndpointAsync
               (
                 csContext: csContext,
                 persistenceCsDatabaseEnum: {{CsConceptCode}}.StaticDefaultTargetPersistenceCsDatabaseEnum,
                 customEndpointName: {{CsConceptCode}}.EndpointName_{{OverridedCsActionName}}Async + "/" + {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
                 postObject: null,
                 allowCors: csContext.CsServerConfiguration.AllowCors,
                 allowCredentials: csContext.CsServerConfiguration.AllowCredentials
               );

               if (string.IsNullOrWhiteSpace(resultString))
               {
                 throw new CsBreakoutException("Result could not be found.");
               }
        
               //TODO: Do whatever you need to do with the result if applicable

               CsLogHelper.Log
               (
                 csLogTypeEnum: CsLogTypeEnum.INFO,
                 isDebugging: csContext.IsDebugging,
                 className: ClassName,
                 methodName: methodName,
                 message: "SUCCESSFUL",
                 exception: null
               );
             } //try
             catch (Exception exception)
             {
               CsLogHelper.Log
               (
                 csLogTypeEnum: CsLogTypeEnum.ERROR,
                 isDebugging: csContext.IsDebugging,
                 className: ClassName,
                 methodName: methodName,
                 message: exception.Message,
                 exception: exception
               );

               throw;
             } //catch
             finally
             {
               CsLogHelper.Log
               (
                 csLogTypeEnum: CsLogTypeEnum.INFO,
                 isDebugging: csContext.IsDebugging,
                 className: ClassName,
                 methodName: methodName,
                 message: "EXITING",
                 exception: null
               );
             }
           }
        ```
      * Check for existing an override of the method `RunCsActionAsync` - if it doesn't exist add it:
        ```csharp
        public override async Task<RunCsActionResult> RunCsActionAsync
        (
          ICsContext csContext,
          Guid? id,
          ICsModel csModel,
          CsActionEnum csActionEnum,
          string csActionCustomText,
          object customPayload
        )
        {
          var {{CsSystemCode::CamelCase}}CsContext = (I{{CsSystemCode}}CsContext) csContext;
          var {{CsSystemCode::CamelCase}}{{CsConceptCode}} = csModel as {{CsSystemCode}}{{CsConceptCode}};

          if ({{CsSystemCode::CamelCase}}{{CsConceptCode}}?.IsIdNotEmpty() != true)
          {
            throw new CsBreakoutException("csModel is not of type {{CsSystemCode}}{{CsConceptCode}}!");
          }

          var runCsActionResult = new RunCsActionResult();

          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

              switch (csActionCustomText)
              {
                //TODO: Add custom actions cases here
              }
              break;
            default:

              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }

          return runCsActionResult;
        }
        ```
      * In the `RunCsActionAsync` method:
        * If there isn't a switch statement add one:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:
      
              //TODO: Add custom actions cases here
              break;
            default:
        
              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }
          ```

        * Add to the inner `switch` a case for your new custom action:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

            switch (csActionCustomText)
            {
              case nameof({{CsSystemCode}}CsEnums.{{CsSystemCode}}CsActionCustomEnum.{{OverridedCsActionName}}):

                await {{OverridedCsActionName}}Async
                (
                  {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode::CamelCase}}CsContext,
                  {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id: {{CsSystemCode::CamelCase}}{{CsConceptCode}}.Id,
                  utcNow: DateTime.UtcNow
                );
                runCsActionResult.IsSuccessful = true;
                break;
            }
            break;
          default:

            runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
            break;
          }
          ```
  
  * If you want the code to run `client` side ONLY:
    * In the `client` solution open the `{{CsSystemCode}}.client.net` project in the solution explorer open the `CsActionManagers` folder:
      * Goto the `class` called `{{CsSystemCode}}{{CsConceptCode}}CsActionManagerT.cs` that has been generated
      * Add your custom action method to this class:
        ```csharp
           public async Task {{OverridedCsActionName}}Async
           (
             I{{CsSystemCode}}CsContext {{CsSystemCode::CamelCase}}CsContext,
             Guid {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
             DateTime? utcNow = null
           )
           {
             //TODO: Add your custom action code here
           }
        ```
      * Check for existing an override of the method `RunCsActionAsync` - if it doesn't exist add it:
        ```csharp
        public override async Task<RunCsActionResult> RunCsActionAsync
        (
          ICsContext csContext,
          Guid? id,
          ICsModel csModel,
          CsActionEnum csActionEnum,
          string csActionCustomText,
          object customPayload
        )
        {
          var {{CsSystemCode::CamelCase}}CsContext = (I{{CsSystemCode}}CsContext) csContext;
          var {{CsSystemCode::CamelCase}}{{CsConceptCode}} = csModel as {{CsSystemCode}}{{CsConceptCode}};

          if ({{CsSystemCode::CamelCase}}{{CsConceptCode}}?.IsIdNotEmpty() != true)
          {
            throw new CsBreakoutException("csModel is not of type {{CsSystemCode}}{{CsConceptCode}}!");
          }

          var runCsActionResult = new RunCsActionResult();

          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

              switch (csActionCustomText)
              {
                //TODO: Add custom actions cases here
              }
              break;
            default:

              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }

          return runCsActionResult;
        }
        ```
      * In the `RunCsActionAsync` method:
        * If there isn't a switch statement add one:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:
      
              break;
            default:
        
              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }
          ```

        * Add to the inner `switch` a case for your new custom action:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

            switch (csActionCustomText)
            {
              case nameof({{CsSystemCode}}CsEnums.{{CsSystemCode}}CsActionCustomEnum.{{OverridedCsActionName}}):

                await {{OverridedCsActionName}}Async
                (
                  {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode::CamelCase}}CsContext,
                  {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id: {{CsSystemCode::CamelCase}}{{CsConceptCode}}.Id,
                  utcNow: DateTime.UtcNow
                );
                runCsActionResult.IsSuccessful = true;
                break;
            }
            break;
          default:

            runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
            break;
          }
          ```
    * In the `server` solution open the `{{CsSystemCode}}.server.net` project in the solution explorer open the `CsActionManagers` folder:
      * Goto the `class` called `{{CsSystemCode}}{{CsConceptCode}}CsActionManagerT.cs` that has been generated
      * Add your custom action method to this class:
        ```csharp
           public Task {{OverridedCsActionName}}Async
           (
             I{{CsSystemCode}}CsContext {{CsSystemCode::CamelCase}}CsContext,
             Guid {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
             DateTime? utcNow = null
           )
           {
             throw new NotSupportedException();
           }
        ```
      * Check for existing an override of the method `RunCsActionAsync` - if it doesn't exist add it:
        ```csharp
        public override async Task<RunCsActionResult> RunCsActionAsync
        (
          ICsContext csContext,
          Guid? id,
          ICsModel csModel,
          CsActionEnum csActionEnum,
          string csActionCustomText,
          object customPayload
        )
        {
          var {{CsSystemCode::CamelCase}}CsContext = (I{{CsSystemCode}}CsContext) csContext;
          var {{CsSystemCode::CamelCase}}{{CsConceptCode}} = csModel as {{CsSystemCode}}{{CsConceptCode}};

          if ({{CsSystemCode::CamelCase}}{{CsConceptCode}}?.IsIdNotEmpty() != true)
          {
            throw new CsBreakoutException("csModel is not of type {{CsSystemCode}}{{CsConceptCode}}!");
          }

          var runCsActionResult = new RunCsActionResult();

          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

              switch (csActionCustomText)
              {
                //TODO: Add custom actions cases here
              }
              break;
            default:

              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }

          return runCsActionResult;
        }
        ```
      * In the `RunCsActionAsync` method:
        * If there isn't a switch statement add one:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:
      
              break;
            default:
        
              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }
          ```

        * Add to the inner `switch` a case for your new custom action:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

            switch (csActionCustomText)
            {
              case nameof({{CsSystemCode}}CsEnums.{{CsSystemCode}}CsActionCustomEnum.{{OverridedCsActionName}}):

                await {{OverridedCsActionName}}Async
                (
                  {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode::CamelCase}}CsContext,
                  {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id: {{CsSystemCode::CamelCase}}{{CsConceptCode}}.Id,
                  utcNow: DateTime.UtcNow
                );
                runCsActionResult.IsSuccessful = true;
                break;
            }
            break;
          default:

            runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
            break;
          }
          ```

  * If you want the code to be `SHARED` between `client` and `server`:
    * In either solution open the `{{CsSystemCode}}.core.net` project in the solution explorer:
      * Open the `CsActionManagerTShared` folder:
        * Goto the `class` called `{{CsSystemCode}}{{CsConceptCode}}CsActionManagerTShared.cs` that has been generated
        * Add a method definition for your new action:
          ```csharp
             public async Task {{OverridedCsActionName}}Async
             (
               I{{CsSystemCode}}CsContext {{CsSystemCode::CamelCase}}CsContext,
               Guid {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
               DateTime? utcNow = null
             )
             {
               //TODO: Add your custom action code here
             }
          ```
    * In the `server` solution open the `{{CsSystemCode}}.server.net` project in the solution explorer open the `CsActionManagers` folder:
      * Goto the `class` called `{{CsSystemCode}}{{CsConceptCode}}CsActionManagerT.cs` that has been generated
      * Add your custom action method to this class:
        ```csharp
           public async Task {{OverridedCsActionName}}Async
           (
             I{{CsSystemCode}}CsContext {{CsSystemCode::CamelCase}}CsContext,
             Guid {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
             DateTime? utcNow = null
           )
           {
             return await CastShared.{{OverridedCsActionName}}Async
             (
               {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode}}CsContext,
               {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
               initSelectedAndUiProperties
             );
           }
        ```
      * Check for existing an override of the method `RunCsActionAsync` - if it doesn't exist add it:
        ```csharp
        public override async Task<RunCsActionResult> RunCsActionAsync
        (
          ICsContext csContext,
          Guid? id,
          ICsModel csModel,
          CsActionEnum csActionEnum,
          string csActionCustomText,
          object customPayload
        )
        {
          var {{CsSystemCode::CamelCase}}CsContext = (I{{CsSystemCode}}CsContext) csContext;
          var {{CsSystemCode::CamelCase}}{{CsConceptCode}} = csModel as {{CsSystemCode}}{{CsConceptCode}};

          if ({{CsSystemCode::CamelCase}}{{CsConceptCode}}?.IsIdNotEmpty() != true)
          {
            throw new CsBreakoutException("csModel is not of type {{CsSystemCode}}{{CsConceptCode}}!");
          }

          var runCsActionResult = new RunCsActionResult();

          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

              switch (csActionCustomText)
              {
                //TODO: Add custom actions cases here
              }
              break;
            default:

              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }

          return runCsActionResult;
        }
        ```
      * In the `RunCsActionAsync` method:
        * If there isn't a switch statement add one:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:
      
              //TODO: Add custom actions cases here
              break;
            default:
        
              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }
          ```

        * Add to the inner `switch` a case for your new custom action:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

            switch (csActionCustomText)
            {
              case nameof({{CsSystemCode}}CsEnums.{{CsSystemCode}}CsActionCustomEnum.{{OverridedCsActionName}}):

                await {{OverridedCsActionName}}Async
                (
                  {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode::CamelCase}}CsContext,
                  {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id: {{CsSystemCode::CamelCase}}{{CsConceptCode}}.Id,
                  utcNow: DateTime.UtcNow
                );
                runCsActionResult.IsSuccessful = true;
                break;
            }
            break;
          default:

            runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
            break;
          }
          ```

    * In the `client` solution open the `{{CsSystemCode}}.client.net` project in the solution explorer open the `CsActionManagers` folder:
      * Goto the `class` called `{{CsSystemCode}}{{CsConceptCode}}CsActionManagerT.cs` that has been generated
      * Add your custom action method to this class:
        ```csharp
           public async Task {{OverridedCsActionName}}Async
           (
             I{{CsSystemCode}}CsContext {{CsSystemCode::CamelCase}}CsContext,
             Guid {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
             DateTime? utcNow = null
           )
           {
             return await CastShared.{{OverridedCsActionName}}Async
             (
               {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode}}CsContext,
               {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id,
               initSelectedAndUiProperties
             );
           }
        ```
      * Check for existing an override of the method `RunCsActionAsync` - if it doesn't exist add it:
        ```csharp
        public override async Task<RunCsActionResult> RunCsActionAsync
        (
          ICsContext csContext,
          Guid? id,
          ICsModel csModel,
          CsActionEnum csActionEnum,
          string csActionCustomText,
          object customPayload
        )
        {
          var {{CsSystemCode::CamelCase}}CsContext = (I{{CsSystemCode}}CsContext) csContext;
          var {{CsSystemCode::CamelCase}}{{CsConceptCode}} = csModel as {{CsSystemCode}}{{CsConceptCode}};

          if ({{CsSystemCode::CamelCase}}{{CsConceptCode}}?.IsIdNotEmpty() != true)
          {
            throw new CsBreakoutException("csModel is not of type {{CsSystemCode}}{{CsConceptCode}}!");
          }

          var runCsActionResult = new RunCsActionResult();

          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

              switch (csActionCustomText)
              {
                //TODO: Add custom actions cases here
              }
              break;
            default:

              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }

          return runCsActionResult;
        }
        ```
      * In the `RunCsActionAsync` method:
        * If there isn't a switch statement add one:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:
      
              //TODO: Add custom actions cases here
              break;
            default:
        
              runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
              break;
          }
          ```

        * Add to the inner `switch` a case for your new custom action:
          ```csharp
          switch (csActionEnum)
          {
            case CsActionEnum.Custom:

            switch (csActionCustomText)
            {
              case nameof({{CsSystemCode}}CsEnums.{{CsSystemCode}}CsActionCustomEnum.{{OverridedCsActionName}}):

                await {{OverridedCsActionName}}Async
                (
                  {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode::CamelCase}}CsContext,
                  {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id: {{CsSystemCode::CamelCase}}{{CsConceptCode}}.Id,
                  utcNow: DateTime.UtcNow
                );
                runCsActionResult.IsSuccessful = true;
                break;
            }
            break;
          default:

            runCsActionResult = await base.RunCsActionAsync(csContext, id, csModel, csActionEnum, csActionCustomText, customPayload);
            break;
          }
          ```
  * If you want the code to run before the action manager is called on the `client` side:
    * For example if you need to do something on the Ui first - like ask the user for a file to upload
    * In the `client` solution open the `{{CsSystemCode}}.client.{{ClientPlatformTarget}}.net` project in the solution explorer:
      * Open the `CsViewModels` folder:
        * Check if there is already a `{{CsSystemCode}}{{CsConceptCode}}CsActionManagerT.cs` file - if there is not then:
          * Create it
          * Change it to inherit from the base class:  
            ```csharp
            public class {{CsConceptCode}}CsViewModelT : CsViewModelT<{{CsConceptCode}}>
            ```
          * Check if there is a `PerformActionAsync` method in there - if there isn't add it:
            ```csharp
            public override async Task PerformActionAsync
            (
              ICsContext csContext,
              CsActionContainer csActionContainer
            )
            {
              var {{CsSystemCode::CamelCase}}CsContext = (I{{CsSystemCode}}CsContext) csContext;
              using var csViewCsActionManagerT = {{CsSystemCode}}CsContext.{{CsSystemCode}}CsModelHelper.GetNewCsViewCsActionManagerT(callingCsActionManager: this.CsActionManager);
              using var csViewNavigationRequestCsActionManagerT = csContext.CsModelHelper.GetNewCsViewNavigationRequestCsActionManagerT(callingCsActionManager: this.CsActionManager);
          
              await base.PerformActionAsync
              (
                csContext: csContext,
                csActionContainer: csActionContainer
              );
            
              var selectedLayoutCsView = csContext.CsClientConfiguration.CsAppHelper.GetSelectedLayoutCsView(csContext: csContext);
          
              switch (csActionContainer.CsActionEnum)
              {
                case CsActionEnum.Custom:
          
                  switch (csActionContainer.CsActionCustomText)
                  {
                    //TODO: Add custom actions cases here  
                    default:
                      break;
                  }
          
                  break;
              }
            }
            ```
          * In the `PerformActionAsync` method add the following case to the inner switch:
            ```csharp
            case nameof({{CsSystemCode}}CsEnums.{{CsSystemCode}}CsActionCustomEnum.{{OverridedCsActionName}}):
          
              //TODO: Add custom code you want to run before calling the action manager
          
              await {{OverridedCsActionName}}Async
              (
                {{CsSystemCode::CamelCase}}CsContext: {{CsSystemCode::CamelCase}}CsContext,
                csActionContainer: csActionContainer,
                {{CsSystemCode::CamelCase}}{{CsConceptCode}}Id: {{CsSystemCode::CamelCase}}{{CsConceptCode}}.Id,
                utcNow: DateTime.UtcNow
              );
              break;
            ```
      * Open the `IoC` folder:
        * Open `TkpCsViewModelRegistrar.cs`:
          * In the `RegisterGenericsOverrides` method add the following line at the end:
            ```csharp
            if (SimpleIoc.Default.IsRegistered<ICsViewModelT<{{CsConceptCode}}>>())
            {
              SimpleIoc.Default.Unregister<ICsViewModelT<{{CsConceptCode}}>>();
            }
            SimpleIoc.Default.Register<ICsViewModelT<{{CsConceptCode}}>>(() => new {{CsConceptCode}}CsViewModelT(), false);
            ```
