# IoT-Plattform Cumulocity im Praxistest: Was eine Bachelorarbeit über Plattformauswahl lehrt

*Von Bayrem Trabelsi. Grundlage ist meine Bachelorarbeit "Evaluation der Eignung der IoT-Lösung Cumulocity für einen ausgewählten Industrie-4.0-Anwendungsfall mit prototypischer Umsetzung" (Hochschule Ludwigshafen, Betreuer: Prof. Dr. Frank Thomé, 2023).*

---

## Worum ging es?

Industrie 4.0 braucht Daten aus Maschinen, und dafür braucht es eine IoT-Plattform: Sie verbindet Sensoren, speichert und visualisiert Messwerte, verwaltet Geräte und löst Alarme aus. Am IoT-Labor meiner Hochschule lief bis dahin ThingsBoard, eine Open-Source-Plattform. Die Frage meiner Arbeit war: **Eignet sich Cumulocity IoT der Software AG als Alternative für einen Zustandsüberwachungs-Anwendungsfall?**

## Grundlagen in drei Minuten

- **IoT:** vernetzte Geräte mit Sensoren, die Daten austauschen (Smart Factory, Logistik, Landwirtschaft, Smart City, eHealth).
- **MQTT:** ein leichtgewichtiges Publish/Subscribe-Protokoll (Standard: [1]). Geräte (Clients) senden Nachrichten an einen Broker, der sie an Abonnenten verteilt. Es kennt drei Zustellgarantien (QoS 0, 1, 2) und eignet sich für schwache Netze.
- **Weitere Protokolle:** CoAP (für sehr kleine Geräte) und DDS (für Echtzeitsysteme).
- **Digitaler Zwilling:** ein virtuelles Abbild eines physischen Objekts, das mit Echtzeitdaten gespeist wird [2].
- **IoT-Plattform-Architektur:** sechs Schichten von Geräten über Netzwerk, Daten und Analyse bis zu Anwendung und Sicherheit.

## Der Anwendungsfall

Ein Nutzer soll Sensordaten (Temperatur, Feuchtigkeit, Luftdruck, Beleuchtungsstärke) in Echtzeit oder historisch als Diagramm sehen, einen Zeitbereich wählen und Alarme mit Schwellenwerten konfigurieren können. Dazu habe ich funktionale und nicht-funktionale Anforderungen formuliert, unter anderem MQTT-Unterstützung, Daten in nahezu Echtzeit, geringe Latenz, Skalierbarkeit, Verschlüsselung, rollenbasierte Zugriffskontrolle, Dokumentation und Support.

Die Architektur: Sensoren am Raspberry Pi senden über **thin-edge.io** [3] und einen lokalen **Mosquitto-MQTT-Broker** per MQTT-Bridge in den Cumulocity-Tenant.

## Cumulocity in Kürze

Die folgenden Angaben stützen sich auf die Produktdokumentation [4].

- **Cockpit:** Dashboards, Widgets, Asset-Hierarchien, intelligente Regeln, Berichte, Datenexport.
- **Geräteverwaltung:** Registrierung einzeln oder per CSV, Gruppen, Fernüberwachung.
- **Sicherheit:** Authentifizierung, Verschlüsselung, sichere Kommunikationsprotokolle.

## Die Bewertung

Ich habe die Plattform anhand von zehn Kriterien bewertet, abgeleitet aus Fachartikeln zur Plattformauswahl:

| Kriterium | Punkte (1 bis 10) |
|---|---|
| Konnektivität und Protokolle | 9 |
| Skalierbarkeit | 9 |
| Sicherheit | 8 |
| Geräteverwaltung | 9 |
| Datenverwaltung und Analytik | 8 |
| Integration und Interoperabilität | 9 |
| Entwicklerfreundlichkeit | 8 |
| Verlässlichkeit und Leistung | 9 |
| Kosten und Lizenzierung | 10 |
| Anbieter-Support und Community | 8 |

Der ungewichtete Durchschnitt liegt bei 8,7 (eigene Nachrechnung, in der Arbeit selbst steht keine Gesamtzahl).

## Was ich heute anders einordnen würde

Ehrlichkeit gehört zu einer guten Evaluation, deshalb hier die Schwächen meiner eigenen Arbeit:

1. **Der Prototyp lief nicht durch.** Beim letzten Schritt, `tedge connect c8y`, scheiterte die Verbindung am Mosquitto-Dienst (fehlende Konfigurationsdatei, vermutlich falsche Dateiberechtigungen). Die Bewertung beruht deshalb auf der offiziellen Dokumentation und Nutzerbewertungen, nicht auf einem erfolgreichen Ende-zu-Ende-Test.
2. **Das Kostenkriterium war verzerrt.** Die 10 Punkte gibt es, weil meine Hochschule durch eine Partnerschaft kostenlosen Zugang hat. In einem Unternehmen sähe das anders aus. Ohne dieses Kriterium läge der Durchschnitt bei 8,6.
3. **Keine Gewichtung, kein Vergleich.** Ich habe nur eine Plattform bewertet, ohne Alternative (ThingsBoard, MindSphere) daneben zu stellen. Ein Vergleich mit gewichteten Kriterien ist aussagekräftiger. Genau das habe ich später in meiner Fallstudie zur Digital-Twin-Auswahl gemacht.

## Was ich mitgenommen habe

- **Ein Prototyp deckt Probleme auf, die keine Dokumentation zeigt.** Der Fehler beim Verbindungsaufbau hat mir mehr über Konfiguration, Zertifikate und Berechtigungen beigebracht als jedes Kapitel.
- **Bewertungen brauchen einen Maßstab.** Punktzahlen ohne Gewichte und Alternativen sagen wenig.
- **Plattformauswahl ist keine reine Technikfrage.** Lizenz, Betrieb, Integration und Support entscheiden mit.

## Quellen

1. OASIS (2019): MQTT Version 5.0, OASIS Standard. https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html
2. Tao, F., Zhang, H., Liu, A., Nee, A. Y. C. (2019): Digital Twin in Industry: State-of-the-Art. IEEE Transactions on Industrial Informatics 15(4), S. 2405–2415. https://doi.org/10.1109/TII.2018.2873186
3. thin-edge.io: Open-Source-Edge-Framework für IoT-Geräte, Projekt und Dokumentation. https://github.com/thin-edge/thin-edge.io und https://thin-edge.github.io/thin-edge.io/
4. Cumulocity: Device integration using MQTT (Produktdokumentation). https://cumulocity.com/docs/device-integration/mqtt/

*Hinweis: Preise, Herstellerangaben und Aussagen zu Produkten geben den Stand der jeweiligen Studienarbeit wieder. Alle Links wurden zuletzt im November 2026 gesucht oder abgerufen; Quellen mit dem Vermerk "wie in der Studienarbeit zitiert" sind dort im Literaturverzeichnis nachzuschlagen.*

---

*Ich suche zum 01.03.2027 den Einstieg als Junior IT Consultant oder IT Business Analyst. [LinkedIn](https://linkedin.com/in/bayremtrabelsi)*
