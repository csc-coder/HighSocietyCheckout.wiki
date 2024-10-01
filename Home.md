# Testplan für High Society Checkout - Version 1.0

## Übersicht
Dieser Testplan beschreibt die zu testenden Fragments und enthält detaillierte Klickpfade, um eine vollständige Prüfung sicherzustellen.

## Aufgabenliste mit Klickpfaden

### 1. **Installations-Test**
- **Beschreibung**: Teste die Installation und den ersten Start der App.
- **Klickpfad**: 
  - App installieren
  - App starten
- **Erwartetes Ergebnis**: App startet ohne Fehler, und der **Scan Screen** wird angezeigt.

### 2. **RFID-Scan**
- **Beschreibung**: Teste das Scannen von RFID-Tags zur Mitgliedserkennung.
- **Klickpfad**: 
  - Starte App → Halte den RFID-Tag an das Lesegerät
  - Wenn Mitglied bekannt: Weiterleitung zum **Harvest Screen**
  - Wenn Mitglied unbekannt: Weiterleitung zum **Register Screen**
- **Erwartetes Ergebnis**: Mitgliedsdaten werden korrekt angezeigt, oder Registrierungsmöglichkeit erscheint.

### 3. **Registrierung**
- **Beschreibung**: Teste die Registrierung neuer Mitglieder.
- **Klickpfad**: 
  - **Scan Screen** → Scanne RFID-Tag eines neuen Mitglieds → Weiterleitung zum **Register-Screen**
  - Mitgliedsdaten ausfüllen (ID-Nummer, Geburtsdatum, Geburtsort)
  - Klicke auf "Tag initialisieren" → Weiterleitung zum **Initialize Tag Screen**
  - Klicke auf "Bestätigen" → Weiterleitung zum **Confirm Screen**
- **Erwartetes Ergebnis**: Mitgliedsdaten werden erfolgreich gespeichert, siehe **Data Manager**.

### 4. **Cannabis-Abgabe**
- **Beschreibung**: Teste die Verwaltung der Cannabis-Abgabe.
- **Klickpfad**: 
  - **Scan Screen** → Scanne RFID-Tag eines Mitglieds → Weiterleitung zum **Ernte-Screen**
  - Cannabis-Ausgabemenge eingeben
  - Bestätige Transaktion → Weiterleitung zum **Confirm Screen**
- **Erwartetes Ergebnis**: Transaktion wird korrekt dokumentiert.

### 5. **Datenverwaltung**
- **Beschreibung**: Teste die Verwaltung der Mitgliedsdaten in der lokalen Datenbank.
- **Klickpfad**: 
  - **Scan Screen** → Menü öffnen → Wähle **DB Manager**
  - Prüfe gespeicherte Mitgliedsdaten (Hashes und Harvests)
- **Erwartetes Ergebnis**: Mitgliedsdaten und deren Harvests sind korrekt gespeichert und abrufbar.

### 6. **RFID-Tag Formatierung (FragmentRFIDFormatter)**
- **Beschreibung**: Teste das Formatieren von RFID-Tags.
- **Klickpfad**: 
  - **Scan Screen** → Menü öffnen → Wähle **Clear Tag**
  - halte den RFID-Tag an den Scanner
- **Erwartetes Ergebnis**: RFID-Tag wird erfolgreich formatiert.

### 7. **Log-Viewer**
- **Beschreibung**: Teste die Anzeige der Logs.
- **Klickpfad**: 
  - **Scan Screen** → Menü öffnen → Wähle **Show Logs** 
- **Erwartetes Ergebnis**: Aktionen werden vollständig protokolliert.

## Feedback und Berichterstattung
- Tester erstellen für jeden Test ein **Issue** in GitHub und dokumentieren ihre Ergebnisse.
- Fragen und Rückmeldungen werden in den **GitHub Discussions** besprochen.
- alternativ kann auch ein Google Doc angelegt werden

---

## Vielen Dank für eure Unterstützung!
