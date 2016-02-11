I have a separate raspberry pi 2 running ffmpeg that records the live streams from all the instances of mjpg-streamer. I run this script once an hour using cron for each of the webcams.

<pre>
ffmpeg -f mjpeg -r 10 -i URL_TO_STREAM -r 10 -s 640x480 -y -t 3600 FILE.avi &
</pre>

The install guide at [ffmpeg.org](https://trac.ffmpeg.org/wiki/CompilationGuide/Ubuntu) for ubuntu worked perfectly and also provided working alsa input if that is required.