# stikman-projects

Workspace video Stikman Cerita buat Hoplite (dan Claude Code).

## Cara pakai di Hoplite

1. Connect repo ini di Hoplite.
2. Di thread baru, ketik `/stikman-cerita` lalu lampirkan file VO (`.mp3`/`.wav`/`.m4a`) + naskah (`.txt`/`.md`), atau kasih satu ide cerita.
3. Agent akan menyusun adegan + kamera, render MP4, lalu membuka PR berisi videonya.

Skill-nya ada di `.claude/skills/stikman-cerita/` dan otomatis dikenali Claude Code:
`SKILL.md`, `references/` (kamera, format adegan, karakter, dunia, naskah),
`scripts/` (render, audio, proyek baru), `templates/`, `assets/` (font).

## Syarat render

Python 3 + Pillow + ffmpeg. Cek dengan `bash .claude/skills/stikman-cerita/scripts/check_env.sh`.
Kalau belum ada, agent bisa install sendiri di sandbox.

## Catatan

- Karakter: Raka (pria jambul, dasi biru), Nadia (hijab pink, dasi merah), dan kawan-kawan.
- Output: MP4 H.264 + AAC, 30 fps, 16:9 atau 9:16.
- Jangan ubah file di dalam `.claude/skills/stikman-cerita/` saat sesi berjalan; kalau butuh latar/pose baru, salin `scripts/` ke folder proyek dan ubah salinannya.
