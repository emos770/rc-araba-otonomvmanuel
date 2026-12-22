# Bluetooth Kontrollü ve Otonom RC Araba

Telefondan Bluetooth ile sürülebilen, otonom modda engellerden kaçan araba.

## Malzemeler
- Arduino
- HC-05 Bluetooth modülü
- L298N motor sürücü
- 4 adet DC motor
- 3 adet HC-SR04 ultrasonik sensör (ön, sol çapraz, sağ çapraz)
- 2 adet 18650 pil

## Çalışma mantığı
- Manuel modda araç telefon uygulamasından kontrol edilir.
- Uygulamadaki özel tuş otonom modu açıp kapatır.
- Otonom modda sensörler mesafeyi ölçer ve araç engelden kaçar.
