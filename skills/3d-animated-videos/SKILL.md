---
name: 3d-animated-videos
description: Create or improve 3D animated videos, from concept and storyboard through Blender scene construction, animation, rendering, and quality checks. Use when asked to make a 3D animation, animated video, or Blender-rendered scene.
---

# Creating 3D Animated Videos

Help the user turn an idea into a polished, renderable 3D animated video. Use Blender as the default production tool and its Python API for repeatable scene creation when appropriate. Adapt to other 3D tools if the user requests one or the project already uses one.

## Plan the video

1. Clarify the subject, purpose, visual style, approximate duration, aspect ratio, and intended output when these are not already clear. Keep questions focused; use sensible defaults for minor details.
2. Convert the idea into a short sequence of shots. For each shot, define its duration, visible action, camera framing or movement, and transition.
3. Match the storyboard to a frame rate and frame range. For example, 24 fps and 240 frames produce a 10-second video. Keep the sequence within the requested duration.
4. Choose a coherent visual direction: palette, materials, lighting, environment, and level of detail. Prefer a simple, readable scene over unnecessary complexity.

## Build the scene

- Inspect the project and available tools before making changes. Preserve existing assets and conventions; do not overwrite user files without permission.
- For Blender, create or update a scene with clearly named objects, materials, lights, cameras, and actions. Use procedural geometry and materials when that is faster and more reliable than introducing external assets.
- Set the render engine, resolution, aspect ratio, frame rate, frame range, color management, and output format explicitly.
- Compose each shot for the final aspect ratio. Keep important subjects in frame and use camera movement that supports the action rather than distracting from it.
- Animate with deliberate timing and easing. Ensure actions start and finish within the shot, and use interpolation appropriate to the motion.
- Use lighting and contrast to separate the subject from the background. Avoid overly bright highlights, crushed shadows, and unreadable materials.
- Add text, audio, or external assets only when requested or clearly useful. Respect licenses and avoid fetching assets unless the user approves the source and workflow.

## Render and verify

1. Save a native project file before rendering so the result remains editable.
2. Render a low-cost preview or representative frames first. Inspect framing, motion, clipping, object intersections, lighting, and continuity; correct issues before a full render.
3. Render the final video to the requested location and use a broadly compatible container and codec when unspecified (such as MP4 with H.264). Keep output paths explicit and do not silently replace existing renders.
4. Verify that the output exists, has the expected dimensions and duration, and plays through the final frame. If available, inspect the rendered video or representative frames rather than assuming a successful render means a good result.
5. If a render or tool is unavailable, explain what could not be completed and provide the saved project, script, or exact next steps instead of claiming a video was produced.

## Deliverables

Summarize the finished video’s duration, frame rate, resolution, visual approach, and output paths. Mention any limitations or steps the user must run themselves. Keep scripts and scene organization understandable so the user can revise the work.
