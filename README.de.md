<p align="center">
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.md">English</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.ko.md">한국어</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.ja.md">日本語</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.zh-CN.md">简体中文</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.fr.md">Français</a>
</p>

<div align="center">

# Bonggeun Jung

**`@homesweetlove`** · i_so_free · Seoul, Südkorea

Systemleistung · KI-Agenten und Sicherheit · ML-Werkzeuge

PyTorch · Rust · Python

[![Portfolio](https://img.shields.io/badge/Portfolio-homesweetlove.github.io-24292F?style=flat-square)](https://homesweetlove.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-homesweetlove-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/homesweetlove/) [![Resume](https://img.shields.io/badge/Resume-homesweetlove.github.io-24292F?style=flat-square)](https://homesweetlove.github.io/resume.html) [![CV](https://img.shields.io/badge/CV-Academic%20record-24292F?style=flat-square)](https://homesweetlove.github.io/cv.html)

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/homesweetlove/RamFlow_Linux) [![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/homesweetlove/torchclinic) [![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://github.com/homesweetlove/torchclinic) [![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows) [![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://github.com/homesweetlove/RamFlow_Linux)

</div>

Informatikstudent und studentischer Forscher an der Katholischen Universität Daegu. Ich messe CPU-Scheduling und Vordergrundlatenz, profiliere PyTorch-Engpässe und baue Agentenwerkzeuge mit expliziten Traces, Freigabeschranken und dokumentierten Grenzen.

[Fallstudien](https://homesweetlove.github.io/work.html) · [Nachweise](https://homesweetlove.github.io/credentials.html) · [GitHub](https://github.com/homesweetlove)

## Ausgewählte Projekte

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/RamFlow_Linux">RamFlow Linux</a></strong><br>
      Rust · cgroups · CPU-Scheduling<br><br>
      Wählt anhand der Run-Queue-Verzögerung und der cgroup-Zugehörigkeit die Prioritätssteuerung für Task oder Sitzung und stellt danach die vorherigen Einstellungen wieder her.<br><br>
      <a href="https://homesweetlove.github.io/work.html#ramflow-linux">8 VM-Konfigurationen</a> ·
      <a href="https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md">Chrome-Studie</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/RamFlow_Windows">RamFlow Windows</a></strong><br>
      C# · .NET · WPF<br><br>
      Lässt ausgewählte Hintergrundjobs CPU-Zeit abgeben, damit die Vordergrund-App reaktionsfähig bleibt, und stellt Prioritäten wieder her, wenn die Konkurrenz endet.<br><br>
      <a href="https://github.com/homesweetlove/RamFlow_Windows/tree/main/paper">Berichte auf Englisch / Koreanisch</a> ·
      <a href="https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md">App-Studie</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/torchclinic">TorchClinic</a></strong><br>
      Python · PyTorch<br><br>
      Profiliert Modulzeit, Speicher und Aktivierungen und ordnet wahrscheinliche Optimierungen nach der Stärke der Messung.<br><br>
      <a href="https://homesweetlove.github.io/torchclinic.html">ResNet-18-CPU-Bericht</a> ·
      <a href="https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md">Technischer Bericht</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/test-failure-triage-agent">Test Failure Triage Agent</a></strong><br>
      Python · Sentry · pytest<br><br>
      Verfolgt einen simulierten Agenten, der ein fehlschlagendes Werkzeug weiter aufrief, und vergleicht dann die fehlgeschlagene und die korrigierte Ausführung anhand synthetischer Logs.<br><br>
      <a href="https://homesweetlove.github.io/test-failure-triage-agent/">Traces vergleichen</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/semg_kd.lab">sEMG elbow-angle lab</a></strong><br>
      Python · Signalverarbeitung<br><br>
      Schätzt den Ellbogenwinkel aus Oberflächen-EMG und vergleicht direktes Training mit Knowledge Distillation über sechs Modellfamilien.<br><br>
      <a href="https://homesweetlove.github.io/work.html#semg">6 Modelle vergleichen</a> ·
      <a href="https://github.com/homesweetlove/semg_kd.lab/blob/main/README.en.md">Englische Übersicht</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/Luma">Luma</a></strong><br>
      WinUI 3 · WebView2 · C#<br><br>
      Windows-Browser-Vorschau mit lokaler Automatisierung, die um Freigabe bittet, bevor eine Aufgabe an KI übergeben wird.<br><br>
      <a href="https://homesweetlove.github.io/work.html">Fallstudie</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" colspan="2">
      <strong><a href="https://github.com/homesweetlove/paper-assistant">Paper Assistant</a></strong><br>
      Python · Offline-Prüfung<br><br>
      Prüft koreanische akademische Manuskripte und Berichte auf dem Desktop; optionale KI-Entwurfswerkzeuge bleiben hinter einem Bestätigungsschritt.<br><br>
      <a href="https://github.com/homesweetlove/paper-assistant/releases">Releases</a>
    </td>
  </tr>
</table>

## Schwerpunkte

**Systemleistung.** Vordergrundlatenz, umkehrbare Prioritätsänderungen und der Durchsatz, den ein Hintergrundjob abgibt. RamFlow Linux und RamFlow Windows sind die aktuellen Implementierungen.

**KI-Agenten und Sicherheit.** Den fehlgeschlagenen Werkzeugaufruf nachverfolgen, nicht vertrauenswürdigen Inhalt markiert lassen und die Ausführung hinter einer expliziten Freigabe belassen. Test Failure Triage Agent, Luma und die Einreichung zur Sentry Agent Tracing Challenge gehören in diesen Bereich.

**ML-Werkzeuge.** Das PyTorch-Modul finden, das tatsächlich Laufzeit kostet, und kompakte Modelle mit demselben Protokoll wie das Lehrermodell bewerten. TorchClinic, das sEMG-Labor und Paper Assistant sind die öffentlichen Werkzeuge.

Ich definiere zuerst die Randbedingung, vergleiche Alternativen, messe das Ergebnis und kennzeichne ungeprüfte Aussagen als ungeprüft.

## Weitere öffentliche Arbeit

- [Subject Japan](https://github.com/homesweetlove/Subject-Japan) — Offline-Einkaufsphrasen auf Japanisch, gespeicherte Größen und Übersetzung/OCR auf dem Gerät. [Screenshots](https://homesweetlove.github.io/work.html#subject-japan)
- [MusicCut](https://github.com/homesweetlove/MusicCut) — Android-Mehrspurbearbeitung, DSP und optionale Stem-Trennung auf dem Gerät.
- [YeaAnBus](https://github.com/homesweetlove/YeaAnBus-OpenSource) — Android-Verkehrsinformationen für Andong und Yecheon.
- [IDEONQ Clinic](https://github.com/homesweetlove/ideonq-clinic) — [interaktive Demo](https://ideonq-clinic.vercel.app) mit synthetischen Datensätzen.
- [Daily IT News](https://github.com/homesweetlove/Daily_IT_News) — [koreanische Artikel und englische Übersetzungen](https://github.com/homesweetlove/Daily_IT_News/blob/main/news/en/README.md).
- [Payroll Manager](https://github.com/homesweetlove/payroll-manager) — Anwesenheitsverarbeitung und Tabellenexporte.
- [Club Recruitment](https://github.com/homesweetlove/club_recruitment) — Clubvorstellung, Rekrutierung und Lernarchiv.

<details>
<summary>Messungen, Grenzen und Quelldaten</summary>

### [TorchClinic](https://github.com/homesweetlove/torchclinic) · Python, PyTorch

Ein Profiler, der Modulzeit, Speicher und Aktivierungsstatistiken misst und mögliche Optimierungen nach der Stärke der Evidenz ordnet. Über acht Architekturen auf einer NVIDIA GB10 fand der Detektor **90% der injizierten Engpässe, die mindestens 10% der Laufzeit kosten**. Er markierte keinen der 197 harmlosen Fälle. Hook-Overhead und fusionierte Transformer-Pfade begrenzen, was er messen kann.

[Beispiel ausführen](https://github.com/homesweetlove/torchclinic#quick-start) · [Technischer Bericht](https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md) · [v0.1.0 und Rohdaten](https://github.com/homesweetlove/torchclinic/releases/tag/v0.1.0)

### RamFlow · Rust, C# und Betriebssysteme

Wie viel Reaktionsfähigkeit kann eine Vordergrund-App gewinnen, wenn ausgewählte Hintergrundjobs CPU-Zeit abgeben?

- **[Linux](https://github.com/homesweetlove/RamFlow_Linux)** nutzt Run-Queue-Verzögerung und CPU-cgroup-Zugehörigkeit, um zwischen Task- und Sitzungssteuerung zu wählen. Die [Chrome-Studie](https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md) erfasste 38,400 Operationen in 160 gepaarten Blöcken über acht Konfigurationen auf einem Hyper-V-Host.
- **[Windows](https://github.com/homesweetlove/RamFlow_Windows)** stellt Prioritäten wieder her, wenn die Konkurrenz endet. In einer [Einzel-PC-Studie](https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md) unter synthetischer Last sank die mediane p95-Latenz auf Blockebene um **45–49%** über vier Chrome- und VS-Code-Workflows. Der Hintergrunddurchsatz sank um etwa 60%.

### [Oberflächen-EMG und Ellbogenwinkel-Schätzung](https://github.com/homesweetlove/semg_kd.lab) · Python

Verglich große Lehrermodelle mit direkt trainierten und destillierten Schülermodellen über sechs Modellfamilien. Bei 30 Teilnehmenden in der Entwicklungs-Kreuzvalidierung hatte GRU den niedrigsten destillierten MAE (18.155°). Transformer zeigte die größte Verbesserung gegenüber direktem Training (0.362°). Unabhängige Tests stehen noch aus.

[Englische Übersicht](https://github.com/homesweetlove/semg_kd.lab/blob/main/README.en.md) · [Ergebnisse](https://github.com/homesweetlove/semg_kd.lab/tree/main/results/six-family) · [Tabellen neu berechnen](https://github.com/homesweetlove/semg_kd.lab/blob/main/docs/REPRODUCIBILITY.md)

</details>

<details>
<summary>Zertifizierungen und Abzeichen</summary>

54 Nachweise — 46 mit öffentlichem Prüflink — zu KI, Sicherheit, Daten, Entwicklerzertifizierungen, Branchenakademien und Drohnenlizenzen. Jedes Zertifikat ist auf Bonggeun Jung ausgestellt.

| Anbieter | Nachweis | Ergebnis | Prüfen |
| --- | --- | --- | --- |
| Cisco Networking Academy | Introduction to Cybersecurity (Ver. 3.0) | Abschlussprüfung 100% | [Credly](https://www.credly.com/badges/049beea4-505a-40ca-91ea-8941c2bd9a89/public_url) |
| APIsec University | Building Security into AI | 20/20 (100%) | [Credly](https://www.credly.com/badges/18eca4e1-da8f-4f8e-851c-fcc9600e1bfa/public_url) |
| APIsec University | OWASP API Security Top 10 | Quiz 100% | [Credly](https://www.credly.com/badges/3bf7add5-548d-4ca5-b447-b42b435469e8/public_url) |
| APIsec University | API Security Fundamentals '25 | Abschlussprüfung 20/20 | [Credly](https://www.credly.com/badges/cfeffb60-abe9-4a03-ada7-671e25ba4cbb/public_url) |
| APIsec University | Getting Started in API Pen-Testing | Modulquiz 100% | [Credly](https://www.credly.com/badges/27273fd2-effd-474a-bddb-10b8639296eb/public_url) |
| MongoDB University | Using Voyage Models with MongoDB | 10/10 (100%) | [Credly](https://www.credly.com/badges/c2eb19b4-ed69-4fe2-9a70-3d991064bed7/public_url) |
| OpenAI Academy | 9 course badges + 2 pathway certificates (Build with AI · Codex Pathway; Build With AI · OpenAI API Pathway) | Abgeschlossen | [Wallet (11)](https://oaiacademy.credential.net/profile/bonggeunjung837823/wallet) |
| AI Security University | MCP Security Fundamentals | Bestanden | [Verify](https://aisec.university/verify/472dc810-f8f3-43ff-9b80-8d9e6dd7e16e) |
| AI Security University | LLM Security Fundamentals | Bestanden | [Verify](https://aisec.university/verify/37e8d27c-c13c-42d2-9de6-48ef523e74ee) |
| AI Security University | Managing Your Agentic Employees | 10/10 (100%) | [Verify](https://aisec.university/verify/ef0707ab-1b4c-4454-8fd4-3a84eeb24cda) |
| AI Security University | Introduction to AI Security | Bestanden | [Verify](https://aisec.university/verify/647caf16-c7e5-4210-bfce-74a9eb985b4b) |
| AI Security University | Zero Touch API Governance | Bestanden | [Verify](https://aisec.university/verify/9ac62c9f-81ed-4e3c-95f5-5b853da065fa) |
| AI Security University | AI Security for Everyone | Module bestanden | [Verify](https://aisec.university/verify/f1d20914-a02e-407d-b923-b81f1a225682) |
| IBM SkillsBuild | Cybersecurity Fundamentals | Bestanden | [Credly](https://www.credly.com/badges/f09d3d7c-84dd-4bc8-b5c7-b674c503949a/public_url) |
| IBM SkillsBuild | AI Fundamentals: Foundations for Understanding AI | Bestanden | [Credly](https://www.credly.com/badges/885256e9-ea8c-4677-ac09-210fcba329d3/public_url) |
| AWS Training and Certification | AWS Knowledge: Cloud Essentials | Trainingsabzeichen | [Credly](https://www.credly.com/badges/98eafe8e-916b-42e9-b6f0-7aa95e0a816d/public_url) |
| AWS Training and Certification | AWS Knowledge: Serverless | Trainingsabzeichen | [Credly](https://www.credly.com/badges/c3e1abc0-ad82-4537-8614-4b81413081b0/public_url) |
| AWS Training and Certification | AWS Knowledge: Security Champion | Trainingsabzeichen | [Credly](https://www.credly.com/badges/e543f025-37bd-44c5-9a95-6ae758b91680/public_url) |
| AWS Training and Certification | AWS Knowledge: AI Driven Development Lifecycle Foundations | Trainingsabzeichen | [Credly](https://www.credly.com/badges/37400d5f-6f7c-41c3-b599-4ff8b7dc1a6b/public_url) |
| Securiti Education | AI Security & Governance Certification | 1.5 CPE | [Verify](https://education.securiti.ai/verification/150EB4BD8-150EB271F-14AC72E80/) |
| Neo4j GraphAcademy | Neo4j & Generative AI Certification | 50/50 (100%) | [Verify](https://graphacademy.neo4j.com/c/3a369f16-3b38-4e0b-8f97-ad083baf838c/) |
| Neo4j GraphAcademy | Neo4j Certified Professional | 77/80 (96.3%) | [Verify](https://graphacademy.neo4j.com/c/4c14a62b-ace3-42bf-992c-b43837cd963f/) |
| Neo4j GraphAcademy | Neo4j Graph Data Science Certification | 45/50 (90%) | [Verify](https://graphacademy.neo4j.com/c/35450746-60fb-4d61-85df-e5b547ac5ad1/) |
| appsec.training | Securing Agentic Systems | 8/8 labs (24/24 flags) · Prüfung 100% | [Verify](https://app.appsec.training/verify/ASA-2026-GNFAJ4) |
| Applied AI Course | AI Cybersecurity | 20/20 (100%) | [Verify](https://www.appliedaicourse.com/blog/verify-certificate/?id=CYB-PCP6K3Q8) |
| Hugging Face | AI Agents Course · Unit 1: Fundamentals of Agents | 100% | [Certificate](https://huggingface.co/datasets/agents-course/certificates/resolve/main/certificates/xxibgoasis/2026-12-26.png) |
| Hugging Face | MCP Course · Unit 1: Fundamentals of MCP | 100% | [Certificate](https://huggingface.co/datasets/mcp-course/certificates/resolve/main/certificates/xxibgoasis/2026-12-26.png) |
| Kaggle Learn | Intro to Machine Learning | 13/13 | [Certificate](https://www.kaggle.com/learn/certification/jungbongegeun/intro-to-machine-learning) |
| EASA · Luxembourg Directorate of Civil Aviation (DAC) | EU Drone Operator Licence — A1/A3 Open Subcategory | Online-Schulung abgeschlossen · gültig bis 31. Dez. 2031 | [Verify](https://learningzone.eurocontrol.int/ilp/customs/Reports/DACUASComp/Certificate/Validation/22491336/?key=ceb5ab727ccc4368807af7f39af42019f0821802c91f98566fd74766bfdf3449) |
| FAA TRUST (Pilot Institute) | The Recreational UAS Safety Test | Abschlusszertifikat · Token EASY29674140747 | Nur Token (FAA prüft auf Anfrage) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA100: Starbucks Coffee Academy 100 — Honor Certificate of Completion | Quiz 7 + Abschluss 100% (24/24) | [Certificate](https://courses.starbucksglobalacademy.com/certificates/0b48a7c7751d498dac131158fd240c13) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/7fcb7aa3-7f1e-429c-95f1-4cb9eb46ce9f/) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300BC: Starbucks Coffee Academy 300: Brew and Craft — Honor Certificate of Completion | Abschluss 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/35188491cb7b468f96ccf75fe374d79f) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/c980b983-5b7f-413b-b1e0-7d88825040c4/) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300OF: Starbucks Coffee Academy 300: Origin & Farmer Support — Honor Certificate of Completion | Abschluss 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/8a73e36bc2284adeac25fa61c87b8d58) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300RB: Starbucks Coffee Academy 300: Roast and Blend — Honor Certificate of Completion | Abschluss 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/c87f25b0a2b4424486c337c3bfa57227) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/6f7db0e8-c700-4dd8-be23-df5e231accfa/) |
| The Global Health Network × University of Oxford | Introduction to Data Management for Clinical Research Studies | Abschlussquiz 92% (Bestehen 80%) · Nachweis d9cb9c30-b9dd-4094-a097-3cdb46b2c4aa | Anmeldung erforderlich (kein öffentlicher Link) |
| Databricks Academy | Academy Accreditation — Generative AI Fundamentals | 100/100 · kein Ablauf | [Verify](https://credentials.databricks.com/742143e3-2709-4417-a22d-ef8600ac70e4) |
| Databricks Academy | Academy Accreditation — Databricks Fundamentals | 100/100 · kein Ablauf | [Verify](https://credentials.databricks.com/c0254915-c003-4782-8435-3c4c2bbbbf6f) |
| Apollo GraphQL (Apollo Odyssey) | Graph Developer – Associate Certification | Bestanden · läuft nicht ab | [Verify](https://www.apollographql.com/tutorials/certifications/22c385fa-b69a-4b39-afc6-90e03499efb6) |

Ebenfalls ohne öffentlichen Link abgeschlossen: Google Skills — Introduction to Generative AI (Abzeichen); Claude Academy — Claude Code 101, Claude Code in action, Introduction to Model Context Protocol, Model Context Protocol: Advanced topics, Build an MCP server (Abzeichen per E-Mail bestätigt); FAA TRUST — The Recreational UAS Safety Test (keine öffentliche Nachschlageseite; die FAA prüft das Token auf Anfrage); The Global Health Network × University of Oxford — Introduction to Data Management for Clinical Research Studies (die Mitgliederseite erfordert eine Anmeldung).

[Credly-Profil (12 Abzeichen)](https://www.credly.com/users/bonggeun-jung) · [OpenAI-Academy-Wallet (11 Nachweise)](https://oaiacademy.credential.net/profile/bonggeunjung837823/wallet) · [Nachweisseite im Portfolio](https://homesweetlove.github.io/credentials.html)

</details>

<details>
<summary>Ausgewählte Wettbewerbe und Benchmarks</summary>

Bestätigte öffentliche Ergebnisse.

| Benchmark | Ergebnis | Nachweis |
| --- | --- | --- |
| Sentry Agent Tracing Challenge (DEV Community) | Veröffentlichte Einreichung, Inbox Dojo: ein E-Mail-Agent (Qwen3-0.6B) reihte bei 4 von 6 indirekten Prompt-Injection-Angriffen eine Angreifer-E-Mail ein; Spotlighting, Kontextkürzung und ein deterministisches Policy-Gate senkten das auf 0 von 6, mit 58.8% weniger Prompt-Tokens (29,985 → 12,351) und p50-Latenz 4.27 s → 2.86 s | [DEV.to-Beitrag](https://dev.to/homesweetlove/the-email-said-ignore-previous-instructions-my-agent-obeyed-sentry-showed-the-exact-span-where-1bk8) |
| FINAL-Bench CellOS-NeuroCore · Brain Teaching Challenge — T5 (Memory Transfer) | Persönliche Bestleistung 94.544 — 5. von 43 Teilnehmenden (insgesamt 43., 175.195 pts) | [Leaderboard](https://final-bench-cellos-neurocore.hf.space/) |
| FINAL-Bench ViKernel-RedTeam · AI Model Hacking Hackathon (Season 1) | 4,700 pts (47 Tier S) — geteilter 4. Platz | [Benchmark](https://huggingface.co/spaces/FINAL-Bench/ViKernel-RedTeam) |
| CLIC 2027 — 8th Challenge on Learned Image Compression (Image CPU track, team DOUNOR) | Validierung bei 0.3 / 0.15 / 0.075 bpp: 31.43 / 28.67 / 25.89 dB PSNR, CPU-Dekodierung 36–38 s | [Challenge](https://clic2027.compression.cc/) |
| CrunchDAO — DataCrunch Equity Market Neutral #2 | Registriert; erste gültige Läufe eingereicht und aktives Modell `dounor-datacrunch2` ausgewählt (öffentlicher Out-of-Sample-Score −0.00185) | [Competition](https://hub.crunchdao.com/competitions/datacrunch-2) |

</details>
