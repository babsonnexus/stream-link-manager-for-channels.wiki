Everything that is set for a station can always be changed and even undone in the ```Modify Assigned Stations``` section:

![image](https://github.com/user-attachments/assets/f2b4f86c-58c5-49af-99f8-35792e447458)

All the functions discussed in **[Unassigned Stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Standard-Station-Management-%E2%80%90-Main-and-Unassigned-Stations)** also applies here.

Additionally, there are some advanced features that can be used in either location. For instance, there is an option to override the "Stream Format" inherited from the source Playlist.

![image](https://github.com/user-attachments/assets/814c125f-21df-40bb-bcbd-3868c29999b6)

As an example, if your source m3u is generally HLS, it would make sense to label it as so. However, there might be a few child stations that are actually MPEG-TS. In these instances, you can input that override with this field and PLM will handle parsing them to the correct downstream playlists to be consumed by Channels DVR or other players.