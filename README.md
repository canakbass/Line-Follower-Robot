# Çizgi İzleyen Robot

Dört dijital çizgi sensörü ve iki DC motorla siyah çizgiyi izleyen Arduino robotunun kodu.

## Nasıl çalışır

Kod, siyah çizgi üzerindeki sensörün `1`, açık zemindeki sensörün `0` verdiğini varsayar. Dört sensörün durumuna göre motor hızları (PWM, 0-255) seçilir:

| S1 S2 S3 S4 | Çizginin yeri | Sol motor | Sağ motor |
|---|---|---|---|
| 0 0 0 1 | En sağda | 255 | 0 |
| 0 0 1 1 | Sağda | 255 | 76 |
| 0 0 1 0 | Orta sağda | 255 | 153 |
| 0 1 1 0 | Ortada | 255 | 255 |
| 0 1 0 0 | Orta solda | 153 | 255 |
| 1 1 0 0 | Solda | 76 | 255 |
| 1 0 0 0 | En solda | 0 | 255 |
| Diğer hepsi | Çizgi yok ya da tanımsız desen | 0 | 0 |

Sensör değerleri 9600 baud ile seri porta da yazılır.

## Gerekli parçalar

- Arduino Uno ya da aynı pin düzenine sahip bir kart
- 4 adet dijital çıkışlı kızılötesi çizgi sensörü (ya da 4'lü sensör kartı)
- L298N türü (ENA/ENB ve IN1-IN4 girişli) çift motor sürücü
- 2 DC motor, tekerlekler, şasi ve motorlar için ayrı besleme

## Bağlantılar

| Arduino pini | Bağlanan uç |
|---|---|
| D2 | S1, en sol sensör |
| D3 | S2, orta sol sensör |
| D4 | S3, orta sağ sensör |
| D5 | S4, en sağ sensör |
| D11 (PWM) | Sürücü ENA, sol motor hızı |
| D10 | Sürücü IN1, sol motor |
| D9 | Sürücü IN2, sol motor |
| D6 (PWM) | Sürücü ENB, sağ motor hızı |
| D8 | Sürücü IN3, sağ motor |
| D7 | Sürücü IN4, sağ motor |

Arduino, sürücü ve motor beslemesinin GND uçları ortak olmalıdır. Sürücüde ENA/ENB jumper'ları takılıysa hız kontrolü için çıkarın.

## Yükleme

1. Arduino IDE, `.ino` dosyasının kendisiyle aynı adlı bir klasörde olmasını ister. `LineFollower.ino` dosyasını `LineFollower/` adlı bir klasöre koyup oradan açın.
2. Kart olarak Arduino Uno'yu ve doğru portu seçip yükleyin. Ek kütüphane gerekmez.
3. Seri Monitör'de (9600 baud) sensörleri çizgi üzerinde deneyin. Değerler ters geliyorsa sensörünüzün mantığı koddakinin tersidir. Motor ters dönüyorsa o motorun iki kablosunu yer değiştirin.

## Sınırlar

- Çizgi kaybolunca robot arama yapmaz, durur.
- Üç ya da dört sensör birden siyah görünce de (kavşak, dik dönüş) durur.
- Döngü yaklaşık 100 ms'de bir çalışır ve düz gidişte motorlar tam hızdadır. Dönüşlerde çizgi kaçıyorsa `delay(100)` değerini ya da hızları düşürün.
