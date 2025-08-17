### General Manual Considerations

Sometimes when searching, you still might not be able to find the Movie or Show you are looking for. While uncommon (see [**Troubleshooting / FAQ**](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Troubleshooting-&-FAQ)), it may happen, especially for rare or foreign content. Also you may have Videos that do not fit neatly into the Movie or Show categories. In these cases, you can always create a manual bookmark.

![image](https://github.com/user-attachments/assets/e7d28e94-f44d-4fa7-8568-5df08514aa37)

While Movies are relatively the same as with a search, Shows provide a different setup when clicking ```Add Manual```:

![image](https://github.com/user-attachments/assets/ab08b780-1022-46df-83f6-59e5b8c8ba8e)

Note that you will only be allowed to continue once you've correctly put in the number of seasons and episodes per season.

![image](https://github.com/user-attachments/assets/e31c222c-326c-4f9a-9b17-93bd99fe55db)

![image](https://github.com/user-attachments/assets/a4532884-85c5-4f9a-9be7-39069abde5e1)

Here you will see the episodes created as designed by the user. It should be highlighted that manual entries require a ```Stream Link Override``` to be entered, otherwise they will not generate a Stream Link file.

### Videos and Video Groups

Videos are somewhat similar to Shows in that the user is creating a 'Video Group' name and must select how many individual videos they might want.

![image](https://github.com/user-attachments/assets/e4bd1e27-eca3-43b7-a212-0251f0180b4c)

A number is required before continuing.

![image](https://github.com/user-attachments/assets/907babcf-e9a0-4559-aa74-20b60cbc6e36)

Once this is done, the regular selections and controls will be made available:

![image](https://github.com/user-attachments/assets/03dec435-b7a7-41b8-b8b5-627510d22cab)

Videos within a Video Group must have unique names (names can be repeated in other groups). By default, they are just given generic names like 'Input name for Video 01', prompting you to change them. Should you remove the name and not put one in, that default name will be restored. If you give two or more videos the same name, all subsequent ones after the first will be given a name upon 'Done/Generate' that will let you know they are duplicates.

Since these are manual entries, you must give them a 'Stream Link/File Override' in order for files to be generated. See [**Special Actions**](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Special-Actions) for other considerations, including about making Stream Files instead of Stream Links for various reasons and purposes.

Unlike seen with 'episodes' for TV Shows, Videos are not reordered in **Stream Link Manager** to be shown alpha-numerically, but instead are just displayed by creation date. In Channels DVR, you can sort any way you want, but SLM is handling their creation and management in a different manner.

![image](https://github.com/user-attachments/assets/22428150-2633-4b9c-854f-e385121b6fe6)

Otherwise, they are exactly like other programs.

### Importing Playlists

---

### NOTE: The following function is presently in development/[pre-release](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Prerelease).

_Current status can be found [here](https://github.com/babsonnexus/stream-link-manager-for-channels/issues/37)._

---

Another way to add videos and a video group is by importing an existing playlist.

<img src="https://github.com/user-attachments/assets/6001c94a-14e7-4870-9ba9-af42915c5fb3"><br>

As with the other manual programs above, you must still fill in the same fields like the `Release Year`. The key difference is instead of inputting a name, you put a link to the playlist.

<img src="https://github.com/user-attachments/assets/b4020dfe-f0c3-4a9d-99cd-39292450a7bb"><br>

For example, a YouTube playlist would be something like `https://www.youtube.com/playlist?list=PL14ROmPIeY8pwm_a8IZJtpIL60E1dLu6L`. Do note that at this time only YouTube playlists can be imported directly using this method. However, in the future, other providers like Twitch will be added. In the meantime, if you want to use other providers, you must use the manual method as highlighted above. Once you do the import, though, you'll be brought to a similar setup as seen with manual videos.

<img src="https://github.com/user-attachments/assets/74e09227-3cc1-4dc1-9dd0-a07f4b707033"><br>

Unlike with manual additions, all of the appropriate metadata is already imported. Still, you can make any modifications you want at this point.

_**NOTE:** Currently, this function will only import the first 100 videos in the Playlist._