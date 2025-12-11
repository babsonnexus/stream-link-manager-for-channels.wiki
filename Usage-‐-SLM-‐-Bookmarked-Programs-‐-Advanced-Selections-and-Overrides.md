Users have the opportunity to adjust certain metadata related fields when adding or modifying a movie, episode, or video, although selections vary by the type.

#### Movie
![](https://github.com/user-attachments/assets/689caadb-30f3-4f23-be23-1f05081a1dd6)

#### Episode
![](https://github.com/user-attachments/assets/ea37380b-54de-4045-af26-39abd8f88fe2)

#### Video
![](https://github.com/user-attachments/assets/893b0ffa-d2ef-43a2-ba65-6ca9d9b35c14)

These include:

* **Episode/Video Title:** Changing the name of the individual episode/video that is shown. Note that overriding the `Title` for Movies, TV Shows, and Video Groups is done at the [program level](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Bookmark-Overrides)

* **Summary:** The description for the individual item.

* **Image:** The picture that is visible for the individual item.

* **Duration:** A time in seconds for the length of the item. For instance, 3600 = 60 minutes = 1 hour.

All of these fields can be manually adjusted. However, it is possible to get values directly from the source using the `Import` action.

![](https://github.com/user-attachments/assets/b6266d90-6869-4bba-b42f-142dff9a97af)    ![](https://github.com/user-attachments/assets/e679ec7f-c5ac-455e-8461-7aa33bd24666)

_NOTE: For Movies, you select the `Import` action at the program level. It will fill in the details at the lower level, too._

There are two different sources for this metadata. With Movies and TV Show episodes, these will come from JustWatch and reflect the data as seen on that website. However, it does not have to. If a Movie, Episode, or Video is set to a `Special Action` of **[Make SLM Stream](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Special-Actions-%E2%80%90-SLM-Streams)**, and a valid link has been entered for the `Stream Link/File Override` / `Video Link`, the information will be pulled from the link's source. Here are a few examples:

* A TV Show with Episode metadata pulled from JustWatch
   ![](https://github.com/user-attachments/assets/83196d4c-5047-44c0-9f75-8a4c8198e141)

* A TV Show with Episode metadata pulled from YouTube
   ![](https://github.com/user-attachments/assets/8138c71c-0b9e-4e6f-85a2-77775446876a)

* A Video Group with Video metadata pulled from YouTube
   ![](https://github.com/user-attachments/assets/e6a291cd-d215-4e00-996e-29be75cb2b60)

This includes the `Original Release Date` that is read-only to users and can be used for sorting in Video Groups. For Movies and TV Show Episodes, this item will still be pulled from JustWatch so as not to be confused with upload dates. Also, even if you are not importing metadata, the `Original Release Date` is still loaded and updated whenever possible.

In either case, once the other values are imported, you are free to edit it any way you see fit. It will only reset if you do a fresh import again or if certain special conditions are met that would trigger a refresh, such as an episode title being named something like "Episode 1", but then only for the offending field.

_NOTE: These fields are automatically populated when you bookmark Videos. Details are available [here](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Videos-and-Channels)._

What is most powerful is that when **Streaming Library Manager** is integrated with a media server like Channels DVR, these items can be pushed to that interface. As an example, here we can see the `Image` link that was imported directly from a YouTube video:

![](https://github.com/user-attachments/assets/02676c85-e896-4cda-878d-300165e08c91)

Once refreshed to Channels DVR, this same image and all other pertinent details are available:

![](https://github.com/user-attachments/assets/1324c285-2912-4ca5-93fa-303640bc37cb)

To be clear, though, these functions can be very useful in non-video situations. One use case might be related to organizing streaming sports content and getting important details into Channels DVR.

![](https://github.com/user-attachments/assets/a6bf8fb6-a206-46cc-a610-08446a6eb69a)
![](https://github.com/user-attachments/assets/5dc6a394-d03f-4acd-b36d-b1365440be0d)

Here, there is a TV Show for the sport, but we have created episodes that are not available in Gracenote or TheMovieDB in order to have them under a single "season". Additionally, we have added/imported information like the "episode titles" and the "duration".

![](https://github.com/user-attachments/assets/e330173a-782f-4f5e-b7e5-6defbdf237e6)