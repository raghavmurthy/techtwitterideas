# Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools

**X post:** https://x.com/ryanvogel/status/2137536388765741343  
**Author:** vogel (@ryanvogel), whose X bio lists @anomalyco · posted 2026-12-28 (UTC) · 5,948 likes, 113 replies  
**Source:** the post and its video, the quoted demo, the author's replies, the breakdown video (https://www.youtube.com/watch?v=4ewc5NFX3Dc), the app site (https://witness.vogel.dev) and the repository (https://github.com/anomalyco/witness)

## What it is
Ryan Vogel posts a clip and says not a single background in the video is real. The post quotes his earlier demo of a VFX app. In replies he says the shot was done with an iPhone 18 Pro and a Sony a6700, and that realistic results need good tracking information, including for relighting a face. Asked whether the front and back cameras both collect data, he says both are recording.

The later breakdown, titled as a claim that a green screen is no longer needed, says none of the shown shots were AI generated: they were real 3D CGI and VFX assembled by him in his apartment over two weeks. He describes starting from agent-assisted composites, including a spaceship over a New York building and a walk through a fake AI lab built from his apartment. He says a close camera lost tracking information around the room, so he made a phone app to collect tracking, LiDAR and face data down to the millisecond and tie it to video frames. He describes attaching the phone to the camera, and using the iPhone 18 Pro front sensor and TrueDepth camera, so tracking held even when the camera was close to his face and the face could be relit. He also shows a 3D-printed pad with two AprilTags, used so a prop stays stuck to the pad while it is moved, and a shot where agent-controlled lights and spoken cues were timed together for a composite.

The breakdown description calls Witness a free, open-source iPhone app that records video, face depth, LiDAR and camera movement together, so a shot can be brought into Blender or Cinema 4D. The app site calls it a VFX camera for iPhone Pro on iOS 26 or later, and lists export to Blender, Nuke, After Effects, Houdini, Resolve, Premiere, Final Cut, OpenUSD or raw files. The repository describes an on-set VFX and CGI capture camera for iPhone Pro, recording synced video, LiDAR, TrueDepth, IMU, spatial audio and HDRI, under the MIT license. Its README says a recording is an open folder that can include per-frame lens values, depth, camera path, lighting and sound, and that the streams share one clock so frames, depth and poses line up by timestamp. Dual mode records the front and rear cameras at once. Depth features listed include LiDAR depth and room mesh, live ARKit camera tracking, and TrueDepth face scans. The README says the app is for an iPhone Pro with LiDAR, and that distribution includes a TestFlight beta.

Replies are mostly surprise at the composites. One asks whether front TrueDepth and rear LiDAR run at the same time, and whether face lighting changes live or after processing. Another notes that LiDAR is underused as a capture source. Some replies in the thread, including automated ones, said the app was not released yet; the breakdown description and the repository, created on December 28, 2026, present it as available as a free app and as source.

## Thread highlights
> **@ryanvogel:** not a single background in this video is real

> **@ryanvogel:** It is, but for it to look realistic (like I think I have archived above) you need good tracking information and for relighting (like on my face) you need proper tracking

> **@ryanvogel:** this was done with an iPhone 18 Pro and a Sony a6700

> **@ryanvogel:** front and back camera data is recording both

> **@tanishqlife:** At ~0:32, when the truedepth points appears, are the front-facing truedepth camera and the rear lidar running at the same time to collect point data? Does that mean the lighting on the face changes in real time or after processing?

> **@stevesecreti:** impressive work, love the use of the hardware. LIDAR camera is way under utilized.

## Implications
- **General 3D and game dev:** phone LiDAR, TrueDepth and camera motion recorded with the picture give a small shoot the tracking data that background replacement and relighting depend on, without a green screen. The author ties realism to the quality of that tracking, especially on close shots.
- **Blender/Unity:** the app is presented as a capture source for Blender and Cinema 4D, with exports also listed for Nuke, Houdini, OpenUSD and common editors. It is a capture and export tool, not an engine runtime.
- **Agent workflows:** the breakdown describes handing footage to an agent for tracking, scene recreation in Blender, lighting and compositing. The capture app is what supplies the synchronized depth and motion those steps need.
- **Model compression:** not discussed.
- **Experiment:** record one close talking-head take and one wider room take with a LiDAR iPhone Pro, import the camera path and depth into Blender, replace the background, and compare how stable the composite stays when the camera is close to the face.

## Tags
`vfx` `ios` `tracking` `camera` `blender` `open-source` `video` `3d`
