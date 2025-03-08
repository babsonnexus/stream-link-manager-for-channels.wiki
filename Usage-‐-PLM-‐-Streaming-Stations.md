Not all potential stations are available in m3u form. For instance, there are live streams on some websites or in video providers like YouTube. In order to integrate these is the **Streaming Stations** add-on for **Playlist Manager**.

Out of the box, you do not even need to have PLM turned on to take advantage of these features. With just a base installation of **Streaming Library Manager**, you can input the following:

### NOTE: The refers to the production version of Streaming Library Manager

**YouTube Live:** Enter the link `http://[SLM_SERVER]:[SLM_PORT]/playlists/streams/youtubelive?url=[YOUTUBE_URL]`, filling in the fields between brackets and removing the brackets. For instance, to get an individual stream, you would use something like `http://localhost:5000/playlists/streams/youtubelive?url=https://www.youtube.com/watch?v=R7vrbiDi0Tc`. Additionally, you can get the most recently posted active live stream of a channel by using its `@` username and `/live`, i.e., `http://localhost:5000/playlists/streams/youtubelive?url=https://www.youtube.com/@KittenAcademy/live'`.

---

### NOTE: This refers to the [Prerelease version](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Prerelease) and is only available there.

Enter the link `http://[SLM_SERVER]:[SLM_PORT]/playlists/streams/stream?url=[URL_TO_CONTENT]`, filling in the fields between brackets and removing the brackets. For instance, to get an individual stream, you would use something like `http://localhost:5000/playlists/streams/stream?url=https://www.youtube.com/watch?v=R7vrbiDi0Tc`.

_NOTE: If you used or are using the prior release with the `/youtubelive?url=` suffix, that will continue to work for the time being. It is recommended that you modify your links to this updated method as this old implementation will be discontinued in the future._

This works with a variety providers including _YouTube_, _Twitch_, _CBS News_, and more! A theoretical list of possible services is available [here](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md), however your mileage may vary. **Streaming Library Manager** provides no guarantee that any specific one will work. More so, the content cannot have DRM protections enabled. That said, there may be specialized ways to get a specific service working with additional settings, so if you have a use case and believe a method can be found to make it work, please submit an [Issue request](https://github.com/babsonnexus/stream-link-manager-for-channels/issues). Some examples for the `[URL_TO_CONTENT]` (and certainly not limited to) are:

* **YouTube Live Stream (Specific):** `https://www.youtube.com/watch?v=R7vrbiDi0Tc`
* **YouTube Live Stream (Latest for Channel):** `https://www.youtube.com/@KittenAcademy/live`
* **Twitch Live Stream:** `https://www.twitch.tv/timthetatmanvods`
* **CBS News Live Stream:** `https://www.cbsnews.com/live`

---

Now, you can take these links and put them into your own m3u files. Some users who have been utilizing similar methods that are no longer available can easily switch the links they have been using to ones hosted locally and provided by **Streaming Library Manager** without doing anything else. The stream is only active when you call it to watch and automatically closes out when you do. As such, there are no concerns about the stream having a timeout or expiring at some point, nor do you need to kill or keep track of activities. That said, there are even more capabilities inherent in this program!

In `Settings` under `Extensions, Advanced, and Experimental`, if you already have `Use Playlist Manager` initiated, you will find an additional selection for `Use PLM Streaming Stations`. 

![image](https://github.com/user-attachments/assets/441b5b44-3738-44a4-aca2-e71a67bcc230)

If you do not see this, you need to check `Use Playlist Manager` and save that first. Once this is done and you have activated `Use PLM Streaming Stations`, you will find an option in the navigation menu called `Streaming Stations`.

![image](https://github.com/user-attachments/assets/e4267171-e2d1-4c52-81a8-e330139a3da1)

Clicking this will reveal the `Streaming Stations` management area:

![image](https://github.com/user-attachments/assets/8bb74996-4151-416d-beab-e5c02c7f682f)

In the first row, you can select a `Source`, put a `URL`, and click the `Test` button, which will do the same function as going to the direct links above.

![image](https://github.com/user-attachments/assets/16948ca2-26c5-4c27-97bc-6b9c5b96eb6d)

![image](https://github.com/user-attachments/assets/ed28208e-bd49-46c4-8dfc-dbc9522c92e3)

![image](https://github.com/user-attachments/assets/fad552d7-3bff-4ee1-a5d4-909625df09cc)

Doing so will give you the option to open the streaming m3u8 in the tool of your choice, thus confirming the availability and correctness of the original `URL`. If nothing happens, it is most likely you have a pop-up blocker enabled that is blocking this function and need to add an allowance exception for **Streaming Library Manager**.

![image](https://github.com/user-attachments/assets/9a85673e-f6d7-4e9c-9f40-e7dc9f352f4c)

![image](https://github.com/user-attachments/assets/22e67d87-86ab-419f-8e95-f770b846b3f5)

It should only be considered an issue if you receive an error similar to this:

![JP_ScreenShot_2025_01_24_16_38_46](https://github.com/user-attachments/assets/c22ed8e5-f7dd-4d2d-9a49-fd5f1dae5f90)

With this confirmation, you can then `Add` these details as stations of your own. You could even use the `Custom` selections if you know an m3u8.

![image](https://github.com/user-attachments/assets/bccbe95a-8ba8-4b1b-baaf-18c8e2eaa67a)

There is additionally the option for a **Stream Link** station, which will launch the corresponding app on the client device:

![image](https://github.com/user-attachments/assets/79cf948e-b451-497a-8736-0805772f3fbc)

For those unfamiliar, these 'Stream Link Stations' will launch an app on a client device and play a stream from there. More info can be found at https://community.getchannels.com/t/experimental-stream-links-from-the-guide-via-custom-channels/36062. An example for the `URL` would be `nbctve://live/usa`.

Information on the purposes and allowed inputs of all the fields is available as a pop-up box by hovering over the header:

![image](https://github.com/user-attachments/assets/17bd3324-d6e3-46e2-b57f-0fbb378026c2)

Every time you `Add`, `Delete`, or `Save` changes, a set of m3u files is created or updated. These can be seen in **Playlist Manager**'s `Manage Playlists` area under `Uploaded and Generated Playlists, Guides, and Related Files`.

![image](https://github.com/user-attachments/assets/ae7fab98-7b64-49d0-9bce-5ce1824d2729)

There will be separate ones for `HLS`, `MPEG-TS`, and `STRMLNK` stations. Additionally, back in the `Settings`, you can set the number of stations allowed per file (along with a starting station number), with the default being 750 for the same reasons as discussed above. Note that these all contain `plmss` in the name and cannot be manually deleted. At this point, you could then take these links and integrate them directly into your final watching tool (i.e., Channels DVR). In other words, there would be no need for you to manually maintain your own m3u file.

![image](https://github.com/user-attachments/assets/533432d9-95b0-4f0d-b2eb-04549b33ca4e)

![image](https://github.com/user-attachments/assets/1ab88e9a-4408-4b9c-9480-210b0e456413)

Just as with regular PLM playlists, these, too, can automatically be loaded into Channels DVR as a 'Custom Channel'. However, you could also take it to the next logical step by adding it as a source Playlist right above this value. Therefore, you could take advantage of all of PLM's regular functions, including incorporating guide data. In the end, no matter which method you prefer, there is a simple way to integrate your web-based streaming stations that otherwise cannot be!