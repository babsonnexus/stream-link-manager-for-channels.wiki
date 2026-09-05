### Overview

At any time, on the `Summary` page, you can click the `Update m3u(s) and XML EPG(s)` button. This is the process that will parse through all of the Parent-Child assignments and create the playlists and guide links that you will load into Channels DVR or other tools, depending upon which [Feed(s)](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Regular-Activity-%E2%80%90-m3u(s)-and-XML-EPG(s)-%E2%80%90-Feeds) you have selected. It should be noted that when PLM processes a station, if a certain field does not have a value in the higher priority playlist, it will take that field from a lower priority one. For instance, if your preferred playlist does not have a "description", but a lower priority one does, it will get that "description" and make it available in the final output.

![e3ba0b4c08c7abceba0f1f7e10c04bdacc010572](https://github.com/user-attachments/assets/8a931bb1-da96-4ac7-988b-ff0c1b1ceb41)

As with other similar functions, this process can be [automated](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Processes). No matter the generation method, though, you will then have fully active m3u and EPG files that you can integrate. The links will be visible in this section of the page:

![image](https://github.com/user-attachments/assets/db522039-36f8-46fd-b226-6672a0aeb4ed)

"Gracenote" m3u files do not have XML EPG data because the guide information comes from the loaded Gracenote ID. On the other hand, all the "Non-Gracenote" m3u(s) do require their own corresponding XML EPG. Either way, each is split between "HLS", "MPEG-TS", and "STRMLNK" options since those are interpreted by Channels DVR differently in certain situations. Also, depending on circumstances described below, you may end up with multiple of these lists.

![7d29a9e78fb4a76389438800549f02a6ff5f67ea](https://github.com/user-attachments/assets/0b122137-be06-4262-b106-07a132a9103d)

### Importing Playlists and Guide Data into Server Clients

For Channels DVR users, from this point, you could directly load these playlists into Channels DVR with a click of a single button.

![image](https://github.com/user-attachments/assets/2f6657a3-df78-43e4-8540-35c14df8256b)

This is true for all **Playlist Manager** final result playlists and guide data:

![image](https://github.com/user-attachments/assets/f6628d3d-0b1e-4009-a50c-5d6f5ae51c0f)

Clicking on any of these active buttons will result in completely filled in 'Custom Channels' being added to Channels DVR.

![Image](https://github.com/user-attachments/assets/ebdb1527-b58d-419d-a38b-4734384cb205)

For Gracenote or ones without guide data, they may look something like this:

![Image](https://github.com/user-attachments/assets/a776b20d-6b2d-4790-aa72-06627be28eee)

If the playlist is associated with guide data, that will be set, too, and be made to refresh hourly:

![Image](https://github.com/user-attachments/assets/98c58f43-9d89-4cfe-9aa8-373eecbf03aa)

Being that these are normal 'Custom Stations', you are free to update them from there. Accidentally clicking the button again will not result in two sources, but the same source being reset to default. HLS, MPEG-TS, and STRMLNK all function exactly the same.

For Non-Channels DVR users, they will just see disabled buttons:

![Image](https://github.com/user-attachments/assets/a65a81b2-d3ea-4953-abd6-fe40dc533e90)

For now, this is a Channels DVR only function, but the code is built to allow the same function for other tools in the future.

### Other Considerations

At this point, you have everything you need and can continue using PLM as a regular function. However, there are several settings and [automated routines](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Processes) to consider before proceeding, not the least of which are the **[Feeds](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Regular-Activity-%E2%80%90-m3u(s)-and-XML-EPG(s)-%E2%80%90-Feeds)** you want to be active.

No matter the Feed, though, there are some changes that can impact all resulting playlists. For instance, on the `Summary` page, you can choose to initiate the `Rewrite All Stream Timestamps` option.

![Image](https://github.com/user-attachments/assets/1585da49-ce8c-4d83-b790-7eb76525b4c3)

For some users experiencing issues with the timing of playback of certain providers, this option triggers a function in Channels DVR to attempt to address it. And although there is the setting here to make it happen for all stations, it does not have to be so. PLM allows the loading of a field value from sources that can produce the flag, like FastChannels. More so, within PLM, user can choose [individual Parent stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Regular-Activity-%E2%80%90-Parent-Stations) to have this function.

![Image](https://github.com/user-attachments/assets/4de5d3b5-c99a-41ac-8d3a-cc858c5904bd)

In this case, whether loaded from a source playlists, set at the Parent, or forced globally for all stations, users control whether the `tvc-stream-timestamps="rewrite"` tag is added to the final playlists in the appropriate places.
