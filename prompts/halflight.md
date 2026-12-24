# Halflight: your mouse is the sword

By [JasonMich](https://x.com/JasonMichalas) · [View on X](https://x.com/JasonMichalas/status/2135128261785006178) · [Play](https://jasonmichalas.github.io/halflight/) · posted Dec 21, 2026

**[Watch the video and copy the prompt on agentplugins.pro →](https://agentplugins.pro/ai-games/claude-opus-5-6/halflight/?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-opus-5.6-games)**

## Prompt

Copied word for word from [where the creator shared it](https://github.com/JasonMichalas/halflight/blob/1a542a3081e6e53a2cc117afa6e2f0719c335e11/PROMPT.md). It belongs to JasonMich.

```text
## Build a playable sword duel above the Glass Sea

Make an original Three.js fighting game with the immediacy of an arcade cabinet. Two masked sword fighters meet in ankle-deep water under a solar eclipse. You can draw the sword moves with your mouse. A friend opening the link can watch a full minute of combat, click during an exchange and take over the blue fighter right there.

Start on the real arena. Frame two distinct silhouettes with their swords nearly touching. The first input must feel responsive. Spend the visual budget on this single place, the close-up armor and the way the two people move around one another.

### Give the arena a sense of distance

Build in true 3D with a side-on fighting plane. Put black volcanic crags and warm stone lanterns at the wings. Beyond the fighters, place a vermilion gate, gold-tipped temple roofs and successive tiers of buildings emerging from the haze. Add ropes, hanging ornaments, weathered timber, worn edges, stone platforms and pools of amber light. Leave an open strip at shoulder height where the sword silhouettes cross.

Hang a black sun over the far gate. Catch one edge of it with a gold rim. A broken orbital arc and suspended stones behind the temple should give the sky enormous scale. Let distant pieces drift independently. Carry the arena through three lighting states over a match, from gold to violet to red.

Use a mirrored camera for the flooded floor. Distort the reflections gently with moving normals and expanding rings where feet land. Let reflected gold stretch toward the camera. Keep the two fighters grounded with contact shadows and footprints in the water. Use a dark, detailed rock surface, smooth lacquer and clean highlights along sharpened steel. Keep sparks brief enough to see the follow-through.

### Build the fighters from the boots up

Kael wears deep indigo armor with a cyan scarf and gold crest. Ren wears ivory plates, a broad conical hat and a scarlet scarf. Give each a different silhouette in a solid black thumbnail. Build layered shoulder guards, individual lacquer plates, rows of brass fasteners, a wrapped waist, a mask, articulated wrists, shin guards, split boots and a sword with an inset luminous edge. Cloth should lag behind acceleration, catch up and settle as the torso changes direction.

Use an articulated rig. Plant the supporting foot during a strike. Lead with the hips, let the shoulders follow, and let the blade finish the arc. Bend knees and ankles on touchdown. Counter-rotate the chest in a kick and leave the support hand loose enough to balance it. Use inverse kinematics to place a hand on a moving collar, both hands on their hilts and a boot against a moving torso.

Give the fighters an attack, contact, recovery and return path for every move. Blend from the pose they actually occupy. Preserve momentum after an impact. Chase a thrown rival, duck a thrust, vault a projectile, or strike as the rival comes down. A player who connects should be able to chain into a different strike before returning to neutral. A missed attack gives the other fighter time to punish it.

### Make drawing the moves part of the fight

Track the sword angle with the free pointer. Record a stroke while the left button is down and commit it on release. Show a short-lived trace. Resample the path and judge directions, closure, corners and curvature relative to stroke size. A slightly shaky triangle should still produce a triangle attack. Distinguish an open half-moon from a closed circle. Keep the recognition deterministic.

| Gesture | Result |
| --- | --- |
| Click | Quick cut |
| Up, down, right or left | Rising cut, heavy cleave, thrust or retreating slash |
| Up then down | Moon Drop, a leaping overhead cut |
| Down then up | Tide Reversal, a low dip into a counter |
| Left then right | The chosen fighter’s signature |
| Triangle | Triad, three linked cuts |
| Circle | Solar Spin, a full turning attack |
| Square | Iron Gate, a short guard that leads into a heavy counter |
| Half-moon | Moon Arc, a rising spin |
| Draw a Z | Nightfall, a hidden two-hit technique |
| Right click | Guard. Time it just before contact and click to riposte |

Use A and D to move. Tap W twice for an air jump. Hold S to crouch and click low to sweep. Space dashes, E plants a heel strike and C commits to a flipping kick. Y sends an ice lance and 6 sends a fire lance. Make ice interrupt movement and fire knock the opponent back. A timed guard can send a lance back once. Opposing lances collide in a burst of steam.

### Make the rival worth fighting

Give both sides 200 HP. Fight best of three with 60 seconds of fight time per round. Let the computer read repeated patterns, guard, retreat, use its reach, intercept jumps, close distance and occasionally make a mistake. Give it reaction time. Keep movement and defense readable so the player can learn what went wrong.

Offer twelve fighters. Pair each with a portrait, a distinctive palette, a signature technique and individual speed, strength and reach. Include Kael, Ren, Sora, Goro, Mika, Rin, Yuna, Daigo, Nami, Taro, Kiri and Aoi. Make a choice between quick combinations, heavy guard breaks, long thrusts and aerial attacks meaningful.

### Stage six powers in the live arena

Three clean hits fill three gold bars. At close range either fighter can spend them on a power. Lock both actors into the same short sequence. Use one continuous camera path that follows the contact point and blends back into the duel. Ease briefly into slow motion just before the decisive hit. Give the next movement a clear direction before the effect fades.

- **F · Crown Breaker** — Spring off a bent knee and lift the blade, then drive a heavy strike down on the helmet.
- **G · Sky Bind** — Bring a second sword up across the rival’s collar. Hold both blades against opposite sides through a shared ascent, separate them, then release the rival into a tumbling throw. Keep hands and hilts connected.
- **R · Falling Star** — Carry a forward somersault through the apex into a diving sword cut. Catch the reflection on landing.
- **Z · Breakaway** — Grip the collar, lift the rival, draw up a knee and release the grip as the boot drives into the stomach. Send the rival skidding across the arena. The attacker should follow through into pursuit.
- **4 · Heartstrike** — Send both fighters into the air through a rotating golden mechanism and a cloud of stone fragments. Wind up during descent. Plant the front foot and thrust through the rival’s breastplate. Show the tip emerging before the armor comes apart.
- **5 · Blade Bloom** — Form a wheel of swords behind the rival. Send the blades inward in sequence and finish with one emphatic hit.

On a knockout, sample the actual fighter’s animated pose and armor colors. Break the silhouette into hundreds of pieces. Let metal, lacquer and glowing fragments scatter, bounce and settle on the water. Keep it stylized and bloodless. Reset every fragment and restore both fighters at the next round.

### Direct one continuous 60-second fight

Make a Watch 60s button that drives both fighters through the same simulation used in Duel. Write a deterministic timeline of inputs. Resolve damage, charge, parries, misses and projectile collisions through the game rules. Allow the viewer to take over between powers.

| Time | Choreography |
| --- | --- |
| 0–7 s | Open with a sword clash, a projectile collision and fast combinations. Kael catches Ren and launches him with Breakaway. |
| 7–14 s | Chase immediately. Ren catches the diving counter with Sky Bind and sends Kael tumbling. |
| 14–23 s | Crown Breaker, a jump, a parry and a reversal. Ren surrounds Kael with Blade Bloom. |
| 23–35 s | Trade projectiles, sweeps and spinning attacks across the floor. Turn a blocked strike into a counter. |
| 35–45 s | Ren dives with Falling Star. Kael recovers, fires ice and has to defend against his own reflected shot. |
| 45–55 s | Clash in the air. Let Kael survive a thrust with one hit point. Use a double jump and a descending kick to start the comeback. |
| 55–60 s | Finish with Heartstrike. Give the blade a clear silhouette through the armor, then follow the pieces down and let the surviving fighter settle into stance. |

### Polish and verify

Keep the HUD along the top edge. Use mirrored portraits, gold outlines, turquoise and vermilion health bars, round diamonds, three charge marks and a central timer. Make calls brief. Keep the faces and impact point clear of the HUD, especially at the top of a jump.

Layer a driving battle score with short blade swishes, low percussion, cloth, sparks, water and distinct ice and fire sounds. Let the music dip under the major hits and rise with the recovery. Use an original or properly licensed track and include credits.

Run combat at 120 fixed simulation steps per second. Interpolate or ease the camera without coupling input to frame rate. Prewarm the uncommon materials before combat. Use instancing for fragments and pool frequently reused effects. Test gesture recognition, all twelve signatures, double jumps, blocks, projectile returns, the six powers and a complete knockout followed by a fresh round.

Deliver an editable project, a browser build and an offline build. Capture a separate 3840 × 2160 master at 60 fps with stereo audio. Advance exactly two simulation steps per frame. Check all 3,600 frame timestamps and review the fastest exchanges under low-bitrate 400p and 720p compression. Keep the master intact.
```

[All games in this collection](../README.md)
