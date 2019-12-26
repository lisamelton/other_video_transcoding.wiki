# Platform recommendations and caveats

The `other-transcode` tool works on Windows, Linux and macOS with a variety of hardware video encoders. However, not all operating system and hardware platforms are created equal.

Testing has shown that the [Nvidia NVENC](https://en.wikipedia.org/wiki/Nvidia_NVENC) video encoder produces the best quality at the fastest speeds.

## Recommendations

The recommended configuration when using `other-transcode` is:

* Windows
* Nvidia video card (GeForce GTX 1050 or better<sup>1</sup>)
* Intel CPU with 4th-generation Core or better / AMD Ryzen 5 or better

If a Nvidia video card is not available then using the [Intel Quick Sync Video](https://en.wikipedia.org/wiki/Intel_Quick_Sync_Video) encoder is a reasonable second choice, making this the recommended configuration:

* Windows
* Intel CPU with 7th-generation Core or better<sup>2</sup>

With those configurations, transcoding to 10-bit [HEVC](https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding) format is possible like this for Nvidia NVENC:

    other-transcode --nvenc --hevc C:\Rips\Movie.mkv

And like this for Intel Quick Sync Video:

    other-transcode --qsv --hevc C:\Rips\Movie.mkv

Using the `--hevc` option with either of these encoders will automatically select 10-bit output and lower target bitrates by 25%.

HEVC encoding will be slower than using the default [H.264](https://en.wikipedia.org/wiki/Advanced_Video_Coding) format, but 10-bit HEVC is superior in quality because it significantly reduces the risk of [color banding](https://en.wikipedia.org/wiki/Colour_banding).

## Caveats

While it's possible to use Nvidia NVENC on Linux, setup is very difficult because it requires a custom build of [FFmpeg](http://ffmpeg.org/) and may need special drivers.

The Linux platform also restricts tuning the quality of Intel encoders by requiring access through [VAAPI](https://en.wikipedia.org/wiki/Video_Acceleration_API), an abstract Video Acceleration API.

[Apple VideoToolbox](https://developer.apple.com/documentation/videotoolbox) is the only hardware video encoder available on macOS. And although it can produce good quality, it's not possible to further improve that quality via tuning.

Because Apple VideoToolbox requires 10-bit input to produce 10-bit output, it's not possible to transcode Blu-ray Disc and DVD video input to 10-bit HEVC format using it.

Hardware decoding to speed the processing of input video formats like [VC-1](https://en.wikipedia.org/wiki/VC-1) is also not possible using Apple VideoToolbox.

* * *

1. [Nvidia Video Encode and Decode GPU Support Matrix](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix)
2. [Hardware-accelerated video compression and decompression algorithms present in Intel Quick Sync Video](https://en.wikipedia.org/wiki/Intel_Graphics_Technology#Capabilities_.28GPU_video_acceleration.29)
