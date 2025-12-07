If you are not using <i>OliveTin/Project One-Click</i>, it is recommended to install via Stack using [Portainer](https://www.portainer.io/) ([Docker Desktop](https://open.docker.com/extensions/marketplace?extensionId=portainer/portainer-docker-extension) | [Docker Standalone](https://docs.portainer.io/start/install-ce/server/docker)). Otherwise, you can use the single command line method as shown below.

# Stack (Docker Compose)
```
services:
  slm:
    image: ghcr.io/babsonnexus/stream-link-manager-for-channels:${TAG:-latest}
    container_name: slm
    ports:
      - "${SLM_PORT:-5000}:5000"
    volumes:
      - ${SLM_HOST_FOLDER:-slm_files}:/app/program_files
      - ${SLM_MEDIA_FOLDER}:/app/channels_folder
    environment:
      - TZ=${TIMEZONE:-UTC}
    restart: unless-stopped

volumes:
  slm_files:
```

Environment variables are included, some required, some optional.

![image](https://github.com/user-attachments/assets/60f994f8-6795-4fe0-a12d-89bca06396d8)

* <b>TAG</b> | OPTIONAL | Which version of the program you want. The default is "latest" if you do not add.

* <b>SLM_PORT</b> | OPTIONAL | The port you want to access the program from in the web browser. The default is "5000" if you do not add.

* <b>SLM_HOST_FOLDER</b> | OPTIONAL | The path on your local host machine where you would like the program files for **Streaming Library Manager** to reside. As discussed elsewhere in more detail, these are the files that the application uses to manage the entire solution. The software itself can be replaced at any time, but these files have all of your settings, bookmarks, etc.... As such, you may desire to have them available on your local machine that is hosting Docker in order to back them up. If you do not add this, it will be set to `slm_files` inside the `Volumes` area of Docker Desktop itself.

* <b>SLM_MEDIA_FOLDER</b> | REQUIRED | The path to the host location that your client media player (i.e., Channels DVR, Infuse) has access to for scanning media. If you are a Channels DVR user, this must be the program's main parent directory (see details in [**Settings: Stream Links/Files and Media Base Directory**](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Usage-%E2%80%90-General-%E2%80%90-Settings:-Channels-Directory)), i.e., ```/usr/lib/channels-dvr```. You could optionally put in any parent path, so long as the end-result path is accessible somewhere inside.  Similarly, if you are not a Channels DVR user, you can set this to any directory as a placeholder, so long as the first requirement is met.

   _NOTE: spaces are fine and you do not have to enclose the path in quotes. In Windows, your slashes should go the opposite of the normal way, i.e., `C:/Files/Media/Channels DVR`. In MacOS, be sure to include your ```/Volumes``` first, i.e., ```/Volumes/external-hdd/Channels DVR```. Be careful not to put extra characters as your system may then create that directory anyway. In other words, there will be no error as the directory exists, but it is not set to where you want it to be._

* <b>TIMEZONE</b> | OPTIONAL | The timezone you want to use. To know what to input, go [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), find your timezone, make sure it is a "Canonical" Type, and use the "TZ identifier". The default is "UTC" if you do not add. Please keep this in mind when using the scheduler function.

# Command Line
Follow the directions above for <b>SLM_PORT</b> in place of ```[YOUR_PORT_HERE]``` (except now it is REQUIRED), <b>SLM_MEDIA_FOLDER</b> in place of ```[PATH_TO_SLM_MEDIA_FOLDER]```, <b>SLM_HOST_FOLDER</b> in place of `[PATH_TO_HOST_SLM_FOLDER]` (except now it is required, too, but you can put in the default value of `slm_files`), and <b>TIMEZONE</b> in place of ```[TIMEZONE]```. Do not leave the ```[``` and ```]``` when putting in your values.

## Most Cases
```
docker run -d --restart=unless-stopped --name slm -p [YOUR_PORT_HERE]:5000 -v "[PATH_TO_HOST_SLM_FOLDER]":/app/program_files -v "[PATH_TO_SLM_MEDIA_FOLDER]":/app/channels_folder -e TZ="[TIMEZONE]" ghcr.io/babsonnexus/stream-link-manager-for-channels:latest
```

## Some Windows Cases
```
docker run -d --restart=unless-stopped --name slm -p [YOUR_PORT_HERE]:5000 -v "[PATH_TO_HOST_SLM_FOLDER]:/app/program_files" -v "[PATH_TO_SLM_MEDIA_FOLDER]:/app/channels_folder" -e TZ="[TIMEZONE]" ghcr.io/babsonnexus/stream-link-manager-for-channels:latest
```

## Some Linux Cases
```
docker run -d --restart=unless-stopped --name slm --network=host -e SLM_PORT=[YOUR_PORT_HERE] -v [PATH_TO_HOST_SLM_FOLDER]:/app/program_files -v "[PATH_TO_SLM_MEDIA_FOLDER]":/app/channels_folder -e TZ="[TIMEZONE]" ghcr.io/babsonnexus/stream-link-manager-for-channels:latest
```

## Examples
```
docker run -d --restart=unless-stopped --name slm -p 7900:5000 -v "C:/Temp/SLM Host Test":/app/program_files -v "C:/Files/Media/Channels DVR":/app/channels_folder -e TZ="America/New_York" ghcr.io/babsonnexus/stream-link-manager-for-channels:latest

or...

docker run -d --restart=unless-stopped --name slm -p 7900:5000 -v "C:/Temp/SLM Host Test:/app/program_files" -v "C:/Files/Media/Channels DVR:/app/channels_folder" -e TZ="America/New_York" ghcr.io/babsonnexus/stream-link-manager-for-channels:latest

or...

docker run -d --restart=unless-stopped --name slm --network=host -e SLM_PORT=7900 -v slm_files:/app/program_files -v "/somewhere/channels_dvr":/app/channels_folder -e TZ="America/New_York" ghcr.io/babsonnexus/stream-link-manager-for-channels:latest
```