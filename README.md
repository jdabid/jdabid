## Hey, I'm David Castro 👋

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=00F0FF&center=true&vCenter=true&width=580&lines=QA+Automation+Engineer+%26+SDET+(pytest+%2B+k6);Render+TD+%26+Pipeline+Developer;Linux+Systems+%26+Media+Automation;Systems+Engineering+Student+(8th+Semester)" alt="Typing SVG" />
</p>

**QA Automation Engineer (SDET) | Render TD & Pipeline Developer**

Systems Engineering student (8th semester) from Colombia specializing in **test automation frameworks (pytest, k6 load testing, API integration), Linux process management, and media ingestion pipelines**.  
Currently seeking **QA Automation / SDET**, **Junior Render Wrangler / Render TD**, or **Pipeline Developer** roles (Remote Worldwide / Relocation).

---

## Open Source Highlights

Merged fixes, test-architecture improvements, and active pull requests in production repositories.

| Project | What happened | Status |
|---|---|---|
| **[langgenius/dify](https://github.com/langgenius/dify)** *(+100k ⭐)* | Replaced fragile mock sessions with real `unbound_session` & `ApiToolProvider` in Knowledge Base ([#45173](https://github.com/langgenius/dify/pull/45173)) and Tools ([#45187](https://github.com/langgenius/dify/pull/45187)). Isolated `sqlite_session_factory` and removed `MagicMock` in Agent snapshot tests ([#46399](https://github.com/langgenius/dify/pull/46399)). | **2 Merged · 1 Ready for Merge** |
| **[fintoc-com/fintoc-python](https://github.com/fintoc-com/fintoc-python)** *(YC W21 Fintech)* | Fixed pagination query-param reset bug ([#143](https://github.com/fintoc-com/fintoc-python/pull/143)), hardened non-JSON HTTP error handling ([#147](https://github.com/fintoc-com/fintoc-python/pull/147)), fixed CI cache step IDs ([#146](https://github.com/fintoc-com/fintoc-python/pull/146)), and added configurable HTTP retries with exponential backoff + 22 pytest tests ([#150](https://github.com/fintoc-com/fintoc-python/pull/150)). | **4 Approved (`LGTM`)** |
| **[memtomem/memtomem](https://github.com/memtomem/memtomem)** | Added parametrized pytest boundary suites for Markdown heading parsing ([#2910](https://github.com/memtomem/memtomem/pull/2910)) and sentence extraction in the consolidation engine ([#2927](https://github.com/memtomem/memtomem/pull/2927)). | **2 Merged** |
| **[TanbirRamim/open-source-radar](https://github.com/TanbirRamim/open-source-radar)** | Fixed keyboard focus accessibility (`a11y`, [#327](https://github.com/TanbirRamim/open-source-radar/pull/327)) and added `i18n` unit tests for translated chapters ([#329](https://github.com/TanbirRamim/open-source-radar/pull/329)). | **2 Merged** |

---

## Technical Competencies

| Category | Technologies & Tools |
|---|---|
| **QA & Test Automation** | **pytest** (async fixtures, mocking, parametrization), **k6** (load & performance testing), API Integration Testing (HTTPX, FastAPI TestClient), Data-driven Testing, Test Coverage (`pytest-cov`), Contract Testing |
| **Core Languages** | Python 3 (Advanced: `subprocess`, `multiprocessing`, `os`, `signals`, `asyncio`), JavaScript/ES6 (k6 testing scripts), Bash / Shell, SQL |
| **Operating Systems & Linux** | Linux (Ubuntu, Rocky Linux, RHEL), Process Monitoring (`top`, `psutil`), POSIX Signals (`SIGTERM`/`SIGKILL`), Resource Contention & OOM Debugging |
| **Media & Pipeline** | FFmpeg CLI & Python bindings, Batch Media Transcoding, Audio Normalization (EBU R128), OpenCue concepts, DAG Workflow Scheduling |
| **Engineering Practices** | Clean Architecture, Modular Packaging (`pyproject.toml`), GitHub Actions CI/CD (Automated Test Runners), Docker |

---

## Featured Engineering Projects

### 🧪 [api-performance-qa-harness](https://github.com/jdabid/api-performance-qa-harness)
*End-to-end automated testing, API validation, and high-concurrency load testing framework built with pytest and k6.*
* **Complete Test Coverage:** Implements integration and unit test suites with pytest using asynchronous database fixtures and mock services.
* **Performance & Stress Testing:** 5 modular k6 load testing scenarios simulating real-world concurrent traffic spikes (authentication flows, CRUD operations, health probes, and edge-case saturation).
* **CI/CD Quality Gate:** Automated test execution and coverage enforcement in GitHub Actions with zero-failure exit codes.
* **Stack:** Python 3, pytest, k6, FastAPI TestClient, HTTPX, Docker Compose, GitHub Actions.

### 🛡️ [process-sentinel-watchdog](https://github.com/jdabid/process-sentinel-watchdog)
*A lightweight daemonized process watchdog and forensic reporter for long-running compute and render tasks in Python.*
* Implements two-stage graceful termination (`SIGTERM` -> grace period -> `SIGKILL`) preventing pipeline deadlocks and orphaned processes.
* Captures real-time CPU/memory metrics and outputs structured JSON diagnostic reports for failed jobs.
* **Stack:** Python 3, POSIX signals, `psutil`, Clean Architecture, pytest.

### 🎬 [media-transcoder-pipeline](https://github.com/jdabid/media-transcoder-pipeline)
*High-throughput, asynchronous media ingestion and transcoding pipeline powered by Python and FFmpeg.*
* Automated batch ingestion, stream validation, and broadcast loudness normalization (EBU R128).
* Multi-worker execution scaling across CPU cores without saturating system I/O.
* **Stack:** Python 3, FFmpeg, Subprocess concurrency, Multiprocessing.

---

## Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/david-devops/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dabid.banegas@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jdabid)
[![YouTube](https://img.shields.io/badge/YouTube_%40capyzendev-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@capyzendev)

<p align="center">
  <i>Open to remote opportunities worldwide & international relocation</i>
</p>
