If you are new to Docker or have never upgraded a Container before, please [review the basics of Docker](https://community.getchannels.com/t/article-from-june-2021-docker-for-beginners/41078) first. **Streaming Library Manager** is no different than any other Docker Container. As such, [generic instructions](https://phoenixnap.com/kb/update-docker-image-container) for upgrading a Container apply. In other words, just re-pull the Image and rebuild the Container.

While you can follow the command line steps as linked above, if you are using `Portainer` (as recommended), you can just click the `Update the stack` button instead:

![image](https://github.com/user-attachments/assets/0de8da97-97d6-47fb-b255-5c28746c1562)

When the option comes up, make sure "Re-pull image and redeploy" is selected.

![1fa26d390178259e861b4788a7b731aab16bd0cc](https://github.com/user-attachments/assets/e9f578e8-daac-47db-9b6e-d05abb78bea7)

It then rebuilds the Image and the Container with all the original command lines. Remember to delete the old, unused Image afterwards.

Otherwise, you could use tools like **[DockWatch](https://dockwatch.wiki/)** (recommended) or **[Watchtower](https://github.com/nicholas-fedor/watchtower/)** to always have the latest version. This solution can also be set to get rid of the old Image, too.