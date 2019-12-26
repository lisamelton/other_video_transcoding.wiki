# Target video bitrates

The `other-transcode` tool targets a specific video bitrate, rather than a fixed quality level, using an average bitrate (ABR) ratecontrol system. That target is selected automatically based upon the resolution of the input video and any scaling applied to the output. When 10-bit [HEVC](https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding) encoding is used, all resolution-specific default targets are lowered by 25%:

Input resolution | Target video bitrate | 10-bit HEVC target
--- | --- | ---
1080p (Blu-ray video) | 8000 Kbps | 6000 Kbps
720p | 4000 Kbps | 3000 Kbps
480p (DVD video) | 2000 Kbps | 1500 Kbps

Testing has shown that these default target video bitrates provide transparency when using hardware encoders, meaning that the transcoded output is high enough quality to be mistaken for the originals.

But lower targets for some inputs might look acceptable, so the `--target` option is available to override the default:

    other-transcode --target 5000 C:\Rips\Movie.mkv

The scope of a custom target can even be restricted to a specific input resolution:

     other-transcode --target 1080p=5000 C:\Rips\Movie.mkv

Or more than one resolution for multiple inputs:

     other-transcode --target 1080p=5000 --target 480p=1250 C:\Rips\*.mkv
