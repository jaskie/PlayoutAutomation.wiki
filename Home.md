# Main features 

## Architecture
- multiple channels in one system, multiple clients to each channel (in development: limiting user's rights)
- full system redundancy - two simultaneous outputs from separate machines, using its own copy of media files
- preview from Newtek [NDI]&reg; sources (our [CasparCG fork] can be one) and bar audio level monitor
- easy to use user interface optimized for continous usage

## Rundowns
- variety of rundown event types: movie, live, graphics, parametrized animations
- rundown nesting (aka blocks) and grouping in containers
- event nesting (e.g. movie may contain graphics)
- event-based GPI triggering to control: branding, parental control and information crawl
- frame-accurate time calculations, clip trimming on various levels
- audio loudness ([EBU R128](https://tech.ebu.ch/docs/r/r128.pdf) compliant) measurment and volume adjustment
- cut/copy/paste support, rundown import-export

## Ingest
- from local watchfolders, remote shares and ftp's
- [NEW] linear (tape) ingest with or without deck control using our [CasparCG fork] and a [Decklink] card
- from Sony [XDCAM](http://en.wikipedia.org/wiki/XDCAM) decks, supports metadata and subclip ingest
- partial movie playout (via media trimming or logical sub-clips)
- extensive clip playout-related metadata

## Archiving
- "shallow" archive for unnecessary media
- preserving clip metadata

# Table of contents
* [Concepts](1.-Concepts) - introduction to system architecture and vocabulary used in the project.
* [Installation](2.-Installation) - what is required to run application and how to get this.
* [Configuration](3.-Configuration) - finally, how to make playout running.
* [Redundancy](4.-Redundancy) - how to setup fully redundant, 24/7 operational system.

[CasparCG]: http://www.casparcg.com
[CasparCG fork]: https://github.com/jaskie/Server
[FFmpeg]: http://ffmpeg.org/
[Decklink]: https://www.blackmagicdesign.com/products/decklink
[NDI]: https://www.newtek.com/ndi/
[wiki]: https://github.com/jaskie/PlayoutAutomation/wiki
