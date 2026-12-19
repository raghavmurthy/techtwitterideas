# Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes

**X post:** https://x.com/soyposmoderno/status/2133665564845621403  
**Author:** Iker J. de los Mozos (@soyposmoderno), Staff Technical Artist at Google, formerly at Disney Animation, per his X bio · posted 2026-12-17 (UTC) · 1,879 likes, 62 replies  
**Source:** the post, the author's replies, and the GNM repository (https://github.com/google/gnm)

## What it is
Google released GNM Prediction, the first part of the perception stack for GNM (Generative aNthropometric Model). It converts ordinary RGB images and monocular video into expressive 3D meshes of GNM Head, Google's parametric head model, and maps expressions to artist-friendly OpenXR blendshapes for granular face control and animation. The ecosystem is Apache 2.0, for commercial and non-commercial use. The author says in replies that it is technology Google uses internally.

The prediction pipeline has four stages. A landmarks regressor predicts 729 dense 2D facial and intraoral landmarks with per-point uncertainty, with a high-accuracy and a lightweight preset, and tracks the face across video frames. A mesh regressor predicts initial identity, expression and pose parameters. A JAX fitter refines those against the landmarks with priors, anatomical constraints, collision penalties and temporal smoothness, and can solve one shared identity across several photos or a video. An OpenXR mapper converts expression parameters into 68 standard OpenXR blendshapes, with optional smoothing, wink refinement and tongue articulation. GNM Head itself models internal anatomy including eyeballs, teeth and tongue, and has NumPy, JAX, PyTorch and TensorFlow backends. The repo says all training data was consented or synthetic.

In replies the author says there are many unlabelled identity and expression shapes, plus the 68 labelled OpenXR/FACS shapes for building a face GUI. A video performance can be used in two ways: the fitted mesh gives more quality but less control, while the blendshapes give more control. There are no combo shapes yet. MetaHuman-style control-point sculpting is not available out of the box. The repo has stylized face examples, and he says it ran on his iPhone.

## Thread highlights
> **@soyposmoderno:** As long as you are comfortable to animate 68 blendshapes by hand (I know some animators are) I don't see why not. Or you can record a video of yourself, run the code, and enjoy 2 versions of your performance: one with more quality but less control, and the other way around.

> **@soyposmoderno:** There are A LOT of blendshapes, both for identity and expression. Now, these are the type of shapes that don't have a label attached to them. So changing one could drive eyelid and eyebrow, for example. However, we include 68 OpenXR/FACS that you can use to build a face GUI.

> **@soyposmoderno:** No combo shapes for now, as the needs researchers have are different from the ones artists have in production. But I can tell you that we've had conversations about it 😉

> **@soyposmoderno:** If by "control point sculpting" you mean something like Metahuman, not from the get-go. However, with some additional effort you could make your own.

> **@tekanochosenone:** Does the drag solve on the 68 OpenXR shapes or on the 383 PCA expression basis?

## Implications
- **General 3D and game dev:** a permissively licensed head model plus video-to-mesh fitting gives indie teams facial capture from a phone video without a commercial capture service.
- **Blender and Unity:** the 68 OpenXR blendshapes are a standard set, so they can drive existing face rigs and XR avatars; mapping them onto a custom rig is the integration work.
- **Agent workflows:** the pipeline is code, so an agent can batch-process reference videos into blendshape tracks, with a person reviewing jitter and identity drift.
- **Model compression and mobile:** the lightweight landmark preset and reported iPhone use suggest on-device capture is plausible, but performance numbers were not published in the thread.
- **Experiment:** record a 20-second facial performance on a phone, run GNM Prediction, and compare the fitted mesh with the OpenXR blendshape version on lip sync, blinks and fast head turns.

## Tags
`facial-animation` `3d-heads` `blendshapes` `motion-capture` `google` `open-source` `characters` `3d`
