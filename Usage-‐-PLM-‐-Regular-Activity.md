As shown at the top of the main page, PLM will give you the status for each of the stations it finds in the provided m3u(s). "Unassigned" stations are ones that need to be given a "Parent". The Parents themselves are a grouping of the stations that came from the m3u sources.

Navigating to ```Unassigned Stations``` and clicking the ```Expand / Collapse``` button will show you all the stations (in alphabetical order) that are looking to have a Parent assignment. The only way a station becomes available is if it has been assigned to a Parent. There is no penalty for not assigning a station aside from not being able to see what's new.

![61319a5dd6c4add232bb800b8d90ecb557443b02](https://github.com/user-attachments/assets/9d882890-d405-4852-8b06-3092bdcdf5d5)

To the far right, there is a button called ```Make Parent```. Clicking this will create a new Parent that has the same name as that station and assigns that station as a "Child" to that "Parent". For instance, if we click ```Make Parent``` for *00s Replay*, we will end up with a new Parent like this in the ```Parent Stations``` area:

![image](https://github.com/user-attachments/assets/38307393-08e3-49d6-8c41-d5b10d71ea07)

You also have the option to create and edit parents directly. This can be especially useful when the names provided by the m3u are not clear or specific enough and you want to easily see what they are.

![ac9a0dbf9eeb74b23c4414e6643246e05706d4b4](https://github.com/user-attachments/assets/a83f4467-0a95-4e21-9ef8-34c9a85af2f7)

There are also several optional fields to override what may be provided by the child stations. For instance, you may have a Gracenote ID for guide data that was not provided and can plug that in here.

![db5992139e909c7e580a171e6122e62eb4203add](https://github.com/user-attachments/assets/adda03d3-72b1-425c-8bad-d30dc9912287)

You can even override the default priority order of the Playlists if you have a use case to make a specific source for one particular station be the first choice.

![739952044ed62f8951e9a4b75f8f08920b143be9](https://github.com/user-attachments/assets/e4fa1027-ec5a-4b8a-99ef-4aa822a4f567)

Under this menu is also the 'Delete' selection.

![image](https://github.com/user-attachments/assets/31d13b97-c6e9-4281-948c-166ef6173c9f)

Using this selection, you can set it for multiple parents at once, resulting in all of them being deleted on save and their child stations being unassigned.

Should you try to create a new parent using the 'Delete' tag, it will be assigned 'None'.

As you add Parents through either method or en masse as described below, they become available for direct assignment. For instance, if we take the first *21 Jump Street* and click ```Make Parent```, the second one will now have that new Parent as an option for selection.

![b9ca3de36b2aa5565aa0b0ca3822563b410b7d2b](https://github.com/user-attachments/assets/9f17791e-601e-41bd-bf26-a07e19f38ccc)

After doing so, click the ```Set Parent``` button to save this selection. The same activity can also be done with the "Ignore" option. This is like the "Hidden" choice in Channels to make a station not available in the final product.

![8a41e4f7e4e08fa0ba3c2a6ee64b48bff8d88bc8](https://github.com/user-attachments/assets/156b582c-2ae0-4168-bf61-78e6e310e993)

You can also make multiple selections at a time and then click the floating ```Save All``` button to set each of them. This includes the "Make Parent" option so you can push multiple stations into new Parents all at once.

![eb7cf5e9c730cb3bfb37e6192b104e538cf42a8b](https://github.com/user-attachments/assets/2f4049b7-cb23-4b6c-bb8a-713bb816360c)

Conversely, you can set the Parent for everything visible on the screen at once using the `Set Visible` button.

![385899452-9cf8da42-a639-443f-a6ed-f2b87a516bea](https://github.com/user-attachments/assets/1448813e-7894-47a3-a946-7668cfdec093)

This works with both scrolling downward to get more or all available stations, or using the filter functionality.

Everything that is set for a station can always be changed and even undone in the ```Modify Assigned Stations``` section:

![image](https://github.com/user-attachments/assets/7909d3d0-108c-4f6c-8b7f-c77ca8dc8ad8)

As you make your assignments, the chart on top of the ```Main Page``` updates to let you know the status of your stations. "Assigned to Parent" means that a Parent has at least one child and will create a unique station. "Redundant" means that a Parent has additional children (i.e., repeating/same stations) and that they are available if the higher priority option goes away for any reason.

![7f176279fe9fa3788090d2d1a9b458cf5a6ab46b](https://github.com/user-attachments/assets/940e11f0-b7ec-44c5-8302-236a5285b4b3)

At any time, you can also click the ```Update m3u(s) and XML EPG(s)```. This is the process that will parse through all of these parent-child assignments and create the playlists and guide links that you will load into Channels DVR or other tools. It should be noted that when PLM processes a station, if a certain field does not have a value in the higher priority playlist, it will take that field from a lower priority one. For instance, if your preferred playlist does not have a "description", but a lower priority one does, it will get that "description" and make it available in the final output.

![e3ba0b4c08c7abceba0f1f7e10c04bdacc010572](https://github.com/user-attachments/assets/8a931bb1-da96-4ac7-988b-ff0c1b1ceb41)

As before, this process can be automated and is discussed later. At this point, though, you will now have fully active m3u and EPG files that you can integrate. The links will be visible at the top of the page:

![ecb35db14a4e60ba4eca7d72d322b2d1147cb004](https://github.com/user-attachments/assets/0f8a4331-3243-4b56-9707-0c9916a452e1)

"Gracenote" m3u files do not have XML EPG data because the guide information comes from the loaded Gracenote ID. On the other hand, all the "Non-Gracenote" m3u(s) do require their own corresponding XML EPG. Either way, each is split between "HLS", "MPEG-TS", and "STRMLNK" options since those are interpreted by Channels DVR differently. Also, depending on circumstances described below, you may end up with multiple of these lists.

![7d29a9e78fb4a76389438800549f02a6ff5f67ea](https://github.com/user-attachments/assets/0b122137-be06-4262-b106-07a132a9103d)

From this point, you could directly load these playlists into Channels DVR with a click of a single button.

![image](https://github.com/user-attachments/assets/2f6657a3-df78-43e4-8540-35c14df8256b)

This is true for all **Playlist Manager** final result playlists and guide data:

![image](https://github.com/user-attachments/assets/f6628d3d-0b1e-4009-a50c-5d6f5ae51c0f)

Clicking on any of these active buttons will result in completely filled in 'Custom Channels' being added to Channels DVR.

![Image](https://github.com/user-attachments/assets/ebdb1527-b58d-419d-a38b-4734384cb205)

For Gracenote or ones without guide data, they may look something like this:

![Image](https://github.com/user-attachments/assets/a776b20d-6b2d-4790-aa72-06627be28eee)

If the playlist is associated with guide data, that will be set, too, and be made to refresh hourly:

![Image](https://github.com/user-attachments/assets/98c58f43-9d89-4cfe-9aa8-373eecbf03aa)

Being that these are normal 'Custom Stations', you are free to update them from there. Accidentally clicking the button again will not result in two sources, but the same source being reset to default. HLS, MPEG-TS, and STRMLNK all function exactly the same.

For Non-Channels DVR users, they will just see disabled buttons:

![Image](https://github.com/user-attachments/assets/a65a81b2-d3ea-4953-abd6-fe40dc533e90)

For now, this is a Channels DVR only function, but the code is built to allow the same function for other tools in the future.

At this point, you have everything you need and can continue using PLM as a regular function. However, there are several settings and automated routines to consider before proceeding.