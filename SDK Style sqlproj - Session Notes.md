# SDK Style SQL Project - ADNUG

A quick reference sheet with commands to get yourself up and running with the SDK Style SQL Projects.

## Command Reference

### Setup

Install Templates

``` bash
dotnet new install Microsoft.Build.Sql.Templates
```

Install SQL Package (needed for deployments)

``` bash
dotnet tool install -g Microsoft.SqlPackage
```

Creating a new SDK Style sqlproj file

``` bash
dotnet new sqlproj
```

### Sample Tables

A few simple tables for the demo

``` sql
CREATE TABLE [dbo].[MyUserTable]
(
    [Id] BIGINT NOT NULL IDENTITY(1,1),
    [Name] NVARCHAR(250) NOT NULL,

    CONSTRAINT [PK_MyUserTable] PRIMARY KEY CLUSTERED ([Id])
);
```

``` sql
CREATE TABLE [dbo].[MyDataTable]
(
    [Id] BIGINT NOT NULL IDENTITY(1,1),
    [MyUserTableId] BIGINT NOT NULL,
    [MyDataTypeTableId] BIGINT NOT NULL,
    [SomeData] NVARCHAR(250) NOT NULL,
    [SomeOtherData] NVARCHAR(MAX) NOT NULL,

    CONSTRAINT [PK_MyDataTable] PRIMARY KEY CLUSTERED ([Id]),
    CONSTRAINT [FK_MyDataTable_MyUserTable] FOREIGN KEY ([MyUserTableId]) REFERENCES [MyUserTable]([Id]),
    CONSTRAINT [FK_MyDataTable_MyDataTypeTable] FOREIGN KEY ([MyDataTypeTableId]) REFERENCES [MyDataTypeTable]([Id])
);
```

``` sql
CREATE TABLE [dbo].[MyDataTypeTable]
(
    [Id] BIGINT NOT NULL IDENTITY(1,1),
    [Type] NVARCHAR(250) NOT NULL,

    CONSTRAINT [PK_MyDataTypeTable] PRIMARY KEY CLUSTERED ([Id])
);
```

### Building Project

You can use the dotnet CLI as normal with

``` bash
dotnet build
```

or

``` bash
dotnet publish
```

Normal flags also apply:

``` bash
dotnet publish -c Release
```

These generate a dacpac file that can then be deployed.

### Publishing Project

Note: You need SQL Package installed for this method of publishing. See setup.

```bash
SqlPackage /Action:Publish /SourceFile:EmptyProject.dacpac /TargetConnectionString:"Server={myDatabaseServer};Database={myDatabaseName};Trusted_Connection=True;TrustServerCertificate=True;Timeout=180;ConnectRetryCount=3;ConnectRetryInterval=10"
```

### Static Data Management

Can add Post & Pre Deploy scripts to the database.

In the sqlproj file.

``` xml
  <ItemGroup>
    <PostDeploy Include="Data/*.sql" />
  </ItemGroup>
```

A sample data population script

```sql
DECLARE @TEMP TABLE
(
    [Id] BIGINT NOT NULL PRIMARY KEY,
    [Name] NVARCHAR(250) NOT NULL
);

INSERT INTO @TEMP
    ([Id], [Name])
VALUES
    (1, 'Public'),
    (2, 'AI Generated'),
    (3, 'Sensitive');

SET IDENTITY_INSERT [MyDataTypeTable] ON

MERGE dbo.[MyDataTypeTable] as target
USING @TEMP AS source
ON (target.Id = source.Id)

WHEN MATCHED THEN
    UPDATE SET
    [Name] = Source.[Name]
WHEN NOT MATCHED THEN
    INSERT
        ([Id], 
        [Name])
    VALUES
       (source.[Id], 
       source.[Name]);

SET IDENTITY_INSERT [MyDataTypeTable] OFF

GO
```

## Visual Studio Support

Visual Studio support still isn't here for this yet, it is only available in preview.

### Quick sln reference

Create a solution

``` bash
dotnet new sln
```

Attach to solution

``` bash
dotnet sln add .\EmptyProject\EmptyProject.sqlproj
```

### Some workarounds for editing in Visual Studio

Explicitly add the tables to the build.

``` xml
  <ItemGroup>
    <Build Include="Tables/**/*.sql" />
  </ItemGroup>
```

This alone will cause the tables to all be added twice.
You also need to disable the implicit table matching like so.

``` xml
    <EnableDefaultSqlItems>False</EnableDefaultSqlItems>
```

### Short-cutting local deployment

Set parameters to control automation and default values

``` xml
  <PropertyGroup>
    <performDeploy Condition="'$(performDeploy)' == '' ">false</performDeploy>
    <sqlServer Condition="'$(sqlServer)' == '' ">(local)</sqlServer>
    <sqlDatabase Condition="'$(sqlDatabase)' == '' ">EmptyProject</sqlDatabase>
    <sqlConnectionString Condition="'$(sqlConnectionString)' == '' ">Server=$(sqlServer);Database=$(sqlDatabase);Trusted_Connection=True;TrustServerCertificate=True;Timeout=180;ConnectRetryCount=3;ConnectRetryInterval=10</sqlConnectionString>
  </PropertyGroup>
```

Add a post-publish step to automate the deployment.

``` xml
  <Target Name="DeployDatabase" Condition="$(performDeploy)" AfterTargets="Publish">
    <Exec ConsoleToMsBuild="true" Outputs="ConsoleOutput" WorkingDirectory="$(OutDir)" Command="sqlpackage /Action:Publish /SourceFile:EmptyProject.dacpac /targetconnectionstring:$(sqlConnectionString)">
      <Output TaskParameter="ConsoleOutput" PropertyName="Outputs" />
    </Exec>
  </Target>
```

So long as the user installs SQL Package, this then allows deployment using:

```bash
dotnet publish -p:performDeploy=true
```

or the following if you need to override default server/database values

```bash
dotnet publish -p:performDeploy=true -p:sqlServer="{myCustomDatabaseServer}" -p:sqlDatabase="{myCustomDatabaseName}"
```

or with a full connection string if you need specific auth or to deploy to a remote DB. Remember to escape semicolons as %3B.

```bash
dotnet publish -p:performDeploy=true -p:sqlConnectionString="{myConnectionString}"
```

### Scripting from an existing database

If you have an existing database that you want to manage this way, you can create extract the schema.

``` bash
sqlpackage /action:extract /targetFile:{MyDatabase} /sourceconnectionstring:"Server={myDatabaseServer};Database={myDatabaseName};Trusted_Connection=True;TrustServerCertificate=True;Timeout=180;ConnectRetryCount=3;ConnectRetryInterval=10" /p:ExtractTarget=SchemaObjectType
```

Then create and start using a SDK style SQL Project around it.

``` bash
cd {MyDatabase} 
dotnet new sqlproj 
dotnet build 
SqlPackage /Action:Publish /SourceFile:bin/Debug/{MyDatabase}.dacpac /TargetConnectionString:"Server={myDatabaseServer};Database={myDatabaseName};Trusted_Connection=True;TrustServerCertificate=True;Timeout=180;ConnectRetryCount=3;ConnectRetryInterval=10"
```

You can then go and do any cleanup desired, and add in any required static data management. This will not do pre/post deploy stages - Table schema only.

### Enable Snapshot Isolation

``` xml
  <AllowSnapshotIsolation>True</AllowSnapshotIsolation>
```

## Useful Links

- [Valid Target Platforms (and other reference)](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/target-platform?view=sql-server-ver17&pivots=sq1-command-line)
- [Available Project Properties](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/project-properties?view=sql-server-ver17)
- [SqlPackage Docs](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage)
- [Migration guide from classic to SDK Style](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/howto/convert-original-sql-project?view=sql-server-ver16&pivots=sq1-command-line)
- [GA announcement and summary](https://techcommunity.microsoft.com/blog/azuresqlblog/the-microsoft-build-sql-project-sdk-is-now-generally-available/4392063)
- [SDK nuget page](https://www.nuget.org/packages/Microsoft.build.sql)
- [version 2 preview - SQL Server 2025 support](https://github.com/microsoft/DacFx/blob/main/release-notes/Microsoft.Build.Sql/2.0.0-preview.1.md)