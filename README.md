# IRONFLIGHT

Put on a red flight suit and fly over New York. Race through gates between the towers, skim the river until the water splits behind you, drop out of the sky and crack the street open, then walk away from it. It runs in your browser and is drawn in real time with WebGPU and WGSL shaders. The suit, the cars and the city details were modelled in Blender for this game.

**[Play it in your browser](https://t9t9.github.io/Ironflight/)** · [Watch the 37-second film](https://t9t9.github.io/Ironflight/media/ironflight.mp4) · [Screenshots](#screenshots)

[![Flying, landing and skimming the water in Ironflight](media/preview.webp)](https://t9t9.github.io/Ironflight/media/ironflight.mp4)

## Play

**On a computer:** open [t9t9.github.io/Ironflight](https://t9t9.github.io/Ironflight/) in a recent version of Chrome or Edge, on a machine with a graphics card. The first visit downloads about 19 MB. The game picks a graphics level by itself and lowers the resolution if it runs slowly.

**On a phone or tablet:** open the same address. A lighter version with touch controls starts by itself and downloads about 11 MB. The browser must support WebGPU.

**Sound:** browsers block sound until you touch the page. Click, tap or press a key once and the music begins.

**Language:** the game starts in English. Switch to Korean at the top right, or press L.

**What has been tested:** Chrome on Windows with a desktop graphics card. The phone version has only been tested on that computer, using a phone's screen size and touch input. It has not been tested on a real phone, so its speed there is unknown.

## Courses

Your best time and medal for each course are kept in your browser.

| Course | Gates | Length | Gold | Silver | Bronze |
| --- | --- | --- | --- | --- | --- |
| **Parkside**: over the lakes, then down the avenue | 15 | 5.7 km | 0:48 | 1:00 | 1:20 |
| **Three Bridges**: low over the river, under every bridge | 19 | 10.2 km | 1:17 | 1:32 | 2:12 |
| **Canyon Run**: harbor to midtown between the towers | 24 | 10.3 km | 1:22 | 1:38 | 2:14 |

**Free flight** has no clock and no gates. The whole city is open.

## Controls

### Keyboard and mouse

| | In the air | On the ground |
| --- | --- | --- |
| W | Fly forward | Walk |
| S | Slow down, then reverse | Walk back |
| A D | Turn left and right | Walk left and right |
| E Q | Climb and descend | E takes off |
| Shift | Boost | Run |
| Space | Dive and land | Take off |
| X | Roll | |
| Z | Autopilot on and off | Take off on autopilot |
| Wheel | Zoom, all the way in to the helmet | Same |
| Right drag | Look around | Same |

R goes back to the last gate, or to the starting point in free flight. T restarts a course, Esc pauses, M mutes and H shows or hides the key guide.

### Gamepad

| | |
| --- | --- |
| Fly | Left stick |
| Look and steer | Right stick |
| Boost, brake | RT, LT |
| Climb, descend | A, B |
| Dive and land | X |
| Autopilot | Y |
| Roll | LB, RB |
| Last gate, pause | Back, Start |

### Touch

| | |
| --- | --- |
| Fly | Left thumb, anywhere on the left |
| Look and steer | Right thumb |
| Everything else | The **BOOST**, **UP**, **DOWN**, **ROLL**, **SLAM** and **AUTO** buttons |

## The film

[`media/ironflight.mp4`](https://t9t9.github.io/Ironflight/media/ironflight.mp4) is 37 seconds long, 1920 × 1080 at 60 fps, with sound. The game's own renderer drew every frame, with film cameras and higher quality settings than you get while playing.

| Time | Scene |
| --- | --- |
| 0:00 | The suit up close: helmet, chest and back |
| 0:08 | Hovering above the city |
| 0:12 | Ignition and high-speed flight between the towers |
| 0:20 | Dive, landing and take-off |
| 0:24 | Splitting the river and passing under a bridge |
| 0:32 | Title |

## Screenshots

All captured while playing in the browser at 1920 × 1080.

### Title screen
Pick one of three courses, or explore on your own. Everything you can select is shown in orange.
![The title screen with the suit hovering above midtown](media/screenshots/01-title.jpg)

### Gate run
Fly through the gates in order. The clock starts at the first one, and an arrow shows the way and the distance to the next.
![Racing between two towers toward the next gate](media/screenshots/02-gate-run.jpg)

### Three Bridges
A course that stays low over the river and takes you under every bridge.
![Flying over the river toward a suspension bridge](media/screenshots/03-three-bridges.jpg)

### Canyon Run
The longest course, threading narrow streets from the harbor to midtown.
![Heading for a gate between midtown towers](media/screenshots/04-canyon-run.jpg)

### Results and medals
Finish to earn bronze, silver or gold, and see how you did against your best time.
![A gold medal on Parkside](media/screenshots/05-results.jpg)

### Free flight
Hover above midtown and go wherever you like.
![Hovering over the city with the key guide on screen](media/screenshots/06-free-flight.jpg)

### Boost
Hold Shift and the avenue turns into a blur. The gauges at the bottom show speed and altitude.
![Boosting down an avenue](media/screenshots/07-boost.jpg)

### Turning
The suit leans into every turn, and the camera leans with it.
![Banking hard around a tower](media/screenshots/08-turning.jpg)

### Roll
Press X to roll in the middle of a flight.
![Rolling above the rooftops](media/screenshots/09-roll.jpg)

### Splitting the water
Fly low over the river and the water parts behind your feet.
![A side view of the suit skimming the river](media/screenshots/10-water.jpg)

### Dive and land
Press Space to drop at full speed. The ground breaks, dust rises and nearby cars are thrown aside.
![A cracked street and flying cars after landing](media/screenshots/11-dive-and-land.jpg)

### On foot
Walk or run through the traffic after you land.
![Running between taxis](media/screenshots/12-on-foot.jpg)

### Take-off
Press Space or E on the ground to fly again.
![Lifting off above a busy street](media/screenshots/13-take-off.jpg)

### Autopilot
Press Z and the suit flies itself through the streets. Steer at any time to take over. Course times flown on autopilot are not recorded.
![Autopilot flying down a street](media/screenshots/14-autopilot.jpg)

### Look around
Drag with the right mouse button to circle the suit.
![The suit from the front with the park below](media/screenshots/15-look-around.jpg)

### Close-up
Scroll all the way in to see the helmet, with the city reflected in its visor.
![The helmet with the skyline in its gold visor](media/screenshots/16-close-up.jpg)

### Pause
Resume, go back to the start, or set the music and effects volume.
![The pause screen with volume sliders](media/screenshots/17-pause.jpg)

### On a phone
Touch controls appear by themselves. This picture was taken on a computer set to a phone's screen size.
![Racing over the lake with touch buttons on screen](media/screenshots/18-phone.jpg)

## Credits

- The music and most of the sound effects were synthesized for this game.
- Some effects mix in [Freesound](https://freesound.org) recordings by klankbeeld, SamsterBirdies, Nic3_one, LPA134, Hotlavaman and kyles (CC0).
- Surface textures are from [Poly Haven](https://polyhaven.com) (CC0).
- The font is [Pretendard](https://github.com/orioncactus/pretendard) by Kil Hyung-jin (SIL OFL 1.1), and models are unpacked with [meshoptimizer](https://github.com/zeux/meshoptimizer) by Arseny Kapoulkine (MIT). Their licenses are in [LICENSES.txt](LICENSES.txt).

This repository holds the finished build and its media, not the source code.
