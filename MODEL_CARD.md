# Thorsten (Buchstaben) – deutsche Ansage-Stimme des Fahrplaners

> **Hinweis (25.12.2026): Herkunft des Startmodells wird geklärt.** Die Stimme wurde aus dem
> Piper-Modell `thorsten-medium` weitertrainiert. Dessen [Modellkarte](https://huggingface.co/rhasspy/piper-voices/blob/main/de/de_DE/thorsten/medium/MODEL_CARD)
> nennt eine CC0-Basis (`rdh`). Thorsten Müller [schreibt dagegen](https://www.thorsten-voice.de/neuigkeiten/2026-12-20-thorsten-voice-piper-cc0),
> seine bisherigen Piper-Stimmen bauten auf `lessac` auf, dessen Datensatz eine eingeschränkte Lizenz hat.
> Bis das geklärt ist, ist die Angabe CC0 für das Modell nicht gesichert, vor allem für kommerzielle Nutzung.
> Die Trainingsdaten selbst sind CC0. Eine neue Fassung auf Basis von
> [Thorsten-Voice/Piper-Base](https://huggingface.co/Thorsten-Voice/Piper-Base) (CC0) ist in Arbeit.

Modell: VITS (Piper-Architektur, medium), Eingabe Buchstaben statt Lautschrift –
läuft in sherpa-onnx 2.x ohne espeak-ng (phonemeCodepoints = Kleinbuchstaben).
Sprecher: 0 = fluss (Datensatz 2022.10), 1 = deutlich (Datensatz 2021.02).

Trainingsdaten: Thorsten-Voice, Thorsten Müller – CC0 1.0
  2022.10: https://zenodo.org/records/7265581
  2021.02: https://zenodo.org/records/5525342
Start-Checkpoint: Piper thorsten-medium (rhasspy/piper-voices, MIT; Daten CC0).
Training und Export: Fahrplaner (T439), Code archiviertes rhasspy/piper (MIT).
Lizenz dieses Modells: CC0 1.0 (Gemeinfreiheit), ohne Gewähr.
