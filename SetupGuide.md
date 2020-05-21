# Hit Counter Manager - Setup Guide

Here you can find all the setup instructions that I have tested and were working for me.  
> Note: I'm working with _Chrome_, _IE11_ and _OBS Studio_ most of the time during development, therefore those should always work.
If you have still trouble, please also have a look at the FAQ at the bottom.

Jump directly to..
* [OBS Studio](#OBS-Studio)
* [SLOBS](#Streamlabs-OBS)
* [OBS](#Open-Broadcaster-Software)
* [Twitch Studio](#Twitch-Studio)
* [FAQ](#FAQ)

# Broadcasting Software

## OBS Studio

### Version with _Local File_ checkbox

* Add a **Browser** to your scene
* Check the **Local file** checkbox
* At **Lokal File** enter the [design file path](#What-is-my-design-file-path)

<p align="center"><a href="https://github.com/topeterk/HitCounterManager/wiki/Images/Setup_OBSStudio_25.0.8.png"><img src="https://github.com/topeterk/HitCounterManager/wiki/Images/Setup_OBSStudio_25.0.8.png" alt="Example" width="700px"/></a></p>  

### Old version not having the _Local File_ checkbox

* Add a **Browser Source** to your scene
* At **URL** enter the [design file path](#What-is-my-design-file-path) including this prefix: **http://absolute/**
> Example: _http://absolute/C:/Users/Peter K/Documents/HitCounterManager/Designs/HitCounterGui.html_

## Streamlabs OBS

* Add a **Browser Source** to your scene
* Check the **Local file** checkbox
* At **Lokal File** enter the [design file path](#What-is-my-design-file-path)
> Note: It was tested with some beta versions up to 0.21.2, so the instruction _may_ change in newer versions.

<p align="center"><a href="https://github.com/topeterk/HitCounterManager/wiki/Images/Setup_SLOBS_0.21.2.png"><img src="https://github.com/topeterk/HitCounterManager/wiki/Images/Setup_SLOBS_0.21.2.png" alt="Example" width="700px"/></a></p>  

## Open Broadcaster Software

> Note: This is for the old _OBS_, it is **not** about _OBS Studio_ !

* Add a **CLR Browser** to your scene
* The opacity can be set to 100% because the background will be rendered transparent, so no color-keying is required.
* At **URL** enter the [design file path](#What-is-my-design-file-path)
* If you experience troubles with the rendering of the HTML file (flickering or misplacement), try removing the CSS overrides of the CLR Brower instance.
* When no data is displayed, there could be a problem with the cross-domain security settings. This is because the HTMLs are rendered via file:// protocol instead of http://, so maybe you need to change some deeper settings of the CLR browser under _OBS -> Settings -> Browser -> Instance -> ..._
    * FileAccessFromFilesUrls (Set to **Enabled**)
    * UniversialAccessFromFilesUrls (Set to **Enabled**, _but should also work when disabled_)
    * WebSecurity (Set to **Disabled**, _but should also work when enabled_)

<p align="center"><a href="https://github.com/topeterk/HitCounterManager/wiki/Images/Setup_OBS_0.659b.png"><img src="https://github.com/topeterk/HitCounterManager/wiki/Images/Setup_OBS_0.659b.png" alt="Example" width="700px"/></a></p>  

## Twitch Studio

* Tested with version v0.74.3: After adding an embedded website and configuring the [design file path](#What-is-my-design-file-path) it shows an error during the loading process.
  Twitch is looking at this problem as a bug report was issued and also communicated via discord.
* Tested with version v0.89.2: Same issue still appears, hope they eventually fix that.
  As long this issue exists I recommend to use _OSB Studio_ or _SLOBS_ instead!
> Workaround: After launching _TwitchStudio_ the website plugin loads the hit counter correctly.
  On any modification of the brower plugin's configuration the Javascript messed up loading the hit counter.
  Therefore, restarting the application works for now but for me this is a no-go as the stream must be restared!
  My recommendation if you want to use *Twitch Studio* anyways: Do not modify the layout while streaming!

> Note: It was tested with some beta versions up to 0.89.2, so the instruction _may_ change in newer versions.

<p align="center"><a href="https://github.com/topeterk/HitCounterManager/wiki/Images/Setup_TwitchStudio_Beta0.89.2CANARY.png"><img src="https://github.com/topeterk/HitCounterManager/wiki/Images/Setup_TwitchStudio_Beta0.89.2CANARY.png" alt="Example" width="700px"/></a></p>  

# FAQ

## What is my design file path?

Most likely: _C:/Users/%USERNAME%/Documents/HitCounterManager/Designs/HitCounterGui.html_

On every computer this path is a little different as it depends on the used operating system, the username, personal preferences and so on.
However, you should know where you have put the Hit Counter Manager on your system no matter if you just have extracted a ZIP/tarball or you used the installer instead.
The location where you placed the software is our **base directory**.  
> Note: For the installer on Windows the default directory is _C:/Users/%USERNAME%/Documents/HitCounterManager_

In this **base directory** there is a HTML file but this is **NOT** the correct one!
The **design file** we want is **within** the _Designs_ sub directory  
> Note: This directory contains everything you can modify to create the look and feel you want in your stream.

Since version 1.17 there is only one HTML file left which we are looking for: _HitCounterGui.html_  
> Note: In older versions you can select any of the available HTML files. Choose the one that fits best for you.

The combination of **base directory** and the **design file** is the file path you need for your broadcasting software or browser:
> With my username "Peter K" using the installer's default installation path, the result would be:  
> _C:/Users/Peter K/Documents/HitCounterManager/Designs/HitCounterGui.html_

## My software is not listed

In case you use any other software and have trouble with the installation, let me know and I try to figure out how to setup this software.

## I still have issues

If you seek help after following the guide's instructions, you can reach out to me or contact [Team Hitless at Discord](https://discord.gg/4E7cSK7).
There are dozens of runners that - I am sure - are willing to help you.
Happend multiple times already, so at this point to all the helpers: **Thank you all for your help, I appreciate that!**
  
> Praise the sun!  :sunny: . . . :fire: . . .  :running: :dash: 
