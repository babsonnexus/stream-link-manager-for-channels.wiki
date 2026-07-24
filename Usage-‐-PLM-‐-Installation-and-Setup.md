**Playlist Manager** is on by default, however you can turn it off if desired. To do so, go to `Settings` and review `Manage Editions, Extensions, and Add-Ons`.

![image](https://github.com/user-attachments/assets/511de0ed-83bd-4781-9d26-6105cbe6b3c1)

Uncheck the box for `Linear: Playlist Manager Extension [PLM]` and click save. When you do so, a lot of things will become unavailable both in the front-end and the back-end. Most notably, you will now discover `Linear` removed from the navigation pane.

![image](https://github.com/user-attachments/assets/d45fc475-b83a-4562-8cd4-7bbc28bfaa29)

Assuming PLM is set to be on, there are some additional inputs that you can find on the `Summary` page.

![image](https://github.com/user-attachments/assets/332929b6-3c67-4f31-bfc3-8226b5ce1fe6)

One is the station number you would like to start at, with a default of `1000`. Each new Parent that is added will increase this value by one.

Another choice is the `Max Stations per m3u`, with a default of `750`. This is the number of stations that will be in an m3u file before it splits into a new file, 750 being the maximum Channels DVR allows at the time of this writing. This can be set to any positive integer. It should be noted the XML EPG data is split by the same stations in the end-result m3u(s).

Additionally, there is one called `Add URL tag to m3u(s)`. By default, this is off and things proceed normally.

![image](https://github.com/user-attachments/assets/edce6361-3d0b-4cb6-b0e8-134ac74d6376)

However, by selecting it on, a modified line is added to the m3u files for those connected to EPG XML:

![image](https://github.com/user-attachments/assets/1c8a8f06-8a78-4144-94c7-f67968873f0c)

Do note that these is a hidden setting that determines the 'url root' that is used for this link. It takes whatever the value is when you save the PLM options and `Add URL tag to m3u(s)` is on. As such, if you access the webpage at `http://localhost:5000`, then that is the 'url root'. However, if you did something like `http://127.0.0.0:8000`, then that will end up being your 'url root'.

![image](https://github.com/user-attachments/assets/fe48ac84-9522-490a-b7a9-576894f88162)

There is also the option for `Check Station Status`. This is discussed in detail [on its own page](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Processes-%E2%80%90-Check-Station-Status).

Finally, if you already have `Linear: Playlist Manager Extension [PLM]` initiated, you will find more selections under [**Internal Playlists**](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Internal-Stations) on the `Manage Playlists` page.