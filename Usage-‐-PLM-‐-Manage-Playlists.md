In the navigation pane, select ```Manage Playlists```. Scrolling towards the bottom, you should see the ```Enter Playlists``` section, appearing somewhat like this:

![image](https://github.com/user-attachments/assets/4884c3e4-b6d6-4181-aa3b-ee878a8f5123)

Here you can add links to your m3u(s) and corresponding Electronic Program Guide(s) [EPG(s)], giving each one a unique name. Be sure the correct "Stream Format" is selected for dealing with different types of interpretation engines.

![image](https://github.com/user-attachments/assets/74f2b66c-3d51-45ae-8efd-35ed803dfbd1)

You can always modify these after the fact, too, including renaming or removing them with little to no repercussions. However, if you remove all Playlists, it is considered a complete reset of the tool. Additionally, instead of removing, you can just make the playlist "inactive" by unchecking the appropriate box. Note that when you do so, the playlist will be hidden from prioritization and its child stations will also not be visible for parent assignment (both of which are discussed below). Otherwise, as shown in the example image, you can add ones with only a m3u and no EPG, especially those that already have Gracenote IDs for guide data. You can even pull the m3u(s) from built-in Channels DVR lists like the ones for HDHR and TVE. Since some stations are both in either of those and on FAST providers, this gives a way to match them together, if desired.

![e3581e7eadd6f020fdd63b662a40469816592e3a](https://github.com/user-attachments/assets/b3880f05-4fd4-4164-900c-0fd0df06771c)

As another option, you can upload your own playlists and guide files. This is also where you will find internal and generate playlists, such as with [managed streaming stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Managed-Stations), [PBS stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-PBS-Stations), and other [internal playlists](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Internal-Stations).

![image](https://github.com/user-attachments/assets/13d16fd6-4198-4aa4-9b09-3b50eda9d30a)

When you upload or generate a file, it is given a link that you can use in the ```Enter Playlists``` area above. To simplify the process, you can also just click the `Add to Playlists` button.

![image](https://github.com/user-attachments/assets/50d28316-94dd-4f66-913a-436046a3c413)

As you add each source, they are given a priority. You adjust that value in the ```Prioritize Playlists``` section. In the end, PLM will parse through each of these sources in priority order (excluding inactive playlists) to find the matches for individual stations, and this sequence will determine which one to use. For instance, *CBS News* is available on many providers, but based upon the order shown below, in this example it will take the one from Channels (TVE) over the ones on Plex, Pluto, etc...

![31a0a4916609bf4c678658bdedfcbb2867934f05](https://github.com/user-attachments/assets/c5fb201b-1aea-4661-98c1-6b79814fd688)

Back on the ```Final Playlists``` page, there is a button called ```Update Station List```. Pressing this will then read through each of the m3u playlists and gather all the stations for your assignment.

![a4ceabc270ea0fb923a608dbf46342026816a893](https://github.com/user-attachments/assets/7fbe62bb-65c9-4aea-a75a-b2b52bf7f002)

In a later step, we will discuss automating this to get updates on a daily basis. In the meantime, you should now have a complete list of available stations to work with.

![db663d71a1c6de53f69fff5c475b1d7b2200af02](https://github.com/user-attachments/assets/6f03a8fa-c91b-4d6c-9814-8c2aa5184223)
