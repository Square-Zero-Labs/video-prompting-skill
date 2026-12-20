# Seedance 2.6 prompting

Write the prompt from the brief and the assets actually supplied. Start by identifying the moment the viewer must see. Work backward from that moment to decide what needs to be in frame before it happens.

## Choose the task

- **No assets:** Write a complete text-to-video prompt, even for a complex sequence. Supply the setting, subjects, light, action, framing, sound and ending in words. Do not ask for references or imply that any exist.
- **Opening image:** Start with the first movement from the pictured pose. Keep identity, wardrobe, light and composition consistent unless the brief changes them. Skip a recap of the image.
- **Opening and closing images:** Identify what has to move between the two compositions. Describe the route and how the subject settles into the final pose. Two portraits used for identity are separate references, not endpoints.
- **New scene using references:** Assign each supplied asset a specific job. For a clip, decide whether to borrow the camera path, the subject’s performance or the timing of cuts. Keep unrelated details out of the new scene.
- **Edit:** Change something inside an existing clip. Name the target, the interval or region affected and the surrounding action to preserve.
- **Extend:** Add action beyond a clip boundary. Establish which end to extend and what is already true there. Write only the new material.

Infer the task from the request. Ask only when the answer changes the shot. For example, if “use this clip” is ambiguous, clarify whether to borrow its movement, change the footage or continue it. If a reveal depends on a cut, check whether the user needs an uninterrupted take.

## Decide how much structure to use

Return only the finished prompt by default. Keep the model name, version, total duration, aspect ratio, resolution and generation controls outside it. Give settings separately only when specified or requested. Replace template slots and omit unused directions.

### One action or a simple change

Use one line by default. Pick one camera idea and end on a visible result. A locked view works well when the action needs to cross the frame.

`[Subject and starting position in the setting and light]. [Action and visible result]. [Framing and camera response]. [Sound tied to the action]. [Final image and hold].`

**Text only, one action**

> In soft window light, a potter lifts a wet blue bowl from a spinning wheel with both hands. Stay close at rim height and tilt up with the bowl until its rim meets her eyeline. The motor winds down. Hold on her eyes following a bead of water down the glaze.

**Supplied opening and closing frames**

> From the opening pose, she steps backward onto the chalk mark and turns toward the window. Track back with her, slowing as her shoulders align with the closing frame. Her sleeve settles against the sill. Hold that composition in quiet room tone.

### Several dependent actions, cuts or timed lines

For a complex timed scene, use the following required multiline structure. Put each beat on its own line. The line breaks organize the directions. Only an explicit cut changes the shot.

```text
[Continuous take or planned cuts]. [Initial framing, light, positions, object count and ownership].
[Start–A] [First movement, camera trigger and contact].
[A–B] [Result inherited from contact, sound and visible response].
[B–End] [Payoff, camera stop, residual motion and final hold].
```

Use approximate adjacent beat ranges across the externally selected time. Add or remove beats to fit the action. If timing is unknown, use First, Then and Finally unless a fixed cue or spoken line requires a time budget. Ask for that budget only when it affects the plan. Keep a simple untimed sequence on one line.

**Text only, planned cuts with a handoff**

```text
Two shots in a sunlit bicycle workshop. In a waist-high wide view, Mina stands left of a workbench and Jules stands right. One brass gear rests upright in Mina’s right hand. A red toolbox sits midway between them.
0–2s — Mina rolls the gear along the bench toward Jules. Pan right on release, keeping the rolling gear low in frame. A faint metallic rattle builds.
2–4s — The gear passes behind the toolbox and emerges on its right at the same speed. Jules traps it under his left palm with a clack. Stop the pan on his hand.
4–6s — Cut closer from the same side. Jules lifts his left palm, pinches the stopped gear with that hand and turns it toward the window. One tooth is broken.
6–8s — Jules glances from the broken tooth toward Mina and says quietly, "Found it." Mina stays silent. Hold on the missing tooth against the light as his fingers come to rest.
```

## Direct what changes between beats

- **Fast motion:** Show approach, contact, result and recovery. For a dive, the keeper pushes off, meets the ball with both gloves, draws it to her chest and slides to a stop. Keep the gloves and ball visible at contact.
- **Camera:** Set the opening size, height and subject placement. Tie the move to a visible trigger, follow a specific path and name the stopping mark. In a continuous take, make sure the camera can travel between those positions.
- **Continuity:** Track who holds what, in which hand, where it moved and what changed. Across a cut, start from that state. Across an obstruction, name the exit side, direction and what reappears. Preserve the action axis unless a reversal is intentional.
- **Performance:** Give the actor something to notice before reacting. Show the gaze shift, held breath or change of grip. If a reveal explains the reaction, let the viewer see it first.
- **Sound:** Place the click, splash or scrape at contact. Carry room tone across cuts unless the location changes. Honor requested silence. Leave space around speech.
- **Ending:** Name the last composition, what is still moving and when it settles. For a scene that continues, specify the motion in progress at the boundary instead of forcing a stop.

## Use supplied material precisely

When the platform is unknown, identify assets by plain-language roles. If two assets could control the same feature, resolve which one takes priority before writing. Include only relevant exclusions.

`Use [asset] for [specific feature] only. Leave out [unwanted feature]. [New setting and action]. [Camera, sound and ending].`

**Supplied portrait and rehearsal clip, new scene**

> The dancer from the portrait follows the footwork in the rehearsal clip on a dark stage. Keep the portrait’s face and coat, leaving its pose behind. Borrow only the steps and rhythm from the clip. Keep the rehearsal room and its camera movement out of the scene. Amber backlight outlines her coat as she turns. Hold a steady wide view through her final step and let the heel tap echo.

**Generated dialogue:** Name the speaker, cue the line, put the exact words in straight double quotes and show the response. Give an important line its own beat. For example, `When the latch clicks, Inez turns to Omar and whispers, "Your turn." Omar nods without speaking.`

**Supplied audio:** Establish whether it supplies dialogue, voice quality, rhythm or ambience. A voice sample alone need not supply the script. When the recording contains the intended dialogue, use it as the sole source of words, timing, voice and delivery. Never quote, transcribe, paraphrase or summarize those words in the prompt, even if a transcript is available.

> In a close view at the kitchen table, Inez lip-syncs the supplied dialogue recording exactly. Use that recording alone for wording, timing, voice and delivery. Add no replacement or extra speech. Omar listens silently. At the final breath, Inez lowers her eyes to the cup. Hold on her face.

**Edit a supplied clip**

`Preserve [successful elements]. Change [specific target] during [visible interval]. Keep [state at the end of the edit].`

> Keep the café clip’s camera move, hand motion, reflections and sound. Replace the white cup with a cobalt cup of the same shape wherever it appears. Keep the handle facing the server as the cup passes behind the menu and returns to view.

**Extend a supplied clip**

`Continue from [boundary state and motion]. [First new event and consequence]. [New ending or handoff].`

> Continue the café clip with the cobalt cup already on the counter and the server’s hand withdrawing to the right. Keep the slow forward camera drift and café murmur. A customer slides a coin beside the cup. Stop above the saucer as the coin wobbles flat.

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

Before returning the prompt, trace each action from its starting state to the final frame. Check that every referenced asset exists, each sound has a source and each speaker has only one source of words.

## Adapt to the platform when known

Only apply these notes when the tool is known. In the dancer example, attach the portrait as the appearance reference and the rehearsal clip as the motion reference. Keep the stage, lighting and camera directions in the text. If the tool provides a reference picker, insert the corresponding asset where its role appears. Verify the attachment order before using numbered tags. Keep setup instructions outside the prompt.

- **[BytePlus ModelArk tutorial](https://docs.byteplus.com/en/docs/modelark/seedance-2-6).** Its examples use spaced labels. With one image and one clip, begin with “The dancer from `@Image 1` follows the footwork in `@Video 1` on a dark stage.” ModelArk excludes Draft for this model.
- **[fal reference API](https://fal.ai/models/bytedance/seedance-2.6/reference-to-video/api).** For the same inputs, begin with “The dancer from `@Image1` follows the footwork in `@Video1` on a dark stage.” Number each media type separately. Use the [image endpoint](https://fal.ai/models/bytedance/seedance-2.6/image-to-video/api) for a starting frame and optional ending frame, or the [text endpoint](https://fal.ai/models/bytedance/seedance-2.6/text-to-video/api) for text alone.
- **[Runway editor](https://help.runwayml.com/hc/en-us/articles/58708917159315-Creating-videos-with-Seedance-2-6).** Choose References for the dancer example or text alone. Choose Keyframes to connect opening and closing images. Choose Edit to change a clip or Extend to continue it. Runway lists no Draft mode.
- **[Higgsfield launch guide](https://higgsfield.ai/blog/seedance-2-6-on-higgsfield).** Upload the portrait and rehearsal clip, then use `@` in the editor to tag each where it appears. Use the labels the editor supplies.
- **[Dreamina interface](https://dreamina.capcut.com/seedance/seedance-2-6).** Dreamina advertises a Draft preview. Check that the selected interface offers it before recommending a preview.
