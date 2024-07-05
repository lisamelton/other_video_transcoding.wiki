# Installing on Windows

> [!WARNING]
> _Avoid installing within [virtual machines](https://en.wikipedia.org/wiki/Virtual_machine) such as the [Windows Subsystem for Linux](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) since access to hardware video encoders may not be allowed, severely impacting performance._

See the "Installation" section of the "[README](https://github.com/lisamelton/other_video_transcoding/blob/master/README.md)" document for installing Ruby and the `other-transcode.rb` tool.

The `ffprobe.exe`, `ffmpeg.exe`, `mkvpropedit.exe` and `mpv.exe` programs must be installed manually on Windows if a package manager is not available.

On Window 10:

1.  Download a statically linked, stable version of FFmpeg here:

    https://ffmpeg.org/download.html

    Do _not_ download a "shared" version. The static version will include both the `ffprobe.exe` and `ffmpeg.exe` programs within a single `.zip` file.

1.  Download a portable version of MKVToolNix here:

    https://www.fosshub.com/MKVToolNix.html

    Do _not_ download the installer. The portable version will include the `mkvpropedit.exe` program within a `.7z` file. The [7-Zip](https://www.7-zip.org/) program is needed to decompress that archive. Download and install it too, if necessary. 

1.  Download the `mpv` program here:

    https://sourceforge.net/projects/mpv-player-windows/files/

1.  Create a `C:\bin` directory.<sup>1</sup>

1.  Add that `C:\bin` directory to "Path" in the system environment variables:

    1.  Open "Settings" from the "Start" menu.

    1.  Search for "Edit the system environment variables" and select the result.

    1.  Click on the "Environment Variables..." button in the "Sytem Properties" dialog which appears.
    
    1.  Select "Path" from the list in the "Environment Variables" dialog which appears.

    1. Click on the "Edit" button just below that list.

    1. Click on the "New" button in the "Edit environment variable" dialog which appears.

    1. Add `C:\bin` and click the "OK" button to confirm.

    1. Click the "OK" button of the "Environment Variables" dialog.

    1. Click the "OK" button of the "System Properties" dialog.

    1. Close the "Settings" window.

    1. Close any open PowerShell and `cmd.exe` windows.

1.  Extract the `ffprobe.exe`, `ffmpeg.exe`, `mkvpropedit.exe` and `mpv.exe` programs from their various archives.

1.  Move all these programs into the `C:\bin` directory.

1.  Open a new PowerShell window and make certain that each program runs from the command line without a path prefix:

        ffprobe -version
        ffmpeg -version
        mkvpropedit --version
        mpv --version

    Note the slight difference in the spelling of those options.

* * *

1.  The `C:\bin` directory name is completely arbitrary and changeable. But it's best if the name doesn't contain spaces or other special characters.
