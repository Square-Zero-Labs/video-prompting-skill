# HappyWan and HappyWan Prime

Use this guide for HappyWan (Happy Wan) and HappyWan Prime. Keep model selection and generation settings outside the prompt.

## Choose the task

Infer the task from the brief and attachments. Ask only about ambiguities that change the result. For example, “Should the video start on this photo, or should it just show the same person?”

- **Text to video.** Place the subject in a scene and describe what happens in causal order. Add framing, light and sound where they change the result.
- **First frame, last frame or both.** Start from the supplied pose, work toward the landing pose, or connect the two with plausible movement. Respect the frame composition. Describe what moves and how the camera follows. Use the interface’s frame slots when available.
- **Reference to video.** Generate a new scene. Assign each asset a job using the rules below. A likeness or style reference leaves the opening composition free.
- **Edit.** Identify the source clip, the object or sound to change, and what must stay intact. For a local edit, specify the source time range and preserve everything outside it. For dialogue replacement, name the speaker and give the exact replacement line.
- **Extend.** Specify before, after or both. Match direction of travel, pose, camera speed and sound at the join. Describe new action without replaying the source. For a bridge between clips in a supporting interface, name the clips in order and describe the missing movement.

## Bind the references

Preserve the interface’s asset labels. In HappyWan examples, count from one **within each media type** in upload order. An image, a video, another image and an audio file become `@Image1`, `@Video1`, `@Image2` and `@Audio1`. Keep existing labels such as `@图1` or `@视频1`. Never invent uploads. Confirm the mapping if two assets could trade roles.

State which feature to borrow, where it applies and what to ignore. Put shared assignments up front and shot-specific instructions in the relevant shot. For a motion clip, distinguish actor movement from camera movement and cutting rhythm. For a storyboard grid, specify panel order. For audio, distinguish voice quality from spoken words, timing or ambience.

### Community-reported workflows for references

These Reddit reports describe experiments. Some posts promote services. Check the result against your intended shot before relying on the technique.

**Preview a complex camera move.** Try a [rough blockout video](https://www.reddit.com/r/HiggsfieldAI/comments/1yjcilh/happy_wan_is_actually_insane_one_prompt_one_18s/) made with simple shapes to show the camera path and timing. Supply the character’s appearance separately. Check the actual framing at key moments, since the camera may deviate from the preview.

> Follow @Video1 only for the camera path and timing. Use @Image1 for the conductor’s appearance. Replace the blockout shapes with an iron footbridge and a glass station roof. Sweep under the bridge and rise to meet the conductor at eye level.

### Keeping a cast consistent across cuts

When separate images are available, give each recurring person a distinct identity reference and use a separate image for the location. Reuse the same role names across cuts. If the location image supplies the layout only, say so and choose the framing for each shot independently.

> Use @Image1 for the conductor and @Image2 for the passenger. Take only the station layout from @Image3. Open tight on the passenger folding a ticket. Cut to a wide view from across the tracks as the conductor steps down beside the passenger.

This pattern appears in [Maxescu’s resort scene](https://www.evalcases.com/cases/maxescu-happywan-resort-reference-board), [Ivanka Humeniuk’s multi-location shoot](https://www.evalcases.com/cases/ivanka-humeniuk-happywan-746229) and [happy20250912’s two-character comedy](https://github.com/EvoLinkAI/awesome-happywan-video-use-cases/blob/main/usecases/happywan-2130487170586779898.md). [Yukai DaiShikyo’s action scene](https://github.com/EvoLinkAI/awesome-happywan-video-use-cases/blob/main/usecases/happywan-2130496793255506291.md) also uses distinct references for the two opponents.

**Across separate generations.** Try the [scene-by-scene workflow](https://www.reddit.com/r/fal/comments/1yf9ocf/happywan_is_magic_i_made_a_full_animated_film/). Reuse a short style paragraph and the same character and location images wherever they recur. For an age or wardrobe change, explicitly select the matching reference for that scene. Check the asset labels again if the upload order changes.

## Write the prompt

Default to one line of natural prose for a single shot. For several shots or complex references, use separate lines in this order, omitting unused parts.

1. **Overview.** Give the visual style, central event and tone in one sentence.
2. **References.** Map assets to people, objects, locations, movement or sound.
3. **Overall setup.** Establish layout, lighting, recurring props, wardrobe, voices and constraints that hold throughout.
4. **Shots.** Number each shot. Give the subject’s starting position, action, visible result, framing or camera move, and sound cue. Carry gaze, screen direction and prop ownership across cuts.

Use shot numbers alone unless precise timing matters. For timed cuts, confirm the available duration if unknown and use consecutive ranges that fit it. Distinguish source timestamps from output shot times. Omit standalone clip length and technical settings. Model Studio truncates prompts beyond 25,000 characters.

Show emotion through a change in behavior. Attribute quoted dialogue to a speaker, specify delivery or language when relevant, and leave room for reactions. If speech feels rushed, shorten the line or give it a longer beat. Tie sounds to visible events. Pair exclusions with what should remain, as in “No music. Keep the wheel clicks and street noise.”

## Examples

### Text to video

> In a sunlit repair shop, a mechanic spins a bicycle wheel and leans in. Track slowly toward the rim. A click repeats with each turn. Her eyes narrow as she stops the wheel with one finger and the clicking cuts out.

### First and last frames

> The folded paper boat slips from the fingertips and lands upright in the gutter. Tilt down with it, then ease into the supplied final framing as the current carries it toward the grate.

### Mixed references and timed cuts

> A quiet documentary scene follows a projectionist bringing an old cinema back to life.
>
> Use @Image1 for the projectionist’s face and jacket, @Image2 for the booth layout and @Audio1 for her speaking voice only.
>
> Keep the projector on screen right. The booth stays dim, lit by a small amber lamp.
>
> Shot 1 (0:00–0:04). Medium side view. She reaches right and flips the switch. The motor sputters, then catches.
>
> Shot 2 (0:04–0:09). Cut to her profile, still facing right. Borrow only the slow push-in from @Video1. A beam lights her cheek. Over the steady motor hum she whispers, “There you are.”

### Local edit

> From 0:02 to 0:05 in @Video1, change only the reflection in the window to a passing train. Preserve the actor, camera path and original sound. Leave the rest of the clip unchanged.

### Extension

> Continue after the end of @Video1. The cyclist keeps rolling left at the same speed as the camera tracks alongside. She coasts under the arch and the tire noise begins to echo.

## Community-reported workflows for iteration

Offer these options when planning tests or troubleshooting. Keep workflow advice outside the generated prompt.

### Test uncertain motion

Try a [short motion test](https://www.reddit.com/r/Seedance_AI/comments/1ykd3zk/seedance_25_user_trying_happy_wan_wan_40_for/) that isolates the hardest move. If the interface offers a [lower-resolution preview](https://www.reddit.com/r/HiggsfieldAI/comments/1yjcilh/happy_wan_is_actually_insane_one_prompt_one_18s/), use it to judge timing and framing. Check the final render again because the motion and composition can change.

### Repair a missed beat

One [creator’s repair workflow](https://www.reddit.com/r/HiggsfieldAI/comments/1ygq2qt/cozy_studio_made_with_happy_wan_on_higgsfield/) suggests two approaches depending on what went wrong.

- **Missing action.** Start a short pickup shot from a frame just before the gap in the accepted take or from a matching location still. Describe only the missing action and the state needed for the next cut. For example, “The conductor punches the ticket and holds it out, punched corner facing the passenger.”
- **Identity drift.** If the movement works, try a targeted video edit using the correct character reference. Specify whose appearance to restore and preserve the performance, camera path, lighting and sound. Compare the edit with the original for unintended changes.

## Model Studio settings

Only include settings separately when requested. Check the selected interface before applying these API conventions to another provider.

- Generation supports automatic duration or a fixed 2–45 seconds. Choose fixed timing for a precisely scheduled sequence.
- For edits use `reference_task_type=edit`, `ratio=adaptive` and `duration=-1`.
- For extension use `reference_task_type=extend`, `ratio=adaptive` and video input only. One-way extension returns just the new segment. For extension on both ends, duration covers the entire result including the source.

## Alibaba Cloud sources

- [Prompt guide and worked examples](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-prompt-guide)
- [Generation modes and media ordering](https://www.alibabacloud.com/help/en/model-studio/happywan-guide)
- [API constraints and output behavior](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference)
