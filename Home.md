Welcome to the linux-notes wiki!

# Recording screen using ffmpeg
```
ffmpeg -video_size 1366x768 -framerate 25 -f x11grab -i :0.0 -f pulse -ac 2 -i default -vf "scale=1280x720" -af "volume=10dB" output1.mp4
```

# Adding text at given time and duration to an existing video:

## Using multiple lines

following command creates text with font size 56 and lasting for 7 seconds, starting after 1 seconds from start of video:

```
ffmpeg -i output5.mp4 -vf \
"drawtext=text='This is line1':fontcolor=white:fontsize=56:x=(w-text_w)/2:y=h-line_h-140, \
drawtext=text='this is line2':fontcolor=white:fontsize=56:x=(w-text_w)/2:y=h-line_h-80, \
drawtext=text='this is line3.':fontcolor=white:fontsize=56:x=(w-text_w)/2:y=h-line_h-20" -c:a copy output5_new2.mp4

```

## Using text scrolling for larger text

10*n --> to increase speed do 10+ and to decrease speed, do 10-

```
ffmpeg -i output5.mp4 -vf \
"drawtext=text='Correction: It is not used for this purpose. What I meant was that this is also true. There can be multiple issues when discussing about these all things, but it is natural to deal in a simple way.':fontcolor=white:fontsize=56:x='w-(mod(10*n\,w+tw))':y=h-line_h-10:enable='between(t,1,8)'" -c:a copy output5_new2.mp4
```
## Using text to audio:

```
gtts-cli -l en -t co.in --nocheck -f in.txt -o out.mp3
```

# Reduce H.264 video file size
(Using vaapi acceleration)
```
ffmpeg -hwaccel vaapi -vaapi_device /dev/dri/renderD128 -i input.mp4 -vf 'format=nv12,hwupload' -c:v h264_vaapi -b:v 0 -maxrate 3000k -bufsize 6000k -qp 32 converted/output.mp4
```
If input is SD with interlaced content:
```
ffmpeg -hwaccel vaapi -vaapi_device /dev/dri/renderD128 -i input.mpg -vf 'format=nv12,hwupload,deinterlace_vaapi=mode=motion_compensated'   -c:v h264_vaapi -b:v 1M -maxrate 2M  -c:a copy output.mkv
```
If audio needs to be compatible with players (Eg. Bluray)
```
ffmpeg -hwaccel vaapi -vaapi_device /dev/dri/renderD128 -i input.mpg -vf 'format=nv12,hwupload,deinterlace_vaapi=mode=motion_compensated'   -c:v h264_vaapi -b:v 1M -maxrate 2M  -c:a ac3 -b:a 192k -ar 48000 -ac 2 output.mkv
```

# identify the audio monitors

```
pactl list sources | grep -E 'Name:|Monitor of'
```

```
ffmpeg -f pulse -i alsa_output.pci-0000_00_1f.3.analog-stereo.monitor -ac 2 -ar 44100 -b:a 192k out.mp3
```
verify loudness: (a + or - away from 0 indicates correction needed)

```
mp3gain -o out.mp3
```
apply loudness correction automatically:
```
mp3gain -r out.mp3
```
Note: in this case mp3gain saves the existing file with the corrected volume level.
or use ffmpeg:

```
ffmpeg -i out.mp3 -af "loudnorm=I=-14:TP=-1.0:LRA=11" out-loudness-corrected.mp3
```

verify loudness status again:
```
mp3gain -o out.mp3
```

# Overwrite storage with zero file

```
dd if=/dev/zero of=zerofile bs=1M

rm zerofile
```