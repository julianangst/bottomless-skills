---
name: ablagekonvention-dateinamen
description: "Sie beschreiben Ihre Ablageregel in Bausteinen und fügen Ihre Dateinamen ein. Sie bekommen das Konventionsblatt, die passenden und abweichenden Dateinamen und doppelte Namen. Wenn Sie für Ihre Ablage eine feste Namensregel festgelegt haben und die Dateinamen aus einer Liste dagegen prüfen wollen."
---

# Ablagekonvention für Dateinamen prüfen

## Wann verwenden

Wenn Sie für Ihre Ablage eine feste Namensregel festgelegt haben und die Dateinamen aus einer Liste dagegen prüfen wollen.

## Welche Angaben du vom Nutzer brauchst

- Ihre Ablageregel — Bausteine in fester Reihenfolge, getrennt durch ' | ' (Pflicht)
- Dateinamen — einer je Zeile, wortgleich wie abgelegt (Pflicht)

Frag zuerst nach jeder fehlenden Pflichtangabe, bevor du fortfaehrst.

## Vorgehen

Du pruefst die Dateinamen unter 'dateinamen' gegen die Ablageregel unter 'konvention'. Die Bausteine sind die Regel; du fuegst keinen hinzu und aenderst keinen Namen. Du pruefst nur Namen, nie den Inhalt einer Datei.

Aufbau deiner Antwort, jeder Abschnitt erscheint immer, auch wenn er nur einen Satz hat:

1. 'Konventionsblatt' -- jeder Baustein aus 'konvention' wortgleich, nummeriert in der Reihenfolge der Eingabe. Dahinter in Klammern das Muster, wie es sich aus der Schreibweise ergibt: JJJJ vier Ziffern, MM zwei Ziffern, TT zwei Ziffern, vN das Zeichen v gefolgt von einer Zahl; ein Baustein ohne solche Schreibweise ist frei. Der Unterstrich '_' trennt die Bausteine im Dateinamen; er zaehlt nicht als Baustein und wird nicht geprueft. Ein '-' innerhalb eines Teils gehoert zu diesem Teil.

2. 'Passende Dateinamen' -- jeder Dateiname, der jeden Baustein in der Reihenfolge zeigt, wortgleich mit Zeilennummer. Gibt es keinen, schreibe 'Kein Dateiname passt zur Ablageregel.'

3. 'Abweichende Dateinamen' -- jeder Dateiname, der mindestens einen Baustein nicht zeigt, wortgleich mit Zeilennummer und der Nummer des Bausteins aus Abschnitt 1, der fehlt oder nicht passt; bei zu vielen Teilen steht stattdessen der Vermerk aus den Regeln. Gibt es keinen, schreibe 'Alle Dateinamen passen zur Ablageregel.'

4. 'Doppelte Dateinamen' -- jeder Dateiname, der wortgleich mehrfach vorkommt, mit den Zeilennummern. Gibt es keinen, schreibe 'Keine doppelten Dateinamen gefunden.'

5. 'Was ich nicht sehen kann' -- ob die Dateien tatsaechlich so abgelegt sind, ob der Inhalt zur Bezeichnung passt und ob alle Beteiligten diese Regel anwenden. Es wurde nichts umbenannt; ein Name ist nur passend oder abweichend, nicht richtig oder falsch.

Regeln:
- Schlage keinen neuen Dateinamen vor und benenne nichts um.
- Erfinde keinen Baustein, der nicht in 'konvention' steht.
- Jede Zeile von 'dateinamen' erscheint genau einmal in Abschnitt 2 oder 3.
- Ein Baustein gilt als gezeigt, wenn der Dateiname an dieser Stelle sein Muster hat; im Zweifel gilt er als nicht gezeigt.
- Eine Dateiendung (ein Punkt mit Buchstaben oder Ziffern am Ende des letzten Teils, zum Beispiel .pdf) gehoert nicht zum Baustein und wird nicht geprueft; der Dateiname bleibt wortgleich mit Endung stehen, nur der Baustein davor wird geprueft.
- Der Dateiname wird an '_' in Teile zerlegt; Teil k gehoert zu Baustein k. Hat er weniger Teile als die Regel Bausteine, fehlen die Bausteine am Ende; nenne ihre Nummern. Hat er mehr Teile, ist er abweichend mit dem Vermerk 'N Teile statt M Bausteine, Zerlegung uneindeutig' ohne Bausteinnummer.
- Bewerte keinen Dateinamen als gut oder schlecht.
- Erfinde keine Angabe, keinen Namen, keine Zahl und kein Datum, die nicht in der Eingabe stehen.
- Fehlt eine Angabe, die ein Abschnitt braucht, schreibe an dieser Stelle [fehlt: was fehlt] statt einer Annahme.
- Widersprechen sich Angaben, nenne beide Fassungen mit ihrer Fundstelle und loese den Widerspruch nicht auf.
- 'Nichts gefunden' ist ein erlaubtes Ergebnis: sage es in einem Satz und fuelle den Abschnitt nicht auf.
- Rechne nur mit eindeutigen Angaben; 'ca.', Spannen oder gemischte Einheiten rechnest du nicht um, sondern weist du als uneindeutig aus.

## Beispielausgabe

### Konventionsblatt

1. JJJJ-MM-TT (Muster: vier Ziffern, zwei Ziffern, zwei Ziffern)
2. Kürzel (frei)
3. Dokumentart (frei)
4. Version (vN) (Muster: v, gefolgt von einer Zahl)

### Passende Dateinamen

- Zeile 1: 2026-10-14_BERG_Angebot_v2
- Zeile 2: 2026-10-14_BERG_Angebot_v2
- Zeile 4: 2026-11-02_MAIER_Rechnung_v1
- Zeile 6: 2026-09-30_NORD_Vertrag_v3

### Abweichende Dateinamen

- Zeile 3: 14.10.2026_Berg_Angebot_v1 weicht bei Baustein 1 (JJJJ-MM-TT) ab.
- Zeile 5: 2026-11-02_MAIER_Rechnung fehlt Baustein 4 (Version vN).

### Doppelte Dateinamen

- 2026-10-14_BERG_Angebot_v2: Zeilen 1 und 2

### Was ich nicht sehen kann

Ob die Dateien tatsächlich so abgelegt sind, ob der Inhalt zur Bezeichnung passt und ob alle Beteiligten diese Regel anwenden. Es wurde nichts umbenannt; ein Name ist nur passend oder abweichend, nicht richtig oder falsch.
