# Ab hier – Ansage-Stimmen

Offene Ansage-Stimmen der ÖPNV-App **Ab hier**. Sie laufen offline auf dem Gerät mit
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 2.x – **ohne espeak-ng** (keine GPL-Bausteine):
Die Modelle bekommen Buchstaben statt Lautschrift.

> **Hinweis (25.12.2026): Herkunft des Startmodells wird geklärt.** Die Stimme wurde aus dem
> Piper-Modell `thorsten-medium` weitertrainiert. Dessen [Modellkarte](https://huggingface.co/rhasspy/piper-voices/blob/main/de/de_DE/thorsten/medium/MODEL_CARD)
> nennt eine CC0-Basis (`rdh`). Thorsten Müller [schreibt dagegen](https://www.thorsten-voice.de/neuigkeiten/2026-12-20-thorsten-voice-piper-cc0),
> seine bisherigen Piper-Stimmen bauten auf `lessac` auf, dessen Datensatz eine eingeschränkte Lizenz hat.
> Bis das geklärt ist, ist die Angabe CC0 für das Modell nicht gesichert, vor allem für kommerzielle Nutzung.
> Die Trainingsdaten selbst sind CC0. Eine neue Fassung auf Basis von
> [Thorsten-Voice/Piper-Base](https://huggingface.co/Thorsten-Voice/Piper-Base) (CC0) ist in Arbeit.

## Stimmen

| Paket | Sprache | Sprecher | Größe | SHA-256 |
|---|---|---|---|---|
| `vits-fp-de_DE-thorsten_buchstaben-medium.tar.bz2` | Deutsch | 0 = fließend, 1 = deutlich | 73 074 396 Bytes | `aedf3fbfbf8d4a729e0b6e2b57fa19ca78c245da3db30442cb2718506a9d0bbc` |

Download: unter [Releases](../../releases). Details zu Daten und Training: [MODEL_CARD.md](MODEL_CARD.md).

### Nutzung in sherpa-onnx 2.x

VITS-Modell mit `tokens.txt`; Text klein schreiben, Zahlen/Abkürzungen ausschreiben,
`phonemeCodepoints` = Zeichen aus `tokens.txt` (kein `dataDir`, kein Lexikon).

## Lizenz

Modelle: **CC0 1.0** (gemeinfrei), ohne Gewähr – siehe [LICENSE](LICENSE) und den Hinweis oben zur Herkunft.
Trainingsdaten: Thorsten-Voice von Thorsten Müller (CC0 1.0). Start-Checkpoint: Piper thorsten-medium (MIT).
Dank an Thorsten Müller für die freien Sprachdaten.

---

*English:* Free, offline announcement voices for the German public-transport app “Ab hier”, usable with sherpa-onnx 2.x without espeak-ng (character input). Models are CC0 1.0; training data Thorsten-Voice (CC0), base checkpoint Piper (MIT).

> **Note (2026-12-25): origin of the base checkpoint under review.** This voice was fine-tuned from Piper
> `thorsten-medium`. Its [model card](https://huggingface.co/rhasspy/piper-voices/blob/main/de/de_DE/thorsten/medium/MODEL_CARD) names a CC0 base (`rdh`), while Thorsten Müller
> [states](https://www.thorsten-voice.de/neuigkeiten/2026-12-20-thorsten-voice-piper-cc0) that his earlier Piper voices were based on `lessac`,
> whose dataset has a restricted license. Until this is resolved, the CC0 status of the model is not certain,
> especially for commercial use. A new version based on Thorsten-Voice/Piper-Base (CC0) is in progress.
