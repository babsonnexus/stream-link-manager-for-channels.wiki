---

### PAGE UNDER EDIT

---

Similar to manually checking **[New & Updated](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Search-New-&-Updated)**, there is a way to automatically get a running "feed" of recently added and modified programs on your providers.

![](https://github.com/user-attachments/assets/f0ef36ed-2c84-4942-91e9-fc63cb4b4f7f)

Expanding `Show/Hide` will reveal two areas, as discussed below.

### Feed Rules

The first area under `Show/Hide` is called `Rules`:

![](https://github.com/user-attachments/assets/d4325727-3156-4a1b-bed0-d142319a118d)

Here, you can set up what items you want your feed to check. The selections are very much the same as **New & Updated** with a few caveats.

1. Users can control whether the feed rule is active or not, disabling it any time.

2. A name/description can be added for ease of understanding what it is doing.

3. The date range is a drop-down selection ranging from just today and until today plus the prior six days.

   ![](https://github.com/user-attachments/assets/a69cd3a5-a766-496a-bb7a-1af6794abfc9)

4. The `Minimum Video Length (Seconds)` can be overwritten from the default setting.

In the example shown in the screenshot above, there are three rules. They are:

* On all Movie & TV Show Providers, get today and the prior two days. This is because JustWatch sometimes adds programs post-dated, especially on certain providers. As such, this user wants to make sure they always get the late additions.

* For most YouTube subscribed Channels, get posted videos that are longer than the default `Minimum Video Length (Seconds)`. This prevents most of the YouTube "Shorts" from clogging up the feed.

* Some YouTube providers post videos that are short length, but aren't "Shorts". These ones have their own rule where the `Minimum Video Length (Seconds)` is overwritten with zero in order to make sure all their videos appear.

Thus the feed will consist of built-in functionality mixed with user controlled **[Provider Groups](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Settings:-Provider-Groups)**, differentiating between what is expected for Movies & TV Shows versus Videos.

### Feed Maps

The second area under `Show/Hide` is called `Maps`:

![](https://github.com/user-attachments/assets/f91d0082-b961-475c-8510-3d67127af631)

These maps are meant to be used as automatic bookmarking/hiding option based upon the entered criteria, much as a user would normally do themselves through regular [basic selections](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Basic-Selections). As with the `Rules` above, there is `Active` switch and name/description to fill in. After that, though, it becomes and IF/THEN situation.

* **IF 'Source(s)' is/are**: This is very similar to "Provider" except that it excludes individual streaming services and user-defined groups. However, it is possible to select a specific Video Channel.

   ![](https://github.com/user-attachments/assets/bce87fe6-2dc6-40f7-96a3-0111b442d469)

* **AND field is**: This is a selection of the fields you would see in normal search results. The various types (Movies & TV Shows versus Videos) have different uses for these fields and thus change what you might be looking for. For instance `Core Info` contains the numeric `Release Year` of a Movie or TV Show, while a Video has the Video Channel name. This is very important in `THIS value` below for making logical inputs.

   ![](https://github.com/user-attachments/assets/1d7bc242-238f-4e64-b9d8-46a214d1d9ec)

* **THEN check IF field**: These are comparative checks. Here, you are going to check the value of the field in the prior items against the entered value in the next item. Again, these must be logical. If you select "Greater than...", then the field value and test value must be numbers. Comparison options also allow for simple and complex text searches through "Contains..." statements, as well as [REGEX pattern](https://www.regular-expressions.info/quickstart.html).

   ![](https://github.com/user-attachments/assets/9dc1dec7-1bc3-4f83-8beb-1ab22bfd78e7)

* **THIS value**: The value to compare against.

As an example, let's say we set this to look at a specific Video Channel and test if the "Other Info" [which is "Video Duration (Seconds)" for a video] is greater than or equal to 7200. Since 7200 seconds is two hours, this indicates for this particular video channel that it was a live stream. As such, the map will then need an action to take. Those actions consists of:

* **IF TRUE, THEN set 'Status' to**: This is the watched/unwatched status for that specific video. It can be set to either, although hiding a video will make it "watched" no matter what.

* **AND set 'Movie / TV Show Label(s)' to**: If it is a Movie or TV Show, labels can be assigned automatically. If this is set on for a Video that matches the criteria, it will be ignored.

   ![](https://github.com/user-attachments/assets/6ada4d51-7e46-419e-b0b3-d11ba6fbd56e)

* **AND do this 'Bookmark Action'**: Here is the crux of the actions. If it is a Movie or TV Show, the items can be bookmarked, have metadata imported, and/or have Stream Link(s) generated. Similarly, a Video can be added to an existing Video Group and also potentially have its Stream File generated. It should be noted that new Video Groups cannot be created through this method. Still, with any source, the option to "Hide" remains available, which can be a powerful way to not need to bother with many programs.

   ![](https://github.com/user-attachments/assets/b1c80818-98ec-4669-9c7a-930752a7b79f)

Continuing the example from above, that is exactly what was entered. The user did not want the long live streams as opposed to the regular videos, so the "Hide" selection was made.

### Adding and Modifying

![](https://github.com/user-attachments/assets/583de5d2-dabb-41fb-9850-f6ac236c53c6)

![](https://github.com/user-attachments/assets/6a499c6d-7244-4210-bec6-67162aec8d5d)

![](https://github.com/user-attachments/assets/dfbc4b06-afa9-4c1b-b990-0f5905cb135f)


### Viewing Results and Automation

![](https://github.com/user-attachments/assets/afb9ee2c-3f99-40fc-8a79-6bcd82e52024)

![](https://github.com/user-attachments/assets/acdd15e2-2d3e-4f6f-87dc-0971dba2e7a2)

![](https://github.com/user-attachments/assets/7c83de8c-8208-4c18-aeb3-5ee988ebe330)

![](https://github.com/user-attachments/assets/b20b006f-3613-4084-95f9-859ca3a75210)
