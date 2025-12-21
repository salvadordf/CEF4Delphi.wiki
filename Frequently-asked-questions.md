* Is it possible to enable the sandbox in CEF4Delphi?
  * In order to enable the [sandbox](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/design/sandbox.md) you would need to link the cef_sandbox.lib static library in Delphi or Lazarus applications, and that's not possible at this moment. Read [these code comments](https://github.com/chromiumembedded/cef/blob/738192addf1f0d3f713affe033659c64f8dbeaf9/include/cef_sandbox_win.h#L44) for more information about the sandbox in CEF.

* How can I build the GTK3 demos in Linux?
  * You need to install the **libgtk-3-dev** package. Open a terminal and type `sudo apt install libgtk-3-dev`. Read the [Free Pascal Wiki page about GTK3](https://wiki.lazarus.freepascal.org/GTK3_Interface) for more information.

* Why can't I play some videos?
  * Due to licensing issues and the US patent law, the CEF binaries available at Spotify have the proprietary codecs disabled. If you use those binaries, any website that offers media using H264 won't work. In case you need to use those codecs, you can build the CEF binaries yourself as described in [this forum thread](https://www.briskbard.com/forum/viewtopic.php?f=10&p=4800).

* What was the last CEF4Delphi version that supported Windows 7?
  * [Google also announced](https://support.google.com/chrome/thread/185534985/sunsetting-support-for-windows-7-8-1-in-early-2023?hl=en) that Chromium would not support Windows 7, 8.0 or 8.1 in 2022. The last version of CEF with Windows 7 support was CEF 109 and [this is the last CEF4Delphi release](https://github.com/salvadordf/CEF4Delphi/releases/tag/109.0.5414.120) with Windows 7 support.

* How can I build the QT5 demos in Linux?
  * You need to install the **libqt5pas-dev** package. Open a terminal and type `sudo apt install libqt5pas-dev`. Read the [Free Pascal Wiki page about QT5](https://wiki.lazarus.freepascal.org/Qt5_Interface) for more information. Visit the [unofficial libqt5pas repository](https://github.com/davidbannon/libqt5pas) if your Linux distribution doesn't have the libqt5pas-dev package.

* How can I build the QT6 demos in Linux?
  * You need to install the **libqt6pas-dev** package. Open a terminal and type `sudo apt install libqt6pas-dev`. Read the [Free Pascal Wiki page about QT6](https://wiki.lazarus.freepascal.org/Qt6_Interface) for more information. Visit the [unofficial libqt6pas repository](https://github.com/davidbannon/libqt6pas) if your Linux distribution doesn't have the libqt6pas-dev package.
