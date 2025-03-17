**Playlist Manager** is on by default, however you can turn it off if desired. To do so, go to ```Settings``` and scroll down to ```Extensions, Advanced, and Experimental```.

![b3ae8a7666bb3fa0fe028f1567cb36f5db453d3b](https://github.com/user-attachments/assets/e0d7d3a2-c3e6-4c56-921f-7b15afc52258)

Uncheck the box for ```Use Playlist Manager``` and click save. When you do so, a lot of things will become unavailable both in the front-end and the back-end. Most notably, you will now discover ```Playlists``` removed from the navigation pane.

![image](https://github.com/user-attachments/assets/eb268f31-5b2a-4679-84cb-fb232ab1835e)

Assuming PLM is set to be on, there are some additional inputs. One is the station number you would like to start at, with a default of ```1000```. Each new Parent that is added will increase this value by one.

![bc46bb2060f475b904d04176ab173352bb2dcd95](https://github.com/user-attachments/assets/7ced31ed-9352-49a7-8925-ebaf83266727)

Another choice is the ```Max Stations per m3u```, with a default of ```750```. This is the number of stations that will be in an m3u file before it splits into a new file, 750 being the maximum Channels DVR allows at the time of this writing. This can be set to any positive integer. It should be noted the XML EPG data is split by the same stations in the end-result m3u(s).

Additionally, there is one called `Add URL tag to m3u(s)`.

![image](https://github.com/user-attachments/assets/2849244b-f8b2-4d14-a125-18927b0347ed)

By default, this is off and things proceed normally.

![image](https://github.com/user-attachments/assets/edce6361-3d0b-4cb6-b0e8-134ac74d6376)

However, by selecting it on, a modified line is added to the m3u files for those connected to EPG XML:

![image](https://github.com/user-attachments/assets/1c8a8f06-8a78-4144-94c7-f67968873f0c)

Do note that these is a hidden setting that determines the 'url root' that is used for this link. It takes whatever the value is when you save the PLM options and `Add URL tag to m3u(s)` is on. As such, if you access the webpage at `http://localhost:5000`, then that is the 'url root'. However, if you did something like `http://127.0.0.0:8000`, then that will end up being your 'url root'.

Finally, if you already have `Use Playlist Manager` initiated, you will find a selection for `Use PLM Streaming Stations`. 

![image](https://github.com/user-attachments/assets/441b5b44-3738-44a4-aca2-e71a67bcc230)

If you do not see this, you need to check `Use Playlist Manager` and save that first. Once this is done and you have activated `Use PLM Streaming Stations` (on be default), you will find an option in the navigation menu called `Streaming Stations`.

![image](https://github.com/user-attachments/assets/e4267171-e2d1-4c52-81a8-e330139a3da1)

You also have similar settings for overall **Playlist Manager**, with the ability of Streaming Stations to have its own station numbers and maximum number of stations per playlist. How you approach this will depend upon how you intend to integrate Streaming Stations, either directly into something like Channels DVR or parsing through the main PLM functionality.