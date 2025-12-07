Repull the Image and rebuild the Container. The ```program_files``` will be protected, so there should be no concerns about losing your settings and critical files.

If you are using ```Portainer```, you can use the ```Recreate``` button:

![image](https://github.com/user-attachments/assets/f16eccd8-2539-4678-80c8-22c1e4bbf94e)

When the option comes up, make sure "Re-pull image" is selected.

![1fa26d390178259e861b4788a7b731aab16bd0cc](https://github.com/user-attachments/assets/eb8ae961-3fa0-4902-9031-43b5d44b8077)

It then rebuilds the Image and the Container with all the original command lines. Remember to delete the old, unused Image afterwards.

Otherwise, you could use **[Watchtower](https://github.com/nicholas-fedor/watchtower/)** to always have the latest version. This solution can also be set to get rid of the old Image, too.