1. In ```Command Prompt```, navigate to your <b>Streaming Library Manager</b> directory and type in the following command:

   ```
   slm.bat startup
   ```

   If using PowerShell, type in:

   ```
   .\slm.bat startup
   ```

2. You may get a pop-up asking for permissions. Agree and continue until the process completes and you see something like this:

   ![image](https://github.com/user-attachments/assets/53d24b29-8701-4cb1-96e5-9c7f93c48d73)

3. If you open ```Task Scheduler```, you should now see a task called "Streaming Library Manager":

   ![image](https://github.com/user-attachments/assets/c909fde6-3ca5-4b73-9ff5-09f65c945f32)

4. The next time you reboot, <b>Streaming Library Manager</b> will automatically start. Similarly, you can manually start it by either...
   
   * Running the process directly in ```Task Scheduler```
   * Double clicking on the ```slm.bat``` file
   * In ```Command Prompt```, typing in ```slm.bat```

5. No matter the method, it may look like nothing has happened, but if you start ```Task Manager``` you will see a ```slm.exe``` running in the background:

   ![image](https://github.com/user-attachments/assets/de995caf-d7fc-4d82-b428-a2b1592d0629)