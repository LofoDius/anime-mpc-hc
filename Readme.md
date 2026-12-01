# anime-mpc-hc

anime-mpc-hc is a Media Player Classic Home Cinema fork for Windows 11 x64. Set your audio and subtitle preferences once, skip ahead with your media key, and let the player leave fullscreen when you step away.

## What's new in this fork

- **Get your preferred audio and subtitles automatically.** You can define separate rules with regular expressions (regex) that match track names case-insensitively, using labels such as `English` or `Forced`.
- **Skip ahead with Next Track.** Designed for skipping anime openings. In the first half of a file without chapters, the multimedia Next Track key jumps forward 90 seconds. Otherwise, it follows the usual chapter or file navigation.
- **Leave fullscreen automatically.** A video paused in fullscreen returns to windowed mode after 10 minutes.
- **Take the player with you.** The portable Windows 11 x64 build includes LAV Filters and translated interface resources. Extract the archive and run `anime-mpc-hc64.exe` from the extracted folder.

## Get the player

Open a successful run of the [Windows x64 workflow](https://github.com/LofoDius/anime-mpc-hc/actions/workflows/windows-x64.yml) and download the `anime-mpc-hc-windows-x64` artifact. To compile locally, follow the [Windows 11 build instructions](docs/Windows11.md).

## License and credits

MPC-HC is licensed under the [GNU GPL v3](COPYING.txt). See the [authors and translators](docs/Authors.txt) for project credits.

## Third-party code

MPC-HC makes use of the following third-party code:

| Project           | License                   | Website           |
| ----------------- | ------------------------- | ----------------- |
| bs2b              | MIT License               | <http://bs2b.sourceforge.net> |
| CSizingControlBar | -                         | <http://www.datamekanix.com/sizecbar/> |
| LAV Filters       | GPLv2+                    | <https://github.com/Nevcairiel/LAVFilters> |
| libdivide         | zlib License              | <http://libdivide.com/> |
| Little CMS        | MIT License               | <http://www.littlecms.com/> |
| Logitech SDK      | -                         | - |
| MediaInfoLib      | Simplified BSD License    | <https://mediaarea.net/MediaInfo> |
| MinHook           | Simplified BSD License    | <https://github.com/TsudaKageyu/minhook> |
| MultiMon          | CPOL                      | <https://www.codeproject.com/Articles/3690/> |
| NanoSVG           | zlib License              | <https://github.com/memononen/nanosvg> |
| QuickTime SDK     | -                         | <https://developer.apple.com/quicktime/> |
| RapidJSON         | MIT License               | <https://github.com/miloyip/rapidjson> |
| RARFileSource     | GPLv2+                    | <http://www.v12pwr.com/RARFileSource/> |
| RealMedia SDK     | -                         | - |
| ResizableLib      | Artistic License          | <https://github.com/ppescher/resizablelib> |
| sanear            | LGPLv2.1                  | <https://github.com/alexmarsev/sanear> |
| Silk Icons        | CC Attribution 2.5        | <http://www.famfamfam.com/lab/icons/silk/> |
| SoundTouch        | LGPLv2.1                  | <http://www.surina.net/soundtouch/> |
| soxr              | LGPLv2.1+                 | <https://sourceforge.net/projects/soxr/> |
| tinyxml2          | zlib License              | <http://www.grinninglizard.com/tinyxml2/> |
| TreePropSheet     | -                         | <https://www.codeproject.com/Articles/3709/> |
| UnRAR             | freeware                  | <http://www.rarlab.com/rar_add.htm> |
| VirtualDub        | GPLv2+                    | <http://www.virtualdub.org/> |
| XmlRpc4Win        | MIT License               | <https://github.com/drtimcooper/XmlRpc4Win> |
| ZenLib            | zlib License              | <https://github.com/MediaArea/ZenLib> |
| zita-resampler    | GPLv3                     | <http://kokkinizita.linuxaudio.org/linuxaudio/> |
| zlib              | zlib License              | <http://zlib.net/> |
