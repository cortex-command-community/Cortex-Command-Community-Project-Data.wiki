# Introduction

This is GIMP.

![gimp](https://user-images.githubusercontent.com/32989873/203627985-278ee1cb-668d-4320-9649-5cb29bc53f04.png)

GIMP is completely free and one of the few programs that can be used to create sprites for CCCP, but it's often a daunting program to learn for newcomers.

The upside is that you need less than 1% of what GIMP's capable of in order to sprite like a pro for CCCP, and this tutorial has an image for every step, but if you get stuck please do tell me where on Discord (#MyNameIsTrez1585) so I can prevent future people from getting stuck. :)

# Why GIMP

The reason why you should use GIMP instead of Paint/Paint3D/Paint.net/etc. is because those other programs don't support indexed color mode.

If your image isn't in indexed color mode, it'll look corrupted in-game.

Pixels in most images are stored using one byte (256 values) for the red channel, one for the green channel, and one for the blue channel, totaling 3 bytes (16 million values).

CCCP's indexed images however only use 1 byte per pixel. This means its images are thrice as small, but it also means that you can only draw sprites with the 256 colors of the game's palette.

# Getting started

[Download GIMP](https://www.gimp.org/downloads/).

Let's say we want to draw this sprite:

![checkbox001 - Copy](https://user-images.githubusercontent.com/32989873/203626729-1a359378-ef56-4bf6-b28c-e151ea895e71.png)

Right-click this empty spritesheet and select `Save image as...`

Note: **_DO NOT_** use the `Copy image` option since it doesn't retain the image's palette, breaking the image.

![empty-spritesheet](https://user-images.githubusercontent.com/32989873/203638821-e46c71dc-b7d5-45bc-a810-e659ccad939a.png)

Drop the downloaded image on top of GIMP to open it.

![image](https://user-images.githubusercontent.com/32989873/203639982-f9b6bbfa-0d08-4e3d-8f5d-b813542d7728.png)

Zoom into the color palette area in the top-left of the image by holding the `Ctrl` key down and scrolling up and down with your mousewheel.

![image](https://user-images.githubusercontent.com/32989873/203639877-1a3b5be1-040f-46ef-b794-949b18f7d781.png)

Pick a color to draw with by clicking the `Windows` button at the top of GIMP, then `Dockable Dialogs` and then picking `Tool Options` at the top.

![image](https://user-images.githubusercontent.com/32989873/203640147-e94c6c65-787a-42a9-bb21-a73a4437cea1.png)
