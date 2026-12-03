# Pflichtenheft: Steuerungssystem Waschstraße

| | |
|---|---|
| Projekt | Steuerungssystem Autowaschstraße (Waschpark Nordlicht GmbH) |
| Autor/in | Cihan Cicigül |
| Version | 0.1 |
| Datum | *03.12.2026* |
| Status | Entwurf / zur Freigabe |

> Hinweis: Alle kursiven Platzhalter und Hinweise in Zeilen mit `>` ersetzen bzw. löschen. Formuliere prüfbar: Wer es nicht testen kann, hat es nicht präzise genug geschrieben.

## 1. Zielbestimmung und Abgrenzung

### 1.1 Zielbeschreibung

Das Programm simuliert die Steuerung einer Autowaschstraße als Konsolenanwendung in C#. Mitarbeiter können Fahrzeuge annehmen, Waschprogramme zuweisen und die Anlage in Takten laufen lassen. Außerdem verwaltet das System Stammkunden, fängt Störungen an Stationen ab, ermöglicht Undo für letzte Eingaben und gibt am Ende eine Tagesstatistik aus.

### 1.2 Muss-Ziele (aus dem Lastenheft übernommen und konkretisiert)

1. Fahrzeugannahme: Fahrzeuge werden mit Kennzeichen, Typ und Programm in eine normale FIFO-Warteschlange aufgenommen. Premium-Kunden kommen in eine eigene Vorrang-Warteschlange.
2. Waschprogramme: Es gibt mindestens drei Programme (Basic, Standard, Premium) mit Preis und fester Stationsfolge. Sie werden aus einer JSON-Datei geladen und sind nicht fest im Code verdrahtet.
3. Stationen: Vier Stationen (Vorwäsche, Schaumbürste, Hochdruck, Trocknung) mit Status (`frei`, `belegt`, `gestört`) und fester Takt-Dauer.
4. Ablaufsteuerung: Die Simulation läuft in einzelnen Takten. Pro Station darf immer nur ein Fahrzeug stehen.
5. Kundenverwaltung: Schnelle Suche über das Kennzeichen. Stammkunden bekommen automatisch 10 % Rabatt.
6. Störungsmanagement: Eine Station kann als gestört gemeldet werden. Die Anlage stoppt dann sicher, damit kein Fahrzeug verloren geht.
7. Verlauf und Undo: Bedienaktionen (Annahme, Programmänderung, Stornierung) werden gespeichert und können rückgängig gemacht werden.
8. Abrechnung und Statistik: Ausgabe von Tagesumsatz, Anzahl gewaschener Fahrzeuge pro Programm und durchschnittlicher Wartezeit.
9. Bedienung: Übersichtliches Textmenü in der Konsole mit Eingabeprüfung.

### 1.3 Kann-Ziele (gewählt)

Es werden keine zusätzlichen Kann-Anforderungen umgesetzt, damit alle Muss-Anforderungen im Zeitrahmen von 8–12 Stunden programmiert und getestet werden können.

### 1.4 Abgrenzung (nicht Teil des Projekts)

- Keine Anbindung an echte Hardware oder Sensoren
- Keine grafische Oberfläche (GUI) oder Web-Oberfläche
- Kein echtes Bezahlsystem (z. B. Kartenterminal oder Online-Zahlung)
- Keine Datenbank (Daten liegen zur Laufzeit im Speicher, Programme in einer kleinen JSON-Datei)
- Nur eine Waschbahn (keine parallelen Bahnen)

### 1.5 Annahmen und Klärungsbedarf

| Nr. | Unklarheit im Lastenheft | Getroffene Annahme |
|---|---|---|
| A1 | Wie lange dauert ein Takt? | Ein Takt entspricht 1 abstrakten Zeiteinheit (keine Echtzeit-Wartezeit). |
| A2 | Wie hoch ist der Stammkundenrabatt? | Stammkunden erhalten pauschal 10 % Rabatt auf den Programmpreis. |
| A3 | Preise und Dauer der Waschprogramme | Basic: 8 € (Vorwäsche, Trocknung), Standard: 12 € (Vorwäsche, Schaumbürste, Trocknung), Premium: 16 € (alle 4 Stationen). Jede Station dauert 1 Takt. |
| A4 | Verhalten bei Störung einer Station | Die gesamte Anlage pausiert, bis die Störung behoben ist. Kein Fahrzeug wird übersprungen oder gelöscht. |
| A5 | Vorrang-Regel für Premium-Queue | Solange Fahrzeuge in der Premium-Warteschlange stehen, werden diese vor der normalen Warteschlange eingelassen. |

## 2. Funktionale Anforderungen

> Jede Anforderung: eindeutige ID, ein Satz, prüfbar. Beispiel: PF-012: Das System lehnt ein Kennzeichen, das nicht im Kundenstamm vorhanden ist, mit der Meldung "Kennzeichen unbekannt" ab.

| ID | Anforderung | Bezug Lastenheft | Priorität (Muss/Kann) |
|---|---|---|---|
| PF-001 | Das System nimmt ein Fahrzeug mit Kennzeichen, Fahrzeugtyp und Waschprogramm über das Menü auf. | 3.3 Nr. 1 | Muss |
| PF-002 | Normale Fahrzeuge werden nach dem FIFO-Prinzip in die Standard-Warteschlange eingereiht. | 3.3 Nr. 1 | Muss |
| PF-003 | Fahrzeuge mit Premium-Vorrang werden in die Premium-Warteschlange eingereiht und vor normalen Fahrzeugen in Station 1 eingelassen. | 3.3 Nr. 1 | Muss |
| PF-004 | Das System stellt mindestens die drei Programme Basic, Standard und Premium bereit. | 3.3 Nr. 2 | Muss |
| PF-005 | Die Waschprogramme (Name, Preis, Stationsfolge) werden beim Start aus einer `programme.json` geladen. | 3.3 Nr. 2 | Muss |
| PF-006 | Nicht benötigte Stationen eines Programms (z. B. Hochdruck bei Basic) werden vom Fahrzeug übersprungen bzw. ohne Bearbeitung durchfahren. | 3.3 Nr. 2 | Muss |
| PF-007 | Die Waschstraße enthält die vier Stationen Vorwäsche, Schaumbürste, Hochdruck und Trocknung in fester Reihenfolge. | 3.3 Nr. 3 | Muss |
| PF-008 | Jede Station speichert ihren aktuellen Status (`frei`, `belegt`, `gestört`) und ihre Bearbeitungsdauer in Takten. | 3.3 Nr. 3 | Muss |
| PF-009 | Bei Auslösung eines Takts werden alle Stationen von hinten nach vorn geprüft und fertige Fahrzeuge in die nächste freie Station verschoben. | 3.3 Nr. 4 | Muss |
| PF-010 | Eine Station nimmt maximal ein Fahrzeug gleichzeitig auf; ist die nächste Station belegt, bleibt das Fahrzeug stehen. | 3.3 Nr. 4 | Muss |
| PF-011 | Nach der letzten Station verlässt das Fahrzeug die Anlage und wird als fertig gewaschen verbucht. | 3.3 Nr. 4 | Muss |
| PF-012 | Bei der Kundensuche über ein Kennzeichen zeigt das System die Kundendaten an oder gibt bei unbekanntem Kennzeichen "Kennzeichen unbekannt" aus. | 3.3 Nr. 5 | Muss |
| PF-013 | Ist ein Fahrzeug einem Stammkunden zugeordnet, zieht das System bei der Abrechnung automatisch 10 % Rabatt vom Programmpreis ab. | 3.3 Nr. 5 | Muss |
| PF-014 | Über das Menü kann eine beliebige Station als `gestört` markiert werden; das System gibt eine Störungsmeldung mit Stationsnamen aus. | 3.3 Nr. 6 | Muss |
| PF-015 | Solange mindestens eine Station den Status `gestört` hat, bewegt ein Takt kein Fahrzeug weiter und alle Fahrzeuge bleiben an ihrer Position. | 3.3 Nr. 6 | Muss |
| PF-016 | Eine gestörte Station kann über das Menü als behoben markiert werden, sodass der Betrieb im nächsten Takt normal weiterläuft. | 3.3 Nr. 6 | Muss |
| PF-017 | Die Aktionen Fahrzeugannahme, Programmänderung und Stornierung werden im Bedienverlauf gespeichert. | 3.3 Nr. 7 | Muss |
| PF-018 | Ein Fahrzeug in der Warteschlange kann über sein Kennzeichen storniert und entfernt werden. | 3.3 Nr. 7 | Muss |
| PF-019 | Die Undo-Funktion macht die jeweils letzte gespeicherte Bedienaktion rückgängig (z. B. storniertes Fahrzeug wieder in die Warteschlange aufnehmen). | 3.3 Nr. 7 | Muss |
| PF-020 | Die Statistik gibt den Tagesumsatz in Euro, die Anzahl gewaschener Fahrzeuge pro Programm und die durchschnittliche Wartezeit in Takten aus. | 3.3 Nr. 8 | Muss |
| PF-021 | Das Konsolenmenü bietet alle Funktionen aus Nr. 9 und fängt fehlerhafte Eingaben mit einer verständlichen Meldung ab. | 3.3 Nr. 9 | Muss |

> Richtwert: 20–35 Anforderungen. Decke alle Muss-Punkte 1–9 ab.

## 3. Nicht-funktionale Anforderungen

| ID | Kategorie | Anforderung (messbar) |
|---|---|---|
| NF-001 | Robustheit | Fehleingaben (z. B. Buchstaben statt Zahlen, leere Eingaben) führen zu einer Fehlermeldung, nicht zum Absturz. |
| NF-002 | Wartbarkeit | Der Code ist sauber in eigene Klassen (z. B. Fahrzeug, Station, Waschstrasse) aufgeteilt. |
| NF-003 | Performance | Ein Takt-Schritt und eine Kundensuche dauern unter 100 ms. |
| NF-004 | Portabilität | Lauffähig unter Windows und Linux mit .NET SDK ohne kostenpflichtige Software. |
| NF-005 | Dokumentation | README enthält Startanleitung; komplexe Methoden (wie die eigene Queue) sind im Code kommentiert. |

## 4. Technologieentscheidung

| Punkt | Entscheidung | Begründung |
|---|---|---|
| Programmiersprache | C# | Kenne ich aus der Umschulung, stark typisiert und gut für OOP geeignet. |
| Version / Laufzeitumgebung | .NET 8 (LTS) | Läuft plattformübergreifend auf Windows und Linux, kostenlos. |
| Entwicklungsumgebung | Visual Studio / VS Code | Bereits eingerichtet, gutes Debugging. |
| Bibliotheken / Frameworks | Nur .NET Standardbibliothek (`System.Text.Json`) | Keine unnötigen Abhängigkeiten, reicht für JSON und Konsole völlig aus. |
| Versionsverwaltung | Git / GitHub | Vorgegeben für Abgabe und Nachweis der Meilensteine. |
| Testframework (optional) | Keins (manuelle Tests nach Testprotokoll) | Spart Einarbeitungszeit bei dem kurzen Projektumfang. |

## 5. Datenstrukturen

| Nr. | Struktur | Eigenbau? | Einsatzort im System | Warum diese Struktur? | Alternative(n) | Laufzeit (O) für wichtigste Operationen |
|---|---|---|---|---|---|---|
| D1 | Queue (verkettet mit Nodes) | Ja | Warteschlangen vor der Waschstraße (Normal & Premium) | Passt genau zum FIFO-Prinzip; als Eigenbau mit Knoten gut umsetzbar ohne Array-Verschiebungen. | `Queue<T>`, `List<T>` | enqueue: O(1), dequeue: O(1) |
| D2 | Stack | Nein (`Stack<T>`) | Undo-Verlauf für Bedienaktionen | LIFO-Prinzip: Die zuletzt gemachte Aktion soll als erstes rückgängig gemacht werden. | `List<T>` | push: O(1), pop: O(1) |
| D3 | Dictionary | Nein (`Dictionary<string, Kunde>`) | Kundenstamm (Schlüssel = Kennzeichen) | Schnelle Suche über das Kennzeichen ohne die ganze Kundenliste durchzugehen. | `List<Kunde>` | get: O(1), put: O(1) |
| D4 | List | Nein (`List<Station>`, `List<Waschprogramm>`) | Reihenfolge der Stationen und Liste der Programme | Feste Reihenfolge mit einfachem Index-Zugriff (wichtig für Durchlauf von hinten nach vorn). | Array (`Station[]`) | Zugriff per Index: O(1), Add: O(1) |

### 5.1 Datenmodell

| Klasse | Attribute (Typ) | Verantwortung |
|---|---|---|
| Fahrzeug | `Kennzeichen` (string), `Typ` (string), `Programm` (Waschprogramm), `IstPremium` (bool), `Eintrittstakt` (int), `WartezeitTakte` (int) | Speichert die Daten eines einzelnen Fahrzeugs und seine Wartezeit. |
| Kunde | `Kennzeichen` (string), `Name` (string), `IstStammkunde` (bool) | Speichert Kundeninfos für die Suche und Rabattprüfung. |
| Waschprogramm | `Name` (string), `Preis` (decimal), `Stationen` (List<string>) | Definiert Name, Preis und Ablauf eines Programms. |
| Station | `Name` (string), `Status` (Enum), `DauerTakte` (int), `RestTakte` (int), `AktuellesFahrzeug` (Fahrzeug?) | Verwaltet Zustand und aktuelles Fahrzeug einer Waschstation. |
| Bedienaktion | `Typ` (string), `BetroffenesFahrzeug` (Fahrzeug), `AltesProgramm` (Waschprogramm?) | Speichert Infos für den Undo-Stack. |

## 6. Grobentwurf

### 6.1 Architektur / Modulübersicht

Die `Program.cs` kümmert sich nur um das Konsolenmenü und Eingaben. Die eigentliche Logik liegt in der Klasse `Waschstrasse`, die Warteschlangen, Stationen, Kunden, Undo-Stack und Statistik verwaltet.

```mermaid
classDiagram
    class Program {
        +Main()
    }
    class Waschstrasse {
        -EigeneQueue normalQueue
        -EigeneQueue premiumQueue
        -List~Station~ stationen
        -Dictionary~string, Kunde~ kunden
        -Stack~Bedienaktion~ undoStack
        +FahrzeugAufnehmen()
        +TaktAusfuehren()
        +StoerungMelden()
        +Undo()
        +StatistikAusgeben()
    }
    class EigeneQueue {
        +Enqueue(Fahrzeug)
        +Dequeue() Fahrzeug
        +Remove(string kennzeichen)
    }
    class Station
    class Fahrzeug
    class Kunde
    class Waschprogramm

    Program --> Waschstrasse
    Waschstrasse --> EigeneQueue
    Waschstrasse --> Station
    Waschstrasse --> Kunde
    Station --> Fahrzeug
    Fahrzeug --> Waschprogramm

### 6.3 Ablauf eines Takts

Prüfen, ob irgendeine Station den Status gestört hat. Falls ja: Meldung ausgeben und Takt abbrechen.

Takt-Zähler um 1 erhöhen.

Stationen von hinten nach vorn durchgehen (Trocknung → Hochdruck → Schaumbürste → Vorwäsche):

Ist die Station belegt, Restdauer um 1 verringern.

Ist Restdauer = 0:

In der letzten Station: Fahrzeug fährt raus, wird abgerechnet und in der Statistik gezählt, Station wird frei.

In anderen Stationen: Prüfen, ob die nächste Station frei ist. Wenn ja, Fahrzeug dorthin verschieben.

Warum von hinten nach vorn? Weil sonst ein Fahrzeug in einem einzigen Takt direkt durch alle freien Stationen bis zum Ende durchrutschen würde und man freie Plätze nicht richtig erkennen kann.

Ist Station 1 (Vorwäsche) danach frei, rückt das nächste Fahrzeug aus der premiumQueue nach. Ist diese leer, wird aus der normalQueue genommen. Wartezeit wird berechnet.

### 6.4 Störungsverhalten

Wenn eine Station ausfällt, wird ihr Status auf gestört gesetzt und die gesamte Waschstraße angehalten. Das Fahrzeug bleibt sicher in der betroffenen Station stehen (und alle anderen Fahrzeuge in ihren jeweiligen Stationen), damit kein Fahrzeug verloren geht oder übersprungen wird. Erst wenn der Mitarbeiter die Störung im Menü als behoben markiert, läuft die Anlage im nächsten Takt weiter.

### 6.5 Bedienkonzept

| Nr. | Menüpunkt / Kommando | Wirkung |
|---|---|---|
| 1 | Fahrzeug aufnehmen | Fragt Kennzeichen, Typ, Programm und Premium-Status ab und reiht ein |
| 2 | Takt ausführen | Simuliert einen Takt (oder optional X Takte nacheinander) |
| 3 | Status anzeigen | Zeigt Warteschlangen und Belegung/Status aller 4 Stationen |
| 4 | Störung melden / beheben | Schaltet den Störungsstatus einer gewählten Station um |
| 5 | Fahrzeug stornieren | Entfernt ein wartendes Fahrzeug anhand des Kennzeichens |
| 6 | Undo | Macht die letzte Bedienaktion rückgängig |
| 7 | Kunde suchen | Sucht ein Kennzeichen im Kundenstamm und zeigt Status/Rabatt |
| 8 | Statistik anzeigen | Zeigt Umsatz, Fahrzeuge pro Programm und Ø Wartezeit |
| 0 | Beenden | Schließt das Programm |


## 7. Testkonzept

| TF-ID | Bezug (PF/NF) | Vorbedingung | Eingabe / Aktion | Soll-Ergebnis | Ist-Ergebnis | OK? |
|---|---|---|---|---|---|---|
| TF-001 | PF-001, PF-002, PF-003 | Anlage leer | 5 Fahrzeuge aufnehmen: 2x Basic, 2x Standard, 1x Premium (mit Vorrang) | 4 Fahrzeuge in normalQueue, 1 Fahrzeug in premiumQueue | | |
| TF-002 | PF-003, PF-009, PF-011 | Zustand aus TF-001 | 10 Takte ausführen | Das Premium-Fahrzeug fährt als erstes in Station 1 ein, danach die normalen nach FIFO; fertige Fahrzeuge verlassen die Anlage | | |
| TF-003 | PF-014, PF-015 | Fahrzeuge in der Anlage | In Takt 4 Station "Hochdruck" auf gestört setzen, dann Takt ausführen | Störungsmeldung erscheint, Anlage pausiert, kein Fahrzeug bewegt sich oder geht verloren | | |
| TF-004 | PF-016 | Zustand aus TF-003 | Störung an "Hochdruck" beheben, dann Takt ausführen | Station ist wieder aktiv, Fahrzeuge rücken normal weiter | | |
| TF-005 | PF-018 | Mind. 1 Fahrzeug in Warteschlange | Fahrzeug per Kennzeichen stornieren | Fahrzeug wird aus der Warteschlange entfernt, Aktion liegt auf dem Undo-Stack | | |
| TF-006 | PF-017, PF-019 | Zustand aus TF-005 | Menüpunkt "Undo" ausführen | Das zuvor stornierte Fahrzeug ist wieder in der Warteschlange vorhanden | | |
| TF-007 | PF-012 | Kundenstamm geladen | Unbekanntes Kennzeichen "XX-ZZ 999" abfragen | Ausgabe: "Kennzeichen unbekannt" | | |
| TF-008 | PF-012, PF-013 | Stammkunde im Dictionary vorhanden | Stammkunde nutzt Programm Basic (8 €) | Es werden 7,20 € (10 % Rabatt) abgerechnet und im Tagesumsatz erfasst | | |
| TF-009 | PF-020 | Mehrere Fahrzeuge fertig gewaschen | Menüpunkt "Statistik anzeigen" wählen | Tagesumsatz, Anzahl pro Programm und Ø Wartezeit stimmen mit der Handrechnung überein | | |
| TF-010 | PF-021, NF-001 | Hauptmenü geöffnet | Ungültige Eingabe "abc" im Menü eingeben | Fehlermeldung erscheint, Menü wird neu angezeigt, Programm stürzt nicht ab | | |

## 8. Zeit- und Arbeitsplan

| Meilenstein | Inhalt | Geplante Zeit (h) | Nachweis (Git-Tag oder Commit) |
|---|---|---|---|
| M1 | Projektgerüst, Datenmodell, Eigenbau-Queue und Fahrzeugannahme | 2,0 | Tag `m1-annahme` |
| M2 | Programme (`programme.json`), Stationen und Takt-Simulation | 2,5 | Tag `m2-takt` |
| M3 | Kundenstamm (Dictionary), Rabatt und Störungsmanagement | 2,0 | Tag `m3-kunden-stoerung` |
| M4 | Undo/Verlauf, Stornierung, Statistik und Konsolenmenü | 2,0 | Tag `m4-undo-statistik` |
| M5 | Tests durchführen, Dokumentation, README, KI-Protokoll | 1,5 | Tag `v1.0-abgabe` |

### 8.1 Risiken

| Risiko | Wahrscheinlichkeit | Gegenmaßnahme |
|---|---|---|
| Zeit reicht nicht | Mittel | Strikt zuerst die Muss-Anforderungen umsetzen, keine unnötige Optik bauen. |
| Fehler in der eigenen Queue (z. B. beim Stornieren) | Mittel | Eigene Queue früh separat testen, bevor die restliche Logik darauf aufbaut. |
| Logikfehler beim Weiterrücken im Takt | Hoch | Stationen konsequent von hinten nach vorn durchlaufen und Zwischenstände ausgeben. |

## 9. KI-Nutzung (Planung)

- **Eingesetzte Tools & Zweck:** Gemini als Unterstützung beim Strukturieren des Pflichtenhefts, bei Fragen zu C#-Syntax und bei der Fehlersuche (Debugging).
- **Bewusst nicht eingesetzt für:** Blindes Generieren und Übernehmen ganzer Klassen oder der kompletten Anwendung.
- **Verständnis sicherstellen:** Jeder Codeabschnitt wird selbst nachvollzogen, lokal im Debugger getestet und anhand der Testfälle geprüft, sodass alle Zeilen in der Abnahme erklärt werden können.

## 10. Änderungsprotokoll (wird in der Umsetzung gepflegt)

| Datum | Änderung am Pflichtenheft | Grund |
|---|---|---|
| | | |

