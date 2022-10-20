# Ucs Metadata Utility _documentation_
![](https://img.shields.io/static/v1?label=&message=Windows&color=blue)
![](https://img.shields.io/static/v1?label=&message=macOS&color=success)

<a href="https://github.com/J0rgeSerran0/UcsMetadataUtility/releases/tag/v1.1.0" target="_blank">![Last stable version](https://img.shields.io/static/v1?label=Last&nbsp;stable&nbsp;version&message=v1.1.0&color=2bf)</a>

## Requirements
You should install

> <a href="https://dotnet.microsoft.com/en-us/download/dotnet/6.0" target="_blank">![](https://img.shields.io/static/v1?label=&message=ASP.NET&nbsp;Core&nbsp;Runtime&nbsp;6.0.x&color=dfa)</a>

## Installation
Download the zip file that contains the App of the last version, and uncompress it in a folder of your computer

> <a href="https://github.com/J0rgeSerran0/UcsMetadataUtility/releases">![](https://img.shields.io/static/v1?label=&message=Releases&color=9cf)</a>

## Running UCS Metadata Utility
To run **UCS Metadata Utility** you can open a

> ![](https://img.shields.io/static/v1?label=&message=Console&nbsp;Window&color=dfa) on ![](https://img.shields.io/static/v1?label=&message=Windows&color=blue)

or a 

> ![](https://img.shields.io/static/v1?label=&message=Terminal&nbsp;Window&color=dfa) on ![](https://img.shields.io/static/v1?label=&message=macOS&color=success)

In the console or terminal window, go to the folder with the App, and inside of it, write the command

> ![](https://img.shields.io/static/v1?label=&message=dotnet&nbsp;UcsMetadataUtility.dll&color=9cf)

If executing the command you get the error `Unhandled exception. System.IO.IOException: Failed to bind to address http://127.0.0.1:5000: address already in use.` or similar, use a different port executing the command

Something like ![](https://img.shields.io/static/v1?label=&message=dotnet&nbsp;UcsMetadataUtility.dll&nbsp;--urls=http://localhost:port&color=9cf) where *port* is a different default port (5000), as for example *`dotnet UcsMetadataUtility.dll --urls=http://localhost:5004`*



