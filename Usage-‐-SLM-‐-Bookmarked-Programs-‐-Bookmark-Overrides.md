There are certain overrides at the program level that can either be input or imported, although the selections vary by the type. Users of the "Channels DVR" Edition in particular have the opportunity have these values sync'd into Channels DVR during regular refresh processes. For other Editions, this remains more information for the time being.

_NOTE: For an overview of the import metadata functions, read about the similar function for the lower level details [here](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Advanced-Selections-and-Overrides). The same concepts apply, just to the program itself._

#### Movie
![](https://github.com/user-attachments/assets/a28b007d-1d87-4e8c-8415-74e57a156d7a)

#### TV Show
![](https://github.com/user-attachments/assets/5321257c-2ed4-431d-aa16-6e9b789dae2e)

#### Video Group
![](https://github.com/user-attachments/assets/cbf92909-d06c-4bff-ab3c-5eea832dc44e)

Of note, these override fields include:

* **Title:** What the visible program name is.

* **Summary:** A description for the program.

* **Image Type** and **Image (Manual):** The picture used to represent the program, either based upon the list of available episodes/videos or a direct link to an image provided by the user.

   ![](https://github.com/user-attachments/assets/7dbc5a8d-c364-4c8d-97c6-2a6792e1879b)

* **Sort and Sort Order:** For videos, in what order should they appear and be listed.

   ![](https://github.com/user-attachments/assets/c0fcf999-de83-49da-a595-fd7618c8d6c0)

   This includes being able to set the order manually, which appears in its own block.

   ![](https://github.com/user-attachments/assets/f67a5f41-3282-4b4c-a8a1-3895f05b6553)

   The name of the videos shown are dependent upon if the user has added a `Video Title` override or not.

   ![](https://github.com/user-attachments/assets/92c72e1a-4937-419b-9430-73c91783156b)

Altering individual components like the aforementioned video title or TV Shows episodes, as well as affecting items like `Summary` and `Image` for a Movie, is discussed [elsewhere](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Advanced-Selections-and-Overrides).

---

### Example

---

Here, we have a Video Group where we have set the `Image Type Override` to use the `First Episode/Video Image` and made the order be `Original Air Date (Forward)`.

![](https://github.com/user-attachments/assets/61d2e1da-7940-484b-ab95-52945e574f1a)

Note that the `Original Air Date` is an imported value from the individual videos. With this in place, after doing an update to Channels DVR, the Video Group gets what we have put in place.

![](https://github.com/user-attachments/assets/66d028f7-cf31-410e-a910-e415b9ba0a09)

Note the current order of the episodes and the image used:

![](https://github.com/user-attachments/assets/d1091cff-f1cb-411d-8712-466aac022011)

Now we could change the order to `Original Air Date (Reverse)` and refresh this selection to Channels.

![](https://github.com/user-attachments/assets/f1ab08ae-625a-4d2c-890e-73fd5493629e)

Now, the episode order has changed, as has the program image since it is based upon what is the "first" video:

![](https://github.com/user-attachments/assets/a445d280-7b4d-4869-bffb-74d5ac9a6faf)

This is also true if we set a "manual" order.

![](https://github.com/user-attachments/assets/afccc9f4-9ac6-4c1d-856c-481de2849d05)

This is accomplished by giving the videos a season/episode number, thus reflecting that same setup:

![](https://github.com/user-attachments/assets/616025dd-72dd-4994-a2bf-27eb66983dc7)