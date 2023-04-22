For this application and its third-party components to work correctly, you must need the following minimum requirements:
* OS: **Windows 7 or newer**
* .NET Frameworks:
  * **.NET 2.0** (needed for libWiiSharp)
  * **.NET 4.7.2** (needed for ccf-tools)
* Required by HowardC Tools:
  * **ActiveX Control Pad**
    * [Setup here](http://download.microsoft.com/download/activexcontrolpad/install/4.0.0.950/win98mexp/en-us/setuppad.exe), run in Windows XP (SP3) compatibility mode
  * **comdlg32.ocx**, **comctl32.ocx** and **mscomctl.ocx**
    * Download these files, then register them using regsvr32.

Additionally, you will also need to supply WAD files that can be stored within the applications's bases folder.

Once you have installed the relevant frameworks and components listed, open FriishProduce and select a platform. On the next page, click the "+" button and search for a WAD. If it is supported by the current version of the database (check the "{FriishProduce folder}/bases/database.xml" for what is currently available), then the WAD file will be copied to the bases folder.

Proceed to **[Injection](https://github.com/CatmanFan/FriishProduce/wiki/Injection/)**