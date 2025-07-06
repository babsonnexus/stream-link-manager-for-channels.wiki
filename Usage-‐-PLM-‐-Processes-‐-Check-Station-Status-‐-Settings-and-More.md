---

### NOTE: This feature is currently in development/[prerelease](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Prerelease).

_Current status is available [here](https://github.com/babsonnexus/stream-link-manager-for-channels/issues/68)._

---

The automated **[Check Station Status](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Processes-%E2%80%90-Check-Station-Status)** routine will run against all valid stations, but there are some ways to adjust this process, examine a single station, and see additional detail about them. This can all be found in the `Station Status` area, which becomes visible when `Check Station Status` is activated.

![image](https://github.com/user-attachments/assets/fbd961dd-3058-4c19-bdc2-3c5e6c5d2716)

Here, you can make some modifications to how the process functions.

![image](https://github.com/user-attachments/assets/76ccc689-cb93-4df7-b93f-04cdb3ba7827)

This includes:

* **Number of Attempts:** How many times a streaming URL will be attempted before giving up. The default is "3".

* **Delay Between Attempts:** The time in seconds between attempts at a URL that fails. The default is "5".

* **Skip Playlist After Fails:** If a certain playlist has its stations failing, you can choose to skip checking the remainder of the stations within that playlist to save time. The number of allowed fails is this setting. Do note that these stations will then be marked as "Disabled (Skipped Check)" and will treated the same as any disabled one.

   <img width="214" height="146" alt="Image" src="https://github.com/user-attachments/assets/9a1b0f13-06b2-4985-8f2f-0be00d944d15" />

   The default value of "0" means infinite fails.

All of these settings can be modified at any time with little repercussions aside from how long the process may take.

Aside from these controls is the option to "Examine" any of these streams in greater detail.

![image](https://github.com/user-attachments/assets/57afa094-2c8e-410c-bf6f-8ee8e64a33c7)

All your child stations are available from a simple dropdown selector with filtering.

![image](https://github.com/user-attachments/assets/33361896-402b-4dfb-8a75-ed25ba9b9438)

Selecting a station and clicking `Examine` will try to find all types of metadata and information about that particular stream.

![image](https://github.com/user-attachments/assets/c03550bb-bd9f-4857-a49f-7ddee9e18c7e)

The resulting fields will be unique depending upon what is available and the stream type.

![image](https://github.com/user-attachments/assets/ff1dd62b-b7be-41d0-ae0a-41bff8d417f8)

The above screenshots shows an HLS stream, but here is an example of an MPEG-TS one:

![image](https://github.com/user-attachments/assets/bda8a410-f87f-4e49-b863-f834f18f8f71)

You also have the option of entering a link directly and selecting the `Manual (Input Link Below)` option.

![image](https://github.com/user-attachments/assets/83738d7b-9a10-4bce-9b8c-7e82d4d41399)

More so, you can also click the `Examine` button on the `Unassigned Stations` and `Assigned Stations` pages. For instance, here is a station that got scanned as DRM and, subsequently, became disabled.

![image](https://github.com/user-attachments/assets/4b7a1333-dca9-43eb-b70e-cdc726727da7)

Clicking on the `Examine` button will then run the analysis against that station and provide additional information, such as what type of DRM is being used.

![image](https://github.com/user-attachments/assets/7306223a-c473-458d-937b-a3f4536a50a5)

You can even run an examine against a station that would otherwise be skipped by the automated process above. Here we can see one station that was set to `Ignore`, but perhaps we want to know something about it.

![image](https://github.com/user-attachments/assets/6cacfbde-bafc-4f95-bf5a-4669ac0a9d48)

Upon clicking `Examine`, we get those details.

![image](https://github.com/user-attachments/assets/479318dc-a2e8-4771-b4f2-dfdc0361fd41)

Further, note that it came back with its stream type (HLS). This information will then be available in the `Unassigned` and `Assigned` Station pages.

![image](https://github.com/user-attachments/assets/e6eb3a48-4a95-4ecd-8454-c8b72a5694f0)

That means the `Examine` button also acts as a "rescan" option for any station you want to recheck without running the entire process! This also means you could theoretically turn off the auto-scan on all playlists and just do single station checks at your leisure.