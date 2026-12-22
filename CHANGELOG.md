# Changelog

## 1.25.0 (2026-11-27)
- `window.stImageAutoGen`: `drawMessage(index)` draws the picture tags of any reply (not only the last), `state(index)` says drawing / failed / idle / done, `isChatDisabled()`, `setChatDisabled(bool)`. Used by FF4 VIR's picture placeholders.
- A failed draw is counted and reported ("1 of 2 pictures drawn, 1 failed") instead of "N images generated successfully", and it is forgotten by the tracker, so a retry really draws it again.
- Pictures switched off for the chat ("Disable for THIS chat only") is said out loud when FF4 VIR has placed picture prompts; before, nothing was drawn and nothing was shown.
- A picture's slot number is its position among the pictures of the reply, so a picture added later (second request-2 run, retry) no longer takes the number of the first one.
- The prompt text is sent to drawing unchanged, as before.

## 1.24.0 (2026-11-26)
- FF4 VIR two-request mode: picture tags that VIR places into a finished reply (event `ff4-vir:pics-placed`) are drawn like tags that arrived with the reply. The prompt text is not touched.
- In that mode the newest reply's full picture prompts are not put back into the outgoing prompt (the story request carries bare `<pic>` markers only).

## 1.23.0 (2026-11-11)

Edit nothing: the picture prompt the AI wrote is sent to the image model as written (trimmed), unless you switch an edit on.

- **Eleven switches**, one per edit, all off by default, in a new group in the panel: remove URLs (`urls`), remove (word:1.2) weights (`weights`), remove generation settings (`genParams`), double quotes to single quotes (`quotes`), strip no/without phrases, Anima profile only (`negations`), rewrite makeup wear words (`makeup`), remove duplicate/extra-people words (`artifactWords`), strip leading labels (`fieldLabels`), cut over-long prompts at the profile cap (`lengthCap`), rewrite the people-count sentence (`peopleCount`), append the no-text ending, Krea2 profile only (`noTextCloser`). The punctuation and whitespace tidy runs only when one of the switched-on edits changed the text.
- The old `sanitizePrompts` and `fixMakeupWords` settings are no longer read.
- **Look lock default is now off**: it runs only when `lookLock` is true. The checkbox and its logic are unchanged.
- **Migration**: once per install (`editNothingV1Applied`) every switch and the look lock are set to off.
- **Inline viewer**: re-rendering an image applied the look lock without checking the setting; it now applies it only when the look lock is on.
- Chat-side tag escaping is not changed (it never reaches the image model).

## 1.22.1 (2026-11-07)

- **Look lock checkbox** in the panel. The look lock (on unless switched off) is the one place the AI's picture prompt is rewritten: each "Name is ..." sentence is replaced with the stored VIR row and a "Name's hair is ..." line is added (356 of 438 pictures over three days). Off: the prompt goes to the image model exactly as the AI wrote it, and "Stream draft" loses nothing, since nothing reads the VIR rows at draw time. The Draw Mode help no longer claims the prompt is never rewritten.

## 1.22.0 (2026-11-05)

Picture consistency. The extension never rewrites the model's picture prompt; these changes are about WHEN a picture is drawn and WITH WHAT generation parameters.

- **Draw mode "VIR first"** (default): pictures are drawn after the reply ends AND after FF4 VIR (6.9.0+) reports that it stored this reply's ```vir packet (event `ff4-vir:parsed`), with a timeout (default 10 s, then it draws anyway). Before, a picture started mid-stream, so a character's first picture was drawn before its create packet existed (Vernya elf chat: picture 1 differed from pictures 2-12), and a clothing change of the beat was not stored yet. ST fires the events in a different order with and without streaming; the gate handles both. "Stream draft" keeps the old mid-stream behaviour. A greeting or a recovery pass after a reload does not wait.
- **Seed policy**: `seed=` is passed to `/sd` per picture. "One seed per chat" (default, stored in the chat's metadata, editable and re-rollable in the panel), "per chat and person in frame", "random", or "workflow's own seed". The ComfyUI workflow needs `"seed": "%seed%"`; the three live workflows were updated with it.
- **One canvas per shot class** (default on): closeup/square draw on the portrait canvas, landscape on the scene canvas, so the same framing gets the same noise; a fixed seed on a different canvas size is a different face.
- Per picture, the exact text sent and the seed used are stored on the message (`extra.inlineImageEffective`, `extra.inlineImageSeeds`); the last pic audit records the gate result (`virGate`).
- The profile also follows the preset name seen at every generation start (PRESET_CHANGED was not delivered after a `/preset` slash command).
- API: `window.stImageAutoGenWaitForVir`, `stImageAutoGenResolveSeed`, `stImageAutoGenChatSeed`.

## 1.21.1 (2026-11-05)

- The profile also follows the current preset once at module activation: with lazy extension loading the module can activate after `APP_READY` and after a preset change, and both hooks were missed (the profile stayed Krea2 under an Anima preset while FF4 VIR, loaded earlier, had followed).

## 1.21.0 (2026-11-05)

- The image profile follows the chat-completion preset's name: a preset with "Anima" in its name selects the Anima profile, one with "Krea" the Krea2 profile, on every preset change and once at boot (`followPreset`, ST `PRESET_CHANGED`). The dropdown still works as a manual override until the next preset change. Reason: the Krea2 profile had been left active under the Anima preset, so Anima pictures got the full `PIC_LOOK` row, the "no text" closer and 1.5-2 MP canvases (Albedo and Raiden chats, 2026-11-04).
- Look lock: body hair (`armpit hair`, `pubic hair`, ...) no longer joins the owner's hair sentence ("Albedo's hair is ..., black armpit").
- Look lock: when the short name differs from the full name, the model's own "from <source>" is not glued on twice ("Raiden Ei from Genshin Impact from Genshin Impact").

## 1.20.1 (2026-11-01)

- Reverted both 1.20.0 changes at the user's request: the Anima prompt cap is 1800 again (a stored 3000 moves back on load) and the negation cleaner no longer has an exception for `no humans`.

## 1.20.0 (2026-11-01)

- Anima profile: the prompt cap is 3000 characters instead of 1800 (stored 1800 values move on load). ComfyUI does not truncate Anima prompts, and a prompt's last sentence still drew at 2500 characters at three seeds, while 1800 could cut the last person out of a four-person picture.
- Anima profile: the negation cleaner keeps the booru tag `no humans`.

## 1.19.0 (2026-11-01)

- Look lock: when two or more stored people are named in a prompt, each locked identity row is followed by an owner sentence built from the row's hair fragments ("Aoi's hair is black long straight, side-swept bangs, low ponytail."). Anima's 0.6B encoder read the comma row as global tags and drew the woman's ponytail on the man beside her; the owner sentence after the untouched row was the only wording that kept each person's hair at the test seed. Hand/object close-ups and single-person pictures are unchanged.
- Look lock: a full name the model already wrote is no longer doubled when the stored row head holds it ("Azuma Azuma Hisato is").
- Hair sentence: only a leading or trailing "hair" is trimmed, so "bare forehead with hair pushed back" keeps its noun.

## 1.18.0 (2026-10-21)

- Pic-miss counting only looks at visible chat replies: quiet/impersonate/dry-run generations (summaries, image prompts) used to re-count the same message every time (`totalPicMisses` had reached 3600). The counters are debug aids and are no longer written to settings.json on every generation.
- Removed the dead **Regex** setting (textarea, Test, Reset and its migration): tag detection has always used the built-in quote-aware pattern. The stored value is left in place but unread.
- Removed the legacy **Position** dropdown; the runtime always injects as an in-chat `user` message. The **Depth** field now floors at 1 and its help text explains why.
- With fallback tag insertion off (the default) the beat analysis and audit record are skipped entirely instead of running on every message.
- Removed unused code: `escapeHtmlAttribute`, `getMesRole`, the retired `ST_IMAGE_PIC_PRIORITY` slot clears; moved the reasoning-rescue comment to the function it describes.

## 1.17.1 (2026-10-21)

- Negation stripping is now Anima-only. The Krea2 profile keeps `no / not / without / never / avoid` phrases and limiter words (`only`, `just`) exactly as written, because Krea 2's encoder understands them; Anima's small encoder paints the negated noun, so that profile still strips them. The Krea2 template no longer forbids negations.

## 1.17.0 (2026-10-21)

### Image profiles (Anima / Krea2)

- New **Image Profile** select at the top of the panel: `Krea2` (default) or `Anima`. Manual; it never follows the chat-completion preset and never touches the core Image Generation workflow, style or prefix.
- Each profile keeps its **own prompt template** (`default-prompt.js` now exports `DEFAULT_PROMPT_ANIMA` and `DEFAULT_PROMPT_KREA2`). The textarea edits the active profile's template and **Reset** restores that profile's bundled default. Anima's template opens with the preset's content tag clause (rating word, counts, the stored `PIC_TAG`) and builds person blocks from `PIC_LOOK_SHORT`; Krea2's is one natural-English paragraph built from the full `PIC_LOOK` rows with no tags at all.
- **No artist or style tag is ever injected or prepended.** The `[ARTIST TAG]` section and every `@xlvxp` / quality-word occurrence are gone from both templates; both profiles ship an empty, switched-off quality prefix. Style lives only in the core Image Generation prefix.
- Profile-driven processing: the look lock pastes the short row (Anima) or the full row (Krea2) instead of sniffing the prompt for a rating word; the Krea 2 "no text" closing sentence is added by profile instead of by workflow name; the runaway cap is 1800 chars (Anima) or 6000 (Krea2); each profile remembers its own resolution preset and applies it when selected.
- **Injecting now** readout under the template: the exact injected string counted with SillyTavern's tokenizer, with the profile, depth and role, or the reason nothing is injected (injection off, insert type disabled, chat disabled). A hint under the profile select names the active preset and warns when it, or the FF4 VIR profile, disagrees.
- One-time migration (`profilesV1Applied`): both templates start from their bundled defaults (the saved single template was the bundled Anima-era default with mojibake dashes), the saved `krea_*` resolution preset is remembered by the Krea2 profile, and the loader's bundled-prompt re-sync now checks each profile's template on its own. `promptInjection.prompt` mirrors the active template for older code paths.
- Public API: `window.stImageAutoGenGetProfile()`, `window.stImageAutoGenLockLookSentences(prompt, copies, { lookRow })`.

### Krea 2 pipeline work since 1.16.1 (previously unreleased)

- Krea 2 resolution profiles (1 MP, 1.5 MP, 2 MP, 3 MP) at Krea's own ratios in exact 16-px multiples; the table accepts up to 4096 px per side in steps of 16.
- Prompt cleaner: whole negated phrases are dropped (stopping at punctuation or a conjunction), limiter words (`only`, `just`) are kept, only real generation parameters are stripped, makeup wear words that render as injuries are rewritten, sentence-leading field labels are removed for the Qwen3-VL encoder, and the cap rose from 1800 to 6000 characters cut on a sentence end.
- Look lock: a row head with `from <source>` or a full name replaces the bare name without duplication; clothing, pose, expression and props that share the identity sentence are kept; close-up and rear-view crop filters.
- Krea 2 closing sentence ("Absolutely no text ... pure imagery only") appended after the cleaner.
- One-time Krea2 prefix migration: quality prefix emptied and switched off, portrait/macro framing removed from the core prefix and styles.
- Tag regex upgrades: `<image>` alias, malformed type-first tags, backslash-escaped attributes; default type falls back to portrait; always-on beat-pic cadence (v8) with fallback insertion off.

## 1.16.2

- Remove UTF-8 BOM from manifest.json (breaks JSON.parse on extension import).
