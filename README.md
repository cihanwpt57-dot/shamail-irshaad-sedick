# Tirmidhi's Shama'il Muhammadiyya Explained – Transkripte

Automatische Transkripte der YouTube-Playlist
[Tirmidhi's Shama'il Muhammadiyya Explained](https://www.youtube.com/playlist?list=PLDtMuJubWYXg)
von Shaykh Irshaad Sedick: Erläuterung der *al-Shamā'il al-Muḥammadiyya* von Imam al-Tirmidhi
(Gestalt, Kleidung, Essen, Charakter und Gottesdienst des Propheten ﷺ).

- **38 Vorträge, rund 31.9 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Englisch), November 2026
- Inoffizielle, automatisch erzeugte Transkripte zum Studium. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Vorträge in Playlist-Reihenfolge, mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Vortrag**, z. B. `vortraege/021-the-prophets-fragrance.md`. Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 10 Vorträgen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Vortrag (JSON): Segmente mit Start/Ende, `avg_logprob` und Wortzeiten (`w` Wort, `s`/`e` Start/Ende in s, `p` Wahrscheinlichkeit) |
| [werkzeuge/](werkzeuge/) | `transcribe.py` (Kaggle-Skript) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.
Die Dateinummer ist die Playlist-Position (gleich der Nummer im Videotitel).

## Entstehung

- Audio: yt-dlp 2026.10.26 bzw. 2026.11.23, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, Kaggle mit 2× Tesla T4
- Parameter: `language="en"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, keine `hotwords`, `temperature` Standard
- Keine Nachkorrektur. Absätze: Umbruch ab 60 s nach einem Satzende (`.?!`), spätestens nach 120 s;
  die Zeitmarke ist der Start des ersten Segments.
- Zeitraum: 27.11.2026 (Teil 1) bis 28.11.2026 (Teil 2, nach ca. 25 h in der Kaggle-Warteschlange)

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen. Eigennamen und arabische Begriffe (Hadith-Texte,
  Überliefererketten) sind lautschriftlich und oft fehlerhaft geschrieben.
- Arabische Rezitationen gibt Whisper teils nur als „Arabic“ wieder (z. B. Vortrag 17 bei ca. 38:08).
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
