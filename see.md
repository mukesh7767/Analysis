# Short-Form Video OSS Reverse-Engineering Report

## TL;DR

**Canonical pipeline:** `input → (LLM script | viral clip-select) → TTS/source audio → word timing (Whisper) → visuals (Pexels | source crop | AI | screenshots) → captions → compose (MoviePy | FFmpeg | Remotion) → 9:16 H.264 → optional metadata/upload`.

**Three biggest divergences:** (1) **Faceless generate** vs **long-form clip** vs **agent/Remotion craft**. (2) **Composition:** MoviePy/FFmpeg (fast) vs Remotion (best captions/overlays). (3) **Script ownership:** in-pipeline LLM (MoneyPrinterTurbo) vs agent-supplied scenes (short-video-maker) vs prompt-only skills (no renderer).

**Recommended stack:** MoneyPrinterTurbo provider registry + short-video-maker MCP/`{text, searchTerms[]}` contract + openshorts/Anil/claude-shorts virality scoring for clip mode + Remotion karaoke captions; Edge/Kokoro TTS; Redis jobs; youtube-skills packaging. Avoid AGPL (OpenMontage empty locally anyway) and Remotion company-license surprises.

---

## Evidence scope

| Depth | Repos |
|-------|--------|
| **Local source** | MoneyPrinterTurbo, NarratoAI, NarratoAI-AI, short-video-maker, openshorts, SaarD00 + GrayCommit AYSG, video-shotcraft, claude-shorts, claude-code-video-toolkit, youtube-skills, youtube-shorts-factory, ai-video-generator-claude, AdForge, remotion-claude-video, code-to-video-remotion, frame_studio, llm-video-maker, marketing-studio, remotion-superpowers, YT-Videos-Agent |
| **GitHub raw** | Anil-matcha `highlights.py` |
| **Framework** | Remotion (substrate, not a shorts product) |
| **Weak/empty** | OpenMontage (local clone empty), KYBvWHxW (minor fork of NarratoAI, not cloned) |

---

# PHASE 1 — Per-Repo Profiles

## 1. MoneyPrinterTurbo (~116.8k ⭐, MIT)

**Stack:** Python 3.11+, MoviePy, FastAPI, Streamlit, edge-tts, faster-whisper, litellm/openai/google-genai, redis. Entry: `main.py` → `app.asgi:app`; `webui/Main.py`; `cli.py`.

**Pipeline** (`app/services/task.py` `_run_pipeline`):
1. script → 2. terms → 3. audio → 4. subtitle → 5. materials → 6. video → 7. optional cross-post

```mermaid
flowchart LR
  T[Topic] --> S[LLM Script]
  S --> K[Search Terms]
  K --> A[TTS]
  A --> C[Edge/Whisper Captions]
  C --> M[Pexels/Pixabay/…]
  M --> V[MoviePy+FFmpeg]
  V --> O[MP4 / Upload-Post]
```

**Prompts (verbatim)** — `app/services/llm.py`:

```
# Role: Video Script Generator
## Goals:
Generate a script for a video, depending on the subject of the video.
## Constrains:
1. the script is to be returned as a string with the specified number of paragraphs.
2. do not under any circumstance reference this prompt in your response.
3. get straight to the point, don't start with unnecessary things like, "welcome to this video".
4. you must not include any type of markdown or formatting in the script, never use a title.
5. only return the raw content of the script.
6. do not include "voiceover", "narrator" or similar indicators...
7. you must not mention the prompt, or anything about the script itself...
8. respond in the same language as the video subject.
```

Terms: JSON array of 1–3 word **English** stock queries from subject+script (`generate_terms`).

**TTS:** Voice-prefix router in `voice.tts` (Edge, Azure, ElevenLabs, SiliconFlow, …).  
**Captions:** `subtitle_provider` = `edge` | `whisper`; Whisper SRT corrected to script via `subtitle.correct`.  
**Compose:** `video.combine_videos` / `generate_video`; transitions in `video_effects.py`.  
**Data:** `VideoParams` (`app/models/schema.py`) — subject, script, terms, aspect 9:16/16:9/1:1, concat mode, clip duration, voice/bgm/subtitle style.  
**Extensibility:** `LLM_PROVIDER_REGISTRY`, `_VIDEO_MUSIC_PROVIDERS`, `stop_at` stages.  
**Weaknesses:** Keyword–visual mismatch; Whisper large cost; no Edge→Whisper fallback; optional open API.

---

## 2. Remotion (`remotion-dev/remotion`)

**Identity:** React-based video framework (`renderMedia`, compositions, `@remotion/captions`, transitions). **Not** a Shorts generator. Free for individuals / ≤3-person companies; larger orgs need Remotion company license. Used as substrate by short-video-maker, openshorts, claude-shorts, marketing-studio, AdForge, frame_studio, code-to-video-remotion, remotion-superpowers.

---

## 3. video-shotcraft (MIT)

**Identity:** Claude skill + Remotion shot-recipe library. Modes in `SKILL.md`: template / autonomous / co-creation. **Landscape 1920×1080** (`template/src/Root.tsx`), not a 9:16 factory.  
**Pipeline:** brief → styleframe → shot cards → storyboard → Playwright capture → Remotion → SFX → review.  
**Prompts:** Agent reads markdown cards — no single LLM system prompt string.  
**Unique:** Recipe cards + `PageCam` layout coords + deterministic RNG.

---

## 4. Anil-matcha/AI-Youtube-Shorts-Generator (~4.7k ⭐, MIT claimed)

**Identity (GitHub source):** Long-form → viral Shorts. CLI `main.py`; API (MuAPI) or local (yt-dlp + faster-whisper + OpenAI/Gemini + OpenCV crop).

**Pipeline:** download → whisper → content-type detect → chunk if >30min → LLM highlights → dedupe (>50% overlap) → top-N → autocrop.

**Prompts** (`shorts_generator/highlights.py`):

- `VIRALITY_CRITERIA`: hook moments, emotional peaks, opinion bombs, revelations, conflict, quotables, story peaks, practical value.
- `HIGHLIGHT_SYSTEM_PROMPT`: elite short-form editor; open with strong hook in first 3s; duration sweet spot **45–90s** (20–44 or 91–180 exceptions); score 0–100; JSON `{highlights:[{title,start_time,end_time,score,hook_sentence,virality_reason}]}`.

**Not in local clones** (local AYSG is SaarD00/GrayCommit faceless).

---

## 5. claude-code-video-toolkit (MIT)

**Identity:** Production workspace — Remotion templates + moviepy `concept-explainer-short` + Python tools (ElevenLabs/Qwen TTS, ACE-Step music, FLUX/Ideogram, LTX). Agent skills under `.claude/skills/`.  
**Short contract:** `scenes.json` → VO → captions → `build.py`. Timing ~150 WPM in `CLAUDE.md`.  
**Unique:** Full agent “video OS”; audio-anchored timelines.

---

## 6. marketing-studio (~217 ⭐, MIT)

**Identity:** Claude plugin/engine. `/marketing` → brand tokens → Playwright demo → Remotion launch/social/OG + ElevenLabs + judges.  
**Data:** zod `brandSchema` / `briefSchema` in `studio/src/lib/`.  
**Unique:** `judge-drift` (set-level brand QA), Mission Control approvals, word-locked A/V sync, copy linter.  
**Weaknesses:** Operational complexity; Remotion company license caveat.

---

## 7. short-video-maker (~1.3k ⭐, MIT)

**Identity:** TS Remotion factory. REST + MCP. **No in-repo LLM.**

**Pipeline** (`ShortCreator.createShort`): Kokoro → whisper.cpp captions → Pexels → Remotion → H.264.

**Contract** (`src/types/shorts.ts`):
```ts
sceneInput = { text: string, searchTerms: string[] }
```

**Libs:** `libraries/Kokoro.ts`, `Whisper.ts`, `Pexels.ts`.  
**Unique:** MCP-native agent interface; local free TTS/ASR.  
**Weaknesses:** English-only TTS; serial queue.

---

## 8. remotion-superpowers (~114 ⭐, MIT)

**Identity:** Claude plugin — 5 MCPs (KIE/Suno/ElevenLabs, TwelveLabs, Pexels, Replicate). Commands `/create-video`, `/create-short`. No shipped Remotion template; agents write into host project.  
**Unique:** TwelveLabs **review-after-render** loop.  
**Weaknesses:** Many paid APIs; quality = agent adherence.

---

## 9. claude-shorts (MIT)

**Identity:** `/shorts` skill + Python/Node. Whisper → Claude scoring → approve → `snap_boundaries.py` → Remotion captions → platform encode.

**Rubric** (`references/scoring-rubric.md`): hook 0.30, coherence 0.25, emotion 0.20, value 0.15, payoff 0.10; min 60; 15–55s.  
**Unique:** Interactive approve; silence snap; cursor-tracked screencast reframe.

---

## 10. OpenMontage

**Local clone empty** (no source / no HEAD). AdForge expects `../OpenMontage/remotion-composer`. Upstream claims AGPL-3.0 agentic studio — **do not vendor into closed SaaS without legal review**. Treat as **not verified** locally.

---

## 11. AdForge (MIT)

**Identity:** FastAPI campaign studio + CLI. Gemini analyze → timeline → script → multi-TTS → FFmpeg grade/stitch → Remotion overlays → ducking mixer.

**Prompts:** analyzer / stock queries / timeline / scriptwriter in `pipeline/*.py` (JSON-only commercial ad prompts — quoted in deep-dive).  
**Weakness:** Remotion stage broken without OpenMontage sibling; hardcoded Windows Node path in `renderer.py`.

---

## 12. llm-video-maker (MIT)

**Identity:** Agent skills `/make-video`, `/edit-video` on **HyperFrames** (not Remotion). Stages −1…7 in `skills/make-video/SKILL.md`. Schema `skills/make-video/schema.json`. Kokoro TTS, Pexels optional.  
**Unique:** Facts grounding, transcript-locked mode, chapter `/edit-video`, vision validate gate.

---

## 13. remotion-claude-video

**Identity:** Skill pack + `PROMPTS.md` cookbook. **No runnable Remotion app.** No LICENSE file. Agent creates projects on demand.

---

## 14. code-to-video-remotion

**Identity:** Remotion template driven by typed `src/content.ts` / `VideoContent` (`src/types.ts`). Gemini TTS via `scripts/generate-voiceover.ts`. Package `"UNLICENSED"`.  
**Unique:** Single content file as agent API; tutorial + publish scripts.

---

## 15. frame_studio

**Identity:** Next.js + Gemini plan→codegen→fix loop → **browser** `@remotion/web-renderer`. Zod `BriefSchema`/`SceneSchema` in `packages/pipeline/src/schemas.ts`. System prompts in `prompts/planSystemPrompt.ts`, `codegenSystemPrompt.ts`, `fixSystemPrompt.ts`, `editSystemPrompt.ts`.  
**Unique:** Zero server render cost (WebCodecs). No LICENSE found.

---

## 16. YT-Videos-Agent (MIT)

**Identity:** LangGraph + Streamlit. Trending topic → Gemini prompt → **Veo 3** 8s → HITL → YouTube upload (`graph.py` nodes).  
**Prompt** (`nodes/prompt_generator.py`): immersive Shorts prompt &lt;100 words with sound/texture.  
**Weaknesses:** Random trending pick; Veo often 16:9 despite Shorts branding; machine-specific `gsutil` path.

---

## 17. NarratoAI / linyqh (~10.9k ⭐, MIT)

**Identity:** Film/drama **commentary** (not stock faceless). Streamlit `webui.py`. Vision keyframes → `ScriptProcessor` narration → OST review → edge-tts → Whisper SRT → MoviePy.

**Data:** `{timestamp, picture, narration, OST: 0|1|2}`.  
**Prompt:** inline `_get_default_prompt()` HKRR humor口播 (`app/utils/script_generator.py`).  
**Weaknesses:** JianYing export planned/not present; SDP binaries opaque.

---

## 18. openshorts (~3.5k ⭐, license “Other”)

**Pipeline:** yt-dlp → faster-whisper → scenes → Gemini SCORE then DETAIL (`gemini_worker.py`) → cut → face/layout reframe → ASS/Remotion → optional ElevenLabs dub → Upload-Post/MCP.

**SCORE prompt** (verbatim core): “THE 2-SECOND TEST is the main criterion…” → windows with score 0–100.  
**DETAIL:** clip bounds, standalone coherence, hook playbook, platform copy.  
**Unique:** Heavy Tripod tracker; layout on 12 stills; job drain/handover.

---

## 19. SaarD00 AYSG + local GrayCommit fork (MIT)

**SaarD00** (`AI-Youtube-Shorts-Generator-SaarD00`): Gemini edutainment JSON with **dual** `visual_1`/`visual_2` Pexels terms → edge-tts → FFmpeg A/B + xfade + avatar.

**Local clone** remotes to SaarD00 but forks to GrayCommit: `app:*` screens via `asset_manager.py` / `app_screens.py`; `use_avatar=False`.

---

## 20–22. Prompt packs

| Repo | Role |
|------|------|
| **youtube-skills** | Packaging: titles, Y1–Y11 hooks, retention beats; Publora helpers — no render |
| **ai-video-generator-claude** | 10 Seedance prompt skills — paste prompts only |
| **youtube-shorts-factory** | Korean forensic clone → Story JSON → external Veo pipeline |

---

## 23. KYBvWHxW/NarratoAI

Minor fork of NarratoAI (~2 ⭐). **Not cloned; treat as NarratoAI subset.** Canonical product is **linyqh/NarratoAI**.

## 24. NarratoAI-AI (chaoya-cn)

Older MoneyPrinter-style fork: `webui/Main.py`, Pexels path, **no** vision `ScriptProcessor`. Not the commentary product.

---

# PHASE 2 — Comparison

## Matrix (key columns)

| Stage | MPT | SVM | openshorts | NarratoAI | SaarD00 | Anil | claude-shorts | AdForge | Agent Remotion* |
|-------|-----|-----|------------|-----------|---------|------|---------------|---------|-----------------|
| Script | Multi-LLM | External | N/A | Vision+LLM | Gemini | Highlight LLM | Score only | Gemini | Agent/codegen |
| TTS | Edge+many | Kokoro | Dub EL | Edge | Edge | Source | Source | Multi | EL/Kokoro/Gemini |
| Align | Edge/Whisper | whisper.cpp | f-whisper | f-whisper | N/A | Whisper | Whisper | TTS align | Whisper |
| Assets | Pexels+ | Pexels | Source crop | Source | Pexels×2 | Source | Source | Stock/clips | Pexels/AI/UI |
| Captions | MoviePy | Remotion | ASS/Remotion | MoviePy | N/A | N/A/burn | Remotion | Remotion | Remotion |
| Compose | MoviePy | Remotion | FFmpeg+R | MoviePy | ffmpeg | ffmpeg | FFmpeg+R | FFmpeg+R | Remotion |
| Orch | FastAPI/Redis | Queue+MCP | Async+MCP | Streamlit | CLI | CLI | Agent | FastAPI | Agent |
| Dist | Upload-Post | N/A | Upload-Post | N/A | N/A | JSON URLs | N/A | Local | Varies |

\*marketing-studio, remotion-superpowers, code-to-video, frame_studio, llm-video-maker

## Industry-standard flow

```
Speech/timing master → Whisper-family words → Visuals (stock or crop) → Caption burn/comp → FFmpeg/Remotion mux → 9:16 H.264
```

**Converged libs:** Whisper (alignment), Pexels (cheap B-roll), FFmpeg (cuts/mux), Edge-TTS or Kokoro (cost), Remotion (when captions matter).

## Tradeoffs

| Choice | Wins when | Loses when |
|--------|-----------|------------|
| MoviePy/FFmpeg | Throughput, Python mono-repo | Karaoke captions, brand overlays |
| Remotion | Captions, CTAs, brand motion | CPU/RAM, company license |
| Keyword stock | Cheap MVP | Semantic mismatch |
| Clip scoring | Authentic talking-head Shorts | Needs long-form IP |
| In-pipeline LLM | Simple product | Harder to swap creative agents |
| MCP + thin renderer | Agent ecosystem | No script = incomplete alone |

## Unique steals

1. MPT provider registry + script-ordered materials + subtitle.correct  
2. SVM MCP `{text, searchTerms[]}`  
3. openshorts 2-second SCORE→DETAIL + layout-on-stills  
4. Anil VIRALITY_CRITERIA + chunk/dedupe  
5. claude-shorts weighted rubric + silence snap  
6. NarratoAI OST 0/1/2 commentary interleave  
7. SaarD00 dual visual mid-sentence cut  
8. GrayCommit `app:*` product screens in prompt  
9. marketing-studio judge-drift / Mission Control  
10. remotion-superpowers TwelveLabs review loop  
11. frame_studio plan→codegen→browser render  
12. youtube-skills Y1–Y11 hook formulas  

---

# PHASE 3 — Blueprint

## 1. Architecture

```mermaid
flowchart TB
  I[API / MCP / UI] --> M{Mode}
  M -->|faceless| S[LLM Script+Terms]
  M -->|clip| W[Whisper + Score/Detail]
  S --> TTS[TTS Provider]
  TTS --> AL[Whisper Align]
  AL --> ST[Stock Provider]
  W --> CUT[FFmpeg Cut + Reframe]
  ST --> CAP[Caption Pages]
  CUT --> CAP
  CAP --> REM[Remotion Compose]
  REM --> ENC[Encode 9:16]
  ENC --> PKG[Metadata / Optional Upload]
```

| Stage | Pick | Proven by |
|-------|------|-----------|
| Contracts | Zod/Pydantic scenes | SVM, MPT, frame_studio |
| Script | Multi-LLM + MPT prompts | MPT |
| Clip AI | SCORE/DETAIL + Anil criteria | openshorts, Anil |
| TTS | Kokoro/Edge + EL optional | SVM, MPT |
| Align | faster-whisper | MPT, openshorts |
| Stock | Pexels sequential + jokers | MPT, SVM |
| Captions | Remotion karaoke | SVM, claude-shorts |
| Queue | Redis + resume manifests | MPT, openshorts |
| Package | Hook/title skills | youtube-skills |

## 2. Data model

```ts
Project { id, mode: "faceless"|"clip", aspect, brief, scenes[], timeline[], status, publish? }
Scene {
  id, text, searchTerms?, visualRefs?,
  audio?: { path, durationMs },
  captions?: { text, startMs, endMs }[],
  score?, sourceWindow?: { startSec, endSec },
  ost?: 0|1|2  // commentary mode
}
TimelineItem { sceneId, startMs, endMs, videoPath, transition?, overlays? }
```

## 3. Provider abstraction

Follow **MoneyPrinterTurbo** (`llm_provider.py`, voice-prefix TTS, `_VIDEO_MUSIC_PROVIDERS`):

```python
class LLMProvider(Protocol):
    def complete(self, system: str, user: str) -> str: ...
class TTSProvider(Protocol):
    def synthesize(self, text: str, voice: str, rate: float) -> AudioAsset: ...
class StockProvider(Protocol):
    def search(self, terms: list[str], orientation: str, min_dur: float) -> list[Clip]: ...
class Aligner(Protocol):
    def align(self, audio: str, script: str | None) -> list[Word]: ...
```

## 4. Avoid

- Random stock without script order  
- Prompt skills without a renderer as “the product”  
- Dual caption pipelines without one source of truth  
- AGPL / empty OpenMontage coupling  
- Non-resumable queues for paid API work  
- Assuming Remotion is free for large companies  

## 5. Differentiation gaps

Brand **set** consistency · post-render quality scoring · real multi-language karaoke · live trend hooks · product-UI truthfulness · unified faceless+clip under one MCP schema.

## 6. MVP roadmap

1. **MVP:** Faceless — MPT script/terms → Edge/Kokoro → Whisper → Pexels sequential → Remotion captions → REST (SVM schema).  
2. **Providers + Redis + social metadata.**  
3. **Clip mode** — openshorts/Anil scoring + face reframe + approve.  
4. **Brand tokens, app screens, packaging, optional upload, review loop.**

---

## License cheat sheet

| License | Examples | Reuse |
|---------|----------|-------|
| MIT | MPT, NarratoAI, SVM, SaarD00, AdForge, toolkit, marketing-studio, remotion-superpowers, YT-Videos-Agent, llm-video-maker | Code OK |
| Remotion terms | Remotion engine | Company license if >3 employees |
| AGPL / empty | OpenMontage | Avoid for closed SaaS |
| UNLICENSED / none | code-to-video-remotion, remotion-claude-video, frame_studio | Ideas only until clarified |
| Other | openshorts | Read LICENSE before shipping forks |