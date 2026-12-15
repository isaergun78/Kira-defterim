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
Kayıtlar ve belgeler kullanıcının kendi Firebase projesinde (Firestore, `users/{uid}/...`) saklanır; e-posta ve şifreyle girilir,
telefon ve bilgisayar otomatik eşlenir, internetsiz de çalışır. Bu depoda kişisel veri yoktur.
Firestore kuralları her kullanıcının yalnızca kendi verisine erişmesine izin verir.
Yine de ara sıra **Yedek → Yedeği indir** ile yedek alın.

## Dosyalar
| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın kendisi |
| `sw.js` | İnternetsiz çalışma (önbellek). Uygulama güncellenince içindeki `CACHE` sürümü artırılır |
| `manifest.webmanifest`, `icon-*.png` | Ana ekran simgesi ve adı |
| `pdf.min.js`, `pdf.worker.min.js` | PDF belgelerini uygulama içinde göstermek için (pdf.js 3.11.174) |
| `xlsx.full.min.js` | Excel raporu oluşturmak için (SheetJS 0.18.5) |
| `fb.js` | Firebase giriş ve veritabanı (Firebase JS SDK 13.5.1, tek dosya) |

## Güncelleme sonrası
Telefonda uygulamayı kapatıp bir iki kez yeniden açın; yeni sürüm böyle yüklenir. Kayıtlar etkilenmez.
