# gpu-screen-recorder

gpu-screen-recorder -w screen -k h264 -fm cfr -a "$(pactl get-default-sink).monitor" -o recording_h264_cfr.mkv

gpu-screen-recorder -w screen -k h264 -fm vfr -a "$(pactl get-default-sink).monitor" -o recording_h264_var.mkv

gpu-screen-recorder -w screen -k h264 -fm content -a "$(pactl get-default-sink).monitor" -o recording_h264_content.mkv

# wl-screenrec

wl-screenrec --low-power=off --codec avc -f out.mkv


# Misc

ffmpeg -i input_h264_content.mkv -target pal-dvd -q:v 3 -aspect 16:9 -c:a ac3 -b:a 192k -ar 48000 pal-out.mpg 