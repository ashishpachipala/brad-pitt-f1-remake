# Production architecture

## Pipeline

```mermaid
flowchart LR
 A[Creative brief and 25-second script] --> B[Driver and car reference sheets]
 B --> C[Higgsfield: Seedance 2.5 omni-reference]
 C --> D[26-second generated race draft]
 D --> E[Frame sampling and continuity review]
 E --> F[Browser player and documented archive]
 R[F1 filmmaking research dossier] -. creative reference .-> A
```

This is a reconstruction from retained project records, not a complete execution trace. The dossier provided filmmaking context; whether each document influenced the actual generation cannot be demonstrated. No model weights, seed, latent trajectory, generation configuration beyond the logged parameters, or provider internals were recovered.

## Inputs and generation

The historical generation records show `seedance_2_5`, `omni_reference`, 26 seconds, 16:9, 720p, generated audio and five image references: black-and-gold hero, red rival, black-and-turquoise rival, navy/red rival, and a driver/suit sheet. The prompt asks for a dry floodlit circuit, a moving aerial opening, traffic, Ferrari pursuit, a driver insert and a single off-screen commentator. Two logged prompts are in [history](history/recovered_26_second_prompts.md). The exact job matching the supplied file remains unverified.

## Presentation architecture

The web experience is a static HTML/CSS/JavaScript site. A standard HTML5 video element reads the MP4 directly; all imagery is local and the gallery reads a static manifest. No server API, database, analytics, account, external font, or provider key is required. A static host can serve the files unchanged. Browser-supported H.264/AAC playback is required.

## Data flow and boundaries

Inputs are user-supplied/recovered stills and Markdown. A hosted provider generated the race video; the project does not contain a local renderer or the provider's generation pipeline. The delivered MP4 and reference images are archived assets. File hashes in [provenance](PROVENANCE.md) identify the copy, not the person or copyright owner depicted.

## Further reading

[Higgsfield: using Seedance](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-seedance) and [Seedance 2.5 reference-to-video documentation](https://open.higgsfield.ai/models/bytedance/seedance-2.5/reference-to-video/api-reference). Current provider features may differ from the historical interface.
