All CEF4Delphi applications need the CEF libraries and some other data files in order to run.

The "readme.md" file in this project has several links to the CEF binaries with all those files. 

32 bits applications for Windows will use the CEF binaries found in the "Windows 32 bits" link, while the 64 bits applications for Windows will use the CEF binaries in the "Windows 64 bits" link. 

Linux applications require the CEF binaries available in the links starting with "Linux" and they also have to use the appropiate link depending on the CPU type (x86/ARM) and bitness (32/64).

Once you have downloaded the CEF binaries package you'll need to decompress it. In the case of Windows and Linux you have to copy the _contents_ of the "**Release**" and "**Resources**" directories inside the "**bin**" directory of CEF4Delphi.

### Windows
All the demos create the executable file inside the "bin" directory and the final layout looks like this in Windows : 


<img width="157" height="275" alt="ceflayout32bits" src="https://github.com/user-attachments/assets/d42a6d6a-1b30-4417-b950-61c993027534" />

32 bits


<img width="156" height="316" alt="ceflayout" src="https://github.com/user-attachments/assets/9ad6c2b3-c31b-4b84-9319-dcb23cae6aaf" />

64 bits


### Linux
In Linux it looks like this :

<img width="180" height="266" alt="ceflayoutlinux" src="https://github.com/user-attachments/assets/7e952ebe-1d29-4e7f-bb31-43d9744be421" />

The CEF binaries for Linux include the debug symbols. This is useful for debugging but it's necessary to remove them in the final build by executing this command in a Linux console window : `strip libcef.so` . Removing the debug symbols from the CEF binaries for Linux will reduce their size considerably and they will also load much faster.

### macOS
macOS app bundles must have the right directory structure and contents. In this case you have to decompress the CEF binaries package and copy the _contents_ of the "**Release/Chromium Embedded Framework.framework**" directory into the "**appname.app/Contents/Frameworks/Chromium Embedded Framework.framework/**" directory. 

Additionally, you the macOS demos need to have 5 helpers inside the "**appname.app/Contents/Frameworks/**" directory with the following names : 
* appname Helper.app
* appname Helper (GPU).app
* appname Helper (Plugin).app
* appname Helper (Renderer).app
* appname Helper (Alerts).app

The final layout of a macOS app bundle with the CEF binaries and the 4 helpers looks like this : 

    appname.app/
    Contents/
        Frameworks/
            Chromium Embedded Framework.framework/
                Chromium Embedded Framework
                Libraries/
                    libcef_sandbox.dylib
                    libvk_swiftshader.dylib
                    libvulkan.dylib
                    vk_swiftshader_icd.json
                Resources/
                    chrome_100_percent.pak
                    chrome_200_percent.pak
                    gpu_shader_cache.bin
                    icudtl.dat
                    Info.plist
                    resources.pak
                    v8_context_snapshot.x86_64.bin
                    en.lproj/
                        locale.pak
                    es.lproj/ 
                        locale.pak
                    ****.lproj/ 
                        locale.pak
            appname Helper.app/
                Contents/
                    Info.plist
                    MacOS/
                        appname Helper 
                    Pkginfo
            appname Helper (GPU).app/
                Contents/
                    Info.plist
                    MacOS/
                        appname Helper (GPU)
                    Pkginfo
            appname Helper (Plugin).app/
                Contents/
                    Info.plist
                    MacOS/
                        appname Helper (Plugin) 
                    Pkginfo
            appname Helper (Renderer).app/
                Contents/
                    Info.plist
                    MacOS/
                        appname Helper (Renderer) 
                    Pkginfo
            appname Helper (Alerts).app/
                Contents/
                    Info.plist
                    MacOS/
                        appname Helper (Alerts) 
                    Pkginfo
        Info.plist
        MacOS/
            appname
        Pkginfo
        Resources/
            binding.html, ... 

### Notarization in macOS
Notarization under macOS 14 Sonoma now requires target for 10.9+. If you use Lazarus, read [this forum thread](https://forum.lazarus.freepascal.org/index.php/topic,64740.0.html) for more details and use the **-WM11.0** custom option in the project options as described in [this issue.](https://github.com/salvadordf/CEF4Delphi/issues/527)

### Additional notes : 
* If you copy the "Debug" directory instead of the "Release" directory you will have unexpected issues.
* CEF evolves quickly and each CEF4Delphi version needs a specific version of the CEF binaries. Always use the links in the "readme.md" file to download the right CEF binaries.