* Is it possible to enable the sandbox in CEF4Delphi?
  * In order to enable the [sandbox](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/design/sandbox.md) you would need to link the cef_sandbox.lib static library in Delphi or Lazarus applications, and that's not possible at this moment. Read [these code comments](https://github.com/chromiumembedded/cef/blob/738192addf1f0d3f713affe033659c64f8dbeaf9/include/cef_sandbox_win.h#L44) for more information about the sandbox in CEF.

* How can I build the GTK3 demos in Linux?
  * You need to install the **libgtk-3-dev** package. Open a terminal and type `sudo apt install libgtk-3-dev`

* Why can't I play some videos?
  * Due to licensing issues and the US patent law, the CEF binaries available at Spotify have the proprietary codecs disabled. If you use those binaries, any website that offers media using H264 won't work. In case you need to use those codecs, you can build the CEF binaries yourself as described in [this forum thread](https://www.briskbard.com/forum/viewtopic.php?f=10&p=4800).