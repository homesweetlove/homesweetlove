<p align="center">
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.md">English</a> |
  <strong>한국어</strong> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.ja.md">日本語</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.zh-CN.md">简体中文</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.es.md">Español</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.de.md">Deutsch</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.fr.md">Français</a>
</p>

<div align="center">

# Bonggeun Jung

**`@homesweetlove`** · i_so_free · 대한민국 서울

시스템 성능 · AI 에이전트와 보안 · ML 도구

PyTorch · Rust · Python

[![Portfolio](https://img.shields.io/badge/Portfolio-homesweetlove.github.io-24292F?style=flat-square)](https://homesweetlove.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-homesweetlove-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/homesweetlove/) [![Resume](https://img.shields.io/badge/Resume-homesweetlove.github.io-24292F?style=flat-square)](https://homesweetlove.github.io/resume.html) [![CV](https://img.shields.io/badge/CV-Academic%20record-24292F?style=flat-square)](https://homesweetlove.github.io/cv.html)

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/homesweetlove/RamFlow_Linux) [![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/homesweetlove/torchclinic) [![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://github.com/homesweetlove/torchclinic) [![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows) [![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://github.com/homesweetlove/RamFlow_Linux)

</div>

대구가톨릭대학교 컴퓨터공학과 학부생이자 학부연구생입니다. CPU 스케줄링과 포그라운드 지연을 측정하고, PyTorch 병목을 프로파일링하며, 명시적인 추적, 승인 게이트, 문서화된 한계를 갖춘 에이전트 도구를 만듭니다.

[사례 연구](https://homesweetlove.github.io/work.html) · [자격](https://homesweetlove.github.io/credentials.html) · [GitHub](https://github.com/homesweetlove)

## 주요 프로젝트

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/RamFlow_Linux">RamFlow Linux</a></strong><br>
      Rust · cgroups · CPU 스케줄링<br><br>
      실행 큐 지연과 cgroup 소속을 바탕으로 작업 또는 세션 우선순위 제어를 선택한 뒤, 이전 설정을 복원합니다.<br><br>
      <a href="https://homesweetlove.github.io/work.html#ramflow-linux">VM 구성 8종</a> ·
      <a href="https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md">Chrome 연구</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/RamFlow_Windows">RamFlow Windows</a></strong><br>
      C# · .NET · WPF<br><br>
      선택한 백그라운드 작업이 CPU 시간을 양보해 포그라운드 앱이 응답성을 유지하도록 하고, 경합이 끝나면 우선순위를 복원합니다.<br><br>
      <a href="https://github.com/homesweetlove/RamFlow_Windows/tree/main/paper">영어 / 한국어 보고서</a> ·
      <a href="https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md">앱 연구</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/torchclinic">TorchClinic</a></strong><br>
      Python · PyTorch<br><br>
      모듈 시간, 메모리, 활성화를 프로파일링한 뒤, 측정 강도에 따라 가능한 최적화를 순위화합니다.<br><br>
      <a href="https://homesweetlove.github.io/torchclinic.html">ResNet-18 CPU 보고서</a> ·
      <a href="https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md">기술 보고서</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/test-failure-triage-agent">Test Failure Triage Agent</a></strong><br>
      Python · Sentry · pytest<br><br>
      실패한 도구를 계속 호출하던 모의 에이전트를 추적한 뒤, 합성 로그에서 실패 실행과 수정 실행을 비교합니다.<br><br>
      <a href="https://homesweetlove.github.io/test-failure-triage-agent/">추적 비교</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/semg_kd.lab">sEMG elbow-angle lab</a></strong><br>
      Python · 신호 처리<br><br>
      표면 EMG로 팔꿈치 각도를 추정하고, 여섯 모델 계열에서 직접 학습과 지식 증류를 비교합니다.<br><br>
      <a href="https://homesweetlove.github.io/work.html#semg">모델 6종 비교</a> ·
      <a href="https://github.com/homesweetlove/semg_kd.lab/blob/main/README.en.md">영어 개요</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/Luma">Luma</a></strong><br>
      WinUI 3 · WebView2 · C#<br><br>
      작업을 AI에 넘기기 전에 승인을 요청하는 로컬 자동화를 갖춘 Windows 브라우저 프리뷰입니다.<br><br>
      <a href="https://homesweetlove.github.io/work.html">사례 연구</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" colspan="2">
      <strong><a href="https://github.com/homesweetlove/paper-assistant">Paper Assistant</a></strong><br>
      Python · 오프라인 검토<br><br>
      데스크톱에서 한국어 학술 원고와 보고서를 검토하며, 선택적 AI 초안 도구는 확인 단계 뒤에 둡니다.<br><br>
      <a href="https://github.com/homesweetlove/paper-assistant/releases">릴리스</a>
    </td>
  </tr>
</table>

## 관심 분야

**시스템 성능.** 포그라운드 지연, 되돌릴 수 있는 우선순위 변경, 백그라운드 작업이 내주는 처리량. RamFlow Linux와 RamFlow Windows가 현재 구현입니다.

**AI 에이전트와 보안.** 실패한 도구 호출을 추적하고, 신뢰할 수 없는 콘텐츠를 표시된 상태로 유지하며, 실행은 명시적 승인 뒤에 둡니다. Test Failure Triage Agent, Luma, Sentry Agent Tracing Challenge 제출물이 이 영역에 있습니다.

**ML 도구.** 실제로 실행 시간을 쓰는 PyTorch 모듈을 찾고, 교사와 같은 프로토콜로 소형 모델을 평가합니다. TorchClinic, sEMG 실험실, Paper Assistant가 공개 도구입니다.

먼저 제약을 정의하고, 대안을 비교하고, 결과를 측정하며, 검증되지 않은 주장은 검증되지 않음으로 표시합니다.

## 기타 공개 작업

- [Subject Japan](https://github.com/homesweetlove/Subject-Japan) — 오프라인 일본어 쇼핑 문구, 저장된 사이즈, 온디바이스 번역/OCR. [스크린샷](https://homesweetlove.github.io/work.html#subject-japan)
- [MusicCut](https://github.com/homesweetlove/MusicCut) — Android 멀티트랙 편집, DSP, 선택적 온디바이스 스템 분리.
- [YeaAnBus](https://github.com/homesweetlove/YeaAnBus-OpenSource) — 안동·예천 Android 교통 정보.
- [IDEONQ Clinic](https://github.com/homesweetlove/ideonq-clinic) — 합성 기록으로 구성한 [인터랙티브 데모](https://ideonq-clinic.vercel.app).
- [Daily IT News](https://github.com/homesweetlove/Daily_IT_News) — [한국어 기사와 영어 번역](https://github.com/homesweetlove/Daily_IT_News/blob/main/news/en/README.md).
- [Payroll Manager](https://github.com/homesweetlove/payroll-manager) — 근태 처리와 스프레드시트 내보내기.
- [Club Recruitment](https://github.com/homesweetlove/club_recruitment) — 동아리 소개, 모집, 학습 아카이브.

<details>
<summary>측정, 한계, 원본 데이터</summary>

### [TorchClinic](https://github.com/homesweetlove/torchclinic) · Python, PyTorch

모듈 시간, 메모리, 활성화 통계를 측정한 뒤, 증거의 강도에 따라 가능한 최적화를 순위화하는 프로파일러입니다. 하나의 NVIDIA GB10에서 여덟 아키텍처에 걸쳐, 검출기는 **실행 시간의 최소 10%를 차지하는 주입 병목의 90%**를 찾았습니다. 무해한 사례 197건은 하나도 표시하지 않았습니다. 훅 오버헤드와 융합된 Transformer 경로가 측정 범위를 제한합니다.

[예제 실행](https://github.com/homesweetlove/torchclinic#quick-start) · [기술 보고서](https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md) · [v0.1.0 및 원본 데이터](https://github.com/homesweetlove/torchclinic/releases/tag/v0.1.0)

### RamFlow · Rust, C#, 운영체제

선택한 백그라운드 작업이 CPU 시간을 양보하면 포그라운드 앱은 얼마나 더 응답성을 얻을 수 있는가?

- **[Linux](https://github.com/homesweetlove/RamFlow_Linux)**는 실행 큐 지연과 CPU cgroup 소속을 사용해 작업 제어와 세션 제어 중 하나를 선택합니다. [Chrome 연구](https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md)는 하나의 Hyper-V 호스트에서 여덟 구성에 걸쳐 160개 대응 블록으로 38,400회 연산을 기록했습니다.
- **[Windows](https://github.com/homesweetlove/RamFlow_Windows)**는 경합이 끝나면 우선순위를 복원합니다. 합성 부하 하의 [단일 PC 연구](https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md)에서, Chrome과 VS Code 네 가지 워크플로에 걸쳐 블록 수준 p95 지연의 중앙값이 **45–49%** 감소했습니다. 백그라운드 처리량은 약 60% 감소했습니다.

### [표면 EMG와 팔꿈치 각도 추정](https://github.com/homesweetlove/semg_kd.lab) · Python

여섯 모델 계열에서 대형 교사와 직접 학습·증류 학생을 비교했습니다. 개발 교차검증의 참가자 30명에서 GRU가 가장 낮은 증류 MAE(18.155°)를 보였습니다. Transformer는 직접 학습 대비 가장 큰 개선(0.362°)을 보였습니다. 독립 시험은 아직 진행하지 않았습니다.

[영어 개요](https://github.com/homesweetlove/semg_kd.lab/blob/main/README.en.md) · [결과](https://github.com/homesweetlove/semg_kd.lab/tree/main/results/six-family) · [표 재계산](https://github.com/homesweetlove/semg_kd.lab/blob/main/docs/REPRODUCIBILITY.md)

</details>

<details>
<summary>자격증과 배지</summary>

AI, 보안, 데이터, 개발 자격, 산업 아카데미, 드론 자격을 아우르는 자격 54종 — 공개 검증 링크 46종. 모든 증명서는 Bonggeun Jung에게 발급되었습니다.

| 제공 기관 | 자격 | 결과 | 검증 |
| --- | --- | --- | --- |
| Cisco Networking Academy | Introduction to Cybersecurity (Ver. 3.0) | 기말 시험 100% | [Credly](https://www.credly.com/badges/049beea4-505a-40ca-91ea-8941c2bd9a89/public_url) |
| APIsec University | Building Security into AI | 20/20 (100%) | [Credly](https://www.credly.com/badges/18eca4e1-da8f-4f8e-851c-fcc9600e1bfa/public_url) |
| APIsec University | OWASP API Security Top 10 | 퀴즈 100% | [Credly](https://www.credly.com/badges/3bf7add5-548d-4ca5-b447-b42b435469e8/public_url) |
| APIsec University | API Security Fundamentals '25 | 기말 시험 20/20 | [Credly](https://www.credly.com/badges/cfeffb60-abe9-4a03-ada7-671e25ba4cbb/public_url) |
| APIsec University | Getting Started in API Pen-Testing | 모듈 퀴즈 100% | [Credly](https://www.credly.com/badges/27273fd2-effd-474a-bddb-10b8639296eb/public_url) |
| MongoDB University | Using Voyage Models with MongoDB | 10/10 (100%) | [Credly](https://www.credly.com/badges/c2eb19b4-ed69-4fe2-9a70-3d991064bed7/public_url) |
| OpenAI Academy | 9 course badges + 2 pathway certificates (Build with AI · Codex Pathway; Build With AI · OpenAI API Pathway) | 이수 | [Wallet (11)](https://oaiacademy.credential.net/profile/bonggeunjung837823/wallet) |
| AI Security University | MCP Security Fundamentals | 합격 | [Verify](https://aisec.university/verify/472dc810-f8f3-43ff-9b80-8d9e6dd7e16e) |
| AI Security University | LLM Security Fundamentals | 합격 | [Verify](https://aisec.university/verify/37e8d27c-c13c-42d2-9de6-48ef523e74ee) |
| AI Security University | Managing Your Agentic Employees | 10/10 (100%) | [Verify](https://aisec.university/verify/ef0707ab-1b4c-4454-8fd4-3a84eeb24cda) |
| AI Security University | Introduction to AI Security | 합격 | [Verify](https://aisec.university/verify/647caf16-c7e5-4210-bfce-74a9eb985b4b) |
| AI Security University | Zero Touch API Governance | 합격 | [Verify](https://aisec.university/verify/9ac62c9f-81ed-4e3c-95f5-5b853da065fa) |
| AI Security University | AI Security for Everyone | 모듈 합격 | [Verify](https://aisec.university/verify/f1d20914-a02e-407d-b923-b81f1a225682) |
| IBM SkillsBuild | Cybersecurity Fundamentals | 합격 | [Credly](https://www.credly.com/badges/f09d3d7c-84dd-4bc8-b5c7-b674c503949a/public_url) |
| IBM SkillsBuild | AI Fundamentals: Foundations for Understanding AI | 합격 | [Credly](https://www.credly.com/badges/885256e9-ea8c-4677-ac09-210fcba329d3/public_url) |
| AWS Training and Certification | AWS Knowledge: Cloud Essentials | 교육 배지 | [Credly](https://www.credly.com/badges/98eafe8e-916b-42e9-b6f0-7aa95e0a816d/public_url) |
| AWS Training and Certification | AWS Knowledge: Serverless | 교육 배지 | [Credly](https://www.credly.com/badges/c3e1abc0-ad82-4537-8614-4b81413081b0/public_url) |
| AWS Training and Certification | AWS Knowledge: Security Champion | 교육 배지 | [Credly](https://www.credly.com/badges/e543f025-37bd-44c5-9a95-6ae758b91680/public_url) |
| AWS Training and Certification | AWS Knowledge: AI Driven Development Lifecycle Foundations | 교육 배지 | [Credly](https://www.credly.com/badges/37400d5f-6f7c-41c3-b599-4ff8b7dc1a6b/public_url) |
| Securiti Education | AI Security & Governance Certification | 1.5 CPE | [Verify](https://education.securiti.ai/verification/150EB4BD8-150EB271F-14AC72E80/) |
| Neo4j GraphAcademy | Neo4j & Generative AI Certification | 50/50 (100%) | [Verify](https://graphacademy.neo4j.com/c/3a369f16-3b38-4e0b-8f97-ad083baf838c/) |
| Neo4j GraphAcademy | Neo4j Certified Professional | 77/80 (96.3%) | [Verify](https://graphacademy.neo4j.com/c/4c14a62b-ace3-42bf-992c-b43837cd963f/) |
| Neo4j GraphAcademy | Neo4j Graph Data Science Certification | 45/50 (90%) | [Verify](https://graphacademy.neo4j.com/c/35450746-60fb-4d61-85df-e5b547ac5ad1/) |
| appsec.training | Securing Agentic Systems | 8/8 labs (24/24 flags) · 시험 100% | [Verify](https://app.appsec.training/verify/ASA-2026-GNFAJ4) |
| Applied AI Course | AI Cybersecurity | 20/20 (100%) | [Verify](https://www.appliedaicourse.com/blog/verify-certificate/?id=CYB-PCP6K3Q8) |
| Hugging Face | AI Agents Course · Unit 1: Fundamentals of Agents | 100% | [Certificate](https://huggingface.co/datasets/agents-course/certificates/resolve/main/certificates/xxibgoasis/2026-12-26.png) |
| Hugging Face | MCP Course · Unit 1: Fundamentals of MCP | 100% | [Certificate](https://huggingface.co/datasets/mcp-course/certificates/resolve/main/certificates/xxibgoasis/2026-12-26.png) |
| Kaggle Learn | Intro to Machine Learning | 13/13 | [Certificate](https://www.kaggle.com/learn/certification/jungbongegeun/intro-to-machine-learning) |
| EASA · Luxembourg Directorate of Civil Aviation (DAC) | EU Drone Operator Licence — A1/A3 Open Subcategory | 온라인 교육 이수 · 2031년 12월 31일까지 유효 | [Verify](https://learningzone.eurocontrol.int/ilp/customs/Reports/DACUASComp/Certificate/Validation/22491336/?key=ceb5ab727ccc4368807af7f39af42019f0821802c91f98566fd74766bfdf3449) |
| FAA TRUST (Pilot Institute) | The Recreational UAS Safety Test | 이수 증명서 · 토큰 EASY29674140747 | 토큰만 제공 (요청 시 FAA가 검증) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA100: Starbucks Coffee Academy 100 — Honor Certificate of Completion | Quiz 7 + 기말 100% (24/24) | [Certificate](https://courses.starbucksglobalacademy.com/certificates/0b48a7c7751d498dac131158fd240c13) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/7fcb7aa3-7f1e-429c-95f1-4cb9eb46ce9f/) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300BC: Starbucks Coffee Academy 300: Brew and Craft — Honor Certificate of Completion | 기말 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/35188491cb7b468f96ccf75fe374d79f) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/c980b983-5b7f-413b-b1e0-7d88825040c4/) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300OF: Starbucks Coffee Academy 300: Origin & Farmer Support — Honor Certificate of Completion | 기말 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/8a73e36bc2284adeac25fa61c87b8d58) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300RB: Starbucks Coffee Academy 300: Roast and Blend — Honor Certificate of Completion | 기말 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/c87f25b0a2b4424486c337c3bfa57227) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/6f7db0e8-c700-4dd8-be23-df5e231accfa/) |
| The Global Health Network × University of Oxford | Introduction to Data Management for Clinical Research Studies | 기말 퀴즈 92% (합격 80%) · 자격 d9cb9c30-b9dd-4094-a097-3cdb46b2c4aa | 로그인 필요 (공개 링크 없음) |
| Databricks Academy | Academy Accreditation — Generative AI Fundamentals | 100/100 · 만료 없음 | [Verify](https://credentials.databricks.com/742143e3-2709-4417-a22d-ef8600ac70e4) |
| Databricks Academy | Academy Accreditation — Databricks Fundamentals | 100/100 · 만료 없음 | [Verify](https://credentials.databricks.com/c0254915-c003-4782-8435-3c4c2bbbbf6f) |
| Apollo GraphQL (Apollo Odyssey) | Graph Developer – Associate Certification | 합격 · 만료되지 않음 | [Verify](https://www.apollographql.com/tutorials/certifications/22c385fa-b69a-4b39-afc6-90e03499efb6) |

공개 링크 없이 이수한 항목: Google Skills — Introduction to Generative AI (배지); Claude Academy — Claude Code 101, Claude Code in action, Introduction to Model Context Protocol, Model Context Protocol: Advanced topics, Build an MCP server (이메일로 확인된 배지); FAA TRUST — The Recreational UAS Safety Test (공개 조회 페이지 없음; 요청 시 FAA가 토큰을 검증); The Global Health Network × University of Oxford — Introduction to Data Management for Clinical Research Studies (회원 페이지는 로그인 필요).

[Credly 프로필 (배지 12개)](https://www.credly.com/users/bonggeun-jung) · [OpenAI Academy 월렛 (자격 11종)](https://oaiacademy.credential.net/profile/bonggeunjung837823/wallet) · [포트폴리오 자격 페이지](https://homesweetlove.github.io/credentials.html)

</details>

<details>
<summary>선정된 대회와 벤치마크</summary>

공개 확인된 참가·실측 기록입니다.

| 벤치마크 | 결과 | 근거 |
| --- | --- | --- |
| Sentry Agent Tracing Challenge (DEV Community) | 공개 제출, Inbox Dojo: 이메일 에이전트(Qwen3-0.6B)가 간접 프롬프트 인젝션 공격 6건 중 4건에서 공격자 이메일을 대기열에 넣음; 스포트라이팅, 컨텍스트 트리밍, 결정적 정책 게이트로 이를 6건 중 0건으로 줄였고, 프롬프트 토큰은 58.8% 감소(29,985 → 12,351), p50 지연은 4.27 s → 2.86 s | [DEV.to 게시물](https://dev.to/homesweetlove/the-email-said-ignore-previous-instructions-my-agent-obeyed-sentry-showed-the-exact-span-where-1bk8) |
| FINAL-Bench CellOS-NeuroCore · Brain Teaching Challenge — T5 (Memory Transfer) | 개인 최고 94.544 — 참가자 43명 중 5위 (종합 43위, 175.195 pts) | [Leaderboard](https://final-bench-cellos-neurocore.hf.space/) |
| FINAL-Bench ViKernel-RedTeam · AI Model Hacking Hackathon (Season 1) | 4,700 pts (47 Tier S) — 공동 4위 | [Benchmark](https://huggingface.co/spaces/FINAL-Bench/ViKernel-RedTeam) |
| CLIC 2027 — 8th Challenge on Learned Image Compression (Image CPU track, team DOUNOR) | 0.3 / 0.15 / 0.075 bpp 검증: 31.43 / 28.67 / 25.89 dB PSNR, CPU 디코드 36–38 s | [Challenge](https://clic2027.compression.cc/) |
| CrunchDAO — DataCrunch Equity Market Neutral #2 | 등록; 첫 유효 실행 제출 및 활성 모델 `dounor-datacrunch2` 선택 (공개 표본 외 점수 −0.00185) | [Competition](https://hub.crunchdao.com/competitions/datacrunch-2) |

</details>
