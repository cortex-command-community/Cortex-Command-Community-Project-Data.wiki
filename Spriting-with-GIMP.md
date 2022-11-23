# Introduction

This is GIMP.

![gimp](https://user-images.githubusercontent.com/32989873/203627985-278ee1cb-668d-4320-9649-5cb29bc53f04.png)

GIMP is completely free and one of the few programs that can be used to create sprites for CCCP, but it's often a daunting program to learn for newcomers.

The upside is that you need less than 1% of what GIMP's capable of in order to sprite like a pro for CCCP, and this tutorial uses screenshots every step of the way. If you do manage to get stuck, please do tell me where via Discord (#MyNameIsTrez1585) so I can improve this tutorial. :)

# Why GIMP

The reason why you should use GIMP instead of MS Paint / Paint 3D / Paint.net / etc. is because those other programs don't support indexed color mode.

If your image isn't in indexed color mode, it'll look corrupted in-game.

# But why does the game use indexed color mode

Pixels in most images are stored using RGBA, which have one byte (256 values) for the red channel, one for the green channel, one for the blue channel, and one for the alpha channel, totaling 4 bytes per pixel (16 million colors and 256 transparency levels).

CCCP's indexed images however only use 1 byte *per pixel*. This means its images take up 4 times less storage space! It also means that *only* the 256 colors in the game's palette can be used in sprites.

This is quite limiting because the palette wasn't made very well and misses a lot of normal colors, but it creates the CC look that we all love, and it also means that mods won't ever visually clash too much in style.

The magenta color in the palette's top-left corner is what you use in order to indicate which pixels you want to be transparent in-game.

![image](https://user-images.githubusercontent.com/32989873/203647086-11bce426-7366-4fab-8a33-0c24fbf96d8e.png)

# Getting started

First off, [download GIMP](https://www.gimp.org/downloads/).

Let's say we want to draw this sprite.

![checkbox001 - Copy](https://user-images.githubusercontent.com/32989873/203626729-1a359378-ef56-4bf6-b28c-e151ea895e71.png)

Right-click the empty spritesheet below and select `Save image as...`

Note: **_DO NOT_** use the `Copy image` option since it doesn't retain the image's palette, breaking the image.

![empty-spritesheet](https://user-images.githubusercontent.com/32989873/203638821-e46c71dc-b7d5-45bc-a810-e659ccad939a.png)

Drop the downloaded image on top of GIMP to open it.

![image](https://user-images.githubusercontent.com/32989873/203639982-f9b6bbfa-0d08-4e3d-8f5d-b813542d7728.png)

Zoom into the color palette area in the top-left of the image by holding the `Ctrl` key down and scrolling up and down with your mousewheel.

![image](https://user-images.githubusercontent.com/32989873/203639877-1a3b5be1-040f-46ef-b794-949b18f7d781.png)

If you don't see a GIMP window called `Toolbox` yet, click the `Windows` button at the top of GIMP and click `New Toolbox`.

![image](https://user-images.githubusercontent.com/32989873/203645460-fead95b0-ddd9-4e21-8233-07268e209970.png)

When hovering over any tool its shortcut will be displayed; it says it's `O` for the color picker.

Select the `Color Picker Tool`.

![image](https://user-images.githubusercontent.com/32989873/203645954-aef9d765-4e84-422c-a6f1-58c74f1e3c7f.png)

Click any color in your image. It will show up as the top colored rectangle, which is light green in my case.

![image](https://user-images.githubusercontent.com/32989873/203649633-3b46674a-e6ad-4eda-a62f-cebe396c23fb.png)

Click the arrow in the top-right of this image to swap your current color with your stored one.

![image](https://user-images.githubusercontent.com/32989873/203655426-116db2c5-84b3-46c5-b206-b7ab7ee5aad0.png)

Click a different color in your image.

You have now stored two colors and can quickly swap between them by pressing `X`.

![image](https://user-images.githubusercontent.com/32989873/203649759-8547cfb1-5fad-49f2-9584-79a38bb873db.png)

Click the `Pencil Tool`, or select it by pressing `N`, and start drawing!

![image](https://user-images.githubusercontent.com/32989873/203649920-7e673f45-a2d4-4254-bcb2-8d962267a100.png)

![image](https://user-images.githubusercontent.com/32989873/203650330-848a31b1-9d1a-4ac6-ae94-19cf1a9bd11d.png)

After you're done drawing, make sure to draw any areas you want to be transparent with the magenta color mentioned earlier.

![image](https://user-images.githubusercontent.com/32989873/203650431-1570439c-eaee-4441-a00f-4ed4e27b3197.png)

Click the `Rectangle Select Tool`, or select it by pressing `R`, and select the area of your image that you want to be your sprite.

You can drag the edges and corners of your selected area if you want to change its size.

![image](https://user-images.githubusercontent.com/32989873/203650833-822459f6-b89b-4558-9741-bf7e9956c8d8.png)

![image](https://user-images.githubusercontent.com/32989873/203650869-4ba14292-3fa4-4326-976b-334fe1129c7d.png)

Now click the `Image` button at the top of GIMP and click `Crop to Selection`.

![image](https://user-images.githubusercontent.com/32989873/203651988-e2be8da5-4773-47c4-8549-dc46b1055c0b.png)

Save the image by clicking on the `File` button at the top of GIMP and clicking `Overwrite sprite.png`.

![image](https://user-images.githubusercontent.com/32989873/203655981-f6d96016-2ae8-45b2-aeaf-fca4f662a3ad.png)

You can close GIMP now. When you get this popup just click `Discard Changes`.

The only reason to use `Save As` is if you care about the GIMP-specific metadata of the image being lost, like layer information, but none of the steps in this tutorial have created any metadata you might want to keep.

![image](https://user-images.githubusercontent.com/32989873/203651255-1b42d720-b8d3-4d81-8103-212969e6537d.png)

Congratulations, you've created your first CCCP sprite! 🎉