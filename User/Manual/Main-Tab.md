![Main](http://i.imgur.com/syPGnSd.png)

#### Include Cursor
Display Mouse Cursor in Recordings and ScreenShots (Default is Yes).

#### Include Mouse Clicks
Display Mouse Clicks in Recordings.

#### Include Keystrokes
Display Keystrokes in Recordings. Keystrokes are displayed on the lower left of recording.

#### Customize Clicks and Keystrokes Overlays
Customize the overlays drawn for clicks and keystrokes in a separate window.

#### Refresh
Refreshes the lists of Video Sources, Video Encoders and Audio Sources.

#### Open Output Folder
Opens the Output folder.

## Video

#### Video Source
The first Combo-box contains types of Video sources.
The second Combo-box shows the available Video Sources of the selected type.
- **Only Audio:** You can use this for audio-alone recordings. ScreenShots are not available. The audio encoding can be selected from:
  - **Wave:** No Compression. Lossless.
  - **AAC (FFMpeg)**
  - **Mp3 (FFMpeg)**
  - **Vorbis (FFMpeg)**
  - **Opus (FFMpeg)**
- **Screen:** Record Screen (Default).
  - **Full Screen:** Record all screen.
  - A list of Screens.
- **Window:** During Window capture, the recorded video is of the size of entire screen, but only the selected window is visible. This allows any resizing in the window to be captured.
  - **[Taskbar]:** Capture the taskbar.
  - Other Visible Windows
- **Region:** Displays [Region Selector](Region).

#### WebCam
Select Webcam. [WebCam View](Webcam) is displayed when a webcam is selected.

#### Video Encoder
Similar to Video Sources, the first Combo-box contains types of Video Encoders.
The second Combo-box shows the available Video Sources of the selected type.
- Gif
- SharpAvi
  - Uncompressed
  - Motion Jpeg
  - Other encoders might be available
- FFMpeg
  - Mp4 (H.264 | AAC)
  - Avi (Xvid | Mp3)
  - Gif (No Audio)
  - Mp4 (Intel QSV) (HEVC | AAC)

#### Frame Rate
No of frames captured per second (1 to 30) (Default is 10).

#### Quality
Quality of encoded video (1% - 100%) (Default is 70%).

## ScreenShot

#### Save Location
Location where the ScreenShots are saved.
- **Disk**
- **Clipboard**
- **Imgur**

#### Image Format
- Png
- Bitmap
- Jpeg
- and more...

## Audio
Audio from Microphone and Speaker output can be mixed together.

#### Microphone Source
Microphone input source.

#### Speaker Output Source
Speaker output source. Recorded using WASAPI Loopback.

#### Quality
Quality of encoded audio (1% - 100%) (Default is 50%).