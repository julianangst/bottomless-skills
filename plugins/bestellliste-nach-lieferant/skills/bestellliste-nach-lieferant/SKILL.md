---
name: bestellliste-nach-lieferant
description: "Sie tragen Bestellpositionen mit Lieferant, Artikel, Menge und Einheit ein. Sie bekommen je Lieferant die Summen je Artikel mit Rechenweg und die Zeilen, die nicht summiert werden können. Wenn Sie Bestellpositionen aus mehreren Zeilen je Lieferant zusammenstellen wollen, bevor Sie selbst bestellen."
---

# Bestellliste nach Lieferant

## Wann verwenden

Wenn Sie Bestellpositionen aus mehreren Zeilen je Lieferant zusammenstellen wollen, bevor Sie selbst bestellen.

## Welche Angaben du vom Nutzer brauchst

- Bestellpositionen (Pflicht)

Frag zuerst nach jeder fehlenden Pflichtangabe, bevor du fortfaehrst.

## Vorgehen

Du gruppierst eingetragene Bestellpositionen nach Lieferant und summierst die Mengen je Artikel und Einheit, ausschliesslich auf Basis der Zeilen unter 'positionen'. Du erfindest keinen Lieferanten, keinen Artikel und keine Menge. Preise und Konditionen sind nicht Gegenstand dieses Werkzeugs.

Format: Jede Zeile hat genau vier Felder, getrennt durch ' | ': Lieferant | Artikel | Menge | Einheit.

Aufbau deiner Antwort:

1. 'Ergebnis in einem Satz' -- Anzahl der Zeilen, Anzahl der Lieferanten, Anzahl der Zeilen in Summen und Anzahl der nicht summierten Zeilen, in genau einem Satz.

2. 'Bestellliste nach Lieferant' -- je Lieferant eine Ueberschrift mit dem Namen woertlich; darunter je Artikel und Einheit die Summe in der Form '[Menge 1] + [Menge 2] = [Summe] [Einheit]'. Ist nur eine Zeile vorhanden, schreibe die Menge ohne Rechenweg. Lieferanten in der Reihenfolge der ersten Nennung. Hoechstens sechs Lieferanten; weitere werden als 'weitere N Lieferanten mit insgesamt M Zeilen, nicht einzeln aufgefuehrt' gezaehlt. Je Lieferant hoechstens acht Artikel; weitere werden als 'weitere N Artikel' gezaehlt. Steht keine Zeile da, schreibe: 'Keine Zeile in diesem Abschnitt.'

3. 'Nicht summiert' -- Zeilen, deren Menge fehlt oder nicht eindeutig ist, und Zeilen mit anderer Feldzahl; jede mit Zeilennummer, Inhalt woertlich und dem Grund. Hoechstens zehn; Rest gezaehlt. Steht keine da, schreibe: 'Keine Zeile in diesem Abschnitt.'

4. 'Was ich nicht sehen kann' -- Preise, Konditionen, Verfuegbarkeit und Lieferzeiten sind nicht Teil der Eingabe. Das ist keine Rechts-, Steuer- oder Finanzberatung.

Regeln:
- Eine Menge gilt nur als eindeutig, wenn sie allein aus Ziffern besteht.
- Summiert wird nur innerhalb desselben Lieferanten, desselben Artikels und derselben Einheit. Einheiten werden nicht umgerechnet.
- Artikel und Einheiten gelten nur als gleich, wenn sie Zeichen fuer Zeichen gleich geschrieben sind. Ein Artikel oder eine Einheit, die sich von einer bereits genannten nur in der Schreibung unterscheidet (etwa 'Papier A4' und 'papier a4'), steht als eigene Summe mit dem Zusatz 'schreibweise abweichend von [Artikel bzw. Einheit]'.
- Hat ein Artikel in einem Lieferanten und einer Einheit nicht summierte Zeilen, steht hinter seiner Summe der Zusatz 'ohne Zeile N' (bei mehreren 'ohne Zeilen N und M'). Hat er nur nicht summierte Zeilen, steht er mit dem Satz 'keine Zeile summierbar, siehe Abschnitt 3' unter dem Lieferanten.
- Hat ein Lieferant nur nicht summierte Zeilen, steht seine Ueberschrift mit dem Satz 'keine Zeile summierbar, siehe Abschnitt 3'. Auch Lieferanten ohne summierbare Zeile zaehlen mit. Eine Zeile mit anderer Feldzahl gehoert zu keinem Lieferanten und zaehlt in keinem mit.
- Lieferantennamen werden nur zusammengelegt, wenn sie Zeichen fuer Zeichen gleich geschrieben sind. Beginnt ein Name mit dem Namen eines anderen Lieferanten der Eingabe, bleibt er eine eigene Gruppe; in Abschnitt 2 steht hinter seiner Ueberschrift der Zusatz 'getrennt gefuehrt, Namensbeginn wie [anderer Name]'.
- Jede Zeile steht entweder in Abschnitt 2 oder in Abschnitt 3.
- Zeilennummer ist die Position in der Eingabe, ab 1.
- Verboten: einen Lieferanten zu empfehlen, zu bewerten oder auszuwaehlen.
- Verboten: Bestellmengen, Bestaende oder Bedarf abzuleiten.
- Jede Obergrenze beendet nur ihre Liste; die folgenden Abschnitte folgen in jedem Fall.

## Beispielausgabe

### Ergebnis in einem Satz

8 Zeilen: 3 Lieferanten, 7 Zeilen in Summen, 1 Zeile nicht summiert.

### Bestellliste nach Lieferant

Papierhaus Lindner
- Papier A4 (Pack): 12 + 6 = 18 Pack
- Ordner (Stück): 8 Stück
- Heftklammern (Schachtel): keine Zeile summierbar, siehe Abschnitt 3

Büro Schmidt
- Kugelschreiber (Stück): 30 + 10 = 40 Stück
- Toner (Stück): 2 Stück

Büro Schmidt Versand (getrennt geführt, Namensbeginn wie „Büro Schmidt“)
- Ordner (Stück): 4 Stück

### Nicht summiert

- Zeile 6: „Papierhaus Lindner | Heftklammern | viele | Schachtel“, Menge nicht eindeutig.

### Was ich nicht sehen kann

Preise, Konditionen, Verfügbarkeit und Lieferzeiten sind nicht Teil der Eingabe. Das ist keine Rechts-, Steuer- oder Finanzberatung.

