The following software are used for the creation of the game. Only the exact software with the version number should be used for development to avoid any conflicts and bugs.

## Software and Tools

### Unity

[Unity - Version: 2020.3.0f1](https://unity3d.com/unity/whats-new/2020.3.0)


### Code formatting

Visual Studio and VS Code are both compatiable code editors with Unity development. However I prefer the team to use VS Code over Visual Studio due to it's extensions and ease of use. Below are instructions on how to configure both.

### Visual Studio

1. Install [Visual Studio](https://visualstudio.microsoft.com/vs/mac/) (You could also select it to be included in the Unity Hub installation.)
(https://docs.microsoft.com/en-us/visualstudio/mac/editorconfig?view=vsmac-2019)
2. Enable `format on save` by following this [guide](https://docs.microsoft.com/en-us/visualstudio/mac/editor-behavior?view=vsmac-2019)

### VS Code

1. Install global Mono [https://www.mono-project.com/docs/getting-started/install/](https://www.mono-project.com/docs/getting-started/install/)
2. Install dot net framework (.NET 5.0 (recommended) [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)
3. Add these settings to VS Code workspace:

```
"omnisharp.enableEditorConfigSupport": true,
"omnisharp.enableMsBuildLoadProjectsOnDemand": true,
"csharp.referencesCodeLens.enabled": false,
"omnisharp.useGlobalMono": "always",
"editor.formatOnSave": true
```

4. Make sure Editor Config for VS Code is installed in your extensions.

(Make sure to open the C# project solution in Visual Studio in order for code completion to work in VS Code)

Now Unity autocomplete and formatting on save should work!

### Git

Make sure your have git installed and it is `2.17.2` or higher

We are also using git LFS to store large files, it means you must have it installed to pull the repo and get all files. So before you pull check the lfs install:

`git lfs install`

## Project setup

There is no setup involved in the process, you can just open the main folder in Unity.

### Cloning the repository

To install the repository locally follow these steps:

Run `git lfs clone https://github.com/mgonzalezbernaljam3/Asteroids_DOTS.git`
