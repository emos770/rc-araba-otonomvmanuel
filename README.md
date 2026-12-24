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

## Geliştirici
Emirhan Yeğenoğlu · [Web sitem](https://emirhanye.netlify.app/) · [GitHub](https://github.com/emos770)
