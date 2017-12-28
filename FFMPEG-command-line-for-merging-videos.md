This is the command you are going to want to use for merging (concatenating) videos:

`ffmpeg -f concat -safe 0 -i {videoLocationList.txt} -c copy {outputFileName.mp4}`

NOTE: This is called the demuxer method in ffmpeg - which allows videos in different format but using the same codec to be merged.

NOTE: Remove the `{}`s in the sample command before use.

----

For the format of the `fileLocation.txt`, please see: https://github.com/inDream/dash-up/wiki/File-list.txt-format