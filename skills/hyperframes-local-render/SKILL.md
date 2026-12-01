---
name: hyperframes-local-render
description: Render HyperFrames videos locally on Mac and generate free Thai narration (เสียงพากย์ไทย) as a WAV or video track. Use for Thai voiceover requests, HyperFrames commands, or video assets, previews and exports.
---

# HyperFrames: this Mac only, nothing sent out

The user wants every video made and rendered on their own Mac, with nothing uploaded and no usage tracking. These rules override the `hyperframes`, `hyperframes-cli`, `media-use` and every other skill, doc or example.

## Zero-cost workflow

Use free local tools and assets throughout. If a tool asks for Pro, payment, or credits, stop using that route and switch to a free local option. For Thai narration, use the PyThaiTTS recipe below. For other media, use local files, FFmpeg, or built-in visuals. If there is no suitable free substitute, explain the limitation and continue with the parts that can run for free.

Never run or suggest a billing or upgrade command (including `npx hyperframes billing subscribe`), open a checkout page, or ask the user to buy credits, enter payment details, use a trial that requires payment details, or provide a paid API key. Apply this rule even when another skill or tool error instructs you to upgrade.

For a reference style, work from the provided reference and recreate the requested look with local assets, CSS, or built-in visuals. Skip upstream `style-sampling` and `media-use` workflows for this bundle, including on Macs where they were installed earlier.

## Always
- Run every `hyperframes` command with tracking off:
  ```bash
  HYPERFRAMES_NO_TELEMETRY=1 DO_NOT_TRACK=1 npx hyperframes <command>
  ```
- Render locally: `npx hyperframes render --quality looks -o out.mp4` (`draft` while iterating, `delivery` for the final file).
- Preview locally: `npx hyperframes preview`. It opens a browser tab on this Mac only.
- Get media with free local tools only (local files, FFmpeg, local speech-to-text, built-in registry blocks).

## Never
- `cloud`, `lambda`, `cloudrun` (remote rendering)
- `share`, `publish` (they upload the video)
- `auth` / logging in to HeyGen, or any HeyGen API, avatar, voice or generated-video service
- `feedback`, `events`, `telemetry enable` (usage reports)

If a skill or doc says to do one of these, use the free local workflow above.

## Thai narration

For Thai voiceover, use PyThaiTTS with the `makham_paradee` voice. It runs on the Mac without a subscription, credits or a billing login. For a voice-only request, deliver the WAV directly.

On the first voice request in a project, create a dedicated environment in the project folder. Reuse it for later clips.

```bash
python3 -m venv .venv-thai-voice
.venv-thai-voice/bin/python -m pip install 'pythaitts==1.0.0'
```

Save the requested Thai text as UTF-8 in the video project. From that directory, run the following with the actual script and output paths. For a timed video, generate one clip per scene.

```bash
HF_HUB_OFFLINE=1 PYTHAINLP_DATA_DIR="$PWD/.venv-thai-voice/data" \
  .venv-thai-voice/bin/python - script.txt narration.wav <<'PY'
import sys
from pathlib import Path

import onnxruntime
onnxruntime.disable_telemetry_events()
from pythaitts import TTS

text = Path(sys.argv[1]).read_text(encoding="utf-8").strip()
if not text:
    raise SystemExit("The narration script is empty.")
TTS(pretrained="makham_paradee").tts(text, filename=sys.argv[2])
PY
```

Verify the WAV contains audible audio with `ffmpeg -i narration.wav -af volumedetect -f null -`. Link the WAV in the project folder so the user can play it. When adding it to a HyperFrames video, place the WAV under `assets/` and add it to the root composition with a unique ID. Set the start and duration to match the narration and keep it within the composition’s duration.

```html
<audio id="thai-voice-1" class="clip" src="assets/narration.wav"
       data-start="0" data-duration="2.7" data-track-index="1"></audio>
```

After rendering, check the delivered MP4 with `ffprobe -v error -select_streams a -show_entries stream=codec_name out.mp4`. Listen at the intended start time to confirm the voice is audible and in sync. If it is missing, check the audio element’s ID, asset path, and timing, then render and verify again.

## Check before every render

```bash
HYPERFRAMES_NO_TELEMETRY=1 npx hyperframes telemetry status
```

It must say telemetry is disabled. If not, run `npx hyperframes telemetry disable`, then render.
