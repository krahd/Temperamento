# Bidirectional examples

These packages separate three authoritative semantic representations from derived media:

1. `TOScript+ ↔ TOScript Core`
2. `TOScript Core ↔ MusicXML`
3. `MusicXML → engraved sheet and playback` through MuseScore or another notation system

- [`score-to-code`](score-to-code/) begins with the existing arithmetic MusicXML source and separately generates a canonical MusicXML realisation from the decoded Core.
- [`toscript-to-score`](toscript-to-score/) begins with canonical TOScript Core.
- [`toscript-plus-to-score`](toscript-plus-to-score/) begins with ergonomic TOScript+.

Every package records the exact primary path, lowered Core, canonical score, byte-identical round trip, expected execution, deterministic reference audio, execution audio, and inspection artefacts. Third-party audio-to-score transcription is permitted as an exploratory input route but is not a deterministic Temperamento inverse.
