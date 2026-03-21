### [GEN] Why is there no MacOS / my random operating system (OS) installation path?
MacOS and all other operating systems are fully supported using the four Docker paths and the Python path. There are even specific directions in the Python path for creating your own application on that OS. However, without physical copies of machines with those operating systems running, I cannot create a stand-alone application for that particular environment. Installing Docker Desktop is free and fairly easy. After that, it is basically a copy & paste job from the details in this repo.

### [GEN] I am having an issue with the Linux installer.
Unlike Windows, Linux comes in many, many flavors. While I have attempted to capture most major situations, there isn't a good way to deal with all of them. There are just too many variables and I cannot provide support for all possible configurations. It is highly recommended to install Docker Desktop to create the necessary standardization. Otherwise, follow the Python path for a self-deployment.

### [GEN] Windows says that this program is a virus (Trojan:Win32/Wacatac.B!ml). Are you trying to hijack my system? 
_Windows Defender_ is a bit overzealous with Python code that has been converted to an executable. Despite what a Google search may return, this is actually a generic response for an executable that Windows does not recognize. You should just set `slm.exe` to be allowed as an exception and it will not bother you again.

* Open `Virus & threat protection`
* Under `Virus & threat protection settings`, click `Manage settings`
* Scroll down to `Exclusions` and click `Add or remove exclusions`
* Click `+ Add an exclusion`, choose file, and then navigate to the **Streaming Library Manager** directory and select the `slm.exe` file.

### [GEN] After an install/upgrade, the program won't start. Looking at the logs, it appears to be in an infinite loop trying to connect to `justwatch.com`.

This is a safety check in all versions of **Streaming Library Manager** to make sure it doesn't delete everything in case there is an issue. If you see this behavior it means that either you are having an internet issue, JustWatch is down, or JustWatch is refusing your connection. Some potential resolutions include:

* Trying again later.
* Making sure there are no filtering mechanisms like a VPN or router-level blocker involved in the connection to JustWatch. JustWatch may see connections from things like a VPN as an attack and block them.
* Rebooting your router.
* Releasing your internet service provider's assigned IP address and then rebooting your router to get a new one (as the old one may be refused by JustWatch).

### [SLM] My Streaming Service is missing.
First, make sure you have selected the correct country code and saved. If that is already done, please make a request for the missing service by filling out [this form](https://forms.gle/APyd1t8qs3nhpKRy9). Note that JustWatch is responsible for the availability of Streaming Services and SLM is just a downstream consumer.

### [SLM] What is the difference between Streaming Services with similar names (i.e., Apple TV vs. Apple TV Plus or Amazon Video vs. Amazon Prime Video)? Should I select both, or is it redundant?
JustWatch is responsible for the list of Streaming Services and their definitions, as such there is no specific guidance from the perspective of this program. However, it is most likely a question of content. For instance, "Apple TV" is Apple's generic name for all streaming content available for purchase and/or rent, just as "Amazon Video" is for Amazon. Each have exclusive content available for paying subscribers, hence "Apple TV Plus" and "Amazon Prime Video". Notably, in these highlighted examples, if you make your settings to have either the basic tier or the subscription tier as the top priority, the Stream Links that are generated will be exactly the same, therefore they will launch the same apps on your device. Due to this, if you have access to the subscription tier, then it may be redundant to have both. Nevertheless, that might not be the case for these or other services with multiple tiers and/or separate apps.

For example, say your Streaming Services were this:

![97d2644b32522dcc850f5a4608838a95bff3796b](https://github.com/user-attachments/assets/4e743963-26f3-4fa5-8c4b-40475a908ffb)

Then, if you add ```About Schmidt```, it will end up with an Amazon link:

![c9eab1a1394f3bcb7d056f3a129b7f3cb343d380](https://github.com/user-attachments/assets/8de2516d-7040-41fd-8324-0b4bfc5ed701)

But if you do this:

![f4d40157aa01c5935903302f7cca492a5e7b4787](https://github.com/user-attachments/assets/29274dff-240d-4598-9e94-7377fd3909e0)

You will end up with Apple links:

![71a9003b70371941fb3bc4c070db70427f05535c](https://github.com/user-attachments/assets/8bb83003-fdf9-4227-b132-39ddb0a514ff)

Yet, if you do this:

![fe08bbfb780da6d40c79e36ecd2bf6321e068cf8](https://github.com/user-attachments/assets/4f956c86-5d97-480e-81f0-675eae5b667f)

You end up with no Stream Link:

![d18818ed755378cf3d0d6d44b06e7179e4ab15c3](https://github.com/user-attachments/assets/48f7318f-7157-41b7-894c-32f98441e2b3)

It is all a function of what services you have selected and the data on JustWatch. As such, it is up to you to manage your services and find the best combination that works for your particular use case.

### [SLM] My Streaming Service suddenly disappeared and ruined my Stream Links!
While new Streaming Services are brought online and shut down on a regular basis, they also sometimes just change names. Any name change will result in the "old name" being removed and the "new name" being added. If this happens to you, all you need to do is return to the ```Settings``` area, add the "new name", and prioritize it. The next time you generate your Stream Links, any missing Movies and Shows that were removed will be recreated. Remember, there is a difference between "bookmarking" a Movie or Show and having Stream Links for it.

### [SLM] The data or links for my program are wrong
JustWatch is the provider for all of the information. If there are any issues, please let them know by filling out [this form](https://support.justwatch.com/hc/en-us/requests/new) or emailing them at feedback@justwatch.com. It is unlikely that they will make an update in a timely manner as they are also dependent upon upstream data, so please take advantage of the manual and override capabilities built into the program, or using mapping if possible.

### [SLM] Why can't I find the Movie or Show I'm searching for?
SLM is completely dependent upon Movie and Show data from the JustWatch website, which in turn is a consumer of other upstream data. There may be a gap in any of those steps along the way, especially for non-domestic content and independent studios. Sometimes, though, you may even be able to see the content on JustWatch but are unable to find it in this program. There appears to be a small gap of time (usually one or two days) for some content to be completely discoverable by the tools that this program uses.

### [SLM] I'm able to bookmark a Movie or Show and I know it's on a streaming service I've selected, but a Stream Link still won't generate
Go to the JustWatch website and search for it on there. A Movie or Show might be available, but still be missing links to the appropriate streaming service. If it is brand new, it might also take a day or two until they update their data, which is what SLM uses. Should the links be missing on JustWatch, submit a request by filling out [this form](https://support.justwatch.com/hc/en-us/requests/new) or sending an e-mail to feedback@justwatch.com. If you can confirm JustWatch has a working link on there and it still won't show up in this program, please submit an issue request with as much detail as possible. There may be an edge case for how that particular Movie or Show is stored on JustWatch that this software has not accounted for.

### [SLM] I generated my Stream Links when I bookmarked my Movie/Show, but it didn't show up in my Media Player (i.e., Channels DVR, Infuse, etc...)
Generating the Stream Link(s) is not enough; you need to update personal media from within those tools so that it appears inside that interface. There are several ways to deal with this, depending upon your engine and Edition. For instance, if you are a Channels DVR user, within this software, under `Automation` in MTM, is a button that will do all the necessary steps:

![image](https://github.com/user-attachments/assets/7163353d-9e95-42b9-9bf3-2c942f2aa490)

However, it is worth noting that there is a setting in Channels DVR for how often it scans for personal media:

![image](https://github.com/user-attachments/assets/f68c4f56-c124-4f6b-bf5c-99dce7c38d1f)

As such, you could just wait for that to run if you have it set for a particular interval. This is also true for other programs such as Infuse.

### [SLM] A Stream Link generated and the Movie or TV Show episode is available in my media player client, but when I click to launch it, I get an error or nothing happens. It works in the web, though. | The Stream Link works on one platform like iPad OS but does not work in another like tvOS.
There are two main potential situations. The most likely one is that the Streaming Service's app itself is written incorrectly and cannot accept "deep links". Without this, options are limited. First, you can request the app developers to update their program, but it is highly unlikely they will do so in a timely manner. In a similar vein, they may have programmed it to accept "deep links", but only in a certain way. If there is a systematic method to do a replacement in the generated link, then it could be added to SLM in the **[Stream Link Mappings](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Settings:-Stream-Link-Mappings)** setting.

For example, JustWatch provides a link for Amazon content like `watch.amazon.com/detail?gti=` and, by default, this program replaces it with `www.amazon.com/gp/video/detail/`. Or in another situation, when WBD renamed "Max" back to "HBO Max", they changed everything correctly in Android/Google TV, but forgot to do so with Apple TV. In this situation, a **Stream Link Mapping** of "hbomax" to "max" fixed the issue. If you have a similar situation, please add a new mapping. Among these mappings, you could even launch the application directly, such as using the `intent://` command on Android/Google TV (depending upon Android version and the client media player app). Should this be your situation, please let the community know about your mapping and, if it is useful for many people, it will be added to the default list that comes with a new installation.

There is also the possibility that the link cleaning and replacement process that this program is doing is overzealous. Please also put in a request for those situations and examples of working Stream Links.

### [SLM] Why do some things play the correct movie/episode automatically and why do others go to a generic landing page for that movie/show?
There are two components that relate to this. First is the quality of the links provided by JustWatch. For instance, with Disney+, JustWatch only has links to generic landing pages and does not have individual episode information like it has for Hulu. There is nothing that can be done aside from requesting that JustWatch updates their data.

The second situation is that even though JustWatch provides links to more generic areas, there may be systematic ways to correct them. As an example, JustWatch provides a link to a movie on Netflix that looks like this: ```http://www.netflix.com/title/81078554```. However, if you replace ```title``` with ```watch```, it will play automatically. This being a “systematic way” to do a replace, it was included in the ```Stream Link Mappings``` settings as highlighted above. If you have more examples that could be accomplished this way, please let the community know. If they are deemed beneficial for other users, they will be added to the default list that comes with a new installation.

### [PLM] Is Playlist Manager a complete replacement for all my linear sources?
There is no "right way" to approach this; PLM is a tool to use as you please, with thousands of possibilities on what you might want to do. While one user might desire to have PLM playlists be the only sources in something like Channels DVR, others will not choose to go down that path. For instance, there is no great replacement for how Channels DVR handles TVE (unless you have Frndly or use ADBTuner or CC4C for every station), so a user who wants those stations would have to keep that as a source no matter what, just at a lower priority so it is not used by default. Or they will have to set up a separate instance of Channels DVR just to serve as the source for those stations.

In the end, it's totally up to the end user how far they want to take this. Give it a try, play around, and see what happens. There's no danger in just starting PLM up!

### [PLM] I do want all my stations to come from Playlist Manager. How do I get rid of everything else?
There are too many potential sources to answer that question. Most available m3u playlists can be imported directly, so that is one-for-one. For something like the HDHR, you could do this:

```
http://hdhomerun.local/lineup.m3u

or...

http://[IP_ADDRESS_OF_HDHR]/lineup.m3u
```

However, if you do that, you must set your `Gracenote ID` at the Parent level correctly. Similarly, you could use tools like [ADBTuner](https://community.getchannels.com/t/36822) or [Chrome Capture for Channels](https://community.getchannels.com/t/36667/130) for getting more "traditional" cable/TVE stations into Channels. PLM will accept playlists for both of those and plenty of other tools discussed elsewhere.

### [PLM] None of my m3u/XML links work and I see errors like `WARNING: m3u URL not found for '[MY_M3U_OR_XML]'. Skipping...`
First, make sure your link is `http` instead of `https` as that latter may not be able to be read. Next, there may be an issue with how the program is trying to talk to certain location, especially if that location is in-network and/or you are using Docker; most especially if you are going container-to-container. In either case, the potential solutions are, instead of `http://localhost:[PORT]`, try:

* `http://[COMPUTER_NAME].local:[PORT]`
* `http://[IP_ADDRESS]:[PORT]`
* `http://host.docker.internal:[PORT]`

Also, you can test these in the `Channels URL` section of `Settings`, making sure you get a positive response. Just be sure not to save!

### [PLM] I set custom logos and they show up in the web, but they don't appear in the my client app like Channels DVR
If you see a situation like this...

![Missing Station Logos](https://github.com/user-attachments/assets/b632a80d-2c33-4707-b19e-e71f2e078694)

... the most likely culprit is the file type for the images. For instance, the Channels DVR app require images to be either `.png` or `.jpg`, unlike the web which can accept about anything.

### [SLM/PLM] I'm trying to watch videos and/or live streams, but they don't work and the logs indicate I need to log in or some other similar errors

It's a constant struggle to stay ahead of the video providers like YouTube. There is a three-tier (plus sub-tier) backup system for limiting the possibility of a video/live stream being completely unwatchable, but even that has the chance to fail. Usually, should this happen or Tier 3 has been activated, it will trigger automatic work and an update is coming. However, if you are experiencing an issue that is not shared by others, there are a couple of potential solutions. First, check on the video provider's website (especially YouTube) that you are are not being blocked. Too much activity at once can result in a temporary or permanent ban of your IP address, and you'll need to get a new one. If that is fine, you might have to force an update of the yt-dlp sub-program. If you are using Docker, just re-pulling the Image should be enough to get to this to work. If you are using the self-deployed method, Linux, or some other package manager, you might have to do this manually using direction in the Linux Installation area. If you are using Windows, you will probably have to wait for an update to come out.

### [MTM] I set the scheduler for a certain time and it is running hours earlier/later. | The time showing in the logs is wrong.
Follow the directions related to "TIMEZONE" in the installation steps.

### [MTM] I never see anything in the "Live Process Log (While Running)" block
This block is just an indicator to let you know nothing is stuck and that things are still running in the background. For actions that last less than a couple of seconds, not enough time will pass to begin to fill it in. For anything longer, you will see information fill up to the top, but it will all clear out when the process finishes running. However, there are some issues with certain browsers like Safari where it seems incapable of displaying what is happening. Rest assured that although the background process is running as expected, you can always verify in the logs if desired.

### Additional questions or issues
For general **Streaming Library Manager** support, please visit the **[Channels Community Message Board](https://community.getchannels.com/t/42369)** or open a question under **[Issues](https://github.com/babsonnexus/stream-link-manager-for-channels/issues)** above. Otherwise, for specific extension questions, see:

* **[SLM](https://community.getchannels.com/t/39684)**
* **[PLM](https://community.getchannels.com/t/41719)**
* **[MTM](https://community.getchannels.com/t/42368)**

![SpaceX_ASDS_moving_into_position_for_CRS-7_launch_(18610429514)_EDITED](https://github.com/user-attachments/assets/ab32ab8c-3acd-4c72-b047-8c2bad7ef7d9)
<i>Image (edited) courtesy of SpaceX, CC0, via Wikimedia Commons.</i>