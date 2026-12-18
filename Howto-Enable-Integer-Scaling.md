# Integer Scaling

Integer scaling is a technique used in computer graphics to provide a clearer and sharper image when upscaling. Here are some of its benefits:

* Pixel-Perfect Upscaling: Integer scaling maintains the original pixel grid structure, which means each pixel in the original image is represented by a block of pixels in the upscaled image. This results in a crisp and clear image, especially beneficial for pixel art and retro games.

* No Blurring: Unlike other upscaling methods that can introduce blurring, integer scaling keeps the image sharp. This is because it multiplies the original pixels by a whole number, avoiding the need for interpolation which can cause blurring.

* Aspect Ratio Preservation: Integer scaling ensures that the aspect ratio of the original image is preserved, preventing any distortion in the upscaled image.

Amiberry has support for Integer Scaling since versions 6.3.3 and 5.7.3

## How to enable Integer Scaling in Amiberry

![DisplayPanel](https://github.com/BlitterStudio/amiberry/assets/3877365/a22cad90-e0d4-4abc-aa41-287170b5f16d)

To enable Integer Scaling in Amiberry, choose `Integer` as the **Scaling method** in the [Display](https://github.com/BlitterStudio/amiberry/wiki/GUI-Display) panel. A few more options help get the best results out of this method:

* Enable `Integer` as the scaling method, in Display -> Scaling method. This can also be set as the default option if you want, by modifying the relevant option in `amiberry.conf`: set `default_scaling_method=2` there.

* Set screen mode to `Full-window`. This will scale the output to your monitor's current resolution. You can set `Full-window` to be the default screen mode if you want, by editing the relevant `amiberry.conf` option: set `default_fullscreen_mode=2` there.

* Enable `Auto Crop` in the [Filter](https://github.com/BlitterStudio/amiberry/wiki/GUI-Filter) panel. This option could help get the best results, as it will crop out any unused pixels from the screen. In games that only used 320x200 for example, this will allow you to crop out the rest of the image and scale the result. Of course, the results depend on what is actually used on-screen, it will not always be perfect. You can enable Auto-Crop by default if you want, by editing the relevant `amiberry.conf` option: set `default_auto_crop=yes` there.


RTG screen modes have their own **Integer scaling** setting in the [RTG](https://github.com/BlitterStudio/amiberry/wiki/GUI-RTG) panel.
