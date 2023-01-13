Welcome to the WineskinServer wiki!

Wineskin allows you to create bundled Wine prefixes and run Windows programs like any other macOS apps.  
It consists of three primary components: Wineskin Winery to set up wrappers, a Master Wrapper as a template,  
and Engine(s) to fill in Wine binaries.

[Wineskin Winery](Wineskin-Winery)  
[Wineskin Launcher and Wrappers](Wineskin-Launcher-and-Wrappers)  
[Tips and tricks](Tips-and-tricks)

**Latest Wineskin Winery:** [1.8.4.2](https://github.com/Gcenx/WineskinServer/releases/download/V1.8.4.2/Wineskin.Winery.txz)  
**Latest Master Wrapper:** Wineskin-2.9.1.5 (MoltenVK-1.1.11)  
**Latest Engine:** WS11WineCX64Bit22.0.1-1

# DXVK
Simply install any of the provided DXVK verbs as only macOS versions will now be visible.

#### Note
These packages are also available directly from https://github.com/Gcenx/DXVK-macOS/releases \
While -async packages are provided for download those will **never** be provided directly via the winetricks menu.

***
# MoltenVK
Starting with Wineskin-2.9.1.0 a completely stock version of MoltenVK is included this **doesn’t** affect the provided DXVK-macOS verbs.

Other MoltenVK versions can be found https://github.com/The-Wineskin-Project/MoltenVK/releases

#### Note
MoltenVK-DXVK was retired as it caused problems with other Vulkan applications/games only use stock/my MoltenVK packages along with the provided DXVK-macOS verbs from the winetricks menu.

***
# Steam
Install Steam from the winetricks menu as a number of workarounds are required.

To have a fully functional Steam client requires using the most recent WineCX engine and add the following launch commands:   
```
-udpforce -allosarches -cef-force-32bit
```

From Steams menu open steam, settings Interface and uncheck `Enable GPU accelerated rendering in web views (requires a restart`\
Doing this should get a fully working Steam client that doesn't lockup.

<br>

Legacy Engines might require;
```
-noreactlogin
```
_This flag doesn't work with the latest Steam Beta client_

# IMPORTANT
The quarantine flag needs to be removed from downloaded archives before extraction.  
Removing the quarantine flag before extraction means the extracted files will be quarantine free.  

**Use the default Archive utility** (Keka won't do!) to deal with Wineskin archives.  
Before extraction run the following command in Terminal:  
`xattr -drs com.apple.quarantine /PATH/TO/DOWNLOADED/ARCHIVE.tar.xz`

Installing using the provided brew command will avoid the quarantine flag.

# Unknown developer?
Currently no component of Wineskin is code-signed & notarized due to the nature of Wineskin, Wineskin Winery will eventually be code-signed & notarized, however the Master Wrapper won't ever be code-signed & notarized as this will only be possible after the wrapper is fully generated.