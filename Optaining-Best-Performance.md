In order to obtain the same performance as shown in the videos, consider the following:

* Use a global shutter camera (we use a grayscale matrix-vision bluefox camera, WVGA resolution).
* Set the framerate of the camera as high as possible (we use 70fps).
* Depending on your camera driver it might be better to manually fix the shutter speed and gain to avoid flickering.
* For higher robustness, you can increase the number of tracked features by setting the parameter `svo/max_fts` to 180.