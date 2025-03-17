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

Now, you can take these links and put them into your own m3u files. Some users who have been utilizing similar methods that are no longer available can easily switch the links they have been using to ones hosted locally and provided by **Streaming Library Manager** without doing anything else. The stream is only active when you call it to watch and automatically closes out when you do. As such, there are no concerns about the stream having a timeout or expiring at some point, nor do you need to kill or keep track of activities.

That all said, there is a better and less manual option with the "[Manage Stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Managed-Stations)" option.