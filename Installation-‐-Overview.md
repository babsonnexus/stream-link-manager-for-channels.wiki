![SpaceX_ASDS_in_position_prior_to_Falcon_9_Flight_17_carrying_CRS-6_(17127808431)_EDITED](https://github.com/user-attachments/assets/c45005cf-081f-4eba-bcb4-fcdccd7ca281)
<i>Image (edited) courtesy of SpaceX, CC0, via Wikimedia Commons.</i>

**Streaming Library Manager** can be installed on any type of major desktop or server operating system, including Windows, Linux, MacOS and more. Some have direct installers while others require the use of an intermediary tool. No matter the method of installation used, only one path should be followed.

Docker is the preferred route for those who have it, and the required path for most situations that do not have a direct installer. Although Docker is the most controlled and stable path, if you are not comfortable with Docker or are having issues, you can do a straight self-deployment in Windows or Linux, or use Python in any OS type.

### Overview and Prerequisites

Just follow one of these paths throughout the entire installation, doing the step-by-step actions exactly as described.

![SLM Installation Decision Tree v2](https://github.com/user-attachments/assets/0cd52be1-bbe3-45ea-98b3-ecf906d2565f)

* **[Docker](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Installation-%E2%80%90-Docker)**
   * For those unfamiliar with Docker, it is fairly easy to [install Docker Desktop as a stand-alone application](https://www.docker.com/products/docker-desktop).
   * If you are installing Docker in Windows, set up Windows Subsystem for Linux (WSL) first by following [these directions](https://community.getchannels.com/t/espn-fox-sports-with-custom-channels-via-eplustv/31144/591).
   * _Channels DVR_ users who have deployed [OliveTin for Channels](https://community.getchannels.com/t/37609) (including its core component [Project One-Click](https://community.getchannels.com/t/39669)) can use that, as well, to simplify the process.

* **[Windows](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Installation-%E2%80%90-Windows)**
   * If you are planning on using the video functionality either for [live streaming stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Managed-Stations) or [on-demand watching](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Special-Actions-%E2%80%90-SLM-Streams), please install **[Node.js](https://nodejs.org/)** first. It is recommended to use **[v24.13.0](https://nodejs.org/en/download/archive/v24.13.0)** to avoid compatibility issues.

* **[Linux](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Installation-%E2%80%90-Linux)**
   * If you are planning on using the video functionality either for [live streaming stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Managed-Stations) or [on-demand watching](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Special-Actions-%E2%80%90-SLM-Streams), please install **[Node.js](https://nodejs.org/)** first. It is recommended to use **[v24.13.0](https://nodejs.org/en/download/archive/v24.13.0)** to avoid compatibility issues.

* **[Python](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Installation-%E2%80%90-Python)**
   * If you are planning on using the video functionality either for [live streaming stations](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations-%E2%80%90-Managed-Stations) or [on-demand watching](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Special-Actions-%E2%80%90-SLM-Streams), please install **[Node.js](https://nodejs.org/)** first. It is recommended to use **[v24.13.0](https://nodejs.org/en/download/archive/v24.13.0)** to avoid compatibility issues.

As a general note, it does not matter "where" <b>Streaming Library Manager</b> is installed. The only requirements are:

* If you are using SLM with one of the integrated media player clients like Channels DVR or Infuse, the '[Stream Links/Files and Media Base Directory](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-General-%E2%80%90-Settings:-Channels-Directory)' must be visible to that engine.
* Specifically for Channels DVR, that directory must be the the parent of `Imports`.
* Also for Channels DVR, in order for all automated connections to work correctly, that program's Administrative webpage must be accessible from <b>Streaming Library Manager</b>'s location.

Otherwise, the program should function normally anywhere.

### Additional Assistance

The video below discusses much of what goes into installing and setting up **Streaming Library Manager**:

[![image](https://github.com/user-attachments/assets/89f8ef22-80bd-42a5-a827-24723f1c4515)](https://www.youtube.com/watch?v=APuUaAvNo-k)
* [00:00:00](https://www.youtube.com/watch?v=APuUaAvNo-k&t=0s) Introduction
* [00:02:14](https://www.youtube.com/watch?v=APuUaAvNo-k&t=134s) Docker Info
* [00:03:19](https://www.youtube.com/watch?v=APuUaAvNo-k&t=199s) Portainer Info
* [00:04:53](https://www.youtube.com/watch?v=APuUaAvNo-k&t=293s) Installation
* [00:10:16](https://www.youtube.com/watch?v=APuUaAvNo-k&t=616s) Installation Verification
* [00:12:36](https://www.youtube.com/watch?v=APuUaAvNo-k&t=756s) First Time Launch
* [00:15:02](https://www.youtube.com/watch?v=APuUaAvNo-k&t=902s) Settings - Channels URL
* [00:16:43](https://www.youtube.com/watch?v=APuUaAvNo-k&t=1003s) Settings - Channels Folder
* [00:18:35](https://www.youtube.com/watch?v=APuUaAvNo-k&t=1115s) Settings - Search Defaults and Streaming Services
* [00:20:50](https://www.youtube.com/watch?v=APuUaAvNo-k&t=1250s) Manage Streaming Services
* [00:27:07](https://www.youtube.com/watch?v=APuUaAvNo-k&t=1627s) Settings - Prune
* [00:28:34](https://www.youtube.com/watch?v=APuUaAvNo-k&t=1714s) Settings - More for Later
* [00:28:51](https://www.youtube.com/watch?v=APuUaAvNo-k&t=1731s) Streaming Services, Files, Notifications, and Logs
* [00:35:40](https://www.youtube.com/watch?v=APuUaAvNo-k&t=2140s) Add Program - Search
* [00:43:27](https://www.youtube.com/watch?v=APuUaAvNo-k&t=2607s) Add Program - Manual
* [00:48:22](https://www.youtube.com/watch?v=APuUaAvNo-k&t=2902s) Modify Programs
* [00:53:07](https://www.youtube.com/watch?v=APuUaAvNo-k&t=3187s) Run Process - Overview and Generate Stream Links
* [00:55:35](https://www.youtube.com/watch?v=APuUaAvNo-k&t=3335s) Stream Link Files
* [00:59:14](https://www.youtube.com/watch?v=APuUaAvNo-k&t=3554s) Run Process - Import Updates from Channels and Modify Episodes
* [01:02:11](https://www.youtube.com/watch?v=APuUaAvNo-k&t=3731s) Delete Episodes and Run Process - Get New Episodes
* [01:04:47](https://www.youtube.com/watch?v=APuUaAvNo-k&t=3887s) Update Media in Channels
* [01:06:08](https://www.youtube.com/watch?v=APuUaAvNo-k&t=3968s) Settings - Scheduler
* [01:08:56](https://www.youtube.com/watch?v=APuUaAvNo-k&t=4136s) Final Thoughts