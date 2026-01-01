Using Python directly is not recommended, however it is available as an option. As this is highly technical, only limited support is provided. It is expected that you are fairly familiar with [Python](https://www.python.org/downloads/) and have [pip](https://pip.pypa.io/en/stable/installation/) installed.

1. Download the [slm_python.zip](https://www.dropbox.com/scl/fi/b5loo1yndyfasqgek1vv3/slm_python.zip?rlkey=g1wcyl22kewg05cu55nqssbt7&dl=1) file and place it in the final destination folder.
   
2. Navigate to that directory and extract the contents. Make sure you have not created another subdirectory. When complete, remove the ```slm_python.zip```. It should now look something like this:

   ![image](https://github.com/user-attachments/assets/8aa83dc3-c7cc-4b0f-b96c-b0046c85748d)

3. Open a command prompt and navigate to the folder that you created. Type in the following command:

   ```
   pip install -r requirements.txt
   ```

   Due to constantly fluctuating requirements, in order to use the video-based functionality, you may need to specifically upgrade `yt-dlp` to the "bleeding edge" version. Follow the directions to do so [here](https://github.com/yt-dlp/yt-dlp/wiki/Installation#pip-master). Specifically:

   ```
   pip install -U pip hatchling wheel
   pip install --force-reinstall "yt-dlp[default] @ https://github.com/yt-dlp/yt-dlp/archive/master.tar.gz"
   ```

4. OPTIONAL: It is possible to generate an executable from the Python file directly. The only caveat is that in order to make one that works for that system type (say MacOS) your actions have to be run on that type of system. That means if you want to create an executable for an unsupported system type, you can do so with the following command:

   ```
   pyinstaller --noconfirm --onedir --console --add-data "requirements.txt;." --add-data "static;static/" --add-data "templates;templates/" --collect-submodules "streamlink" --collect-submodules "youtube-search-python" "slm.py"
   ```

   Or...

   ```
   pyinstaller --noconfirm --onedir --console --add-data="requirements.txt:." --add-data="static:static/" --add-data="templates:templates/" --collect-submodules="streamlink" --collect-submodules="youtube-search-python" "slm.py"
   ```

   You will end up with some additional folders and files:
   
   ![image](https://github.com/user-attachments/assets/52f2ada4-a816-4bc8-9820-e0c7451caa80)

   * You are free to remove ```build``` and ```slm.spec```.
   * ```dist``` contains the entire executable program. You can leave it in its current location, rename it, and/or move it somewhere else.
   * With that, you no longer need the original content that was unzipped and you can delete it if you want.

5. OPTIONAL: You can change the port for <b>Streaming Library Manager</b> by creating a permanent Environment Variable called ```SLM_PORT``` (case sensitive) and giving it a value of the port you want to use. If you don't, the program will run on port 5000. You may also need to open the port up to bypass firewalls or other such settings.