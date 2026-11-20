# Jazz-Wall

Real-time meeting transcription that knows when to shut up.

Jazz-Wall listens to a meeting, transcribes it live in multiple languages, and **pauses the moment you start talking** — then uses the silence to write up notes and minutes (MoM) instead of dumping a raw transcript on you afterwards.

## What it does

- **Live multilingual transcription** — audio streams over WebSockets (about 100 ms chunks) to Deepgram Nova-3 for speech-to-text
- **Pause-on-speech** — when the user starts speaking, transcription of the room pauses; when it goes quiet, Jazz-Wall summarises what was covered and drafts the MoM
- **Agent-ready output** — every meeting produces structured `.md` and `.json` artefacts, so the notes can be handed straight to another tool or agent instead of being copy-pasted out of a transcript

## Structure

| Folder | What it is |
|---|---|
| `frontend-Jazz` | Web app — meeting view, live transcript, notes |
| `backend-Jazz` | Streaming backend — audio pipeline and summarisation |
| `extension` | Browser extension for capturing meeting audio |
| `supabase` | Database schema and auth |

## Status and what I took from it

The build works; the product lesson was harder. I talked to potential users after shipping and found most of them were already covered by the transcription built into the tools they used — a clean reminder to validate who the user is before building the thing. The pause-on-speech and agent-ready-notes ideas are the parts I still think are right, and they carried over into how I build agents now.
