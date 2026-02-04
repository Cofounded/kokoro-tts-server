# Kokoro TTS Server

Self-hosted Text-to-Speech server using [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) model with FastAPI.

## Features

- OpenAI-compatible `/v1/audio/speech` endpoint
- GPU accelerated (NVIDIA CUDA)
- Multiple voices included
- Streaming support
- Multiple output formats (mp3, wav, opus, flac)

## Deployment

### Via Dokploy

1. Add this repo as a new Compose service in Dokploy
2. Ensure GPU passthrough is enabled
3. Deploy

### Manual Docker Compose

```bash
docker compose up -d
```

## API Usage

### Generate Speech

```bash
curl -X POST http://localhost:8880/v1/audio/speech \
  -H "Content-Type: application/json" \
  -d '{
    "model": "kokoro",
    "input": "Hello, world!",
    "voice": "af_bella",
    "response_format": "mp3"
  }' \
  --output speech.mp3
```

### Available Voices

- `af_bella` - American Female (Bella)
- `af_sarah` - American Female (Sarah)
- `am_adam` - American Male (Adam)
- `am_michael` - American Male (Michael)
- `bf_emma` - British Female (Emma)
- `bm_george` - British Male (George)

### Streaming

```bash
curl -X POST http://localhost:8880/v1/audio/speech \
  -H "Content-Type: application/json" \
  -d '{
    "model": "kokoro",
    "input": "Hello, world!",
    "voice": "af_bella",
    "stream": true
  }' \
  --output speech.mp3
```

## Endpoints

- `POST /v1/audio/speech` - Generate speech (OpenAI compatible)
- `GET /health` - Health check
- `GET /v1/voices` - List available voices
- `GET /web` - Web UI

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PYTORCH_CUDA_ALLOC_CONF` | CUDA memory allocation config | `expandable_segments:True` |

## Resources

- [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI)
- [Kokoro-82M Model](https://huggingface.co/hexgrad/Kokoro-82M)
