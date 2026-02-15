If you are new to Docker or have never upgraded a Container before, please [review the basics of Docker](https://community.getchannels.com/t/article-from-june-2021-docker-for-beginners/41078) first. **Streaming Library Manager** is no different than any other Docker Container. As such, [generic instructions](https://phoenixnap.com/kb/update-docker-image-container) for upgrading a Container apply. In other words, just repull the Image and rebuild the Container.

While you can follow the command line steps as linked above, if you are using `Portainer` (as recommended), you can just click the `Recreate` button instead:

![image](https://github.com/user-attachments/assets/f16eccd8-2539-4678-80c8-22c1e4bbf94e)

When the option comes up, make sure "Re-pull image" is selected.

![1fa26d390178259e861b4788a7b731aab16bd0cc](https://github.com/user-attachments/assets/eb8ae961-3fa0-4902-9031-43b5d44b8077)

It then rebuilds the Image and the Container with all the original command lines. Remember to delete the old, unused Image afterwards.

Otherwise, you could use **[Watchtower](https://github.com/nicholas-fedor/watchtower/)** to always have the latest version. This solution can also be set to get rid of the old Image, too.