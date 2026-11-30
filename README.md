# AI Video Assistant

Turn a meeting recording or YouTube video into a transcript, a structured summary, extracted action items, and a chat interface you can ask questions. Works with English, Hindi, and Hinglish audio.

Meetings lose most of their value once the call ends: notes aren't taken, action items go untracked, and nobody can search a recording later. This tool handles that after the meeting. Transcription and embeddings run on your machine, and the language-model steps use Mistral's free API tier.

## Features

- **Flexible input:** paste a YouTube URL or upload MP4, MP3, WAV, or M4A
- **Local transcription:** OpenAI Whisper runs on your machine (tiny/small/medium/large, set in `.env`)
- **Hindi / Hinglish support:** transcribe, then translate to clean English with Mistral
- **Smart summary:** bullet-point summary and an auto-generated title (max 8 words)
- **Information extraction:** action items (owner and deadline), key decisions, and open questions
- **RAG-powered chat:** ask questions about the meeting, answered only from relevant transcript chunks
- **Export:** download the full report as PDF or TXT
- **Streamlit UI** and a CLI entry point

## Tech Stack

| Component | Tool | Role |
|---|---|---|
| Transcription | OpenAI Whisper (local) | Speech-to-text, runs offline |
| LLM | Mistral AI (free API tier) | Summary, extraction, translation, chat |
| Framework | LangChain LCEL | Runnable pipelines, no legacy chains |
| Vector DB | ChromaDB | Stores transcript embeddings |
| Embeddings | HuggingFace `all-MiniLM-L6-v2` (local) | Text chunks to vectors |
| Audio | yt-dlp + ffmpeg | Download audio, convert to WAV |
| UI | Streamlit | Web interface |
| Export | fpdf2 | PDF reports |

## How It Works

**Phase 1: processing pipeline**

```
YouTube URL / file
      ↓
 audio_processor   yt-dlp + ffmpeg → WAV, split into 10-minute chunks
      ↓
 transcriber       Whisper (local) → full transcript
      ↓
 translation       Hindi/Hinglish → clean English via Mistral
      ↓
 summarizer        map-reduce summary + short title
 extractor         action items, decisions, open questions
```

**Phase 2: RAG chat**

```
Transcript → text splitter → HuggingFace embeddings → ChromaDB → retrieval → Mistral answer
```

Without RAG, an LLM has no context about your meeting and may guess. With RAG, ChromaDB retrieves the relevant transcript chunks and Mistral answers from only those.

## Project Structure

```
├── core/
│   ├── audio_processor.py   # download / convert / chunk audio
│   ├── transcriber.py       # Whisper speech-to-text
│   ├── summarizer.py        # map-reduce summary and title
│   ├── extractor.py         # action items, decisions, questions
│   └── rag_engine.py        # LCEL retrieval chain
├── utils/
│   └── vector_store.py      # ChromaDB setup and embeddings
├── main.py                  # CLI entry point, runs the full pipeline
├── app.py                   # Streamlit UI built on main.py
├── requirements.txt
└── .env.example
```

## Getting Started

### Prerequisites

- Python 3.10+
- [FFmpeg](https://ffmpeg.org/download.html) installed and on your PATH
- A free [Mistral API key](https://console.mistral.ai) (no credit card needed)

### Installation

```bash
git clone <your-repo-url>
cd <repo-folder>

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt

cp .env.example .env             # then add your Mistral API key
```

### Run the web app

```bash
streamlit run app.py
```

### Run from the command line

```bash
python main.py
```

Enter a YouTube URL or file path and choose English or Hindi. The pipeline prints the title, summary, action items, decisions, and open questions, then opens an interactive chat loop.

## Configuration

Set these in `.env`:

| Variable | Purpose |
|---|---|
| `MISTRAL_API_KEY` | Summaries, extraction, translation, chat |
| `WHISPER_MODEL` | `tiny`, `small`, `medium`, or `large`. Smaller is faster, larger is more accurate |

## Privacy and Cost

- **Local:** audio processing, Whisper transcription, and embeddings
- **Sent to Mistral's API:** transcript text, for summarization, extraction, translation, and chat. Don't use it for confidential meetings unless that's acceptable to you.
- **Cost:** free with Mistral's free tier, subject to its rate limits

## Notes

- The first run downloads the Whisper and embedding models, which can take a few minutes.
- Long recordings take longer. A GPU speeds up Whisper.
- Large files are split into 10-minute chunks, which keeps memory use manageable.

## Acknowledgements

Built following the [Sheryians AI School tutorial](https://www.youtube.com/watch?v=xlYJhtL0qbQ) by Akarsh Vyas.

## License

MIT (add a `LICENSE` file)
