---

### PAGE UNDER EDIT

---

Similar to manually checking **[New & Updated](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Search-New-&-Updated)**, there is a way to automatically get a running "feed" of recently added and modified programs on your providers.

<img width="1269" height="121" alt="image" src="https://github.com/user-attachments/assets/f0ef36ed-2c84-4942-91e9-fc63cb4b4f7f" />

Expanding `Show/Hide` will reveal two areas, as discussed below.

### Feed Rules

The first area under `Show/Hide` is called `Rules`:

<img width="1216" height="253" alt="image" src="https://github.com/user-attachments/assets/d4325727-3156-4a1b-bed0-d142319a118d" />

Here, you can set up what items you want your feed to check. The selections are very much the same as **New & Updated** with a few caveats.

1. Users can control whether the feed rule is active or not, disabling it any time.

2. A name/description can be added for ease of understanding what it is doing.

3. The date range is a drop-down selection ranging from just today and until today plus the prior six days.

   <img width="242" height="309" alt="image" src="https://github.com/user-attachments/assets/a69cd3a5-a766-496a-bb7a-1af6794abfc9" />

4. The `Minimum Video Length (Seconds)` can be overwritten from the default setting.

In the example shown in the screenshot above, there are three rules. They are:

* On all Movie & TV Show Providers, get today and the prior two days. This is because JustWatch sometimes adds programs post-dated, especially on certain providers. As such, this user wants to make sure they always get the late additions.

* For most YouTube subscribed Channels, get posted videos that are longer than the default `Minimum Video Length (Seconds)`. This prevents most of the YouTube "Shorts" from clogging up the feed.

* Some YouTube providers post videos that are short length, but aren't "Shorts". These ones have their own rule where the `Minimum Video Length (Seconds)` is overwritten with zero in order to make sure all their videos appear.

Thus the feed will consist of built-in functionality mixed with user controlled **[Provider Groups](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Settings:-Provider-Groups)**, differentiating between what is expected for Movies & TV Shows versus Videos.

### Feed Maps

The first area under `Show/Hide` is called `Maps`:

<img width="1225" height="452" alt="image" src="https://github.com/user-attachments/assets/f91d0082-b961-475c-8510-3d67127af631" />

These maps are meant to be used as automatic bookmarking/hiding option based upon the entered criteria, much as a user would normally do themselves through regular [basic selections](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Basic-Selections). As with the `Rules` above, there is `Active` switch and name/description to fill in. After that, though, it becomes and IF/THEN situation.

* **IF 'Source(s)' is/are**:
* **AND field is**:
* **THEN check IF field**:
* **THIS value**:

* **IF TRUE, THEN set 'Status' to**:
* **AND set 'Movie / TV Show Label(s)' to**:
* **AND do this 'Bookmark Action'**:

### Adding and Modifying

### Viewing Results and Automation