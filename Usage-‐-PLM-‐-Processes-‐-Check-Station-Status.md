While there are many sources for playlists, not all of the resulting stations are valid or working for any number of reasons. Or, similarly, a source playlist might have a mix of HLS and MPEG-TS streams and it is not clear which ones are which. As such, it can be frustrating to launch a station and find that it is not available only after the fact. To alleviate this issue, users can turn on the `Check Station Status` option in the `Final Playlists` area.

![image](https://github.com/user-attachments/assets/201a092e-1121-49c4-909b-9e4c84269e37)

This is off by default for reasons that will be outlined below. However, just turning it on here is not enough; you must also activate it for each source playlist in the `Manage Playlists` area.

![image](https://github.com/user-attachments/assets/65e9f3b6-6c70-4e3d-927e-260ff6d5aa86)

There are some playlists that you would most likely not want to run this process for. For instance, HDHR might not be a good choice because the rapid nature of the checks might result in filling all the available tuners and ending up with a false negative. For similar reasons, **[PLM Internal Playlists](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Internal-Stations)** should most likely not be checked off because of the circular references and slower start-up time for some stations. Also, things tied to other tools like [**Chrome Capture for Channels**](https://community.getchannels.com/t/chrome-capture-for-channels/36667/130), HDMI encoder capture, and similar situations would not be best.

Further, on the `Assigned` and `Unassigned` pages, you can choose to disable this feature for each unique child station, especially if one is being particularly troublesome.

![image](https://github.com/user-attachments/assets/51c9546d-b6b9-4a1c-a99b-792abb80527d)

By default, each existing and newly added source playlist is set to be off, so you must "opt in" to run the test against these child stations (although new and existing child stations are individually set to "on" when they get added). When you do so, you may see in the logs the results being parsed.

```
2025-05-13 13:26:58.729844:  Starting check of child stations...
2025-05-13 13:27:01.607982:  INFO: ESPN on EPlusTV (Linear) [ESPN] responded 'HLS'.
2025-05-13 13:27:02.670048:  INFO: ESPN2 on EPlusTV (Linear) [ESPN2] responded 'HLS'.
```

There will also be additional lines if there is some difficulty connecting for any reason. The process will make several attempts with a short spacer between each one. Eventually, though, the process will have to move on and the ones that cannot be connected to will look something like this:

```
2025-05-13 13:28:44.093295:  INFO: Cooking Panda on VLC Bridge - Distro TV [cooking-panda] responded 'fail'.
```

After some time, the process will complete. Although source playlists that are inactive, source playlists that are not set to check, and child stations with a parent of `Ignore` are skipped during these tests, it can still take a significant amount of time based upon the literal number of final child stations that the program needs to look through.

```
2025-05-13 13:37:36.718312:  Finished check of child stations.
```

After the process is complete, you can [run the report](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-MTM-%E2%80%90-Reports-&-Queries) `Linear: Stations - Parents and Children` and filter to see which child stations are now disabled or have been detected as either HLS or MPEG-TS.

![image](https://github.com/user-attachments/assets/47def590-492e-4d1d-8db1-b95def7965b5)

You can see similar results in the `Unassigned` and `Assigned` stations pages, too:

![image](https://github.com/user-attachments/assets/763b16e6-b846-4ab3-804e-9b9a0608fac9)

Or, to get a quick glance, visit the `Final Playlists` summary area:

![Image](https://github.com/user-attachments/assets/7fe10ac3-4fbe-489b-8f6f-cab44cdb9996)

Do note that the "Disabled" bar is only visible if the `Check Station Status` feature is enabled.

Should the station respond but its streaming format be unclear, or if the station is skipped entirely, there will be no value in the station status field. These activities will happen whenever you run the `Update Station List` process, so make sure you have enough buffer space in your [automation](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-MTM-%E2%80%90-Automation) settings. Afterwards, when the `Update m3u(s) & XML EPG(s)` process is run, any child station that is `Disabled` will not be assigned to a Parent. In the end, you may see a significant change in total station counts and distribution.

![image](https://github.com/user-attachments/assets/5aedd4c6-3b5f-4635-9da6-56744590876f)

![image](https://github.com/user-attachments/assets/2e001f18-c38c-4434-8ad5-db4f1efbd8af)

Of note, a child station that is "Disabled" (of which there are several types, such as failure to respond, skipped, had DRM, etc...) will not be able to be assigned to a Parent. Further, if a child station is detected as a different stream format than its source playlist, it will be reassigned appropriately. However, `Stream Format Override` still takes precedent.

Additional details, controls, functionality, information, and more can be found on the [**Settings and More**](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Processes-%E2%80%90-Check-Station-Status-%E2%80%90-Settings-and-More) page.

---

### Example

---

Here we have a single HLS Source Playlist:

![image](https://github.com/user-attachments/assets/bb63d3c2-618d-4851-813e-61f05359c6ed)

After all the child stations are loaded and assigned, we can see that none have an override of MPEG-TS:

![image](https://github.com/user-attachments/assets/8d1d0441-e805-4e83-9845-f0de765762d3)

However, when we create the final playlists, we do end up with both HLS and MPEG-TS ones (as well as non-working stations not getting assigned to either) based upon the `Check Station Status` scan:

![image](https://github.com/user-attachments/assets/0720e52b-0661-449c-96f0-73af67bf89bc)

Now, if we go to a known MPEG-TS station and force it to be HLS, we can see that impact:

![image](https://github.com/user-attachments/assets/7b0ddce1-02d7-4a5e-9f1c-16e6926220ca)
