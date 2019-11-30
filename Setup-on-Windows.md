## Prerequisites

* Cloned source code (for example see [Setup GitHub Desktop](https://github.com/braunau-mobil/velo-basar/wiki/Setup-GitHub-Desktop/_edit) for how to clone it with GitHub Desktop)
* .NET Core 2.2 SDK 2.2.207
* PostgreSQL Server 12

### Installing .NET Core 2.2 SDK 2.2.207
1. Download the installer from [here](https://dotnet.microsoft.com/download/dotnet-core/thank-you/sdk-2.2.207-windows-x64-installer)
2. Run installer
3. Wait for installation to finish

### Installing  PostgreSQL Server 12
1. Dowload the installer from [here](https://www.enterprisedb.com/thank-you-downloading-postgresql?anid=1257093)
2. Run installer
3. Leave the installation directory as it is
4. On Select Components uncheck everything except "PosgreSQL Server" and "Command Line Tools"
5. Leave the data directory as it is
6. Password for the superuser should be "root"
7. Port should be "5432"
8. Leave Locale to Default locale
9. Wait for installation to finish

## Run
1. Open the repository directory in windows explorer
2. Go to the scripts directory
3. Run the runLocalRelease.bat
4. The application is now built and started, this can take a while
5. When its done, it looks like this. The URL of the website is the text in the red box:
![cmd_l2QFregAeK](https://user-images.githubusercontent.com/11078891/69904019-a230f000-13a1-11ea-96bc-d9c9bff40dff.png)
6. Open the project URL in a browser of your choice
7. Maybe your browser buggs you about the certificate, you can trust it
8. Have fun