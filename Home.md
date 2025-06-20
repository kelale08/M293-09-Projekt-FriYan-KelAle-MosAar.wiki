**# Business Trip Application – Wiki**


Planung und Vorbereitung
Zu Beginn stand eine strukturierte Planungsphase im Mittelpunkt. In einem ersten Kick-off-Meeting wurden die Rahmenbedingungen des Projekts besprochen: Zielsetzung, Zielgruppe, technische Anforderungen und organisatorische Abläufe. Es wurde entschieden, dass die Anwendung als klassische Client-Server-Architektur umgesetzt wird, mit einem React-Frontend und einem Spring Boot-Backend. Dabei sollen moderne Softwareentwicklungspraktiken wie Continuous Integration, modulare Architektur, Mobile-First-Design und Versionskontrolle über GitHub angewendet werden.

Im Anschluss an das Kick-off wurden die ersten Aufgaben verteilt:

Einrichtung der GitHub-Struktur (Repository, Wiki, Issues, Branching-Strategie)

Aufsetzen der lokalen Entwicklungsumgebungen (Node.js, Java JDK, Maven, IDEs)

Erstellung eines initialen Zeitplans mit Meilensteinen und Sprintzielen

Technologierecherche zur möglichen Integration externer Dienste (Kalender, Buchungssysteme etc.)

Sammlung und Dokumentation erster Use Cases aus Sicht von Mitarbeitenden und Projektleitenden

Daraufhin wurde mit der technischen Initialisierung begonnen. Die Projektstruktur wurde erfolgreich aufgesetzt:

React-Frontend-Projekt erstellt und lokal lauffähig gemacht

Spring Boot-Backend-Projekt mit Maven initialisiert

Git-Repository eingerichtet, erste Commits durchgeführt, grundlegende Branch-Struktur angelegt

Erste Ideensammlung – Funktionsübersicht
Basierend auf den gesammelten Anforderungen und der Zielgruppendefinition haben wir in einer ersten Ideensammlung die folgenden möglichen Module und Funktionen für die Anwendung identifiziert:

Dashboard für Projektmanager
Eine übersichtliche Ansicht aller Business Trips mit Filtermöglichkeiten nach Status, Mitarbeitenden und Reisedatum.

Mitarbeiter-Portal
Ein personalisierter Bereich, in dem Nutzer:innen ihre eigenen Geschäftsreisen einsehen, bearbeiten und neue Reisen beantragen können.

Spesenmanagement
Funktion zur Erfassung und Verwaltung von Spesen inklusive Belegupload. Ziel ist eine transparente, einfache und digitalisierte Abrechnung.

Flugbuchungsintegration
Möglichkeit, Flüge direkt in der App über eine externe API zu suchen und zu buchen, um die Planung effizienter zu gestalten.

Kalenderintegration
Synchronisation mit bestehenden Kalenderdiensten wie Google Calendar oder Outlook, um Reisedaten automatisch zu übernehmen und Terminüberschneidungen zu vermeiden.

Benachrichtigungssystem
Automatische Erinnerungen für anstehende Reisen, fehlende Genehmigungen oder ausstehende Spesenabrechnungen, optional per E-Mail oder In-App.

Reporting-Tool
Generierung von Reports zu Reisetätigkeiten und -kosten für das Management, inklusive Exportmöglichkeit (z. B. PDF, Excel).

Mobile-First Design
Die Anwendung wird von Anfang an für die Nutzung auf mobilen Endgeräten optimiert, um eine flexible Nutzung unterwegs zu ermöglichen.