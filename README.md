# Ab hier – Ansage-Stimmen

Offene Ansage-Stimmen der ÖPNV-App **Ab hier**. Sie laufen offline auf dem Gerät mit
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 2.x – **ohne espeak-ng** (keine GPL-Bausteine):
Die Modelle bekommen Buchstaben statt Lautschrift.

## Stimmen

| Paket | Sprache | Sprecher | Größe | SHA-256 |
|---|---|---|---|---|
| `vits-fp-de_DE-thorsten_buchstaben-medium.tar.bz2` | Deutsch | 0 = fließend, 1 = deutlich | 73 074 396 Bytes | `aedf3fbfbf8d4a729e0b6e2b57fa19ca78c245da3db30442cb2718506a9d0bbc` |

Download: unter [Releases](../../releases). Details zu Daten und Training: [MODEL_CARD.md](MODEL_CARD.md).

### Nutzung in sherpa-onnx 2.x

VITS-Modell mit `tokens.txt`; Text klein schreiben, Zahlen/Abkürzungen ausschreiben,
`phonemeCodepoints` = Zeichen aus `tokens.txt` (kein `dataDir`, kein Lexikon).

## Lizenz

Modelle: **CC0 1.0** (gemeinfrei), ohne Gewähr – siehe [LICENSE](LICENSE).
Trainingsdaten: Thorsten-Voice von Thorsten Müller (CC0 1.0). Start-Checkpoint: Piper thorsten-medium (MIT).
Dank an Thorsten Müller für die freien Sprachdaten.

---

*English:* Free, offline announcement voices for the German public-transport app “Ab hier”, usable with sherpa-onnx 2.x without espeak-ng (character input). Models are CC0 1.0; training data Thorsten-Voice (CC0), base checkpoint Piper (MIT).
