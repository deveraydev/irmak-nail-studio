# Irmak Nail Studio

## Uygulamayı deneme

Tek dosyalık **Irmak-Nail-Studio.html** önizlemesini bilgisayarına indirip Chrome veya Edge ile aç. Örnek bir randevu oluştur, sonra üst menüden **Yönetim** bölümüne geç. Mobil menüde de aynı bağlantı var. Bu sürüm yalnızca deneme içindir. Veriler sadece aynı tarayıcıda ve dosya konumunda kalır. Gerçek danışan bilgilerini deneme sürümüne girme.

## Stüdyo ayarları

- **Hizmetler ve fiyatlar** bölümünde ad, açıklama, fiyat, örnek görsel ve görünürlüğü değiştir. Hizmet eklemek için **Hizmet ekle** seçeneğini kullan. Değişiklikler yeni randevulara uygulanır. Mevcut kayıtlarda eski işlem ve fiyat korunur.
- Örnek hizmetler Minimal Nail Art, French Manikür ve Çiçekli Nail Art. Her birine nail art dahil 1.000 TL tanımlandı. Görseller yapay zekâyla oluşturulmuş tasarım örnekleridir.
- **Çalışma saatleri** bölümünde günün yanındaki alana saati girip artıya bas. Saatin üzerindeki çarpı o saati siler. Özel bir günü kapatmak için **Kapalı tarihler** bölümünde tarih ekle. Sonunda **Saatleri Kaydet** düğmesine bas.
- Başlangıç düzeni pazartesi–cumartesi 10.00, 12.00, 14.00 ve 16.00. Pazar kapalı. Her başlangıç saati tek danışan içindir. Yeni saatler eklerken işlem süren kadar ara bırak. Takvim İstanbul saatine göre bugünden itibaren 60 gün gösterir.
- Mevcut randevular çalışma saatlerini kapattığında otomatik iptal edilmez. İlgili danışanla ayrıca iletişime geç.

## Randevular

- **Randevular** bölümünde aylık takvimi veya tüm tarihlerin listesini aç. Gün seçildiğinde alt bölüm o güne ait kayıtları gösterir. Ad, tarih, hizmet ve durum birlikte filtrelenebilir. **Yenile** son talepleri getirir.
- Bugün ve bu hafta kartlarındaki sayılara iptal edilenler dahil edilmez. Bekleyenler kartı tüm tarihlerdeki bekleyen talepleri gösterir. Kartlara tıklayarak kayıtları incele.
- Listeden kaydı aç. Telefon numarasına dokunarak danışanı arayabilirsin. Onay, iptal ve adres bilgilerini kendin ilet. Uygulama otomatik mesaj göndermez.
- Yeni talepler **Bekliyor** durumunda gelir. Saat başka birine kapatılır. Kaydın durumunu **Onaylandı**, **Tamamlandı** veya **İptal edildi** olarak güncelleyebilirsin. İptal edilen saat çalışma planına uygunsa tekrar açılır.

## Yayına hazırlık

Derlenmiş Sites paketi ve kaynaklar aynı sürüme aittir. Önizleme HTML dosyasını danışanlara dağıtma. Çevrim içi sürümde farklı cihazlar aynı veritabanını kullanır. Yerel denemeler çevrim içi veritabanına aktarılmaz.

Bu sürüm Sites için bir ES modülü ve D1 veritabanı kullanır. .openai/hosting.json aynı projeye ait kimliği ve DB bağlantısını içerir. drizzle/0000_studio.sql ilk şemadır. Sites şemayı yayından önce uygular. Kimlik doğrulama Sites üzerinden yapılır. Yönetim için STUDIO_OWNER_EMAIL gizli ortam değeri Sites sahibinin doğrulanmış e-postasıyla eşleşmelidir. İlk eşleşmede kullanıcı kimliği veritabanına bağlanır. Kimlik başlıkları yalnızca Sites erişim katmanından alınmalıdır. Yerel test sunucusunu internete açma.

Kaynak kod klasöründe Node.js 24 veya daha yeni bir sürümle, ek npm paketine ihtiyaç duymadan çalıştırılabilen kontroller

```sh
node scripts/build.mjs
node scripts/validate-artifact.mjs
node --test tests/studio.test.mjs
```

İsteğe bağlı yerel sunucu için derlemeden sonra `node scripts/local.mjs` çalıştır. Yalnızca aynı cihazda http://127.0.0.1:4341 adresinden erişilir. Yerel yönetim oturumu örnektir ve .local klasöründeki SQLite kaydı sadece bu sunucuya aittir.

Yayın için kaynaklar aynı Sites projesinin deposuna gönderilir. İlgili Git sürümüyle eşleşen site.tar.gz paketi Sites üzerinden kaydedilerek dağıtılır. Özel yayında site sahibinin oturumuyla paneli ve gerçek çalışma saatlerini kontrol et. Danışanların erişimi için site erişiminin ayrıca açılması gerekir. Yönetim sayfası /yonetim adresindedir ve ziyaretçi erişiminden ayrı olarak doğrulanır.
