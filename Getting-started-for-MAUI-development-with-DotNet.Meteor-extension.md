- [Prerequisites](#prerequisites)
- [Environment Setup](#environment-setup)
	- [To Develop WinUI Applications](#to-develop-winui-applications)
	- [To Develop MacOS/iOS Applications](#to-develop-macosios-applications)
	- [To Develop Android Applications](#to-develop-android-applications)
- [Create a MAUI Application](#create-a-maui-application)

## Prerequisites

The [latest .NET version](https://dotnet.microsoft.com/en-us/download). Please refer to the [.NET installation guide](https://learn.microsoft.com/en-us/dotnet/core/install) if you faced any issues.

Afer installing, run the `dotnet --version` command in terminal to make sure that everything is installed correctly:

```
> dotnet --version
7.0.102
```

[Mono Runtime](https://www.mono-project.com/download/stable/).
Afer installing, run the `mono --version` command in terminal to make sure that everything is installed correctly:

```
> mono --version
Mono JIT compiler version 6.12.0.188 (2020-02/ca8abcb6bc4 Thu Oct 13 14:26:22 EDT 2022)
Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com
```

## Environment Setup
### Develop WinUI Applications

1. In the Windows command line, call the following command to install the `maui-windows` workload:

	```
	> dotnet workload install maui-windows
	```

2. Now you can [create a MAUI application](#create-a-maui-application).

### Develop MacOS/iOS Applications

1. Install [XCode](https://apps.apple.com/us/app/xcode/id497799835).
2. Install the required workload:
   * Run the following terminal command if you develop MacOS applications (**mac-catalyst**):
   
	```
	> sudo dotnet workload install maui-maccatalyst
	```


   * Run the following terminal command if you develop **iOS** workload:
	
	```
	> sudo dotnet workload install maui-ios
	```

3. [Create your MAUI application](#create-a-maui-application).

### Develop Android Applications

1. Install the [Java Runtime Environment](https://learn.microsoft.com/en-us/java/openjdk/download).
2. Install the Android SDK. The easiest way to install it, is install the [Android Studio](https://developer.android.com/studio). To install the Android SDK only, use the [commandline-tools](https://developer.android.com/studio/command-line).
3. To test your application on Android Emulator, create a [Android Virtual Device (AVD)](https://developer.android.com/studio/run/managing-avds). 
4. Call the following command to install a .NET MAUI Android development workload:
   * Windows
		```
		> dotnet workload install maui-android
		```
	* MacOS/Linux
		```
		> sudo dotnet workload install maui-android
		```
5. [Create your MAUI application](#create-a-maui-application).

## Create a MAUI Application

1. Create a folder.
2. Navigate to that folder in terminal.
3. Call the `dotnet new maui` command to create an application.
4. *Optional Step*. Open the folder in VSCode and remove unnecessary platfroms from the `.csproj` file:
	```xml
	<Project Sdk="Microsoft.NET.Sdk">
		<PropertyGroup>
			<!-- Remove unused platforms -->
			<TargetFrameworks>net7.0-android;net7.0-ios</TargetFrameworks>
			
			...

			<!-- Remove unused os versions -->
			<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">11.0</SupportedOSPlatformVersion>
			<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'android'">21.0</SupportedOSPlatformVersion>
		</PropertyGroup>
	```
5. *Optional Step*. Remove unnecessary platforms from the project's `Platforms` folder.
6. Sweet! Now you can [run the application](https://github.com/JaneySprings/DotNet.Meteor/blob/main/README.md) or [customize run tasks](Predefined-task-customization.md).