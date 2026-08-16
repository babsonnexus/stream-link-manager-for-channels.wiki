For those who have installed/upgraded via the the **[CDVR WinUtil](https://github.com/bnhf/cdvr-winutil)** tool, there is nothing additional to do as it creates a startup task and launches automatically. Should the program not be accessible, check in `Task Scheduler` and confirm **Streaming Library Manger** is running and not queued.

![](https://github.com/user-attachments/assets/b79859ed-c6b4-48f1-85fc-feeb099ffae8)

If it is, force it to run. Otherwise, if you have done a manual installation/upgrade or need to do this yourself, then the following should be undertaken...

1. In a terminal, navigate to your **Streaming Library Manager** directory and type in the following command:

   **Command Prompt**
   ```
   slm.bat startup
   ```

   **PowerShell**
   ```
   .\slm.bat startup
   ```

2. You may get a pop-up asking for permissions. Agree and continue until the process completes and you see something like this:

   ![image](https://github.com/user-attachments/assets/53d24b29-8701-4cb1-96e5-9c7f93c48d73)

3. If you open `Task Scheduler`, you should now see a task called "Streaming Library Manager":

   ![image](https://github.com/user-attachments/assets/c909fde6-3ca5-4b73-9ff5-09f65c945f32)

4. The next time you reboot, **Streaming Library Manager** will automatically start. Similarly, you can manually start it by either...
   
   * Running the process directly in `Task Scheduler` (Recommended)
   * Double clicking on the `slm.bat` file
   * In a terminal, typing in `slm.bat` (Command Prompt) or `.\slm.bat` (PowerShell)

5. No matter the method, it may look like nothing has happened, but if you start `Task Manager` you will see a `slm.exe` running in the background:

   ![image](https://github.com/user-attachments/assets/de995caf-d7fc-4d82-b428-a2b1592d0629)