![Cornerstone Low-Code Framework Wiki](https://www.adaptableapps.net/images/Cornerstone_Logo_v6_White_On_Black.svg)
  
## Setup Linux for development

### Getting started

Development of systems built on Cornerstone is supported on macOS, Linux and Windows 10 operating systems.

Cornerstone is primarily built on the dotnet framework, which allows a Cornerstone built system to target all end-user major operating systems either through native and wasm apps, or in the case of linux wasm only.

**Note:**

- See below for detailed compatibility, as not all platforms projects can be built on all operating systems due to restrictions in the build tools that are beyond our control
- Please ensure all files you create are encoded as `UTF-8` and `LF` line endings for cross platform compatibility.

### Supported Build/Debug Targets on Linux:
- AspNetCore Web API
- AspNetCore Blazor Server
- AspNetCore Blazor WebAssembly (WASM)
- MAUI (coming soon):
- - Android

### Dotnet SDK:
#### **Latest dotnet 6 LTS OR 7 SDK must be installed:**

### Latest dotnet installed:
- `net6.0 LTS`:
    * https://dotnet.microsoft.com/en-us/download/dotnet/6.0
    * Ensure to update the workloads after installing by running in your terminal:
        - `dotnet workload install macos`
        - `dotnet workload install wasm-tools`
        - `dotnet workload install maui`
- or `net7.0`:
    * https://dotnet.microsoft.com/en-us/download/dotnet/7.0

### Git

Ensure the git cli is installed for your chosen development operating system:
* https://github.com/git-guides/install-gitS

### IDE's:
- Rider Ide (Highly recommended for productivity):
    * https://www.jetbrains.com/rider/download/
    * Recommend using the **Toolbox** app to install and manage Rider
    * **Recommended Plugins:**
        * PlantUML
        * Github Co-Pilot
- Visual Studio Code (vscode):
    * https://code.visualstudio.com/download
    * **Recommended Extensions:**
        * PlantUML

### Environment Variables
You will need to set the following initial environment variables in your macOS **.bashrc** or **.zshrc** file:
`export DEV_HOME=$HOME/code
export AA_ROOT=$DEV_HOME/aa
export CORNERSTONE_PUBLIC_ROOT=$AA_ROOT/cornerstone`

Source your **.bashrc** or **.zshrc** file to make the environment variables available in your current terminal session:
`source ~/.bashrc`
or
`source ~/.zshrc`

###Cornerstone SDK:
Then clone this git repo into `$AA_ROOT` :
https://github.com/AdaptableApps/cornerstone.git

### IDE's:
Rider Ide (Highly recommended for productivity):
https://www.jetbrains.com/rider/download/
Recommend using the **Toolbox** app to install and manage Rider

### Miscellaneous:
Konsole terminal (Highly recommended for productivity):
https://konsole.kde.org/download.html (free version is fine)

Postman API tool (Highly recommended for productivity):
https://www.postman.com (free version is fine)
