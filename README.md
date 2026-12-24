# Bluetooth Kontrollü ve Otonom RC Araba

Telefondan Bluetooth ile sürülebilen, otonom modda ise engellerden kendi kaçan dört motorlu araba.

## Özellikler
- **Manuel mod:** Araç telefon uygulamasından kontrol edilir.
- **Otonom mod:** Uygulamadaki özel tuşla açılıp kapatılır; sensörler mesafeyi ölçer ve araç engelden kaçar.

## Malzemeler
| Parça | Görevi |
|---|---|
| Arduino | Ana kontrol kartı |
| HC-05 Bluetooth modülü | Telefonla haberleşme |
| L298N motor sürücü | Motorları sürer |
| 4 adet DC motor | Hareket |
| 3 adet HC-SR04 | Ön, sol çapraz ve sağ çapraz mesafe ölçümü |
| 2 adet 18650 pil | Güç kaynağı |

## Çalışma mantığı
1. Arduino, HC-05 üzerinden telefondan gelen komutu okur.
2. Manuel modda komuta göre motorları yönlendirir.
3. Otonom modda üç sensörden mesafe alır.
4. Engel algılandığında yön değiştirerek yoluna devam eder.

## Geliştirme fikirleri
- Hız ayarı
- Daha akıllı yön seçme algoritması

## Fotoğraflar
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-24 at 22 51 12" src="https://github.com/user-attachments/assets/3158601b-786c-4f78-87a3-edcf6b2b4a69" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-24 at 22 51 12 (1)" src="https://github.com/user-attachments/assets/eae1cbb9-fbd1-4485-9251-078c3cfd07bc" />

## Video
https://github.com/user-attachments/assets/66e2af88-fa8b-4536-9d20-d1497ff01ae5


## Geliştirici
Emirhan Yeğenoğlu · [Web sitem](https://emirhanye.netlify.app/) · [GitHub](https://github.com/emos770)
