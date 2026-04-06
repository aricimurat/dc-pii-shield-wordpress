# DC PII Shield for WordPress

DC PII Shield erweitert WordPress/WooCommerce um eine UI-basierte Maskierung personenbezogener Daten im Admin-Backend, mit rollenbasierter Demaskierung und append-only Audit-Logging auf Applikationsebene.

## Why this project exists

In vielen WordPress- und WooCommerce-Installationen sind personenbezogene Daten wie Namen, E-Mail-Adressen, Telefonnummern und Adressen im Admin-Backend standardmäßig im Klartext sichtbar.

DC PII Shield reduziert dieses Risiko, indem personenbezogene Daten in der Admin-Oberfläche standardmäßig maskiert werden. Eine temporäre Demaskierung ist nur nach expliziter Freigabe möglich und wird protokolliert.

## Core idea

Das Plugin verfolgt drei Grundprinzipien:

- **Opt-in activation** – der Schutz ist nach Installation standardmäßig deaktiviert
- **UI-only protection** – die Maskierung greift ausschließlich in der WordPress-Admin-UI
- **Auditable access** – jeder Demaskierungsvorgang wird protokolliert

## Features

- Maskierung personenbezogener Daten im WordPress/WooCommerce-Backend
- Schutz von Namen, E-Mail-Adressen, Telefonnummern sowie Rechnungs- und Lieferadressen
- Rollenbasierte Demaskierung über definierte Berechtigung
- Temporäre Freigabe nur für die aktuelle Sitzung oder ein konfigurierbares Timeout
- Audit-Logging für Demaskierungsvorgänge
- Architektur für FIM/SIEM-nahe Auswertung vorbereitet
- Keine Änderung der Originaldaten in der WordPress-Datenbank
- Keine Beeinträchtigung von REST-API, Webhooks, Cronjobs oder ERP-Integrationen

## Scope and security model

DC PII Shield schützt die **Darstellung personenbezogener Daten in der HTML-Admin-UI**.

Nicht Teil des Schutzbereichs sind:

- direkter Datenbankzugriff
- SQL-Dumps
- externe Systeme mit Zugriff auf Originaldaten
- REST-API-Antworten, Webhooks oder andere Backend-Prozesse

Die Logik ist **append-only auf Applikationsebene**.  
Die Log-Tabelle wird durch das Plugin ausschließlich per `INSERT` beschrieben. Direkter Datenbankzugriff außerhalb der Applikation kann diese Schutzannahme umgehen.

## Example use cases

- WooCommerce-Shops mit mehreren Administratoren oder Support-Rollen
- Agentur-Setups mit wechselnden Projekt- und Wartungszugängen
- Umgebungen mit erhöhten Anforderungen an Datenschutz, Rechenschaftspflicht und Auditierbarkeit
- Projekte mit Bezug zu DSGVO, ISO/IEC 27001 oder BSI IT-Grundschutz

## Compatibility

- WordPress
- WooCommerce
- klassische Admin-Oberflächen mit personenbezogenen Feldern
- bestehende ERP-, Versand- und Exportprozesse, da die Datenebene unverändert bleibt

## Installation

1. Repository klonen oder herunterladen
2. Plugin in das WordPress-Plugin-Verzeichnis kopieren
3. Plugin im WordPress-Backend aktivieren
4. Shield-Konfiguration im Admin-Bereich vornehmen
5. Berechtigungen und Passwort für die Demaskierung definieren

## Current status

**Status:** Planning / Prototype

Dieses Repository dokumentiert aktuell vor allem Architektur, Sicherheitsmodell und Konzeptstand des Plugins. Die Implementierung kann sich im Zuge der Produktentwicklung noch ändern.

## Intended audience

Dieses Projekt richtet sich an:

- WordPress- und WooCommerce-Agenturen
- Betreiber sensibler Shop-Umgebungen
- Datenschutz- und Compliance-Verantwortliche
- technische Auditoren und Security-Teams

## Compliance relevance

DC PII Shield ist als technischer Baustein für datenschutzfreundlichere Backend-Prozesse konzipiert. Das Plugin kann organisatorische und technische Maßnahmen im Umfeld von DSGVO, ISO/IEC 27001 und IT-Grundschutz sinnvoll ergänzen, ersetzt aber keine vollständige Compliance-Bewertung.

## License

This project is licensed under the MIT License.  
See the [`LICENSE`](LICENSE) file for details.

## Author

**Murat Arici**  
Information Security / Compliance / WordPress Prototyping
