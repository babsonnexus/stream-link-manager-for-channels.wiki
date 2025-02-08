Back in the ```Settings``` area under ```Extensions, Advanced, and Experimental```, at the spot where you turned on PLM, there are some additional inputs. One is the station number you would like to start at, with a default of ```10000```. Each new Parent that is added will increase this value by one.

![bc46bb2060f475b904d04176ab173352bb2dcd95](https://github.com/user-attachments/assets/7ced31ed-9352-49a7-8925-ebaf83266727)

Another choice is the ```Max Stations per m3u```, with a default of ```750```. This is the number of stations that will be in an m3u file before it splits into a new file, 750 being the maximum Channels DVR allows at the time of this writing. This can be set to any positive integer. It should be noted the XML EPG data is split by the same stations in the end-result m3u(s).

Additionally, there is one called `Add URL tag to m3u(s)`.

![image](https://github.com/user-attachments/assets/2849244b-f8b2-4d14-a125-18927b0347ed)

By default, this is off and things proceed normally.

![image](https://github.com/user-attachments/assets/edce6361-3d0b-4cb6-b0e8-134ac74d6376)

However, by selecting it on, a modified line is added to the m3u files for those connected to EPG XML:

![image](https://github.com/user-attachments/assets/1c8a8f06-8a78-4144-94c7-f67968873f0c)

Do note that these is a hidden setting that determines the 'url root' that is used for this link. It takes whatever the value is when you save the PLM options and `Add URL tag to m3u(s)` is on. As such, if you access the webpage at `http://localhost:5000`, then that is the 'url root'. However, if you did something like `http://127.0.0.0:8000`, then that will end up being your 'url root'.

Further, under ```Automation``` in MTM (see details below) are two more things for you to set. The first is the equivalent of the ```Update Station List``` button. Turning this on will run a process at the time and frequency you set to update the station list, thus giving you an automated way to handle changes and get new selections in the ```Unassigned Stations``` section.

![image](https://github.com/user-attachments/assets/2d45aef8-bd2f-40ba-ae3e-102eda23b36c)

If you are a user who needs to update this more often, you can also run a separate process to update m3u Playlists in Channels DVR on a more frequent basis than once per day:

![image](https://github.com/user-attachments/assets/2b8e54bf-b944-4279-acda-5d4c608d9bfe)

When stations are updated, there are notices that are also made available in the ```Notifications``` pane in the ```Home``` area. You will get info on "Added", "Removed", and "Modified" stations, the latter meaning there has been a change in at least one field of provided data.

![ceb602109eadd02f18f731e8246ff6ce6aff2a1f](https://github.com/user-attachments/assets/3c2ddb87-e24b-43ad-94c7-a4ec29112caf)

In the same vein, you can also turn on the process to update the m3u and EPG files at regular intervals.

![62eff4d47820765cfaf4accecb3a928ff0666318](https://github.com/user-attachments/assets/9853492b-17b5-4352-969b-ad69c9e2d6a6)

As with updating the station list, this one allows you to make a selection to how frequently you want the action to happen based upon a starting time. For instance, if we leave the time at ```02:01 PM``` and select ```Every 6 hours```, it will run at ```02:01 PM```, ```08:01 PM```, ```02:01 AM```, and ```08:01 AM```.

![1a5fe30027fe5e5072079da26e0e3aa1006799cf](https://github.com/user-attachments/assets/a70e379b-6b4f-4b50-b5d8-5d71c5bf2f9f)

Similar to the previous automation, this one will also give you notifications. In all cases, there is additional detail available in the ```Logs``` area.

![d06f0c709256037b1995f6ca47e10cff68e7084f](https://github.com/user-attachments/assets/499a632b-fd2c-47ce-b19b-d40232770091)

With these in place and set, the process will take care of itself and you should be good to go!