# Pruefschicht: Governance-Schicht für Agenten-Loops

Deterministische Prüfschicht zwischen LLM-Ausgabe und Aktions-Werkzeug. Der Agenten-Loop ruft `pruefen()` auf, bevor er ein Aktions-Werkzeug ausführt. Nur das Urteil `ZULASSEN` löst die Ausführung aus. Unklare Fälle gehen an einen Menschen. Jede Entscheidung wird protokolliert.

Nur Python-Standardbibliothek. Keine Abhängigkeiten, kein Server, kein Framework.

## Problem

Ein Agent besteht aus vielen Schritten. Die Genauigkeit eines Schritts gilt nicht für den ganzen Ablauf. Ein Ablauf mit 20 Schritten und 95 Prozent Genauigkeit je Schritt erreicht insgesamt rund 36 Prozent Zuverlässigkeit. Regeln im Systemprompt sind weich: Das Modell kann sie missachten. Diese Schicht legt die Regeln in Code und setzt sie vor jeder Aktion durch.

## Architektur

```mermaid
flowchart LR
    L[LLM-Ausgabe] --> P[pruefen]
    P -->|ZULASSEN| W[Aktions-Werkzeug\nz. B. MCP]
    P -->|ABLEHNEN| S[Loop stoppt\nmeldet Befunde]
    P -->|MENSCH| Q[Warteschlange\nFreigabe oder Ablehnung]
    W --> R[(JSONL-Protokoll)]
    P --> R
    Q --> R
```

## Urteile

| Urteil | Verhalten des Loops |
|---|---|
| ZULASSEN | Aktions-Werkzeug ausführen, danach `ausgefuehrt()` melden |
| ABLEHNEN | Aktion stoppen, Befunde zurückmelden |
| MENSCH | Fall in die Warteschlange, Mensch gibt frei oder lehnt ab |

## Regeln

Regelsatz für die Aktion `rechnung_buchen` (Dokument-Triage). Weitere Aktionen bekommen eigene Regelsätze. Unbekannte Aktionen werden abgelehnt (fail closed).

| ID | Prüfung | Urteil bei Verstoß |
|---|---|---|
| R-PF-01 | Pflichtfelder vorhanden | ABLEHNEN |
| R-FM-01 | Formate und Typen (Betrag, Datum, Währung) | ABLEHNEN |
| R-QU-01 | Quellenangabe je Feld (Seite und Feld im Dokument) | ABLEHNEN |
| R-DP-01 | Doppelzahlung (Schlüssel aus Nummer, Lieferant, Betrag) | ABLEHNEN |
| R-BE-01 | Betrag über Grenze (Standard 500 EUR) | MENSCH |
| R-LF-01 | Lieferant nicht in Whitelist | MENSCH |
| R-KF-01 | Konfidenz des LLM unter Grenze (Standard 0,8) | MENSCH |
| R-IN-01 | Prompt-Injektionsmuster im Dokumenttext | MENSCH |
| R-BG-01 | Aufruf- oder Kostenlimit erreicht | ABLEHNEN |
| R-SI-01 | Unbekannte Aktion ohne Regelsatz | ABLEHNEN |

Die Regel R-QU-01 verhindert Halluzinationen strukturell: Ein extrahiertes Feld ohne Herkunftsangabe wird abgelehnt. Das Modell kann nur Werte durchreichen, die es belegen kann.

## Einbau

```python
from pruefschicht import (
    Einstellungen, DoppelzahlungsRegister, Pruefschicht, Protokoll,
    TaskKontext, Urteil, regeln_rechnung_buchen,
)

register = DoppelzahlungsRegister()
einstellungen = Einstellungen(lieferanten_whitelist={"Acme GmbH"})
schicht = Pruefschicht(
    regeln_je_aktion={"rechnung_buchen": regeln_rechnung_buchen(einstellungen, register)},
    protokoll=Protokoll("pruefprotokoll.jsonl"),
    register=register,  # gleiches Register wie in den Regeln
)

kontext = TaskKontext(aufgaben_id="aufgabe-4711", aufrufe=3, kosten_eur=0.12)
entscheidung = schicht.pruefen("rechnung_buchen", llm_ausgabe, kontext)

if entscheidung.urteil == Urteil.ZULASSEN:
    ergebnis = aktionswerkzeug_aufrufen(llm_ausgabe)  # z. B. Buchung anlegen
    schicht.ausgefuehrt(entscheidung, llm_ausgabe)
# MENSCH: Fall liegt in schicht.warteschlange()
# ABLEHNEN: Loop stoppt und meldet entscheidung.befunde
```

Vor dem Kontakteintritt wird der Dokumenttext bereinigt:

```python
from pruefschicht import injektion_bereinigen
sicherer_text = injektion_bereinigen(dokument_text)
```

## Tests

13 Tests decken alle Urteile, die Warteschlange mit Freigabe und Ablehnung, die Doppelzahlung, den Injektionsfilter und den Fall einer unbekannten Aktion ab.

```bash
python3 pruefschicht.py
```

Das Modul läuft die Tests und danach ein Beispiel mit drei Fällen (Zulassung, Freigabe nach Prüfung, Doppelzahlung).

## Grenzen

- Ein Aktionstyp ist ausgearbeitet (`rechnung_buchen`). Weitere Regelsätze folgen demselben Muster.
- Doppelzahlungsregister und Warteschlange liegen im Hauptspeicher. Für den Betrieb braucht es Persistenz (Datei oder Datenbank).
- Der Injektionsfilter ist musterbasiert. Er ersetzt keinen semantischen Filter, verhindert aber die trivialen Angriffe.
- Die Konfidenzangabe kommt vom LLM. Sie ist ein Signal, kein Beweis. Deshalb prüft sie nur den Weg zum Menschen, nie die Automatik.

## Roadmap

- Agenten-Loop drumherum: Dokumenteingang, LLM-Extraktion mit Quellenangaben, Ausgabe-Werkzeug.
- Regeln als deklarative Konfiguration statt Python-Funktionen.
- Eval-Satz: 50 Test-PDFs mit eingebauten Fehlerfällen (falscher Betrag, Doppelrechnung, Injektionstext) und Messung der Trefferquoten.

## Lizenz

MIT, siehe LICENSE.
