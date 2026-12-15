# homesweetlove

**Computer Science undergraduate · Undergraduate researcher**  
Building measurement-driven software for **systems performance**, **machine learning diagnostics**, and **mobile applications**.

컴퓨터공학을 공부하며 시스템의 자원 제약과 실제 사용자의 문제를 해결하는 소프트웨어를 개발합니다. 구현뿐 아니라 실험 설계, 성능 측정, 안전한 복구, 재현 가능한 검증을 중요하게 생각합니다.

[**Portfolio**](https://homesweetlove.github.io/) · [Projects & case studies](https://homesweetlove.github.io/work.html) · [Resume](https://homesweetlove.github.io/resume.html) · [CV](https://homesweetlove.github.io/cv.html)

---

## Featured projects

| Project | Technical focus | Evidence / status |
| --- | --- | --- |
| **[TorchClinic](https://github.com/homesweetlove/torchclinic)** · Python / PyTorch | Measurement-based model diagnostics: bottleneck detection, activation statistics, training stability and evidence-annotated optimization recommendations. | [Technical report](https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md) · [Reproducibility](https://github.com/homesweetlove/torchclinic/blob/main/REPRODUCIBILITY.md) · v0.1.0 pre-release |
| **[RamFlow Linux](https://github.com/homesweetlove/RamFlow_Linux)** · Rust / Linux | Foreground-first adaptive resource control using scheduler waiting time, process/session control and cgroup-aware scope selection. | [38,400-operation scalability study](https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md) |
| **[RamFlow Windows](https://github.com/homesweetlove/RamFlow_Windows)** · C# / WPF | Reversible foreground-first resource orchestration, background job control and memory-aware admission. | [Chrome / VS Code study](https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/REAL_APP_STUDY.ko.md) · [Validation](https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/VALIDATION.md) |
| **[sEMG Knowledge Distillation](https://github.com/homesweetlove/semg_kd.lab)** · Python / ML | Cross-subject elbow-angle estimation and teacher/student comparisons across six model families. | [Six-family results](https://github.com/homesweetlove/semg_kd.lab/tree/main/results/six-family) · Independent test pending |
| **[Subject Japan](https://github.com/homesweetlove/Subject-Japan)** · React Native / TypeScript / Kotlin / Swift | Offline-first travel utilities, local shopping phrases, saved sizes and native translation/OCR integrations. | [Test releases](https://github.com/homesweetlove/Subject-Japan/releases) · [Device verification](https://github.com/homesweetlove/Subject-Japan/blob/main/docs/device-validation.md) |
| **[MusicCut](https://github.com/homesweetlove/MusicCut)** · Kotlin / Android | Multitrack editing, DSP, non-destructive audio operations and optional on-device ONNX stem separation. | [Android CI](https://github.com/homesweetlove/MusicCut/actions/workflows/android.yml) · Development preview |

## Selected technical contributions

### Machine learning diagnostics — TorchClinic

- Combines exclusive module timing, moving-block bootstrap confidence intervals and measured device performance ceilings to locate and classify bottlenecks.
- Separates measured, estimated and unavailable values; abstains when evidence is insufficient and evaluates selected recommendations through controlled what-if trials.
- Documents EXP-000–017, including unsuccessful hypotheses, frozen-code protocols and reproducibility instructions. The project reports 90% detection of injected problems costing at least 10% of runtime on eight architectures, with 0/197 harmless cases flagged.
- **Limitations:** one NVIDIA GB10 device; hook overhead and interference with fused Transformer execution limit generalization. Independent hardware replication remains open.

[Algorithms and assumptions](https://github.com/homesweetlove/torchclinic/blob/main/docs/algorithms.md) · [Experimental report](https://github.com/homesweetlove/torchclinic/blob/main/docs/technical_report.md)

### Systems performance — RamFlow Linux

- Uses scheduler run-queue waiting time rather than CPU utilization alone to decide when foreground work needs protection.
- Selects process or session control according to the Linux scheduling context; withdraws ineffective changes and journals original priorities for crash recovery.
- The cgroup-aware research revision compared four control arms in eight VM environments over 160 randomized paired blocks (38,400 operation measurements).
- **Limitations:** one Hyper-V host, synthetic contention and a headless Chrome workload; results do not establish superiority over external schedulers or general desktop performance.

[Research protocol and results](https://github.com/homesweetlove/RamFlow_Linux/blob/main/docs/evidence/2026-11-26-cgroup-scaling/README.md)

### Resource management — RamFlow Windows

- Uses pressure hysteresis, foreground/system-process protections, explicit background targets and reversible priority changes instead of indiscriminate memory trimming.
- The controlled single-PC study reports 45–49% lower median block-level p95 latency across four Chrome / VS Code workflows (1,200 feature operations), at about 60% lower background throughput.
- **Trade-off:** protects foreground responsiveness at the expense of explicitly selected background work; not a claim of improved total throughput.

[Engineering case study](https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/ENGINEERING_CASE_STUDY.md) · [Raw trial data](https://github.com/homesweetlove/RamFlow_Windows/blob/main/docs/evidence/2026-11-10-real-apps/trials.csv)

### Applied ML and mobile engineering

- **sEMG:** compares large teachers, directly trained small models and distilled small models, using participant-level development splits and paired comparisons to distinguish model compression from distillation effects. The current 30-participant development results are not independent test results.
- **Subject Japan:** separates shared UI/domain logic from native providers and prioritizes deterministic offline phrase packs; documents field testing separately from automated checks and signing status.
- **MusicCut:** separates pure Kotlin audio logic from Android integration, supports non-destructive editing and checks the AI separation pipeline against a Python reference.

## Other public work

- **[Luma](https://github.com/homesweetlove/Luma)** — WinUI 3 / WebView2 browser with bounded local automation, local vault and human-approved AI handoffs; [architecture](https://github.com/homesweetlove/Luma/blob/main/docs/ARCHITECTURE.md).
- **[YeaAnBus Open Source](https://github.com/homesweetlove/YeaAnBus-OpenSource)** — Andong–Yecheon bus information Android app; public code without private API credentials.
- **[IDEONQ Clinic](https://github.com/homesweetlove/ideonq-clinic)** — interactive clinic workflow UI showcase using **synthetic data only**. [Live demo](https://ideonq-clinic.vercel.app).
- **[Daily IT News](https://github.com/homesweetlove/Daily_IT_News)** — sourced IT / AI / security news notes in Korean, with English editions for available dates.
- **[Payroll Manager](https://github.com/homesweetlove/payroll-manager)** — TypeScript web app for attendance-based payroll calculations and spreadsheet exports.
- **[Club Recruitment](https://github.com/homesweetlove/club_recruitment)** — static club introduction, recruitment, and study archive website.

## Research in progress

Exploring surface EMG-based elbow-angle estimation, cross-subject generalization, calibration requirements and low-latency inference, alongside reproducible systems-performance and model-diagnostics research. These are ongoing undergraduate research projects, not claims of peer-reviewed publication.

[Research and project notes](https://homesweetlove.github.io/work.html#semg) · [Labs & tools](https://homesweetlove.github.io/labs.html)

---

<sub>Reported measurements are scoped to their documented protocols. Implemented features, automated tests, real-device validation and independent replication are distinct evidence levels. Preview builds are labeled as previews.</sub>
