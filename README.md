# raw2dng

Linux utility for converting raw photo files into DNG, TIFF and JPEG formats.

Original repo (Fimagena/raw2dng) had been unmaintained for a decade while it cannot be built any more.

Current repo fixed the build issue and add latest Adobe DNG SDK.

All major dependencies (dng-sdk, exiv2, xmp-sdk, libraw, libjxl) are incl and built static so that this can be built in iOS

**Compile for MacOS:** `cmake`, `make`

**Compile from Library for MacOS:**  clang++ -std=c++17 r2d.cpp -Llib -lraw2dng -lrawConverter -lraw -ldngsdk -ljxl -ljxl_threads -ljpeg -lz -lexpat -lexiv2 -lxmp-sdk -liconv -framework CoreFoundation -framework CoreServices

## Sony ILCE-7CR

The built-in `raw2dng Sony ILCE-7CR` profile uses the Standard Light A (tungsten) and D65 (daylight) color and forward matrices from `Sony ILCE-7CR Adobe Standard.dcp` (2023). It needs no external file. It does not include Adobe's look or hue/saturation tables. An explicitly supplied DCP takes precedence.

The converter uses the shot's white balance and Sony's recorded crop when it fits the active area. It retains Sony optical corrections and private metadata. Black and white levels follow LibRaw's decoded data: full-frame lossless M/S are three-plane LinearRaw with a black level on every plane, while APS-C lossless M can be Bayer.

The [raw.pixls.us](https://raw.pixls.us/) ILCE-7CR reference captures (7031-7039) are all ISO 125. They do not establish a noise curve, baseline exposure, sensor saturation or per-lens calibration. The original ILCE-7's overrides are not applied to this body.

