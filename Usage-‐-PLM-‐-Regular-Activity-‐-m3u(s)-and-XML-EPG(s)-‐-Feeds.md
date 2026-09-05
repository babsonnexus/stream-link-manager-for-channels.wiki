### Overview and Playlist Behavior

Which types of [m3u playlists and XML guide data](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Regular-Activity-%E2%80%90-m3u(s)-and-XML-EPG(s)) get generated is dependent upon the "Playlist Behavior" and "Feed(s)" that you choose. These can be found on the PLM `Summary` page as part of the `Feeds and Playlists` settings.

![](https://github.com/user-attachments/assets/f3dcc7be-4c6b-4a80-bee4-8d915b6866dc)

The Feed options are discussed in detail below. No matter which Feed(s) you choose, though, they are constrained by what is selected from the `Playlist Behavior` dropdown.

![](https://github.com/user-attachments/assets/a6af1976-1d09-473d-a215-a903b105b6a1)

By default, the Gracenote and Non-Gracenote stations are separated into their own specific playlists. However, you have the ability to select generating playlists that are a combination of Gracenote and Non-Gracenote stations, either in addition to or in place of the default setting. No matter which Feed(s) you have, they all will follow this rule. Just note that the more playlists that require XML guide data, the longer the generation process may take.

### Default Feed(s)

Out of the box, the "Default" feed is active, although this can be disabled at any time. The "Default" feed consists of playlists that reflect the following process:

1. Go through each Parent station
2. Find the highest priority Child stations that is not "Disabled" (either manually or by testing)
3. If no available Child stations are found, the Parent is skipped
4. If one is found, add it to the appropriate list type (HLS, MPEG-TS, STRMLNK; Gracenote vs. Non-Gracenote or combined there within)
5. Parse those lists out to final m3u(s) and XML guide(s)

The end result is that if you have multiple copies of a particular station, you end up with the highest priority one available. For instance, if you have something like "HGTV" on Channels TVE, ADBTuner, Roku Bridge, and PrismCast (in that preference order), then if the Channels TVE option is accessible, the resulting final station will point to the Channels TVE link. If it is not accessible for whatever reason, then it will receive the ADBTuner link instead. More so, since the Channels TVE source playlist is HLS by default, and ADBTuner is MPEG-TS, then the station moves from the a HLS m3u to a MPEG-TS one. The bottom line is that you end up with a single station that refers to a specific source, with nothing in the middle.

### Fallback Feed(s)

This is as opposed to the "Fallback" feed option. Here, the process is similar, but not exact. It starts the same, but then:

4. If one is found, break it out to the appropriate list type (non-STRMLNK or STRMLNK; Gracenote or combined if any Child or the Parent has Gracenote IDs, otherwise non-Gracenote)
5. Parse those lists out to a final MPEG-TS and STRMLNK m3u(s) and XML guide(s), with a special link for each resulting station

Here, it does not matter if you have multiple copies of a particular station; it is actually encouraged. Instead of getting a URL directly to one source, PLM acts an intermediary with its own specialized link, like this:

```
#EXTINF:-1 tvc-guide-title="HGTV" channel-id="plm_0204" tvg-id="6104" tvg-name="HGTVD" tvg-logo="https://tmsimg.fancybits.co/assets/s49788_ll_h15_ab.png?w=360&h=270" tvg-chno="1204" channel-number="1204" tvg-description="No description available..." tvc-guide-description="No description available..." group-title="HD" tvc-guide-stationid="49788" tvc-guide-art="" tvc-guide-tags="" tvc-guide-genres="" tvc-guide-categories="" tvc-guide-placeholders="" tvc-stream-vcodec="" tvc-stream-acodec="",HGTV
http://localhost:7901/playlists/streams/fallback?parent=plm_0204
```

What happens when this link is engaged is that PLM undertakes a process to verify, in priority order, if the child station is functioning as expected. If it is, it then passes on that link to the consuming media tool, like Channels DVR. If it finds the station is unavailable, then it moves on to the next one in order, repeating the process until it finds one or exhausts all potential child stations. In other words, something like Channels DVR calls "HGTV". It hits this link in PLM, which then tests the "Channels TVE" source and finds it is working. At that point, PLM parses the "Channels TVE" URL to Channels DVR and it starts playing. Conversely, if it finds the "Channels TVE" source is unavailable, it then proceeds to ADBTuner and returns that one if a test reveals it is available. But let's say all ADBTuner tuners are in use. In that case, it will then move down to Roku Bridge and go through the same analysis. Therefore, instead of there being "one version of the truth" like the "Default" feed, there are endless possibilities depending upon your setup.

The tradeoff is that you must use PLM as the middleman and that it can take longer to tune to a specific station, especially if it has to go through multiple options. That said, if a Parent only has one active Child, there is an option to bypass getting the fallback link and instead get the direct one in the playlist, thus speeding up tuning.

![](https://github.com/user-attachments/assets/370e85d8-1b09-4ffe-94d2-3e2f7b98351a)

This can be especially useful for things like security cameras that use the `rtsp` carrying standard. Channels DVR can parse `rtsp` when it is called directly, but unable to do so when `http` forwards to it, thus making the need for a direct link higher.

Beyond this, there are a number of prerequisites to consider before jumping in to using the "Fallback" feed.

### Fallback - Setting Stream Type

As shown above, there is no HLS option in the "Fallback" feed; the choices are either a STRMLNK or MPEG-TS. Although Channels DVR claims a requirement of a list being either HLS, MPEG-TS, or STRMLNK, in practice it has been found that 90%+ of HLS streams can be understood by the MPEG-TS mechanism. As such, the "Fallback" feed has been set up only as MPEG-TS in order to mix both sources together. That said, if a MPEG-TS option is available for a source playlist, it should be used. As a best practice, this includes:

#### ADBTuner

This is MPEG-TS by default and requires no changes. However, you may want to modify the Docker container to include the environment variable setting for `KNOWN_STREAM_DEFAULT_TIMEOUT`:

![](https://github.com/user-attachments/assets/77341b41-e6e7-40fa-ad52-f34b2b333716)
![](https://github.com/user-attachments/assets/47ab2502-fcbc-4e4a-8ab0-6916d76ba661)

This is the amount of time ADBTuner keeps a tuner alive after a disconnect. In the event that a playback client like Channels DVR loses the resulting ADBTuner stream for a moment, it is useful to keep it running for a quicker reconnect. In the example shown above, it was set to 60 seconds, but it could be more or less depending upon your needs and acceptable risk level.

#### Channels TVE

Add `?format=ts` to the default link and change the `Stream Format` to MPEG-TS.

![](https://github.com/user-attachments/assets/1ada0786-f6e1-46e3-a605-8b075d190c30)

#### EPlusTV

Although this is HLS, it plays with no issue in MPEG-TS.

#### FastChannels

Although this is HLS, it plays with no issue in MPEG-TS.

#### HD HomeRun

This is MPEG-TS by default and requires no changes.

#### PLM Streaming Stations

It is highly recommend to make sure all of these use the `Live Stream (MPEG-TS)` option instead of the `Live Stream (HLS)` option to avoid any conflicts.

#### PrismCast

Use **[Child Station Mappings](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Manage-Playlists-%E2%80%90-Child-Station-Mappings)** to convert to the built-in MPEG-TS format:

* **IF 'Source Playlist' is:** `Prismcast`
* **AND field is:** `URL`
* **THEN check IF field:** `Matches REGEX...`
* **THIS value:** `/hls/([^/]+)/stream\.m3u8`
* **IF TRUE, THEN change field:** `Source Field`
* **BY:** `Replacing string/pattern with...`
* **THIS value:** `/stream/\1`
* **AND set 'Parent' to:** `Manual Assignment`
* **AND set 'Stream Format Override' to:** `None`

![](https://github.com/user-attachments/assets/273e1230-477c-4c5f-9f99-62da8434407e)

Also, set the source playlist to be `MPEG-TS`, too.

#### Roku Bridge

This is MPEG-TS by default and requires no changes.

#### VLC Bridge - PBS

This is MPEG-TS by default and requires no changes.

#### HLS Cannot Play in MPEG-TS

Occasionally, there will be a HLS stream that cannot play in MPEG-TS no matter what. You will know this because you'll see this in the Channels DVR logs:

```
Detected HLS playlist instead of MPEG-TS
```

For these situations, PLM has a built-in function that can convert HLS to MPEG-TS so that it can be used in the same "Fallback" mechanism. In order to trigger this, you must set either the source playlist or the individual child station to a `Stream Format` of `HLS (Locked)`.

![](https://github.com/user-attachments/assets/ddb679d9-1974-4612-961f-2418aaaa3e95)

### Fallback - Managing Activities

In order for the "Fallback" feed to function, there are a number of settings to consider. First, as shown above, the m3u link is one that refers to PLM's location. This is determined by the `URL Root` field.

![](https://github.com/user-attachments/assets/d6ba4933-858e-4191-96cf-a6bdf950930a)

For instance, if PLM and Channels DVR are on the same server, `localhost` or `host.docker.internal` may be appropriate. If they are in separate locations, you may want this as the machine name or IP address. No matter your desire, in order to modify this, navigate to PLM in the base root you want. Then, toggle `Add URL tag to m3u(s)` to on and save. At this point, the value in the `URL Root` field will update and should match what you want. After that, you can turn `Add URL tag to m3u(s)` off and save again, or leave it on if you want this option.

Next, there are a number of items under `Stations & Testing`.

![](https://github.com/user-attachments/assets/3c0c2de7-fe98-43ce-95e6-292b359afefd)

Please note that most of these are also used in the **[Check Station Status](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Processes-%E2%80%90-Check-Station-Status)** function, so keep that in mind. In both situations, you have flexibility to determine how many times a source stream should be tried and the wait time between each try before it moves on to the next child. In the example shown in the screenshot, PLM will attempt a child station three times with a five second break between each one. That means it will spend be at least 15 seconds (more likely around 20 with regular load times) before declaring a child station is a failure and moving on. What these should be set to will depend heavily on your particular situation.

There may be a source or individual station where you do not want the "Fallback" feed to check the station at all and simply pass it through. This is especially true for things like PrismCast or PLM Streaming Stations as they will work no matter what and trying to ping them can actually result in false negatives while they are warming up. In these situations, you will need to go to each child station and disable `Check Station Status`:

![](https://github.com/user-attachments/assets/3465f41a-1636-48e0-a999-d4e382435032)

With that, it signals the "Fallback" feed to accept whatever that link is without any testing.

Finally, there is the `Fallback Cache Time`. When the "Fallback" process finds a working child station, it stores that in memory for a designated period (in seconds). This way, if any third party program like Channels DVR times out and tries again, or another program makes a call, the last valid stream will be shared again. By default this is set for 20 seconds, but it can be set for any length. In the example shown above, it is 600 seconds, or 10 minutes.

### Fallback - Wrap-Up

Therefore, taken together, the "Fallback" feed may try a station like "HGTV", find it is not responding in the top priority source, attempt again a few times with a wait period, repeat with the next priority source(s) until it finds one that responds, and then stores in memory that working stream for a set time while it serves it up to third party tools like Channels DVR. This, in turn, means the stream is available to be called again during that timeframe. Further, should something like Channels DVR attempt the station again (as it is wont to do since it will timeout waiting for a stream) while the "Fallback" feed is already searching, it just puts the request in a queue to wait with the original call, not causing the process to cascade into multiple never-ending attacks.