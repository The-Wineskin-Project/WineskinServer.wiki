* Since Wineksin is powered by Wine, you may find pointers regarding configuration,  
dependencies and overrides necessary for a working program at : 
  - [WineHQ DB](https://appdb.winehq.org/)
  - [Lutris DB](https://lutris.net/games): look at install scripts
  - [ProtonDB](https://www.protondb.com/) : look at comments, look at issues in GitHub

* To enable DXVK, use Winetricks and execute a custom command "dxvk_macos.verb".  
This will copy d3d10, d3d11 and dxgi dlls to your wrapper and edit  
its registry to override Wine defaults. On Apple SoC M1, it crashes often.  
Don't worry, return to Winetricks and try again.

* Most recent games will need you to add, through Winetricks:  
vcrun2019, d3dx10_43, d3dx11_43, d3dcompiler_43 or 46 or 47.

* Some games use Xaudio. Faudio is a good open reimplementation if you need an alternative.

* With the Custom EXE Creator (in Advanced Tools), and Aliases, you can install multiple programs/games  
inside a single wrapper. Aliases allow you to make shortcuts outside the wrapper.

* You can set /drive_c/windows/explorer.exe as the default executable ; after what it is easy to manage/view  
your windows filesystem, e.g. launch custom tools directly like mod managers, setup executables etc.

* You can uncheck "Map User Mac OS X folders in wrapper" to keep all files in the wrapper and make it very portable.  
Files like configurations ini saved in %APPDATA% or My Documents, will find their way to  
/drive_c/users/Wineskin/Local Settings/ or /drive_c/users/Wineskin/My Documents/