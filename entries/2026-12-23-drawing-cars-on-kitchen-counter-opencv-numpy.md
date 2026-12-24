# Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy

**X post:** https://x.com/XRarchitect/status/2135613925509230598  
**Author:** Ian Curtis (@XRarchitect), design at theworldlabs and amd, per the X bio · posted 2026-12-23 (UTC) · 5,226 likes, 247 replies  
**Source:** the post, the author's replies, and replies in the thread

## What it is
Ian Curtis posts a short video captioned as drawing cars on a kitchen counter with Python, OpenCV and NumPy. The post itself gives no further technical detail.

In a reply with behind-the-scenes footage, the author says a video of a finger moving can be used as input, and assigns roles to each tool: Python for animation logic and physics, NumPy for 3D geometry and projection, OpenCV for tracking, drawing and image processing, and C++ for high-performance compositing. The author says other demos use the same stack and that a breakdown video is planned.

Replies are mostly amazement. Questions ask whether the code is open source, how object and collision detection work, which AI model was used, and whether it runs on WebXR. No answers to those questions appear in the replies checked, and no code link is given.

## Thread highlights
> **@XRarchitect:** drawing cars on my kitchen counter with Python, OpenCV and NumPy.

> **@XRarchitect:** Python for the animation logic and physics. / NumPy for 3D geometry and projection. / OpenCV for tracking, drawing and image processing. / C++ for high-performance compositing.

> **@AvalonXstar:** Have you open sourced the code? how does object and collision detection works here, which AI model have you used for it

## Implications
- **General 3D and game dev:** turning a tracked finger path into placed, animated objects is a lightweight interaction idea for mixed-reality prototypes and creative tools.
- **Blender/Unity:** the geometry and projection step could feed meshes or prefabs into an engine, though the post does not describe export.
- **Agent workflows:** the tool breakdown is specific enough to brief a coding agent on a similar prototype.
- **Open questions:** tracking method, collision handling and any model use are not explained.
- **Experiment:** build a small prototype that tracks a coloured fingertip in a phone video with OpenCV, maps its path onto a table plane with a NumPy projection, and draws a simple animated shape along it.

## Tags
`opencv` `python` `numpy` `computer-vision` `mixed-reality` `creative-coding` `3d` `tracking`
