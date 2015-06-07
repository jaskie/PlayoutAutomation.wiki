# Concepts
The following paragraphs introduces vocabulary used in application usage. It also attempts to conform to code object naming.

## Event
`Event` is main component of playout rundown. In fact, rundown is also `Event`. `Event`s can be of one of these types:
* Rundown (also nested),
* Clip - clip movie, to play it from file in server's media directory,
* Live - live image acquired from server's video input,
* Still Image - static image that can be channel branding etc.,
* Containter - an special `Event` that can only contain rundowns,
* Flash Animation - Adobe Flash animation with parameters needed to it's execution on [CasparCG] server (not yet fully implemented).

`Event`s are linked one to another, but single `Event` can have only one successor, and be linked to single parent or predecessor, however many `Event`s can be connected to particular parent (e.g. when two or more graphics needs to be shown over the movie). `Event` connected to parent will trigger with it start, if it's connected to predecessor, will execute when it finished.

Therefore every `Event` determines its start time according to it's connection. Exception is, of course, root rundown, which start time is set by user.

Every `Event` have its duration. At simplest case, duration is the movie length. But it's possible to play part of the clip (trim it) or use inter-event transition effects, which shortens the `Event` effective duration.

`Event`s have their names (they are copied from media names on event creation).

Every `Event` can be easily disabled (to be omitted in rundown) or be a "hold" `Event`, which - when triggered - will pause rundown execution (last frame of previous event will be displayed in still, unless it is a live event - live will continue).

## Directory
Directories contains files (in case of this application called `Media`). There are several types of media directory:
* Server directory, from which clips are available directly to play,
* Archive directory, where unnecessary clips can be archived and easily retrieved,
* Ingest directory, from where clips can be acquired to server or archive directory. There are few kinds of ingest directory: watchfolder (on Windows share), ftp, and on Sony XDCAM deck.

Typical TV channel (in code named `Engine`) can have two server directories (and it must have at least one), one archive directory and unlimited number of ingest directories.

Server and archive directories persists its content in database (to preserve metadata).

## Media
At least as important as event, `Media` is main component of directory. `Media` can be movie, still or Flash animation. Media can be linked to `Event`s. `Media` distinguishes by GUID, which is the same for the same file content, regardless where the `Media` directory is. So same GUID's `Media` can exist on both server directories and on archive directory.

## Engine
Mentioned earlier, `Engine` is in fact rundown executor. It is intended to service single TV channel and have assigned required resources. It's the core of application.


[CasparCG]: http://www.casparcg.com