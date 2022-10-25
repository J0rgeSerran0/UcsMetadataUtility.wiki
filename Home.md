# Ucs Metadata Utility _documentation_
![](https://img.shields.io/static/v1?label=&message=Windows&color=blue)
![](https://img.shields.io/static/v1?label=&message=macOS&color=success)

<a href="https://drive.google.com/drive/folders/1dkTIZ-ZZAY9buNcQIN79PmuLy1fPNqUo" target="_blank">![UCS v8.1](https://img.shields.io/static/v1?label=UCS&nbsp;Version&nbsp;Supported&message=UCS&nbsp;v8.1&color=fcc632)</a>
<a href="https://github.com/J0rgeSerran0/UcsMetadataUtility/releases/tag/v1.1.0" target="_blank">![Last stable version](https://img.shields.io/static/v1?label=Last&nbsp;stable&nbsp;version&message=v1.1.0&color=2bf)</a>

## Requirements
You should install

> <a href="https://dotnet.microsoft.com/en-us/download/dotnet/6.0" target="_blank">![](https://img.shields.io/static/v1?label=&message=ASP.NET&nbsp;Core&nbsp;Runtime&nbsp;6.0.x&color=dfa)</a>

## Installation
Download the zip file that contains the App with the last version, and uncompress it in a folder of your computer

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

## Creating a batch file to run UCS Metadata Utility
Is possible to create a batch file to simplify the execution of _UCS Metadata Utility_

### Windows
* Create a **.bat** file and add the next content

```yaml
cd C:\UcsMetadataUtility\
start http://localhost:5000/
dotnet UcsMetadataUtility.dll 
```

> Note: change the path, or the port, as is explained in this document

### macOS
* Create a **.sh** file and add the next content

```yaml
#!/bin/bash
cd /UcsMetadataUtility/
open "http://localhost:5004/" 
dotnet UcsMetadataUtility.dll --urls=http://localhost:5004
```

> Note: change the path, or the port, as is explained in this document

## Settings for UCS Metadata Utility
UCS Metadata Utility has a settings file named ![](https://img.shields.io/static/v1?label=&message=appsettings.json&color=9cf)

You can edit this file to change some settings that the App uses, and other indirect feature is that you can change these values in runtime. To refresh the values, you will have to refresh the _Home_ page only

The JSON file has a content similar to the next one:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "UCSMetadata": {
    "FileNameText": "",
    "DescriptionText": "",
    "SeparatorBetweenFields": "_"
  }
}
```

Here, the relevant part is the next one:

```json
"UCSMetadata": {
  "FileNameText": "",
  "DescriptionText": "",
  "SeparatorBetweenFields": "_"
}
```

The explanation of each property here is:
* The **FileNameText** property is a text that will appear in the _File Name Metadata_ textbox each time that you decide to clean the File Name part, or refresh the **Home** page
* The **DescriptionText** property has the same effect that _FileNameText_ but for the _Description Metadata_ textbox
* The **SeparatorBetweenFields** property is used by the _File Name Metadata_ textbox when we want to copy the result to the clipboard, so if you decide use the character `_` and in the _File Name Metadata_ textbox, for a WAV file name, you have the text `Hello World` for example, you will copy to the clipboard the text `Hello_World.WAV`

## UCS Category List
**UCS Metadata Utility** loads dynamically a file named ![](https://img.shields.io/static/v1?label=&message=UCSCategoryList.csv&color=9cf). This is a `CSV` file with the UCS official content.

You can update, edit, add, replace, this file. **UCS Metadata Utility** will load in the startup always

## Little manual and screenshots
[Access here for more details](Little-manual-and-screenshots)
