Similar to manually checking **[New & Updated](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Search-New-&-Updated)**, there is a way to automatically get a running "feed" of recently added and modified programs on your providers using **Feed & Auto-Mapping**.

![](https://github.com/user-attachments/assets/f0ef36ed-2c84-4942-91e9-fc63cb4b4f7f)

In order to use this functionality, the user must enable it under `Settings & Options`.

![](https://github.com/user-attachments/assets/2b1ba0cb-267f-47b4-9431-f0f230180060)

Once done, the menu shown above will appear. Expanding `Show/Hide` will reveal two areas, as discussed below.

### Feed Rules

The first area under `Show/Hide` is called `Rules`:

![](https://github.com/user-attachments/assets/d4325727-3156-4a1b-bed0-d142319a118d)

Here, you can set up what items you want your feed to check. The selections are very much the same as **New & Updated** with a few caveats.

1. Users can control whether the feed rule is active or not, disabling it any time.

2. A name/description can be added for ease of understanding what it is doing.

3. The date range is a drop-down selection going from just today and until today plus the prior six days.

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

These maps are meant to be used as automatic bookmarking/hiding options based upon the entered criteria, much as a user would normally do themselves through regular [basic selections](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Basic-Selections). As with the `Rules` above, there is an `Active` switch and name/description box to fill in. After that, though, it becomes an IF/THEN situation.

_NOTE: Feed Maps are completely optional and do not need to be created if not desired_

* **IF 'Source(s)' is/are**: This is very similar to "Provider" except that it excludes individual streaming services and user-defined groups. However, it is possible to select a specific Video Channel.

   ![](https://github.com/user-attachments/assets/bce87fe6-2dc6-40f7-96a3-0111b442d469)

* **AND field is**: This is a selection of the fields you would see in normal search results. The various types (Movies & TV Shows versus Videos) have different uses for these fields and thus change what you might be looking for. For instance `Core Info` contains the numeric `Release Year` of a Movie or TV Show, while a Video has the Video Channel name. This is very important in `THIS value` below for making logical inputs.

   ![](https://github.com/user-attachments/assets/1d7bc242-238f-4e64-b9d8-46a214d1d9ec)

* **THEN check IF field**: These are comparative validations. Here, you are going to compare the value of the field in the prior items against the entered value in the next item. Again, these must be logical. If you select "Greater than...", then the field value and test value must be numbers. Should you enter something illogical, it will either be rejected or ignored, depending upon the situation. Also of note, comparison options also allow for simple and complex text searches through "Contains..." statements, as well as [REGEX patterns](https://www.regular-expressions.info/quickstart.html).

   ![](https://github.com/user-attachments/assets/9dc1dec7-1bc3-4f83-8beb-1ab22bfd78e7)

* **THIS value**: The value to compare against.

As an example, let's say we set this to look at a specific Video Channel and test if the "Other Info" [which is "Video Duration (Seconds)" for a video] is greater than or equal to 7200. Since 7200 seconds is two hours, this indicates for this particular video channel that it was a live stream. As such, the map will then need an action to take. Those actions consists of:

* **IF TRUE, THEN set 'Status' to**: This is the watched/unwatched status for that specific matching item. It can be set to either, although hiding a video will make it "watched" no matter what.

* **AND set 'Movie / TV Show Label(s)' to**: If it is a Movie or TV Show, labels can be assigned automatically. If this is set on for a Video that matches the criteria, it will be ignored.

   ![](https://github.com/user-attachments/assets/6ada4d51-7e46-419e-b0b3-d11ba6fbd56e)

* **AND do this 'Bookmark Action'**: Here is the crux of the actions. If it is a Movie or TV Show, the items can be bookmarked, have metadata imported, and/or have Stream Link(s) generated. Similarly, a Video can be added to an existing Video Group and also potentially have its Stream File generated. It should be noted that new Video Groups cannot be created through this method. Still, with any source, the option to "Hide" remains available, which can be a powerful way to not need to bother with many programs.

   ![](https://github.com/user-attachments/assets/b1c80818-98ec-4669-9c7a-930752a7b79f)

   Again, should an illogical combination be put in, it will be ignored. For instance, a Movie cannot be added to a Video Group.

Continuing the example from above: The user did not want the long live streams as opposed to the regular videos, so the "Hide" selection was made. Therefore, every time the feed is updated and the rule runs, videos longer than two hours from that Video Channel will be automatically hidden without any further action from the user.

### Adding and Modifying

For both Feed Rules and Maps there are blank rows where the user can enter their criteria. In order to have the Rule/Map added to the list, they must choose "Add" under `Select Action`. Failure to do so will just lose what they entered.

![](https://github.com/user-attachments/assets/583de5d2-dabb-41fb-9850-f6ac236c53c6)

This is also similar for existing Rules and Maps. There are choices under `Select Action` for things like "Save" and "Delete". In order to make sure changes are captured, one of the available actions must be selected.

![](https://github.com/user-attachments/assets/6a499c6d-7244-4210-bec6-67162aec8d5d)

Whether doing an addition, a modification, a removal, or a combination thereof, afterwards the `Execute Actions` button should be pushed to do what the user has input to happen.

![](https://github.com/user-attachments/assets/dfbc4b06-afa9-4c1b-b990-0f5905cb135f)

Again, without selecting an action, nothing will happen on that line.

### Viewing Results and Automation

In order to see the results of Feed Rules and run Feed Maps, there are several options. The first is to just click the button `Refresh Feed`.

![](https://github.com/user-attachments/assets/afb9ee2c-3f99-40fc-8a79-6bcd82e52024)

Doing so will kick off the process and then display the results of the feed. However, you can also have this happen on a schedule in the background using **[MTM Automation](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-MTM-%E2%80%90-Automation)**.

![](https://github.com/user-attachments/assets/acdd15e2-2d3e-4f6f-87dc-0971dba2e7a2)

In this example, the feed is updated on an hourly basis at four past the hour. However, if another SLM process (such as `End-to-End` or `New & Recent Releases`) is underway, then it will not run and there will be a note in the logs. Otherwise, although it is not required, you can check the logs to see the actions of the process. Doing so will reveal something like this (if using Maps):

```
2025-12-09 16:05:01.520683:  INFO: Bookmarked 'Using Forbidden Movesets On Pokemon Showdown (Channel: temp6t) | VIDEO' using Feed Map 'Hide - temp6y Live Streams'.
2025-12-09 16:05:02.013492:  INFO: After selections/imports, 0 item(s) bookmarked, 1 item(s) hidden, and 0 item(s) skipped due to already being previously bookmarked.
```

So long as it is able to, the process will continue to add items to the feed. As such, instead of manually kicking it off and waiting for the results, you can just click `View Feed`.

![](https://github.com/user-attachments/assets/7c83de8c-8208-4c18-aeb3-5ee988ebe330)

This will result in whatever has been catalogued in the feed being made available in the same menu as with any of the other search methods.

![](https://github.com/user-attachments/assets/3d4bc109-53f0-4ac4-9bbe-5bf7f664ff0a)

As an added benefit, it does not matter how long you go between reviewing the feed; the items will remain on there indefinitely until you either bookmark or hide them. This includes doing these actions through any other search method.