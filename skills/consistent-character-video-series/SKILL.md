# Consistent Character Video Series

## Lock the characters before generating

- Build a character lock sheet in the workspace before the first episode. Record each character face, hair, distinctive markers, clothing palette and forbidden changes.

- Use a clean 3-4 panel character sheet on seamless neutral mid-grey, one job per panel: face close-up, true 90-degree profile, front outfit view and rear outfit view with the head cropped out of the outfit panels so no small conflicting face exists. No cluttered sheet of many small faces, expression grids, swatches or labels on white; dramatic backgrounds and lighting in a reference get copied into later shots.

- Keep distinctive markers assigned to exactly one character. Check every prompt and generated frame so a marker never transfers to another character.

- Save close-up and full-body reference images for every recurring character. Upload all of them with every generation.

- Open every generation prompt with an instruction to use the attached references exactly and not alter face, hair or distinctive markers. Paste a frozen identity-lock text block verbatim in every prompt; only action and camera change.

- Reuse the same seed or saved character where the generation tool supports it. Change one variable per video, usually place, outfit or action. A seed fixes starting noise, not identity across scenes.

## Lock the location and direct the shot

- Make a location sheet per recurring place instead of describing it in words: wide establishing view empty of people, a second angle about 90 degrees away, a close-up of one landmark, 3-5 anchor objects maximum, and one light-direction line repeated verbatim in every prompt. One sheet per place, not per scene; upgrade it with the best real frame generated.

- Direct every shot physically: shot size and angle, one action, one camera movement with speed, lens in mm with f-stop and depth of field, key/fill/rim light with source and direction, one film stock and one grade, aspect ratio and fps. Ban empty adjectives such as cinematic, epic, beautiful lighting, 8K and HDR.

- Storyboard stills for every shot and an animatic on real timings before generating video. Test the hardest shot first. Keep clips short (3-6 seconds, 8-10 for stable dialogue) even when the tool allows longer.

- Image-to-video is the default: the approved still decides identity, wardrobe, place and framing, and the video prompt describes motion and camera only. Never ask the model to render exact text or logos; add them in the edit.

## Generate a fixed first frame first

- Generate and approve a still first frame with the locked references before animating video. Reject the frame when face, hair, markers or body proportions drift.

- Animate only from the approved first frame. Do not regenerate the character from text alone for later shots in the same episode.

- Keep the opening hook in the first three seconds. Put a slogan or sign-off in the bio or description unless the user asks for it in the episode.

- Script one speaker per shot. Prefer a single narrator voiceover with synced on-screen captions and silent companions over two generated voices in one clip.

- Do not lay external audio over a clip whose lips already move. Choose voiceover captions or generated lip movement for a shot, never both.

## Check quality before publishing

- Inspect the first frame and representative frames before publishing. Reject and regenerate when a face, marker, hair colour, landmark or hands are distorted or wrong.

- Verify duration, aspect ratio, audio clarity and caption timing against the script. Confirm the landmark in the background is recognizable and not deformed.

- Enable the platform AI generated content label on every generated video.

- Publish only the exact approved version. When a check fails or a tool fails repeatedly, stop, report the failure and do not publish an unchecked video.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When a face drifts, return to the approved still and animate that frame instead of prompting a new character.

- When two voices overlap, cut to one voiceover line with captions and let the other character react silently.

- When a daily generation limit blocks animation, finish the approved still, script and caption, then schedule the animation instead of lowering the lock.
