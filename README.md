<img src="./assets/banner/engineering.png" width="100%" alt="Softwareentwicklung, Systemintegration und Qualitätssicherung">

**Deutsch** · [English](./README.en.md)

# Software Developer | AI & Automation

Ich entwickle Webanwendungen, verbinde Systeme über REST-APIs und automatisiere Geschäftsprozesse. Mit gezielten Tests prüfe ich auch, was bei widersprüchlichen Daten oder Ausfällen passiert.

<img src="./assets/stack/typescripticon.png" width="30" height="30" alt="TypeScript" title="TypeScript"> <img src="./assets/stack/pythonicon.png" width="30" height="30" alt="Python" title="Python"> <img src="./assets/stack/nodedotjsicon.png" width="30" height="30" alt="Node.js" title="Node.js"> <img src="./assets/stack/n8nicon.png" width="30" height="30" alt="n8n" title="n8n"> <img src="./assets/stack/postgresqlicon.png" width="30" height="30" alt="PostgreSQL" title="PostgreSQL"> <img src="./assets/stack/dockericon.png" width="30" height="30" alt="Docker" title="Docker"> <img src="./assets/stack/reacticon.png" width="30" height="30" alt="React" title="React"> <img src="./assets/stack/fastapiicon.png" width="30" height="30" alt="FastAPI" title="FastAPI">

[Portfolio Hub](https://serhii-mikhieiev.github.io/?lang=de) · [Lebenslauf](https://serhii-mikhieiev.github.io/lebenslauf.html?lang=de) · [Lebenslauf PDF (DE)](https://serhii-mikhieiev.github.io/docs/lebenslauf-design-de.pdf) · [ATS-Lebenslauf (PDF · DE)](https://serhii-mikhieiev.github.io/docs/lebenslauf-ats-de.pdf) · [Portfolio PDF (DE)](https://serhii-mikhieiev.github.io/docs/portfolio-de.pdf) · [Kontakt](https://serhii-mikhieiev.github.io/?lang=de&section=contact) · [LinkedIn](https://www.linkedin.com/in/serhii-mikhieiev/)

## Ausgewählte Projekte

- [**Terminfinder**](https://serhii-mikhieiev.github.io/?lang=de&project=terminfinder) — Berechnet gemeinsame freie Zeitfenster aller ausgewählten Mitarbeitenden, bietet Alternativen und prüft vor der Speicherung erneut. Gemeinsamer TypeScript-Kern für Web-App und n8n; ERP-Adapter vorbereitet.
- [**Belegabgleich**](https://serhii-mikhieiev.github.io/?lang=de&project=belegabgleich) — Ordnet Bestell- und Bestätigungspositionen zu, prüft Mengen und Preistoleranz und zeigt PDF-Fundstellen. Fachliche Korrekturprüfung, Upload/API, lokal getesteter IMAP-Eingang und Berichtsversand; n8n vorbereitet.
- [**MSEreserve**](https://serhii-mikhieiev.github.io/?lang=de&project=msereserve) — Lokale Demo: Dialog oder Formular, serverseitige Kapazitäts- und Konfliktprüfung, Alternativen und ausdrückliche Bestätigung. Betreiberverwaltung, Tischplan und Warteliste; KI-/n8n-Schnittstellen vorbereitet.
- [**AI Product Discovery & Orchestration**](https://serhii-mikhieiev.github.io/?lang=de&project=ai-product-discovery) — Forschungsworkflow: mehrere KI-Modelle entwickeln, kritisieren und bewerten Produktideen mit Webquellen. Blind Review, begründete Ablehnung, Checkpoints, gezielte Wiederholung bei Fehlern und Budgetkontrolle.
- [**IRIVA**](https://serhii-mikhieiev.github.io/?lang=de&project=iriva) — Entwicklung: PDF-Text, CSV und XLSX importieren, mit versionierten Regeln abgleichen und Differenzen aus gespeicherten Werten erklären. Korrekturversionen, fachliche Prüfung und Freigabe bleiben nachvollziehbar.
- [**Live Sufler**](https://serhii-mikhieiev.github.io/?lang=de&project=live-sufler) — Spracherkennung und Deutsch-Russisch-Übersetzung mit getrennten Audio-, Erkennungs- und Übersetzungsstufen. Revisionsschutz hält verspätete Ergebnisse von neueren Textpaaren fern; Replay und Diagnose unterstützen die Qualitätssicherung.

Öffentliche technische Auszüge mit Tests: [availability-core](https://github.com/serhii-mikhieiev/availability-core) und [document-reconciliation](https://github.com/serhii-mikhieiev/document-reconciliation).

## AI-assisted Software Engineering

Ich nutze KI, um Lösungsansätze zu vergleichen und Testfälle zu entwerfen. Die Anforderungen, die Architektur und die Kriterien für die Freigabe lege ich selbst fest.

Ein Beispiel aus **Belegabgleich** zeigt, worauf ich dabei achte. Ein Preis kann innerhalb der Toleranz liegen und trotzdem vom Bestellpreis abweichen. Deshalb prüfe ich den Prüfstatus und die Höhe der Abweichung getrennt.
