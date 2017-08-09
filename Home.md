# Captura
Captura captures Screen/WebCam/Audio.

> # THIS WIKI IS FOR v5.0.0 WHICH IS STILL IN DEVELOPMENT, i.e. NOT RELEASED YET!

## Main Features
- Screen, Window, Region ScreenShots and Recordings.
- Include WebCam in Screen capture.
- Include Audio from Microphone and/or Speaker Output.
- Include Mouse Cursor, Mouse Clicks and Keystrokes.
- Upload ScreenShots to [Imgur](https://imgur.com/).
- Support system-wide Hotkeys.

## Installation
Download and run the `Setup.exe` for the latest release from [here](https://github.com/MathewSachin/Captura/releases/latest).

For portable installation, download `Captura-Release.zip`, unzip it, done.
Command-line support is available only for Portable installation.

Things are even simpler if you use Chocolatey.
Just type `choco install captura -y` in your terminal.
`choco upgrade` command is not used for updating.

The app supports Automatic updating which can be enabled in `Configure | Extras`.

Want [Dev Builds](CI)?

The settings are stored in `%APPDATA%/Captura` folder.

## System Requirements
- Verified on **Windows 10**. Might work on earlier versions also.
- **.Net Framework v4.6.1** is required. You will be prompted to install if it is not already present on your system.
- Using the **FFMpeg Intel QSV HEVC** encoder requires the processor to be **Skylake (6th generation)** or later.
- **Desktop Duplication API** is only available on **Windows 8** and above.

## FFMpeg
[FFMpeg](http://ffmpeg.org/) is an open-source cross-platform solution to record, convert and stream audio and video.
It adds support for more output formats like **H.264** for Video and **Mp3**, **AAC** etc. when capturing **Only Audio**.

FFMpeg is configured on the **FFMpeg** section in the **Configure** tab.

Due to its large size (approx. 30MB), it is not included in the downloads.
If you already have FFMpeg on your system, you can just set the path to the folder containing it.
If it is installed globally (available in PATH), you don't have to do anything.
If you don't have FFMpeg or want to update, use the inbuilt **FFMpeg Downloader**.

## License
The MIT License  

(c) Copyright 2017 Mathew Sachin.  

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction,including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
