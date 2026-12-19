# Kursplan [Modulname] ([Modulkürzel])

<!-- TODO VERANSTALTUNG: Platzhalter durch die Planung des Kurses ersetzen und nicht benötigte Zeilen entfernen; diesen Kommentar anschließend löschen. Der Skill kurs-planen füllt diese Gliederung. -->

Planungsdokument für Lehrende und KI-Tools, Stand [Datum]. Die Kursstartseite in der [README.md](README.md) fasst Kursrahmen, Lernziele und Einheitenfolge knapp für Studierende zusammen. Dieses Dokument enthält die ausführliche Planung und die kursspezifischen Festlegungen. Es gehört nicht zur Website; in einem öffentlichen Repository ist es dennoch lesbar.

## Grundlagen der Planung

| Quelle bzw. Entscheidung | Inhalt | Status |
|--------------------------|--------|--------|
| Modulhandbuch [Modulkürzel] „[Modulname]“, [Fassung bzw. Stand] | [Workload mit Präsenz- und Selbststudium, Lehr- und Prüfungsform, Qualifikationsziele, Inhalte, Literatur] | Verbindliche Vorgabe |
| Angaben der Lehrenden | [Terminstruktur, Prüfungsform und Hilfsmittel, Werkzeuge, zentrale Literatur, zulässige Abweichungen vom Modulhandbuch] | Verbindliche Vorgabe für diesen Kurs |
| [Weitere Quelle, etwa Gliederung des Vorjahres] | [Inhalt] | [Status] |

Verbindliche Vorgaben, didaktische Entscheidungen und Annahmen bleiben unterscheidbar. Fehlende Angaben werden als offen gekennzeichnet, nicht erfunden.

## Zeitbudget und Ablauf einer Einheit

[Anzahl der Einheiten, Unterrichtseinheiten je Einheit, Dauer ohne Pausen; Annahmen kennzeichnen.]

Jede Einheit folgt dem [Standardablauf](vorlesungen/AGENTS.md#aufbau-einer-vorlesungseinheit); Abweichungen stehen unter [Kursspezifische Festlegungen](#kursspezifische-festlegungen).

| Phase | Dauer | Inhalt |
|-------|------:|--------|
| Wiederholungsquiz | [min] | [Anzahl] Fragen zur vorherigen Einheit in QuizAcademy (`quizacademy/einheit_NN.csv` der vorherigen Einheit), [Antwortzeit] je Frage, anschließend kurze Besprechung häufiger Fehler; läuft vor den Folien und wird dort nicht erwähnt. In Einheit 1 stattdessen Kursorganisation. |
| Einstiegsfrage | [min] | Aktivierende Frage zum neuen Thema; Antworten mit Begründung sammeln, Auflösung im Verlauf oder im Abschluss |
| Themenblöcke | [min] | Zwei bis drei Blöcke aus Erarbeitung und abschließender Übung (Übung A, B, …) mit Besprechung |
| Abschluss | [min] | Auflösung der Einstiegsfrage, Zusammenfassung, Aufgaben des Übungsblatts für das Selbststudium |

## Abdeckung des Modulhandbuchs

| Inhalt bzw. Qualifikationsziel laut Modulhandbuch | Einheit | Bemerkung |
|---------------------------------------------------|---------|-----------|
| [Inhalt] | [Nummer] | [Schwerpunkt oder begründete Abweichung] |

## Literatur, Werkzeuge und technische Annahmen

- Zentrale Literatur mit Auflage: [Autor:innen, Werktitel, Auflage]
- Werkzeuge mit Version und Einsatz: [Werkzeug, Version, ab Einheit]
- Soweit relevant: Sprache und Standard, Zielplattform, Toolchain und Compileroptionen, Zeitmodell

## Einheiten im Detail

### Einheit 1 – [Thema]

- Lernziele: [zwei bis vier beobachtbare Lernziele]
- Einstiegsfrage: [Frage, erwartete Vorstellungen, spätere Auflösung]
- Themenblöcke: [Block 1 mit Übung A, Block 2 mit Übung B, gegebenenfalls Block 3 mit Übung C; jeweils Erarbeitung und Übung in Minuten]
- Übungsblatt: [`labs/lab_01_thema.qmd`; Aufgaben 1 bis 2 als Übung A und B, Aufgabe 3 für das Selbststudium, Umfang]
- Quiz: [Themen; `quizacademy/einheit_01.csv`, eingesetzt zu Beginn von Einheit 2]
- Literatur: [geprüfte Fundstellen]

## Selbststudium

[Aufteilung der Selbstlernzeit laut Modulhandbuch, etwa Übungsblätter, Nacharbeit und Prüfungsvorbereitung; Umfang je Übungsblatt.]

## Prüfungsbezug

[Prüfungsform, Dauer und Hilfsmittel; Aufgabenarten und ihre Zuordnung zu den Lernzielen; Probeklausur.]

## Kursspezifische Festlegungen

Festlegungen, mit denen dieser Kurs von den allgemeinen Regeln in [AGENTS.md](AGENTS.md), den Bereichsregeln und den Skills abweicht oder sie ergänzt, stehen ausschließlich hier. Die allgemeinen Regeldateien bleiben unverändert, damit spätere Template-Aktualisierungen ohne Konflikte übernommen werden können. Fachliche Korrektheit, Quellenbelege und die Trennung von Lösungen gelten unabhängig davon.

| Bereich | Festlegung | Begründung und Datum |
|---------|------------|----------------------|
| [Bereich, etwa Folienlayout, Übungsblätter, Programmierprojekte, Quiz] | [Festlegung] | [Begründung, Datum der Entscheidung] |

## Begriffe

Bevorzugte Bezeichnungen, Synonyme und ihre Einführung stehen im [Kursglossar](GLOSSAR.md).

## Offene Punkte und nötige Entscheidungen

- [Offener Punkt mit benötigter Entscheidung]
