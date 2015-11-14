# Building OpenCV

After you have built LSW without error, you should be able to build OpenCV by running:
* `./bld_ocv32.sh` (openCV +contrib, -text, -cuda, RELEASE x86 build; Use with `mingw32_shell.bat`)
* `./bld_ocv32d.sh` (openCV +contrib, -text, -cuda, DEBUG x86 build)
* `./bld_ocv64.sh` (openCV +contrib, -text, -cuda, RELEASE x64 build; Use with `mingw64_shell.bat`)
* `./bld_ocv64d.sh` (openCV +contrib, -text, -cuda, DEBUG x64 build)


A 7-zip archive around 20MB will be generated for easy distribution.

## "--enable-make-install" option

The scripts by default do not run ``make install`` but run ``make package`` instead. To enable ``make install`` while __allowing the release build and debug build to coexist__, run the script with an extra option:

```sh
./bld_ocv_32.sh --enable-make-install
./bld_ocv_32d.sh --enable-make-install
```

After that, You can use like this.

```sh
g++ `pkg-config OpenCV --cflags --libs` a.cpp #Release build
g++ `pkg-config OpenCVd --cflags --libs` a.cpp #Debug build
```

Note that manually running ``make install`` will not allow coexistence of both builds due to name conflict of pkg-config file.

## Rebuild/update

The script will perform `make clean` before `git pull`. Nevertheless, if you doubt anything went wrong, just delete the ./ocv(32/64)(d) folders and run the script again.

### List of DLLs generated (28 Oct, 2015):
* libopencv_adas300.dll
* libopencv_aruco300.dll
* libopencv_bgsegm300.dll
* libopencv_bioinspired300.dll
* libopencv_calib3d300.dll
* libopencv_ccalib300.dll
* libopencv_core300.dll
* libopencv_dnn300.dll
* libopencv_dpm300.dll
* libopencv_face300.dll
* libopencv_features2d300.dll
* libopencv_flann300.dll
* libopencv_highgui300.dll
* libopencv_imgcodecs300.dll
* libopencv_imgproc300.dll
* libopencv_line_descriptor300.dll
* libopencv_ml300.dll
* libopencv_objdetect300.dll
* libopencv_optflow300.dll
* libopencv_photo300.dll
* libopencv_reg300.dll
* libopencv_rgbd300.dll
* libopencv_saliency300.dll
* libopencv_shape300.dll
* libopencv_stereo300.dll
* libopencv_stitching300.dll
* libopencv_structured_light300.dll
* libopencv_superres300.dll
* libopencv_surface_matching300.dll
* libopencv_tracking300.dll
* libopencv_video300.dll
* libopencv_videoio300.dll
* libopencv_videostab300.dll
* libopencv_xfeatures2d300.dll
* libopencv_ximgproc300.dll
* libopencv_xobjdetect300.dll
* libopencv_xphoto300.dll
* opencv_ffmpeg300_64.dll