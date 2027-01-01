# GTA(li): GT for ALI
> learning game technics

**Bruder, mach klar**

![GTA 6 ALI](gtaali.jpeg)

[Deutsch](README.md) | [English](README.en.md) | [Türkçe](#türkçe)

> Patron Mehmet: „Bana borcun var lan!“ Mavi 5 serisi geliyor.

Başlangıç: Tarayıcıda `docs/index.html` dosyasını açın (sürüm 2). Birinci sürümün kutu hali `docs/version-1-block.html` dosyasındadır. İkinci sürüm three.js için internete ihtiyaç duymaz çünkü three.js dosyanın içindedir. Araban modeli `docs/models/player-sedan.glb` dosyasından yükler. Model bir sunucu üzerinden yüklenir. GitHub Pages üzerinde bu ek ayar olmadan çalışır. Yerelde `docs` klasöründe `python3 -m http.server 8000` gibi küçük bir sunucu başlatın ve sonra `http://localhost:8000` adresini açın. Dosya yoksa veya yüklenemezse kodla yapılan araba görünür kalır. Birinci sürüm three.js dosyasını internetten yükler ve internet gerektirir.

| Tuş | İşlem |
|---|---|
| ↑ ↓ ← → / WASD | Sür |
| E | İn, bin, çal, konuş |
| Space | Sert fren |
| L | Farları aç veya kapat |
| V | Kamerayı değiştir |
| R | Arabayı en yakın yola koy |
| P | Duraklat |
| H | Korna |
| M | Ses aç veya kapat |
| Touch | Düğmeler |

## Türkçe

Bu küçük oyun öğrenmek için hazırlanmış bir tanıtım projesidir.

Tarayıcıda 3D mini oyun: Cebinde 38,21 €, eski bir 3 serisiyle döner dağıtıyorsun.

- Döneri almak ve teslim etmek için dur.
- Arabadan in, yürü, başkalarının arabasını çal (polis çağrılır).
- Mehmet’in mavi 5 serisini çalmak 100 € tutar.
- Teyzenin ya da amcanın camı önünde beklersen polis çağırırlar (20 € ceza).
- Birine çarparsan yol kapanır, ikincisinde polis peşine düşer.
- Eksiye düşersen Mehmet’in kardeşleri mavi 5 serisiyle gelir. Yakalanırsan oyun biter.
- Annen ararsa: ekmek al. Hemen.
- Nazar boncuğu saygı, çay turbo verir. Saygı 0 olursa oyun biter.
- Şehirden kuzeye, doğuya, batıya ve güneye ormanın içinden yollar gider. Her yolun sonunda yine orman vardır.
- Polis barikatı artık daha uzun durur. Polis içinden geçmek yerine etrafından dolaşır.
- Yaya olarak E tuşu ile yayalarla, döner ustasıyla ve fırıncıyla konuşabilirsin.
- Space sert fren yapar. L farı açar veya kapatır. V normal kamera, spor kamerası ve geniş kamera arasında geçiş yapar. R arabayı en yakın yola koyar. P oyunu duraklatır.
- Murat tamirhanesinde giriş yolundan garaja girip işaretli servis yerine park edersin. Orada bir panel açılır: Tamir 20 €, motor ayarı 60 €, boya 15 €. Sert çarpışmalar arabaya zarar verir ve en yüksek hızı düşürür. Motor ayarı en yüksek hızı artırır. Yüzde 40 altında kaput tüter. Her arabanın kendi durumu vardır. Yüzde 0 olduğunda motor artık çalışmaz.
- On dört araba şehirde karşı trafik olarak sürer. Birbirlerinin arkasında ve senin önünde fren yaparlar ve artık içlerinden geçemezsin. Park halindeki arabalar ve trafikteki arabalar seninkine benzer, ama modifiyeli değildir. Küçük haritada polis ve Mehmet'in kardeşleri artık nokta olarak görünmez. Bu yüzden yola kendin dikkat etmelisin.
- Bazı teslimatlar şehrin güneyindeki köye gider. Oraya giden yol ormanın içinden geçer. Bu yolculuklar üç kat öder. Şehirdeki çok uzun yolculuklar iki kat öder.
- Vardiya sadece beklediğin için bitmez. Süre bitince, saygı sıfır olunca, Mehmet'in kardeşleri seni yakalarsa veya 500 euroya ulaşırsan biter.

Oyun içi dil: Almanca-Türkçe veya İngilizce-Türkçe.

### Sürümler

Birinci sürümü tamamen Claude AI ile yazdım. Bunu grafikte görebilirsiniz. Şehir kutulardan oluşur ve insanlar da kutulardan yapılmıştır. Kurallar zaten hazırdı.

İkinci sürüm daha sonra Arena içinde bir yapay zeka ile iyileştirildi. Birinci sürümdeki kurallar aynı kaldı. Dokular, gölgeler, ışık ve şekiller değişti. Polis arabası ve mavi 5 serisi tek bir fonksiyonla yapılır. Araban bir GLB dosyasından bir model yükler. Yüklemeden sonra park halindeki arabalar ve karşı trafikteki arabalar kendi renklerinde aynı gövdeyi alır, ama modifiye olmaz. Model koyu renge boyanır ve arkasına Türk plakası gelir. Model yüklenmezse derin jantlı, ön dudaklı ve arkada küçük spoilerlı yerleşik araba görünür kalır. Mehmet'in kardeşleri modifiye edilmiş mavi bir 5 serisi sürer. Şehrin çevresinde önünde çalılardan bir sıra olan bir orman vardır. Bu ormanda köknar ağaçları ve yuvarlak ağaçlar bulunur. Şehrin kenarı artık görünür. Güneye giden yol ormanın içinden dümdüz geçer ve sekiz evli küçük bir köye varır. Sonda dikdörtgen bir meydan ve kenarında bir çeşme vardır. Kuzeye, doğuya ve batıya da ormanın içinden yollar ikinci bir köy modülüne gider. Doğu köyü diğerlerinden daha uzakta durur. Bu modül bir kez yapılmış, sonra döndürülmüş ve klonlanmıştır. Bir giriş yolu, 90 derecelik bir viraj, bir köy sokağı, evler ve çeşmeli küçük bir meydan vardır. Teslimatlar orada devam eder ve üç kat öder. Şehir küçük bir açık dünyaya dönüşür.

### Ekran görüntüleri

![GLB modelli oyuncu arabası](screenshots/player-car.png)
![Tamirhane paneli](screenshots/workshop-panel.png)
![Güneydeki köy](screenshots/village.png)
![Orman yolu](screenshots/forest-road.png)
![Doğu köyüne orman yolu](screenshots/forest-east.png)
![Doğudaki köye viraj](screenshots/curve-village.png)
![Karşı trafik](screenshots/traffic.png)

### Oyun nasıl yapılmıştır

Bütün oyun tek bir HTML dosyasındadır. Kurulum yoktur ve build adımı yoktur. Şehir dört çarpı dört mahalleden oluşan bir ızgaradır. Evlerin listesi çarpışma için kullanılır. Merkezi bir fonksiyon arabayı ve yürüyen kişiyi hareket ettirir. Teslimatı, polisi, Mehmet’in kardeşlerini ve annenin telefonunu kontrol eder. Ses kod ile üretilir. Ses dosyası yoktur.

## Lisans

Kod MIT Lisansı altındadır. Tam metin için LICENSE dosyasına bakınız. Oyundaki araba modeli Mint tarafından hazırlanmış bir CC0 modelidir. three.js gömülüdür ve MIT Lisansı altındadır.

Birinci sürümü Claude AI ile yazdım. İkinci sürümü Arena içinde bir yapay zeka ile iyileştirdim.
