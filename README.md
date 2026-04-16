# Deepgram Batch Transcription

Transcribes a folder of audio files using [Deepgram Nova-3](https://developers.deepgram.com/docs/models-languages-overview), with configurable concurrency to match your account limit. Results are saved to `results.json`.

## Setup

```bash
cp .env.example .env          # add your Deepgram API key
mkdir audio                   # or: cp example-audio/*.wav audio/
```

Open `batch_transcribe.ipynb` and adjust the knobs at the top:

| Variable | Default | Description |
|---|---|---|
| `MAX_CONCURRENT` | `5` | Max in-flight requests — set to your account's concurrency limit |
| `AUDIO_DIR` | `audio` | Folder of audio files to transcribe |
| `OUTPUT_FILE` | `results.json` | Where to write results |

Then run all cells. Transcription options (model, diarize, smart_format, etc.) are in the `PARAMS` dict in the transcribe cell.

## Output

`results.json` — array of objects, one per file:

```json
{
  "file": "conv_01.wav",
  "success": true,
  "transcript": "Hey, you grabbing coffee?...",
  "duration": 33.1,
  "words": [...],
  "raw": { ...full Deepgram response... }
}
```
