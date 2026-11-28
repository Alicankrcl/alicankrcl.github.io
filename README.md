# Alican Karcılı — 3D Automotive Engineering & Interactive FEA / CFD Studio

![Alican Karcılı 3D Engineering Studio Preview](og-preview.png)

Interactive WebGL engineering portfolio and real-time browser-based solver built around real **CATIA V5** and **Generative Shape Design (GSD)** STL assemblies — requiring zero backend computation.

- **Live Portfolio:** https://alicankarcili.com.tr/
- **3D Engineering Studio:** https://alicankarcili.com.tr/studio.html
- **Rotax 912 ULS 720° FEA Solver:** https://alicankarcili.com.tr/studio.html?station=1
- **Audi R8 Virtual Wind Tunnel (CFD):** https://alicankarcili.com.tr/studio.html?station=2

## Key Engineering Highlights

- **Rotax 912 ULS Boxer-4 (720° 4-Stroke Cycle):**
  - 1-4-2-3 firing order (`0° / 180° / 360° / 540°`) synchronized to crank rotation, intake/exhaust valve lift, ignition spark, and combustion flame rendering.
  - Asymmetric combustion pressure & structural stress model peaking between `12°–15° ATDC` (`~350 MPa`), polytropic compression buildup (`540°–720°`), and localized Von-Mises stress concentration across piston pin bosses, connecting rod I-beam shanks, and active crankpin fillets using an ANSYS Jet/Rainbow lookup table (`#0011ff` -> `#ff1100`).
- **Audi R8 Virtual Wind Tunnel (CFD):**
  - Surface integral geometry (`A_f = 1.7606 m²`, `S_w = 17.0289 m²`) solved with Prandtl-Schlichting turbulent boundary-layer skin friction and aerodynamic drag (`C_d = 0.340`), live wind-speed sweep, and surface `C_p` visualization.

## Türkçe Özet

Gerçek **CATIA V5** ve **ANSYS Mechanical** modelleriyle tarayıcı içinde gerçek zamanlı çalışan 3B otomotiv mühendisliği ve kinematik/mukavemet simülasyon stüdyosu:

- **Rotax 912 ULS 720° FEA Çözücüsü:** 1-4-2-3 ateşleme sırasına bağlı lokal piston pim yuvası, biyel gövdesi ve krank muylusu Von-Mises gerilme dağılımı (0–350 MPa ANSYS Jet renk skalası).
- **Audi R8 Sanal Rüzgar Tüneli:** CATIA GSD kabuk geometrisi üzerinden Prandtl-Schlichting sınır tabaka sürükleme (`C_d = 0.340`) ve yüzey basınç dağılımı analizi.

## Tech Stack

`Three.js (WebGL)` • `CATIA V5 / GSD STL` • `ANSYS Von-Mises LUT` • `WebAudio Procedural Engine Synthesis` • `Responsive Vanilla HTML5 / CSS3 / JS`
