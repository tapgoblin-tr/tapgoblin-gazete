# Goblin Gazetesi yayın kuralları

Bu depo, tapgoblin.com/gazete sayfasının veri kaynağıdır. Sunucu `son.json` dosyasını 10 dakikada bir okur.

## Biçim (son.json)
- `tarih` (YYYY-AA-GG), `baski` ("Sabah" / "Akşam"), `sayi` (her yeni sayıda 1 artar), `haberler` (6-8 haber)
- Her haber: `id` (küçük harf, tire), `kat` (gundem, spor, teknoloji, oyun, bilim, magazin, cocuk), `baslik`, `ozet` (1 cümle), `metin` (4-6 cümle), `kaynaklar` [{ad, url}]
- İsteğe bağlı: `manset: true` (tek haber), `ciddi: true` (ölüm, felaket, kaza, siyaset, suç), `cocuk: true`
- En az 1 `cocuk` haberi olur.

## Kurallar
1. Her haber en az iki güvenilir kaynakta doğrulanır, kaynaklar listelenir.
2. Haber sitelerinin cümleleri kopyalanmaz, her haber kendi cümlelerimizle yazılır. Alıntı yok.
3. Siyasette yorum yok, tarafsız ve düz anlatım.
4. Deprem, ölüm, kaza, suç ve siyaset haberleri `ciddi: true` olur (bu haberlerde goblin çizimi gösterilmez).
5. Tek kaynaklı ya da "iddia edildi" türünden haberler yazılmaz.
6. Çocuk haberleri sade, neşeli ve korkutmayan bir dille yazılır.
7. Görsel URL'si eklenmez; site kategori görsellerini kendisi seçer.
