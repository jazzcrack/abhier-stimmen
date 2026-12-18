# Thorsten (Buchstaben) – deutsche Ansage-Stimme des Fahrplaners

Modell: VITS (Piper-Architektur, medium), Eingabe Buchstaben statt Lautschrift –
läuft in sherpa-onnx 2.x ohne espeak-ng (phonemeCodepoints = Kleinbuchstaben).
Sprecher: 0 = fluss (Datensatz 2022.10), 1 = deutlich (Datensatz 2021.02).

Trainingsdaten: Thorsten-Voice, Thorsten Müller – CC0 1.0
  2022.10: https://zenodo.org/records/7265581
  2021.02: https://zenodo.org/records/5525342
Start-Checkpoint: Piper thorsten-medium (rhasspy/piper-voices, MIT; Daten CC0).
Training und Export: Fahrplaner (T439), Code archiviertes rhasspy/piper (MIT).
Lizenz dieses Modells: CC0 1.0 (Gemeinfreiheit), ohne Gewähr.
