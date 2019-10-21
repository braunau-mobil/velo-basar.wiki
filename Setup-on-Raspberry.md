## Postgres

1. Install with:

`sudo apt install postgresql libpq-dev postgresql-client 
postgresql-client-common -y`

2. Switch to the postgres user

`sudo su postgres`

3. Create a new user

`createuser pi -P --interactive`

## .NET Core

1. Download the dotnet core runtime for ARM32 - [link](https://dotnet.microsoft.com/download/dotnet-core/2.2)

`url -o <URL>`

2. Create installation directory for .NET Core

`sudo mkdir /opt/dotnet`

3. Copy the runtime files to installation directory

`sudo tar -zxf ./aspnetcore-runtime-2.2.7-linux-arm.tar.gz -C /opt/dotnet`

4. Create a symlink in the bin for the dotnet command

`sudo ln -s /opt/dotnet/dotnet /usr/local/bin`

5. Test if it worked

`dotnet --info`
