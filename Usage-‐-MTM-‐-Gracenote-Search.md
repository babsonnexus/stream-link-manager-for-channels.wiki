**Gracenote Search** is a tool used to find the correct `Gracenote ID` for a station, something very useful for getting guide data when using extensions like PLM. While there are other solutions available for this in various locations like **OliveTin for Channels**, the MTM approach is to have the visual interaction be at the forefront. Please note that an active subscription to Channels DVR is required to use this tool.

There are two approaches to searching for Gracenote IDs, notably the base function that uses the capabilities that come with Channels DVR, and another that builds and stores a local map. Each have their strengths and tradeoffs to consider. Also, if you are non-Docker user, please make sure you have the **Playwright Chromium Browser** installed by [following the directions in the prerequisites](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Installation-%E2%80%90-Overview#windows--linux--python).

![image](https://github.com/user-attachments/assets/435797ad-617d-480e-89e0-f277fcf7fcdc)

### Channels DVR API Search

With the Channels DVR method, search is live, but limited to the `Call Sign`. In order to find one, users should first expand the top panel to reveal a frame linked to a website that uses the Gracenote guide data. After selecting a guide location and type, the list of stations is made available. Most importantly is the short code below each station. For instance, the code for "NFL Network" is "NFLHD".

![image](https://github.com/user-attachments/assets/e6a49db1-722f-4d8a-b670-54829f6327bf)

Copying this code into the search field makes it easy to find the expected result instead of guessing what it might be.

![image](https://github.com/user-attachments/assets/fb11f1dc-1f08-4c57-a4b9-b73890bb8e9a)

However, you can still put whatever you want in search, including things that are close to or part of a call sign.

![image](https://github.com/user-attachments/assets/2865a8eb-b975-4825-9bab-f0b614e81a09)

### Build and Search Local Map

You can also get a point-in-time snapshot of available Gracenote stations by running an [automated process](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-MTM-%E2%80%90-Automation).

![image](https://github.com/user-attachments/assets/61f5f587-93c5-45d9-b37d-4436a8843346)

Here, you can see the option to enter in one or many zip/postal codes, although only U.S. and Canadian ones are considered valid and all others or incorrect input ones are ignored. It should be noted that spaces should not be used, especially for the Canadian ones. With this, when the process runs, it takes these localities as providers and combines them with every found national provider in the U.S. and Canada. Going one-by-one, it searches for unique Gracenote IDs and other information about them, including locally cache'ing their logos. This process can take a significant amount of time and is resource intensive, so it is recommended to only run this on an ad-hoc basis or, at most, once per day. Also be aware that many, if not most local affiliates are available from the national provider lists, but you will not get their OTA station number without the zip/postal code reference first.

_**WARNING:** Docker users who are consuming [videos](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-SLM-%E2%80%90-Bookmarked-Programs-%E2%80%90-Special-Actions-%E2%80%90-SLM-Streams) and [video streams](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-PLM-%E2%80%90-Streaming-Stations) via SLM/PLM processing should avoid doing so during the function that builds Gracenote maps as there may be errors._

After it runs, on the `Gracenote Search` page, you will see a button for displaying the results, with a number telling you how many Gracenote IDs are available.

![image](https://github.com/user-attachments/assets/192be4fb-2a41-4bb1-b2e5-8e6f437b18a8)

Clicking this button will load the entire map into memory and make it searchable via filters on the table.

![image](https://github.com/user-attachments/assets/937cedce-0cfb-45fd-b22f-cda18132a63e)

Of particular note are the `Example Program` and `Example Program ID` columns. The process that builds the maps also checks to see what program is available at the time, making it possible to better identify stations. More importantly, you can see the ones that are no longer being served active guide data. In other words, even though the `Gracenote ID` exists, it should not be used because there is nothing valuable there. In these cases, XML Guide Data should continue to be loaded.

![image](https://github.com/user-attachments/assets/847dd174-a82f-4a86-9229-001cb918bc4e)

The available fields in this method can also help determine if the source is valid for your country.

![image](https://github.com/user-attachments/assets/fdf36d2a-7f77-4ad2-9055-f867bb5be48e)

The same results are stored in a local database table that can be exported through the **[Files](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-Controls-%E2%80%90-Files)** area to a spreadsheet tool to do more detailed analysis.

![image](https://github.com/user-attachments/assets/22eef4a3-07a4-42ba-93b2-6810123ea47e)

### Final Selection

Although some of the columns are different between the methods, they both share the same core information that is needed. Once you identify the correct station, you can copy the `Gracenote ID` from the first column and use it elsewhere.