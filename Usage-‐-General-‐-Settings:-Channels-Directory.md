If you are using Channels DVR, in order for many of the program functions to work correctly, it needs to be pointed to your Channels DVR folder. During initialization, an attempt was made to find the folder. If it could not be discovered, the directory you installed the program in was used.

![image](https://github.com/user-attachments/assets/0298be2e-bc82-4d31-9d70-d5fb41aec790)

You can navigate up the directory structure or manually type in a path to get where you want.

![image](https://github.com/user-attachments/assets/a2375f58-bab8-43e5-b0b9-8229dd5c491e)

When you get to where you want, use the ```Select``` button to set that directory.

![image](https://github.com/user-attachments/assets/a5f97141-0c3f-453e-a6eb-4e269f87a1b9)

If you are using Docker, you should literally have a directory named "channels_folder" right underneath ```/app```.

![image](https://github.com/user-attachments/assets/604166a7-eaa9-4e81-a8c4-61b5bf16874d)

This is the folder you set during installation and should be what you are using. It will look something like this:

![image](https://github.com/user-attachments/assets/7e555c41-41e4-40b2-8e0b-2aad7d48a355)

Do note that you <i>must</i> use the parent Channels DVR directory, not the ```Imports``` or anything similar. If you do not set this correctly or do not have access from the machine you installed <b>Streaming Library Manager</b> on, then you will not be able to do many things, such as generate Stream Links that Channels DVR can see or be able to get updates from Channels DVR when programs are watched and deleted.