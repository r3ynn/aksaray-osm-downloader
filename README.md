# Aksaray Atlası

Aksaray ilini ve sekiz ilçesini OpenStreetMap verisi üzerinde gösteren Türkçe bir harita. 3B görünümde pastel yapı renkleri, eğik kamera ve çizgisel yollar kullanılır. 2B görünümde kuş bakışı plana geçilir. Yer arama, katmanlar ve ilçe seçimi proje dosyalarını kullanır.

## Çalıştırma

```sh
npm ci
npm run dev
```

Tarayıcıda `http://localhost:3000` adresini açın. Paketler kurulduktan sonra harita, yazı tipleri ve arama dizini internet bağlantısı olmadan çalışır. Üretim çıktısı için `npm run build`, çıktıyı yerelde sınamak için `npm run preview` kullanın. `dist/` dizinini sunarken `.pmtiles` dosyası için HTTP byte-range isteklerinin `206 Partial Content` ile yanıtlandığından emin olun.

### Tek HTML dosyası

Haritayı yerel sunucu kurmadan açmak için tek HTML dosyası üretebilirsiniz. Bu dosya harita arşivini ve ham veriyi içerir. Dosyayı kaydedip tarayıcıda açın.

```sh
npm run build
python3 scripts/pack-offline.py --output aksaray-atlas.html
```

## Yerel veri

| Dosya | İçerik |
| --- | --- |
| `public/data/aksaray.osm.pbf` | OSM düğümleri, yolları, ilişkileri ve etiketleri. İl sınırını geçen nesnelerin kaynak geometrisini korumak için il dışındaki bağımlı üyeler de bulunabilir. |
| `public/data/aksaray.pmtiles` | İl sınırına kırpılmış, yakınlaştırmaya göre genelleştirilen vektör harita katmanları. |
| `public/data/search.json` | Adlandırılmış OSM öğelerinden çıkarılan yerel arama dizini. |
| `public/data/aksaray-boundary.geojson` | İl sınırı geometrisi. |
| `public/data/manifest.json` | Kaynak, veri tarihi, kapsam ve doğrulama sonuçları. |

Paketlenen veri 28 Aralık 2026 tarihli Geofabrik Türkiye anlık görüntüsünden alınmıştır. İl ve sekiz ilçe sınırının doğrudan ilişki üyeleri ile bütün OSM yol düğümleri doğrulanmıştır. Sınır OSM’nin [Aksaray il ilişkisi](https://www.openstreetmap.org/relation/154454) ile belirlenir. Ham arşiv, seçilen nesnelerin etiketlerini korur. Kaynak anlık görüntüde bulunmayan ülke dışındaki iç içe ilişki üyeleri doğrulama sayımında yer alır. Harita arşivi, görünüm için gereken öznitelikleri taşır. Yapı yüksekliği OSM’de yoksa kat sayısından veya yapı türünden tahmin edilir. Veri yüklenirken gösterilen temsili çizim, harita verisi yüklenince kapanır.

Yeni bir anlık görüntü ile güncellemek için [Geofabrik Türkiye](https://download.geofabrik.de/europe/turkey.html) sayfasından güncel `.osm.pbf` dosyasını indirin. Python ortamında OSM ve PMTiles sürücüleri bulunan GDAL bağlayıcılarının ve `PATH` üzerinde Osmium Tool’un hazır olması gerekir.

```sh
python3 scripts/prepare-osm.py /dosya/yolu/turkey-latest.osm.pbf
```

## Atıf ve lisans

© OpenStreetMap katkıda bulunanlar. OSM verisi Open Database License 1.0 kapsamında sunulur. [OpenStreetMap telif ve lisans bilgileri](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
