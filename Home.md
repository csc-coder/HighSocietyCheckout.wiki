# Testplan für High Society Checkout - Version 1.0

## Übersicht
Dieser Testplan beschreibt die zu testenden Fragments und Funktionen, um sicherzustellen, dass die App korrekt und wie erwartet funktioniert.

## Aufgabenliste

### 1. **Installations-Test**
- **Beschreibung**: Teste den Download, die Installation und den ersten Start der App.
- **Ziel**: Sicherstellen, dass die App problemlos installiert und gestartet werden kann.
- **Erwartetes Ergebnis**: Keine Fehler während Installation oder Start.

### 2. **RFID-Scan (FragmentScan)**
- **Beschreibung**: Teste das Scannen von RFID-Tags zur Mitgliedserkennung.
- **Ziel**: Prüfe, ob Mitglieder durch das Scannen korrekt erkannt werden.
- **Erwartetes Ergebnis**: Erfolgreiches Scannen und korrekte Anzeige der Mitgliedsdaten.

### 3. **Registrierung (FragmentRegister)**
- **Beschreibung**: Teste die Registrierung neuer Mitglieder und das Hinzufügen von RFID-Tags.
- **Ziel**: Sicherstellen, dass neue Mitglieder korrekt registriert und gespeichert werden.
- **Erwartetes Ergebnis**: Mitgliedsdaten werden erfolgreich gespeichert und angezeigt.

### 4. **Cannabis-Abgabe (FragmentHarvest)**
- **Beschreibung**: Teste die Dokumentation und Verwaltung der Cannabis-Ausgabe.
- **Ziel**: Prüfe, ob Cannabis korrekt den Mitgliedern zugeordnet und die Ausgaben dokumentiert werden.
- **Erwartetes Ergebnis**: Transaktionen werden korrekt aufgezeichnet und dargestellt.

### 5. **Datenverwaltung (FragmentDBManager)**
- **Beschreibung**: Teste die Verwaltung der gespeicherten Mitgliedsdaten in der lokalen Datenbank.
- **Ziel**: Sicherstellen, dass Daten korrekt gespeichert und abgerufen werden können.
- **Erwartetes Ergebnis**: Alle gespeicherten Daten sind vollständig abrufbar.

### 6. **RFID-Tag Formatierung (FragmentRFIDFormatter)**
- **Beschreibung**: Teste das Formatieren und Konfigurieren von RFID-Tags.
- **Ziel**: Prüfen, ob RFID-Tags korrekt formatiert und auf neue Mitglieder registriert werden.
- **Erwartetes Ergebnis**: RFID-Tags sind erfolgreich formatiert und zugeordnet.

### 7. **Log-Verwaltung (FragmentLogs)**
- **Beschreibung**: Teste die Anzeige und Verwaltung der Logs.
- **Ziel**: Überprüfe, ob alle Aktionen in den Logs korrekt dokumentiert werden.
- **Erwartetes Ergebnis**: Alle Aktionen werden vollständig in den Logs erfasst.

### 8. **Einstellungen (FragmentSettings)**
- **Beschreibung**: Teste verschiedene Einstellungen, wie Offline-Modus und Sicherheitsoptionen.
- **Ziel**: Prüfen, ob die Einstellungen korrekt funktionieren und gespeichert werden.
- **Erwartetes Ergebnis**: Alle Einstellungen werden korrekt übernommen.

## Feedback und Berichterstattung
- Tester erstellen für jeden Test ein **Issue** und dokumentieren ihre Ergebnisse.
- Diskutiert Fragen und Rückmeldungen in den **GitHub Discussions**.

---

## Vielen Dank für eure Unterstützung!
