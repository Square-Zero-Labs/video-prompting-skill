# Seedance 2.6 prompting

Use for explicit Seedance 2.6 requests. This comparison covers the standard models on BytePlus ModelArk. Check the user's interface before recommending settings. Flash variants, other providers and consumer apps may expose different options. Do not carry over the fal settings from the 2.5 guide.

## What changes from 2.5

- **Motion, composition and instructions.** The [BytePlus release notes](https://ai.byteplus.com/ark/region%3Aap-southeast-1/docs/model-release-announcement) report improvements in fast motion, visual aesthetics and instruction following. Treat these as vendor claims. The techniques below are creative suggestions, with no guarantee of a particular result.
- **Preview workflow.** The [ModelArk tutorial](https://docs.byteplus.com/en/docs/modelark/seedance-2-6) lists 720p, 1080p and 4K for 2.6. Standard 2.5 also offers 480p and the two-step Draft workflow. For a 2.6 preview, suggest an ordinary 720p generation if requested. Omit Draft settings and Draft task IDs. A higher-resolution rerun can change the take.
- **Shared capabilities.** Both support text, opening or paired frames, mixed image/video/audio references, edits and extensions. Both allow 4–30 seconds or automatic duration for ordinary generation. [ByteDance's 2.5 overview](https://seed.bytedance.com/en/seedance2_5) already describes long shots, audio, reference control and editing. Check the [task API](https://docs.byteplus.com/en/docs/modelark/create-video-generation-task-api) for mode-specific limits.

## Direct the shot

Ask only for missing details that affect the shot. For layered action, establish the available time, where cuts are allowed and what must be visible at the end.

1. **Make fast motion readable.** Give the subject a path, a point of contact and a visible recovery. Pick one camera response. Let a fixed landmark show how far the subject moves.
2. **Compose around the peak action.** Choose a background that separates the silhouette and a light source that reveals the material in motion. Specify where the camera settles.
3. **Prioritize instructions.** Assign each reference one job. Separate what changes from what stays fixed. Tie sound to a visible event and give each spoken line a speaker.

Return one line of prompt text by default. Keep model, duration, resolution, aspect ratio and controls outside it. Give a separate recommended-parameters line only when requested or specified.

## Choose the input and wording

**Text to video.** Establish the scene, then stage the action in order.

> A skater races left to right across a sunlit plaza. Track alongside as she pops over a red curb, lands with both feet over the trucks and rolls into shade. The wheels clap on impact and settle into a low hum.

**First frame or paired frames.** Start with motion from the supplied pose. With a closing image, plan the approach to that exact pose and framing.

> He pivots on his front foot and snaps the umbrella open. The camera rises with the canopy and settles into the closing overhead view as rain drums on the fabric.

**Omni references.** Identify assets using the interface's labels. Distinguish borrowing motion from editing the source.

> The dancer from @Image 1 follows the footwork in @Video 1 on a dark stage. A strip of amber backlight outlines her coat as she turns. Hold the wide view through her final step.

**Edit.** Name the target clip, use a clear change verb and specify what survives the edit. ModelArk requires a 4–30 second source, adaptive ratio and automatic duration (`-1`).

> Replace the skater’s jacket in @Video 1 with the silver windbreaker from @Image 1. Preserve the folds at her elbows, her landing, the camera path and the wheel sounds.

**Extend.** Say “continue” and begin at the boundary of the supplied clip. Carry through the direction of travel and sound.

> Continue @Video 1 as the skater coasts out of the shade. Follow her from the same side as she steps off and catches the board by its nose. The wheel hum fades.

## Refine a miss

Change one thing per attempt and compare the same moment across takes.

- **Landing disappears.** Hold a wide side view through contact before adding a tracking move.
- **Subject blends into the set.** Move the brightest background detail away from the action or add a rim light.
- **Edit changes the performance.** Isolate one replacement and restate the original timing. If ModelArk interprets it as a new scene, check the source assignment and select the edit task explicitly outside the prompt.
- **Continuation repeats the stunt.** Start with the first unfinished movement and drop the recap.
- **A migrated request fails before rendering.** Check for 480p or Draft settings first, then verify the mode's ratio and duration rules before rewriting the scene.
