1. Navigate to the 'Docker' tab in Unraid
2. Click 'Add Container'
3. Fill out the name label. This is entirely up to you and has no impact on this working or not
4. In the repository label you'll want to put this in `ghcr.io/codyfraker/wreckfest-2-server@sha256:e3d5901387858cd879eb5564961a5badc499aee43a392a513c3b7ec62599dcc6`
5. You will then need to add path, port and variables for the container.
![image](https://github.com/user-attachments/assets/7999c17d-6aa2-4b12-a36e-71fc2cb22218)


6. Make sure you port forward or else it's not going to work. I don't think upnp is supported in this manor.
7. You will need to get the server config dropped into that wreckfest2 folder or else the server won't start.
8. You can get a sample config by the one that's located at the root of this project or by grabbing your current one and pasting it in.

Tip: If you want to add admins, mods, and VIPs, you will need to drag that file within the wreckfest2 folder as well. This is because there is no way to see the Wreckfest 2 console supported by this image.