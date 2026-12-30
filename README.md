<div align="center">

# Physical Distance Car

Mobil robot 4 roda berbasis Arduino yang bergerak berdasarkan jarak objek di depannya, dengan sensor ultrasonik dan dua sensor inframerah.

<img src="assets/ilustrasi.svg" alt="Ilustrasi mobil dari atas dengan zona jarak sensor ultrasonik" width="100%">

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

[Cara kerja](#cara-kerja) · [Komponen](#komponen) · [Wiring](#wiring) · [Instalasi](#instalasi) · [Konfigurasi](#konfigurasi)

</div>

## Cara kerja

Di setiap siklus, mobil membaca ketiga sensor lalu menjalankan kondisi pertama yang cocok:

```mermaid
flowchart TD
    A[Baca sensor ultrasonik dan IR] --> B{Jarak 6-19 cm?}
    B -- Ya --> C[Maju]
    B -- Tidak --> D{IR kanan LOW, IR kiri HIGH?}
    D -- Ya --> E[Belok kiri 0,5 detik]
    D -- Tidak --> F{IR kanan HIGH, IR kiri LOW?}
    F -- Ya --> G[Belok kanan 0,5 detik]
    F -- Tidak --> H{Jarak di atas 20 cm?}
    H -- Ya --> I[Berhenti 1 detik]
    H -- Tidak --> J[Lanjutkan gerakan terakhir]
```

Untuk berbelok, roda kanan dan kiri diputar berlawanan arah sehingga mobil berputar di tempat.

> [!WARNING]
> Pada jarak 0-5 cm atau tepat 20 cm, mobil meneruskan gerakan terakhirnya. NewPing juga mengembalikan `0` saat tidak ada pantulan. Uji dengan roda terangkat terlebih dahulu.

## Komponen

| Komponen | Jumlah | Keterangan |
| --- | :---: | --- |
| Arduino Uno atau yang kompatibel | 1 | Memakai pin D2-D12 dan A0-A3 |
| Sensor ultrasonik (mis. HC-SR04) | 1 | Mengukur jarak depan |
| Sensor inframerah, output digital | 2 | Sisi kanan dan kiri |
| Motor DC dan roda | 4 | Depan dan belakang |
| Driver motor H-bridge (mis. L298N) | 2 | Satu driver untuk dua motor |
| Motor servo | 1 | Terpasang di D12, belum digerakkan oleh program |
| Baterai dan sasis | 1 set | Sesuaikan dengan tegangan motor |

## Wiring

<img src="assets/wiring.svg" alt="Diagram wiring Arduino, sensor, servo, driver, dan motor" width="100%">

**Motor**

| Motor | Pin maju | Pin mundur |
| --- | :---: | :---: |
| Depan kanan | D9 | D8 |
| Depan kiri | D7 | D6 |
| Belakang kanan | D5 | D4 |
| Belakang kiri | D3 | D2 |

**Kecepatan, sensor, dan servo**

| Fungsi | Pin |
| --- | :---: |
| Kecepatan (enable) sisi kanan | D10 |
| Kecepatan (enable) sisi kiri | D11 |
| Ultrasonik TRIG | A0 |
| Ultrasonik ECHO | A1 |
| IR kanan | A2 |
| IR kiri | A3 |
| Sinyal servo | D12 |

Hubungkan GND Arduino, driver motor, dan baterai menjadi satu.

## Instalasi

1. Clone repository:

   ```bash
   git clone https://github.com/RifqiArchery/phisikal-distance-car-arduino.git
   ```

2. Buka `phisikal distance.ino` di Arduino IDE. Jika IDE menawarkan untuk memindahkan file ke folder baru, pilih **OK**.
3. Pasang library **NewPing** dan **Servo** lewat Library Manager.
4. Pilih board dan port, lalu klik **Upload**.
5. Buka Serial Monitor pada **9600 baud** untuk melihat nilai `jarak`, `kanan`, dan `kiri`.

## Konfigurasi

| Yang diubah | Lokasi di kode | Nilai awal |
| --- | --- | :---: |
| Rentang jarak untuk maju | `(jarak > 5) && (jarak < 20)` | 6-19 cm |
| Batas jarak untuk berhenti | `jarak > 20` | 20 cm |
| Jangkauan maksimum sensor | `maximum_distance` | 300 cm |
| Kecepatan motor | `analogWrite(kn, 255)` dan `analogWrite(kr, 255)` | 255 |
| Durasi belok | `delay(500)` | 500 ms |

> [!NOTE]
> Di Arduino Uno, library Servo menonaktifkan PWM pada D9 dan D10. Kecepatan sisi kanan (D10) baru bisa diatur jika servo tidak dipakai atau pin enable dipindahkan ke pin PWM lain.
