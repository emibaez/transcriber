# Transcriber

**Web app that turns audio and video into searchable, speaker-labelled transcripts — running entirely on your machine.**
**Aplicación web que convierte audio y video en transcripciones con hablantes identificados — todo local.**

[English](#english) · [Español](#español) · [Reference / Referencia](#reference--referencia)

This repository holds the Flask backend, the sandboxed `media` service and the Docker Compose setup. The React + TypeScript frontend lives in the sibling repo `transcriber-frontend`.

---

## English

### What it does

Upload an audio or video file and get back a transcript you can read, search, play along with and export.

- **Formats:** mp3, wav, m4a, ogg, flac, mp4, mkv, mov, webm — up to 1 GB per file.
- **Local transcription:** [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (`small` model by default). No audio leaves the machine.
- **Speaker diarization:** detects how many people speak and labels every sentence ("Hablante 1", "Hablante 2"…). Uses pyannote when a Hugging Face token is set, otherwise an acoustic diarizer with a fallback.
- **Readable output:** sentence-level segments with word-accurate timestamps, grouped into paragraphs.
- **Synchronised playback:** the frontend plays the original media (HTTP Range requests) and follows the transcript.
- **Export:** plain text (with a speaker header), SRT and VTT.
- **Job queue:** uploads are processed one at a time, in order, with live progress.
- **Retention:** the original media is deleted 24 hours after the job finishes; the transcript is kept.

<!-- Screenshots (to be added). Suggested files in docs/img/:
     upload.png, progress.png, transcript.png (player + speakers), export.png -->

### Architecture

```mermaid
flowchart LR
    Browser -->|":8080"| Nginx["nginx + React SPA"]
    Nginx -->|"/api"| API["Flask API<br/>+ FIFO job worker"]
    API --> DB[("SQLite<br/>jobs + transcripts")]
    API -->|"probe / normalize"| Media["media service<br/>ffmpeg · no internet"]
    API --> ASR["faster-whisper<br/>+ diarization"]
    Media --- Vol[("shared media volume")]
    API --- Vol
```

Pipeline of a job:

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant Q as Worker (FIFO)
    participant M as media (ffmpeg)
    U->>A: POST /api/jobs (file)
    A->>A: validate extension, signature, size
    A->>M: ffprobe (is it real media?)
    A-->>U: 201 job (pending)
    Q->>M: normalize to mono audio
    Q->>Q: transcribe + diarize + align
    Q->>A: job done, transcript saved
    U->>A: GET /transcript, /export, /media
```

### Design decisions

- **Untrusted files never touch ffmpeg in the backend.** ffmpeg and ffprobe run in a separate `media` container on an `internal` Docker network (no internet), with a read-only filesystem, all capabilities dropped, `no-new-privileges`, a memory limit and a per-operation timeout. A malicious file can fail its job; it cannot reach the network or the backend.
- **Validate content, not just the extension.** Uploads are checked by extension, file signature and `ffprobe`, and must contain an audio or video stream. Empty and mismatched files are rejected with a clear error.
- **Exact size limit.** The 1 GB limit applies to the file content, with a margin at the transport layer for multipart overhead.
- **One job at a time.** A single FIFO worker keeps CPU and memory predictable. Jobs interrupted by a restart are marked `failed` instead of hanging in `running`.
- **Engine behind an interface.** Transcription engines share one contract (`Transcript` with segments, speakers and paragraphs). The cloud engine is designed but deferred; only `local` is available.
- **Spec-first.** Behaviour is described in OpenSpec capability specs (media upload, jobs, engines, export, interactive playback), and an audit of the specs against the code found and fixed real drift.

### Quality

- Backend tests with **pytest**, including upload validation, the job pipeline, the worker, retention and exporters.
- Sandboxed `media` service tested inside Docker.
- Frontend tests with **Vitest + React Testing Library**.
- OpenAPI documentation served at `/api/docs`.

### Quick start

```bash
cp .env.example .env
docker compose up --build
```

Open http://localhost:8080. The first transcription downloads the model weights from Hugging Face, so the backend needs internet access once.

---

## Español

### Qué hace

Subís un archivo de audio o video y obtenés una transcripción que podés leer, reproducir sincronizada y exportar.

- **Formatos:** mp3, wav, m4a, ogg, flac, mp4, mkv, mov, webm — hasta 1 GB por archivo.
- **Transcripción local:** [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (modelo `small` por defecto). El audio no sale de la máquina.
- **Diarización de hablantes:** detecta cuántas personas hablan y etiqueta cada oración ("Hablante 1", "Hablante 2"…). Usa pyannote si hay token de Hugging Face; si no, un diarizador acústico con respaldo.
- **Salida legible:** segmentos por oración con marcas de tiempo precisas, agrupados en párrafos.
- **Reproducción sincronizada:** el frontend reproduce el medio original (peticiones HTTP Range) y sigue la transcripción.
- **Exportación:** texto plano (con encabezado de hablantes), SRT y VTT.
- **Cola de trabajos:** se procesan de a uno, en orden, con progreso en vivo.
- **Retención:** el medio original se elimina 24 horas después de terminar el job; la transcripción se conserva.

<!-- Capturas (pendientes). Archivos sugeridos en docs/img/:
     upload.png, progress.png, transcript.png (reproductor + hablantes), export.png -->

### Arquitectura

El diagrama y el flujo del job están en la sección en inglés: son los mismos.

### Decisiones de diseño

- **Los archivos no confiables nunca tocan ffmpeg dentro del backend.** ffmpeg y ffprobe corren en un contenedor `media` aparte, en una red Docker `internal` (sin internet), con sistema de archivos de solo lectura, sin capabilities, `no-new-privileges`, límite de memoria y tiempo máximo por operación. Un archivo malicioso puede hacer fallar su job, pero no puede salir a la red ni llegar al backend.
- **Se valida el contenido, no solo la extensión.** Cada subida se verifica por extensión, firma del archivo y `ffprobe`, y debe contener una pista de audio o video. Los archivos vacíos o con contenido que no coincide se rechazan con un error claro.
- **Límite de tamaño exacto.** El límite de 1 GB se aplica al contenido del archivo, con un margen en la capa de transporte para el overhead multipart.
- **Un job a la vez.** Un worker FIFO mantiene predecibles la CPU y la memoria. Los jobs interrumpidos por un reinicio quedan en `failed` y no colgados en `running`.
- **Motor detrás de una interfaz.** Los motores comparten un contrato (`Transcript` con segmentos, hablantes y párrafos). El motor cloud está diseñado pero diferido; hoy solo existe `local`.
- **Primero los specs.** El comportamiento está descrito en specs OpenSpec (subida, jobs, motores, exportación, reproducción), y una auditoría de specs contra código encontró y corrigió desvíos reales.

### Calidad

- Pruebas del backend con **pytest**: validación de subidas, pipeline, worker, retención y exportadores.
- El servicio `media` se prueba dentro de Docker.
- Pruebas del frontend con **Vitest + React Testing Library**.
- Documentación OpenAPI en `/api/docs`.

### Inicio rápido

```bash
cp .env.example .env
docker compose up --build
```

Abrí http://localhost:8080. La primera transcripción descarga los pesos del modelo desde Hugging Face, así que el backend necesita internet una vez.

---

## Reference / Referencia

### API

| Method | Path | Purpose / Propósito |
|---|---|---|
| `POST` | `/api/jobs` | Upload a file, create a job / Subir un archivo y crear un job |
| `GET` | `/api/jobs/<id>` | Status and progress / Estado y progreso |
| `GET` | `/api/jobs/<id>/transcript` | Text, segments and speakers / Texto, segmentos y hablantes |
| `GET` | `/api/jobs/<id>/export?format=txt\|srt\|vtt` | Download the transcript / Descargar la transcripción |
| `GET` | `/api/jobs/<id>/media` | Original media, supports Range / Medio original, admite Range |
| `GET` | `/api/health` | Health check |

### Configuration / Configuración

Copy [`.env.example`](.env.example) to `.env`. Main variables / Variables principales:

| Variable | Default | Description / Descripción |
|---|---|---|
| `TRANSCRIPTION_ENGINE` | `local` | Only `local` (faster-whisper) for now; `cloud` is deferred and the backend refuses to start with it. / Por ahora solo `local`; `cloud` está diferido y el backend no arranca si se configura. |
| `WHISPER_MODEL` | `small` | Local model size; weights are downloaded on first use into `HF_HOME`. / Tamaño del modelo local; los pesos se descargan en el primer uso en `HF_HOME`. |
| `DATA_DIR` | `./data` | Backend data directory (`/data` volume in Compose). / Directorio de datos del backend (volumen `/data` en Compose). |
| `MEDIA_TIMEOUT_SECONDS` | `600` | Max time per ffmpeg process; on timeout the job fails. / Tiempo máximo por proceso de ffmpeg; al vencer, el job falla. |
| `MEDIA_MEM_LIMIT` | `1g` | Memory limit of the `media` container; if exceeded the job fails. / Límite de memoria del contenedor `media`; si se supera, el job falla. |
| `HF_TOKEN` | empty | Optional Hugging Face token for neural diarization with pyannote. / Token opcional de Hugging Face para diarización neuronal con pyannote. |
| `FRONTEND_CONTEXT` | `../transcriber-frontend` | Frontend repo folder used to build its image. / Carpeta del repo del frontend para construir su imagen. |
| `FRONTEND_IMAGE` | `transcriber-frontend:dev` | Frontend image tag. / Etiqueta de la imagen del frontend. |
| `FRONTEND_PORT` | `8080` | Host port where the app is published. / Puerto del host donde se publica la aplicación. |

`MEDIA_URL` is set by Compose (`http://media:5001`). / `MEDIA_URL` la fija Compose.

### Run with Docker Compose / Levantar con Docker Compose

```bash
docker compose up --build
```

- App / Aplicación: http://localhost:8080
- Health / Salud: `curl http://localhost:8080/api/health` → `{"status":"ok"}`
- API docs: http://localhost:8080/api/docs
- Backend only (localhost) / Solo backend (localhost): http://127.0.0.1:5000/api/health

### Local development without Docker / Desarrollo local sin Docker

Requires Python 3.12 / Requiere Python 3.12.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
DATA_DIR=./data flask --app app:create_app run --port 5000
```

With the backend on port 5000, `npm run dev` in the frontend proxies `/api` to it. / Con el backend en el puerto 5000, `npm run dev` en el frontend reenvía `/api` a ese puerto.

### Tests / Pruebas

```bash
pytest                                   # backend / backend
docker build -f media/Dockerfile --target test -t transcriber-media:test media
docker run --rm transcriber-media:test   # media service / servicio media
```

### Layout / Estructura

```
app/                 Flask API (create_app factory), job pipeline, worker, exporters
app/transcription/   faster-whisper engine, diarization, alignment, formatting
media/               sandboxed media service: /probe, /normalize, /segment (ffmpeg)
tests/               backend tests
docker-compose.yml   backend, media and frontend
```
