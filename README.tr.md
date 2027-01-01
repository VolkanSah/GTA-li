# GTA(li): GT for ALI
> learning game technics

**Bruder, mach klar**

![GTA 6 ALI](gtaali.jpeg)

[Deutsch](README.md) | [English](README.en.md) | [Türkçe](#türkçe)

> Patron Mehmet: „Bana borcun var lan!“ Mavi 5 serisi geliyor.

Başlangıç: Tarayıcıda `docs/index.html` dosyasını açın (sürüm 2). Birinci sürümün kutu hali `docs/version-1-block.html` dosyasındadır. İkinci sürüm three.js için internete ihtiyaç duymaz çünkü three.js dosyanın içindedir. Birinci sürüm three.js dosyasını internetten yükler ve internet gerektirir.

| Tuş | İşlem |
|---|---|
| ↑ ↓ ← → / WASD | Sür |
| E | İn, bin, çal |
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
- Şehrin kenarında yol ormanda biter. Ötesi yoktur.
- Polis barikatı artık daha uzun durur. Polis içinden geçmek yerine etrafından dolaşır.

Oyun içi dil: Almanca-Türkçe veya İngilizce-Türkçe.

### Sürümler

Birinci sürümü tamamen Claude AI ile yazdım. Bunu grafikte görebilirsiniz. Şehir kutulardan oluşur ve insanlar da kutulardan yapılmıştır. Kurallar zaten hazırdı.

İkinci sürüm daha sonra Arena içinde bir yapay zeka ile iyileştirildi. Birinci sürümdeki kurallar aynı kaldı. Dokular, gölgeler, ışık ve şekiller değişti. Bütün arabalar artık tek bir fonksiyonla yapılır. Şehrin çevresinde önünde çalılardan bir sıra olan bir orman vardır. Bu ormanda köknar ağaçları ve yuvarlak ağaçlar bulunur. Şehrin kenarı artık görünür.

### Oyun nasıl yapılmıştır

Bütün oyun tek bir HTML dosyasındadır. Kurulum yoktur ve build adımı yoktur. Şehir dört çarpı dört mahalleden oluşan bir ızgaradır. Evlerin listesi çarpışma için kullanılır. Merkezi bir fonksiyon arabayı ve yürüyen kişiyi hareket ettirir. Teslimatı, polisi, Mehmet’in kardeşlerini ve annenin telefonunu kontrol eder. Ses kod ile üretilir. Ses dosyası yoktur.

## Lisans

Kod MIT Lisansı altındadır. Tam metin için LICENSE dosyasına bakınız.

Birinci sürümü Claude AI ile yazdım. İkinci sürümü Arena içinde bir yapay zeka ile iyileştirdim.
