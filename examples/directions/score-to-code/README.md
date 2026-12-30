# Score to Code

Primary source: `score-to-code.musicxml`.

This package demonstrates the semantic path `MusicXML → TOScript Core → MusicXML → TOScript Core`. The final canonical program is byte-identical to the first canonical TOScript representation.

```bash
temperamento compile score-to-code.musicxml
temperamento score score-to-code.tos --output score-to-code-canonical.musicxml
temperamento compile score-to-code-canonical.musicxml
temperamento decompile score-to-code-canonical.musicxml
temperamento render score-to-code.musicxml --out-dir rendered --formats mscz,pdf,mp3
```

`score-to-code-roundtrip.tos` and `score-to-code-roundtrip.tom` are regenerated from `score-to-code-canonical.musicxml`. The hand-authored primary MusicXML and the generated canonical MusicXML are kept as separate files. `manifest.json` records each source and derived role.

MuseScore or another notation application supplies engraving and playback. Audio-to-score transcription may be performed by third-party systems, but it is not part of Temperamento's deterministic semantics and is therefore not treated as a verified inverse.
