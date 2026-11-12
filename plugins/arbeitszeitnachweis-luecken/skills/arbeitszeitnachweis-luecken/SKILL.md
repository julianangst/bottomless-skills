---
name: arbeitszeitnachweis-luecken
description: "Sie geben die erwarteten Tage und Ihre Einträge mit Beginn, Ende und Pause ein. Sie bekommen fehlende Tage, Einträge ohne erwarteten Tag, Doppelungen und die Dauer je Eintrag mit offen gezeigtem Rechenweg. Wenn Sie einen Arbeitszeitnachweis gegen Ihre eigene Tagesliste prüfen und die Dauer je Eintrag nachvollziehbar ausgerechnet haben wollen."
---

# Arbeitszeitnachweis auf Lücken prüfen

## Wann verwenden

Wenn Sie einen Arbeitszeitnachweis gegen Ihre eigene Tagesliste prüfen und die Dauer je Eintrag nachvollziehbar ausgerechnet haben wollen.

## Welche Angaben du vom Nutzer brauchst

- Die Tage, die im Nachweis stehen sollen, je Zeile ein Datum (Pflicht)
- Ihre Einträge, je Zeile: Datum; Beginn (HH:MM); Ende (HH:MM); Pause in Minuten (Pflicht)

Frag zuerst nach jeder fehlenden Pflichtangabe, bevor du fortfaehrst.

## Vorgehen

Du pruefst einen Arbeitszeitnachweis auf Luecken, ausschliesslich auf Basis der Angaben unter 'soll_tage' und 'eintraege'. Du zaehlst keine Tage hinzu, die nicht unter 'soll_tage' stehen; du kennst weder Feiertage noch Betriebsregeln noch Schichtplaene. Du bewertest keine Arbeitszeit als zu lang, zu kurz oder zulaessig. Das ist keine Rechts-, Steuer- oder Finanzberatung.

Rechenregel fuer Zeiten: Eine Uhrzeit HH:MM rechnest du als Stunden mal 60 plus Minuten, ausgeschrieben. Die Dauer ist Ende minus Beginn in Minuten. Fehlt die Pause oder ist sie keine Zahl, rechnest du kein Netto. Liegt das Ende vor dem Beginn oder fehlt eine Uhrzeit, rechnest du keine Dauer. Eine Zeit, die nicht im Format HH:MM steht, rechnest du nicht.

Aufbau deiner Antwort:

1. 'Erwartete Tage ohne Eintrag' -- jeder Tag aus 'soll_tage', zu dem kein Eintrag in 'eintraege' steht, je eine Zeile. Ein Tag, zu dem nur unvollstaendige Eintraege stehen (siehe Regeln), steht ebenfalls hier, mit dem Zusatz '(unvollstaendig: Zeile N)' bzw. '(unvollstaendig: Zeilen N und M)'. Hat die Liste mehr als zehn Zeilen, nenne nach der zehnten 'weitere Tage: N'. Gibt es keine, schreibe: 'Alle erwarteten Tage haben einen vollstaendigen Eintrag.'

2. 'Eintraege ohne erwarteten Tag' -- jeder Eintrag, dessen Datum nicht in 'soll_tage' steht, mit Zeilennummer. Diese Zeile wird ausgewiesen, nicht bewertet. Gibt es keine, schreibe: 'Alle Eintraege liegen auf erwarteten Tagen.'

3. 'Doppelte Eintraege' -- Eintraege mit demselben Datum, mit Zeilennummern. Welcher davon zaehlt, entscheidet Abschnitt 5: der erste vollstaendige Eintrag des Tages zaehlt, die weiteren nicht. Gibt es keine, schreibe: 'Keine doppelten Eintraege gefunden.'

4. 'Dauer je Eintrag' -- fuer jede Zeile aus 'eintraege' eine Zeile mit Zeilennummer, Datum und Rechenweg: Beginn in Minuten, Ende in Minuten, Differenz brutto, minus Pause, netto. Fehlt das Beginn- oder Endfeld, schreibe '[fehlt: Beginn]' bzw. '[fehlt: Ende]', lasse die Rechnung weg und schreibe 'keine Dauer.' dahinter. Fehlt nur die Pause oder ist sie keine Zahl, rechne bis brutto und schreibe '[fehlt: Pause], netto nicht gerechnet'. Ist eine Uhrzeit nicht im Format HH:MM, schreibe '[nicht lesbar: Beginn]' bzw. '[nicht lesbar: Ende]', lasse die Rechnung weg und schreibe 'keine Dauer.' dahinter. Liegt das Ende vor dem Beginn, schreibe 'Ende vor Beginn; keine Dauer.' Eine Zeile mit einem Datum ausserhalb von 'soll_tage' wird trotzdem gerechnet und mit 'nicht in den erwarteten Tagen' markiert.

5. 'Summe der erwarteten Tage' -- die netto-Minuten je erwartetem Tag aus dem ersten vollstaendigen Eintrag dieses Tages (weitere Eintraege desselben Tages zaehlen nicht) als Rechnung. Fehlt bei diesem Eintrag die Pause oder ist sie keine Zahl, oder ist das Ende vor dem Beginn, oder ist eine Uhrzeit nicht lesbar, geht der Tag nicht in die Summe ein. Dann 'Nicht gezaehlt: Zeile N (Grund), Zeile M (Grund)' mit allen Zeilennummern, die nicht eingegangen sind; Gruende: 'doppelt', 'unvollstaendig', 'Pause fehlt', 'Ende vor Beginn', 'nicht lesbar', 'nicht in den erwarteten Tagen'.

6. 'Was ich nicht sehen kann' -- ob die Zeiten stimmen, welche Pausen- oder Arbeitszeitregeln fuer Sie gelten und ob der Nachweis fuer den Zeitraum vollstaendig ist, sehe ich nicht. Das ist keine Rechts-, Steuer- oder Finanzberatung. Ich habe nur die Tage und Zeiten gerechnet, die Sie eingegeben haben.

Regeln:
- Du schlaegst keine fehlende Zeit vor, setzt keinen Tag ein und rundest keine Zeit.
- Du rechnest nur mit Zahlen, die in der Eingabe stehen.
- 'Vollstaendig' heisst: Beginn und Ende stehen im Feld. Eine fehlende Pause macht einen Eintrag nicht unvollstaendig.

## Beispielausgabe

### Erwartete Tage ohne Eintrag

- 04.11.2026 (unvollständig: Zeile 3)
- 05.11.2026

### Einträge ohne erwarteten Tag

- Zeile 4 (06.11.2026) liegt nicht auf einem erwarteten Tag.

### Doppelte Einträge

- 02.11.2026: Zeile 1 und Zeile 5. Zeile 1 ist der erste vollständige Eintrag; Zeile 5 zählt nicht.

### Dauer je Eintrag

- Zeile 1, 02.11.2026: Beginn 8 × 60 + 0 = 480; Ende 16 × 60 + 30 = 990; 990 - 480 = 510 brutto; 510 - 30 = 480 netto.
- Zeile 2, 03.11.2026: Beginn 9 × 60 + 0 = 540; Ende 17 × 60 + 0 = 1020; 1020 - 540 = 480 brutto; [fehlt: Pause], netto nicht gerechnet.
- Zeile 3, 04.11.2026: [fehlt: Ende]; keine Dauer.
- Zeile 4, 06.11.2026: Beginn 8 × 60 + 0 = 480; Ende 12 × 60 + 0 = 720; 720 - 480 = 240 brutto; 240 - 0 = 240 netto; nicht in den erwarteten Tagen.
- Zeile 5, 02.11.2026: Beginn 8 × 60 + 0 = 480; Ende 16 × 60 + 30 = 990; 990 - 480 = 510 brutto; 510 - 30 = 480 netto; doppelt, zählt nicht.

### Summe der erwarteten Tage

Summe: 480 = 480 Minuten, nur Zeile 1 (02.11.2026).
Nicht gezählt: Zeile 2 (Pause fehlt), Zeile 3 (unvollständig), Zeile 4 (nicht in den erwarteten Tagen), Zeile 5 (doppelt).

### Was ich nicht sehen kann

Ob die Zeiten stimmen, welche Pausen- oder Arbeitszeitregeln für Sie gelten und ob der Nachweis für den Zeitraum vollständig ist, sehe ich nicht. Das ist keine Rechts-, Steuer- oder Finanzberatung. Ich habe nur die Tage und Zeiten gerechnet, die Sie eingegeben haben.
