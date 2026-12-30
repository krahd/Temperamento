# TOScript+ to Score

Primary source: `toscript-plus-to-score.tom`.

This package demonstrates the semantic path `TOScript+ → TOScript Core → MusicXML → TOScript Core`. The final canonical program is byte-identical to the first canonical TOScript representation.

```bash
temperamento compile toscript-plus-to-score.tom
temperamento score toscript-plus-to-score.tos --output toscript-plus-to-score.musicxml
temperamento compile toscript-plus-to-score.musicxml
temperamento decompile toscript-plus-to-score.musicxml
temperamento render toscript-plus-to-score.musicxml --out-dir rendered --formats mscz,pdf,mp3
```

`toscript-plus-to-score-roundtrip.tos` and `toscript-plus-to-score-roundtrip.tom` are regenerated from `toscript-plus-to-score.musicxml`. The MusicXML score is a canonical realisation generated from the textual source. `manifest.json` records each source and derived role.

MuseScore or another notation application supplies engraving and playback. Audio-to-score transcription may be performed by third-party systems, but it is not part of Temperamento's deterministic semantics and is therefore not treated as a verified inverse.
