## What you'll need:
1. A development environment that supports .NET 8. I use [Visual Studio Community](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022) which is a free download from Microsoft. If you choose C# and .net development types when installing, it will give you all the appropriate requirements. Other options exist, but I don't use them so you'd need to consult other documentation.
2. (Optional) The [Visual Studio Installer Projects Extension](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2022InstallerProjects) is needed if you want to build the installer. If you don't download it you might get some warnings about the setup project, but it is not necessary to just run the randomizer.
3. (Optional) A Git client. This is helpful, but not required to get the source.

## Procedure (For Visual Studio):
1. Download the source. You can do this from the main page by clicking the green "Code" button and then "Download Zip". Or, using a git client, clone from https://github.com/Ellendar/Z2Randomizer.git
2. Open the solution file: Z2Randomizer.sln
3. Set the startup project. On the top navigation, select the dropdown on either side of the green play button and set the project to start. Most of the time, this is going to be WinFormUI, which is the normal UI. Other projects to be documented later.
4. Press the green play button to start.