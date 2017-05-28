> Page Index  
* [Download](https://github.com/nlgzrgn/NFSMWExOpts/wiki/Getting-Started#download)
* [Installation](https://github.com/nlgzrgn/NFSMWExOpts/wiki/Getting-Started#installation)
* [Building from Source Code](https://github.com/nlgzrgn/NFSMWExOpts/wiki/Getting-Started#building-from-source-code)
* [Troubleshooting](https://github.com/nlgzrgn/NFSMWExOpts/wiki/Getting-Started#troubleshooting)

***

## Download
You can download the latest build of NFS Most Wanted Extra Options from [Releases](https://www.github.com/nlgzrgn/NFSMWExOpts/releases) page.  
> Scroll the page to see older releases.  

> Extra Options mods are open source. You can always review or download the source code from [here](https://www.github.com/nlgzrgn/NFSMWExOpts).

You can also download it from [MEGA](https://mega.nz/#!VYAy0ADJ!-XsU0Ld9tOApb9B7GeLCxhfGrljewj7LHWNSBLG0rYs).

***

## Installation
Before installation, make sure that you're using [v1.3 RELOADED speed.exe](https://mega.nz/#!9IQnAa7Q!BclF3JK6-ZX4mxtWlz9IMp3cJT5oGuE8MPN13y50AX8) (5,75 MB (6.029.312 bytes)).  
If you're still on v1.2, upgrade your game to [v1.3](https://mega.nz/#!9chmRD4Q!1jSjN90rFirD_EHOBfrtlFpPwyQnFXR77JvifJSx4AY).  

You can now install **Extra Options** by following these steps below:

1) Extract the archive anywhere.
![Just drag & drop the archive contents.](https://puu.sh/vAX9S/65dbff6455.png)  

2) Open **Main Files** folder and select everything.
![Select scripts folder and dinput8.dll](https://puu.sh/vAXgg/a7c336b526.png)  

3) Copy these files into your game installation directory.
![Copy them into main folder.](https://puu.sh/vAXos/6434587627.png)  
> _Tip:_ Default installation directory is `C:\Program Files (x86)\EA GAMES\Need for Speed Most Wanted\`.  

4) _(Optional)_ Tweak the `scripts\NFSMWExtraOptionsSettings.ini` file. This is the main config file for Extra Options.
![You can edit NFSMWExtraOptionsSettings.ini file as you like.](https://puu.sh/vAY01/634ccf91c5.png)  

5) Run your game as usual. If everything is correct, Extra Options will attach itself into your game.  

6) That's it!  

***

## Building from Source Code

1) Visit the [GitHub Repository](https://www.github.com/nlgzrgn/NFSMWExOpts) of NFSMW Extra Options.  
![GitHub Repository of NFSMW Extra Options](https://puu.sh/w3pnX/4217ad2885.png)  

2) Tap (click) the green **Clone or Download** button. It will open a pop-up. Select **Download ZIP** from there or [clone](https://help.github.com/articles/cloning-a-repository/) it using Git Bash.  
![Clone or Download popup](https://puu.sh/w3pH6/320806b0ea.png)  

> If you downloaded a ZIP file, extract it to anywhere.  
![Downloaded source code](https://puu.sh/w3pjo/5cf2bc1910.png)  
![Extracted archive](https://puu.sh/w3pjx/310a62dd94.png)  

3) Enter **NFSMWExtraOptions** folder and double tap (click) the **NFSMWExtraOptions.sln** file to open it via Visual Studio.
![sln file to open with VS](https://puu.sh/w3pju/ff318cf5c4.png)  
> _Note:_ This solution is for Visual Studio 2015. To use it on other versions, check [https://msdn.microsoft.com/en-us/library/ff770576.aspx](Platform Toolset) setting out or try _something else._  

4) If you want to see the source code, double tap (click) the **NFSMWExtraOptions** (or tap (click) the triangle next to it) from Solution Explorer at right side to open the file list. Locate **dllmain.cpp** here and double tap (click) to see its contents.
![Source Code is opened in Visual Studio](https://puu.sh/w3qbV/7abe63df57.png)  

5) Build the code by holding (right clicking) the **NFSMWExtraOptions** from Solution Explorer and selecting **Build**.  
![Build Solution](https://puu.sh/w3puL/d6ff7c4b69.png)  

> _Note:_ Make sure you're building in Release - Win32 mode. If not, you can change it from the toolbar under the menu bar.  
![Toolbar](https://puu.sh/w3pq4/26c745f7ce.png)  

6) Check the **Output** panel out to see if your build is succeeded or not.
![Successful Build](https://puu.sh/w3pqB/8b4cae3fb5.png)  

> _Note:_ If your build is failed, you will see errors there. Check your code.  

> _Note 2:_ It will also tell you where your .asi is built.  

7) Locate your .asi file by holding (right clicking) the **NFSMWExtraOptions** from Solution Explorer and selecting **Open Folder in File Explorer**.
![Locate .asi file](https://puu.sh/w3pt8/e03e16388e.png)  

Then, follow this path: "Release\NFSMWExtraOptions\scripts".  
![.asi is here](https://puu.sh/w3pAb/958b42d2dc.png)  

Also, locate the default **NFSMWExtraOptionsSettings.ini**, which you can find in the main folder of the code you've downloaded or cloned.
![Extracted archive](https://puu.sh/w3pjx/310a62dd94.png)  

8) Copy these 2 files into your "(game installation directory)\scripts" folder. If you don't have a scripts folder, create one.
![Copy them into scripts folder.](https://puu.sh/w3qFv/cbf067f05c.png)  
> _Tip:_ Default installation directory is `C:\Program Files (x86)\EA GAMES\Need for Speed Most Wanted\`.  

9) Download [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases) by ThirteenAG.
![Download the latest release](https://puu.sh/w3ptt/76631ae3b8.png)  
> Tap (click) the **Ultimate-ASI-Loader.zip** from Downloads section of the latest release.  

10) Locate **dinput8.dll** in the archive and extract it into your game installation folder.
![dinput8.dll](https://puu.sh/w3pCG/8072d71afe.png)  

11) Continue from Step 4 of the [Installation](https://github.com/nlgzrgn/NFSMWExOpts/wiki/Getting-Started#installation) section.  

12) That's it!  

***

## Troubleshooting
+ I get **This .exe is not supported** error when I run the game.  
_Solution:_ You are using an unsupported version of the game. See [Installation](#installation) section to upgrade your game and get the supported executable.

+ My game crashes to desktop with ExOpts. When I remove it, the game works fine.  
_Solution 1:_ Try renaming dinput8.dll as [one of these](https://github.com/ThirteenAG/Ultimate-ASI-Loader#description).  
_Solution 2:_ Try running the game as administrator.  
_Solution 3:_ Your executable may be corrupted. See [Installation](#installation) section to get a fresh one.

+ I cannot save `scripts\NFSMWExtraOptionsSettings.ini`. I get **Access denied.** error.  
_Solution 1:_ [Take ownership](http://winaero.com/blog/how-to-take-ownership-and-get-full-access-to-files-and-folders-in-windows-10/) of your game folder.  
_Solution 2:_ Copy the file to your Desktop. Edit it there and copy it back.

+ I changed some settings from `scripts\NFSMWExtraOptionsSettings.ini` but it didn't change anything in game.  
_Solution 1:_ [Take ownership](http://winaero.com/blog/how-to-take-ownership-and-get-full-access-to-files-and-folders-in-windows-10/) of your game folder.  
_Solution 2:_ Try running the game as administrator.
