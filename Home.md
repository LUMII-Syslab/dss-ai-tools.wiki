# API and MCP server for ViziQuer Data Shape Server (DSS)

This application, consisting of an API, an MCP server and an LLM skill, lets you use large language models to explore the data schemas of SPARQL endpoints. See the repository's [ReadMe file](https://github.com/LUMII-Syslab/dss-ai-tools/) for additional details.

It is part of the project ["What is in Your Knowledge Graph?"](https://viziquer.lumii.lv/projects/lzp_2024/).

---

SEMANTiCS 2026 demo video: [Agentic exploration of knowledge graph data schemas](https://www.youtube.com/watch?v=y8K_WSaH-jY)

Project: [What is in Your Knowledge Graph?](https://viziquer.lumii.lv/projects/lzp_2024/)

---

The Data Shape Server that this application is based on contains information about data schemas of more than 200 SPARQL endpoints. Users can also run [their own DSS instance](https://github.com/LUMII-Syslab/data-shape-server) (e.g. with information on company's internal SPARQL endpoints) and interact with it using this application.

The image below shows an example conversation in the Anthropic Claude desktop application asking for information on classes that are used together with the `bioc:has_family_relation` property in the AcademySampo SPARQL endpoint.

<img width="703" height="760" alt="image" src="https://github.com/user-attachments/assets/a2d59bfb-8a6d-47d0-8d6a-cd5205d89dd5" />

---

Additional information about this application can be found in the SEMANTiCS 2026 demo paper:

U.Bojārs, L.Lāce, M.Grasmanis and K.Čerāns. [Agentic exploration of knowledge graph data schemas](https://viziquer.lumii.lv/papers/2026_SemanticsDemo_AgenticDSS.pdf) (preprint).
