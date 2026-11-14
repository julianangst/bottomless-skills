# Bottomless — free Claude skills

6 skills from the [Bottomless catalog](https://botforge-5lo1.onrender.com/en?utm_source=github&utm_campaign=gh-marketplace), free to use.
Each skill has a fixed answer structure and explicit rules against inventing facts.

## Install in Claude Code

```
/plugin marketplace add julianangst/bottomless-skills
/plugin install error-oracle@bottomless
```

## Install in claude.ai

Download the ZIP from [`claude-ai-uploads/`](claude-ai-uploads/) and upload it under
Settings → Capabilities → Skills.

## Skills

| Skill | What it does | Claude Code |
|---|---|---|
| [Error Oracle](https://botforge-5lo1.onrender.com/beispiele/error-oracle-en?utm_source=github&utm_campaign=gh-marketplace) | Paste an error message. Get back which line is to blame and what to do next. | `/plugin install error-oracle@bottomless` |
| [Skill Checker](https://botforge-5lo1.onrender.com/beispiele/skill-pruefer-en?utm_source=github&utm_campaign=gh-marketplace) | You paste a SKILL.md. You get back whether you should install it, before an agent does. | `/plugin install skill-checker@bottomless` |
| [Migration Reviewer](https://botforge-5lo1.onrender.com/beispiele/migrations-pruefer-en?utm_source=github&utm_campaign=gh-marketplace) | You paste your migration. You get back what it locks, for how long, and how to get back if it goes wrong. | `/plugin install migration-checker@bottomless` |
| [Finding Errors in Data Pipelines](https://botforge-5lo1.onrender.com/beispiele/pipeline-diagnose-en?utm_source=github&utm_campaign=gh-marketplace) | You paste your data pipeline's error message. You get back which stage is at fault and what to check next. | `/plugin install pipeline-diagnosis@bottomless` |
| [Query Smith](https://botforge-5lo1.onrender.com/beispiele/query-smith-en?utm_source=github&utm_campaign=gh-marketplace) | Paste your table schema and ask in plain English. Get the matching SQL query. | `/plugin install query-smith@bottomless` |
| [CVE Impact Check](https://botforge-5lo1.onrender.com/beispiele/cve-einordnung-en?utm_source=github&utm_campaign=gh-marketplace) | You paste a CVE report and your stack. You get back whether it affects you — in one sentence, not security jargon. | `/plugin install cve-triage@bottomless` |

## More tools

These six are a sample. The full catalog runs on your own Anthropic key or your own
Claude plan, one-time payment, full source, no account:

- **Paket Agenten- und KI-Entwicklung** — 8 tools, 99 € one-time: https://botforge-5lo1.onrender.com/beispiele/paket-fuer-agenten-und-ki-entwicklung?utm_source=github&utm_campaign=gh-marketplace (page in German)
- **Paket Entwickler: Daten und Infrastruktur** — 9 tools, 99 € one-time: https://botforge-5lo1.onrender.com/beispiele/paket-fuer-entwickler-daten-und-infrastruktur?utm_source=github&utm_campaign=gh-marketplace (page in German)
- **Paket IT-Sicherheit** — 10 tools, 99 € one-time: https://botforge-5lo1.onrender.com/beispiele/paket-fuer-it-sicherheit?utm_source=github&utm_campaign=gh-marketplace (page in German)
- All tools: https://botforge-5lo1.onrender.com/en/werkzeuge?utm_source=github&utm_campaign=gh-marketplace
- **How these skills are built and checked:** Claude Code workshop template (CLAUDE.md, implementer and reviewer agents, skill scaffold with lint, acceptance script), 79 € one-time: https://botforge-5lo1.onrender.com/werkstatt-vorlage?utm_source=github&utm_campaign=gh-werkstatt (page in German)

## Limits

These skills structure and check what you give them. They do not replace a code review,
a security audit or legal advice, and they are not affiliated with Anthropic.

## Provider

Julian Angst, Vienna, Austria · Imprint: https://botforge-5lo1.onrender.com/impressum · Privacy: https://botforge-5lo1.onrender.com/datenschutz

Licence: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — free to use and adapt, not for resale.

## 10 kostenlose Skills für Büroarbeit

Zehn kostenlose Claude-Skills für Büroarbeit aus dem Katalog [Bottomless](https://botforge-5lo1.onrender.com/werkzeuge?utm_source=github&utm_campaign=gh-buero). Jeder Skill fragt zuerst die nötigen Angaben ab.

### Installieren

In Claude Code:

```
/plugin marketplace add julianangst/bottomless-skills
```

Dann je Skill, z. B.: `/plugin install ablagekonvention-dateinamen@bottomless`

In claude.ai: die ZIP-Datei aus [`claude-ai-uploads/`](claude-ai-uploads/) unter Einstellungen → Fähigkeiten → Skills hochladen.

### Die Skills

| Skill | Was er tut | Werkzeugseite |
|---|---|---|
| Ablagekonvention für Dateinamen prüfen | Baut aus Ihren Ablageregeln ein Konventionsblatt und prüft Ihre Dateinamen. | [Seite](https://botforge-5lo1.onrender.com/beispiele/ablagekonvention-dateinamen?utm_source=github&utm_campaign=gh-buero) |
| Adressliste auf Lücken prüfen | Findet Einträge Ihrer Adressliste mit fehlendem Namen, Straße, Postleitzahl oder Ort. | [Seite](https://botforge-5lo1.onrender.com/beispiele/adressliste-luecken-pruefen?utm_source=github&utm_campaign=gh-buero) |
| Änderungen zwischen zwei Textfassungen | Zeigt unveränderte, verschobene und geänderte Absätze zwischen zwei Fassungen. | [Seite](https://botforge-5lo1.onrender.com/beispiele/aenderungen-zwischen-textfassungen?utm_source=github&utm_campaign=gh-buero) |
| Anfragen gegen Kundenstamm abgleichen | Gleicht Anfragen mit Ihrem Kundenstamm ab und zeigt nur wörtliche Treffer. | [Seite](https://botforge-5lo1.onrender.com/beispiele/anfragen-gegen-kundenstamm-abgleichen?utm_source=github&utm_campaign=gh-buero) |
| Arbeitszeitnachweis auf Lücken prüfen | Listet fehlende Tage und unvollständige Zeiteinträge in Ihrem Arbeitszeitnachweis. | [Seite](https://botforge-5lo1.onrender.com/beispiele/arbeitszeitnachweis-luecken?utm_source=github&utm_campaign=gh-buero) |
| Auftragsbestätigung aus Bestellangaben | Erstellt einen Entwurf der Auftragsbestätigung nur aus den angegebenen Bestellangaben. | [Seite](https://botforge-5lo1.onrender.com/beispiele/auftragsbestaetigung-aus-bestellangaben?utm_source=github&utm_campaign=gh-buero) |
| Ausfertigungen je Empfänger zählen | Rechnet die Anzahl der Ausfertigungen je Empfangsstelle und die Gesamtzahl aus. | [Seite](https://botforge-5lo1.onrender.com/beispiele/ausfertigungsliste-je-empfaenger?utm_source=github&utm_campaign=gh-buero) |
| Besprechungskosten aus Stundensätzen | Rechnet die Kosten je Rolle und die Summe einer Besprechung aus Stundensätzen aus. | [Seite](https://botforge-5lo1.onrender.com/beispiele/besprechungskosten-aus-stundensaetzen?utm_source=github&utm_campaign=gh-buero) |
| Bestellliste nach Lieferant | Ordnet Bestellpositionen je Lieferant und summiert Mengen je Artikel. | [Seite](https://botforge-5lo1.onrender.com/beispiele/bestellliste-nach-lieferant?utm_source=github&utm_campaign=gh-buero) |
| Besucheranmeldung und Besucherliste | Macht aus Besuchsanmeldungen eine Besucherliste und zeigt fehlende Angaben je Anmeldung. | [Seite](https://botforge-5lo1.onrender.com/beispiele/besucheranmeldung-besucherliste?utm_source=github&utm_campaign=gh-buero) |

Von KI erstellt und von einer zweiten KI geprüft. Noch nicht von einem Menschen an Echtfällen geprüft.

Nicht mit Anthropic verbunden. Die Skills strukturieren und prüfen, was Sie eingeben; sie ersetzen keine Rechts-, Steuer- oder Fachberatung.

Den ganzen Katalog finden Sie auf [botforge-5lo1.onrender.com/werkzeuge](https://botforge-5lo1.onrender.com/werkzeuge?utm_source=github&utm_campaign=gh-buero).

Wie diese Skills gebaut und geprüft werden: [Claude-Code-Werkstatt (Vorlage, 79 €)](https://botforge-5lo1.onrender.com/werkstatt-vorlage?utm_source=github&utm_campaign=gh-werkstatt)
