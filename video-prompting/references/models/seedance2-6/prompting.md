# Seedance 2.6 prompting

Use this guide for explicit Seedance 2.6 requests. The [BytePlus release notes](https://ai.byteplus.com/ark/region%3Aap-southeast-1/docs/model-release-announcement) highlight fast motion, visual aesthetics and instruction following. The shot directions below are creative suggestions.

## Build the prompt

1. **Choose the input.** Start from text, a supplied opening frame, paired frames or a set of references. If a clip is supplied, determine whether to borrow its motion, edit it or continue it.
2. **Plan the ending.** Ask only for details that change the shot. For layered action, establish the available time, where cuts are allowed and what must be visible at the end.
3. **Write the action in order.** For fast motion, give the subject a path, a point of contact and a visible recovery. Let a fixed landmark show how far the subject moves.
4. **Compose around the peak action.** Choose a background that separates the silhouette and a light source that reveals the material in motion. Pick one camera move and specify where it settles.
5. **Prioritize instructions.** Assign each reference one job. Separate what changes from what stays fixed. Tie sound to a visible event and give each spoken line a speaker.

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

## Settings outside the prompt

These settings apply to standard Seedance 2.6 on BytePlus ModelArk. Confirm the available controls in the user's interface before recommending settings for another provider or app.

- The [Seedance 2.6 tutorial](https://docs.byteplus.com/en/docs/modelark/seedance-2-6) lists 720p, 1080p and 4K. For a preview, suggest an ordinary 720p generation. Draft mode is unavailable. A higher-resolution rerun can change the take.
- For ordinary generation, use automatic duration or choose 4–30 seconds to fit the action. Check the [ModelArk task API](https://docs.byteplus.com/en/docs/modelark/create-video-generation-task-api) for mode-specific requirements.

## Refine a miss

Change one thing per attempt and compare the same moment across takes.

- **Landing disappears.** Hold a wide side view through contact before adding a tracking move.
- **Subject blends into the set.** Move the brightest background detail away from the action or add a rim light.
- **Edit changes the performance.** Isolate one replacement and restate the original timing. If ModelArk interprets it as a new scene, check the source assignment and select the edit task explicitly outside the prompt.
- **Continuation repeats the stunt.** Start with the first unfinished movement and drop the recap.
- **ModelArk rejects the request.** Verify the resolution, remove any Draft settings or task IDs, then check the selected mode's ratio and duration requirements before rewriting the scene.
