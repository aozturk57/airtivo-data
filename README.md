# Airtivo veri dosyaları

Airtivo TV uygulamasının indirdiği açık veri dosyaları. Uygulama kodu burada değil.

## Film dizini (`film-index` sürümü)
`wikidata-films.txt.gz`: Wikidata'dan üretilmiş film dizini (tür, yönetmen, oyuncu, yerli yapım).
Uygulama dosyayı indirir, cihazdaki film kataloğuyla eşleştirir ve yalnızca eşleşenleri saklar.

Veri kaynağı: [Wikidata](https://www.wikidata.org), lisansı [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
Bu depodaki veri dosyaları da CC0 ile sunulur.

## Deneme listesi (`demo/`)
Google Play incelemesi ve deneme için örnek liste: `demo/airtivo-demo.m3u` (uydurma kanal adları, 120 günlük örnek rehber `demo/epg.xml.gz`).
Yayınlar herkese açık test akışlarıdır (Blender Foundation filmleri CC BY, Apple ve Unified Streaming test yayınları). İçerik sunmaz.

---

# Airtivo data files

Open data files downloaded by the Airtivo TV app. The app's source code is not here.

`film-index` release → `wikidata-films.txt.gz`: a film index built from Wikidata (genres, directors, cast, local production).
Source: Wikidata, CC0 1.0. The data files in this repository are also offered under CC0.

`demo/airtivo-demo.m3u`: a sample playlist for Google Play review and trying the app (made-up channel names, sample guide `demo/epg.xml.gz`).
Streams are public test streams (Blender Foundation films, CC BY; Apple and Unified Streaming test streams).
