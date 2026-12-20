# Seedance 2.6 prompting

Write the prompt from the brief and the assets actually supplied. Start by identifying the moment the viewer must see. Work backward from that moment to decide what needs to be in frame before it happens.

[Choose the task](#choose-the-task) · [Build the prompt](#build-the-prompt) · [Direct action](#direct-what-changes-between-beats) · [Use references](#use-supplied-material-precisely) · [Fix a miss](#fix-one-failure-at-a-time) · [Platform notes](#adapt-to-the-platform-when-known) · [Checklist](#check-the-result)

## What to emphasize in 2.6

[Dreamina’s comparison and examples](https://dreamina.capcut.com/seedance/seedance-2-6) highlight closer instruction following, more convincing fast motion and better continuity. Spend detail on the relationships that matter to the shot.

- **Coordinate action and camera.** Replace “dramatic camera work” with “Stay low beside the runner until her foot hits the puddle. Tilt up as she looks back.” The footfall gives the camera a cue.
- **Show weight and depth.** Replace “powerful jump” with “His knees compress, both feet leave the ledge, then his boots hit the lower roof. His shoulders dip under the load.” A low side view keeps both roof edges visible. Raking light catches the dust after landing.
- **Time the performance.** Replace “she looks suspicious” with “Her hand stops halfway to the latch. Her eyes shift to the gap under the door. Only then does she lean closer.”

The [BytePlus ModelArk tutorial](https://ai.byteplus.com/ark/region%3Aap-southeast-1/docs/seedance-2-5-and-2-6) documents up to 30 seconds, mixed references and multilingual sound for both 2.5 and 2.6. The [Runway guide and rendered examples](https://help.runwayml.com/hc/en-us/articles/58708917159315-Creating-videos-with-Seedance-2-6) show how numbered shots, narrow reference roles and explicit sound cues work together. The templates below are this skill’s drafting conventions. Timing and visual matches remain approximate.

## Choose the task

- **No assets:** Write a complete text-to-video prompt, even for a complex sequence. Supply the setting, subjects, light, action, framing, sound and ending in words. Do not ask for references or imply that any exist.
- **Opening image:** Start with the first movement from the pictured pose. Keep identity, wardrobe, light and composition consistent unless the brief changes them. Skip a recap of the image.
- **Opening and closing images:** Identify what has to move between the two compositions. Describe the route and how the subject settles into the final pose. Two portraits used for identity are separate references, not endpoints.
- **New scene using references:** Assign each supplied asset a specific job. For a clip, decide whether to borrow the camera path, the subject’s performance or the timing of cuts. Keep unrelated details out of the new scene.
- **Edit:** Change something inside an existing clip. Name the target, the interval or region affected and the surrounding action to preserve.
- **Extend:** Add action beyond a clip boundary. Establish which end to extend and what is already true there. Write only the new material.

Infer the task from the request. Ask only when the answer changes the shot. For example, if “use this clip” is ambiguous, clarify whether to borrow its movement, change the footage or continue it. If a reveal depends on a cut, check whether the user needs an uninterrupted take.

### One clip, three different requests

Use a verb that identifies the job and name the source clip, especially when several videos are attached. On ModelArk, wording can determine which task runs.

| User intent | Opening direction |
| --- | --- |
| Borrow the café shot’s camera move | Create a new scene in a florist’s shop. Follow only the café clip’s slow push toward the counter. |
| Change the existing café shot | Edit the café clip. Replace the white cup with a blue one throughout the shot. |
| Add footage after the café shot | Extend the café clip forward. As the server’s hand withdraws, a customer reaches for the cup. |

### Set the time budget

Ask for the available time when a handoff, a cut to music or a spoken exchange depends on it. Confirm the intended last image if it determines the blocking. Otherwise choose the simplest sequence that delivers the brief. When recommending settings, use the shortest length that leaves room for the action and its aftermath. For a long scene, plan the reveal and ending first, then put each setup where the viewer needs it. If the beats crowd each other, drop secondary business or split at a stable handoff.

## Build the prompt

Return only the finished prompt by default. Keep the model name, version, total duration, aspect ratio, resolution and generation controls outside it. Give settings separately only when specified or requested. Replace template slots and omit unused directions.

### One action or a simple change

Use one line by default. Pick one camera idea and end on a visible result. A locked view works well when the action needs to cross the frame.

`[Subject and starting position in the setting and light]. [Action and visible result]. [Framing and camera response]. [Sound tied to the action]. [Final image and hold].`

**Text only, one action**

> In soft window light, a potter lifts a wet blue bowl from a spinning wheel with both hands. Stay close at rim height and tilt up with the bowl until its rim meets her eyeline. The motor winds down. Hold on her eyes following a bead of water down the glaze.

**Supplied opening frame of a potter holding the bowl**

> A bead of water slips down the glaze. She turns the bowl a quarter turn to follow it, then catches the drop with her thumb. Ease closer until the wet thumbprint fills the frame. The wheel hums softly offscreen.

**Supplied opening and closing frames**

> From the opening pose, she steps backward onto the chalk mark and turns toward the window. Track back with her, slowing as her shoulders align with the closing frame. Her sleeve settles against the sill. Hold that composition in quiet room tone.

### Several dependent actions, cuts or timed lines

Use the required multiline format below for complex timed scenes, planned shot sequences or multiple references that change roles across shots. Omit unused lines. Keep a simple untimed action on one line even when it uses several references with fixed roles.

```text
[Continuous take or planned cuts, visual treatment and lighting]
[Reference roles and exclusions if needed]
[Opening framing, positions, prop count and ownership]
[Shot number if cutting] [Start–A] [Action, camera cue, visible result]
[Shot number if cutting] [A–B] [Inherited position, next action and reaction]
[Shot number if cutting] [B–End] [Payoff, final composition and residual motion]
[Sound across the scene, music or silence]
```

- For a fixed timeline, replace placeholders with adjacent ranges covering the selected time. For flexible pacing, use ordered cues such as “on contact” and “once the dust clears.” Keep a total runtime statement out of both.
- Number **shots** when cutting. Give each a framing, action and last image. Mark the cut and carry the previous result into the next view. A new beat within a shot keeps its camera position and motion.
- For **one take**, give the camera a continuous route. If a close detail must lead into a wide reveal, describe what moves away or comes into view. Keep the crucial contact visible before moving on.
- Put synchronized sounds and speech beside the event. Use the last line for the overall mix.

**Text only, continuous take**

```text
One unbroken low sideline view in a floodlit stadium. The keeper crouches on the left, watching the right edge of frame.
0–2s — A ball skims in from the right. She plants her left boot and springs right. Pan with her, keeping the ball and both gloves in view.
2–4s — The ball hits her gloves with a slap. Her elbows fold as she pulls it to her chest and lands on her side.
4–6s — Ease the pan to a stop with her in the center. She slides to a halt, still holding the ball. Loose turf falls around her.
The crowd swells after the catch. No music.
```

**Text only, planned cuts with a handoff**

```text
Two shots in a sunlit bicycle workshop. In a waist-high wide view, Mina stands left of a workbench and Jules stands right. One brass gear rests upright in Mina’s right hand. A red toolbox sits midway between them.
Shot 1, 0–2s — Mina rolls the gear along the bench toward Jules. Pan right on release, keeping the rolling gear low in frame. A faint metallic rattle builds.
2–4s — The gear passes behind the toolbox and emerges on its right at the same speed. Jules tips it flat and pins it under his left palm with a clack. Stop the pan on his hand.
Shot 2, 4–6s — Cut to a medium close-up from the same side with Jules’s face and hand in frame. Jules lifts his left palm, pinches the gear by its rim with that hand and turns it toward the window. One tooth is broken.
6–8s — Jules glances from the broken tooth toward Mina and says quietly, "Found it." Mina stays silent. Shift focus to the missing tooth against the light as his fingers come to rest.
Quiet workshop hum bridges the cut. Keep the words clear above it.
```

## Direct what changes between beats

- **Fast motion:** Show approach, contact, result and recovery. For a dive, the keeper pushes off, meets the ball with both gloves, draws it to her chest and slides to a stop. Keep the gloves and ball visible at contact.
- **Materials:** State what drives the motion and how it dissipates. “The train rushes past. The gust lifts the loose corner of the paper, the mug pins the other end, then the sheet flutters flat.” For a transformation, identify what stays recognizable and what triggers the change.
- **Camera:** Set the opening size, height and subject placement. Tie the move to a visible trigger, follow a specific path and name the stopping mark. In a continuous take, make sure the camera can travel between those positions.
- **Continuity:** Track who holds what, in which hand, where it moved and what changed. Across a cut, start from that state. Across an obstruction, name the exit side, direction and what reappears. Preserve the action axis unless a reversal is intentional.
- **Performance:** Give the actor something to notice before reacting. Show the gaze shift, held breath or change of grip. If a reveal explains the reaction, let the viewer see it first.
- **Sound:** Place the click, splash or scrape at contact. Carry room tone across cuts unless the location changes. Honor requested silence. Leave space around speech.
- **Ending:** Name the last composition, what is still moving and when it settles. For a scene that continues, specify the motion in progress at the boundary instead of forcing a stop.

## Use supplied material precisely

### Map references before writing the action

Use the smallest set that covers the brief. When the platform is unknown, identify assets by plain-language roles. If two assets could control the same feature, resolve which one takes priority before writing. Include only relevant exclusions.

| Input | Decide what to carry over | Example direction |
| --- | --- | --- |
| Portrait or product still | Identity, silhouette, material, printed details | Keep the bottle’s square shoulders and blue label facing the viewer through the turn. |
| Storyboard or rough 3D layout | Positions, scale, sightlines, entrance and exit | Use the gray blocks for counter height and aisle width. Finish the counters in oak. |
| Performance clip | Pose sequence, tempo, contact and recovery | Borrow the landing and two recovery steps. Keep the new camera still. |
| Camera rehearsal | Path, speed changes and stopping mark | Follow the rehearsal’s descent and turn. Replace the stand-in with the bicycle. |
| Recording | Spoken track, voice quality, musical accents or ambience | Use the drum track for timing. Start the turn on the snare hit. |

`Use [asset] for [specific feature] only. Leave out [unwanted feature]. [New setting and action]. [Camera, sound and ending].`

**Supplied portrait and rehearsal clip, new scene**

> The dancer from the portrait follows the footwork in the rehearsal clip on a dark stage. Keep the portrait’s face and coat, leaving its pose behind. Borrow only the steps and rhythm from the clip. Keep the rehearsal room and its camera movement out of the scene. Amber backlight outlines her coat as she turns. Hold a steady wide view through her final step and let the heel tap echo.

**Mixed references, numbered shots on fal**

Assume a bottle photo, a gray camera rehearsal and a percussion track, each first in its media type. The rehearsal applies only to the opening shot.

```text
Two shots in warm side light on a dark oak counter.
@Image1 defines the bottle shape, blue label and silver cap. @Video1 supplies only the opening camera path and speed. @Audio1 supplies the percussion rhythm.
Shot 1 — Follow the descent in @Video1 past a foreground shelf. Reveal the capped bottle standing upright, label toward camera. Stop at label height on the first drum accent.
Shot 2 — Cut on the next accent to a close side view of the same silver cap. A hand twists it free. Keep the bottle upright as a thin curl of vapor rises from the open neck.
Let the seal crack between drum hits. No speech.
```

### Direct dialogue and sound

**Generated dialogue.** Name the speaker, cue the line, put the exact words in straight double quotes and show the response. Give an important line its own beat. For example, `When the latch clicks, Inez turns to Omar and whispers, "Your turn." Omar nods without speaking.`

For two speakers, assign each turn a face, language and cue. Keep the listener’s mouth still until the handoff. Read the lines aloud to check the pauses. Preserve the requested language and wording.

> In a steady two-shot at the station, Ana looks up at the clock and asks in Spanish, "¿Llegamos tarde?" Ben waits for the whistle to fade, then answers in English, "Just in time." Ana exhales and smiles. Keep the platform murmur low under both lines.

**Supplied audio.** Establish whether it supplies dialogue, voice quality, rhythm or ambience. A voice sample alone need not supply the script. When the recording contains the intended dialogue, use it as the sole source of words, timing, voice and delivery. Never quote, transcribe, paraphrase or summarize those words in the prompt, even if a transcript is available.

> In a close view at the kitchen table, Inez lip-syncs the supplied dialogue recording exactly. Use that recording alone for wording, timing, voice and delivery. Add no replacement or extra speech. Omar listens silently. At the final breath, Inez lowers her eyes to the cup. Hold on her face.

If a sample supplies only a voice, identify the new script separately. For example, `Use the sample only for Ana’s voice. As the doors open, Ana says softly, "We made it."` If the original recording must survive unchanged, verify the rendered track and retain the original for the final mix.

### Edit a supplied clip

`Edit [source clip]. Preserve [successful elements]. Change [specific target] during [visible interval]. Keep [state at the end of the edit].`

> Edit the café clip. Keep its camera move, hand motion, reflections and sound. Replace the white cup with a cobalt cup of the same shape wherever it appears. Keep the handle facing the server as the cup passes behind the menu and returns to view.

For a brief correction, bracket the change with visible cues or source timestamps. For example, `Edit the café clip. From 3–5s, remove the reflection of the crew in the window behind the server. Keep the passing bus visible in the glass. Leave the rest of the clip unchanged.`

### Extend a supplied clip

`Extend [source clip] forward from [boundary state and motion]. [First new event and consequence]. [New ending or handoff].`

> Continue the café clip with the cobalt cup already on the counter and the server’s hand withdrawing to the right. Keep the slow forward camera drift and café murmur. A customer slides a coin beside the cup. Stop above the saucer as the coin wobbles flat.

For a backward extension, write the lead-in chronologically and land on the source’s first frame. Match camera speed, gaze, hand position and background sound at the join.

> Extend the café clip backward. Start with an empty counter. The server enters from the left carrying the cobalt cup, lowers it toward the counter and ends with its base just above the wood, matching the opening frame. Keep the forward camera drift and café murmur continuous.

If only a final still is available, use it as a new opening frame. Supply the motion direction and sound in words because the still cannot convey either.

## Fix one failure at a time

Keep successful directions intact. Change the smallest part that explains the miss.

| Failure | Targeted revision |
| --- | --- |
| The impact happens offscreen | Hold the wider framing through contact. |
| A prop changes hands after a cut | Start the new shot with the current holder and hand. |
| The reveal gets lost | Reserve a separate beat for the visible reveal before the reaction. |
| The camera overshoots | Replace “push in” with a stopping mark such as “stop when the dial fills the frame.” |
| The reference background leaks through | Limit that asset to the requested feature and explicitly exclude its setting. |
| A recorded line is spoken twice | Remove the written line and designate the recording as the only speech. |
| A continuation replays the last action | Replace the recap with the first unfinished movement. |
| A short action loops | Shorten the external time allocation if the brief allows. |

## Adapt to the platform when known

Only apply these notes when the tool is known. For standard 2.6 on ModelArk, fal and Runway, plan for automatic duration or 4–30 seconds and 720p, 1080p or 4K where available. ModelArk accepts up to 30 images, 10 videos and 10 audio clips, with separate 30-second totals for video and audio. Check the chosen provider and variant before promising capacity or output options.

In the dancer example, attach the portrait as the appearance reference and the rehearsal clip as the motion reference. Keep the stage, lighting and camera directions in the text. If the tool provides a reference picker, insert the corresponding asset where its role appears. Verify the attachment order before using numbered tags. Keep setup instructions outside the prompt.

- **[BytePlus ModelArk tutorial](https://docs.byteplus.com/en/docs/modelark/seedance-2-6).** Its examples use spaced labels. With one image and one clip, begin with “The dancer from `@Image 1` follows the footwork in `@Video 1` on a dark stage.” For first-frame, paired-frame, edit and extension tasks, use adaptive aspect ratio. For edits, use a 4–30 second source and automatic duration (`-1`). With explicit task selection, pair `edit` with a change verb such as “replace” and `extend` with “extend forward” or “extend backward.” ModelArk excludes Draft for this model.
- **[fal reference API](https://fal.ai/models/bytedance/seedance-2.6/reference-to-video/api).** For the same inputs, begin with “The dancer from `@Image1` follows the footwork in `@Video1` on a dark stage.” Number each media type separately. The reference endpoint defaults to `task=reference`. Select `editing` or `extension` for those jobs, or `auto` for intent detection. Use the [image endpoint](https://fal.ai/models/bytedance/seedance-2.6/image-to-video/api) for a starting frame and optional ending frame, or the [text endpoint](https://fal.ai/models/bytedance/seedance-2.6/text-to-video/api) for text alone.
- **[Runway editor](https://help.runwayml.com/hc/en-us/articles/58708917159315-Creating-videos-with-Seedance-2-6).** Choose References for the dancer example or text alone. Choose Keyframes to connect opening and closing images. Choose Edit to change a clip or Extend to continue it. Extend returns only the new footage. Budget time for the added material and join it to the source afterward. Runway lists no Draft mode.
- **[Higgsfield launch guide](https://higgsfield.ai/blog/seedance-2-6-on-higgsfield).** Upload the portrait and rehearsal clip, then use `@` in the editor to tag each where it appears. Use the labels the editor supplies.
- **[Dreamina interface](https://dreamina.capcut.com/seedance/seedance-2-6).** Dreamina advertises a Draft preview. Check that the selected interface offers it before recommending a preview.

## Check the result

- Does the opening verb match the intended job and identify the correct source?
- Does every asset exist, with labels matching upload order and a clear role in the right shot?
- Can the viewer see the cause before the reaction? Trace each hand, moving object and camera position across cuts and obstructions.
- Do timed beats fit the available time, including pauses, contact sounds and the final hold?
- Does each speaker have one source of words? Remove any transcription of supplied dialogue.
- Does the last frame match the requested landing or continuation point?
- Remove unused template fields, setup instructions and generation settings. Keep only the shot timing required by the selected format.
