# MKV to MP3 Converter

Convert MKV audio to MP3 with Audio Extractor for Chrome. Open a local Matroska video, choose the MP3 bitrate, and save its selected soundtrack as stereo audio. Optional range controls help you create a listening excerpt from a lecture, interview, or other recording.

Download: https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github

[![Alt text](https://developer.chrome.com/static/docs/webstore/branding/image/HRs9MPufa1J1h5glNhut.png)](https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github)

## MP3 audio from a Matroska video

MKV is a flexible container used for video recordings and media collections. It can carry video, several audio tracks, and subtitles in the same file. When you need the sound from a small local MKV recording, an MP3 export provides a separate file for a compatible player.

A saved lecture can become a listening reference. An interview excerpt can be passed to someone reviewing the conversation. A short demonstration can supply audio notes for your next editing step. Pick a recording whose selected soundtrack contains the material you need.

## Check the default audio track

The extension uses the MKV track marked as default. When there is no marked default, it uses the first audio track. This matters for files containing multiple languages or commentary tracks. Check the track arrangement in your source material when the exported audio differs from the one you expected.

The output is stereo. Multichannel material is encoded into that stereo result, so consider where and how you will listen to it.

## Convert MKV to MP3

1. Open Audio Extractor from its Chrome toolbar icon.
2. Choose or drop an MKV file saved on your computer.
3. Select **MP3** and choose **128**, **192**, **256**, or **320 kbps**.
4. To keep an excerpt, enable **Extract a time range** and enter start and end times in seconds.
5. Select **Extract audio** and wait for the MP3 download.

Chrome may be unable to preview some MKV video codecs. Extraction uses the bundled audio engine, so preview availability and audio compatibility are separate checks. An extraction attempt can still be useful when the workspace reports an unavailable preview.

## Choose an output size

A ten-minute MP3 at 192 kbps contains approximately **14.4 MB** of encoded audio data. At 128 kbps it is about **9.6 MB**, and at 320 kbps about **24 MB**, before small file overhead. For a long conversation, selecting one answer or segment also reduces the output duration.

MP3 encoding uses the sound already present in the MKV. A higher bitrate cannot restore missing detail or change which audio track the file marks as default.

## File requirements

The full MKV must be within **128 MiB** and contain a supported audio track. Output is limited to **256 MiB**. Work with one local video at a time. Processing stays on your device and remains available offline after the extension is installed.

**[Open Audio Extractor in the Chrome Web Store](https://chromewebstore.google.com/detail/audio-extractor-from-vide/gihfgfnkcmnlcockcjnackjddblpocjk?utm_source=github)**
