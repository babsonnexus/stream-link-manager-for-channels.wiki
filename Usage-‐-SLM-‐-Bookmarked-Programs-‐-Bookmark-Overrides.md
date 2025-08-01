---

### NOTE: These functions are presently in development/[pre-release](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Prerelease).

_Current status can be found [here](https://github.com/babsonnexus/stream-link-manager-for-channels/issues/37)._

---

Users of Channels DVR also have the opportunity to adjust certain fields when adding or modifying a Movie, TV Show, or Video Group, although the selections vary by the type.

#### Movie
<img src="https://github.com/user-attachments/assets/960303a7-7875-4237-a7d8-dda071c2ce4b">

#### TV Show
<img src="https://github.com/user-attachments/assets/23ed099b-3402-4716-8073-700f8bcab8f6">

#### Video Group
<img src="https://github.com/user-attachments/assets/09b4352a-1001-4269-8fa3-40efbec900a8">

####

Of note, these override fields include:

* **Title:** What the visible program name is.

* **Summary:** A description for the program.

* **Image Type** and **Image (Manual):** The picture used to represent the program, either based upon the list of available episodes/videos or a direct link to an image provided by the user.

   <img src="https://github.com/user-attachments/assets/b7842d87-b833-441d-9d2a-91b9843a3914">

* **Sort and Sort Order:** For videos, in what order should they appear and be listed.

   <img src="https://github.com/user-attachments/assets/feaf353f-b2b9-47bd-b308-0f3dfedf9aae">

   This includes being able to set the order manually.

   <img src="https://github.com/user-attachments/assets/81557e9a-e8fd-4e28-8dac-0086a1a9d62e">

   The name of the videos shown are dependent upon if the user has added a `Video Title` override or not.

   <img src="https://github.com/user-attachments/assets/49d040f8-b760-49d9-a283-c230c83e10f6">

Altering individual components like the aforementioned video title or TV Shows episodes, as well as affecting items like `Summary` and `Image` for a Movie, is discussed [elsewhere](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Advanced-Selections-and-Overrides).

---

### Example

---

Here, we have a Video Group where we have set the `Image Type Override` to use the `First Episode/Video Image` and made the order be `Original Air Date (Forward)`.

<img src="https://github.com/user-attachments/assets/61d2e1da-7940-484b-ab95-52945e574f1a">

Note that the `Original Air Date` is an imported value from the individual videos. With this in place, after doing an update to Channels DVR, the Video Group gets what we have put in place.

<img src="https://github.com/user-attachments/assets/66d028f7-cf31-410e-a910-e415b9ba0a09">

Note the current order of the episodes and the image used:

<img src="https://github.com/user-attachments/assets/d1091cff-f1cb-411d-8712-466aac022011">

Now we could change the order to `Original Air Date (Reverse)` and refresh this selection to Channels.

<img src="https://github.com/user-attachments/assets/f1ab08ae-625a-4d2c-890e-73fd5493629e">

Now, the episode order has changed, as has the program image since it is based upon what is the "first" video:

<img src="https://github.com/user-attachments/assets/a445d280-7b4d-4869-bffb-74d5ac9a6faf">

This is also true if we set a "manual" order.

<img src="https://github.com/user-attachments/assets/afccc9f4-9ac6-4c1d-856c-481de2849d05">

This is accomplished by giving the videos a season/episode number, thus reflecting that same setup:

<img alt="image" src="https://github.com/user-attachments/assets/616025dd-72dd-4994-a2bf-27eb66983dc7">