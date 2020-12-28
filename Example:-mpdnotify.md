This script writes into xnotify's pipe the artist, album and title of the song currently playing by `mpd(1)` and the path to its album art, if available. (Ignore the notification warning that a screenshot is to be taken on the image below).

![DOOM playing!](https://user-images.githubusercontent.com/63266536/103185430-55755c80-48b4-11eb-83ee-123418453ffc.png)

```shell
#!/bin/sh
# mpdnotify - popup notification of current playing song
# this file is in public domain

# Edit these variables to your Music directory and the path to the cover art
musicpath="$HOME/Music"
coverfile="$HOME/.cache/cover.png"

test -n "$XNOTIFY_FIFO" || { echo 'mpdnotify: $XNOTIFY_FIFO not set' >&2 && exit 1; }
trap 'rm -f $coverfile' EXIT
while s="$(mpc current --wait -f 'TAG:mpd\t%artist%\t%album%\t[[%title%]|[%name%]|[%file%]]')"
do
	if ffmpeg -y -i "$musicpath/$(mpc current -f '%file%')" -f image2 "$coverfile" 2>/dev/null
	then
		printf 'IMG:%s\t%s\n' "$coverfile" "$s" >"$XNOTIFY_FIFO"
	else
		printf '%s\n' "$s" >"$XNOTIFY_FIFO"
	fi
done
```