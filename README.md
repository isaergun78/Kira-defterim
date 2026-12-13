# Kira Defterim

Kiralık mülklerin takibi için telefonda çalışan, internetsiz kullanılabilen uygulama.

**Adres:** https://isaergun78.github.io/Kira-defterim/

## Neler var
- Mülkler (kiralık / kiralık değil), kiracı, kira bedeli, sözleşme tarihleri
- Kira ödeme geçmişi: tarih, banka, dekont
- Belgeler (sözleşme, tapu, DASK, sigorta) ve harcamalar
- DASK, konut sigortası, elektrik, su, doğalgaz abonelik bilgileri
- Geciken ve yaklaşan kira, sözleşme ve poliçe uyarıları
- Aylık ve yıllık Excel raporu (Rapor düğmesi)
- Yedek indirme ve yedekten geri yükleme

## Veriler nerede?
Bütün kayıtlar ve belgeler yalnızca telefonun içinde saklanır; bu depoda kişisel veri yoktur.
Ayda bir **Yedek → Yedeği indir** ile yedek alıp iCloud Drive veya e-postada saklayın.
Ana ekrandaki simge silinirse kayıtlar da silinir.

## Dosyalar
| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın kendisi |
| `sw.js` | İnternetsiz çalışma (önbellek). Uygulama güncellenince içindeki `CACHE` sürümü artırılır |
| `manifest.webmanifest`, `icon-*.png` | Ana ekran simgesi ve adı |
| `pdf.min.js`, `pdf.worker.min.js` | PDF belgelerini uygulama içinde göstermek için (pdf.js 3.11.174) |
| `xlsx.full.min.js` | Excel raporu oluşturmak için (SheetJS 0.18.5) |

## Güncelleme sonrası
Telefonda uygulamayı kapatıp bir iki kez yeniden açın; yeni sürüm böyle yüklenir. Kayıtlar etkilenmez.
