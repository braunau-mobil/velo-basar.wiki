## Raspberry setup
All the commands have to be executed on the Raspberry (for example via ssh)

### PostgreSQL

1. Install with:

`sudo apt install postgresql libpq-dev postgresql-client 
postgresql-client-common -y`

2. Switch to the postgres user

`sudo su postgres`

3. Create a new user

`createuser pi -P --interactive`

### .NET Core

1. Download the dotnet core runtime for ARM32 - [link](https://dotnet.microsoft.com/download/dotnet-core/2.2)

`curl -o <URL>`

2. Create installation directory for .NET Core

`sudo mkdir /opt/dotnet`

3. Copy the runtime files to installation directory

`sudo tar -zxf ./aspnetcore-runtime-2.2.7-linux-arm.tar.gz -C /opt/dotnet`

4. Create a symlink in the bin for the dotnet command

`sudo ln -s /opt/dotnet/dotnet /usr/local/bin`

5. Test if it worked

`dotnet --info`

## velo-basar bulid & deployment
All commands have to be executed on a development machine with installed .NET Core SDK.

1. Build

`cd <repository root>`

`dotnet clean`

`dotnet restore`

`dotnet build`

`dotnet publish . -r linux-arm`

2. Deploy to Raspberry

`scp -r ./src/BraunauMobil.VeloBasar/bin/Debug/netcoreapp2.2/linux-arm/publish/* <user>@<host>:<target_directory_on_rapsberry>`

## Run
Back on the Raspberry change into the target_directory_on_rapsberry and execute the following command to launch the application. The --urls parameter is that the application can also be called via other URLs than localhost.

`dotnet ./BraunauMobil.VeloBasar.dll --urls http://*:5000`