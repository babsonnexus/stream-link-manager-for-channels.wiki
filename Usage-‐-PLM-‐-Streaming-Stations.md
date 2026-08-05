Not all potential stations are available in m3u form. For instance, there are live streams on some websites or in video providers like YouTube, Twitch, news sites, and more! In order to integrate these is the **Streaming Stations** add-on for **Playlist Manager**.

* **[Manual Stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Manual-Stations)**
* **[Managed Stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Managed-Stations)**

**Streaming Stations** options are available on the `Manage Playlists` page under `Internal Playlists`.

![image](https://github.com/user-attachments/assets/a1386a64-5889-4688-8ff8-38b92c1d98dc)

Out of the box, you do not have to do anything here. However, depending upon which functionality you want to undertake, it is recommended to make several decisions. First, although you can use the "Manual" method directly, it is highly recommended to use the "Managed" way as that automatically builds all the relevant m3u data for you. More so, in order to take advantage of this, you must check on the `Streaming Stations` option. This will make the `Streaming Stations` page visible, as discussed in the link above for "Managed Stations". Similarly, the `Station Start Number` and `Max Stations per m3u` are covered there as well since they apply specifically to that approach.

The rest of the options, though, modify how both Streaming Stations through either approach, plus **[SLM Streams](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Special-Actions-%E2%80%90-SLM-Streams)**, function. Due to YouTube's aggressive actions around eliminating outside tools accessing their streams, in order to continue to use the "HLS" methodology, you may need to provide a **[PO Token](https://github.com/yt-dlp/yt-dlp/wiki/PO-Token-Guide)** server. The **[BgUtils POT Provider](https://github.com/Brainicism/bgutil-ytdlp-pot-provider)** project provides the easiest approach to this and PLM/SLM has been set up to take advantage of it. You can follow the directions on that webpage to set up a server, or use this Portainer Stack / Docker Compose:

```
services:
  bgutil-provider:
    image: brainicism/bgutil-ytdlp-pot-provider:${TAG:-latest}
    container_name: bgutil-provider
    ports:
      - "${HOST_PORT:-4416}:4416"
    environment:
      - TZ=${TIMEZONE:-UTC}
    restart: unless-stopped
```

The environment variables can be set similar to below, depending upon your needs.

![image](https://github.com/user-attachments/assets/f7bab61d-7545-4b7c-bc23-07d538906f65)

Non-Docker users should follow the "Native" directions under the "Set up the provider" section.

Please note that using PO Tokens is highly experimental at all levels. There is no guarantee of better results as this is an area that is highly in flux. More so, it takes noticeably longer to start a stream from YouTube using this approach. Nevertheless, it may become necessary at some point in the future to have this, especially for static videos. Also, please be aware that PO Tokens are just for YouTube; no either providers are impacted even if this option is turned on.