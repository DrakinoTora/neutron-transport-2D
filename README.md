# MC-neutron-sim

Simulasi Monte Carlo transport neutron pada geometri 2D berlapis, memakai data penampang lintang yang bergantung energi (JEFF-4.0). Dibuat oleh Ahmad Zulkifli Mahfuz sebagai tugas mata kuliah Komputasi Nuklir (2025).

Video penjelasan: <https://youtu.be/-kWfaEu_GZU>

> **Penting:** hasil numerik saat ini belum benar secara fisika. Baca [Keterbatasan dan Masalah yang Diketahui](#keterbatasan-dan-masalah-yang-diketahui) sebelum memakai angkanya.

## Geometri

Susunan tiga lapis B – A – B. Ukuran pada arah z dianggap tak hingga.

```
 y
 45 ┌──────────────┬─────┬──────────────┐
    │      B       │  A  │      B       │
    │     Besi     │ Pb  │     Besi     │
  0 └──────────────┴─────┴──────────────┘
    0             45    60            105   x (cm)
```

| Parameter | Nilai |
| --- | --- |
| Material A (sumber) | Timbal, Pb-208 |
| Material B | Besi, Fe-56 |
| `a` (tebal A) | 15 cm |
| `b` (tebal tiap lapis B) | 45 cm |
| `c` (tinggi) | 45 cm |

## Model Simulasi

- **Sumber:** neutron lahir merata di material A.
- **Energi awal:** spektrum Watt, disampel dengan metode *rejection* pada rentang 0–15 MeV:

  $$p(E) = 0.453\ e^{-1.036E}\ \sinh\sqrt{2.29E} \qquad (E\ \text{dalam MeV})$$

- **Arah:** sudut acak seragam 0–2π pada bidang x–y.
- **Jarak tumbukan:** $d = -\ln R / \Sigma_t$
- **Batas material:** neutron dipindahkan ke bidang batas, lalu jarak disampel ulang dengan penampang material baru.
- **Hamburan:** peluang $\Sigma_s / \Sigma_t$, arah baru acak, dan energi diperbarui dengan

  $$\frac{E_2}{E_1} = \frac{(1+\alpha) + (1-\alpha)\cos\phi}{2}, \qquad \alpha = \left(\frac{A-1}{A+1}\right)^2$$

### Dua mode

| Mode | Pengaturan | Cara kerja |
| --- | --- | --- |
| Analog | `analog = True` | Tiap tumbukan berakhir dengan hamburan atau serapan |
| Non-analog | `analog = False` | *Implicit capture* (bobot neutron dikurangi) dengan *Russian roulette* (batas bobot 0,001, peluang mati 0,5). Pelacakan berhenti jika E < 0,025 eV |

Diagram alir lengkap ada di [`FlowChartMC.png`](FlowChartMC.png) (sumber: `FlowChartMC.vsdx`).

![Diagram alir](FlowChartMC.png)

## Isi Repositori

| File | Keterangan |
| --- | --- |
| `Tugas_Pengganti_UAS_519179.ipynb` | Notebook utama (tersimpan dengan 100 partikel, non-analog) |
| `Tugas_Pengganti_UAS_519179 _analog.ipynb` | Hasil 100.000 partikel, analog |
| `Tugas_Pengganti_UAS_519179 _nonanalog.ipynb` | Hasil 100.000 partikel, non-analog |
| `Tugas Pengganti UAS - 2025.pdf` | Deskripsi tugas |
| `FlowChartMC.png`, `FlowChartMC.vsdx` | Diagram alir |
| `<MAT>-<MT>.html` | Data penampang lintang |

## Data Penampang Lintang

Pustaka **JEFF-4.0**, berupa tabel energi (eV) terhadap penampang lintang **mikroskopik (barn)** dengan interpolasi linear.

Format nama file: `MAT-MT.html`, dengan `MT = 1` untuk total dan `MT = 2` untuk hamburan elastik.

| Nuklida | MAT | Total | Elastik | Energi maksimum | Dipakai |
| --- | --- | --- | --- | --- | --- |
| Be-9 | 425 | `425-1.html` | `425-2.html` | 20 MeV | Tidak |
| C-12 | 600 | `600-1.html` | `600-2.html` | 150 MeV | Tidak |
| Fe-56 | 2631 | `2631-1.html` | `2631-2.html` | 150 MeV | Ya (B) |
| Pb-208 | 8237 | `8237-1.html` | `8237-2.html` | 20 MeV | Ya (A) |

Energi minimum semua tabel adalah 1e-5 eV. Selisih total dan elastik diperlakukan sebagai serapan, termasuk reaksi lain seperti hamburan inelastik.

Catatan: di dalam kode, variabel `E_Al_*` dan `Sig_Al_*` sebenarnya berisi data **besi**, bukan aluminium.

## Cara Menjalankan

```bash
git clone https://github.com/DrakinoTora/MC-neutron-sim.git
cd MC-neutron-sim

python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy matplotlib pandas beautifulsoup4 jupyter

jupyter notebook Tugas_Pengganti_UAS_519179.ipynb
```

Jalankan semua sel secara berurutan dari folder repositori, karena file data dibaca dengan path relatif.

Pengaturan ada di sel simulasi:

```python
a = 15              # tebal Pb (cm)
b = 45              # tebal Fe (cm)
c = 45              # tinggi (cm)
partikel = 100      # jumlah neutron
analog = bool(0)    # 1 = analog, 0 = non-analog
```

Mulailah dengan jumlah partikel kecil. Pada hasil tersimpan, 100.000 partikel membutuhkan sekitar 45 menit (analog) dan 20 menit (non-analog). Waktunya bergantung pada komputer.

Untuk memakai Be atau C, mengganti file saja tidak cukup. Ubah juga kamus `material` di `extrac_data()`, nomor massa di `pos_particle()`, dan pemanggilan data di sel simulasi.

## Keluaran

- Fraksi neutron yang diserap di A dan B, serta yang lolos
- Histogram energi neutron sumber dan neutron yang lolos
- Jejak lintasan 50 neutron pertama (hijau: lolos, merah: diserap di A, kuning: diserap di B)

Definisi pada keluaran: "lolos dari material A" = transmisi + serapan di B. "Lolos dari material B" = semua neutron yang keluar dari susunan.

## Hasil Tersimpan

100.000 neutron. **Angka ini dihasilkan oleh kode dengan masalah di bawah**, jadi jangan dipakai sebagai acuan.

| Besaran (fraksi) | Analog | Non-analog |
| --- | --- | --- |
| Diserap di A | 0,538 | 0,170 |
| Diserap di B | 0,277 | 0,197 |
| Keluar dari susunan | 0,185 | 0,177 |
| **Total** | **1,000** | **0,544** |

## Keterbatasan dan Masalah yang Diketahui

### Memengaruhi hasil

1. **Penampang mikroskopik dipakai sebagai makroskopik.** Kode memakai nilai dalam barn langsung sebagai Σ (cm⁻¹). Seharusnya $\Sigma = N\sigma$, dengan $N = \rho N_A / A$. Dengan densitas pada deskripsi tugas, N ≈ 0,0847 (Fe) dan 0,0329 (Pb) atom/(barn·cm). Akibatnya jarak antar tumbukan jauh terlalu pendek.
2. **Bobot non-analog tidak kekal.** `w` dikalikan $P_s$ sebelum serapan dihitung. Fraksi serapan seharusnya dihitung dari bobot lama: `w_lama * (1 - P_scatter)`. Sisa bobot saat pelacakan berhenti karena batas energi juga tidak dicatat. Karena itu total fraksi non-analog tidak mendekati 1.
3. **Neutron dapat melompati lapisan A.** Jika satu langkah berpindah dari B kiri langsung ke B kanan, neutron dipindahkan ke batas kanan tanpa berinteraksi dengan timbal.

### Memengaruhi keluaran

4. **Histogram "lolos material B" selalu kosong.** `pass_material[0]` berupa teks, tetapi dibandingkan dengan angka `1` dan `3`.
5. **Jejak lintasan tidak memuat titik keluar.** Garis neutron yang lolos berhenti pada titik sebelumnya.
6. Pada diagram alir, konversi energi tertulis `10e6`. Kode memakai `1e6`, dan nilai pada kode yang benar.

### Penyederhanaan model

- Arah gerak hanya pada bidang x–y, bukan isotropik 3D.
- Sudut hamburan disampel seragam dan sekaligus dipakai sebagai arah baru.
- Hamburan inelastik, fisi, dan gerak termal inti tidak dimodelkan.
