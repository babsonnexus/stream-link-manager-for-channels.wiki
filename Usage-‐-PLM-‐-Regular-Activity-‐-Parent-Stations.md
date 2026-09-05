Aside from making parents from child stations, you also have the option to create and edit parents directly. This can be especially useful when the names provided by the m3u are not clear or specific enough and you want to easily see what they are.

![ac9a0dbf9eeb74b23c4414e6643246e05706d4b4](https://github.com/user-attachments/assets/a83f4467-0a95-4e21-9ef8-34c9a85af2f7)

There are also several optional fields to override what may be provided by the child stations. For instance, you may have a Gracenote ID for guide data that was not provided and can plug that in here.

![db5992139e909c7e580a171e6122e62eb4203add](https://github.com/user-attachments/assets/adda03d3-72b1-425c-8bad-d30dc9912287)

You can even override the default priority order of the Playlists if you have a use case to make a specific source for one particular station be the first choice.

![739952044ed62f8951e9a4b75f8f08920b143be9](https://github.com/user-attachments/assets/e4fa1027-ec5a-4b8a-99ef-4aa822a4f567)

Under this menu is also the 'Delete' selection.

![image](https://github.com/user-attachments/assets/31d13b97-c6e9-4281-948c-166ef6173c9f)

Using this selection, you can set it for multiple parents at once, resulting in all of them being deleted on save and their child stations being unassigned.

Should you try to create a new parent using the 'Delete' tag, it will be assigned 'None'.

Importantly, you can temporarily turn off a Parent Station by making it inactive.

![image](https://github.com/user-attachments/assets/9de02219-2dfa-44db-b059-905986db5148)

This is useful for many cases, such as seasonal programming. This also saves you from having to manage the stations in downstream tools like Channels DVR where you would have to either hide/unhide or add/remove from Channel Collections.

There may be some cases when you want even more granular control for a station than is shown in `Parent Stations`. In these situations, you can select `Edit` under the `More Fields` column.

![image](https://github.com/user-attachments/assets/f327df04-7afb-4f82-94d3-d501c21434ef)

This will bring you to the `More Parents` page. Conversely, you can navigate to that page directly and then select the station you want to edit.

![image](https://github.com/user-attachments/assets/0eff2bfb-8cf2-4dc3-9fd7-f6f061f88707)

There are a plethora of potential fields to edit here, although almost all of them are optional. One special one in particular is `Additional XML Guide Categories`.

![image](https://github.com/user-attachments/assets/76b2d457-2f98-4034-ae9f-161b7458aa22)

For consumption tools like Channels DVR, when a station receives its guide data from a XML source, it ignores the guide categories in the playlist. As such, what this does is append additional categories to the individual programs of that station in the XML guide source, thus ensuring the these programs can use them for other features like automatic station lists. Think of the idea of adding a tag for "Olympics" to a FAST provider station that contains that type of programming, but does not label it as such.
