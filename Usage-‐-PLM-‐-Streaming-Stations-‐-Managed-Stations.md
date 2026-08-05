While maintaining your own m3u using the "[Manual Stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Manual-Stations)" option is available, it does not take advantage of the functionality inherent in PLM. Clicking on `Streaming Stations` will reveal the "Managed Stations" area for this tool:

![image](https://github.com/user-attachments/assets/9099d1f1-7958-4ff8-945f-e650f80507c5)

![image](https://github.com/user-attachments/assets/85ee46b1-9f7a-42d9-821a-7988a52d2e00)

If you do not see this option, review the [general settings for Streaming Stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations). While there are several items that apply to both the "Manual" and "Managed" methods, a significant set relates specifically to the "Managed" way.

![image](https://github.com/user-attachments/assets/1cdd6bb8-9028-4011-b3c0-228a578a1c07)

Similar to settings for overall **Playlist Manager**, `Streaming Stations` has its own station numbers and maximum number of stations per playlist. How you approach this will depend upon how you intend to integrate Streaming Stations, either directly into something like Channels DVR or parsing through the main PLM functionality, which is recommended.

Meanwhile, outside the core settings, is the input and testing area. In the first row, you can select a `Source`, put a `URL`, and click the `Test` button, which will do the same function as going to the direct links discussed under [manual stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Manual-Stations).

![image](https://github.com/user-attachments/assets/16948ca2-26c5-4c27-97bc-6b9c5b96eb6d)

![image](https://github.com/user-attachments/assets/ed28208e-bd49-46c4-8dfc-dbc9522c92e3)

![image](https://github.com/user-attachments/assets/fad552d7-3bff-4ee1-a5d4-909625df09cc)

Doing so will give you the option to open the streaming m3u8 or similar extension in the tool of your choice, thus confirming the availability and correctness of the original `URL`. If nothing happens, it is most likely you have a pop-up blocker enabled that is blocking this function and need to add an allowance exception for **Streaming Library Manager**.

![image](https://github.com/user-attachments/assets/9a85673e-f6d7-4e9c-9f40-e7dc9f352f4c)

![image](https://github.com/user-attachments/assets/22e67d87-86ab-419f-8e95-f770b846b3f5)

Should you be using the `Live Stream (MPEG-TS)` option for something like a MPEG-DASH Media Presentation Description (MPD) live stream...

![image](https://github.com/user-attachments/assets/e99e37ae-f640-4b2e-b001-d4e3bfa16f5c)

...you might get a pop-up that does not play in the browser. Rest assured this is a valid result due to how this particular feature works. It should only be considered an issue in this or any of the other options if you receive an error similar to this:

![JP_ScreenShot_2025_01_24_16_38_46](https://github.com/user-attachments/assets/c22ed8e5-f7dd-4d2d-9a49-fd5f1dae5f90)

_**NOTE**: Due to YouTube's aggressive actions around eliminating outside tools that access their streams, it is highly recommended to permanently switch that content to the "MPEG-TS" option. If you want to stick with the "HLS" methodology, you also have the ability to provide a PO Token server, which, as discussed in the main Streaming Stations article, may provide a workaround for YouTube's stance._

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

Just as with regular PLM playlists, these, too, can automatically be loaded into Channels DVR as a 'Custom Channel'. However, you could also take it to the next logical step by adding it as a source Playlist right above this value; either manually or by clicking the `Add to Playlists` button as discussed in [**Manage Playlists**](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Manage-Playlists). Therefore, you could take advantage of all of PLM's regular functions, including incorporating guide data. In the end, no matter which method you prefer, there is a simple way to integrate your web-based streaming stations that otherwise cannot be!