PBS streams local versions of its stations from its website, but it is not possible to directly integrate these outputs into PLM or other downstream consumers like Channels DVR. However, if you install the [**VLC Bridge PBS**](https://gitlab.com/miibeez/vlc-bridge-pbs) tool, you can quickly gain access to the local PBS stations and various substations (i.e., PBS Kids, Create, World, NHK World, First Nations Experience, etc..) that are available in your market.

![image](https://gitlab.com/-/project/44098137/uploads/08ac20cea06830277fd85ba2ef8042c7/image.png)

Nevertheless, this is not foolproof as the function is dependent upon internet geolocation, which oftentimes is not accurate, especially if you have a cellular or satellite provider. To resolve this situation and make sure you can receive your legally entitled stations is the **PBS Stations** internal playlist.

In order to use this, it is as simple as checking off the box for `PBS Stations` under `Internal Playlists` on the `Manage Playlists` page and putting in the base link to your local copy of **VLC Bridge PBS** (i.e., `http://localhost:7777`).

![image](https://github.com/user-attachments/assets/24fb642e-73d9-4cb9-8c13-9ff2f487024b)

Once you have done so, a new playlist will appear under `Uploaded and Generated Playlists, Guides, and Related Files`.

![image](https://github.com/user-attachments/assets/e164cc33-1db4-40ee-9ee2-ad098818045c)

This playlists is created dynamically every time it is called, so it always up-to-date. The data it's based upon is scraped from the PBS website and API, and then stored in **Streaming Library Manager**. Thus, you can see this base data at any time in the **[Files](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-Controls-%E2%80%90-Files)** area:

![image](https://github.com/user-attachments/assets/e3447795-e08c-4a2c-acd6-16d449b1bff1)

In order for this to be populated, at least one scrapping needs to happen. If the table is empty when you try to retrieve the PBS Internal Playlist, it will populate automatically, taking about 90 seconds. Since PBS stations do not change on a regular basis, it is safe to leave this as-is for a while. Otherwise, you are free to either manually or automatically have the PBS data re-scraped using the **[Automation](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-MTM-%E2%80%90-Automation)** screen:

![image](https://github.com/user-attachments/assets/d5224aba-0e42-4253-9a26-fa8c25fda24c)

With all of this set, the PBS Stations playlist can be added directly to Channels DVR with the click of the button shown above.

![image](https://github.com/user-attachments/assets/41308b92-6126-4926-832e-5650920d2f0a)

The data already contains everything necessary for a fully functional playlist, including unique channel IDs, individualized and differentiating icons, and Gracenote IDs for guide data. Of course, though, you can (and it is recommended to do so) select `Add to Playlists` instead and parse these through PLM like any regular station. This will give you the ability to quickly assign the ones you want and are entitled to and set the rest to ignore, well before these stations hit any other programs.

![image](https://github.com/user-attachments/assets/8f536eaf-03f4-4eec-9a63-b8ed5d10d7d4)

In either case, it is recommended to be careful while channel surfing. If PBS sees too much activity too quickly, it may time you out for several seconds. This might give the impression that a station does not work, but if you try again it will start playing normally.