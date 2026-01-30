# dArkOS Kodi

<p align="center">
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/ea2ce915-3735-4c09-8e9d-bdbc6212df9b" />
</p>

**Kodi 21.3** has been compiled and integrated into the Rk3326 version of dArkOS.

- Open through the Kodi System in Emulationstation.
- Default mapping to `movies` and `music` folders on your ROMS card.
- Works with the Second SD Card after using the official Switch to SD 2 Script.
- Kodi takes control of the system volume, so a script is run, pushing the system volume to 100% on start and restoring the original system volume on KODI exit.
- Sound Amplification is set to 30dB by default and can be adjusted to suit headphone vs speaker users. 
- Software rendering at 720p offers a great experiance and testing of media at 1080p 24FPS was solid.
- Exit Kodi through the Kodi Power button or L3 in the GUI or Video Playback.
- Kodi [Wiki](https://kodi.wiki/view/Video_library) that explains how to use the media player.

## Navigation and Control Table

<p align="center">
<img width="204" height="320" alt="image" src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/Front.png" />  <img width="204" height="320" alt="image" src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/rear.png" />
</p>

The table below lists the G80CA buttons relevant to navigating and controlling Kodi. 

| G80CA Button          | Interface Navigation                  | Video Playback               | Music Playback              |
|-----------------------|---------------------------------------|---------------------------------------|---------------------------------------|
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="Button A" height="50"> | Back                                  | Stop (hold: Toggle Fullscreen)        | Stop (hold: Toggle Fullscreen)        |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="Button B" height="50"> | Select (hold: Context Menu)           | Pause/Play                            | Pause/Play                            |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="Button X" height="50"> | Context Menu                          | Show OSD                              | Open Visualizer Settings              |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="Button Y" height="50"> | Toggle Fullscreen                     | Toggle Fullscreen                     | Show Visualization Presets            |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l1.png" alt="Button L1" height="50"> | Page Up                               | Rewind (variable speed)               | Rewind (variable speed)               |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r1.png" alt="Button R1" height="50"> | Page Down                             | Fast Forward (variable speed)         | Fast Forward (variable speed)         |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l2.png" alt="Button L2" height="50"> | Page Up                               | Show Codec Information                | Rewind (variable speed)               |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r2.png" alt="Button R2" height="50"> | Page Down                             | Change Aspect Ratio                   | Fast Forward (variable speed)         |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l3.png" alt="Thumb Left" height="50"> | Shutdown Menu                         | Shutdown Menu                         | Show Music OSD                        |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r3.png" alt="Thumb Right" height="50"> | Take Screenshot                       | Toggle Subtitles                      | Take Screenshot                       |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="D-Pad Up" height="50"> | Up                                    | Next Chapter or Big Step Forward      | Next Track                            |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="D-Pad Down" height="50"> | Down                                  | Previous Chapter or Big Step Back     | Previous Track                        |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" height="50"> | Left                                  | Small Step Back                       | Small Step Back                       |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" height="50"> | Right                                 | Small Step Forward                    | Small Step Forward                    |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="Button Start" height="50"> | Show Player Controls                  | Show Info                             | Show Info                             |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> | Go to Home                            | Toggle Fullscreen                     | Go to Home                            |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_F1.png" alt="Button F1" height="50"> | Go to Home                            | Show OSD                              | Go to Home                            |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Thumb Left" height="50"> | Analog Navigation (Up/Down/Left/Right)| Analogue Seek (Back/Forward)            | Previous/Next Preset (Left/Right)     |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_right.png" alt="Thumb Right" height="50"> | Volume Up/Down                        | Volume Up/Down                        | Volume Up/Down                        |

## Starting Kodi

- Select KODI System  
<p align="center">
<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/fed8929c-ef40-45e5-8909-3e2b32e8ae75" />
<p>  

- Select KODI Entry  
<p align="center">
<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/d058c43d-de94-4b28-a2bf-b6d97a6fcc8d" />
<p>

## First Start

- KODI will scan the media folders and add Videos through the movie.db scraper for video and local file information for music. 

<p align="center"><img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/cd670d09-1613-4caf-b28f-49d7a155e335" /><p>

## Libaries

- KODI will show the scraped library data after you go in and out of a library.
 
<p align="center"><img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/17cd4fb8-daf9-40fc-953c-24c2f8b7413e" /><img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/7e45766e-3f92-4e3b-baf8-2e40112eb60c" /><p>

## Favorites

- Movies and Music folders have been added to Favourites for Quick Access. 

<p align="center"><img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/156331d1-adb7-44b1-9a6d-80d0d6114046" /><p>


## Playback

- Select an Item from the Library to play the item and use the controls defined above to control playback

<p align="center"><img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/a9845f42-4d01-47fa-9ef1-284fa960dd3c" /><p>

















