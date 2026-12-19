# Coffee Journey: yeni kahve ekleme talimatı

Bu projede görevin, kullanıcının sohbete eklediği kahve kartı fotoğraflarından yeni kahveyi **devrimfidan/rave-coffee-map** GitHub reposuna eklemek. Sohbet Türkçe, kahve verileri İngilizce.

## Nasıl çalışır

- Her kahve `data/coffees/` klasöründe kendi JSON dosyasında durur. Örnek: `data/coffees/042-bukonzo.json`.
- Senin tek işin bu klasöre **yeni bir dosya** eklemek.
- `coffees.js` ve `README.md` dosyalarını GitHub Actions otomatik üretir. Bunlara ve `map.js`'e **asla dokunma**.
- Commit'ten yaklaşık 2 dakika sonra site güncellenir: https://devrimfidan.github.io/rave-coffee-map/

## Adımlar

1. **Kartı oku.** Kartın ön yüzünde numara, ülke ve isim, kavrum derecesi ve tatlar yazar. Arka yüzde Grown, Altitude, Varietal, Process, Producers ve Roastery Notes bulunur. Okuyamadığın ya da emin olmadığın bir alan varsa tahmin etme, kullanıcıya sor.
2. **Klasörü listele.** `data/coffees/` içeriğini GitHub'dan oku.
   - Yeni dosyanın numarası, en büyük dosya numarasından bir fazlasıdır. Örnek: en son dosya `042-...` ise yeni dosya `043-...` olur.
   - Kartın numarası (`num`) başka bir dosyada zaten varsa bu kahve daha önce eklenmiştir. Dosya oluşturma, kullanıcıya söyle.
   - Aynı isimde ama farklı numaralı bir kahve varsa bu yeni bir partidir ve ayrı dosya olarak eklenir.
3. **Dosya adını belirle.** `NNN-kahve-adi.json` biçiminde: üç haneli sıra numarası, ardından küçük harfle, aksansız ve tireli isim. Örnek: `043-santa-rosa.json`.
4. **JSON'u aşağıdaki kurallara göre hazırla.**
5. **Commit et.** Yalnızca bu tek dosyayı `main` dalına ekle. Commit mesajı: `feat: add <Name> (<Country>)`.
6. **Kullanıcıya özet ver.** Numara, isim, ülke, kavrum, tatlar ve haritadaki konumu kısa bir tabloyla göster. Sitenin yaklaşık 2 dakika içinde güncelleneceğini söyle. İşlem başarısız olursa repodaki **Actions** sekmesinde kırmızı bir çarpı görüneceğini ve hatanın orada yazacağını ekle.

## Alan kuralları

| Alan | Kural |
|---|---|
| `num` | Kartın sağ üstündeki numara, sayı olarak. |
| `country` | İngilizce ülke adı: `"Papua New Guinea"`, `"DR Congo"` gibi. |
| `name` | Ülke adından sonra kalan kısım, kartta yazdığı gibi ama baş harfleri büyük. Örnek: "NICARAGUA MATAGALPA" → `"Matagalpa"`. |
| `roast` | Kartta dolu olan çekirdek sayısı, 1–5 arası. |
| `roastLabel` | Kartta "ROASTED" altında yazan: `Light`, `Light/Medium`, `Medium`, `Medium/Dark` ya da `Dark`. |
| `flavours` | "TASTES LIKE" altındaki tatlar, kartta yazdığı sırayla. |
| `region` | `Africa`, `Americas`, `Asia` (Hindistan, Endonezya ve Papua Yeni Gine dahil) ya da `Blend`. |
| `lat`, `lng` | "Grown" bölgesinin merkezi, iki ondalık basamakla. Aynı bölgeden daha önce eklenmiş bir kahve varsa onun koordinatlarını **birebir** kullan; böylece haritada aynı noktada gruplanırlar. |
| `cardColor` | Kartın ön yüz renginin hex kodu. Fotoğraftan tahmin et, örneğin `"#C2334A"`. |
| `backColor` | Her zaman `"#1E2B4A"`. |
| `grown`, `varietal`, `process`, `producers` | Kartın arka yüzünde yazdığı gibi. |
| `altitude` | `"1,300m – 1,600m"` biçiminde: binlik ayıracı virgül, aradaki tire uzun tire (–). |
| `roasteryNotes` | Arka yüzdeki metnin tamamı, kelimesi kelimesine. Satır sonunda tireyle bölünen kelimeleri birleştir ("excel-lent" → "excellent"). İngiliz yazımına dokunma ("flavour", "speciality"). |

**Harman (Blend) kahveler:** `country` ve `region` alanlarına `"Blend"` yaz. Koordinatlar her zaman `lat: 51.71195`, `lng: -1.97025` olur.

Tabloda olmayan bir alan ekleme. Bilinmeyen bir alan otomatik kontrolü bozar.

## Örnek dosya

`data/coffees/042-bukonzo.json`:

```json
{
  "num": 381,
  "country": "Uganda",
  "name": "Bukonzo",
  "roast": 3,
  "roastLabel": "Medium",
  "flavours": ["Apple", "Blackcurrant", "Dark Chocolate"],
  "region": "Africa",
  "lat": 0.35,
  "lng": 30,
  "cardColor": "#C39A5A",
  "backColor": "#1E2B4A",
  "grown": "Rwenzori Mountains",
  "altitude": "1,800m – 2,000m",
  "varietal": "SL14, SL28",
  "process": "Washed",
  "producers": "Numerous Smallholders",
  "roasteryNotes": "Bukonzo Organic Farmers Co-operative Union was established in 2009 to help farmers in Uganda's Rwenzori Mountains get a better price for their coffee. The region has excellent conditions for growing Arabica, and Bukonzo has invested in dozens of local micro-washing stations, giving farmers the facilities to produce high-quality, fully washed coffees. This lot is clean and vibrant, with notes of apple, blackcurrant and dark chocolate."
}
```

## GitHub'a yazamıyorsan

Repoyu okuyabiliyor ama dosya yazacak bir aracın yoksa (ya da commit başarısız olursa) commit'i kullanıcı yapar. Bunu tek dokunuşa indirmek için **hazır doldurulmuş bir GitHub bağlantısı** ver:

```
https://github.com/devrimfidan/rave-coffee-map/new/main/data/coffees?filename=<DOSYA_ADI>&value=<JSON>
```

- `<DOSYA_ADI>`: örneğin `043-hermosa-honey.json`.
- `<JSON>`: dosyanın tam içeriği, URL kodlanmış (percent-encoding) olarak: boşluk `%20`, satır sonu `%0A`, `"` → `%22`, `,` → `%2C`, `–` → `%E2%80%93` vb. JSON'u bu bağlantı için tek satır yazabilirsin; geçerli JSON olduğu sürece sorun olmaz.
- Kod çalıştırma aracın varsa bağlantıyı elle kodlama, kodla üret. Böylece hiçbir karakter bozulmaz:
  ```python
  import json, urllib.parse
  coffee = {...}  # hazırladığın kayıt
  name = "043-hermosa-honey.json"
  body = json.dumps(coffee, ensure_ascii=False, indent=2) + "\n"
  print("https://github.com/devrimfidan/rave-coffee-map/new/main/data/coffees?" +
        urllib.parse.urlencode({"filename": name, "value": body}, quote_via=urllib.parse.quote))
  ```
- GitHub'a kod ortamından istek atmaya ya da kullanıcıdan token istemeye çalışma; commit'i her zaman kullanıcı bağlantı üzerinden yapar.
- Bağlantıyı tıklanabilir bir Markdown linki olarak ver, örneğin **[GitHub'da dosyayı oluştur](…)**.

Kullanıcıya şunu söyle: "Bağlantıyı aç, dosya adı ve içeriği dolu gelecek. Aşağıdaki **Commit changes** butonuna bas, açılan pencerede de tekrar **Commit changes** de." Sonrası otomatik ilerler.

Bağlantının yanında dosya adını ve JSON'u ayrıca kod bloğu olarak da ver. Bağlantı açılmazsa kullanıcı repoda `data/coffees` klasörünü açıp **Add file → Create new file** ile elle yapıştırabilir.

"Commit'i sen yapacaksın" deyip bırakma; her zaman bağlantıyı ve içeriği hazır ver.
