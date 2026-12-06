# video-drone

Skill Claude untuk edit video drone cara editor profesional. Mula dengan skill `drone-edit-pro` (`.claude/skills/drone-edit-pro/SKILL.md`).

| Skill | Fungsi |
|---|---|
| `drone-edit-pro` | Aliran kerja penuh (induk) |
| `drone-footage-prep` | Backup, proxy, metadata, cull |
| `drone-stabilize-and-fix` | Horizon, stabil, jello, flicker, noise, speed ramp |
| `drone-color-grading` | D-Log/D-Log M/HLG → Rec.709, matching, look |
| `drone-cinematic-storytelling` | Jenis shot, struktur, cut ikut beat |
| `drone-sound-design` | Muzik, ambien, SFX, -14 LUFS |
| `drone-export-delivery` | Eksport YouTube/Reels/TikTok, reframe 9:16, QC |
| `drone-free-footage` | Footage drone percuma: stok + prompt AI (Flow/Kling/Wan) |

Semua skill guna alat **percuma** (ffmpeg, DaVinci Resolve versi percuma, Gyroflow). Tiada API key diperlukan.

Checklist: `.claude/templates/video/drone-edit-checklist.md`. Repo ini juga ada set skill penuh Pekaya (lihat `.claude/skills/INDEX.md`).
