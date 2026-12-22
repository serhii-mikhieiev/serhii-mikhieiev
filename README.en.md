<img src="./assets/banner/engineering.png" width="100%" alt="Software development, system integration and testing">

[Deutsch](./README.md) · **English**

# Software Developer | AI & Automation

I build web applications, connect systems through REST APIs and automate business processes. I also write tests for cases where data conflicts or a service fails.

<img src="./assets/stack/typescripticon.png" width="30" height="30" alt="TypeScript" title="TypeScript"> <img src="./assets/stack/pythonicon.png" width="30" height="30" alt="Python" title="Python"> <img src="./assets/stack/nodedotjsicon.png" width="30" height="30" alt="Node.js" title="Node.js"> <img src="./assets/stack/n8nicon.png" width="30" height="30" alt="n8n" title="n8n"> <img src="./assets/stack/postgresqlicon.png" width="30" height="30" alt="PostgreSQL" title="PostgreSQL"> <img src="./assets/stack/dockericon.png" width="30" height="30" alt="Docker" title="Docker"> <img src="./assets/stack/reacticon.png" width="30" height="30" alt="React" title="React"> <img src="./assets/stack/fastapiicon.png" width="30" height="30" alt="FastAPI" title="FastAPI">

[Portfolio Hub](https://serhii-mikhieiev.github.io/?lang=en) · [CV](https://serhii-mikhieiev.github.io/lebenslauf.html?lang=en) · [CV PDF (DE)](https://serhii-mikhieiev.github.io/docs/lebenslauf-design-de.pdf) · [ATS CV (PDF · DE)](https://serhii-mikhieiev.github.io/docs/lebenslauf-ats-de.pdf) · [Portfolio PDF (DE)](https://serhii-mikhieiev.github.io/docs/portfolio-de.pdf) · [Contact](https://serhii-mikhieiev.github.io/?lang=en&section=contact) · [LinkedIn](https://www.linkedin.com/in/serhii-mikhieiev/)

## Selected projects

- [**Terminfinder**](https://serhii-mikhieiev.github.io/?lang=en&project=terminfinder) — Computes shared free slots for every selected employee, offers alternatives and rechecks before saving. One TypeScript core for web app and n8n; ERP adapter prepared.
- [**Belegabgleich**](https://serhii-mikhieiev.github.io/?lang=en&project=belegabgleich) — Matches purchase order and confirmation lines, checks quantities and price tolerance, and shows PDF evidence. Human correction review, upload/API, locally tested IMAP intake and report delivery; n8n prepared.
- [**MSEreserve**](https://serhii-mikhieiev.github.io/?lang=en&project=msereserve) — Local demo: dialogue or form, server-side capacity and conflict checks, alternatives and explicit confirmation. Operator management, table plan and waiting list; AI/n8n interfaces prepared.
- [**AI Product Discovery & Orchestration**](https://serhii-mikhieiev.github.io/?lang=en&project=ai-product-discovery) — Research workflow: multiple AI models propose, challenge and evaluate product ideas using web sources. Blind review, reasoned rejection, checkpoints, targeted retries and budget controls.
- [**IRIVA**](https://serhii-mikhieiev.github.io/?lang=en&project=iriva) — In development: imports text PDFs, CSV and XLSX, reconciles using versioned rules and explains differences from stored values. Correction versions, review and approval remain traceable.
- [**Live Sufler**](https://serhii-mikhieiev.github.io/?lang=en&project=live-sufler) — Streaming speech recognition and German–Russian translation via separate audio, recognition and translation stages. Revision guards prevent late results from replacing newer text pairs; replay and diagnostics support QA.

Public technical extracts with tests: [availability-core](https://github.com/serhii-mikhieiev/availability-core) and [document-reconciliation](https://github.com/serhii-mikhieiev/document-reconciliation).

## AI-assisted Software Engineering

I use AI to compare approaches and draft test cases. I define the requirements, design the architecture and decide what needs to pass before release.

One example comes from **Belegabgleich**. A price can fall within tolerance and still differ from the order price. That’s why I test the review status and the size of the difference separately.
