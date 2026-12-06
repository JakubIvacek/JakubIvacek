# Jakub Ivácek

**Software engineer at CGI · MSc student (Intelligent Software Systems) at FIIT STU · Slovakia**

At CGI I migrate enterprise integrations from TIBCO BusinessWorks to Apache Camel, build full-stack apps with Vue and Spring Boot, and develop a RAG chatbot with Spring AI, Azure OpenAI and pgvector. Alongside work I'm doing a master's at the Faculty of Informatics and Information Technologies, Slovak University of Technology in Bratislava (FIIT STU), where my thesis focuses on DeFi protocol security and I was first author of a paper on blockchain-based news verification that I presented at IEEE BRAINS 2026. Outside work and school I build web apps with live demos and AI tooling for my own development workflow.

## Featured work

### Research

**Master's thesis (in progress):** *Security Analysis and Improvements of Selected DeFi Protocols*, supervised by doc. Ing. Ivan Homoliak, Ph.D., at FIIT STU.

**inMediaVeritas** ([project site repo](https://github.com/JakubIvacek/inMediaVeritas)): a decentralized news-verification DApp. Media is committed to IPFS and Ethereum-compatible smart contracts at capture, and local witnesses vote anonymously, proving eligibility with Groth16 zk-SNARKs (Circom, snarkjs).

First author, with a FIIT STU team led by doc. Ing. Ivan Homoliak, Ph.D. I worked on the architecture and smart contract design (Solidity, Foundry) and mobile ZK proofs that generate in under 300 ms. I presented the paper in person at **IEEE BRAINS 2026** in Florence; it is to appear in IEEE Xplore. The DApp source is private; the paper and documentation describe the system.

[Website](https://inmediaveritas.vercel.app) · [Paper (PDF)](https://github.com/InMediaVeritas/Documentation/blob/main/InMediaVeritas___BRAINS_2026_final.pdf) · [Slides](https://github.com/InMediaVeritas/Documentation/blob/main/inMediaVeritas_BRAINS2026-presentation.pdf) · [Documentation](https://github.com/InMediaVeritas/Documentation) · [Canton/DAML hackathon port](https://github.com/JakubIvacek/imv_hackathon_season2)

### Apps you can try

| Project | What it does | Stack | Live |
|---|---|---|---|
| [Stride](https://github.com/JakubIvacek/Stride) | Weekly planner PWA with drag-and-drop, stats heatmap, Google sign-in, offline mode, 7 languages | Vue 3, TypeScript, Supabase | [Open app](https://stride-by-keno.vercel.app) |
| [Dota Stats](https://github.com/JakubIvacek/Dota_app) | Dota 2 match and hero stats from the OpenDota API | Vue 3, TypeScript | [Open app](https://dota-stats-by-keno.vercel.app) |
| [Steam Inventory Value](https://github.com/JakubIvacek/SteamInventoryValue) | Prices CS2, Dota 2, TF2 and Rust inventories | Vue 3, TypeScript, Supabase, PostgreSQL | [Open app](https://steam-inventory-value.vercel.app) |

### AI tooling

**[claude-commands](https://github.com/JakubIvacek/claude-commands)**: my Claude Code slash commands (`/implement`, `/fix`, `/review`, `/release` and more). **[keno-skills](https://github.com/JakubIvacek/keno-skills)**: agent skills installable with `npx skills add`.

Anthropic certificates (2026): Building with the Claude API, Claude Code in Action, MCP, Agent Skills.

### Also on my GitHub

- **Integration:** Apache Camel experiments with YAML DSL, CXF/SOAP and XSLT ([testSplitCamel](https://github.com/JakubIvacek/testSplitCamel), [ApacheCamelSoapTempConvert](https://github.com/JakubIvacek/ApacheCamelSoapTempConvert))
- **Security:** a Python CLI that merges OWASP ZAP and Nikto reports ([vulnerability-report-analyzer](https://github.com/JakubIvacek/vulnerability-report-analyzer)) and an OWASP Juice Shop pentest report ([owasp-juice-shop-pentest](https://github.com/JakubIvacek/owasp-juice-shop-pentest))
- **Data and ML:** superconductor classification in R with a Shiny dashboard ([superconductivity-classification](https://github.com/JakubIvacek/superconductivity-classification))
- **More:** a Rust/Bevy multiplayer game ([Rust-bevy-renet-game](https://github.com/JakubIvacek/Rust-bevy-renet-game)), a Kotlin + Spring Boot mobile app ([Kotlin-MApp-FE](https://github.com/JakubIvacek/Kotlin-MApp-FE), [SpringBoot-Mapp-BE](https://github.com/JakubIvacek/SpringBoot-Mapp-BE)) and a Dockerized OpenDota match watcher ([opendota-match-fetcher](https://github.com/JakubIvacek/opendota-match-fetcher))

## Tech stack

**Frontend**
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logo=pinia&logoColor=black)

**Backend and integration**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Apache Camel](https://img.shields.io/badge/Apache_Camel-D22128?style=flat-square&logo=apache&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)

**Data and infrastructure**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**Blockchain and AI**
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![IPFS](https://img.shields.io/badge/IPFS-65C2CB?style=flat-square&logo=ipfs&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

**Also used:** TIBCO BusinessWorks, XSLT, Groovy, Python, Rust (Bevy), Kotlin (Jetpack Compose), R, Quasar, AdonisJS, Livewire, DAML, C/C++

## Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jakub--ivacek-0A66C2?style=flat-square)](https://www.linkedin.com/in/jakub-ivacek/)
[![Email](https://img.shields.io/badge/Email-ivacekj%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ivacekj@gmail.com)
[![University email](https://img.shields.io/badge/STU-xivacek%40stuba.sk-1F4E79?style=flat-square)](mailto:xivacek@stuba.sk)
[![CV](https://img.shields.io/badge/CV-Download_PDF-2B2E33?style=flat-square&logo=readme&logoColor=white)](CV_Jakub_Ivacek.pdf)

<p align="center"><samp>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡄⠀⠀⠀⠀⠀⢀⠊<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡄⡠⣶⣡⣴⡲⠤⠄⣤⣤⣴⣾⣿⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠓⣄⠀⠀⠀⡇⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⠜⣓⣽⣿⣿⣷⣶⣿⣿⣿⣿⣿⣿⣿⡟⠃⣠⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⢆⠀⠀⠡⡀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡴⣄⠐⢁⣡⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇⠀⠀⠀⡇⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡘⢁⢣⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⢟⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⠇⠀⠀⢰⠁⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠰⡷⣣⢸⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣋⣻⣿⣿⣿⡿⠟⠀⠀⠀⠀⠀⠀⠀⠀⠀⠔⠁⠀⣀⠂⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⠬⠂⣺⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠟⠉⠁⠀⣄⢻⣿⠟⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⡪⠴⠒⠉⠁⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠟⡎⣼⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡁⠀⠀⠀⠈⠉⠈⢊⡂⢤⠀⠀⠀⠀⡠⠔⠉⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⣀⡰⣱⣿⣿⣿⣿⣿⣿⣿⢻⢚⢿⣿⣿⠉⠀⠀⠀⠀⠀⠀⠀⢰⠏⠀⠀⠠⠊⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⢭⣽⣿⣿⣿⣿⣿⣿⣿⣿⣄⠣⠽⠝⢿⠃⠀⠀⠀⠀⠀⠀⢀⠠⡷⠾⠛⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠙⠛⣿⣿⣿⣿⣿⣿⣿⣿⣿⢒⢤⣦⠀⠀⠀⠀⠀⠀⠀⠀⣴⡋⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠘⠋⣿⣿⣿⣿⣿⣿⣿⡟⠒⠀⡈⠑⠢⣤⠄⣀⡀⠀⠀⢠⡧⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠾⢿⣿⣿⣟⡋⠁⠀⠀⠰⠀⠀⠀⠑⣦⠒⠛⠊⠉⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⣼⣁⠀⠀⠀⠈⠉⠐⠢⠇⡀⠀⣰⡞⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢰⣿⣿⣿⣷⣦⣄⠀⠀⠀⠀⠀⠈⠑⡏⠪⢑⠢⠤⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣠⣶⣿⣿⣿⣿⣿⣿⣿⣷⣄⣀⠀⠀⠀⢸⠀⠀⣠⠼⠋⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⠀⢀⣴⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣷⣍⠂⠀⠘⡆⠰⡅⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⠀⣴⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣷⣦⡀⡇⣰⣧⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⠀⣼⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡍⠻⣿⣿⣿⣿⣦⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⣼⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡀⠹⣿⣿⣿⣿⣷⠀⣤⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⠀⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣷⠀⣿⣿⣿⣿⣿⣧⡌⠻⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠀⣴⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣷⣿⣿⣿⣿⣿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⠸⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠃⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⠀⣸⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⢠⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⠀⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⢠⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀<br>
⣼⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡿⢿⢿⡿⡿⢿⢿⡿⡿⢿⠿⡿⣿⢿⠿⣿⣿⣿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
</samp></p>
