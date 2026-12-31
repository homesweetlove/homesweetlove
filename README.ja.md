<p align="center">
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.md">English</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.zh-CN.md">简体中文</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.es.md">Español</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.de.md">Deutsch</a> |
  <a href="https://github.com/homesweetlove/homesweetlove/blob/main/README.fr.md">Français</a>
</p>

<div align="center">

# Bonggeun Jung

**`@homesweetlove`** · i_so_free · 大韓民国ソウル

システム性能 · AIエージェントとセキュリティ · MLツーリング

PyTorch · Rust · Python

[![Portfolio](https://img.shields.io/badge/Portfolio-homesweetlove.github.io-24292F?style=flat-square)](https://homesweetlove.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-homesweetlove-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/homesweetlove/) [![Resume](https://img.shields.io/badge/Resume-homesweetlove.github.io-24292F?style=flat-square)](https://homesweetlove.github.io/resume.html) [![CV](https://img.shields.io/badge/CV-Academic%20record-24292F?style=flat-square)](https://homesweetlove.github.io/cv.html)

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/homesweetlove/RamFlow_Linux) [![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/homesweetlove/torchclinic) [![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://github.com/homesweetlove/torchclinic) [![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)](https://github.com/homesweetlove/RamFlow_Windows) [![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://github.com/homesweetlove/RamFlow_Linux)

</div>

大邱カトリック大学のコンピュータサイエンス学部生であり、学部研究生です。CPUスケジューリングとフォアグラウンド遅延を測定し、PyTorchのボトルネックをプロファイリングし、明示的なトレース、承認ゲート、文書化された制限を備えたエージェントツールを構築しています。

[ケーススタディ](https://homesweetlove.github.io/work.html) · [資格](https://homesweetlove.github.io/credentials.html) · [GitHub](https://github.com/homesweetlove)

## 主なプロジェクト

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/RamFlow_Linux">RamFlow Linux</a></strong><br>
      Rust · cgroups · CPUスケジューリング<br><br>
      ランキュー遅延とcgroup所属からタスクまたはセッションの優先度制御を選び、その後以前の設定を復元します。<br><br>
      <a href="https://homesweetlove.github.io/work.html#ramflow-linux">VM構成 8種</a> ·
      <a href="https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md">Chrome調査</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/RamFlow_Windows">RamFlow Windows</a></strong><br>
      C# · .NET · WPF<br><br>
      選択したバックグラウンドジョブがCPU時間を譲ることでフォアグラウンドアプリの応答性を保ち、競合が終わると優先度を復元します。<br><br>
      <a href="https://github.com/homesweetlove/RamFlow_Windows/tree/main/paper">英語 / 韓国語レポート</a> ·
      <a href="https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md">アプリ調査</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/torchclinic">TorchClinic</a></strong><br>
      Python · PyTorch<br><br>
      モジュール時間、メモリ、活性化をプロファイリングし、測定の強さに応じて有望な最適化を順位付けします。<br><br>
      <a href="https://homesweetlove.github.io/torchclinic.html">ResNet-18 CPUレポート</a> ·
      <a href="https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md">技術レポート</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/test-failure-triage-agent">Test Failure Triage Agent</a></strong><br>
      Python · Sentry · pytest<br><br>
      失敗するツールを呼び続けた模擬エージェントをトレースし、合成ログ上で失敗実行と修正後の実行を比較します。<br><br>
      <a href="https://homesweetlove.github.io/test-failure-triage-agent/">トレースを比較</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/semg_kd.lab">sEMG elbow-angle lab</a></strong><br>
      Python · 信号処理<br><br>
      表面EMGから肘角度を推定し、6つのモデル系列で直接学習と知識蒸留を比較します。<br><br>
      <a href="https://homesweetlove.github.io/work.html#semg">6モデルを比較</a> ·
      <a href="https://github.com/homesweetlove/semg_kd.lab/blob/main/README.en.md">英語概要</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/homesweetlove/Luma">Luma</a></strong><br>
      WinUI 3 · WebView2 · C#<br><br>
      タスクをAIに渡す前に承認を求めるローカル自動化を備えたWindowsブラウザのプレビューです。<br><br>
      <a href="https://homesweetlove.github.io/work.html">ケーススタディ</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" colspan="2">
      <strong><a href="https://github.com/homesweetlove/paper-assistant">Paper Assistant</a></strong><br>
      Python · オフラインレビュー<br><br>
      デスクトップ上で韓国語の学術原稿と報告書をレビューし、任意のAI下書きツールは確認ステップの後ろに置きます。<br><br>
      <a href="https://github.com/homesweetlove/paper-assistant/releases">リリース</a>
    </td>
  </tr>
</table>

## 注力領域

**システム性能。** フォアグラウンド遅延、可逆な優先度変更、バックグラウンドジョブが手放すスループット。RamFlow LinuxとRamFlow Windowsが現在の実装です。

**AIエージェントとセキュリティ。** 失敗したツール呼び出しをトレースし、信頼できないコンテンツに印を付けたままにし、実行は明示的な承認の後ろに置きます。Test Failure Triage Agent、Luma、Sentry Agent Tracing Challengeへの提出がこの領域にあります。

**MLツーリング。** 実際に実行時間を消費するPyTorchモジュールを見つけ、教師と同じプロトコルで小型モデルを評価します。TorchClinic、sEMGラボ、Paper Assistantが公開ツールです。

まず制約を定義し、代替案を比較し、結果を測定し、未検証の主張は未検証と明示します。

## その他の公開成果

- [Subject Japan](https://github.com/homesweetlove/Subject-Japan) — オフラインの日本語ショッピングフレーズ、保存したサイズ、オンデバイス翻訳/OCR。[スクリーンショット](https://homesweetlove.github.io/work.html#subject-japan)
- [MusicCut](https://github.com/homesweetlove/MusicCut) — Androidのマルチトラック編集、DSP、任意のオンデバイスステム分離。
- [YeaAnBus](https://github.com/homesweetlove/YeaAnBus-OpenSource) — 安東・醴泉向けAndroid交通情報。
- [IDEONQ Clinic](https://github.com/homesweetlove/ideonq-clinic) — 合成記録による[インタラクティブデモ](https://ideonq-clinic.vercel.app)。
- [Daily IT News](https://github.com/homesweetlove/Daily_IT_News) — [韓国語記事と英語翻訳](https://github.com/homesweetlove/Daily_IT_News/blob/main/news/en/README.md)。
- [Payroll Manager](https://github.com/homesweetlove/payroll-manager) — 勤怠処理とスプレッドシート出力。
- [Club Recruitment](https://github.com/homesweetlove/club_recruitment) — サークル紹介、募集、学習アーカイブ。

<details>
<summary>測定、制限、ソースデータ</summary>

### [TorchClinic](https://github.com/homesweetlove/torchclinic) · Python, PyTorch

モジュール時間、メモリ、活性化統計を測定し、証拠の強さに応じて可能な最適化を順位付けするプロファイラです。1台のNVIDIA GB10上の8アーキテクチャにおいて、検出器は**実行時間の少なくとも10%を占める注入ボトルネックの90%**を見つけました。無害な197件は一件もフラグしませんでした。フックのオーバーヘッドと融合されたTransformer経路が、測定できる範囲を制限します。

[例を実行](https://github.com/homesweetlove/torchclinic#quick-start) · [技術レポート](https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md) · [v0.1.0と生データ](https://github.com/homesweetlove/torchclinic/releases/tag/v0.1.0)

### RamFlow · Rust, C#, オペレーティングシステム

選択したバックグラウンドジョブがCPU時間を譲ると、フォアグラウンドアプリはどれだけ応答性を得られるか。

- **[Linux](https://github.com/homesweetlove/RamFlow_Linux)** はランキュー遅延とCPU cgroup所属を使い、タスク制御とセッション制御を選びます。[Chrome調査](https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md)は、1台のHyper-Vホスト上の8構成にわたる160の対応ブロックで38,400操作を記録しました。
- **[Windows](https://github.com/homesweetlove/RamFlow_Windows)** は競合が終わると優先度を復元します。合成負荷下の[単一PC調査](https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md)では、ChromeとVS Codeの4つのワークフローにおいて、ブロック単位p95遅延の中央値が**45–49%**低下しました。バックグラウンドのスループットは約60%低下しました。

### [表面EMGと肘角度推定](https://github.com/homesweetlove/semg_kd.lab) · Python

6つのモデル系列で、大規模な教師と、直接学習した生徒および蒸留した生徒を比較しました。開発用交差検証の参加者30名において、GRUが最も低い蒸留MAE（18.155°）でした。Transformerは直接学習に対して最大の改善（0.362°）を示しました。独立試験は未実施です。

[英語概要](https://github.com/homesweetlove/semg_kd.lab/blob/main/README.en.md) · [結果](https://github.com/homesweetlove/semg_kd.lab/tree/main/results/six-family) · [表を再計算](https://github.com/homesweetlove/semg_kd.lab/blob/main/docs/REPRODUCIBILITY.md)

</details>

<details>
<summary>資格とバッジ</summary>

AI、セキュリティ、データ、開発者資格、業界アカデミー、ドローン免許を対象とする資格54件 — うち公開検証リンク付きは46件。すべての証明書はBonggeun Jungに発行されています。

| 提供元 | 資格 | 結果 | 検証 |
| --- | --- | --- | --- |
| Cisco Networking Academy | Introduction to Cybersecurity (Ver. 3.0) | 最終試験 100% | [Credly](https://www.credly.com/badges/049beea4-505a-40ca-91ea-8941c2bd9a89/public_url) |
| APIsec University | Building Security into AI | 20/20 (100%) | [Credly](https://www.credly.com/badges/18eca4e1-da8f-4f8e-851c-fcc9600e1bfa/public_url) |
| APIsec University | OWASP API Security Top 10 | クイズ 100% | [Credly](https://www.credly.com/badges/3bf7add5-548d-4ca5-b447-b42b435469e8/public_url) |
| APIsec University | API Security Fundamentals '25 | 最終試験 20/20 | [Credly](https://www.credly.com/badges/cfeffb60-abe9-4a03-ada7-671e25ba4cbb/public_url) |
| APIsec University | Getting Started in API Pen-Testing | モジュールクイズ 100% | [Credly](https://www.credly.com/badges/27273fd2-effd-474a-bddb-10b8639296eb/public_url) |
| MongoDB University | Using Voyage Models with MongoDB | 10/10 (100%) | [Credly](https://www.credly.com/badges/c2eb19b4-ed69-4fe2-9a70-3d991064bed7/public_url) |
| OpenAI Academy | 9 course badges + 2 pathway certificates (Build with AI · Codex Pathway; Build With AI · OpenAI API Pathway) | 修了 | [Wallet (11)](https://oaiacademy.credential.net/profile/bonggeunjung837823/wallet) |
| AI Security University | MCP Security Fundamentals | 合格 | [Verify](https://aisec.university/verify/472dc810-f8f3-43ff-9b80-8d9e6dd7e16e) |
| AI Security University | LLM Security Fundamentals | 合格 | [Verify](https://aisec.university/verify/37e8d27c-c13c-42d2-9de6-48ef523e74ee) |
| AI Security University | Managing Your Agentic Employees | 10/10 (100%) | [Verify](https://aisec.university/verify/ef0707ab-1b4c-4454-8fd4-3a84eeb24cda) |
| AI Security University | Introduction to AI Security | 合格 | [Verify](https://aisec.university/verify/647caf16-c7e5-4210-bfce-74a9eb985b4b) |
| AI Security University | Zero Touch API Governance | 合格 | [Verify](https://aisec.university/verify/9ac62c9f-81ed-4e3c-95f5-5b853da065fa) |
| AI Security University | AI Security for Everyone | モジュール合格 | [Verify](https://aisec.university/verify/f1d20914-a02e-407d-b923-b81f1a225682) |
| IBM SkillsBuild | Cybersecurity Fundamentals | 合格 | [Credly](https://www.credly.com/badges/f09d3d7c-84dd-4bc8-b5c7-b674c503949a/public_url) |
| IBM SkillsBuild | AI Fundamentals: Foundations for Understanding AI | 合格 | [Credly](https://www.credly.com/badges/885256e9-ea8c-4677-ac09-210fcba329d3/public_url) |
| AWS Training and Certification | AWS Knowledge: Cloud Essentials | トレーニングバッジ | [Credly](https://www.credly.com/badges/98eafe8e-916b-42e9-b6f0-7aa95e0a816d/public_url) |
| AWS Training and Certification | AWS Knowledge: Serverless | トレーニングバッジ | [Credly](https://www.credly.com/badges/c3e1abc0-ad82-4537-8614-4b81413081b0/public_url) |
| AWS Training and Certification | AWS Knowledge: Security Champion | トレーニングバッジ | [Credly](https://www.credly.com/badges/e543f025-37bd-44c5-9a95-6ae758b91680/public_url) |
| AWS Training and Certification | AWS Knowledge: AI Driven Development Lifecycle Foundations | トレーニングバッジ | [Credly](https://www.credly.com/badges/37400d5f-6f7c-41c3-b599-4ff8b7dc1a6b/public_url) |
| Securiti Education | AI Security & Governance Certification | 1.5 CPE | [Verify](https://education.securiti.ai/verification/150EB4BD8-150EB271F-14AC72E80/) |
| Neo4j GraphAcademy | Neo4j & Generative AI Certification | 50/50 (100%) | [Verify](https://graphacademy.neo4j.com/c/3a369f16-3b38-4e0b-8f97-ad083baf838c/) |
| Neo4j GraphAcademy | Neo4j Certified Professional | 77/80 (96.3%) | [Verify](https://graphacademy.neo4j.com/c/4c14a62b-ace3-42bf-992c-b43837cd963f/) |
| Neo4j GraphAcademy | Neo4j Graph Data Science Certification | 45/50 (90%) | [Verify](https://graphacademy.neo4j.com/c/35450746-60fb-4d61-85df-e5b547ac5ad1/) |
| appsec.training | Securing Agentic Systems | 8/8 labs (24/24 flags) · 試験 100% | [Verify](https://app.appsec.training/verify/ASA-2026-GNFAJ4) |
| Applied AI Course | AI Cybersecurity | 20/20 (100%) | [Verify](https://www.appliedaicourse.com/blog/verify-certificate/?id=CYB-PCP6K3Q8) |
| Hugging Face | AI Agents Course · Unit 1: Fundamentals of Agents | 100% | [Certificate](https://huggingface.co/datasets/agents-course/certificates/resolve/main/certificates/xxibgoasis/2026-12-26.png) |
| Hugging Face | MCP Course · Unit 1: Fundamentals of MCP | 100% | [Certificate](https://huggingface.co/datasets/mcp-course/certificates/resolve/main/certificates/xxibgoasis/2026-12-26.png) |
| Kaggle Learn | Intro to Machine Learning | 13/13 | [Certificate](https://www.kaggle.com/learn/certification/jungbongegeun/intro-to-machine-learning) |
| EASA · Luxembourg Directorate of Civil Aviation (DAC) | EU Drone Operator Licence — A1/A3 Open Subcategory | オンライン研修修了 · 2031年12月31日まで有効 | [Verify](https://learningzone.eurocontrol.int/ilp/customs/Reports/DACUASComp/Certificate/Validation/22491336/?key=ceb5ab727ccc4368807af7f39af42019f0821802c91f98566fd74766bfdf3449) |
| FAA TRUST (Pilot Institute) | The Recreational UAS Safety Test | 修了証 · トークン EASY29674140747 | トークンのみ（要請があればFAAが検証） |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA100: Starbucks Coffee Academy 100 — Honor Certificate of Completion | Quiz 7 + 最終 100% (24/24) | [Certificate](https://courses.starbucksglobalacademy.com/certificates/0b48a7c7751d498dac131158fd240c13) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/7fcb7aa3-7f1e-429c-95f1-4cb9eb46ce9f/) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300BC: Starbucks Coffee Academy 300: Brew and Craft — Honor Certificate of Completion | 最終 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/35188491cb7b468f96ccf75fe374d79f) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/c980b983-5b7f-413b-b1e0-7d88825040c4/) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300OF: Starbucks Coffee Academy 300: Origin & Farmer Support — Honor Certificate of Completion | 最終 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/8a73e36bc2284adeac25fa61c87b8d58) |
| Starbucks Global Academy (Starbucks × Arizona State University) | ASU CA300RB: Starbucks Coffee Academy 300: Roast and Blend — Honor Certificate of Completion | 最終 100% | [Certificate](https://courses.starbucksglobalacademy.com/certificates/c87f25b0a2b4424486c337c3bfa57227) · [Badge](https://courses.starbucksglobalacademy.com/badges/assertions/6f7db0e8-c700-4dd8-be23-df5e231accfa/) |
| The Global Health Network × University of Oxford | Introduction to Data Management for Clinical Research Studies | 最終クイズ 92%（合格 80%） · 資格 d9cb9c30-b9dd-4094-a097-3cdb46b2c4aa | サインインが必要（公開リンクなし） |
| Databricks Academy | Academy Accreditation — Generative AI Fundamentals | 100/100 · 有効期限なし | [Verify](https://credentials.databricks.com/742143e3-2709-4417-a22d-ef8600ac70e4) |
| Databricks Academy | Academy Accreditation — Databricks Fundamentals | 100/100 · 有効期限なし | [Verify](https://credentials.databricks.com/c0254915-c003-4782-8435-3c4c2bbbbf6f) |
| Apollo GraphQL (Apollo Odyssey) | Graph Developer – Associate Certification | 合格 · 期限なし | [Verify](https://www.apollographql.com/tutorials/certifications/22c385fa-b69a-4b39-afc6-90e03499efb6) |

公開リンクなしで修了したもの: Google Skills — Introduction to Generative AI（バッジ）; Claude Academy — Claude Code 101, Claude Code in action, Introduction to Model Context Protocol, Model Context Protocol: Advanced topics, Build an MCP server（メールで確認されたバッジ）; FAA TRUST — The Recreational UAS Safety Test（公開照会ページなし。要請があればFAAがトークンを検証）; The Global Health Network × University of Oxford — Introduction to Data Management for Clinical Research Studies（会員ページはサインインが必要）。

[Credlyプロフィール（バッジ12件）](https://www.credly.com/users/bonggeun-jung) · [OpenAI Academyウォレット（資格11件）](https://oaiacademy.credential.net/profile/bonggeunjung837823/wallet) · [ポートフォリオの資格ページ](https://homesweetlove.github.io/credentials.html)

</details>

<details>
<summary>選定した競技とベンチマーク</summary>

公開確認済みの結果です。

| ベンチマーク | 結果 | 根拠 |
| --- | --- | --- |
| Sentry Agent Tracing Challenge (DEV Community) | 公開提出、Inbox Dojo: メールエージェント（Qwen3-0.6B）が間接プロンプトインジェクション攻撃6件中4件で攻撃者メールをキューに入れた。スポットライティング、コンテキスト削減、決定的なポリシーゲートによりこれを6件中0件に減らし、プロンプトトークンは58.8%減少（29,985 → 12,351）、p50遅延は 4.27 s → 2.86 s | [DEV.to投稿](https://dev.to/homesweetlove/the-email-said-ignore-previous-instructions-my-agent-obeyed-sentry-showed-the-exact-span-where-1bk8) |
| FINAL-Bench CellOS-NeuroCore · Brain Teaching Challenge — T5 (Memory Transfer) | 自己ベスト 94.544 — 参加者43名中5位（総合43位、175.195 pts） | [Leaderboard](https://final-bench-cellos-neurocore.hf.space/) |
| FINAL-Bench ViKernel-RedTeam · AI Model Hacking Hackathon (Season 1) | 4,700 pts (47 Tier S) — 同率4位 | [Benchmark](https://huggingface.co/spaces/FINAL-Bench/ViKernel-RedTeam) |
| CLIC 2027 — 8th Challenge on Learned Image Compression (Image CPU track, team DOUNOR) | 0.3 / 0.15 / 0.075 bppでの検証: 31.43 / 28.67 / 25.89 dB PSNR、CPUデコード 36–38 s | [Challenge](https://clic2027.compression.cc/) |
| CrunchDAO — DataCrunch Equity Market Neutral #2 | 登録済み。最初の有効ランを提出し、アクティブモデル `dounor-datacrunch2` を選択（公開アウトオブサンプルスコア −0.00185） | [Competition](https://hub.crunchdao.com/competitions/datacrunch-2) |

</details>
