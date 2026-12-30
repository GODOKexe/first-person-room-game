# first-person-room-game

Tarayıcıda çalışan, birinci şahıs bakış açısına sahip 3D oyun prototipi. Oda, dış koridor, asansör ve alt kattaki mahalle alanını içerir. PBR malzemeler, yumuşak gölgeler ve Procedural görseller kullanılır.

## Çalıştırma

Derleme adımı yoktur. `index.html` tek dosyalık ve bağımsız oyun sürümüdür. Three.js CDN üzerinden yüklendiği için internet bağlantısı gerekir.

Önerilen yerel sunucu ile:

```bash
python3 -m http.server 8000
```

Ardından `http://localhost:8000` adresini açın.

## Kontroller

- `WASD` veya ok tuşları: hareket
- Fare: bakış
- `Shift`: hızlı yürüyüş
- `E`: etkileşim, alma/bırakma, oturma/kalkma
- `Esc`: fare kilidini bırak

## Etkileşimler

- Sandalyeye oturup kalkma
- Masa lambasını, tavan ışığını ve masa bilgisayarını açma/kapatma
- Kitabı açma/kapatma
- Kahve, anahtar ve kumandayı alma/bırakma
- Radyoyu açma/kapatma
- Masadaki anahtarı alıp kapıya giderek `E` ile kapıyı açma
- Kapı açıkken dış koridora yürüyerek çıkma
- Dış koridordaki asansörle aşağı inme
- Alt kattaki mahallede dolaşma ve asansörle yukarı çıkma
