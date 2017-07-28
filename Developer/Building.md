## Requirements
- [Visual Studio 2017](https://visualstudio.com) or greater is recommended. Can also be built using Visual Studio 2015 using [Microsoft.Net.Compilers](https://www.nuget.org/packages/Microsoft.Net.Compilers) nuget package to support compilation of C# 7.
- .Net Framework v4.6.1 is required.

## NuGet
Restore NuGet packages.

## Api Keys
Api Keys are loaded from user environment variables during development.

Service | Environment Variable
--------|----------------------
Imgur   | `imgur_client_id`

Api Keys are overwritten when AppVeyor creates a release.

## Audio
Download [BASS Audio library](http://www.un4seen.com/download.php?bass24) and [BASSmix](http://www.un4seen.com/download.php?bassmix24).

`bass.dll` and `bassmix.dll` (x86 versions, since Capture runs in `Prefer32Bit` mode) need to be placed in the same directory as `Captura.exe`.

These are automatically included in releases.

## FFMpeg
FFMpeg can be downloaded from within the app.