# Seedance 2.6 prompting

Use this guide for explicit Seedance 2.6 requests. Write the shot in plain language first. If the platform is unknown, refer to assets by role, such as “the portrait” or “the rehearsal clip”. Ask which tool the user has only when they need exact tags, controls or a feature that may be unavailable.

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

**Mixed references.** Identify which asset supplies appearance and which supplies motion. Describe the new scene separately.

> The dancer from the portrait follows the footwork in the rehearsal clip on a dark stage. A strip of amber backlight outlines her coat as she turns. Hold the wide view through her final step.

**Edit.** Name the target clip, use a clear change verb and specify what survives the edit.

> Replace the skater’s jacket in the skating clip with the silver windbreaker from the product photo. Preserve the folds at her elbows, her landing, the camera path and the wheel sounds.

**Extend.** Say “continue” and begin at the boundary of the supplied clip. Carry through the direction of travel and sound.

> Continue the skating clip as the skater coasts out of the shade. Follow her from the same side as she steps off and catches the board by its nose. The wheel hum fades.

## Optional techniques from creator reports

- **Plan precise cuts.** If the tool accepts video references, try a rough storyboard or blockout clip with the cuts already in place. Use it for timing, framing and movement, and a separate still for appearance. One [chase scene creator](https://www.reddit.com/r/HiggsfieldAI/comments/1yo1ekh/testing_seedance_26_a_7shot_chase_planned_in/) reported seven shots in one generation, though some umbrellas floated.
- **Give the payoff its own shot.** Name the action viewers must see and the reaction it triggers. In one [night market scene](https://www.reddit.com/r/aifilmmaking/comments/1yo0phs/same_prompt_3_models_seedance_25_vs_seedance_26/), the dog appeared too late to explain the woman’s laughter. If a busy sequence drops the reveal, generate that shot separately.

## Adapt to the platform when known

For the dancer example, attach the portrait as the appearance reference and the rehearsal clip as the motion reference. Keep the stage, lighting and camera directions in the text. If the tool provides a reference picker, insert the corresponding asset where its role appears. Verify the attachment order before using numbered tags. Keep setup instructions outside the prompt.

- **[BytePlus ModelArk tutorial](https://docs.byteplus.com/en/docs/modelark/seedance-2-6).** Its examples use spaced labels. With one image and one clip, begin with “The dancer from `@Image 1` follows the footwork in `@Video 1` on a dark stage.” ModelArk excludes Draft for this model.
- **[fal reference API](https://fal.ai/models/bytedance/seedance-2.6/reference-to-video/api).** For the same inputs, begin with “The dancer from `@Image1` follows the footwork in `@Video1` on a dark stage.” Number each media type separately. Use the [image endpoint](https://fal.ai/models/bytedance/seedance-2.6/image-to-video/api) for a starting frame and optional ending frame, or the [text endpoint](https://fal.ai/models/bytedance/seedance-2.6/text-to-video/api) for text alone.
- **[Runway editor](https://help.runwayml.com/hc/en-us/articles/58708917159315-Creating-videos-with-Seedance-2-6).** Choose References for the dancer example or text alone. Choose Keyframes to connect opening and closing images. Choose Edit to change a clip or Extend to continue it. Runway lists no Draft mode.
- **[Higgsfield launch guide](https://higgsfield.ai/blog/seedance-2-6-on-higgsfield).** Upload the portrait and rehearsal clip, then use `@` in the editor to tag each where it appears. Use the labels the editor supplies.
- **[Dreamina interface](https://dreamina.capcut.com/seedance/seedance-2-6).** Dreamina advertises a Draft preview. If the selected interface offers it, check the dancer’s footwork and final pose before requesting a final render.

## Refine a miss

Change one thing per attempt and compare the same moment across takes.

- **Landing disappears.** Hold a wide side view through contact before adding a tracking move.
- **Subject blends into the set.** Move the brightest background detail away from the action or add a rim light.
- **Edit changes the performance.** Isolate one replacement and restate the original timing. If a new scene appears, check that the clip is selected as the edit target.
- **Continuation repeats the stunt.** Start with the first unfinished movement and drop the recap.
- **References get mixed up.** Check the attachments and labels. Give each asset a distinct role and remove any competing descriptions.
- **The request fails before rendering.** Check the selected tool’s input, duration and output constraints before rewriting the scene.
