# Built-in FFmpeg 9.1

Flow Send calls FFmpeg as a separate program for frame rate checks, JPEG previews and thumbnails. The installer contains a Windows x64 build of [FFmpeg](https://ffmpeg.org/) under the [GNU LGPL 2.1 or later](../licenses/FFmpeg-LGPL-2.1.txt). No upstream source files were changed. The [release ZIP](https://github.com/zzenitsa/flow-send/releases/download/v3.4/Flow-Send-Windows-x64.zip) contains the matching source archive, this build recipe and the license. The separate EXE contains the same decoder. The FFmpeg project has no affiliation with Flow Send.

## Rebuild

Extract the original [source archive](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz). The SHA-256 of `ffmpeg-9.1.tar.xz` is `1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433`. In an MSYS2 UCRT64 shell with GCC 16.2.0, GNU Make 4.4.1 and binutils, run these commands from the extracted source directory.

~~~sh
sh configure --arch=x86_64 --target-os=mingw32 --cc=gcc --disable-autodetect --disable-network --disable-doc --disable-debug --disable-x86asm --disable-shared --enable-static --enable-w32threads --disable-everything --disable-ffplay --disable-ffprobe --disable-avdevice --enable-ffmpeg --enable-protocol=file,pipe --enable-demuxer=mov,matroska,asf,avi,flv,mpegps,mpegts,mxf,ogg,h264,hevc --enable-decoder=h264,hevc,mpeg1video,mpeg2video,mpeg4,mjpeg,mjpegb,vp8,vp9,wmv1,wmv2,wmv3,vc1,flv,h263,msmpeg4v2,msmpeg4v3,prores,dnxhd,theora,rawvideo,ffv1,av1 --enable-parser=h264,hevc,mpeg4video,mpegvideo,mjpeg,vp8,vp9,vc1,av1 --enable-encoder=mjpeg --enable-muxer=image2pipe --enable-filter=scale,thumbnail,format,null,trim,fps,transpose,hflip,vflip,rotate,crop,pad,buffer,buffersink,metadata --extra-cflags=-O2 --extra-ldflags=-static
make -j12 ffmpeg.exe
~~~

The distributed decoder's SHA-256 is `1dfb223a6c7c62d38dfc601d53dab66faaabb9c3325472a73c79ff3284f8b0ca`. Build timestamps can change the binary hash. To substitute a different build, select a trusted local `ffmpeg.exe` under **Channels and video**. The settings also offer detected installations, including Topaz Video AI. Flow Send records a fingerprint after confirmation. The built-in program is extracted only when needed and has network protocols disabled.

The decoder is a limited build intended for FlowFrames previews. It supports common H.264, HEVC and MPEG-4 sources. For other codecs, select a compatible FFmpeg build. No external copy is downloaded or run by the search.
