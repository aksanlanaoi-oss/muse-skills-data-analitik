# Skill Muse — data-analitik (17 skill)

## Masalah yang diselesaikan

Skill data-analitik yang baik tersebar di banyak repo dengan format dan asumsi platform berbeda. Repo ini mengumpulkan 17 skill kelompok **data-analitik** yang berlisensi terbuka, sudah diseragamkan bahasanya untuk Muse (nama alat platform lain diganti tindakannya, path khusus diganti path umum), dan siap dipasang per folder.

## Isi kelompok

Data, statistik, visualisasi, dan pembelajaran mesin.

- [`analytics`](analytics/) — When the user wants to set up or audit analytics, or asks whether a metric or number is calculated right, what to track, or how to name events: tracking plans, 
- [`dashboard-builder`](dashboard-builder/) — Build monitoring dashboards that answer real operator questions for Grafana, SigNoz, and similar platforms. Use when turning metrics into a working dashboard in
- [`data-throughput-accelerator`](data-throughput-accelerator/) — Diagnose and accelerate large data movement — ingestion, backfill, export, ETL, warehouse loading, manifest catch-up, and table synchronization — by isolating t
- [`gateguard`](gateguard/) — PreToolUse fact-forcing gate that denies the first Edit/Write/Bash (including MultiEdit and NotebookEdit) attempt until the agent presents concrete facts (impor
- [`jakeschincariol-chatgpt-yt-retention`](jakeschincariol-chatgpt-yt-retention/) — Read a YouTube Studio audience-retention export and find where viewers actually leave, then say what to change. Use for \"why do people stop watching\", \"my re
- [`jakeschincariol-hunter-salary`](jakeschincariol-hunter-salary/) — Salary Negotiator. Benchmarks the role and scripts your counter-offer. Turns an offer into total compensation year by year (base, bonus target, equity with its 
- [`jakeschincariol-keyboard-gremlin`](jakeschincariol-keyboard-gremlin/) — Makes the smallest possible change — surgical edits, minimal diff, nothing touched that didn't need to be; invoke via /keyboard-gremlin when you want a precise 
- [`jakeschincariol-replica-recon`](jakeschincariol-replica-recon/) — Reverse-engineers any app into a recon map: screen inventory, user flows, component list, inferred data model and a feature matrix, from public pages, screensho
- [`jakeschincariol-seed-dataroom`](jakeschincariol-seed-dataroom/) — Data Room Builder. Assembles the data room investors ask for and tells you what is missing. Lays out the nine standard folders (01 Company, 02 Pitch deck, 03 Fi
- [`jakeschincariol-yt-retention`](jakeschincariol-yt-retention/) — Read a YouTube Studio audience-retention export and find where viewers actually leave, then say what to change. Use for \"why do people stop watching\", \"my re
- [`latency-critical-systems`](latency-critical-systems/) — Optimize and verify latency-sensitive systems — realtime dashboards, market data feeds, streaming agents, execution gateways, queues, and caches — by tracking p
- [`ml-adoption-playbook`](ml-adoption-playbook/) — End-to-end methodology for AI agents and software engineers to add machine learning algorithms to existing non-ML codebases. Covers problem framing, data readin
- [`mle-workflow`](mle-workflow/) — Production machine-learning engineering workflow for data contracts, reproducible training, model evaluation, deployment, monitoring, and rollback. Use when bui
- [`pm-skills-dummy-dataset`](pm-skills-dummy-dataset/) — Generate realistic dummy datasets for testing with customizable columns, constraints, and output formats (CSV, JSON, SQL, Python script). Use when creating test
- [`pm-skills-metrics-dashboard`](pm-skills-metrics-dashboard/) — Define and design a product metrics dashboard with key metrics, data sources, visualization types, and alert thresholds. Use when creating a metrics dashboard, 
- [`pytorch-patterns`](pytorch-patterns/) — PyTorch deep learning patterns and best practices for building robust, efficient, and reproducible training pipelines, model architectures, and data loading. Us
- [`redis-patterns`](redis-patterns/) — Redis data structure patterns, caching strategies, distributed locks, rate limiting, pub/sub, and connection management for production applications. Use when ad

## Cara kerja

Setiap skill adalah satu folder berisi `SKILL.md` (frontmatter `name`/`description` sebagai pemicu + instruksi), file pendukung bila ada, dan file lisensinya. Asisten membaca description untuk memutuskan kapan skill dipakai, lalu mengikuti instruksinya.

## Contoh nyata

Salin satu folder skill ke folder skill Muse kamu, lalu minta tugas sesuai description-nya — misalnya tugas khas kelompok ini — dan asisten akan mengikuti alur, daftar periksa, dan aturan keselamatan di dalam skill tersebut.

## Cara pasang

```bash
git clone https://github.com/aksanlanaoi-oss/muse-skills-data-analitik.git
cp -r muse-skills-data-analitik/<nama-skill> ~/workspace/custom-skills/
```

Pasang hanya skill yang kamu butuhkan, atau salin semuanya.

## Aturan keamanan

- Baca `SKILL.md` dan skrip pendukung sebelum menjalankan skill apa pun; skill bisa berisi skrip yang menjalankan kode di mesinmu.
- Skill di repo ini tidak membutuhkan API key berbayar untuk fungsi intinya; bila sebuah skill menyebut layanan luar, periksa dulu sebelum memberi kredensial apa pun.
- Jangan pernah menempelkan kata sandi, token, atau kunci API ke chat atau ke file skill.

## Atribusi dan lisensi

Skill di repo ini berasal dari beberapa sumber berlisensi terbuka dan **bukan** semuanya karya pemilik repo: ECC (MIT), anthropics/skills (Apache 2.0), NousResearch hermes-agent (MIT), phuryn/pm-skills (MIT, © Pawel Huryn), dan skill buatan sendiri pemilik repo (MIT, © 2027 aksanlanaoi-oss). Lisensi tiap skill ada di foldernya masing-masing dan berlaku untuk skill itu.

## Batas jujur

- Klasifikasi kelompok otomatis dari nama dan description; sesekali skill terasa lebih cocok di kelompok tetangga.
- Yang terverifikasi adalah format, lisensi, dan kebersihan dari data pribadi/rahasia — bukan setiap skill diuji satu per satu di semua lingkungan.
- Sebagian skill menyebut alat lokal yang mungkin perlu dipasang terpisah di mesinmu.
