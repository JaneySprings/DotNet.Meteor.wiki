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

## Environment Setup
### To Develop WinUI Applications

1. In the Windows command line, call the following command to install the `maui-windows` workload:

	```
	> dotnet workload install maui-windows
	```

2. Now you can [create a MAUI application](#create-a-maui-application).

### To Develop MacOS/iOS Applications

1. Install [XCode](https://apps.apple.com/us/app/xcode/id497799835).
2. If you want to develop MacOS applications (mac-catalyst), run the following terminal command:
   
	```
	> sudo dotnet workload install maui-maccatalyst
	```

	*or*

	Run the following terminal command to install the iOS workload:
	
	```
	> sudo dotnet workload install maui-ios
	```

3. Now you can [create a MAUI application](#create-a-maui-application).

### To Develop Android Applications

1. Install the [Java Runtime Environment](https://learn.microsoft.com/en-us/java/openjdk/download)
2. Install the Android SDK. The easiest way to install it, is install the [Android Studio](https://developer.android.com/studio). If you want to install only the Android SDK, use the [commandline-tools](https://developer.android.com/studio/command-line).
3. To test your application on Android Emulator, create a [Android Virtual Device (AVD)](https://developer.android.com/studio/run/managing-avds). 
4. Call the following command to install workload for .NET MAUI Android development:
   * Windows
		```
		> dotnet workload install maui-android
		```
	* MacOS/Linux
		```
		> sudo dotnet workload install maui-android
		```
5. Now you can [create a MAUI application](#create-a-maui-application).

## Create a MAUI Application

1. Create a folder.
2. Navigate to that folder in tarminal.
3. Call the `dotnet new maui` command to create an application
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
6. Sweet! Now you can [run the application](https://github.com/JaneySprings/DotNet.Meteor/blob/main/README.md) or [customze run tasks](Predefined-task-customization.md).