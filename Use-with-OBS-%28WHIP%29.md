How to use OBS to stream and recommended configurations to use

# Initial setup

## WHIP config

You have to set the stream as WHIP and use your WHIP URL which by default is http://localhost:8092/whip but you can modify it at init so it is also visible in
the host program.

![WHIP URL config](./assets/whip-config.png)

Here you can find your URL.
![WHIP URL in the host program](./assets/whip-url-host.png)

## Video stream config

Now you will have to configure the video encoding, resolution, fps, ...

Here we have two options:
a. Use software encoding
b. Use hardware encoding

### Nvidia

Here you have a base config if you want to use NVIDIA NVENV H.264, you probably will have to fine-tune:

![video config nvidia h.264 codec](./assets/whip-video-nvidia.png)

### x264

Here you have a base config if you want to use x264, you probably will have to fine-tune:

![video config x264 codec](./assets/whip-video-x264.png)

# Use

To use WHIP you will have to carefully **follow these steps in order**

1. Host: Activate WHIP in host by clicking on the "Use WHIP" checkbox
![WHIP URL in the host program](./assets/whip-url-host.png)

2. Client: Click "Connect to Stream" button
![connect streaming button client](./assets/connect-stream-client.png)

3. Host OBS: Click "Start streaming" button on OBS Studio
![start streaming button host OBS](./assets/start-stream-obs.png)
