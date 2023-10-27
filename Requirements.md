> Those Reqierments where created after a single Customer Interview in the Span of 1 Week
> According to the groups decision this Specification is in German

# Project Drivers
## 1. Purpose of the project
Das Projekt soll die Anzeige von Terminen auf einem Touch Display ermöglichen.
Das Projekt soll visuell die Route zum Termin anzeigen.

## 2. Stakeholders incl. Personas
### Stakeholder:
- Kunde
- Studierende
- Besucher
- Lehrende
- Administrator

### User:
Eric (20) ist ein Student des Studiengangs SWB, hat keine Erfahrung mit Computern, da er im ersten Semester ist. Er mag es, in seiner Freizeit Videospiele zu spielen. Außerdem geht er regelmäßig in die Hochschule, um in der Bibliothek zu lernen und schaut sich grundsätzlich die Vorlesungen gerne in Person an.

Szenario:

Eric ist das erste Mal an der Hochschule, um eine Vorlesung zu besuchen. Er weiß in welchem Raum die Vorlesung stattfindet, sucht in der Applikation nach der Raumnummer und bekommt den Weg zum Vorlesungsraum gezeigt. 


### Admin:
Erwin (29) ist Angestellter der Hochschule und kümmert sich um einige der administrativen Aufgaben an der Hochschule, wie z.B. das Erstellen von Stundenplänen. In seiner Freizeit entwickelt er seine eigene kleine Dating App für Studierende. Diese hat bisher nicht viel Erfolg. Außerdem macht er gerne Bilder.

Szenario:

Erwin möchte eine Veranstaltung hinzufügen. Dafür loggt er sich Zuhause in die Applikation mit den Admin Login-Daten ein. Nun kommt er mit einem Button klick zur Einstellungsseite und gibt die relevanten Daten für die Veranstaltung an.

### Lehrende:

Erika (37) ist leitende Professorin der Fakultät WT. Sie hatte in der Vergangenheit eine leitende Position in einer großen Firma. Dort war sie aber nie wirklich zufrieden, also ist sie in den lehrenden Bereich gewechselt. In ihrer Freizeit schraubt sie leidenschaftlich gerne an ihrem gelben VW Käfer.   

Szenario:

Erika ist krank und kann die nächste Vorlesung in 2 Tagen nicht halten. Dafür loggt sie sich Zuhause in die Applikation mit ihren Login-Daten ein. Sie bekommt eine Liste mit all ihren Veranstaltungen und cancelt die spezifische Vorlesung mit einem Button.

## 3. Users
Im Falle dieses Projekts sind alle Stakeholder ebenfalls User. Siehe daher “Stakeholder”.

# Project Constraints
## 4. Mandated Constraints
Das Projekt ist nicht mit existierenden Systemen integriert.
## 5. Naming Conventions and Definitions
### Appointment
Appointments sind offizielle Termine, die einem Raum zugeordnet sind.
### Lehrende
Alle Personen, die eine lehrende Rolle besitzen, beispielsweise Professoren oder Lehrbeauftragte.
## 6. Facts and Assumptions
Es wird davon ausgegangen, dass die Touchscreens bereits gestellt sind.
Der Touchscreen soll eine Landscape Darstellung ermöglichen.


## Use Cases Diagrams
![image1](https://github.com/MaxTrautwein/HS-Esslingen-G3-WS2324-FIS/assets/46843360/924a8c8b-7989-400e-9dc6-4a0bcc75f31e)
![image2](https://github.com/MaxTrautwein/HS-Esslingen-G3-WS2324-FIS/assets/46843360/6884be22-b9c9-4040-80c9-d29ce1b1c17b)
![image3](https://github.com/MaxTrautwein/HS-Esslingen-G3-WS2324-FIS/assets/46843360/f2482994-ba47-41a0-aed7-9500d439159e)

# Functional Requirements
## 7. Scope of the work
### REQ-F-SoW-001 Locations
Es muss für das Gebäude F1 der Flandernstraße unterstützt werden.
## 8. Scope of the product
### REQ-F-SoP-001 Energie Sparen
Energie-Sparmaßnahmen sind Out of Scope.
## 9. Functional and Data Requirements
### REQ-F-FD-001 Default View
Es gibt eine Standardansicht, die in kürze startende Appointments nach Startzeit sortiert  und weiter unten alle anderen Appointments des Tages anzeigt.
### REQ-F-FD-002 Search Bar
Es gibt eine Searchbar, die die Funktionalität hat, nach einem bestimmten Raum zu suchen, um eine zugehörige Wegbeschreibung zu erhalten (REQ-F-FD-003).
### REQ-F-FD-003 Route
Die Routen Ansicht erklärt dem User, wie man zu dem gewünschten Raum kommt, durch eine genaue grafische Wegbeschreibung. und andere Informationen wie z.B. das Stockwerk, in dem sich der Raum befindet und wie der Raum zu erreichen ist (Treppen/Aufzug).
### REQ-F-FD-004 Filter
Die angezeigten Appointments können nach Studiengang sowie Schwerpunkt gefiltert werden.
### REQ-F-FD-005 Lehrende
Die Lehrenden können über den separaten Zugriffspunkt (REQ-NF-S-002)  ihre eigenen Appointments einsehen, absagen und die Absage rückgängig machen.
### REQ-F-FD-006 Admin
Der Admin kann über den separaten Zugriffspunkt (REQ-NF-S-002) alle Appointments vollständig erstellen, bearbeiten und löschen.
### REQ-F-FD-007 Notifications
Es soll eine Ansicht geben, in der abgesagte Appointments angezeigt werden.
Dabei sollen abgesagte Appointments für die nächsten Tage angezeigt werden.
### REQ-F-FD-008 Default View Button
Es soll einen Button geben, der bei Betätigung direkt in den Default View (REQ-F-FD-001) wechselt.
### REQ-F-FD-009 Appointments interagierbar
Es soll eine Möglichkeit geben, mit den Appointments zu interagieren, um Details von einem Appointment zu bekommen.
### REQ-F-FD-010 Appointments Details
Zu den Details eines Appointments gehören
- Name
- Lehrende Person
- Raum
- Beschreibung
- Zielgruppe
- Start Zeitpunkt
- End Zeitpunkt

Optional kann angezeigt werden, ob das Appointment sich wiederholt.
### REQ-F-FD-011 Barrierefreie Route
Zur Routenbeschreibung (REQ-F-FD-003) soll es die Möglichkeit geben, sich eine barrierefreie alternative Route anzeigen zu lassen.
### REQ-F-FD-012 Admin Search Bar
Es gibt im separaten Zugriffspunkt (REQ-NF-S-002) für den Admin die Möglichkeit, alle Appointments mit einer Suche zu filtern.

# Non-Functional Requirements
## 10. Look and Feel
### REQ-NF-LF-001 Accessibility Interface
Die Optionen zur Anpassung der Schriftgröße (REQ-NF-UH-001), Sprache (REQ-NF-UH-002) sowie Home (REQ-F-FD-008)  sollten dementsprechend zugänglich sein.

### REQ-NF-LF-002 Datum
Das aktuelle Datum und die Uhrzeit sollten angezeigt werden.

### REQ-NF-LF-003 Ansicht
Um nicht zu viele Informationen darzustellen, sollen nur Appointments für den derzeitigen Tag angezeigt werden.

### REQ-NF-LF-004 Abgesagte Appointments
Abgesagte Appointments sollten klar als solche erkennbar sein.

### REQ-NF-LF-005 Leerlauf
Nach einer bestimmten Zeit im Leerlauf tritt der Default View (REQ-F-FD-001) ein.

### REQ-NF-LF-006 Kein Lockscreen
Es soll keinen Lockscreen geben.
## 11. Usability and Humanity
### REQ-NF-UH-001 Schriftgröße
Das Nutzer-Interface soll eine größere Schriftgröße unterstützen, wenn diese für die Accessibility notwendig ist.

### REQ-NF-UH-002 Deutsches und Englische Interface

Das Interface sollte in deutscher und englischer Sprache verfügbar sein.


## 12. Maintainability and Support
### REQ-NF-MS-001 Option Timeout
Die Zeit, welche in (REQ-NF-LF-005) spezifiziert ist, sollte konfigurierbar sein.
## 13. Security
### REQ-NF-S-001 Zugriffsschutz
Der Zugriff für Lehrende und Admins muss zugriffsgeschützt sein.
### REQ-NF-S-002 Zugriffspunkt
Der Zugriff für User, die unter (REQ-NF-S-001) fallen, muss separat vom Display-Punkt erfolgen, um die Login-Daten geheim zu halten.