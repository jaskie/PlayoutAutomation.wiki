# Hardware
At last one PC running 64-bit Windows is required to setup a channel. [CasparCG](http://www.casparcg.com/) is used as a main video player, therefore hardware requirements are practically [identical](https://github.com/CasparCG/help/wiki/Server%3A-System-Requirements). As video inputs and outputs are usually used Blackmagic Design [Decklink](https://www.blackmagicdesign.com/products/decklink) cards, so corresponding PCIe slots will be required. One extra PCIe slot in most cases however is used for VGA card (OpenGL capabilities are required by CasparCG). Mentioned PCIe cards may consume many PCI lanes, therefore server configuration with Xeon processor's is recommended.

# CasparCG itself
This is the actual video player, so you have to get, install and configure it. Refer to CasparCG's [wiki](http://casparcg.com/wiki/). Please note that official release of CasparCG 2.07 is not able to precisely seek [long-GOP](https://en.wikipedia.org/wiki/Group_of_pictures) files. Until this, you can either:
* use I-frame-only format while playing files (configure ingest folder's encode properties to produce I-frame files with `-intra` FFmpeg parameter),
* ensure that files are always played from beginning (never set start timecode to value other than clip first frame in play-out application),
* use a fork of CasparCG that supports this (e.g. [our](https://github.com/jaskie/Server), binaries are included with this [release](https://github.com/jaskie/PlayoutAutomation/releases/latest)).
OpenGL requirement for CasparCG 2.0x (and our fork) is VGA card with support for at least OpenGL v3.3 or higher. For new releases of CasparCG 2.2 minimum OpenGL v4.5 is required.

# MySQL
MySQL currently is the only database engine supported by this project. Get it from their [site](http://dev.mysql.com/downloads/mysql/). You have to install server itself; MySql Workbench may also be helpful. MySQL.NET client is contained in this application release. Note that MySql by default requires password change *every year* for database users. 

# Visual C++ redistributable for Visual Studio 2017
If not already installed, you can download it from [MS](https://support.microsoft.com/help/2977003/the-latest-supported-visual-c-downloads). Binaries available below are 64-bit, so please install this version of redistributable too.

# Application package - download binaries
Application binaries as well as CasparCG fork are available to download from [releases page here](https://github.com/jaskie/PlayoutAutomation/releases/latest). There is no installer currently, simply extract archive (using [7-zip](https://www.7-zip.org/)) to folder of your choice.

After application is downloaded and dependencies installed, one can proceed to [configure](Configuration) it.