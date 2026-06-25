# nodebb-plugin-biogrenci

NodeBB için **bi'öğrenci öğrenci fırsatları** sayfası. Foruma `/firsatlar` adresinde, öğrencilere özel indirim/kupon/kampanyaları listeleyen modern bir sayfa ekler. Fırsatlar [bi'öğrenci](https://biogrenci.com) partner API'sinden canlı olarak çekilir.

![Fırsatlar sayfası](image.png)

## Özellikler

- **`/firsatlar` sayfası** — aurora arka planlı, kart tabanlı premium tasarım
- **Canlı arama** — marka veya fırsat adına göre (350 ms debounce)
- **Tür filtreleri** — Hepsi / Kupon / QR Kod / Affiliate Link
- **Sıralama** — Öne Çıkanlar, En Popüler, En Yeni, A-Z
- **Sayfalama** — sayfa başına 20 fırsat
- **Skeleton yükleme** ekranı, boş/hata durumları
- **Son gün uyarısı** — bitiş tarihine 3 gün veya daha az kalan fırsatlarda "Son N gün!" rozeti
- **Admin paneli** — `ACP → Plugins → bi'öğrenci Fırsatlar`

## Nasıl çalışır

Plugin, NodeBB sunucusu üzerinden bi'öğrenci partner API'sine proxy yapar; tarayıcı doğrudan API'ye gitmez:

```
Tarayıcı  ──►  /api/biogrenci/firsatlar  ──►  https://biogrenci.com/api/partner/opportunities
              (NodeBB plugin proxy)            (X-Client-Id ile)
```

Eklenen route'lar:

| Route | Açıklama |
| --- | --- |
| `GET /firsatlar` | Fırsatlar sayfası |
| `GET /api/biogrenci/firsatlar` | Partner API proxy (JSON) |
| `GET /admin/plugins/biogrenci` | Admin paneli |

Desteklenen query parametreleri: `category_id`, `brand_id`, `type`, `search`, `sort`, `page`, `per_page`.

## Kurulum

```bash
npm install nodebb-plugin-biogrenci
```

Ardından NodeBB Admin panelinden (`ACP → Extend → Plugins`) **bi'öğrenci Fırsatlar** plugin'ini etkinleştirip NodeBB'yi yeniden başlatın (`./nodebb build && ./nodebb restart`).

## Yapılandırma

Partner API erişimi `library.js` içindeki `CLIENT_ID` (`X-Client-Id` header'ı) ile yapılır. Kendi bi'öğrenci partner client ID'nizi kullanmak için bu değeri güncelleyin.

## Uyumluluk

NodeBB `^3.2.0 || ^4.0.0`

## Lisans

[MIT](LICENSE)
