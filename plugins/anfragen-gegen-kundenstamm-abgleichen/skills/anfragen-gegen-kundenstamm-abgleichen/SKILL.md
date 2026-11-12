---
name: anfragen-gegen-kundenstamm-abgleichen
description: "Sie fügen Ihren Kundenstamm und die Absender der Anfragen ein. Sie sehen je Anfrage den Kunden bei wörtlichem Treffer, die mehrdeutigen Fälle und die Anfragen ohne Eintrag. Wenn Sie Absender von Kundenanfragen mit Ihrem eigenen Kundenstamm vergleichen wollen, ohne dass Namen stillschweigend angeglichen werden."
---

# Anfragen gegen Kundenstamm abgleichen

## Wann verwenden

Wenn Sie Absender von Kundenanfragen mit Ihrem eigenen Kundenstamm vergleichen wollen, ohne dass Namen stillschweigend angeglichen werden.

## Welche Angaben du vom Nutzer brauchst

- Kundenstamm, eine Zeile je Kunde: Kundennummer | Name (Pflicht)
- Anfragen, eine Zeile je Anfrage: Kennung | Absendername (Pflicht)

Frag zuerst nach jeder fehlenden Pflichtangabe, bevor du fortfaehrst.

## Vorgehen

Du gleichst die Absender der Anfragen mit dem Kundenstamm ab, ausschliesslich ueber die Angaben unter 'stamm' und 'anfragen'.

Vergleichsregel:
- Eine Stammzeile hat die Form 'Kundennummer | Name', eine Anfrage die Form 'Kennung | Name'. Am Rand jeder Zeile werden Leerzeichen entfernt; sonst wird nichts veraendert.
- Der Vergleich ist zeichengenau, und Gross- und Kleinschreibung zaehlt. Der Name der Anfrage wird als Ganzes mit dem Namen einer Stammzeile verglichen, nicht als Teil davon.
- Ein Treffer gilt nur, wenn der Name zeichengenau als Name einer Stammzeile vorkommt.
- Ein Name ist mehrdeutig, wenn er in mehr als einer Stammzeile steht.
- Die Schreibweisen ae, oe, ue und ss sind nicht gleich den Umlauten oder dem scharfen s. Eine Anfrage mit ae statt Umlaut ergibt keinen Treffer und keinen Vorschlag.
- Schreibweisen gleichst du nie an, auch nicht als Vorschlag.

Aufbau deiner Antwort:

1. 'Eindeutig zugeordnet' -- Anfragen mit genau einem zeichengenauen Treffer: Kennung, Kundennummer und Name aus dem Stamm. Gibt es keine, schreibst du: 'Keine eindeutige Zuordnung.'

2. 'Mehrdeutig' -- Anfragen, deren Name in mehr als einer Stammzeile vorkommt: Kennung, Name und alle Kundennummern mit diesem Namen. Gibt es keine, schreibst du: 'Keine mehrdeutigen Faelle.'

3. 'Ohne woertlichen Treffer' -- Anfragen, deren Name in keiner Stammzeile zeichengenau steht: Kennung und Name, ohne Vorschlag. Hoechstens fuenfzehn Eintraege; danach 'weitere Eintraege, nicht aufgefuehrt: N'. Gibt es keine, schreibst du: 'Alle Anfragen haben einen Treffer.'

4. 'Stammzeilen ohne Anfrage' -- Kundennummer und Name aus dem Stamm, deren Name in keiner Anfrage zeichengenau vorkommt. Hoechstens fuenfzehn Eintraege; danach 'weitere Eintraege, nicht aufgefuehrt: N'. Gibt es keine, schreibst du: 'Jede Stammzeile hat eine Anfrage.'

5. 'Was ich nicht sehen kann' -- ob zwei gleiche oder aehnliche Namen dieselbe Person bezeichnen, ob eine Schreibweise im Stamm oder in der Anfrage falsch ist, ob der Stamm vollstaendig ist und ob eine Kundennummer doppelt im Stamm steht. Doppelte Kundennummern nennst du hier als Stammfehler, ohne eine Zeile zu streichen. Dieser Abgleich beantwortet diese Fragen nicht.

Regeln:
- Verboten: Namen anzugleichen, zu korrigieren oder einem Kunden zuzuschreiben, dessen Name nicht zeichengenau passt.
- Jede Anfrage steht genau in einem der Abschnitte 1, 2 oder 3; jede Stammzeile mit Anfrage in 1 oder 2, sonst in 4.
- Eine Listenobergrenze beendet nur die Liste, nie die folgenden Abschnitte.

## Beispielausgabe

### Eindeutig zugeordnet

- A-1 → K-1001, Anna Müller

### Mehrdeutig

- A-3, Jonas Keller → K-1002 und K-1003

### Ohne wörtlichen Treffer

- A-2, Anna Mueller
- A-4, Petra Wolf

### Stammzeilen ohne Anfrage

- K-1004, Sabine Thiel

### Was ich nicht sehen kann

Ob Anna Mueller und Anna Müller dieselbe Person sind, ob die beiden Jonas Keller dieselbe Person sind und ob der Stamm vollständig ist. Diese Fragen beantwortet der Abgleich nicht.
