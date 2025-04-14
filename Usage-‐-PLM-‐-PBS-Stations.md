PBS streams local versions of its stations from its website, but it is not possible to directly integrate these outputs into PLM or other downstream consumers like Channels DVR. However, if you install the [**VLC Bridge PBS**](https://gitlab.com/miibeez/vlc-bridge-pbs) tool, you can quickly gain access to the local PBS stations that are available in your market. Nevertheless, this is not foolproof as the function is dependent upon internet geolocation, which oftentimes is not accurate, especially if you have a cellular or satellite provider. To resolve this situation and make sure you can receive your legally entitled stations is the **PBS Stations** internal playlist.

In order to use this, it is as simple as checking off the box for `PBS Stations` under `Internal Playlists` on the `Manage Playlists` page and putting in the base link to your local copy of **VLC Bridge PBS** (i.e., `http://localhost:7777`).

![image](https://github.com/user-attachments/assets/24fb642e-73d9-4cb9-8c13-9ff2f487024b)

Once you have done so, a new playlist will appear under `Uploaded and Generated Playlists, Guides, and Related Files`.

![image](https://github.com/user-attachments/assets/e164cc33-1db4-40ee-9ee2-ad098818045c)

This playlists is created dynamically every time it is called, so it always up-to-date. The data for it [is available here](https://github.com/babsonnexus/stream-link-manager-for-channels/blob/main/executables/pbs_stations.csv) for review and those who would rather build their own m3u files instead of taking advantage of all the features inherent in PLM.

At this point, the PBS Stations playlist can be added directly to Channels DVR with the click of the button shown above.

![image](https://github.com/user-attachments/assets/d826bdbd-16b6-435e-855f-392fa67d16da)

The data already contains everything necessary for a fully functional playlist, including unique channel IDs, individualized and differentiating icons, and Gracenote IDs for guide data. Of course, though, you can (and it is recommended to do so) select `Add to Playlists` instead and parse these through PLM like any regular station. This will give you the ability to quickly assign the ones you want and are entitled to and set the rest to ignore, well before these stations hit any other programs.

![image](https://github.com/user-attachments/assets/71ecbe05-ca0d-41d3-a40c-188def21ace4)

In either case, it is recommended to be careful while channel surfing. If PBS sees too much activity too quickly, it may time you out for several seconds. This might give the impression that a station does not work, but if you try again it will start playing normally.