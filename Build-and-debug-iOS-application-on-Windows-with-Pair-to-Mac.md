## Prerequisites

### Apple Devices app
Install [Apple Devices](https://apps.microsoft.com/detail/9np83lwlpz9k?hl=en-US&gl=US) app from Microsoft Store. This app is used like a driver to connect iOS devices to Windows with debugging support. Run the app and connect your device to Windows via USB cable. Check your device for a prompt to trust the computer and select "Trust". If everything is set up correctly, you should see your device in the list of connected devices in the Apple devices app.

![image](https://github.com/user-attachments/assets/743f508f-4901-4b4a-b156-7575c45c6b92)
If you have any issues with connecting your device to Windows, try to restart your PC.

### .NET SDK versions
Ensure that the Mac machine contains the same version of the **.NET SDK** that is used in the Windows machine. For example:

Windows machine:
```
> dotnet --version
8.0.403
```

Mac machine:
```
$ dotnet --list-sdks
9.0.100 [/usr/share/dotnet/sdk]
8.0.403 [/usr/share/dotnet/sdk] ;This is the same version as in the Windows machine
8.0.303 [/usr/share/dotnet/sdk]
```

If the Mac machine doesn't contain the same version of the **.NET SDK** as the Windows machine, you will see the `ILINK` error messages.
