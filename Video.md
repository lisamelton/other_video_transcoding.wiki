# Video encoder and decoder configuration

The `other-transcode` tool automatically selects a platform-specific hardware video encoder and determines target video bitrate based on the size of the input, so using it can be as simple as this:

    other-transcode C:\Rips\Movie.mkv

If no hardware video encoder is available, the [`x264`](https://en.wikipedia.org/wiki/X264) software video encoder is selected as a fallback.

The default video format is [H.264](https://en.wikipedia.org/wiki/Advanced_Video_Coding) because it's available on all supported hardware encoders. It's also usually faster than encoding in [HEVC](https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding) format.

## Encoder options

Providing your hardware supports it, you can select HEVC format with the `--hevc` option:

    other-transcode --hevc C:\Rips\Movie.mkv

Using the `--hevc` option with the [Nvidia NVENC](https://en.wikipedia.org/wiki/Nvidia_NVENC), [Intel Quick Sync Video](https://en.wikipedia.org/wiki/Intel_Quick_Sync_Video) or [`x265`](https://en.wikipedia.org/wiki/X265) encoders will automatically select 10-bit output and lower target bitrates by 25%.

The 10-bit HEVC format is superior in quality to H.264 because it significantly reduces the risk of [color banding](https://en.wikipedia.org/wiki/Colour_banding).

An additional quality improvement, temporal AQ (Adaptive Quantization), is available for HEVC encoding when using Nvidia GeForce GTX 1660 or later video cards by adding the `--nvenc-temporal-aq` option:

    other-transcode --hevc --nvenc-temporal-aq C:\Rips\Movie.mkv

Because more than one hardware video encoder is often available and because software video encoders are usually available, these options can override automatic selection:

Option | Encoder
--- | ---
`--vt` | [Apple VideoToolbox](https://developer.apple.com/documentation/videotoolbox)
`--nvenc` | Nvidia NVENC
`--qsv` | Intel Quick Sync Video
`--amf` | [AMD Video Coding Engine](https://en.wikipedia.org/wiki/Video_Coding_Engine)
`--vaapi` | [Video Acceleration API](https://en.wikipedia.org/wiki/Video_Acceleration_API)
`--x264` | `x264` software H.264
`--x265` | [`x265`](https://en.wikipedia.org/wiki/X265) software HEVC

The `x264` software video encoder has two other useful options available which can also be used together:

Option | Purpose
--- | ---
`--x264-avbr` | Use average variable bitrate (AVBR) ratecontrol
`--x264-quick` | Increase encoding speed with no perceptible loss in video quality,<br>avoiding quality problems with some encoder presets

## Decoder options

By default, hardware video decoding is only leveraged to accelerate the processing of input video formats like [VC-1](https://en.wikipedia.org/wiki/VC-1). Use the `--decode all` option and argument to process all video input formats. However, be aware that using `--decode all` may actually slow things down, depending on the format and the hardware available.

If a Nvidia video card is available then using the `--cuvid` option will try to use that card to accelerate decoding. Again, be aware that using `--cuvid` may actually slow things down for some inputs.
