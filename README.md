# first-person-room-game

Tarayıcıda çalışan, birinci şahıs bakış açısına sahip tek odalı 3D oyun prototipi. Yüksek kaliteli PBR malzemeler, yumuşak gölgeler, dokulu zemin ve Procedural görseller içerir.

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
- Masa lambasını ve tavan ışığını açma/kapatma
- Kitabı açma/kapatma
- Kahve, anahtar ve kumandayı alma/bırakma
- Radyoyu açma/kapatma
- Kapıyı deneme
