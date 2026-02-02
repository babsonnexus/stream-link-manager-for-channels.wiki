There may be occasions when users need some automated solutions to deal with the large amount of potentially loaded child stations. For instance, perhaps a user wants a child station to be always set to a specific parent or `Ignore` if it contains a certain value in its name. Or there might be other situations where the URL needs to be corrected because it is not coming from the source in an expected way. With these situations and plenty more, there is the `Child Station Mappings` feature found in `Manage Playlists`.

![image](https://github.com/user-attachments/assets/1c555923-f01a-4295-91e6-1bd2f59c0db3)

Here you can create a set of rules that match your specific needs. First, you must give your rule a name, otherwise the `Add` and `Save` buttons remain disabled until you do so. Uniqueness of names is not enforced, but will most likely make life confusing for you if you choose to name things the same. After giving a rule a required name, you can then put in the source information to examine:

* The source playlist to check against, either all of them or a single specific one.

* The field to check within that playlist, again either all of them or a specific one. 

* How you want to check that field, meaning either equal to, contains, begins with, ends with, has a [REGEX pattern](https://www.regular-expressions.info/quickstart.html), or the opposite ("not") of each of those.

* The value to use that check with. As an example, you might want to verify if the `Station Name` | `Contains` | `"Baseball"`. Leaving this blank is fine as it will be interpreted as no value. This can be used in reverse, too, where something like `Categories` | `Not Equals` | `""` would be seen as "Categories are not empty". Please note that this is case sensitive.

With this information to test for, you can then set what you want to happen if the conditions are met:

* You can choose to change a single field's value. This can be the source field (i.e., if the source field is `Station Logo`, so, too, will be the changed field), any other field, or no field at all if you only want to use this for a [parent assignment](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Regular-Activity-%E2%80%90-Parent-Stations) and/or [stream format override](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Regular-Activity-%E2%80%90-Assigned-Stations-&-Advanced).

* If you are changing a field, you can choose what you want to do by either replacing, appending, or prepending the value in that field. With a positive test (i.e., equals, contains, etc...), you can either choose to replace the matching string or the entire field's contents. Should you be replacing a string with a REGEX pattern match, you can also use a REGEX pattern for the target replacement. Otherwise, putting in a REGEX pattern in a non-REGEX text will treat those values as literal. Conversely, with a negative test (i.e., not equals, does not contain, etc...), you can only replace the entire field's contents. The `Add` and `Save` buttons are disabled when you have an incorrect combination selected.

* The value you want to change the string or field to. Once more, leaving this blank is okay as it would set the string/field to be nothing, thus removing whatever came from the source playlist. You can also use a variable to get certain field values and it will take that and insert it in the entered text (An example of this is shown below). The available variables are:
   * `var_use_source_field_value`: The selected "source field" for testing
   * `var_use_field_channel_id_value`: Channel ID (channel-id)
   * `var_use_field_title_value`: Station Name
   * `var_use_field_tvg_name_value`: Guide Station Name/Callsign (tvg-name)
   * `var_use_field_tvg_description_value`: Station Description (tvg-description)
   * `var_use_field_tvg_logo_value`: Station Logo (tvg-logo)
   * `var_use_field_tvg_chno_value`: Channel Number (tvg-chno)
   * `var_use_field_channel_number_value`: Channel Number (channel-number)
   * `var_use_field_tvc_guide_stationid_value`: Gracenote ID (tvc-guide-stationid)
   * `var_use_field_tvg_id_value`: XML EPG Guide ID (tvg-id)
   * `var_use_field_tvc_guide_placeholders_value`: Guide Placeholders (tvc-guide-placeholders)
   * `var_use_field_group_title_value`: Categories (group-title)
   * `var_use_field_tvc_stream_vcodec_value`: Stream Video Codec (tvc-stream-vcodec)
   * `var_use_field_tvc_stream_acodec_value`: Stream Audio Codec (tvc-stream-acodec)
   * `var_use_field_tvc_guide_title_value`: Guide Item Title (tvc-guide-title)
   * `var_use_field_tvc_guide_description_value`: Guide Item Description (tvc-guide-description)
   * `var_use_field_tvc_guide_art_value`: Guide Item Art (tvc-guide-art)
   * `var_use_field_tvc_guide_tags_value`: Guide Item Tags (tvc-guide-tags)
   * `var_use_field_tvc_guide_genres_value`: Guide Item Genres (tvc-guide-genres)
   * `var_use_field_tvc_guide_categories_value`: Guide Item Categories (tvc-guide-categories)
   * `var_use_field_url_value`: URL


* Next, as referred to above, you can set the parent station. This can be any existing station, setting it to be `Ignore`, making it into a parent itself, or just left at `Manual Assignment` if you do not want the rule to set the parent. Should you select `Make Parent`, it will only create a new parent if the child station is `Unassigned`; once it has a parent assignment, no new parent will be created again.

* Finally, as also referred to above, you can set a stream format override for the individual station or leave this as the default `None` and accept the stream format of the playlist itself or whatever you have manually selected. In other words, if the mapping is set to `None`, but you have manually set the stream format override, that manual selection will be retained. However, if you choose a format here in the mapping, it will override any manually set value or `None`.

These mapping rules execute as the last step in the [**Update Station List**](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Processes) process, directly changing the details of the child stations each time. Because order matters, you have the ability to set the priority:

![image](https://github.com/user-attachments/assets/105580fe-c22f-42ec-9625-003ac5cec3bf)

The tests will then run in order, allowing you to make one change then another in succession, almost like a nested statement. In other words, you can make one modification and then test that modification in order to do another action. It is up to you to decide the best order for you actions. As these things happen, notifications will be added to let you know about the mappings:

```
    MAPPED: BBC Home & Garden on Test Playlist B [plex-bbc-home-and-garden]
    MAPPED: BBC Sci-Fi on Test Playlist B [plex-bbc-sci-fi]
    MAPPED: BBC Travel on Test Playlist B [plex-bbc-travel]
```

It should be noted that the next time stations are updated, these same children will give a notification of an update even if nothing has changed because they return to baseline before being mapped again. On a similar note, only `Active` mapping rules are available for prioritization and, thus, being able to be run. Another way that a rule might become inactive is if a source playlist is assigned, but then that source playlist is deleted.

![image](https://github.com/user-attachments/assets/f510f139-9109-4ff6-9a22-06ad21986bd7)

![image](https://github.com/user-attachments/assets/c1375b3b-d8c4-4970-88eb-6a424cff3b0c)

As can be seen, not only did the rule become inactive, but its source playlist turned into a warning. The same is true if you delete a parent station that is used:

![image](https://github.com/user-attachments/assets/c44e5df7-3d63-4678-a0f1-bab8a965bfa1)

Even if you make these active, though, the rule will not run so long as these "warning" values remain in place.

To further illustrate how this might work, let's look at some examples... 

---

### Example #1: Auto-Ignore, Auto-Set Parent, Auto-Make Parent, Modify/Remove Strings in Title, Create Description Based on Title, Change Stream Format Based on Title

---

Say we have a starting point like this:

![image](https://github.com/user-attachments/assets/3012ebc3-3d55-43da-af2d-7bffb4b088c4)

This reflects a one-time load of the source playlists and making/assigning one parent manually. This leaves our unassigned child stations looking like this:

![image](https://github.com/user-attachments/assets/7d61487a-1833-4f98-839d-da1f9ca802d6)

Now, we'll create some rules:

![image](https://github.com/user-attachments/assets/d7983e9d-ff23-42b7-b13d-ecbf7cf6a9f3)

In these rules, we are saying several things, some of them overlapping. Due to this, priority will matter:

![image](https://github.com/user-attachments/assets/5527ec5d-9ce6-43b0-9868-ddbc408d3969)

As an overview, in this particular example, what we'll be looking to do is...

1. Any station that has been marked as "SD" will be set to `Ignore`.
2. Any station that has a "ñ" or other identifying marks as being Spanish language will be set to `Ignore`.
3. Any station that begins with "BET " will be set to `Ignore`. That space is particularly important because another station could still begin with those letters but be something else.
4. Any station that contains "Bloomberg TV" is assigned to the pre-existing parent of the same name.
5. Based upon what remains, if " HD" can be found in the title, that is removed. Note the space again to make sure we are getting all the expected string taken off.
6. Some daily games with "vs." or " @ " in the `Title` should be made a new parent so they are created without any manual intervention. They are also given a description of "Game of the Day" and have their stream format overridden to `MPEG-TS` from the playlist's default of `HLS`.
7. Through a waterfall of tests, check for various iterations of feed names, remove that text, and make those stations parents. It is worth again highlighting that case matters, so "Eastern Feed" is not the same as "Eastern feed", thus requiring both.

Now, when the rules run, the final output will look like this:

![image](https://github.com/user-attachments/assets/fab23a97-4e3e-43cc-9392-b7e34caa0f1b)

![image](https://github.com/user-attachments/assets/a4bf8644-f794-4378-addd-9eeaafab8215)

As such, this is exactly what you'll see in the PLM created m3u's and final consumption tools like Channels DVR.

---

### Example #2: Auto-mapping MPEG-DASH Media Presentation Description (MPD)

---

**Playlist Manager** has the ability to convert MPEG-DASH Media Presentation Description (MPD) live streams into the MPEG-TS format that can be consumed by programs like Channels DVR. While there are already options to use a [manual method](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Manual-Stations) or an [internally managed option](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Managed-Stations), sometimes these MPD streams are inside hosted m3u's. In these situations, we can combine the knowledge of the manual method with `Child Station Mappings`.

![image](https://github.com/user-attachments/assets/5818d0b4-8fc7-46e6-85d9-a83a93531458)

What is done here is:

1. If it is the playlist we know has a MPD in it (it could run on all playlists, this was just for testing)...

2. And if the `URL` contains `.mpd`...

3. Then prepend the same field (`URL`) with `http://host.docker.internal:5000/playlists/streams/stream_mpegts?url=`, which in this case is the "manual method" base link.

4. Then also set the `Stream Format Override` to `MPEG-TS` so it will be that no matter what the source playlist is set to. (_NOTE: The sample also uses the `Make Parent` function, but this was only done for testing purposes and is not necessary._)

The result is although the originally imported m3u looked like this...

![image](https://github.com/user-attachments/assets/7a656c7c-af1d-4c0a-802a-c13eb9ea31a8)

...the resulting PLM m3u ended up having this:

![image](https://github.com/user-attachments/assets/895be302-ae39-462c-a277-8020f798dddc)

With that, once loaded into something like Channels DVR, it plays exactly as expected:

![image](https://github.com/user-attachments/assets/035114cb-c06b-427d-a184-28d01f764636)

---

### Example #3: Using another field as a variable

---

Another use case for "[streaming stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations)", and specifically [manual ones](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Manual-Stations), is when there are other sources that can be used to get the a linear source. For instance, the **[Distro TV](https://gitlab.com/miibeez/vlc-bridge-distrotv)** provider has not been updated to handle changes to the website, but there is a way around it using existing PLM functionality.

![image](https://github.com/user-attachments/assets/3cc285cb-c77e-4fec-b687-79761cda21c0)

1. If the `Source Playlist` is the **Distro TV** one...

2. And the `Source Field` of `URL` contains `/v1/master/`...

3. If true, then change the target field of `URL` by replacing the entire contents with `http://[SLM_SERVER]:[SLM_PORT]/playlists/streams/stream?url=https://www.distro.tv/live/var_use_field_channel_id_value/` (i.e., `http://localhost:7901/playlists/streams/stream?url=https://www.distro.tv/live/var_use_field_channel_id_value/`)

Using this, the original stream URL that looks like this in the source m3u...

![image](https://github.com/user-attachments/assets/5413bc0e-bed7-4906-905a-23a7fb453cd7)

... gets transformed into this in the final PLM m3u:

![image](https://github.com/user-attachments/assets/be2edc46-7de3-40af-a842-2d40fd473d16)

This stream can then be consumed by downstream media clients like Channels DVR, VLC, and others:

![image](https://github.com/user-attachments/assets/6a269d72-59cb-4a69-b47f-d6af5e50733b)
