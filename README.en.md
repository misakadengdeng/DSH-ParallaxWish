# ParallaxWish · 0.5.0-beta.1

*Make a wish. Let AI figure out the details.*

[中文 and full JSON example](README.md) · [Test scope](TESTING.md)

Clarify an expressed goal through a concrete example. The main agent proposes alternatives and does the work. ParallaxWish asks at most once per user message and returns a scoped, revisable requirement snapshot. Discovering opportunities in source material belongs to Latent. A choice never grants permission to act.

## Install, upgrade and roll back

Download **ParallaxWish-0.5.0-beta.1.zip** from the [official prerelease](https://github.com/misakadengdeng/DSH-ParallaxWish/releases/tag/v0.5.0-beta.1) and verify it against `SHA256SUMS`. The package and configuration key remain `dsh-parallax` for compatibility. Existing settings and data need no migration.

1. Keep your previous folder and settings, record any temporary choices you need and disable the previous instance. In-memory decisions end on restart.
2. Extract the ZIP. In DSH Desktop, use **Plugins → Add plugin** and select the `dsh-parallax` folder containing `package.json` and `cordis.patch.yml`. Enable ParallaxWish, restart and check for `parallax_review`.
3. To roll back, disable this version and select your backup folder or the extracted [0.4.0-alpha.2 package](https://github.com/misakadengdeng/DSH-ParallaxWish/releases/tag/v0.4.0-alpha.2). Restart and check the tool list.

No new runtime dependencies or API keys. Requires tools, userQuestions and systemPrompt. Node 20, 22 and 24 were tested for plugin logic. Official DSH 0.3.0-rc.1 and rc.4 services ran on Node 24 with scripted answers. Desktop installation and live model behavior remain unverified.

## Usage

Ask to organize photos. Choose all three family photos, then group by location. Change one choice, withdraw it on a revision card or defer. Custom text such as “colors from the first, layout from the second” stays pending until the agent shows a combined option and you select it. Open demo.html for a standalone preview.

Set guide to false for no system guidance, continuity to false for single turns only, timeoutMs to a positive millisecond limit (default 120000). Decisions stay in the same session object, up to four tasks and eight dimensions per task. Labels over 80 UTF-16 units cannot be saved. Replacing a decision retires its previous value even on save failure. Canceling or deferring a comparison leaves it intact.

## Integration

Pass one payload JSON string. See example.json for legacy syntax and README.md for v2. Use stable plan and option IDs in v2. Send the full matrix each time, adjusting zero-based outcomes when reordering. Start with flow.action=start. Continue with action=continue, taskId and baseRev from continuity.rev. Add revise with the case ID to change or withdraw a choice. Close with flow alone containing action=close and taskId. Restore missing mappings on needMapping. Reconfirm changed semantics. Discard stale revisions. Use dependsOn for case dependencies and parts for visible combined features. Never synthesize a reply.

Inspect snapshot.requirements, open, relations and assumptions. Only native selections become confirmed. Numeric conflict detection is limited to explicit Chinese count labels for the same subject and unit. A limited candidate catalog cannot establish a logical contradiction. All tool results carry authorized=false. Checks default to unknown with manual instructions. Only a trusted synchronous host callback resolveEvidence(taskId,rev,id) may supply an independently observed, complete, artifact-bound exact value. No model evidence is accepted. See TESTING.md for development checks. MIT.
