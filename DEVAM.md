# Personel Planlama — Devam Notu

Son güncelleme: 02.12.2026

## Kullanılacak dosya

- **Aktif geliştirme dosyası:** `C:\Users\Asya\Desktop\index.html`
- Eski offline sürüm: `C:\Users\Asya\Desktop\personel_planlama.html` (korunuyor, üzerinde çalışma)
- Eski Firebase yedeği: `C:\Users\Asya\Desktop\personel_planlama_firebase.html` (aktif değil)
- Bu not: `C:\Users\Asya\Documents\Varsayılan Proje\DEVAM.md`

Yeni oturumda: **“DEVAM.md dosyasını oku, kaldığımız yerden devam et.”** deyin.

## Yayın

- Repo: https://github.com/bayramaksit/personel-planlama
- Site: https://bayramaksit.github.io/personel-planlama/
- GitHub kök dizininde `index.html` olmalı.
- Yayınlama: eski `index.html` sil → commit → masaüstündeki yeni `index.html` yükle → commit → siteyi `?v=13` ile aç.
- Son yayın: `?v=13` (02.12.2026, commit `487516c`). Personel sayfasına Sicil’den sonra **Rütbe** sütunu/alanı eklendi; mevcut personeller `Polis Memuru` yapıldı. Önceki sürümde plan sırası normal → müşterek → özel güvenlik → pasif; plan tablosu sıkıştırılmış; fazla personel yarı saydam kırmızı çerçeveli.
- Not: Depoda yanlış adla duran `index.html.html` bu yayında `index.html` olarak düzeltildi; GitHub Pages yeniden `index.html` sunuyor.
- Yayın doğrulaması: `https://bayramaksit.github.io/personel-planlama/?v=13` açıldı; Personel tablosunda `Sicil → Rütbe → Adı Soyadı` sırası, `#prut` seçenekleri ve mevcut kayıtların `Polis Memuru` olması kontrol edildi; konsol hatası yok.

## Firebase

- **Aktif proje:** `personel-takip-a3401` (kullanıcı yeni Firebase projesi açtı ve config’i güncelledi).
- Önceki proje: `hassas-personel-takip` (artık kullanılmıyor; verileri otomatik taşınmaz).
- Config zaten `index.html` içinde; elle tekrar girmeye gerek yok.
- Authentication e-posta → rol eşlemesi:
  - `yonetici@plan.local` → Yönetici
  - `altyonetici@plan.local` → Alt yönetici
  - `grup1@plan.local`, `grup2@plan.local`, `grup3@plan.local` → ilgili grup kullanıcısı
- Firestore veri yeri: koleksiyon `app`, belge `state`, alanlar `{json, rev}`.
- `rev` ile çakışma kontrolü var; `onSnapshot` yalnızca giriş sonrası başlıyor.
- Firestore Rules (Cloud Firestore → Rules, **Realtime Database değil**):

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /app/{doc} {
      allow read, write: if request.auth != null;
    }
  }
}
```

- Authentication → Settings → Authorized domains altında `bayramaksit.github.io` bulunmalı. Bu ayar **yeni projede** de ayrıca yapılmalı.
- Firestore Rules da **yeni projede** yayınlanmış olmalı.

## Uygulama kuralları

- Tarihler uygulama genelinde `gg.aa.yyyy`.
- Gruplar: `1. Grup`, `2. Grup`, `3. Grup`; planlar bağımsız.
- Rollere göre sekmeler: `ACCESS={yonetici:[0,1,2,4,5,6,7,8],alt:[0,1,2,4,7,8],kullanici:[0,2,7,8]}`.
- Durumlar: `Aktif`, `Senelik İzin`, `Rapor`, `Refakat İzni`, `Mazeret İzni`, `Hastane Yatış`, `Ek Görevli`, `Dış Görevli`, `Atış Eğitimi - Kurs`.
- `Aktif` dışındaki durumlar kişiyi noktadan düşürür.
- Yakın nokta grubunda en az 1 kişi varsa sarı, kimse yoksa kırmızı.
- Özel güvenlikli nokta boşsa sarı; kırmızı kriteri asgari personel sayısı.
- Geçici görevlendirme, kaynak nokta asgari altına düşecekse engellenir.
- Plan hücreleri ve yedek listesi geçici görev gün sayısını gösterir.
- Gayrifaal personel tablosu: `Sıra`, `Sicil`, `Adı Soyadı`, `Görev Yeri`, `Durum`; süre `2/10` veya bitiş yoksa `1 gün`.

## Son yapılan işler

1. Eski veriyi aktarma ve örnek veri ekleme düğmeleri eklendi (Yedek sekmesi).
2. Durum Geçmişi ve Görevlendirme Geçmişi:
   - Grup filtresi ve Grup sütunu eklendi.
   - Kullanıcı artık bu iki sayfayı görüyor, sadece kendi grubunu görüyor.
   - Kullanıcıya **tam düzenleme** yetkisi verildi: tarihleri düzenleme + iptal etme.
   - Başka gruba ait kayıt düzenleme/iptali kod tarafından engelleniyor.
3. Durum değişikliği penceresine **isteğe bağlı bitiş tarihi** eklendi. Aktif’e dönüşte alan gizleniyor ve girilen tarih yok sayılıyor.
4. Plan sayfası görseli:
   - Yakın nokta grubu çerçevesinin köşeleri kavisli (10px).
   - `#pt` için `border-collapse:separate; border-spacing:0`.
   - Hafif grup arka planı, başlık/satır düzeni, hover efekti.
   - Sarı/kırmızı uyarı renkleri korundu.
5. Firebase projesi değiştirildiğinde eski kayıtların geri gelmesi düzeltildi:
   - Yerel önbellek anahtarı artık projeye özel: `LS_KEY="pp2fb_"+FB_CONFIG.projectId`.
   - Boş/yeni Firestore belgesinde eski `pp2fb` veya `pp2` verisi **otomatik** okunmuyor.
   - İstenirse Yedek sekmesindeki **Eski verileri aktar** düğmesiyle manuel ekleniyor.
   - Canlı site `?v=7` ile kontrol edildiğinde yeni proje config’i (`personel-takip-a3401`) görünüyor; bu düzeltmeden sonra `?v=10` ile açılmalı. Eski config cache yüzünden görünüyorsa sert yenileme gerekir.
6. Nokta adı artık **çok satırlı** girilebiliyor:
   - `Nokta adı` alanı `textarea` oldu; `Enter` ile yeni satır açılır.
   - Noktalar tablosu, plan tablosu, personel/gayrifaal/görev geçmişi hücreleri `white-space:pre-line` ile satırı koruyor.
   - Aynı adın tek satırlı/satırlı varyantları tekrar sayılmaz (boşluklar normalize edilerek karşılaştırılır).
   - CSV çıktısında satır sonu tırnaklı alanın içinde korunur.
7. Renk ve büyük harf düzenlemesi:
   - Eksik personel rengi artık **asgari personel sayısını** öncelikliyor: `rows.length < n.asg` ise kırmızı, değilse sarı. Özel güvenlikli nokta asgari 1 ise boşken kırmızı olur; asgari 0 ise sarı kalır.
   - Yakın nokta grubunda personel yoksa yine kırmızı kuralı korunuyor.
   - Özel güvenlik satırındaki tüm mavi arka plan kaldırıldı; nokta adının başında mavi `.ozdot` işareti var.
   - Veri girişleri `toLocaleUpperCase("tr")` ile büyük harfe çevriliyor: nokta adı, yakın grup, sicil, personel adı, grup adı/vardiya. Metin alanlarında `text-transform:uppercase` ile anlık görünüm de büyük harf.
   - `norm()` yüklenen eski verileri de büyük harfe çeviriyor; kaydedince kalıcı oluyor.
8. Personel formundaki “Asıl görev yeri” listesi artık **alfabetik**:
   - Önceki sıralama `onc` (öncelik) alanına göreydi; kullanıcıya karışık görünüyordu.
   - Yeni sıralama Türkçe alfabeye göre: `byAd()` + `localeCompare(..., "tr")`. Çok satırlı nokta adları tam ad üzerinden sıralanır.
   - `(Yok)` seçeneği yine ilk sırada kalır.
9. Normal personel sayısı **0** olabilir:
   - Form alanı `min="0"` ve `step="1"`; doğrulama `0 veya daha büyük tam sayı` kabul ediyor.
   - Asgari personel sayısı 0 ise 0 normal personel kaydedilebilir; asgari 1 ise “asgari, normal personel sayısından büyük olamaz” uyarısı çıkar.
   - Normal personel 0 olan noktada plan hücreleri renksiz (sarı/kırmızı yok), “Eksik” sayısına katkı yapmaz; nokta tablosunda ve toplamda 0 görünür.
   - Boş, negatif ve ondalık giriş reddedilir.
10. Excel’den toplu personel aktarma:
   - Personel sekmesinde “Toplu eklenecek grup”, “Excel’den yapıştırılanları ekle” düğmesi ve çok satırlı `pxveri` alanı var.
   - Kullanım: Excel’de sicil ve ad sütunlarını seç → kopyala → alana yapıştır → grubu seç → düğmeye bas.
   - Ayraç: sekme (`\t`) veya noktalı virgül (`;`). İlk satır başlıksa (`Sicil`, `Adı Soyadı`) otomatik atlanır.
   - Sicil/ad `toLocaleUpperCase("tr")` ile büyütülür; mevcut siciller ve eksik ad satırları atlanır, sonuç sayıları `pxmsg` içinde gösterilir.
   - Yeni kayıtlar `durum:"Aktif"`, `asil:null`, seçilen grup ile eklenir ve tek `save()` ile Firestore’a yazılır.
   - Kullanıcı rolünde grup kutusu kendi grubuna kilitlenir; kullanıcı başka gruba ekleyemez.
11. Plan sayfasında **fazla personel** yarı saydam kırmızı çerçeve ile gösteriliyor:
   - Eski yeşil normal kadro çerçevesi kaldırıldı (`td.normal` ve `normal` sınıfı artık yok).
   - Normal personel sayısının üzerindeki (`i >= n.g`) dolu hücrelere `fazla` sınıfı eklenir; CSS `#pt td.fazla{box-shadow:inset 0 0 0 2px rgba(198,40,40,.45)}`.
   - Çerçeve yarı saydam kırmızı; normal kadro içindeki dolu hücrelerde çerçeve yok, sarı/kırmızı arka plan ve yakın grup çerçevesi korunur.
   - Pasif noktada fazla personel çerçevesi uygulanmaz.
   - Normal personel sayısı 0 olan noktada görevli herkes fazla sayılır ve kırmızı çerçeve alır.
   - Plan bilgi satırı yeni kurala göre güncellendi.
12. Noktalar **pasif** duruma alınabiliyor:
   - Noktalar tablosunda her satırda **Pasif** kutusu ve pasifken görünen **Açıklama** alanı var (`pasif`, `pnot` alanları).
   - Pasif nokta Plan sayfasında soluk (`opacity:.5`) ve `PASİF` etiketiyle görünür; personeli silinmez, satırında gösterilmeye devam eder.
   - Pasif nokta “Eksik” hesabına katılmaz; asgari personel kontrolü uygulanmaz; yakın nokta grubundaki personel sayısına da sayılmaz.
   - Pasif nokta yeni geçici görevlendirme hedefi olarak seçilemez; personelin asıl görev yeri listesinde `(pasif)` etiketiyle görünür.
   - Açıklama `toLocaleUpperCase("tr")` ile büyük harfe çevrilir; Plan satırında ve CSV çıktısında (`[PASİF] (AÇIKLAMA)`) gösterilir.
   - `norm()` eski kayıtlara `pasif:false` ve `pnot:""` varsayılanlarını ekler; Noktalar sayacı aktif noktaların normal/asgari toplamını gösterir.
   - Pasif filtresi (`Noktalar → Filtre → Pasif noktalar`) eklendi.
13. Plan sayfası sıralaması ve sıkıştırma:
   - Sıra: **normal noktalar → müşterek (yakın nokta grubu) noktaları → özel güvenlikli noktalar → pasif noktalar**.
   - Normal ve özel noktalar kendi içinde Türkçe alfabetik; müşterek gruplar grup adına göre, grup içindeki noktalar nokta adına göre sıralanır.
   - Özel güvenlikli bir nokta `yg` taşısa bile müşterek gruba katılmaz; özel güvenlik bölümünde tek satır olarak gösterilir. Pasif nokta da her durumda en sonda tek satır gösterilir.
   - Müşterek grup personel sayısı (`yt`) yalnızca pasif olmayan ve özel güvenlikli olmayan grup üyelerinden hesaplanır.
   - Plan tablosu sıkıştırıldı: `#pt` yazısı `12.5px`, nokta adı `12px`, alt bilgi `9.5px`, hücre iç boşluğu `4px 6px`, başlık `10.5px`.
14. Personel sayfasına **Rütbe** eklendi:
   - Personel formunda Sicil’den hemen sonra `Rütbe` seçimi var (`#prut`).
   - Seçenekler: `Emniyet Amiri`, `Başkomiser`, `Komiser`, `Komiser Yardımcısı`, `Kıdemli Başpolis Memuru`, `Başpolis Memuru`, `Polis Memuru`, `Sivil Memur`.
   - Rütbe değerleri verilen yazımla saklanır; Türkçe büyük harfe çevrilmez.
   - Personel tablosunda Sicil’den sonra Rütbe sütunu var.
   - Mevcut kayıtlar ve Excel’den toplu eklenenler `Polis Memuru` olur; `norm()` eksik/geçersiz rütbeleri `Polis Memuru` yapar ve değişiklik varsa kaydeder.
   - Düzenlemede rütbe korunur; aynı sicilin tekrar eklenmesi yine engellenir.

## Test durumu

- Firebase SDK mock ile giriş, kayıt, canlı senkron, şifre değiştirme test edildi.
- Örnek veri: 5 nokta, 12 personel, 3 durum kaydı, 1 geçici görev.
- Kullanıcı · 1. Grup → sadece 1. Grup kayıtları; Kullanıcı · 2. Grup → sadece 2. Grup kayıtları.
- Bitiş tarihli/bitişsiz durum kaydı ve Aktif’e dönüş test edildi.
- Kavisli çerçeve computed style ile doğrulandı; konsol hatası yok.
- Yeni proje testi: eski `pp2fb` ve `pp2` anahtarları dolu olsa bile yeni proje boş başladı; `Eski verileri aktar` tıklanınca yalnızca offline `pp2` verisi eklendi; `Tüm verileri sil` yeni Firestore belgesini boşalttı. Konsol hatası yok.
- Çok satırlı nokta testi: `"Ana Kapı\nGiriş"` Firestore’a aynen yazıldı; Noktalar ve Plan tablosunda `pre-line` ile iki satır göründü; tek satırlı `"Ana Kapı Giriş"` tekrar sayıldı; CSV’de tırnaklı alan içinde satır korundu; konsol hatası yok.
- Renk/büyük harf testi: özel güvenlik + asgari 1 + personel yok → kırmızı; özel güvenlik + asgari 0 + personel yok → sarı; yakın grupta personel yok → kırmızı. Özel güvenlik satırının tamamı mavi değil, nokta adı önünde mavi işaret var. `"özel zorunlu"`, `"ahmet yılmaz"`, `"a100"`, `"birinci grup"` girişleri sırasıyla `ÖZEL ZORUNLU`, `AHMET YILMAZ`, `A100`, `BİRİNCİ GRUP` oldu; konsol hatası yok.
- Alfabetik nokta listesi testi: `zeytinlik`, `ana kapı\n giriş`, `çamlık`, `1. kapı`, `incir`, `bostancı` karışık sırada eklendi; personel formundaki liste `1. KAPI`, `ANA KAPI\GİRİŞ`, `BOSTANCI`, `ÇAMLIK`, `İNCİR`, `ZEYTİNLİK` olarak Türkçe alfabetik geldi; konsol hatası yok.
- Normal personel 0 testi: normal 0 / asgari 0 ile nokta kaydedildi; nokta tablosunda `0 / 0`, planda renksiz hücreler, “Eksik: 0 kişi (0 nokta)” göründü; düzenlemede alan `0` geldi ve 0 olarak tekrar kaydedildi. 0/1, -1, boş ve 1.5 girişleri uygun uyarılarla reddedildi; konsol hatası yok.
- Excel toplu aktarma testi: başlık satırı + 5 satır (biri tekrar sicil, biri eksik ad, biri `;` ayrıklı) yapıştırıldı; 3 kişi eklendi, 2 satır atlandı; `ahmet yılmaz → AHMET YILMAZ`, `ayşe demir → AYŞE DEMİR`, `mehmet Öz → MEHMET ÖZ` oldu; hepsi 2. Gruba yazıldı ve Firestore’da göründü. Kullanıcı rolünde grup kutusu `1` ve devre dışı, ekleme 1. Gruba yapıldı; konsol hatası yok.
- Fazla personel çerçeve testi: normal 2 / 4 personel olan noktada ilk 2 hücre çerçevesiz, 3. ve 4. hücrelerde `rgba(198,40,40,.45)` kırmızı çerçeve; normal 0 / 2 personel olan noktada iki hücrede de çerçeve; pasif noktada çerçeve yok. Eski `td.normal` CSS kuralı ve `normal` sınıfı kalmadı; konsol hatası yok.
- Plan sıralama/sıkıştırma testi: normal iki nokta, iki müşterek grup, üç özel güvenlikli nokta (biri `yg` taşıyor) ve iki pasif nokta karışık eklendi. Sıra `normal → müşterek gruplar (grup adına göre) → özel güvenlik → pasif` çıktı; `yg` taşıyan özel nokta gruba katılmadı, pasifler en sonda kaldı. Hücre yazısı `12.5px`, nokta adı `12px`, alt bilgi `9.5px`, başlık `10.5px`, iç boşluk `4px 6px` ölçüldü; konsol hatası yok.
- Pasif nokta testi: tablo satırındaki kutu ile nokta pasif yapıldı; açıklama `boya çalışması → BOYA ÇALIŞMASI` olarak kaydedildi. Plan satırı `PASİF` etiketiyle ve `opacity:0.5` ile soluk göründü; hücrelerde yeşil/sarı/kırmızı sınıfı oluşmadı. “Eksik” sayısına katılmadı; pasif noktanın personeli yakın gruptaki aktif noktayı kırmızıdan kurtarmadı. Pasif nokta geçici görev hedef listesinde görünmedi; kutu kaldırılınca nokta eski görünümüne döndü. CSV’de `[PASİF] (AÇIKLAMA)` yazdı; konsol hatası yok.
- Rütbe testi: `rutbe` alanı olmayan ve geçersiz (`polis memuru`) kayıtlar `Polis Memuru` oldu; geçerli `Komiser` korundu. Formdaki sekiz seçenek doğru sıra/yazımla geldi. `Başkomiser` ve `Emniyet Amiri` ile yeni kayıt eklendi, düzenlemede `Başpolis Memuru` olarak değiştirildi. Personel tablosu başlığı `Sicil, Rütbe, Adı Soyadı…` sırasında; Excel’den toplu eklenen kayıt `Polis Memuru` oldu. Kullanıcı rolünde grup kendi grubuna kilitli kaldı; aynı sicil uyarısı korundu; konsol hatası yok.

## Dikkat

- `norm()` içinde yeni alanlara varsayılan değer eklenerek eski Firestore verilerinin açılması korunuyor.
- Yeni özellik eklerken mevcut alan adlarını (`grup`, `nokta`, `personel`, `dgec`, `gorev`) değiştirmeyin.
- Rütbe listesi `RUTBELER` sabitinde; yeni rütbe eklenirse hem listeye hem `norm()` davranışına dikkat edin. Liste dışı değerler otomatik `Polis Memuru` olur.
- Büyük değişiklik öncesi: `index.html` yedeği al + uygulamadan **Yedek al (.json)** indir.
- Site eski veriyi gösteriyorsa önce `?v=13` veya `Ctrl+Shift+R` / gizli sekme deneyin; bu GitHub Pages cache’idir.
- Eski kayıtlar **yeni Firestore belgesinin içine** yazılmışsa kod düzeltmesi onları silmez. Yedek sekmesinde **Tüm verileri sil** veya Firebase konsolundan `app/state` belgesini silin.
- Firebase projesi değiştirildiğinde kullanıcıları yeni e-postalarla (aynı eşleme) oluşturmayı ve şifreleri belirlemeyi unutmayın.
