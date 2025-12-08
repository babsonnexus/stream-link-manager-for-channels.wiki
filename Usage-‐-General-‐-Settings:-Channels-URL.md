If you are using Channels DVR, all functions related to getting data in and out of the program are dependent upon having the correct website in **Streaming Library Manager**. In the `Settings` area under `Channels URL`, you must make sure the value is correct.

![image](https://github.com/user-attachments/assets/b24ac2e4-2dd3-4319-acb0-35763f18582e)

During Initialization, an attempt was made at determining the correct link. However, that may not have succeeded or the selection may not be the case for you. Modify if necessary and click the `Test` button to confirm that <b>Streaming Library Manager</b> can attach to Channels DVR.

![image](https://github.com/user-attachments/assets/2b1c427e-f6f0-4b4d-9d0c-3a2c1139281f)

You also have the option to let <b>Streaming Library Manager</b> attempt to determine the link again by clicking the `Scan` button:

![image](https://github.com/user-attachments/assets/1a945756-a29d-478d-a6fa-711823f8ab48)

In Docker, you may not be able to see local DNS. If that is the case, you can use this:

```
http://host.docker.internal:8089
```

![image](https://github.com/user-attachments/assets/b6129807-849b-48a5-9c53-ec8ee6374f32)