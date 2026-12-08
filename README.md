# Brad Pitt F1 Remake

A 26-second AI-generated motorsport experiment, documented from the original project records. It follows an APXGP-style number 7 car through a floodlit race, using Higgsfield and Seedance 2.5 alongside driver and car reference sheets.

**[Watch the film and explore the references](index.html)** · [Production architecture](docs/ARCHITECTURE.md) · [Shot analysis](docs/ANALYSIS.md) · [Inputs and provenance](docs/PROVENANCE.md)

[![Nine frames from the race](assets/previews/video-contact.jpg)](assets/video/race-draft-26s.mp4)

[Play or download the 26-second video](assets/video/race-draft-26s.mp4). GitHub's file viewer may offer a download instead of inline playback; the included website plays the local MP4 in a browser. To run it: clone the repository, run `python -m http.server 8000`, and open `http://localhost:8000`.

## What is here

- `index.html`, `style.css`, `app.js` — responsive video and reference gallery.
- `assets/video/` — the supplied video, H.264/AAC, 1280 × 720, 24 fps, 26.041667 seconds.
- `assets/character/` — five recovered original character reference sheets.
- `assets/cars/` — 15 individually viewable car sheets and a combined reference board.
- `docs/history/` — recovered prompts and the earlier 25-second script.
- `docs/research/` — the supplied F1 filmmaking research dossier.
- `docs/` — architecture, analysis, provenance, and media rights notes.

## Production in one minute

The historical record shows two 26-second Seedance 2.5 attempts using Higgsfield's omni-reference mode, four car images, and a driver/suit reference. The supplied file matches the earlier saved race draft byte for byte. The records do **not** establish which of those two jobs produced this particular file. The full 15-car collection includes later references and must not be represented as 15 verified inputs to this clip.

The project is an independent fan-made study and is not affiliated with or endorsed by Brad Pitt, F1, APXGP, Apple, Higgsfield, or any racing team. See [media and licensing](docs/MEDIA_RIGHTS.md). Source code in this repository is MIT licensed; original third-party material, likenesses, branding, research, and generated media are not automatically included in that license.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Please submit changes with clear sources and preserve the distinction between observed facts, creative intentions, and unverified assumptions.

