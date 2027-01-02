# HappyWan 1.0 API (Happy-Wan 1.0 API) — Python Client for Wan 3 and HappyHorse 1.1 Text, Image and Reference to Video

[![Powered by MuAPI](https://img.shields.io/badge/Powered%20by-MuAPI-6366f1?style=flat-square)](https://muapi.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/)

> **HappyWan 1.0 API (also written Happy-Wan 1.0 API, HappyWan API or Happy Wan 1.0 API) is available now on MuAPI**: dedicated HappyWan, HappyWan Prime, HappyWan Spicy and HappyWan Prime Spicy endpoints for text-, image- and reference-to-video, **video edit and video extend, with clips up to 45 seconds at 480p to 1080p**, alongside the **Wan 3.0** and **HappyHorse 1.1** model families they build on. This repository is a working Python client, a Node example and copy-paste cURL requests for all of them. MuAPI is asynchronous: every job returns a `request_id`, and you poll for the finished video.

<!-- packages:start -->
## 📦 Install

| Model | Use | Install |
| --- | --- | --- |
| HappyWan | JavaScript / TypeScript | [`npm install happywan-api`](https://www.npmjs.com/package/happywan-api) |
| HappyWan | n8n | community node [`n8n-nodes-happywan-api`](https://www.npmjs.com/package/n8n-nodes-happywan-api) |
| HappyWan Prime | JavaScript / TypeScript | [`npm install happywan-prime-api`](https://www.npmjs.com/package/happywan-prime-api) |
| HappyWan Prime | n8n | community node [`n8n-nodes-happywan-prime-api`](https://www.npmjs.com/package/n8n-nodes-happywan-prime-api) |
| HappyWan Spicy | JavaScript / TypeScript | [`npm install happywan-spicy-api`](https://www.npmjs.com/package/happywan-spicy-api) |
| HappyWan Spicy | n8n | community node [`n8n-nodes-happywan-spicy-api`](https://www.npmjs.com/package/n8n-nodes-happywan-spicy-api) |

These call MuAPI's hosted API, which needs a [key](https://muapi.ai/access-keys); every run is billed.
<!-- packages:end -->

## Related Projects

- [HappyWan Spicy API on Hugging Face](https://huggingface.co/Muapi/HappyWan-Spicy-API)
- [HappyWan API on Hugging Face](https://huggingface.co/Muapi/HappyWan-API) — model card, pricing and OpenAPI file
- [Vidu-Spicy-API](https://github.com/Anil-matcha/Vidu-Spicy-API) — Vidu Q4 Spicy and Q3 Spicy video examples in Python, curl and JavaScript.
- [HappyWan 1.0 API (Happy-Wan 1.0 API) on MuAPI](https://muapi.ai/happywan) — HappyWan text, image, reference, edit and extend video (45-second clips, standard, Prime and Spicy), plus Wan 3 and HappyHorse 1.1.
- [Wan 3 API](https://muapi.ai/wan-3) — live Wan 3.0 text, image and reference video models.
- [HappyHorse 1.1 API](https://muapi.ai/happyhorse-1.1) — live text, image, reference and video-edit endpoints with 720p and 1080p tiers.
- [HappyWan ComfyUI nodes](https://github.com/Anil-matcha/happywan-comfyui), [HappyWan n8n node](https://github.com/Anil-matcha/n8n-nodes-happywan) and [HappyWan MCP server](https://github.com/Anil-matcha/happywan-mcp) — the same HappyWan API workflow in ComfyUI, n8n and MCP clients.
- [HappyWan Spicy API](https://muapi.ai/happywan-spicy) — dedicated `happywan-spicy-*` and `happywan-prime-spicy-*` endpoints (five modes each, 15% above standard / Prime) plus the Wan 3.0 Spicy tier.
- [MuAPI API reference](https://muapi.ai/docs/api-reference)
- [MuAPI API keys](https://muapi.ai/access-keys)

## What is the HappyWan API?

HappyWan combines the Wan family (Alibaba) with HappyHorse: its quality sits between Seedance 2.0 and 2.5 at a fair price. On MuAPI you use it through live endpoints:

| Capability | Endpoint |
| --- | --- |
| HappyWan text-to-video (2-45 s) | `happywan-text-to-video` |
| HappyWan image-to-video (first / last frame) | `happywan-image-to-video` |
| HappyWan reference-to-video (10 images, 5 videos, 5 audio files) | `happywan-reference-to-video` |
| HappyWan video edit | `happywan-video-edit` |
| HappyWan video extend (+2-45 s) | `happywan-extend` |
| HappyWan Prime (same five modes) | `happywan-prime-text-to-video`, `happywan-prime-image-to-video`, `happywan-prime-reference-to-video`, `happywan-prime-video-edit`, `happywan-prime-extend` |
| HappyWan Spicy (same five modes, +15%) | `happywan-spicy-text-to-video`, `happywan-spicy-image-to-video`, `happywan-spicy-reference-to-video`, `happywan-spicy-video-edit`, `happywan-spicy-extend` |
| HappyWan Prime Spicy (same five modes, Prime +15%) | `happywan-prime-spicy-text-to-video`, `happywan-prime-spicy-image-to-video`, `happywan-prime-spicy-reference-to-video`, `happywan-prime-spicy-video-edit`, `happywan-prime-spicy-extend` |
| Wan 3.0 text-to-video | `wan3.0-text-to-video` |
| Wan 3.0 image-to-video | `wan3.0-image-to-video` |
| Wan 3.0 reference-to-video | `wan3.0-reference-to-video` |
| HappyHorse 1.1 text-to-video | `happy-horse-1.1-text-to-video` |
| HappyHorse 1.1 image-to-video | `happy-horse-1.1-image-to-video` |
| HappyHorse 1.1 reference-to-video (1–9 images) | `happy-horse-1.1-reference-to-video` |
| Availability on MuAPI | Live |

## HappyWan Spicy & Uncensored HappyWan API (Happy-Wan Spicy)

Looking for an **uncensored HappyWan API** or **HappyWan Spicy API**? On MuAPI, "Spicy" is the high-intensity tier: bolder contrast, stronger motion and more dramatic scenes. The Spicy tier for the HappyWan workflow is the dedicated **HappyWan Spicy** endpoints plus **Wan 3.0 Spicy**, both live now (HappyHorse 1.1 has no Spicy tier):

The dedicated **HappyWan Spicy** endpoints take exactly the same fields as standard HappyWan and cost 15% more ($0.0575 / $0.115 / $0.23 per second at 480p / 720p / 1080p). A **HappyWan Prime Spicy** tier (`happywan-prime-spicy-*`, pass `prime=True, spicy=True`) runs the same five modes on the Prime model at Prime + 15% ($0.08625 / $0.1725 / $0.345 per second):

| Endpoint | Input |
| --- | --- |
| `happywan-spicy-text-to-video` | Text prompt (2-45 s) |
| `happywan-spicy-image-to-video` | First frame (+ optional last frame) |
| `happywan-spicy-reference-to-video` | Up to 10 images, 5 videos, 5 audio files |
| `happywan-spicy-video-edit` | Source video + instruction |
| `happywan-spicy-extend` | Source video, +2-45 s |

```python
api.happywan_text_to_video("A neon rooftop chase at night", resolution="720p", duration=10, spicy=True)
```

The Wan 3.0 Spicy routes remain available as a separate tier:

| Endpoint | Input |
| --- | --- |
| `wan3.0-spicy-text-to-video` | Text prompt |
| `wan3.0-spicy-image-to-video` | Start image + prompt |
| `wan3.0-spicy-reference-to-video` | Reference images / videos / audio + prompt |

Use the same submit-and-poll flow as the standard endpoints; only the model route changes. Details: [Wan Spicy API on MuAPI](https://muapi.ai/wan-spicy).

> **Content policy:** Spicy is a separate model tier, not a moderation bypass and not an anything-goes endpoint. Output must comply with MuAPI's terms and applicable law. Do not generate content involving minors, non-consensual imagery or other prohibited material.

<sub>Keywords: HappyWan API, Happy-Wan API, HappyWan Spicy, uncensored HappyWan, uncensored Happy-Wan API, spicy AI video API, uncensored AI video generator API.</sub>

## Wan 3.0 vs HappyHorse 1.1 (what you can use today)

| | Wan 3.0 | HappyHorse 1.1 |
| --- | --- | --- |
| Availability on MuAPI | Live | Live |
| Text-to-video | `wan3.0-text-to-video` | `happy-horse-1.1-text-to-video` |
| Image-to-video | `wan3.0-image-to-video` | `happy-horse-1.1-image-to-video` |
| Reference-to-video | `wan3.0-reference-to-video` | `happy-horse-1.1-reference-to-video` (1–9 images) |
| Video editing | — | `happy-horse-1.1-video-edit` |
| Resolution | Up to 1080p | 720p or 1080p |
| Pricing | Pay per second, see [Wan 3 API](https://muapi.ai/wan-3) | $0.14/sec (720p), $0.18/sec (1080p); edits billed on input duration |

**Pricing** is per billed second: HappyWan is $0.05 / $0.10 / $0.20 per second at 480p / 720p / 1080p, HappyWan Prime is $0.075 / $0.15 / $0.30 (and $0.55 at 4K SDR, $0.633 at 4K HDR), HappyWan Spicy is $0.0575 / $0.115 / $0.23 (15% above standard), and HappyWan Prime Spicy is $0.08625 / $0.1725 / $0.345 (15% above Prime; $0.6325 at 4K SDR, $0.728 at 4K HDR). Video edit, video extend and reference videos also bill the seconds of the input video (edit and reference-with-video: 2 x the rounded input length, min 2 s, max 45 s; extend: input seconds + new seconds). Audio, reference images and reference audio add no charge. Check the model pages above for current rates.

## HappyWan text, image, reference, edit and extend

```python
from happywan_api import HappyWanAPI

api = HappyWanAPI()
job = api.happywan_reference_to_video(
    prompt="The same character walks through a neon market at night",
    images_list=["https://example.com/character.jpg"],  # up to 10 images (also videos_list <= 5, audios_list <= 5)
    duration=30,  # 2-45 seconds, or -1 to let the model choose
    resolution="720p",
)
print(api.wait_for_completion(job["request_id"]))

# Image to video, edit and extend (pass prime=True for HappyWan Prime, spicy=True for HappyWan Spicy, or both for HappyWan Prime Spicy)
api.happywan_image_to_video("https://example.com/first.jpg", prompt="She turns and smiles", last_image="https://example.com/last.jpg")
api.happywan_video_edit("https://example.com/clip.mp4", "Change the season to winter")
api.happywan_extend("https://example.com/clip.mp4", prompt="The drone rises to reveal the bay", duration=10)
```

```bash
curl -X POST "https://api.muapi.ai/api/v1/happywan-reference-to-video" \
  -H "x-api-key: ${MUAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "The same character walks through a neon market at night",
    "images_list": ["https://example.com/character.jpg"],
    "aspect_ratio": "16:9",
    "duration": 30,
    "resolution": "720p"
  }'
```

## HappyWan Prime 4K: SDR and HDR

HappyWan Prime and HappyWan Prime Spicy now output **4K**, in both **SDR** and **HDR**. Set `resolution="4K"` on any `happywan-prime-*` or `happywan-prime-spicy-*` endpoint and choose `dynamic_range` (`"sdr"` by default, or `"hdr"`). HDR is available at 4K only and returns a 10-bit H.265 (HEVC) MP4 with BT.2020 / PQ colour. At 4K, text-to-video and reference-to-video also accept the `UHD` (3840x2160) and `DCI` (4096x2160) aspect ratios; first/last-frame image-to-video does not, so use `adaptive` there. Standard HappyWan and standard HappyWan Spicy stay at 480p-1080p.

| Tier at 4K | SDR | HDR |
| --- | --- | --- |
| HappyWan Prime | $0.55 / sec | $0.633 / sec |
| HappyWan Prime Spicy | $0.6325 / sec | $0.728 / sec |

```python
api.happywan_text_to_video(
    "A sailboat at sunrise, strong highlights on the water",
    resolution="4K", dynamic_range="hdr", aspect_ratio="UHD", duration=5, prime=True,
)
```

## Features

- HappyWan, HappyWan Prime, HappyWan Spicy and HappyWan Prime Spicy text-, image-, reference-to-video, video edit and video extend (up to 45-second clips, 480p-1080p; 4K SDR and HDR on HappyWan Prime and Prime Spicy).
- Wan 3.0 text-, image- and reference-to-video (reference images, videos and audio).
- HappyHorse 1.1 text-, image- and reference-to-video, plus natural-language video editing.
- A reusable Python client with task polling and error handling.
- A dependency-free Node 18+ polling example.
- Equivalent cURL requests for direct REST use.

## Installation

```bash
git clone https://github.com/Anil-matcha/HappyWan-API.git
cd HappyWan-API
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export MUAPI_API_KEY="your_muapi_api_key"
```

The examples need Python 3.9+ and `requests`. You can also copy `.env.example` to `.env` and load it with your preferred environment-variable tool. Get a key at [muapi.ai/access-keys](https://muapi.ai/access-keys).

## Wan 3.0 text-to-video

```bash
python -m examples.text_to_video
```

```python
from happywan_api import HappyWanAPI

api = HappyWanAPI()  # Reads MUAPI_API_KEY from the environment
job = api.wan_text_to_video(
    "A cinematic aerial shot of mist moving through a mountain valley at sunrise.",
    resolution="720p",
    duration=5,
)
print(api.wait_for_completion(job["request_id"]))
```

## Wan 3.0 image-to-video

Wan 3.0 takes `image_url` and an optional `last_image` (end frame). HappyHorse 1.1 image-to-video takes a one-item `images_list` instead.

```python
job = api.wan_image_to_video(
    "https://example.com/photo.jpg",
    prompt="The camera slowly pushes in as leaves drift past",
    resolution="720p",
)
```

## Wan 3.0 reference-to-video

Up to 10 images, 5 videos (MP4/MOV, 1-15 s) and 5 audio clips.

```python
job = api.wan_reference_to_video(
    "The two people from the reference images meet on the rainy street shown in the reference video.",
    images_list=["https://example.com/a.jpg", "https://example.com/b.jpg"],
    videos_list=["https://example.com/street.mp4"],
    duration=8,
)
```

## HappyHorse 1.1 text-to-video

```python
job = api.happy_horse_text_to_video(
    "A cinematic tracking shot through a neon market at night",
    resolution="1080p",
)
```

## HappyHorse 1.1 reference-to-video

Takes a prompt plus 1–9 public reference image URLs to keep a character or style consistent.

```bash
export MUAPI_REFERENCE_IMAGE_URL="https://example.com/character.jpg"
python -m examples.reference_to_video
```

```python
job = api.reference_to_video(
    prompt="The character walks through a neon market at night",
    images_list=["https://example.com/character.jpg"],
    duration=5,
    resolution="1080p",
)
```

## HappyHorse 1.1 image-to-video

```bash
export MUAPI_INPUT_IMAGE_URL="https://example.com/source.jpg"
python -m examples.image_to_video
```

## HappyHorse 1.1 video edit

Describe the change in plain language. `audio_setting: "origin"` keeps the original audio.

```bash
export MUAPI_INPUT_VIDEO_URL="https://example.com/source.mp4"
python -m examples.video_edit
```

## Node.js

```bash
MUAPI_API_KEY="your_muapi_api_key" node examples/poll.js
```

## cURL

Wan 3.0 text-to-video:

```bash
curl -X POST "https://api.muapi.ai/api/v1/wan3.0-text-to-video" \
  -H "x-api-key: ${MUAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A cinematic aerial shot of mist moving through a mountain valley at sunrise.",
    "resolution": "720p",
    "duration": 5
  }'
```

HappyHorse 1.1 reference-to-video:

```bash
curl -X POST "https://api.muapi.ai/api/v1/happy-horse-1.1-reference-to-video" \
  -H "x-api-key: ${MUAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "The character walks through a neon market at night",
    "images_list": ["https://example.com/character.jpg"],
    "aspect_ratio": "16:9",
    "duration": 5,
    "resolution": "1080p"
  }'
```

HappyHorse 1.1 video edit:

```bash
curl -X POST "https://api.muapi.ai/api/v1/happy-horse-1.1-video-edit" \
  -H "x-api-key: ${MUAPI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "video_url": "https://example.com/source.mp4",
    "prompt": "Change the background to a snowy mountain scene",
    "audio_setting": "origin",
    "resolution": "1080p"
  }'
```

Every call returns a `request_id`. Poll until the status is `completed` or `failed`:

```bash
curl "https://api.muapi.ai/api/v1/predictions/REQUEST_ID/result" \
  -H "x-api-key: ${MUAPI_API_KEY}"
```

## API reference

Base URL: `https://api.muapi.ai/api/v1`

| Workflow | Method and route | Required fields |
| --- | --- | --- |
| HappyWan text-to-video | `POST /happywan-text-to-video` | `prompt` |
| HappyWan image-to-video | `POST /happywan-image-to-video` | `image_url` (optional `last_image`, `prompt`) |
| HappyWan reference-to-video | `POST /happywan-reference-to-video` | `prompt` and at least one of `images_list` (<=10), `videos_list` (<=5), `audios_list` (<=5) |
| HappyWan video edit | `POST /happywan-video-edit` | `prompt`, `video_url` |
| HappyWan video extend | `POST /happywan-extend` | `video_url` (optional `prompt`, `duration`) |
| HappyWan Prime | `POST /happywan-prime-{text-to-video,image-to-video,reference-to-video,video-edit,extend}` | same fields as standard |
| HappyWan Spicy | `POST /happywan-spicy-{text-to-video,image-to-video,reference-to-video,video-edit,extend}` | same fields as standard |
| HappyWan Prime Spicy | `POST /happywan-prime-spicy-{text-to-video,image-to-video,reference-to-video,video-edit,extend}` | same fields as standard |
| Wan 3.0 text-to-video | `POST /wan3.0-text-to-video` | `prompt` |
| HappyHorse 1.1 text-to-video | `POST /happy-horse-1.1-text-to-video` | `prompt` |
| HappyHorse 1.1 image-to-video | `POST /happy-horse-1.1-image-to-video` | `images_list` |
| HappyHorse 1.1 reference-to-video | `POST /happy-horse-1.1-reference-to-video` | `prompt`, `images_list` |
| HappyHorse 1.1 video edit | `POST /happy-horse-1.1-video-edit` | `video_url`, `prompt` |
| Poll for result | `GET /predictions/{request_id}/result` | Path parameter `request_id` |

All requests use the `x-api-key` header. Submit endpoints accept JSON and return a request ID for polling.

### Request parameters used in this repository

| Field | Used by | Notes |
| --- | --- | --- |
| `prompt` | All generation and edit routes | Text description of the video or edit |
| `images_list` | HappyHorse image- and reference-to-video | Public image URLs; reference-to-video takes 1–9 |
| `video_url` | HappyHorse video edit | Public MP4 or MOV URL |
| `resolution` | All routes | Wan 3.0 up to 1080p; HappyHorse 1.1 `720p` or `1080p` |
| `duration` | Text, image and reference-to-video | Seconds; the examples use `5` |
| `aspect_ratio` | HappyHorse generation routes | The examples use `16:9` |
| `audio_setting` | HappyHorse video edit | `origin` keeps the source audio |

Per-model accepted values can change. Check the [Wan 3 API](https://muapi.ai/wan-3) and [HappyHorse 1.1 API](https://muapi.ai/happyhorse-1.1) pages for the current schema before you hard-code limits.

## Asynchronous workflow

1. Submit a generation or edit request with your API key.
2. Save the returned `request_id`.
3. Poll `/api/v1/predictions/{request_id}/result`, or use the Python client's `wait_for_completion` helper.
4. On `completed`, read the generated video URL from the response. On `failed`, inspect the returned error details.

For production workloads, poll from a background worker or use MuAPI webhooks where available instead of holding a web request open.

## Errors and practical notes

- `requests.raise_for_status()` raises an HTTP error for rejected submissions or polling requests.
- A successful submit only means the task was accepted; keep polling until a terminal status.
- Source image and video URLs must be publicly reachable by MuAPI. Upload local files first via the [file upload endpoint](https://muapi.ai/docs/api-reference).
- Video jobs can take minutes; the client's default timeout is 900 seconds.
- Keep `MUAPI_API_KEY` in an environment variable or secret store; never commit it.

## FAQ

**Is the HappyWan API available?** Yes. On MuAPI it is available now through the live Wan 3.0 and HappyHorse 1.1 models, in text-to-video, image-to-video and reference-to-video modes.

**Is it HappyWan or Happy-Wan?** Both spellings (HappyWan, Happy-Wan, Happy Wan) refer to this workflow.

**Which modes can I use?** Text, image and reference to video on both families; HappyHorse 1.1 also has video edit.

**Is this an official HappyWan SDK?** It is a MuAPI client for the HappyWan 1.0 API (Happy-Wan 1.0 API) workflow, using the live Wan 3.0 and HappyHorse 1.1 models.

## License

MIT. See [LICENSE](LICENSE).

<sub>Keywords: HappyWan 1.0 API, Happy-Wan 1.0 API, Happy Wan 1.0 API, HappyWan 1.0, Happy-Wan 1.0, HappyWan API, Happy-Wan API.</sub>
