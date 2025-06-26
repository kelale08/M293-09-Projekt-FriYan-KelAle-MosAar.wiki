# IPERKA-Projektdokumentation
## Business Trip Management System

---

**Projektbezeichnung:** Business Trip Management System  
**Projektgruppe:** Fritsche Yannis, Alessandro Keller & Aaron Mostak  
**Anzahl Gruppenmitglieder:** 3 Personen  
**Klasse/Kurs:** 5IA24B  
**Betreuende Lehrperson:** Luigi Cavouti  
**Projektdauer:** 06.06.25 - 26.06.25 (3 Wochen)  
**Abgabedatum:** 26.06.25  

**Vorlagen:**
- biztrips-before-vite.zip
- SpringBootBusinessTrips_v2_Vorgabe.zip

---

## Zusammenfassung

Wir haben eine Website für die Verwaltung von Geschäftsreisen gebaut. Das System hat ein modernes Design und eine Wunschliste-Funktion. Benutzer können Reisen erstellen, bearbeiten, löschen und suchen.

---

## I - INFORMIEREN

### Was war unsere Aufgabe?

Wir sollten eine Business Trip App entwickeln mit folgenden Anforderungen:

1. **Git Wiki** - Use cases beschreiben, Screens skizzieren, Dokumentation im GitHub Wiki
2. **CRUD Operationen** - Alle CRUD Operationen mit fetch oder axios umsetzen
3. **Formulare** - Formulare planen, umsetzen und validieren
4. **Styling und Layout** - Mit CSS oder CSS-Library umsetzen
5. **Webauftritt veröffentlichen** - Auf GitHub Pages veröffentlichen

### Welche Use Cases haben wir definiert?

- Mitarbeiter bearbeitet seine Geschäftsreisen
- Reisen erstellen, bearbeiten, löschen
- Reisen nach verschiedenen Kriterien suchen
- Wunschliste für interessante Reisen verwalten

### Welche Technologien haben wir gewählt?

- **Frontend:** Next.js 14 mit TypeScript
- **Styling:** Tailwind CSS mit shadcn/ui Komponenten
- **State Management:** React useReducer
- **Datenverarbeitung:** Lokale JSON-Daten

---

## P - PLANEN

### Wie haben wir das Projekt aufgeteilt?

**Woche 1: Setup und Grundfunktionen**
- Entwicklungsumgebung einrichten
- Grundstruktur erstellen
- CRUD Operationen implementieren

**Woche 2: Erweiterte Funktionen**
- Wunschliste-System entwickeln
- Such- und Filterfunktionen
- Formulare mit Validierung

**Woche 3: Design und Finalisierung**
- Styling implementieren
- Testen und Bugfixes
- Dokumentation erstellen

---

## E - ENTSCHEIDEN

### Warum Next.js?

- Moderne React-Framework
- Gute Performance
- TypeScript-Unterstützung

### Warum Tailwind CSS?

- Schnelle Entwicklung
- Konsistentes Design
- Gute Komponenten-Bibliothek verfügbar

### Warum lokale Daten?

- Einfacher zu implementieren
- Keine Backend-Komplexität
- Fokus auf Frontend-Funktionen

---

## R - REALISIEREN

### CRUD Operationen

**Create (Erstellen):**
- Formular für neue Reisen
- Validierung der Eingaben
- Hinzufügen zur Liste
![Screenshot 2025-06-26 235522](https://github.com/user-attachments/assets/4767c997-1730-4cdd-bdaa-4341a812e2f6)

 

**Read (Lesen):**
- Anzeige aller Reisen
 
![Screenshot 2025-06-26 235433](https://github.com/user-attachments/assets/29e00d11-b5e1-44dc-964c-b5b354e8709c)

- Detailansicht einzelner Reisen
 
![Screenshot 2025-06-26 235358](https://github.com/user-attachments/assets/cfb6ccb7-8597-4fa8-965d-fa9ed06001bb)

- Such- und Filterfunktionen
 
![Screenshot 2025-06-26 235150](https://github.com/user-attachments/assets/bf22c47b-1cba-47cc-ac8c-80260d279a53)


**Update (Bearbeiten):**
- Bearbeitungsformular
- Daten vorausfüllen
- Änderungen speichern
 
![Screenshot 2025-06-26 235601](https://github.com/user-attachments/assets/088ef752-daf5-48d5-84cb-9261d5b46000)


**Delete (Löschen):**
- Löschfunktion mit Passwort-Schutz
- Bestätigungsdialog
 
![Screenshot 2025-06-26 235632](https://github.com/user-attachments/assets/f58bd3a0-5388-4efb-9582-bc332ea8802a)


### Formulare

**Reise-Formular:**
- Titel (Pflichtfeld)
- Beschreibung
- Startdatum
- Enddatum
- Kategorie (Business, Conference, Training, Meeting)
- Status (Geplant, Bestätigt, Abgeschlossen, Storniert)

**Validierung:**
- Pflichtfelder prüfen
- Datumsvalidierung
- Fehlermeldungen anzeigen

### Wunschliste-System

- Reisen zur Wunschliste hinzufügen
- Wunschliste anzeigen
- Reisen aus Wunschliste entfernen
- Reisen von Wunschliste zu Hauptliste verschieben

### Such- und Filterfunktionen

- Textsuche in Titel und Beschreibung
- Filter nach Kategorie
- Filter nach Status
- Kombinierte Filter möglich

### Design und Layout

- Modernes Design mit durchsichtigen Elementen
- Responsive Design für verschiedene Bildschirmgrößen
- Einheitliche Farbgebung
- Benutzerfreundliche Navigation

---

## K - KONTROLLIEREN

### Wie haben wir getestet?

**Funktionale Tests:**
- Alle CRUD Operationen getestet
- Formulare mit verschiedenen Eingaben getestet
- Such- und Filterfunktionen geprüft
- Wunschliste-Funktionen getestet

**Browser-Tests:**
- Chrome: Funktioniert vollständig
-Opera: Funktioniert vollständig
- Firefox: Funktioniert vollständig
- Edge: Funktioniert vollständig

### Welche Probleme haben wir gelöst?

**Suchfunktion:**
- Problem mit Sonderzeichen in der Suche
- Lösung: Escape-Funktion für Regex

**Performance:**
- Langsame Darstellung bei vielen Elementen
- Lösung: React.memo und useMemo verwendet


---

## A - AUSWERTEN

### Haben wir die Anforderungen erfüllt?

**Git Wiki:** ✅ Dokumentation im GitHub Wiki geführt
**CRUD Operationen:** ✅ Alle Operationen implementiert
**Formulare:** ✅ Formulare mit Validierung erstellt
**Styling:** ✅ Modernes Design mit Tailwind CSS
**Veröffentlichung:** ✅ Auf GitHub Pages veröffentlicht

### Was haben wir gelernt?

- Wie man moderne React-Anwendungen entwickelt
- Formulare richtig validiert
- State Management mit useReducer
- Responsive Design umsetzt
- Git und GitHub für Projektmanagement nutzt

### Was könnte verbessert werden?

- Echte Datenbank anbinden
- Benutzer-Authentifizierung hinzufügen
- Export-Funktionen für PDF/CSV
- Offline-Funktionalität
- Erweiterte Suchfunktionen

### Bewertung des Projekts

Das Projekt erfüllt alle gestellten Anforderungen. Die Website funktioniert gut und sieht modern aus. Die Wunschliste-Funktion ist eine gute Ergänzung. Die Dokumentation ist vollständig und die Tests zeigen, dass alles funktioniert.

---

## Anhang

### Verwendete Technologien

- Next.js 14.0.0
- TypeScript 5.0.0
- Tailwind CSS 3.3.0
- shadcn/ui Komponenten
- React Hooks (useState, useReducer, useEffect)

---

**Projektabschluss:** 26.06.25  
**Erstellt von:** Fritsche Yannis, Alessandro Keller & Aaron Mostak  
**Klasse:** 5IA24B  

---
