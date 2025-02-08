**Automation** allows users to execute specialized tasks to run various steps to help manage their media or deal with specific issues/use cases. These often consist of elements related to setting timing, frequency, and other details. For the most part, current and future automation options are `Off` by default with a time of whenever they are added. However, there are a few related to program performance that begin in the `On` position. Either way, it is up to the user to decide if they want to schedule, run only demand, or not use at all.

![image](https://github.com/user-attachments/assets/62fb4fe2-07f1-426f-b21d-0a0bf31dfed1)

As an example, there is the **Automation** for `Reset Channels DVR Passes`.

![image](https://github.com/user-attachments/assets/1540269d-d616-4904-ac3d-f0c4b8378950)

As the description shows, this will pause and resume all active passes in Channels DVR (hence the `Channels DVR Interface` is required to be on to have this available). This specific sequence was created to resolve an issue where sometimes a lower priority pass is used for scheduling a future recording and—when the guide updates—the lower priority is maintained instead of shifting to the higher priority. When this runs, all scheduled recordings are reset to their expected settings.

Depending upon your choices in `Settings`, the options within those `Scheduler` tasks will change. For instance, in the ```Stream Links/Files: End-to-End Process```, several steps are taken. These can all be seen and initiated using the ```Run``` button.

![image](https://github.com/user-attachments/assets/81db9445-fb26-4041-8761-ea4fdc13b944)

These tasks are:

* Update the Streaming Services for any new or removed providers
* Check for new episodes of bookmarked shows
* Import from Channels DVR any Movies and Episodes that have been watched and deleted, marking them as "watched" in SLM
* Find and assign valid Stream Links to bookmarked Movies and Episodes
* In Channels DVR, initiate several steps to make new programs appear, have deleted ones be removed, and update specific files to use revised links

![image](https://github.com/user-attachments/assets/89958211-b692-4e94-82c0-b4a89282dfe7)

As noted, these can all be done manually, and your options will be different whether you are using the `Channels DVR Integration` or not.

![image](https://github.com/user-attachments/assets/02467eff-b7a0-4d30-a25f-4e294292e572)

![image](https://github.com/user-attachments/assets/b3d3576d-f1c8-47a6-857f-f609f0920a96)

In all cases, it is recommended to set a schedule to run automatically at some point during the day. Note that this particular process can take a significant amount of time, depending upon the number of Movies and Episodes that you have bookmarked. Also, the clock shown should match your system and locale settings. After an automation is complete, you can see pertinent notifications in the ```Home``` area (newest on top), such as if there are changes to Streaming Services or new episodes were added.

![image](https://github.com/user-attachments/assets/d3dea0dc-edf6-40eb-bd6c-0d573deafd1f)

If you are looking for additional detail as to what transpired, the ```Logs``` area contains more information.

![image](https://github.com/user-attachments/assets/a5467c2e-8a06-4c3b-b9cc-c51250aa7908)

Unlike the notifications and live process trackers, the log is in order of action.