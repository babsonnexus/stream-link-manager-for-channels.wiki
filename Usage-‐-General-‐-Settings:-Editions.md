---

### This feature is currently in development / [prerelease](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Prerelease).

Current status can be found [here](https://github.com/babsonnexus/stream-link-manager-for-channels/milestone/3).

---

Depending upon user needs, there are various "Editions" of **Streaming Library Manager** that will provide tight integration with downstream media clients that actually play/launch the content.

_[IMAGE COMING SOON]_

### Streaming Library Manager for Channels DVR

`Channels DVR Integration` is on by default. You have the option to turn it off if you are not a Channels DVR user or have a special use case where it makes sense not to have it on. It will hide everything related to Channels DVR (including mentions of it in text and logos). Further, any actions that try to connect to Channels DVR are disabled, such as running a refresh in the server and connecting metadata. You can also ignore any of the settings related to Channels DVR mentioned elsewhere.

Further, the `Prune' function in Channels DVR` option is on by default, which means that the program will initiate a delete in Channels DVR for any missing personal media, not just Stream Links. You may decide that you do not want this to run automatically.

### Streaming Library Manager for Media Players

_[COMING SOON]_

Aside from Channels DVR, there are other tools that accept Stream Links/Files as valid media files that can be played/launched from inside their clients. For instance, [Infuse](https://firecore.com/infuse) allows the same use, but has slightly different requirements for names. As such, users can turn on `Other Media Player Integration` in order to make this connection possible, as well as [modify certain file naming options](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-General-%E2%80%90-Settings:-Channels-Directory) to align to their Media Player's need. Do note that there is a priority order, so if `Channels DVR Integration` is on, it will take precedent over this option.

### Streaming Library Manager Solo Edition

If all integrations into other tools like Channels DVR are turned off, **Streaming Library Manager** will turn into **Solo Edition**. In this mode, no Stream Link/Files files will be created on system, but all other processes will run as regular.