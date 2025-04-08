**Playlist Manager** is on by default, however you can turn it off if desired. To do so, go to ```Settings``` and review ```Extensions and Add-Ons```.

![image](https://github.com/user-attachments/assets/511de0ed-83bd-4781-9d26-6105cbe6b3c1)

Uncheck the box for ```Linear: Playlist Manager Extension [PLM]``` and click save. When you do so, a lot of things will become unavailable both in the front-end and the back-end. Most notably, you will now discover ```Linear``` removed from the navigation pane.

![image](https://github.com/user-attachments/assets/d45fc475-b83a-4562-8cd4-7bbc28bfaa29)

Assuming PLM is set to be on, there are some additional inputs that you can find in `Final Playlists`. One is the station number you would like to start at, with a default of ```1000```. Each new Parent that is added will increase this value by one.

![image](https://github.com/user-attachments/assets/7e03017f-352d-4ca8-80b1-2eb04250308f)

Another choice is the ```Max Stations per m3u```, with a default of ```750```. This is the number of stations that will be in an m3u file before it splits into a new file, 750 being the maximum Channels DVR allows at the time of this writing. This can be set to any positive integer. It should be noted the XML EPG data is split by the same stations in the end-result m3u(s).

Additionally, there is one called `Add URL tag to m3u(s)`. By default, this is off and things proceed normally.

![image](https://github.com/user-attachments/assets/edce6361-3d0b-4cb6-b0e8-134ac74d6376)

However, by selecting it on, a modified line is added to the m3u files for those connected to EPG XML:

![image](https://github.com/user-attachments/assets/1c8a8f06-8a78-4144-94c7-f67968873f0c)

Do note that these is a hidden setting that determines the 'url root' that is used for this link. It takes whatever the value is when you save the PLM options and `Add URL tag to m3u(s)` is on. As such, if you access the webpage at `http://localhost:5000`, then that is the 'url root'. However, if you did something like `http://127.0.0.0:8000`, then that will end up being your 'url root'.

Finally, if you already have `Linear: Playlist Manager Extension [PLM]` initiated, you will find a selection for `Linear: PLM Streaming Stations Add-on`. 

![image](https://github.com/user-attachments/assets/54b7fcdd-55b7-470a-bfc5-0f7704177c0f)

If you do not see this, you need to check `Linear: Playlist Manager Extension [PLM]` and save that first. Once this is done and you have activated `Linear: PLM Streaming Stations Add-on` (on by default), you will find an option in the navigation menu called `Streaming Stations`.

![image](https://github.com/user-attachments/assets/eb56118d-92d3-4502-9dca-8ee42fcc9ea8)

You also have similar settings for overall **Playlist Manager**, with the ability of Streaming Stations to have its own station numbers and maximum number of stations per playlist.

![image](https://github.com/user-attachments/assets/da186171-963f-4d31-82f0-3747156d3ec2)

How you approach this will depend upon how you intend to integrate Streaming Stations, either directly into something like Channels DVR or parsing through the main PLM functionality.