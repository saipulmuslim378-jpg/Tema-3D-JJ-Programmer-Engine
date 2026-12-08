# JJ 3D Motion Engine

Konsep dan prototipe kode *programmer-style* untuk mensimulasikan gerakan **JJ (Jedag-Jedug) 3 dimensi**—mencakup *beat impulse*, *camera shake*, *z-depth zoom*, dan *perspective projection*.

## Fitur Utama
* **BPM to Frame Converter:** Menghitung posisi *beat* dan *half-beat* berdasarkan BPM dan FPS.
* **3D Perspective Projection:** Memproyeksikan titik koordinat `(x, y, z)` ke layar 2D dengan efek kedalaman (*depth*).
* **Beat Shake & Zoom:** Memberikan hentakan (*impulse*) saat *beat* jatuh lalu meluruh halus (*decay*).

## Struktur File
* `jj_3d_engine.py` — Skrip kalkulasi *keyframe* JJ 3D dan proyeksi perspektif.
