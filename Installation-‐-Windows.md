There are two approaches to installation in Windows, either **Guided / Automatic** or **Direct / Manual**. Either way, during the installation process, you may get a warning from _Windows Defender_. If you do, there is nothing to worry about, but please [review the FAQ on this topic](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Troubleshooting-&-FAQ#gen-windows-says-that-this-program-is-a-virus-trojanwin32wacatacbml-are-you-trying-to-hijack-my-system).

### Guided / Automatic

**Streaming Library Manager** can be easily installed and managed via **[CDVR WinUtil](https://github.com/bnhf/cdvr-winutil)**.

1. Open a PowerShell terminal and enter:

   ```
   irm https://raw.githubusercontent.com/bnhf/cdvr-winutil/main/winutil.ps1 | iex
   ```

2. Eventually, you will end up in a window like this:

   ![](https://github.com/user-attachments/assets/1d94e625-fe5b-45c3-9655-b720a83eaeab)

   Select the `Streaming Library Manger` tile and either choose the `Install/Upgrade Applications` button in the left hand menu or right click on the tile and hit the down arrow button that does the same.

3. Respond to the optional variables, most notably the port to run SLM on.

   ![](https://github.com/user-attachments/assets/d64f69e2-1c80-420c-9463-47e2a57d892a)

   See details below in the **Direct / Manual** section #5 on what happens with this port selection.

4. Once it completes, in Windows Explorer, navigate to:

   ```
   C:\Users\[Your Username]\AppData\Local\StreamingLibraryManager
   ```

   If this exists, then the installation was most likely successful, but see full verification checks below.

### Direct / Manual

Conversely, users can do the installation and management processes themselves.

1. Download the [slm.bat](https://github.com/babsonnexus/stream-link-manager-for-channels/blob/main/executables/slm.bat) file and place it in the final destination folder.

   ![image](https://github.com/user-attachments/assets/49a843e6-3819-4a3a-9513-a8c6768d269f)

2. Open a terminal, navigate to that directory, and enter the following command:

   **Command Prompt**
   ```
   slm.bat install
   ```

   **PowerShell**
   ```
   .\slm.bat install
   ```

3. You will be given one last chance to decide if you want to do the installation. Note that an installation will remove any previous instance of <b>Streaming Library Manager</b> at that location. This is unlike the "upgrade" which will maintain all your files and settings.

   ![image](https://github.com/user-attachments/assets/a93612b4-2159-47ae-8ccb-d959078bea8b)

4. The process will then run normally until complete. You should see something similar to this when done:

   ![image](https://github.com/user-attachments/assets/fc8cd8bc-8f0a-4670-ae76-2d46b5d88190)

5. OPTIONAL: By default, <b>Streaming Library Manager</b> runs on port 5000. You can change this to another port by typing in this command:

   **Command Prompt**
   ```
   slm.bat port
   ```

   **PowerShell**
   ```
   .\slm.bat port
   ```

   You will be prompted to enter a port number of your choice:

   ![image](https://github.com/user-attachments/assets/8a5f10dc-4ddb-4eb1-a8c5-20be498dc3a1)

   During the process, you may receive a popup asking for permission to run. Accept and continue.

   Note that this will also open the port in the Windows firewall as a safety measure. Even if you want the default port of 5000, this is recommended to be run if you want to access the program on another machine.

### Verification and Next Steps

1. In your **Streaming Library Folder** folder, you should now have this:

   ![image](https://github.com/user-attachments/assets/8cbdac78-5dba-469d-ad58-93459bdf6056)
   
2. The port that has been set can be seen as an environment variable (where it can be removed, if necessary).

   ![image](https://github.com/user-attachments/assets/13fb0dc4-a547-4ab9-9c63-83cdb68f6970)

   Additionally, in the Windows Firewall rules:

   ![image](https://github.com/user-attachments/assets/00175939-5e8b-45c6-b744-431be3f98f4b)

3. You can also confirm that the port is being read correctly in a terminal. If you are following the **Direct Manual** approach, acknowledge the directions on the screen by closing the current terminal and opening a new one. Either way, in the new terminal, type:

   **Command Prompt**
   ```
   echo %SLM_PORT%
   ```

   **PowerShell**
   ```
   $env:SLM_PORT
   ```

   You should see something similar to this:

   ![image](https://github.com/user-attachments/assets/18fdab7d-9f11-4890-ad69-9fbe56424601)   ![image](https://github.com/user-attachments/assets/96c67fdf-4e89-4e55-b0ea-c48ead8bee48)

4. With all this in place, you are now safe to [start the program](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Startup-%E2%80%90-Windows)!