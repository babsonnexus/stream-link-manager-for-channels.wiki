1. In a terminal, navigate to your <b>Streaming Library Manager</b> directory and type in the following command:

   ```
   ./slm.sh startup
   ```

2. As the process completes, you will see something like this:

   ![image](https://github.com/user-attachments/assets/288223eb-1f16-4617-8ca4-e0b73f2e4e42)

3. To check if the task is scheduled to run at startup, enter:

   ```
   ls /etc/init.d               # For Debian/Ubuntu/Mint
   ls /etc/systemd/system       # For RedHat/CentOS/Fedora/Arch/Manjaro/OpenSUSE
   ls /usr/local/etc/rc.d       # For Synology
   ```

   You should see a file named ```slm_startup.sh```:

   ![image](https://github.com/user-attachments/assets/0518f462-d077-427d-94d1-8e94600686c3)

4. The next time you reboot, <b>Streaming Library Manager</b> will automatically start. Similarly, you can manually start it by entering:
   
   ```
   ./slm.sh
   ```

5. It may look like nothing has happened, but if you type in this command:

   ```
   ps aux
   ```

   You should see ```./slm``` running in the background. If you want to only look for that process, type:

   ```
   ps aux | grep [s]lm
   ```

   In either case, you should see something similar to this:

   ![image](https://github.com/user-attachments/assets/3428ac17-5e1e-4ac2-a9d2-6ff82ff601c8)