---
project: DesignTable
status: active
---

# DesignTable · Yol Haritası

Bu dosya 01.12.2026'da README'den ve git geçmişinden çıkarıldı; o güne kadar DesignTable'ın ayrı bir yol haritası yoktu.
Biçim: [PlanTable](https://github.com/oguzdavarci/PlanTable) (`docs/PLAN-FORMAT.md`).

**Ana ilke:** Kodla yazılan tasarım projeleri (HTML/CSS ekranlar, CSS değişkenli temalar, akışlar) için sade, çevrimdışı
bir masaüstü aracı. Ekranları sen ya da bir yapay zeka ajanı yazar; DesignTable gösterir, oynatır, dışa aktarır.

## Faz 1 · İlk sürüm (v0.1.0)

**Hedef:** Bir tasarım projesinin bütün ekranları, temaları, akışları ve prototipi tek pencerede.

- [x] 1.1 Proje biçimi: `project.json`, `shared/`, `screens/`, `flows/`, `components.html`; `template/` ve `examples/coffee-shop` (24.11.2026)
  - Ayrıntı: `docs/PROJECT-FORMAT.md`
- [x] 1.2 Ekranlar: ızgara, boyut kaydırıcısı, büyük görünüm, ← → ile gezinme (24.11.2026)
- [x] 1.3 Temalar ve seçenekler: değişken grupları, anında değişim, `T` tuşu, seçimin proje başına hatırlanması (24.11.2026)
- [x] 1.4 Akışlar: ekran küçük resimleri, durum kutuları, dik açılı oklar; sürüklenen kutuların konumu JSON'a yazılır (24.11.2026)
- [x] 1.5 Prototip: gerçek boyut, `data-hedef` bağlantıları, geri, baştan, tıklanabilir yerler, süreli geçiş, geçmiş (24.11.2026)
- [x] 1.6 Bileşen sayfası (isteğe bağlı, serbest boyutlu) (24.11.2026)
- [x] 1.7 Dışa aktarma: proje zip'i, bütün ekranlar PNG, tek ekran 1x/2x/3x, akış PNG (24.11.2026)
- [x] 1.8 Canlı yenileme: dosyalar diskte değişince görünüm kendiliğinden yenilenir (24.11.2026)
- [x] 1.9 Komut satırı: pencere açmadan ekran, akış ve arayüz görüntüsü (yapay zeka ajanları işini böyle kontrol eder) (24.11.2026)
- [x] 1.10 macOS paketi (Apple Silicon), ikon, README (İngilizce ve Türkçe), MIT lisansı, public depo (24.11.2026)

**Bitti sayılır:** v0.1.0 GitHub'da; King ve Batak tasarımları DesignTable'da görüntüleniyor.

## Faz 2 · İyileştirmeler

- [x] 2.1 Proje listesini yenileme: ↻ butonu ve ⌘R; dışarıdan eklenen projeler yeniden başlatmadan görünür (01.12.2026)
  - `projects.json` her listeleme, ekleme ve çıkarmadan önce yeniden okunur; dışarıdaki değişiklikler ezilmez
- [x] 2.2 Açık ve koyu arayüz: kenar çubuğunun altından Sistem / Açık / Koyu (01.12.2026)
  - Ekranlar kendi proje temalarını korur; akış PNG'si hep açık
- [?] 2.3 Sıradaki işler
  - Karar: DesignTable'da sırada ne var? Adaylar: PlanTable bağlantısı (adımdan ilgili ekrana), Windows ve Linux paketi (v0.2.0 sürümü 2.5 ile yayınlandı)
- [x] 2.4 Mağaza sekmesi: proje başına mağaza görselleri (kendi ölçüleriyle), PNG/zip dışa aktarma, komut satırı (08.12.2026)
  - King'deki ayrı design/store projesi ve symlink yerine project.json "magaza" listesi
  - Örnek: examples/coffee-shop/store (4 görsel). PR: store-tab branch'i. King'in design/store projesini King oturumu taşıyacak
- [x] 2.5 v0.2.0 sürümü: GitHub release (macOS Apple Silicon zip) (08.12.2026)
  - Proje listesini yenileme, açık/koyu arayüz, Mağaza sekmesi
- [x] 2.6 v0.2.1 sürümü: Mağaza sekmesi her projede (boşsa nasıl ekleneceğini anlatır) (08.12.2026)

## Çalışma şekli

- Adıma başlarken `[/]`, bitince `[x]` ve sonuna `(GG.AA.YYYY)`; kararın, testin ya da onayın gerekiyorsa `[?]` ve soru alt maddede.
  Vazgeçilen adım silinmez, `[-]` olur. Yeni adım fazın son numarasından devam eder.
