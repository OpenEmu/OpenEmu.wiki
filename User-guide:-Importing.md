1. [Importing](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#importing)
2. [Expected File Extensions/Types](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#expected-file-extensionstypes)

Import Failure Help

* [Already in library](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#already-in-library)
* [Already in library, but manually deleted or unreachable](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#already-in-library-but-manually-deleted-or-unreachable)
* [No valid system detected](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#no-valid-system-detected)
* [Must not be compressed](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#must-not-be-compressed)
* [Contains no data](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#contains-no-data)
* [Missing referenced file](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#missing-referenced-file)
* [Not plain text](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#not-plain-text)
* [No permission to open](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#no-permission-to-open)
* [Invalid cue sheet format](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#invalid-cue-sheet-format)

### Importing

You drag any of the following types into the window and they will automatically import, with the exception of .bin files for *some* systems which cannot always be identified (.bin is ambiguous). In that case you use the Import Issue Resolver (bottom left corner of the Library window) to manually select the correct system.

For importing CD-based games, closely follow the [CD and M3U guide](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-CD-based-games) as they require extra effort.

Single ROM files per zip may be imported -- but not for CD/Disc-based systems. Multiple files per zip cannot be imported.

### Expected File Extensions/Types
System | File Extensions
:---: | ---
**Atari 2600** | a26, bin
**Atari 5200** | a52, bin
**Atari 7800** | a78
**Atari Lynx** | lnx
**ColecoVision** | col, rom
**Famicom Disk System** | fds
**Game Boy / Game Boy Color** | gb, gbc
**Game Boy Advance** | gba
**Game Gear** | gg
**Intellivision** | bin, int, intv, rom
**NeoGeo Pocket** | ngc, ngp, npc
**Nintendo (NES) / Famicom** | nes
**Nintendo DS** | nds
**Nintendo 64** | n64, v64, z64
**Odyssey²/Videopac+** | bin
**PC-FX** | cue, ccd, m3u
**SG-1000** | sg
**Sega 32X** | bin, 32x
**Sega CD / Mega CD** | cue
**Sega Genesis / Mega Drive** | bin, gen, md, smd
**Sega Master System** | sms
**Sega Saturn** | cue, ccd, m3u
**Sony PlayStation** | cue, ccd, m3u
**Sony PSP** | iso, cso
**Super Nintendo (SNES)** | sfc, smc
**TurboGrafx-16/PC Engine/SuperGrafx** | pce
**TurboGrafx-CD/PC Engine CD** | cue, ccd
**Virtual Boy** | vb
**Vectrex** | bin, gam, vec
**WonderSwan** | ws, wsc

## Import Failure Help

### "Already in library"
The file already exists in the game library — duplicates cannot be imported.

### "Already in library, but manually deleted or unreachable"
The game already exists in the database but was previously manually deleted from the game library folder. DO NOT manually delete games from your Game Library folder. OpenEmu manages your library and games MUST be deleted through the app.

### "No valid system detected"
The file is not valid for any [supported system](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Importing#expected-file-extensionstypes), or the appropriate system has been hidden.

### "Must not be compressed"
Compressed archives must not contain multiple files or optical disc media. Extract using [The Unarchiver](https://apps.apple.com/us/app/the-unarchiver/id425424353?mt=12) and import the resulting file.

### "Contains no data"
The file is empty — zero bytes; likely the result of a corrupted download.

### "Missing referenced file"
The file being referenced by the disc descriptor cannot be found — likely the result of a bad dump or edit. Instead, download known good dumps of the games from a "Redump" set on Archive.org

### "Not plain text"
The disc descriptor file is not plain text. If M3U, follow the [CD and M3U guide](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-CD-based-games) closely.

### "No permission to open"
The file cannot be read due to permission problem. Choose Apple menu  > System Preferences, click Security & Privacy then select the Privacy tab. Remove the existing Files and Folders permission for OpenEmu, if exists, and instead grant Full Disk Access.

### "Invalid cue sheet format"
The cue sheet file is not formatted correctly — the result of a bad dump or edit. Instead, download known good dumps of the games from a "Redump" set on Archive.org
