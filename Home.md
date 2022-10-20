# Ucs Metadata Utility _documentation_
![](https://img.shields.io/static/v1?label=&message=Windows&color=blue)
![](https://img.shields.io/static/v1?label=&message=macOS&color=success)

## Requirements
You will have to install `ASP.NET Core Runtime 6.0.x` for your OS from <a href="https://dotnet.microsoft.com/en-us/download/dotnet/6.0">here</a>

## Installation
Download the zip file that contains the App, and uncompress it in a folder of your computer

<a href="https://github.com/J0rgeSerran0/UcsMetadataUtility/releases">![](https://img.shields.io/static/v1?label=&message=Releases&color=9cf)</a>

## Running UCS Metadata Utility
To run **UCS Metadata Utility** you can open a `Console Window` on ![](https://img.shields.io/static/v1?label=&message=Windows&color=blue), or a `Terminal Window` on ![](https://img.shields.io/static/v1?label=&message=macOS&color=success)

In the console or terminal window, go to the folder with the App, and inside of it, write the command

**`dotnet UcsMetadataUtility.dll`**

If executing the command you get the error `Unhandled exception. System.IO.IOException: Failed to bind to address http://127.0.0.1:5000: address already in use.` or similar, use a different port executing the command

Something like  **`dotnet UcsMetadataUtility.dll --urls=http://localhost:port`** where *port* is a different default port (5000), as for example *`dotnet UcsMetadataUtility.dll --urls=http://localhost:5004`*



