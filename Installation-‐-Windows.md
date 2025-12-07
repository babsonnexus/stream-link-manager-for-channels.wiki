1. Download the [slm.bat](https://github.com/babsonnexus/stream-link-manager-for-channels/blob/main/executables/slm.bat) file and place it in the final destination folder.

   ![image](https://github.com/user-attachments/assets/49a843e6-3819-4a3a-9513-a8c6768d269f)

2. Open a ```Command Prompt```, navigate to that directory, and enter the following command:

   ```
   slm.bat install
   ```

   If using PowerShell, type in:

   ```
   .\slm.bat install
   ```

3. You will be given one last chance to decide if you want to do the installation. Note that an installation will remove any previous instance of <b>Streaming Library Manager</b> at that location. This is unlike the "upgrade" below which will maintain all your files and settings.

   ![image](https://github.com/user-attachments/assets/a93612b4-2159-47ae-8ccb-d959078bea8b)

4. The process will then run normally until complete. You should see something similar to this when done:

   ![image](https://github.com/user-attachments/assets/fc8cd8bc-8f0a-4670-ae76-2d46b5d88190)

   During this process, you may get a warning from _Windows Defender_. If you do, there is nothing to worry about, but please [review the FAQ on this topic](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Troubleshooting-&-FAQ#gen-windows-says-that-this-program-is-a-virus-trojanwin32wacatacbml-are-you-trying-to-hijack-my-system).

5. In your folder, you should now have this:

   ![image](https://github.com/user-attachments/assets/8cbdac78-5dba-469d-ad58-93459bdf6056)
   
6. OPTIONAL: By default, <b>Streaming Library Manager</b> runs on port 5000. You can change this to another port by typing in this command:

   ```
   slm.bat port
   ```

   If using PowerShell, type in:

   ```
   .\slm.bat port
   ```

   Note that this will also open the port in the Windows firewall as a safety measure. Even if you want the default port of 5000, this is recommended to be run if you want to access the program on another machine.

7. You will be prompted to enter a port number of your choice:

   ![image](https://github.com/user-attachments/assets/8a5f10dc-4ddb-4eb1-a8c5-20be498dc3a1)

   During the process, you may receive a popup asking for permission to run. Accept and continue.

8. Once complete, you can see this port as an environment variable (where it can be removed, if necessary).

   ![image](https://github.com/user-attachments/assets/13fb0dc4-a547-4ab9-9c63-83cdb68f6970)

   Additionally, in the Windows Firewall rules:

   ![image](https://github.com/user-attachments/assets/00175939-5e8b-45c6-b744-431be3f98f4b)

9. Follow the directions on the screen of closing the current ```Command Prompt``` and opening a new one. In the new ```Command Prompt```, you can confirm that that the port variable is being read correctly by typing:

   ```
   echo %SLM_PORT%
   ```

   If using PowerShell, type in:

   ```
   $env:SLM_PORT
   ```

10. You should see something similar to this:

    ![image](https://github.com/user-attachments/assets/18fdab7d-9f11-4890-ad69-9fbe56424601)   ![image](https://github.com/user-attachments/assets/96c67fdf-4e89-4e55-b0ea-c48ead8bee48)

11. With all this in place, you are now safe to start the program!