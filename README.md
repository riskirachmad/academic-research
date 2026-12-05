# Academic Research — versi FreeMilk

Skill ini membuat alur kerja **Academic Research Skills (ARS)** bisa dipakai di dalam chat FreeMilk:
riset → tulis paper → peer review → revisi → finalisasi, dengan manusia yang memutuskan di setiap tahap.

## Kenapa perlu dibuat ulang

ARS aslinya adalah *plugin Claude Code*: `/plugin marketplace add …`, slash command (`/ars-plan`),
subagent (panel 13 agen riset, 12 agen penulisan, 7 agen reviewer), hooks penjaga, dan skrip Python
untuk verifikasi sitasi. Di app ini tidak ada shell, tidak ada slash command, dan tidak ada subagent —
yang ada adalah instruksi skill yang saya jalankan sendiri, tool file, git, browser, dan `web_fetch`.

Jadi metodenya dipertahankan, mesinnya diganti:

| Asli (Claude Code) | Di sini |
|---|---|
| subagent paralel | peran dijalankan **berurutan** dalam satu percakapan, dengan header `### Seat: …` |
| `/ars-*` | permintaan biasa; skill memilih mode sendiri |
| hooks & skrip | disiplin cakupan tulisan + cek manual sesuai `references/integrity.md` |
| Pandoc / tectonic → DOCX / PDF | Markdown saja; DOCX/PDF lewat GitHub Actions atau komputer sendiri |
| Semantic Scholar API key | Crossref / OpenAlex / arXiv lewat `web_fetch` (publik) |

## Isinya

```
.claude/skills/academic-research/
├── SKILL.md               # alur 10 tahap, checkpoint, gate integritas
└── references/
    ├── research.md        # mode riset, Socratic, systematic review, fact-check
    ├── writing.md         # struktur paper, Style Calibration, Writing Quality Check
    ├── review.md          # panel 6 seat, Devil's Advocate, matriks re-review
    ├── citations.md       # APA/Chicago/MLA/IEEE/Vancouver + prosedur verifikasi sitasi
    └── integrity.md       # gate stage 2.5 & 4.5, 7 failure mode, provenance eksperimen
```

## Cara pakai

Skill ini aktif otomatis di chat dalam project ini (dari folder `.claude/skills/`). Cukup minta:

- **"Bikin paper tentang …"** → pipeline penuh: pertanyaan riset → blueprint → outline → draft →
  gate integritas → review → revisi → final.
- **"Riset dulu topik …"** → mode riset (bisa Socratic kalau kamu masih mencari pertanyaan).
- **"Review paper ini"** → panel review; kirim file atau tempel isinya.
- **"Cek sitasi di daftar ini"** → tiap referensi dicek ke Crossref/OpenAlex/arXiv, plus cek klaimnya.
- **"Format ke APA / IEEE"** → konversi daftar pustaka dan sitasi dalam teks.
- **"Balas komentar reviewer"** → letter point-by-point + rencana revisi.
- **"Systematic review tentang …"** → protokol, screening, alur PRISMA 2020.

Kalau kamu minta satu bagian saja (misal abstrak), yang dikerjakan hanya itu — bukan seluruh pipeline.

## Pakai di semua chat (global)

Skill di folder `.claude/skills/` hanya hidup di project ini. Supaya tersedia di **semua chat**,
seperti `motlab` dan `antislop`, dia harus dipasang sebagai skill akun:

1. Buka tab **Integrations** → **Skills** → **Import from GitHub** (kalau app menampilkan tombol
   Add Skill, pilih itu).
2. Tempel `https://github.com/riskirachmad/academic-research` → **Preview** → **Import**.
3. Setelah itu skill ini muncul di setiap chat di app ini. Di **Project Details** kamu bisa
   mematikannya untuk satu project tertentu kalau di sana tidak dipakai.

Repo GitHub-nya sudah disiapkan: `.claude-plugin/marketplace.json` menunjuk ke skill ini, jadi
importer tahu `SKILL.md` mana yang harus dibaca (`.claude/skills/academic-research/SKILL.md`).

## Batasan yang perlu kamu tahu

- **Tidak ada DOCX/PDF** yang dihasilkan di sini. Hasilnya Markdown; konversi bisa lewat GitHub
  Actions di repo project ini atau di komputermu (Pandoc / tectonic).
- **Satu model, banyak peran.** Panel review di sini adalah saya yang berperan bergantian, bukan tiga
  reviewer independen. Semua review ditandai `NOT_CALIBRATED` dan hanya alat bantu keputusan.
- **Gate integritas tidak membuktikan** eksperimen benar-benar dijalankan atau data asli; ia memeriksa
  konsistensi antara yang ditulis dan yang kamu nyatakan.
- **Verifikasi sitasi bergantung jaringan.** Kalau lookup gagal, hasilnya `UNVERIFIABLE_OFFLINE`, bukan
  "terverifikasi" dan bukan "palsu".

## Lisensi & atribusi

Diadaptasi dari **Academic Research Skills (ARS) v3.24.5** oleh Cheng-I Wu —
https://github.com/Imbad0202/academic-research-skills — lisensi **CC BY-NC 4.0**
(penggunaan non-komersial, atribusi wajib). Teks asli tidak disalin; alur kerjanya diadaptasi
untuk FreeMilk. Detail di [NOTICE.md](NOTICE.md).

Versi asli bisa dipakai penuh di Claude Code:

```
/plugin marketplace add Imbad0202/academic-research-skills
/plugin install academic-research-skills
```
