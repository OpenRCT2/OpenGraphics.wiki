## Introduction

Understanding the shadows, and thus the lighting conditions of the original game is essential to replicating the style of the original graphics. The expansion packs graphics show what might happen when lighting isn't setup carefully.

Much like with anti-aliasing there's a lot of inconsistency around shadows. Most of these inconsistencies can be traced back to the 3D software used at the time. Most objects for RCT1 were rendered with Raydream Studio whilst 3DS Max was used for most RCT2 renders. But since RCT2 relies on a lot of graphics from RCT1, there're some inconsistencies in the graphics visible.

## Base Game

A few examples of shadows as they appear in the base game:

![image](https://user-images.githubusercontent.com/2348094/143770969-a58c0794-b073-4f5e-9f6b-d860eda961dd.png)

_Graphics with shadows from Raydream Studio_



![image](https://user-images.githubusercontent.com/2348094/144715252-ab4b7e45-c83d-4c0d-b482-d2929f9df487.png)

_Graphics with shadows from 3DS Max_

Shadows from Raydream Studio are hard shadows whereas the shadows from 3DS Max appear to be soft shadows.
Another notable difference is that some objects rendered with Raydream Studio appear to have two shadows instead of one. This is possibly due to a technical limitation of not being able to disable shadows on spotlights used to highlight additional detail on larger models.

## Light Angle

We can try to deduce the angle of the light that is casting these shadows using some basic geometry:

![image](https://user-images.githubusercontent.com/2348094/144715575-af6714c0-14ec-4e96-891b-3b14936cfdd1.png)

RCT1:
- view space delta X = 51
- view space delta Y = 21
- world space delta Y = 24.249

Based on these distances the shadow would imply a light angle of about 25.43° for RCT1

![image](https://user-images.githubusercontent.com/2348094/144715541-912d8b04-ddb8-42c3-8105-bc148e078066.png)

RCT2:
- delta X = 20
- delta Y = 10
- world space delta Y = 11.547

Based on these distances the shadow would imply a light angle of about 30° for RCT2

The light being at a different angle between RCT1 and RCT2 is especially noticeable on round objects:

![image](https://user-images.githubusercontent.com/2348094/162629998-aecc9a1b-c2ee-4db8-bd27-eea00b738b0c.png)

## Rides

Most flat rides appear to show signs of shadows. 

![image](https://user-images.githubusercontent.com/2348094/144717556-ba9af8dd-0a49-427e-8042-d3d57324d9e2.png)

_The leftmost bench has a shadow of the yellow structure._

![image](https://user-images.githubusercontent.com/2348094/144717585-6fa81959-81ca-4d14-bcae-55b4d520d111.png)

_Peeps do not cast shadows but are affected by shadows from the ride._

Harder to see is whether or not ride vehicles have shadows. Upon close inspection signs of shadows can be found on some ride vehicles.

![Evidence](https://user-images.githubusercontent.com/2348094/144717625-004eb61c-e8c0-4e55-9533-ca2b7a4e1d1e.gif)

_You can see a shadow of the restraints moving to the left of the front row restraints._

![image](https://user-images.githubusercontent.com/2348094/144717693-a2c8716e-e3bb-4e5d-853b-036beddb9b12.png)

_At this angle, a shadow of the cabin is expected but not visible._

## RCT2 Expansions

The RCT2 expansion packs are graphically very inconsistent with the base game. Whilst they should not be used as a reference for replicating the style, they still offer a good insight into what might happen when it isn't done within the nostalgic style of the base game.

![image](https://user-images.githubusercontent.com/2348094/143771143-40418aa4-e56f-4625-b7eb-0505013a8db6.png)

* The insect has a black drop shadow. Shadows generally aren't dark enough to turn black in the base game. Additionally, the drop shadow onto an invisible floor limits how the piece can be used in a build.
* The column piece does not have enough ambient light, causing the entire left side to be unreadable. The base game rarely lets this happen. Simon Foster used additional filler lights when areas were too dark[1].
* The angle of the sun on the castle corner is further towards the camera than in the base game.

### References

[1] Simon Foster - https://www.youtube.com/watch?v=p6Fci7NWYUo
> Use the same lighting rig for all your work. Set up a set of lights for your main light direction but also use filler lights to catch details in the shadows.
