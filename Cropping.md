# Cropping video

Blu-ray Discs and DVDs, especially those containing theatrical film releases, often have black bars at the top and bottom of the video. Others might have black bars on the left and right. This is because the [aspect ratio](https://en.wikipedia.org/wiki/Aspect_ratio) of the original video doesn't match the standard aspect ratio on the disc.

Cropping the transcoded video can eliminate these black bars, _but doing so is completely optional._

For video output in [H.264](https://en.wikipedia.org/wiki/Advanced_Video_Coding) format, cropping can often slightly improve transcoding performance. But this is not always true for output in [HEVC](https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding) format. Sometimes _not_ cropping is faster.

_Be warned that cropping when also burning an image-based subtitle into the video track might cause all or part of that subtitle to be removed._

The `other-transcode.rb` tool can automatically detect video crop geometry more accurately than many other programs. While it's not perfect and should not be trusted without review, a crop can be detected and applied in a single pass like this:

    other-transcode.rb --crop auto C:\Rips\Movie.mkv

To preview the detected crop without transcoding the media, use:

    other-transcode.rb --preview-crop C:\Rips\Movie.mkv

This prints commands for the [`mpv`](https://mpv.io/) tool to the console which can then be copied and pasted allowing that preview.

Crop geometry can also be specified using either [FFmpeg](http://ffmpeg.org/)- or [HandBrake](https://handbrake.fr/)-style syntax, meaning `WIDTH:HEIGHT:X:Y` like this:

    other-transcode.rb --crop 1920:800:0:140 C:\Rips\Movie.mkv

...or `TOP:BOTTOM:LEFT:RIGHT` like this:

    other-transcode.rb --crop 140:140:0:0 C:\Rips\Movie.mkv
