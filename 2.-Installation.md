# Hardware
At last one PC running Windows 7 64-bit is required to setup channel. As video player acts [CasparCG](http://www.casparcg.com/), so hardware requirements are [identical](http://casparcg.com/wiki/CasparCG_Server#System_Requirements). Because video inputs and outputs probably you'll use Blackmagic Design [Decklink](https://www.blackmagicdesign.com/products/decklink) cards, corresponding PCIe slots will be required, plus one for ordinary VGA card (which sufficient OpenGL capabilities). These may consume many PCI lanes, so server configuration with Xeon processor is recommended.

# CasparCG itself
Because it's the video player, you have to get, install and configure it. Refer to CasparCG's [wiki](http://casparcg.com/wiki/).

# MySQL
MySQL currently is the only database engine supported by this project. Get it from their [site](http://dev.mysql.com/downloads/mysql/). You have to install server itself and MySql Workbench for configuration tasks.

# Client application - TVPlay.exe
At present stage, there are no installer or even binaries. You have to build application by yourself. But it's not too complex.

## Install Visual Studio
Currently, application is developed using [Microsoft Visual Studio 2013 Community](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx). You can build it also with Visual Studio Express for Windows Desktop.

## Get sources
... by cloning project directory.

## Acquire references
The most important reference that need to be installed manually is **FFmpeg**. At simplest case, you have to download latest dev and shared 64-bit binaries to common directory in project folder named *ffmpeg56* from [Zeraone](http://ffmpeg.zeranoe.com/builds/).

Second reference is single file: *MediaInfo.dll*. You can download it (64-bit dll) from [MediaArena](https://mediaarea.net/pl/MediaInfo/Download/Windows) and save it to *TVPlay\x64* project directory.

Next important reference is SVT's [CasparCG .NET client](http://sourceforge.net/projects/casparcg/files/CasparCG_.NET_Framework/CasparCG_.NET_Framework_1.0.0/CasparCG_.NET_Framework_1.0.0.zip/download).

## Build TVPlay.exe application
... and you can proceed to [Configure](Configuration) the stuff.


