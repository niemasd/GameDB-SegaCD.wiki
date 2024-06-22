# Memory Map

|   Start  |    End   | Label                                 |
| :------: | :------: | :------------------------------------ |
| `0x0000` | `0x000F` | Unknown                               |
| `0x0010` | `0x001F` | System ID - Disc ID<sup>1</sup>       |
| `0x0020` | `0x002A` | System ID - Disc Volume ID(Label)     |
| `0x002B` | `0x002B` | System ID - Always `0x00`(?)          |
| `0x002C` | `0x002D` | System ID - Volume Version (`0x0100`) |
| `0x002E` | `0x002F` | System ID - CD-ROM (`0x0001`)         |
| `0x0030` | `0x003A` | System ID - System Name               |
| `0x003B` | `0x003B` | System ID - Always `0x00`(?)          |
| `0x003C` | `0x0x3D` | System ID - System Version            |
| `0x003E` | `0x003F` | System ID - Always `0x00`(?)          |
| `0x0040` | `0x005F` | System ID - Unknown                   |
| `0x0060` | `0x0067` | System ID - Build Date (`MMDDYYYY`)   |
| `0x0068` | `0x010F` | System ID - Space Characters (`" "`)  |
| `0x0110` | `0x011F` | Disc ID - System Type<sup>2</sup>     |
| `0x0120` | `0x0126` | Disc ID - Copyright (`"(C)SEGA"`)     |
| `0x0127` | `0x0127` | Disc ID - Space Character (`" "`)     |
| `0x0128` | `0x012F` | Disc ID - Release Date (`YYYY.MMM`)   |
| `0x0130` | `0x015F` | Disc ID - Game Title (Domestic)       |
| `0x0160` | `0x018F` | Disc ID - Game Title (Overseas)       |
| `0x0190` | `0x019D` | Disc ID - Serial Number               |
| `0x019E` | `0x019F` | Disc ID - Space Characters (`" "`)    |
| `0x01A0` | `0x01AF` | Disc ID - Device Support              |
| `0x01B0` | `0x01FF` | Disc ID - Space Characters (`" "`)    |
| `0x0200` | `0x0202` | Disc ID - Region Support              |
| `0x0203` | `0x020F` | Disc ID - Space Characters (`" "`)    |

<sup>1</sup>Disc ID is one of the following strings: `"SEGADISCSYSTEM  "`, `"SEGABOOTDISC    "`, `"SEGADISC        "`, `"SEGADATADISC    "`

<sup>2</sup>Offsets `0x0110` onward of the Sega CD header are almost identical to the [Sega Genesis header](https://github.com/niemasd/GameDB-Genesis/wiki).

# Sources
* [DevsArchive](https://github.com/DevsArchive/sonic-cd-disassembly/blob/main/Main.asm)
* [retrodev](https://www.retrodev.com/segacd.html)
* [Sega Retro](https://segaretro.org/images/2/2e/Sega-CD_Technical_Bulletins.pdf)