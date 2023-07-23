  ![Cornerstone Low-Code Framework Wiki](./images/Cornerstone_Logo_White_On_Black.png)
  
## New System

You will need to decide on a `CsSystemCode` for your system. 
This should be a short code that is unique to your system. 
It should be all lowercase and contain no spaces or special characters. 
It should be 3-5 characters long.
e.g. if your company is called Acme and you are creating a CRM system then your code would be `amcrm`.

### Environment Variables
You will need to set the following environment variables in your Windows environment variable settings (replacing {{CsSystemCode}} with your chosen system code):

| Variable                  | Value                                                  |
| ------------------------- | ------------------------------------------------------ |
| {{CsSystemCode}}_ROOT     | c:\{{MY_COMPANY_ROOT}}\{{CsSystemCode}}                |
| {{CsSystemCode}}_PACKAGES | c:\{{MY_COMPANY_ROOT}}\{{CsSystemCode}}_ROOT%\packages |

### Source Repo
Create a new repo in your git provider (e.g. GitHub or GitLab or BitBucket) and clone it locally.

In the cloned repo folder on your machine run:

`cornerstone new`

Answer all the questions it asks to setup your new System

### Source Dynamo
Source Dynamo is a code automation tool to allow you to generate code so that your system is built quicker.

A licence for this is bundled with your Cornerstone Licence.

Ensure Source Dynamo is installed according to the wiki:

https:\\github.com\AdaptableApps\sourcedynamo-wiki.git

A folder in your `src` folder was created by the Cornerstone Cli for the Cornerstone code gen data spreadsheet:

```
%{{CsSystemCode}}_ROOT%\{{CsSystemCode}}.code.gen\Data
```

It also created the file `%CORNERSTONE_PUBLIC_ROOT%\codegen\{{CsSystemCode}}.code.gen.data_{{CsSystemCode}}_{{CsSystemVersion}}.xlsx`

Paste the file to your folder `%{{CsSystemCode}}_ROOT%\{{CsSystemCode}}.code.gen\Data\`

In the `%{{CsSystemCode}}_ROOT%\scripts` folder add a script called `sourcedynamo_codegen_{{CsSystemCode}}_release.bat` with the following text :

```
sourcedynamo action=codegen codegendatafile="%{{CsSystemCode}}_ROOT%\{{CsSystemCode}}.code.gen\Data\{CsSystemCode}.code.gen.data_{CsSystemCode}_{{CsSystemVersion}}.xlsx" productrootpath=%{CsSystemCode}_ROOT
```

Fill in the data in the file `%CORNERSTONE_PUBLIC_ROOT%\codegen\{{CsSystemCode}}}.code.gen.data_{{CsSystemCode}}_{{CsSystemVersion}}.xlsx`

Then you can run the code generator to generate all the code in your Cornerstone system's projects:

```
%{{CsSystemCode}}_ROOT%\scripts\sourcedynamo_codegen_{{CsSystemCode}}_release.bat
```
