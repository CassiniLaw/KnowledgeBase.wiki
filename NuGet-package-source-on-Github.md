 # Sanjel's NuGet package source on Github

A nuget package source is a location where NuGet packages are hosted. Private packages like PrintingLibrary or SanjelData libs are hosted on GitHub. 

## Creating PAT (personal access token) to read/write packages

In your GitHub account go to 

> Settings
> https://github.com/settings/profile

> Developer Settings 
>  ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252546361-74ddbc75-7655-4c89-8b25-797f56cc8603.png)

> Personal access tokens 
> Tokens (classic)
> ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252547144-a27aee0d-f5ed-4428-9a52-408e8c3f1582.png)

> Generate new token (classic) 
> ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252548619-45c8ef50-1cd9-43f6-a6be-27127f0f5783.png)


> Set name, desired expiration and select write:packages -> read:packages 
> ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252548766-8e40c992-0b0c-4fc4-87b8-84cd01e23eae.png)

> Click on Generate Token at the bottom 
> Copy and save your new token (if you lose it, you have to create a new one)
> ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252548916-677da807-9cb9-4890-bbb5-44015b36331f.png)



## Configuring Sanjel GitHub package source

### Configure nuget.exe
In order to have access on every location is recommended to configure nuget application on your environment PATH.

> Open Environment variables
> ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252549295-1f27ebac-0d6f-42b8-8ebe-fb838c5ee251.png)

> Either System or User, click on Path and Edit
> ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252549447-6602fb32-4af8-417d-ae12-294feba72e09.png)


> Click on New and add the folder path where nuget.exe is located.
> ![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252549531-714aac44-d81a-4588-b4bf-05fca7809018.png)
![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252549713-b9c195f2-15cf-4a65-aaf2-42bae00f306a.png)

You can download the latest version of nuget from the following link:
[Nuget download page](https://www.nuget.org/downloads)

*Once you have done the steps above in a terminal (cmd, powershell)*
Run the following command to add the package source

Replace GITHUB_USER with your GitHub user
Replace PERSONAL_ACCESS_TOKEN  with the PAT created in a step above

`dotnet nuget add source --username GITHUB_USER --password PERSONAL_ACCESS_TOKEN --store-password-in-clear-text --name SanjelGitHub "https://nuget.pkg.github.com/Sanjel-Energy-Services/index.json"`


### Browsing the packages
Open a Visual Studio application (restart if it was opened) and open a Solution, 
> Open Manage Nuget Packages and Select package source 

![image](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/252549824-9cbdf6d4-c5ce-4294-9b0a-6bd14d5a66b8.png)

You can browse and manage all the packages in that source.


## Push / update a package

After you make changes to your project, update the package version following this guide:
[Nuget versioning](https://learn.microsoft.com/en-us/nuget/concepts/package-versioning#version-basics)

*Run the following command in a terminal (cmd, powershell):*
Replace PACKAGE_SOURCE with the package source name in the step above
Replace PACKAGE_NAME1.0.1 with the package name with the version wanted
Replace PERSONAL_ACCESS_TOKEN token generated in the step above

`dotnet nuget push -s PACKAGE_SOURCE  PACKAGE_NAME1.0.1.nupkg --api-key PERSONAL_ACCESS_TOKEN`

###  You can manage packages on GitHub using the following link:

[Manage packages](https://github.com/orgs/Sanjel-Energy-Services/packages)


## Configure CommonLib NuGet Local source   (ARCHIVE. just for reference this step is not necessary)

In Visual Studio Open Tools -> Nuget Package Manager -> Package Sources

- Add New source (+), set a Name and add the path of eServiceMDM\CommonLib, click Update and OK
  ![](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/264985577-27cb54f0-bbf7-44a6-8c48-72d66e78478e.png)

- Your CommonLib should have 3rd Party nuget packages

  ![](https://github-production-user-asset-6210df.s3.amazonaws.com/31224786/264964731-2ce04ede-d6a5-430b-9605-5c1f1d5e626b.png)
