# Değişiklik günlüğü

## v2.4 · Aralık 2026

Karşılaştırma turu. Dersler, puanlama, bulmaca üretimi, Tek Nefes ve mevcut kayıtlar değişmedi; yenilikler serbest tekneye ek niteliğindedir.

### Yenilikler
- **Yinele (redo):** Geri alınan hamle `Y` (ya da `Shift+Z`) ile geri getirilir; serbest teknede üst çubukta Yinele düğmesi vardır. 12 adım; yeni vuruş ya da tekne temizleme yineleme hattını bitirir. Tek Nefes'te kapalıdır.
- **Kaldığın yerden devam (serbest tekne):** Yarım kalan serbest tekne vuruş listesi olarak otomatik kaydedilir ve tekne yeniden açılınca olduğu gibi gelir (temizlemek için `R`). Kâğıt galeriye alınınca ya da duraklatma menüsünden "Yeniden başla" denince kayıt silinir. Yeni kayıt anahtarı: `arena.ebru.tekne.v1`; `?auto`/`?nosave` yazmaz, bozuk veri yok sayılır.
- **Hazır tepsi (Ayarlar, serbest tekne):** "Serbest tekne başlangıcı: Boş / Hazır tepsi". Hazır tepside birkaç damla ve bir tarak geçişi hazırdır; kendi dokunuşunu katmadan kâğıt alınamaz. Varsayılan Boş (`arena.ebru.settings` içinde `seed`).

## v2.3 · Aralık 2026

Oynanış güncellemesi. Dersler, puanlama, bulmaca üretimi ve mevcut kayıtlar değişmedi; yeni özellikler ekleme niteliğindedir ve varsayılan olarak kapalı ya da yalnızca bilgi gösterir.

### Yenilikler
- **Kişisel rekorlar:** Her dersin en iyi uyum yüzdesi (ve çözüldüyse en az hamle sayısı) kaydedilir; sonuç ekranında "Yeni kişisel rekor!" satırı ve ders haritasında dersin yanında en iyi yüzde görünür. Günün Meydan Okuması sayılmaz. Yeni kayıt anahtarı: `arena.ebru.rekor.v1`.
- **İlk hamle rehberi (Ayarlar):** Açıldığında ilk 3 dersteki gibi her dersin ilk hamlesinin hayaleti suda gösterilir. Usta mührü için ipucu sayılmaz. Varsayılan kapalı (`arena.ebru.settings` içinde `guide`).
- **Boya numaraları (Ayarlar, renk körlüğü yardımı):** Boya düğmelerinin üstünde sabit numara ve seçili boya adının yanında aynı numara görünür. Varsayılan kapalı (`arena.ebru.settings` içinde `cbLabels`).

## v2.2 · Aralık 2026

Kararlılık, erişilebilirlik ve yaratıcı dışa aktarım güncellemesi. Oyun dengesi, kayıt anahtarları (`arena.ebru.*`) ve mevcut kayıtlar değişmedi.

### Yenilikler
- **PNG indirme:** Sonuç ekranından (düz ebru veya ciltli kitap kapağı), Tek Nefes baskı ekranından ve büyük önizleme penceresinden ebrular doğrudan PNG olarak indirilebilir.
- **Galeri ve Galeri Duvarı büyük önizleme:** Galeri ve duvardaki kâğıtlara tıklayarak (veya klavyede `Enter`/`Space` ile) büyük önizleme açılabilir ve PNG indirilebilir.

### Düzeltmeler ve İyileştirmeler
- **Pencere ve klavye kararlılığı:** `Ctrl`/`Alt`/`Meta` kısayolları artık tarayıcıya bırakılır; herhangi bir pencere açıkken arka plan oyun tuşları kilitlenir; `Esc` tüm pencereleri (Ayarlar, Galeri, Duvar, Yenilikler, Ders Haritası, Duraklatma, Büyük Önizleme) düzgün kapatır.
- **Galeri ciltleme indeksi:** Galeriden bir kâğıt silindiğinde son kaydedilen kâğıt indeksi güncellenir; yanlış kâğıdı ciltleme hatası giderildi.
- **Gerçek Düşük kalite ve sahne temizliği:** Ayarlar'dan Düşük kaliteye geçildiğinde (ve düşük kalite başlangıcında) post-processing/bloom kapatılır; `arka.webp` arkasında kalan ölü sahne parçaları gizlenir ve açılış dokuları temizlenir.
- **Mobil ve dokunmatik:** Telefonda üst HUD 2 satıra indirildi; bildirim konumu dinamik üst çubuk yüksekliğine bağlandı; canlı eleştiri dar ekranda satır kaydırır; dokunmatik basılı tutma zamanlaması tek zaman tabanına (`performance.now()`) alındı.
- **Erişilebilirlik:** `viewport` yakınlaştırma kilidi kaldırıldı; Arena yazı ölçeği (`--arena-text-scale`) ve otomatik duraklatma (`autoPause`) ayarları oyuna bağlandı; tüm pencerelere `role="dialog" aria-modal="true"`, odak tuzağı ve odak dönüşü eklendi.
- **Teknik düzeltmeler:** Logo SVG ID çakışması giderildi; `?noassets` bayrağı statik HTML karakter görsellerini de atlar; galeri yüklemesine `data:image/` doğrulaması ve `?debug` hata çıktısına HTML kaçışı eklendi; `og:image` / `twitter:image` güncel 3D kapak görseline (`docs/card-3d.jpg`) yönlendirildi.

## v2.1 · Kasım 2026

Bakım güncellemesi. Oynanış, kayıt anahtarları (`arena.ebru.*`) ve adresler değişmedi; eski kayıtlar olduğu gibi açılır.

### Yenilikler
- **Yenilikler penceresi ve sürüm etiketi:** Ana ekranın altında `v2.1 · Kasım 2026` düğmesi sürüm notlarını açar. Esc ile kapanır, Türkçe ve İngilizce çalışır.
- **Rozetler:** 9 rozet (ilk kâğıt, üç bölüm ustalığı, 3 usta mührü, 5 sayfalık galeri, ciltleme, tek nefes duvarı, 3 günlük seri). Rozetler mevcut kayıttan hesaplanır; yeni bir kayıt anahtarı yoktur.
- **Diğer oyunlar bağlantısı:** Ana ekranda merkez sayfaya (https://furkiozknn.github.io/) bağlantı. Portal yapılarında gizlenir.

### Düzeltmeler
- Telefonda ustanın canlı notu, hazne üstündeki boya adı etiketinin üstüne biniyordu; artık etiketin üstünde duruyor.
- Sayfa bilgileri: `lang="tr"` olmasına rağmen açıklama ve paylaşım kartı İngilizceydi. Başlık, açıklama, Open Graph ve Twitter kartı Türkçeleştirildi; `og:locale`, `og:image:alt`, Twitter görseli, `theme-color` ve kanonik bağlantı eklendi.
- Simge (favicon) yoktu; tarayıcı her açılışta 404 alıyordu. SVG simge eklendi.
- `404.html` eklendi (oyuna ve merkez sayfaya dönüş bağlantılı).

### Test
- `test/duman.mjs`: masaüstü (1366x768) ve telefon (390x844) görünümünde sayfa açılışı, konsol hatası, oyun başlangıcı, bir fırça darbesi, duraklatma, taşma ve yenilikler penceresi kontrolü.
