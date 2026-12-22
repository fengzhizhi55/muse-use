# Web Game Development

Use this for browser games and 3D web scenes for feng: the AI 全家桶办公室 (three.js office), Shadow Slip and similar stealth or 2D web games, and new playable web toys. Adapted from gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0), rewritten for these projects; do not install or run anything from that repo.

## Keep the user's characters original

- Apply the original-media rule in every scene: feng's characters stay cut-out sprites from his original images, camera-facing billboards with a ground shadow, animated by bobbing, sway, tilt and scale. Never redraw them, regenerate them, or rebuild them as blocky 3D models, however good the 3D scene around them gets.

- In the office, feng is the boss and the six AIs are employees with first-floor desks. Keep that layout and hierarchy in any scene change, and keep the original sprite assets byte-identical when integrating a version that came back from another tool.

- Check each cut-out on a plain background before installing it, and compare a screenshot of the finished scene against the originals before presenting it.

## Set up a three.js scene that cannot silently go black

- Read the three.js version already in the project and keep it. Addons, defaults and deprecations move every release, so check the installed version before copying any pattern from memory or a tutorial.

- Prove the pipeline with an unlit material first. When a mesh is missing or black, swap in `MeshNormalMaterial`: if it shows, the problem is lights or materials; if it does not, the problem is camera position, scale or loading. Fix that order instead of guessing.

- Cap the pixel ratio around 1.25 to 1.5 as a starting budget. A ratio of 2 draws four times the pixels of 1, which is how a scene gets slow and hot on phones and HiDPI screens while looking fine on a desktop.

- Drive everything from one render loop with a clamped delta (never negative, never huge after a hidden tab returns), and keep game or scene state in plain objects copied onto meshes each frame. State stays saveable and testable without a GPU, and meshes stay a view.

- Handle resize completely: camera aspect, projection matrix update, and renderer size together. Resizing only the renderer is what stretches the view.

- Stay on the WebGL renderer unless the project truly needs WebGPU features. Custom shaders and post-processing passes do not carry over, so switching renderers is a port, not a toggle.

## Light and shade the office without washing it out

- Default to `MeshStandardMaterial` for furniture and room surfaces. Use unlit materials for sprites, UI-like elements and flat colour, so character sprites keep their original colours regardless of scene lighting.

- Light with a hemisphere or environment fill plus one directional key light. Lighting has been physically based since r155, so intensities from older tutorials render far too dark; start the key around 2 to 3 and judge from a screenshot.

- Turn shadows on in all three places or none appear: the renderer, the light, and each mesh's cast/receive flags. Fit the directional light's shadow camera to the room instead of covering a huge area, which spreads the same shadow map thin and makes shadows blocky. Tune bias and normalBias when shadows show acne or float.

- Tag colour textures as sRGB and leave data maps (normal, roughness, metalness) linear. Washed-out or too-bright colours usually mean a colour texture was loaded without its colour space.

- Keep one shadow-casting directional light and fake the rest. Point-light shadows re-render the scene six times each and tank the frame rate on a phone.

- Pick one tone mapping curve and keep it. If post-processing is added and the image goes dark and untoned, the chain is missing its output pass; finish the chain properly instead of cranking light intensities to compensate.

## Structure a 2D stealth game so restart is just new state

- Keep rules out of scenes and drawing code. Guard patrols, vision-cone detection, alert levels, keycard and exit state live in plain modules with no engine import; the scene reads that state, draws it, and sends input actions back. Rules then run in plain tests without a browser.

- One scene per screen with a unique key: boot/menu, play, HUD, game over. Reset all run state when a scene starts, because scene instances are reused and constructor-set fields leak across restarts.

- Queue every asset in preload and check the console for 404s. An asset missing in create was not queued or has the wrong key, and the placeholder texture is the tell.

- Run the HUD as a parallel scene launched alongside play, not started over it, and guard against launching it twice. Seed shared values before the HUD subscribes, render the current value when the HUD opens, and remove listeners on shutdown so they do not stack up on every restart.

- Treat vision cones as rules, not decoration: detection range, cone angle, line-of-sight blocking by walls and cover, and alert build-up/decay belong in the rules module with numbers that can be tuned per level. Draw the cone from the same numbers the rules use, so what the player sees is what can catch them.

- Make failure cheap and retry instant. A caught player should be back at the interesting part in one tap, with score, alert and guard state fully reset; test restart twice in a row, not once.

## Playtest on the device the user actually uses

- Prove a short player journey in the running build with real inputs: an observable before, an input, an observable after. For Shadow Slip that is entering a vision cone and watching alert rise, breaking line of sight and watching it fall, picking up the keycard, reaching the exit, getting caught, and restarting in the same tab.

- Never mutate game state to force a pass, and never claim a playtest that could not be performed. A canvas element appearing is not proof the game is ready, and a passing state assertion is not proof anything rendered; inspect screenshots of opening, active play and outcome.

- Check the whole viewport, not just the canvas: controls covering the player, clipped text, layout jumps. Test a phone in both orientations and a short laptop window, and confirm cues are readable and controls reachable with thumbs.

- Test touch as touch, not as clicks: tap targets sized for fingers, drag and hold gestures, multi-touch where the game needs it, and no hover-only affordances. Use the on-screen canvas rectangle for coordinates, since the drawing buffer can be much larger than the displayed size on high-DPI screens.

- Resize and rotate mid-game and confirm the view, controls and HUD survive. Background the tab and return, and confirm the simulation does not jump or freeze.

- Read page exceptions, console errors and failed requests, and check they agree with what the screenshots show. Report the first failed interaction with reproduction steps instead of a vague "it broke".

- Keep test saves and test data isolated from the user's real progress, and keep any debug hooks out of the build handed to the user.

## Iterate in bounded passes, then hand over a tested build

- Build the smallest playable version first, play it like a newcomer through ordinary controls, and only then polish. Look for the first hesitation, the misleading hint, and the cheap trick that wins every time.

- Work in passes: one change, replayed. A discarded pass still counts. Default to a small budget (about 3 passes for a quick toy, up to 8 for a fuller game) and state the budget before starting. Any limit feng sets on passes, time or cost overrides the default, and long autonomous runs happen only when he explicitly asks for one with a limit attached.

- Fix broken play and lost progress before pursuing prettier ideas. Replay the same route and a different one after each change; if a pass made things worse, restore just that change and replay the good version.

- Keep the existing project's engine, version, style, saves and scope when improving a game. Play the current build before editing it, and preserve feng's work and assets through every pass.

- Hand over only after launching the actual deliverable from a clean start and checking controls, outcome, restart and presentation at play size. Lead with the link or file, the goal and controls, one useful before/after finding, what was tested, passes used, and any real gaps such as desktop rendering that could not be screenshot-verified here.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
