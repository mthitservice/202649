# Microsoft 365 Copilot – Governance, Compliance und sichere Einführung in der Praxis
## Aufbaukurs

**Trainer:** Michael Lindner  
**Termin:** Montag, 30. November bis Dienstag, 1. Dezember 2026  

## Kursbeschreibung

Microsoft 365 Copilot kann Arbeitsprozesse unterstützen, greift dabei aber auf Inhalte zu, für die die jeweilige Person bereits berechtigt ist. Eine sichere und nachhaltige Einführung setzt deshalb eine gute Kenntnis der Gesamtarchitektur, sauber verwaltete Berechtigungen sowie geeignete Datenschutz-, Sicherheits- und Compliance-Maßnahmen voraus.

Der Aufbaukurs führt in drei Labs von der Copilot-Architektur über die Vorbereitung des Microsoft-365-Tenants bis zur Governance unterschiedlicher KI-Systeme. Praxisfälle übertragen die Inhalte in Sicherheitsvorkehrungen, Tenant-Readiness-Prüfungen und einen umsetzbaren Maßnahmenplan.

## Lernziele

Nach dem Kurs können die Teilnehmenden:

- die Copilot-Gesamtarchitektur anhand der eigenen Microsoft-Umgebung erklären;
- den Zusammenhang zwischen Microsoft Graph, Inhalten und bestehenden Benutzerberechtigungen beschreiben;
- typische Risiken aus unübersichtlichen oder übermäßigen Berechtigungen erkennen und priorisieren;
- Maßnahmen für Least Privilege und eine kontrollierte Datenfreigabe ableiten;
- notwendige Vorbereitungen und Prüfschritte für einen Copilot-Pilot im Tenant planen;
- Datenschutz-, Informationsschutz- und Compliance-Anforderungen in geeignete technische und organisatorische Kontrollen übersetzen;
- KI-Systeme, Datenflüsse und erforderliche Governance-Kontrollen systematisch erfassen;
- Governance, Adoption und kontinuierliche Verbesserung in einem Einführungsplan zusammenführen.

## Zielgruppe und Voraussetzungen

**Zielgruppe:** IT- und Microsoft-365-Administratoren, Informationssicherheits- und Datenschutzverantwortliche, Compliance-Teams, Projektleitungen sowie Verantwortliche für die Einführung und Adoption von Microsoft 365 Copilot.

**Voraussetzungen:** Grundkenntnisse in Microsoft 365, Entra ID, SharePoint und Teams. Für die Übungen ist kein Zugriff auf einen Produktivtenant erforderlich; die Fälle können anhand bereitgestellter Szenarien bearbeitet werden.

## Die drei Labs

### Lab 1 – Microsoft-365-Copilot-Architektur und Sicherheitsplanung

Das Lab ordnet Microsoft 365 Copilot in die Microsoft-365-Umgebung ein. Die Teilnehmenden gehen anhand des Architekturbilds den typischen logischen Ablauf durch:

1. Mitarbeitende melden sich mit ihrer Organisationsidentität an; Microsoft Entra ID stellt Identität und Zugriffskontext bereit.
2. Copilot wird in einer lizenzierten Microsoft-365-Erfahrung aufgerufen, zum Beispiel in den unterstützten Apps oder der Copilot-App.
3. Für die Arbeitskontextualisierung werden – soweit für den jeweiligen Dienst und Anwendungsfall verfügbar – Informationen aus Microsoft Graph und angebundenen Microsoft-365-Diensten wie SharePoint, OneDrive, Teams und Exchange berücksichtigt.
4. Die Antwort wird mit dem Modell erzeugt und im jeweiligen Copilot-Erlebnis bereitgestellt. Maßgeblich bleiben die Identität und die vorhandenen Berechtigungen des Benutzers; Copilot soll keine zusätzlichen Zugriffsrechte vergeben.

Die Grafik zeigt ein vereinfachtes Architektur-Zielbild. Konkrete Datenquellen, Funktionen und Datenflüsse sind abhängig von Produkt, Lizenzierung, Tenant-Konfiguration und den jeweils aktuellen Microsoft-Diensten.

**Zu planende Sicherheitsvorkehrungen:**

- **Identität und privilegierter Zugriff:** starke Authentifizierung, geeignete Conditional-Access-Regeln sowie klar begrenzte und überprüfte Administratorrollen.
- **Berechtigungen und Freigaben:** SharePoint-/OneDrive-Berechtigungen, Gruppen, externe Freigaben und verwaiste Inhalte prüfen; Überfreigaben vor dem Pilot priorisiert beheben.
- **Informationsschutz:** Schutzbedarf und Kennzeichnung sensibler Inhalte festlegen; verfügbare Sensitivity-Label-, Verschlüsselungs- und DLP-Maßnahmen passend zu Anforderungen und Lizenzierung konfigurieren.
- **Aufbewahrung und Nachweis:** Aufbewahrungs-, Audit- und eDiscovery-Anforderungen sowie Verantwortlichkeiten und Eskalationswege abstimmen.
- **Betriebsmodell:** Pilotgruppe, Support- und Incident-Prozess, Nutzerleitlinien, Erfolgskriterien und regelmäßige Überprüfung festlegen.

**Arbeitsergebnis:** kommentiertes Architektur-Fragenblatt, priorisiertes Risikoregister und eine erste Liste geplanter Sicherheitskontrollen.

### Lab 2 – Tenant-Vorbereitung

Die Teilnehmenden erstellen eine Readiness-Checkliste für die Einführung in einem Microsoft-365-Tenant:

- Lizenz- und Funktionsumfang sowie betroffene Benutzergruppen klären;
- Identitäten, Gruppen, Rollen und Zugriffsschutz überprüfen;
- SharePoint-/OneDrive-Strukturen, Berechtigungen, Freigaben und Datenverantwortliche priorisieren;
- relevante Purview-Richtlinien und deren Abdeckung prüfen;
- unterstützte Microsoft-365-Apps, erforderliche Client- und Netzwerkkonfiguration sowie Tenant-Einstellungen anhand der aktuellen Microsoft-Vorgaben validieren;
- Pilotumfang, Testfälle, Kommunikation, Support und Freigabekriterien planen;
- Ergebnisse dokumentieren und offene Punkte mit Verantwortlichen und Fristen versehen.

**Arbeitsergebnis:** tenantbezogene Readiness- und Freigabecheckliste mit priorisierten Vorbereitungsmaßnahmen. Änderungen am Produktivtenant sind nicht Teil der Übung.

### Lab 3 – KI-Systeme und Governance

Im letzten Lab betrachten die Teilnehmenden Microsoft 365 Copilot im Zusammenhang mit weiteren KI-Systemen und -Funktionen, die in der Organisation genutzt werden oder geplant sind. Dazu können – sofern im jeweiligen Unternehmen vorhanden – Copilot Chat, Agents, Connectors, Azure-KI-Dienste und freigegebene Drittanbieter gehören. Ausgewählte AB-650-Themen wie Agent-Identitäten mit Microsoft Entra Agent ID, ein Agent Registry sowie Überwachung und Governance mit Microsoft Agent 365 werden eingeordnet, sofern sie im Tenant verfügbar und relevant sind. Es wird nicht vorausgesetzt, dass diese Systeme oder Funktionen im konkreten Tenant eingesetzt werden.

Für jedes betrachtete System werden Anwendungsfall, Nutzerkreis, Datenquellen und -ausgaben, Identitäts- und Berechtigungsmodell, Verantwortlichkeit sowie relevante Schutz- und Nachweiskontrollen erfasst. Anschließend werden Freigabekriterien, menschliche Prüfung, Umgang mit fehlerhaften Ausgaben, Monitoring, Eskalation und regelmäßige Neubewertung festgelegt.

**Arbeitsergebnis:** ein KI-Systeminventar für die betrachteten Beispiele sowie ein Governance-Steckbrief mit Verantwortlichkeiten, Risiken, Kontrollen und offenen Entscheidungen.

## Ablauf – Tag 1: Lab 1 – Architektur und Sicherheitsplanung

| Zeit | Einheit | Inhalte und Methode |
|---|---|---|
| 09:00–09:30 | Begrüßung und Einordnung | Erwartungen, Kenntnisstand, Lernziele und Arbeitsweise |
| 09:30–10:45 | **Lab 1: Gesamtarchitektur** | Einstieg mit dem Architekturbild; Einordnung von Entra ID, Microsoft-365-Diensten, Microsoft Graph, Copilot und Schutzebenen; Unterschiede zwischen Zielbild und tenant-spezifischer Ist-Architektur |
| 10:45–11:00 | Pause |  |
| 11:00–12:30 | **Lab 1: Datenzugriffe und Berechtigungen** | Typischer Ablauf von Prompt, zulässigem Arbeitskontext und Antwort; Berechtigungsgrenzen, Graph und Risiken durch breit freigegebene Inhalte |
| 12:30–13:15 | Mittagspause |  |
| 13:15–14:30 | **Lab 1: Sicherheitsrisiken analysieren** | Fallübung zu Freigaben, Gruppen, Sites, sensiblen Inhalten und externem Zugriff; Risiken priorisieren |
| 14:30–14:45 | Pause |  |
| 14:45–16:00 | **Lab 1: Sicherheitsvorkehrungen planen** | Least Privilege, Identitätsschutz, Informationsschutz, Audit/Nachweise und Betriebsprozesse passenden Risiken zuordnen |
| 16:00–16:30 | Tagesabschluss | Architekturfragen und priorisierte Sicherheitsmaßnahmen sichern |

### Architektur-Einstieg – Grafik und Moderationsleitfaden

**Das Architekturbild bildet den Einstieg in den fachlichen Teil und dient als roter Faden für beide Kurstage.** Die Neuzeichnung ordnet die Microsoft-365-Copilot-Kernkomponenten und zeigt beispielhafte Datenflüsse. Tenantabhängige Erweiterungen sind ausdrücklich als zu bestätigende Beispiele markiert.

[Animierte Architektur im Browser öffnen](<Architektur_M365_Copilot_Isometrisch.html>) · [SVG-Datei öffnen](<Architektur_M365_Copilot_Isometrisch.svg>)

![Gesamtarchitektur für Microsoft 365 Copilot](<Architektur_M365_Copilot_Isometrisch.svg>)

**Ursprüngliche Zeichnung der Microsoft-Umgebung:**

![Originalzeichnung der Microsoft-Umgebung](<Architekturbild_Microsoft-Umgebung.png>)

**Leitfragen zur Grafik:**

1. Welche Identitäten, Gruppen und Zugriffspfade sind dargestellt?
2. Wo liegen die Inhalte, die Copilot im jeweiligen Benutzerkontext verwenden kann?
3. Welche Verbindungen zu Microsoft Graph und den Microsoft-365-Diensten sind relevant?
4. Wo sind Schutz-, Überwachungs- und Compliance-Kontrollen eingezeichnet?
5. Welche Datenflüsse, Verantwortlichkeiten oder Risiken sind im Bild nicht dargestellt?

## Ablauf – Tag 2: Lab 2 – Tenant-Vorbereitung und Lab 3 – KI-Systeme

| Zeit | Einheit | Inhalte und Methode |
|---|---|---|
| 09:00–09:30 | Rückblick und Einordnung | Erkenntnisse aus Lab 1; offene Architektur- und Sicherheitsfragen |
| 09:30–10:45 | **Lab 2: Tenant-Readiness** | Lizenzen, Identitäten, Rollen, Tenant-Einstellungen und betroffene Benutzergruppen prüfen |
| 10:45–11:00 | Pause |  |
| 11:00–12:30 | **Lab 2: Daten- und Kontrollvorbereitung** | SharePoint-/OneDrive-Berechtigungen, Datenverantwortung und relevante Purview-Richtlinien bewerten; Pilot- und Freigabekriterien festlegen |
| 12:30–13:15 | Mittagspause |  |
| 13:15–14:30 | **Lab 3: KI-Systeme erfassen** | Copilot-Erfahrungen, Agents, Connectors und weitere eingesetzte oder geplante KI-Systeme inventarisieren; Datenflüsse und Zuständigkeiten erfassen |
| 14:30–14:45 | Pause |  |
| 14:45–15:45 | **Lab 3: KI-Governance** | Risikoklassen, Daten- und Zugriffsschutz, menschliche Prüfung, Monitoring, Eskalation und Freigabekriterien definieren |
| 15:45–16:30 | Maßnahmenplan und Abschluss | Ergebnisse aus allen Labs zusammenführen; Verantwortliche und nächste Schritte für 30/60/90 Tage festlegen |

## Praxisfälle und Arbeitsergebnisse

Die Übungen verwenden organisationsnahe, aber fiktive Beispiele. Produktive Daten oder personenbezogene Informationen werden nicht benötigt.

- **Lab 1:** Architektur- und Datenflussfragen am Originalbild und am Zielbild markieren; Risiken und Schutzmaßnahmen priorisieren.
- **Lab 2:** Tenant-Readiness anhand einer Checkliste bewerten und offene Vorbereitungen mit Zuständigkeiten versehen.
- **Lab 3:** KI-Systeme und Datenflüsse erfassen; Governance- und Freigabekriterien für ein Beispielszenario ableiten.

**Ergebnis für die Teilnehmenden:** Architektur- und Sicherheitsfragenblatt, Tenant-Readiness-Checkliste, KI-Governance-Steckbrief und ein priorisierter 30/60/90-Tage-Maßnahmenplan.

## Offizielle Microsoft-Lern- und Referenzlinks

Die folgenden Ressourcen stammen von Microsoft. Dokumentation und Funktionsumfang können sich ändern; Lizenz- und Verfügbarkeitsfragen sind jeweils für den eigenen Tenant zu prüfen.

### Architektur und Grundlagen

- [Microsoft Copilot – Überblick und Funktionsweise (Microsoft Learn)](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)
- [Datenschutz, Sicherheit und Datenverarbeitung für Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)
- [Microsoft Graph – Überblick (Microsoft Learn)](https://learn.microsoft.com/en-us/graph/overview-major-services)

### Berechtigungen, Schutz und Compliance

- [Microsoft Purview: Datenschutz- und Compliance-Schutz für Microsoft 365 Copilot und andere generative KI-Apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)
- [Microsoft Purview – Dokumentation](https://learn.microsoft.com/en-us/purview/)
- [Microsoft Entra – Dokumentation zu Identität und Zugriff](https://learn.microsoft.com/en-us/entra/)
- [SharePoint – Dokumentation zu Berechtigungen und Freigaben](https://learn.microsoft.com/en-us/sharepoint/modern-experience-sharing-permissions)

### Einführung, Adoption und Lizenzplanung

- [Microsoft Training AB-650T00-A: Administer Microsoft 365 and AI services](https://learn.microsoft.com/en-us/training/courses/ab-650t00)
- [Microsoft Copilot: Einführungs- und Onboarding-Leitfaden für IT-Administratoren](https://learn.microsoft.com/en-us/copilot/adopt/enablement-resources)
- [Microsoft Adoption: Copilot-Ressourcen für die Einführung](https://adoption.microsoft.com/en-us/copilot/)
- [Microsoft Copilot – Lizenzoptionen](https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options)
- [Microsoft Learn: Lerninhalte zu Microsoft 365 Copilot](https://learn.microsoft.com/en-us/training/browse/?terms=Microsoft%20365%20Copilot)

## Vorbereitung für die Organisation

Für einen möglichst konkreten Architektur-Einstieg bitte vor dem Termin – sofern verfügbar und freigegeben – bereitstellen:

- das Architekturbild der Microsoft-Umgebung, möglichst ohne Geheimnisse oder unnötige personenbezogene Daten;
- eine Ansprechperson, die Identitäten, Datenquellen und wesentliche Datenflüsse erläutern kann;
- die priorisierten Ziele oder offenen Fragen zur Copilot-Einführung;
- optional: anonymisierte Beispiele für Berechtigungs- oder Freigabemuster.

Keine Zugangsdaten, geheimen Schlüssel oder vertraulichen Produktivdaten in die Schulungsunterlagen aufnehmen.
