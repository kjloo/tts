# Qwen3-TTS Project Specification

## Overview
The Qwen3-TTS project is an open-source text-to-speech generation tool optimized for Apple Silicon (MLX) that uses Qwen3 models. It provides both voice cloning (from local datasets) and voice design (via prompt descriptions) capabilities, with MP3 output for space efficiency.

## Architecture
- **Backend**: FastAPI server (Python) handling API routes and service logic.
- **Services**: Singleton classes (`DatasetService`, `LanguageService`) for domain logic.
- **CLI**: `run_tts.py` script for local execution with interactive prompts.
- **API**: RESTful endpoints for dataset and language information.

## API Specification
See `server/SPEC.md` for detailed API documentation.

## Contributing
Run `make setup` to install dependencies, then `make interactive` to test the CLI.

## Known Limitations & Future Improvements

### Last-mora clipping on short sentences
Qwen3-TTS sometimes emits EOS in the middle of the final syllable (upstream [QwenLM/Qwen3-TTS#55](https://github.com/QwenLM/Qwen3-TTS/issues/55), unresolved). Most noticeable on short Japanese/Korean input; per-take rate is speaker-dependent (~4-20% reported for ICL clone). A separate deterministic clipping path — mlx-audio counting codebook-id-0 frames as padding and trimming ~80ms per frame off the audio tail — was fixed upstream in mlx-audio 0.6.5 (see `requirements.txt` pin).

Candidate mitigations, ranked by fit for the ICL clone path:
1. **Tail-energy check + retry**: if the last ~80 ms of output is still loud (e.g. RMS above -35 dBFS), regenerate with different sampling params (up to N retries, keep the quietest ending). App-level, works for both modes. Reference: `jinhwan000/qwen3-tts-1.7b-base-ov` model card, which recovered 97/104 flagged endings with in-decoder rewinding.
2. **In-decoder rewind-and-resample**: at EOS, if the last frame is loud, rewind ~3 codec frames and resample them. Highest fidelity but requires patching `mlx_audio`'s generation loop.
3. **Trailing text pad**: append an unspoken suffix (` ^.` or `………`) to short text. Works for x-vector/CustomVoice paths but delays EOS under ICL clone (~30% of takes gain a >=0.5 s silence tail) — only worth trying for voice-design mode.
4. **Sentence splitting for long input**: split on sentence boundaries, generate each, concatenate. Helps long inputs but does not fix the last sentence's ending.

Avoid: padding output with silence to a minimum duration (adds dead air without restoring the clipped mora — tried and reverted) and `min_new_tokens`-style EOS suppression (reported silently ineffective in community attempts).

### Reference dataset hygiene (clone mode)
- Refs of ~3-10 s with low noise; accurate `ref_text` including punctuation.
- End each reference in ~0.5 s of clean silence — a mid-word ending bleeds its phoneme into the start of every generated take (phoneme bleed-through).
- For Japanese, prefer refs containing devoiced consonants (k/s/t/h/p), long vowels, geminate and nasal morae for stability.

### Japanese text preprocessing
Kanji input can be misread. Consider optional MeCab/pyopenjtalk preprocessing (kanji to hiragana reading, accent marks) before generation; see community fork "Qwen3-TTS-JP-MeCab" for a working approach.

## License
MIT License.