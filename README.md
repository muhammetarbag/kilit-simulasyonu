# Kilit — maymuncuk simülasyonu

Çelik kapı ve araba kapısı kilitlerinin **kesitini** gösteren, maymuncukla pin set ederek açtığın bir tarayıcı oyunu. Tek sayfa: `index.html` ve yanındaki `three.min.js`; kurulum ve derleme yok.

**Oyna:** https://muhammetarbag.github.io/kilit-simulasyonu/ — masaüstünde klavye ve fare, telefonda dokunmatik.

![Kilit kesiti: pinler, yaylar, kesme çizgisi ve maymuncuk](screenshot.png)

Tapon, pin yuvaları, yaylar ve kesme çizgisi ayrı katmanlar hâlinde ekstrüde edilir. Maymuncuğun ucu taponun kanalında gezer, tansiyon anahtarı taponu kesme çizgisinin altında tutar. Bir pini set etmek, altına girip yukarı itmekle olur; pin ancak **kesme çizgisine tam oturduğunda** bağlanır ve sıradaki pin serbest kalır.

## Telefon

Yatay tut. Menüde **Oyna → kilit seç**, sonra maymuncuğu parmakla sürükle (ucu parmağının biraz üstünde durur), alttaki tansiyon çubuğunu çek, sağ alttaki **Sıfırla / İpucu / Duraklat** düğmelerini kullan. Telefonda `Esc` yok: **Duraklat** düğmesi durdurma ekranını açar, oradan **Devam / Ayarlar / Menü**. Dikey tutarsan oyun "telefonu yatay çevir" ekranında bekler.

![Telefon: dokunmatik kontroller](screenshot-phone.png)

## Menü ve ayarlar

Oyun ana menüde açılır: **Oyna** kilit seçme ekranına geçer, **Ayarlar** ve **Kontroller** yanında durur. Ayarlar hem menüden hem duraklatma ekranından açılır; hepsi tarayıcıda saklanır (`omarchy-game:kilit:*`).

| Ayar | Ne yapar |
| --- | --- |
| Ses düzeyi | Ana ses düzeyi, %0–100. Kaydırıcıyı oynatmak sessizi de kapatır |
| Sessiz | Tüm sesi keser. `M` tuşu ve bu düğme aynı değeri yazar |
| İpucu çizgisi | Sıradaki pini gösteren çizgi. `H` ile aynı |
| Ekran sarsıntısı | Set, overset ve açılış sarsıntısını kapatır |
| Sesi sına | Tek bir kısa ton çalar; ses duyulmuyorsa sorun burada belli olur |

![Telefon: ayarlar](screenshot-settings.png)

Tarayıcılar sekme arkaya alınınca ses bağlamını askıya alır ve eski sürümde oyun bir daha ses çıkarmıyordu. Artık her dokunuş/tuş ve sekmeye dönüş bağlamı geri açıyor; tüm ses tek bir ana kazanç düğümünden geçtiği için düzey ayarı da anında etkiliyor.

## Çalıştırma

`index.html`'i tarayıcıda aç, hepsi bu. Sunucu istersen:

```bash
python3 -m http.server 8000    # http://localhost:8000
```

## Kontroller

| Girdi | İşlev |
| --- | --- |
| Fare | Maymuncuğu gezdir, pinin altına sok |
| `←` `→` / `A` `D` | Maymuncuk sağa sola |
| `↑` `↓` / `W` `S` | Maymuncuk yukarı aşağı |
| `[` `]` / tekerlek | Tansiyonu azalt / artır |
| `R` | Pinleri sıfırla, tansiyon normale dönsün |
| `H` | İpucu çizgisini aç / kapat (tur sırasında da çalışır) |
| `Space` | Menüde oyna, sonuç ekranında sonraki kilit |
| `1` – `7` | Kilidi seç ve başla |
| `Esc` / `P` | Duraklat, devam, bir ekran geri |
| `Q` | Oyun listesine dön (tur sırasında da) |
| `M` | Sessiz aç / kapat |

## Kilitler

| # | Ad | Pin | Not |
| --- | --- | --- | --- |
| 1 | Alıştırma | 3 | Standart pinler, geniş tolerans, ipucu açık |
| 2 | Çelik kapı | 5 | Standart pinler |
| 3 | Altılı | 6 | Dar tolerans |
| 4 | Spoollu | 5 | 2 spool pin |
| 5 | Serratlı | 5 | 2 serrat + 1 spool |
| 6 | Yüksek güvenlik | 6 | Mantar + spool + serrat |
| 7 | Araba kapısı | 6 wafer | Dar kanal, disk tipi pul |

## Mekanik

- **Bağlanma sırası** her turda karışır. Aynı anda yalnızca sıradaki pin yukarıda kalır; ötekiler yayla geri düşer. Doğru sırayı tık seslerinden ve pinin direncinden bulursun.
- **Set penceresi**: pinin üstü kesme çizgisine `tol` kadar yaklaşınca set olur. Fazla itersen **overset** — pin yuvasına sıkışır, `R` ile sıfırlanır.
- **Spool / mantar**: pinin bel çizgisi kesme çizgisine gelince *sahte set* olur, tapon geri kaçar. Tansiyon `0.45` üstündeyken pin daha yukarı çıkmaz; `[` ile gevşetip gerçek seti yaparsın.
- **Serrat**: gövdesindeki üç çentik yükselirken tık sesi verir, gerçek set daha yukarıda.
- **Wafer**: pul, üst kenarı kesme çizgisine oturmadan dönmeyi bırakmaz; ortasındaki slot maymuncuğun oturduğu yuvadır.

## Omarchy Game Vibes

Oyun `~/Games/vibes/maymuncuk/` altında Game Vibes listesinde görünür (klasör adı `maymuncuk`, başlık `KİLİT`). Klasör adında **`i` harfi kullanma**: Omarchy launcher'ı adı `^[a-z0-9][a-z0-9-]*$` ile doğruluyor ve `tr_TR` yerelinde `[a-z]` aralığı `i`'yi kapsamadığı için oyun listeden düşüyor.

## Notlar

- `three.min.js` depoda: three.js 0.180.0, MIT lisansı, EffectComposer + UnrealBloomPass ile tek global `THREE` olarak paketlenmiş.
- Renkler tek bir `PALETTE`'ten türetilir ve CSS değişkenlerine yazılır; oyun açık ve koyu temada aynı kodla çalışır.
