<p align="center">
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.md">English</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.ko.md">한국어</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.ja.md">日本語</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.zh-CN.md">简体中文</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.es.md">Español</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

<div align="center">

# Bonggeun Jung

**`@homesweetlove`** · i_so_free · Séoul, Corée du Sud

Performance des systèmes · Agents d’IA et sécurité · Outils ML

PyTorch · Rust · Python

[![Portfolio](https://img.shields.io/badge/Portfolio-homesweetlove.github.io-24292F?style=flat-square)](https://homesweetlove.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-homesweetlove-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/homesweetlove/) [![Resume](https://img.shields.io/badge/Resume-homesweetlove.github.io-24292F?style=flat-square)](https://homesweetlove.github.io/resume.html) [![CV](https://img.shields.io/badge/CV-Academic%20record-24292F?style=flat-square)](https://homesweetlove.github.io/cv.html)

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/homesweetlove/RamFlow_Linux) [![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/homesweetlove/torchclinic) [![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://github.com/homesweetlove/torchclinic) [![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows) [![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://github.com/homesweetlove/RamFlow_Linux)

</div>

Étudiant de licence en informatique et chercheur étudiant à l’Université catholique de Daegu. Je mesure l’ordonnancement CPU et la latence au premier plan, je profile les goulots d’étranglement PyTorch, et je construis des outils d’agents avec des traces explicites, des portes d’approbation et des limites documentées.

[Études de cas](https://homesweetlove.github.io/work.html) · [Titres](https://homesweetlove.github.io/credentials.html) · [GitHub](https://github.com/homesweetlove)

## Projets phares

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/RamFlow_Linux">RamFlow Linux</a></strong><br>
      Rust · cgroups · ordonnancement CPU<br><br>
      Choisit le contrôle de priorité de tâche ou de session à partir du délai de file d’exécution et de l’appartenance au cgroup, puis restaure les réglages précédents.<br><br>
      <a href="https://homesweetlove.github.io/work.html#ramflow-linux">8 configurations de VM</a> ·
      <a href="https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md">Étude Chrome</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/RamFlow_Windows">RamFlow Windows</a></strong><br>
      C# · .NET · WPF<br><br>
      Fait céder du temps CPU à des tâches d’arrière-plan sélectionnées pour que l’application au premier plan reste réactive, et restaure les priorités lorsque la contention prend fin.<br><br>
      <a href="https://github.com/homesweetlove/RamFlow_Windows/tree/main/paper">Rapports en anglais / coréen</a> ·
      <a href="https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md">Étude d’applications</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/torchclinic">TorchClinic</a></strong><br>
      Python · PyTorch<br><br>
      Profile le temps des modules, la mémoire et les activations, puis classe les optimisations probables selon la force de la mesure.<br><br>
      <a href="https://homesweetlove.github.io/torchclinic.html">Rapport ResNet-18 CPU</a> ·
      <a href="https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md">Rapport technique</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/test-failure-triage-agent">Test Failure Triage Agent</a></strong><br>
      Python · Sentry · pytest<br><br>
      Trace un agent simulé qui continuait d’appeler un outil en échec, puis compare les exécutions en échec et corrigée sur des journaux synthétiques.<br><br>
      <a href="https://homesweetlove.github.io/test-failure-triage-agent/">Comparer les traces</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/semg_kd.lab">sEMG elbow-angle lab</a></strong><br>
      Python · traitement du signal<br><br>
      Estime l’angle du coude à partir de l’EMG de surface et compare l’entraînement direct à la distillation de connaissances sur six familles de modèles.<br><br>
      <a href="https://homesweetlove.github.io/work.html#semg">Comparer 6 modèles</a> ·
      <a href="https://github.com/homesweetlove/semg_kd.lab/blob/main/README.en.md">Aperçu en anglais</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/Luma">Luma</a></strong><br>
      WinUI 3 · WebView2 · C#<br><br>
      Aperçu d’un navigateur Windows avec une automatisation locale qui demande une approbation avant de confier une tâche à l’IA.<br><br>
      <a href="https://homesweetlove.github.io/work.html">Étude de cas</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" colspan="2">
      <strong><a href="https://github.com/homesweetlove/paper-assistant">Paper Assistant</a></strong><br>
      Python · relecture hors ligne<br><br>
      Relit des manuscrits académiques et des rapports en coréen sur le bureau, avec des outils optionnels de rédaction par IA qui restent derrière une étape de confirmation.<br><br>
      <a href="https://github.com/homesweetlove/paper-assistant/releases">Versions</a>
    </td>
  </tr>
</table>

## Axes

**Performance des systèmes.** Latence au premier plan, changements de priorité réversibles, et le débit qu’une tâche d’arrière-plan cède. RamFlow Linux et RamFlow Windows sont les implémentations actuelles.

**Agents d’IA et sécurité.** Tracer l’appel d’outil en échec, garder le contenu non fiable marqué, et laisser l’exécution derrière une approbation explicite. Test Failure Triage Agent, Luma et la soumission au Sentry Agent Tracing Challenge se situent dans ce domaine.

**Outils ML.** Trouver le module PyTorch qui coûte réellement du temps d’exécution, et évaluer des modèles compacts avec le même protocole que l’enseignant. TorchClinic, le laboratoire sEMG et Paper Assistant sont les outils publics.

Je définis d’abord la contrainte, je compare les alternatives, je mesure le résultat, et je laisse les affirmations non vérifiées étiquetées comme non vérifiées.

## Autres travaux publics

- [Subject Japan](https://github.com/homesweetlove/Subject-Japan) — phrases d’achat en japonais hors ligne, tailles enregistrées, et traduction/OCR sur l’appareil. [Captures d’écran](https://homesweetlove.github.io/work.html#subject-japan)
- [MusicCut](https://github.com/homesweetlove/MusicCut) — montage multipiste Android, DSP, et séparation optionnelle de pistes sur l’appareil.
- [YeaAnBus](https://github.com/homesweetlove/YeaAnBus-OpenSource) — informations de transport Android pour Andong et Yecheon.
- [IDEONQ Clinic](https://github.com/homesweetlove/ideonq-clinic) — [démo interactive](https://ideonq-clinic.vercel.app) avec des dossiers synthétiques.
- [Daily IT News](https://github.com/homesweetlove/Daily_IT_News) — [articles en coréen et traductions en anglais](https://github.com/homesweetlove/Daily_IT_News/blob/main/news/en/README.md).
- [Payroll Manager](https://github.com/homesweetlove/payroll-manager) — traitement des présences et exports vers tableur.
- [Club Recruitment](https://github.com/homesweetlove/club_recruitment) — présentation du club, recrutement et archive d’étude.

<details>
<summary>Mesures, limites et données sources</summary>

### [TorchClinic](https://github.com/homesweetlove/torchclinic) · Python, PyTorch

Un profileur qui mesure le temps des modules, la mémoire et les statistiques d’activation, puis classe les optimisations possibles selon la force des preuves. Sur huit architectures et une NVIDIA GB10, le détecteur a trouvé **90% des goulots d’étranglement injectés coûtant au moins 10% du temps d’exécution**. Il n’a signalé aucun des 197 cas inoffensifs. Le surcoût des hooks et les chemins Transformer fusionnés limitent ce qu’il peut mesurer.

[Lancer l’exemple](https://github.com/homesweetlove/torchclinic#quick-start) · [Rapport technique](https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md) · [v0.1.0 et données brutes](https://github.com/homesweetlove/torchclinic/releases/tag/v0.1.0)

### RamFlow · Rust, C# et systèmes d’exploitation

Quelle réactivité une application au premier plan peut-elle gagner lorsque des tâches d’arrière-plan sélectionnées cèdent du temps CPU ?

- **[Linux](https://github.com/homesweetlove/RamFlow_Linux)** utilise le délai de file d’exécution et l’appartenance au cgroup CPU pour choisir entre les contrôles de tâche et de session. L’[étude Chrome](https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md) a enregistré 38,400 opérations dans 160 blocs appariés sur huit configurations et un hôte Hyper-V.
- **[Windows](https://github.com/homesweetlove/RamFlow_Windows)** restaure les priorités lorsque la contention prend fin. Dans une [étude sur un seul PC](https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md) sous charge synthétique, la médiane de la latence p95 au niveau des blocs a baissé de **45–49%** sur quatre flux de travail Chrome et VS Code. Le débit d’arrière-plan a baissé d’environ 60%.

### [EMG de surface et estimation de l’angle du coude](https://github.com/homesweetlove/semg_kd.lab) · Python

A comparé de grands enseignants avec des élèves entraînés directement et distillés sur six familles de modèles. Sur 30 participants en validation croisée de développement, GRU a eu le MAE distillé le plus bas (18.155°). Transformer a montré la plus grande amélioration par rapport à l’entraînement direct (0.362°). Les tests indépendants sont en attente.

[Aperçu en anglais](https://github.com/homesweetlove/semg_kd.lab/blob/main/README.en.md) · [Résultats](https://github.com/homesweetlove/semg_kd.lab/tree/main/results/six-family) · [Recalculer les tableaux](https://github.com/homesweetlove/semg_kd.lab/blob/main/docs/REPRODUCIBILITY.md)

</details>

<details>
<summary>Certifications et badges</summary>

54 titres — 46 avec un lien public de vérification — couvrant l’IA, la sécurité, les données, les certifications développeur, les académies du secteur et les licences de drones. Chaque certificat est délivré à Bonggeun Jung.

| Organisme | Titre | Résultat | Vérifier |
| --- | --- | --- | --- |
| Cisco Networking Academy | Introduction to Cybersecurity (Ver. 3.0) | Examen final 100% | [Credly](https://www.credly.com/badges/049beea4-505a-40ca-91ea-8941c2bd9a89/public_url) |
| APIsec University | Building Security into AI | 20/20 (100%) | [Credly](https://www.credly.com/badges/18eca4e1-da8f-4f8e-851c-fcc9600e1bfa/public_url) |
| APIsec University | OWASP API Security Top 10 | Quiz 100% | [Credly](https://www.credly.com/badges/3bf7add5-548d-4ca5-b447-b42b435469e8/public_url) |
| APIsec University | API Security Fundamentals '25 | Examen final 20/20 | [Credly](https://www.credly.com/badges/cfeffb60-abe9-4a03-ada7-671e25ba4cbb/public_url) |
| APIsec University | Getting Started in API Pen-Testing | Quiz de module 100% | [Credly](https://www.credly.com/badges/27273fd2-effd-474a-bddb-10b8639296eb/public_url) |
| MongoDB University | Using Voyage Models with MongoDB | 10/10 (100%) | [Credly](https://www.credly.com/badges/c2eb19b4-ed69-4fe2-9a70-3d991064bed7/public_url) |
| OpenAI Academy | 9 course badges + 2 pathway certificates (Build with AI · Codex Pathway; Build With AI · OpenAI API Pathway) | Terminé | [Wallet (11)](https://oaiacademy.credential.net/profile/bonggeunjung837823/wallet) |
| AI Security University | MCP Security Fundamentals | Réussi | [Verify](https://aisec.university/verify/472dc810-f8f3-43ff-9b80-8d9e6dd7e16e) |
| AI Security University | LLM Security Fundamentals | Réussi | [Verify](https://aisec.university/verify/37e8d27c-c13c-42d2-9de6-48ef523e74ee) |
| AI Security University | Managing Your Agentic Employees | 10/10 (100%) | [Verify](https://aisec.university/verify/ef0707ab-1b4c-4454-8fd4-3a84eeb24cda) |
| AI Security University | Introduction to AI Security | Réussi | [Verify](https://aisec.university/verify/647caf16-c7e5-4210-bfce-74a9eb985b4b) |
| AI Security University | Zero Touch API Governance | Réussi | [Verify](https://aisec.university/verify/9ac62c9f-81ed-4e3c-95f5-5b853da065fa) |
| AI Security University | AI Security for Everyone | Modules réussis | [Verify](https://aisec.university/verify/f1d20914-a02e-407d-b923-b81f1a225682) |
| IBM SkillsBuild | Cybersecurity Fundamentals | Réussi | [Credly](https://www.credly.com/badges/f09d3d7c-84dd-4bc8-b5c7-b674c503949a/public_url) |
| IBM SkillsBuild | AI Fundamentals: Foundations for Understanding AI | Réussi | [Credly](https://www.credly.com/badges/885256e9-ea8c-4677-ac09-210fcba329d3/public_url) |
| AWS Training and Certification | AWS Knowledge: Cloud Essentials | Badge de formation | [Credly](https://www.credly.com/badges/98eafe8e-916b-42e9-b6f0-7aa95e0a816d/public_url) |
| AWS Training and Certification | AWS Knowledge: Serverless | Badge de formation | [Credly](https://www.credly.com/badges/c3e1abc0-ad82-4537-8614-4b81413081b0/public_url) |
| AWS Training and Certification | AWS Knowledge: Security Champion | Badge de formation | [Credly](https://www.credly.com/badges/e543f025-37bd-44c5-9a95-6ae758b91680/public_url) |
| AWS Training and Certification | AWS Knowledge: AI Driven Development Lifecycle Foundations | Badge de formation | [Credly](https://www.credly.com/badges/37400d5f-6f7c-41c3-b599-4ff8b7dc1a6b/public_url) |
| Securiti Education | AI Security & Governance Certification | 1.5 CPE | [Verify](https://education.securiti.ai/verification/150EB4BD8-150EB271F-14AC72E80/) |
| Neo4j GraphAcademy | Neo4j & Generative AI Certification | 50/50 (100%) | [Verify](https://graphacademy.neo4j.com/c/3a369f16-3b38-4e0b-8f97-ad083baf838c/) |
| Neo4j GraphAcademy | Neo4j Certified Professional | 77/80 (96.3%) | [Verify](https://graphacademy.neo4j.com/c/4c14a62b-ace3-42bf-992c-b43837cd963f/) |
| Neo4j GraphAcademy | Neo4j Graph Data Science Certification | 45/50 (90%) | [Verify](https://graphacademy.neo4j.com/c/35450746-60fb-4d61-85df-e5b547ac5ad1/) |
| appsec.training | Securing Agentic Systems | 8/8 labs (24/24 flags) · examen 100% | [Verify](https://app.appsec.training/verify/ASA-2026-GNFAJ4) |
| Applied AI Course | AI Cybersecurity | 20/20 (100%) | [Verify](https://www.appliedaicourse.com/blog/verify-certificate/?id=CYB-PCP6K3Q8) |
| Hugging Face | AI Agents Course · Unit 1: Fundamentals of Agents | 100% | [Certificate](https://huggingface.co/datasets/agents-course/certificates/resolve/main/certificates/xxibgoasis/2026-12-26.png) |
| Hugging Face | MCP Course · Unit 1: Fundamentals of MCP | 100% | [Certificate](https://huggingface.co/datasets/mcp-course/certificates/resolve/main/certificates/xxibgoasis/2026-12-26.png) |
| Kaggle Learn | Intro to Machine Learning | 13/13 | [Certificate](https://www.kaggle.com/learn/certification/jungbongegeun/intro-to-machine-learning) |
| EASA · Luxembourg Directorate of Civil Aviation (DAC) | EU Drone Operator Licence — A1/A3 Open Subcategory | Formation en ligne terminée · valable jusqu’au 31 déc. 2031 | [Verify](https://learningzone.eurocontrol.int/ilp/customs/Reports/DACUASComp/Certificate/Validation/22491336/?key=ceb5ab727ccc4368807af7f39af42019f0821802c91f98566fd74766bfdf3449) |
| FAA TRUST (Pilot Institute) | The Recreational UAS Safety Test | Certificat d’achèvement · jeton EASY29674140747 | Jeton uniquement (la FAA vérifie sur demande) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA100: Starbucks Coffee Academy 100 — Honor Certificate of Completion | Quiz 7 + final 100% (24/24) | [Certificate](https://courses.starbucksglobalacademy.com/certificates/0b48a7c7751d498dac131158fd240c13) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/7fcb7aa3-7f1e-429c-95f1-4cb9eb46ce9f/) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300BC: Starbucks Coffee Academy 300: Brew and Craft — Honor Certificate of Completion | Final 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/35188491cb7b468f96ccf75fe374d79f) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/c980b983-5b7f-413b-b1e0-7d88825040c4/) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300OF: Starbucks Coffee Academy 300: Origin & Farmer Support — Honor Certificate of Completion | Final 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/8a73e36bc2284adeac25fa61c87b8d58) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300RB: Starbucks Coffee Academy 300: Roast and Blend — Honor Certificate of Completion | Final 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/c87f25b0a2b4424486c337c3bfa57227) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/6f7db0e8-c700-4dd8-be23-df5e231accfa/) |
| The Global Health Network × University of Oxford | Introduction to Data Management for Clinical Research Studies | Quiz final 92% (réussite 80%) · titre d9cb9c30-b9dd-4094-a097-3cdb46b2c4aa | Connexion requise (pas de lien public) |
| Databricks Academy | Academy Accreditation — Generative AI Fundamentals | 100/100 · sans expiration | [Verify](https://credentials.databricks.com/742143e3-2709-4417-a22d-ef8600ac70e4) |
| Databricks Academy | Academy Accreditation — Databricks Fundamentals | 100/100 · sans expiration | [Verify](https://credentials.databricks.com/c0254915-c003-4782-8435-3c4c2bbbbf6f) |
| Apollo GraphQL (Apollo Odyssey) | Graph Developer – Associate Certification | Réussi · n’expire pas | [Verify](https://www.apollographql.com/tutorials/certifications/22c385fa-b69a-4b39-afc6-90e03499efb6) |

Également terminé sans lien public : Google Skills — Introduction to Generative AI (badge) ; Claude Academy — Claude Code 101, Claude Code in action, Introduction to Model Context Protocol, Model Context Protocol: Advanced topics, Build an MCP server (badges confirmés par e-mail) ; FAA TRUST — The Recreational UAS Safety Test (pas de page publique de consultation ; la FAA vérifie le jeton sur demande) ; The Global Health Network × University of Oxford — Introduction to Data Management for Clinical Research Studies (la page membre exige une connexion).

[Profil Credly (12 badges)](https://www.credly.com/users/bonggeun-jung) · [Portefeuille OpenAI Academy (11 titres)](https://oaiacademy.credential.net/profile/bonggeunjung837823/wallet) · [Page des titres du portfolio](https://homesweetlove.github.io/credentials.html)

</details>

<details>
<summary>Compétitions et benchmarks sélectionnés</summary>

Résultats publics confirmés.

| Benchmark | Résultat | Preuve |
| --- | --- | --- |
| Sentry Agent Tracing Challenge (DEV Community) | Soumission publiée, Inbox Dojo : un agent e-mail (Qwen3-0.6B) a mis en file un e-mail d’attaquant sur 4 des 6 attaques d’injection de prompt indirecte ; le spotlighting, le rognage de contexte et une porte de politique déterministe ont ramené cela à 0 sur 6, avec 58.8% de tokens de prompt en moins (29,985 → 12,351) et une latence p50 4.27 s → 2.86 s | [Article DEV.to](https://dev.to/homesweetlove/the-email-said-ignore-previous-instructions-my-agent-obeyed-sentry-showed-the-exact-span-where-1bk8) |
| FINAL-Bench CellOS-NeuroCore · Brain Teaching Challenge — T5 (Memory Transfer) | Meilleur score personnel 94.544 — 5e sur 43 participants (43e au classement général, 175.195 pts) | [Leaderboard](https://final-bench-cellos-neurocore.hf.space/) |
| FINAL-Bench ViKernel-RedTeam · AI Model Hacking Hackathon (Season 1) | 4,700 pts (47 Tier S) — 4e ex æquo | [Benchmark](https://huggingface.co/spaces/FINAL-Bench/ViKernel-RedTeam) |
| CLIC 2027 — 8th Challenge on Learned Image Compression (Image CPU track, team DOUNOR) | Validation à 0.3 / 0.15 / 0.075 bpp : 31.43 / 28.67 / 25.89 dB PSNR, décodage CPU 36–38 s | [Challenge](https://clic2027.compression.cc/) |
| CrunchDAO — DataCrunch Equity Market Neutral #2 | Inscrit ; premières exécutions valides soumises et modèle actif `dounor-datacrunch2` sélectionné (score public hors échantillon −0.00185) | [Competition](https://hub.crunchdao.com/competitions/datacrunch-2) |

</details>
