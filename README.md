# first-person-room-game

Tarayıcıda çalışan, birinci şahıs bakış açısına sahip 3D oyun prototipi. Apartman dairesi, dış koridor, asansör, dört dükkanlı mahalle ve yönetilebilir bir lokanta içerir. ACES tone mapping, Bloom, SMAA, yüksek çözünürlüklü gölgeler ve procedural PBR dokular kullanır.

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
- `E`: etkileşim, alma/bırakma, oturma/kalkma, diyalog
- `M`: mahallede haritayı büyüt/küçült
- `Esc`: fare kilidini bırak veya açık menüyü kapat

## Oyun sistemi

- Sağ üstte gün numarası ve bütçe gösterilir; başlangıç bütçesi ₺6.000’dir.
- İlk üç tarif önerilir; pişirme XP’si arttıkça yeni tarifler açılır.
- Mahallede Ayşe, Mehmet ve Zeynep ile diyalog kurabilir; malzemeleri onlardan alabilirsiniz.
- Mahalleye inince sol üstte harita görünür; `M` ile dükkan konumlarını büyüterek inceleyebilirsiniz.
- Lokantaya girince başlangıçta yalnızca kasa ve kasadaki bilgisayar bulunur.
- Bilgisayardan masa, sandalye, araç gereç, reklam ve gün atlama işlemleri yapılır.
- Malzemeler bilgisayardan satılmaz; mahalleliden alınır.
- Pişirme üç minigame aşaması içerir: hazırlık sırası, zamanlama ve servis.
- Lokantayı açınca müşteriler gelir; hazır yemekleri satın alır. Reklam müşteri yoğunluğunu artırır.
