- This wiki page is used in the TP4

# Camera
- The camera used on the e-puck2 is a `PO8030D` (see datasheet at [http://projects.gctronic.com/E-Puck/docs/Camera/PO8030D.pdf](http://projects.gctronic.com/E-Puck/docs/Camera/PO8030D.pdf))
- It is a 640x480 color camera which uses the DCMI port of the MCU and its angle of view is about 45 degrees

## Reading images with the camera
- In the code given, the camera is configured **once** with the following line in the `CaptureImage` thread:

>### Code block 2
>```c
>//Takes pixels 0 to IMAGE_BUFFER_SIZE of the line 10 + 11 (minimum 2 lines because >reasons)
>po8030_advanced_config(FORMAT_RGB565, 0, 10, IMAGE_BUFFER_SIZE, 2, SUBSAMPLING_X1, >SUBSAMPLING_X1);
>dcmi_enable_double_buffering();
>dcmi_set_capture_mode(CAPTURE_ONE_SHOT);
>dcmi_prepare();
>```

- This configures the camera such that it stores 2 lines of the image (starting from the 10th line from top) taken from the camera, each line being **IMAGE\_BUFFER\_SIZE** long (which is 640 pixels for this TP)
- We need to read at least two lines because of how the camera's library is written
- Thus we ends up with an image of 640x2 pixel, however we only care about one line
- The camera could take images of 640x480 pixels maximum but because of limited space in ram, this resolution can't be reacged (the library limits the size to a total of 19200 bytes)
- The images are in a **RGB565** format -> each pixel takes 2 bytes
- Thus we can capture at maximum images of 9600 pixels
- The DCMI functions are here to configure the driver on the MCU side when **po8030\_advanced\_config()** configures the camera
- Then the following functions are called to start an acquisition (must be done for each image) and to release a semaphore to tell the thread `ProcessImage` a new image is ready :

>### Code block 3
>```c
>//starts a capture
>dcmi_capture_start();
>//waits for the capture to be done
>wait_image_ready();
>//signals an image has been captured
>chBSemSignal(&image_ready_sem);
>```

- Then in the Thread `ProcessImage`, the following functions are used to wait until a new image is ready by using the same semaphore

>### Code block 4
>```c
>//waits until an image has been captured
>chBSemWait(&image_ready_sem);
>//gets the pointer to the array filled with the last image in RGB565    
>img_buff_ptr = dcmi_get_last_image_ptr();
>```

- ⚠ Note that we configure the DCMI driver to use double buffers to capture the images
- This means we can process an image and capture another one in the same time
- With these functions, you can read the pixels stored inside the **img\_buff\_ptr** pointer which acts like an array

## Image format
- A lot of image formats exist. Here, we use the **RGB565** format
- **RGB565** format: uses a 5 bits value for the red, a 6 bits value for the green and a 5 bits value for the blue
- The total makes 16 bits, so each pixel is coded with a 16 bits information describing the intensity of each color
- You can see on figure \ref{fig:rgb565} the binary representation of the RGB565 format

>### Figure 5
>- RGB565 binary representation
>- Taken from http://henrysbench.capnfatz.com/henrys-bench/arduino-adafruit-gfx-library-user-guide/arduino-16-bit-tft-rgb565-color-basics-and-selection/ (Does not work anymore, but useful information can be found here: http://www.barth-dev.de/online/rgb565-color-picker/)
    <p float="left">
    <img src="pictures/epuck2-camera/rgb565.png" alt="drawing" width="700"/>
    </p>