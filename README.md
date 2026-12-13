[**Canlı Demo (AWS Amplify):** [https://veri-hayaleti-deploy.amplify.app](https://veri-hayaleti-deploy.amplify.app)

# 👻 Veri Hayaleti

> **"Hesabı Sil" butonuna bastınız. Peki kullanıcının verisi gerçekten silindi mi?**

**Veri Hayaleti**, bir kullanıcı hesabını sildiğinde verisinin bulutta nerelerde hâlâ gizlice yaşamaya devam ettiğini gösteren, canlı sistemleri bozmadan bu verileri nasıl temizleyeceğinizi öğreten ve gerçek Terraform (`.tf`) altyapı dosyalarını tarayan **tek dosyalık** bir KVKK / AWS denetim aracıdır.

---

## Sorun Nedir? (En Basit Haliyle)

Telefonunuzdan bir fotoğrafı sildiğinizde bazen **Çöp Kutusu'nda, iCloud yedeğinde veya WhatsApp klasöründe** hâlâ durur ya — şirketlerin bulut (AWS) sistemlerinde de aynısı olur.

Bir kullanıcı **"Hesabımı sil"** dediğinde uygulama ana veritabanından satırı siler ve ekranda yeşil bir **"✅ Hesap silindi"** yazar. Ama o kişinin verisi hâlâ şu 8 yerde hayalet gibi yaşar:

1. **Amazon S3 (Dosya Deposu):** Dosyaya sadece "silindi" etiketi yapışır, eski sürümleri durur.
2. **DynamoDB PITR:** 35 günlük zaman makinesi yedeğinde kayıt hâlâ vardır.
3. **Amazon RDS (Ana Veritabanı Yedeği):** Eski yedeklerde (snapshot) kullanıcı bilgisi durur.
4. **CloudWatch Logs (Kayıt Defteri):** Hata kayıtları varsayılan olarak **süresiz** saklanır; içinde e-posta veya telefon kalabilir.
5. **ElastiCache / Redis (Hızlı Bellek):** Oturum ve profil kopyaları bellekte kalabilir.
6. **Kinesis (Canlı Veri Akışı):** Son 24 saatlik (veya daha uzun) olay akışı geriye sarıldığında veri geri gelebilir.
7. **Athena (Raporlama Çıktıları):** Analistlerin çektiği raporların CSV kopyaları S3'te unutulur.
8. **CloudFront (CDN / Hızlı Dağıtım):** Profil fotoğrafı gibi dosyalar dünya genelindeki önbelleklerde kalır.

KVKK (Madde 7) ve GDPR (Madde 17) denetiminde bu unutulan kopyalar bulunursa şirket **milyonlarca TL ceza** riskiyle karşılaşır.

---

## İkinci Tuzak: "Hepsini Kapatıp Silelim" Demek Neden Tehlikeli?

Tek bir kullanıcı hesabını sildi diye tüm şirketin veritabanı yedeklerini kapatmak veya tüm Redis belleğini boşaltmak (`FLUSHALL`) **canlı sistemi çökertir**.

**Veri Hayaleti** bu dengeyi öğretir:
* **🛡️ KVKK Uyum Skoru (`%100` olmalı):** Seçilen kullanıcının verisi hiçbir yerde ulaşılabilir kalmamalı.
* **⚡ Prod SLA Sağlığı (`%100` kalmalı):** Bunu yaparken diğer kullanıcıların sistemi kesintiye uğramamalı.

Doğru yöntem; yedekleri silmek değil, kullanıcıya özel şifre anahtarını imha etmek (**Crypto-Shredding**), olası bir yedekten dönüşte silinen kişiyi otomatik temizleyen kara liste tutmak (**Tombstone**), logları maskelemek ve yalnızca o kullanıcıya ait önbellek anahtarlarını silmektir.

---

## Uygulamada Neler Var?

### 1. 👻 Çoklu Kullanıcı Dizini, Arama ve Vaka Simülasyonu
* **Kullanıcı Arama ve Filtreleme:** Hazır 6 farklı kullanıcı profili *(VIP Müşteri, Kurumsal Satıcı, Finans Entegrasyon, Geliştirici vb.)* arasında **isim, e-posta, şehir, paket veya `user_id`** ile anında arama yapabilir; *Acil / Yüksek Veri*, *Bekleyen* veya *İncelendi* filtrelerini kullanabilirsiniz.
* **Kendi Kullanıcını Ekle (`+ Yeni Kullanıcı Ekle`):** Listeye istediğiniz herhangi bir isim ve e-postayı ekleyip doğrudan onun üzerinden canlı silme ve tarama testi yapabilirsiniz.
* **Kişiye Özel Dinamik Tarama:** Seçtiğiniz kullanıcının hesabını sildiğinizde sahte yeşil onay çıkar; ardından canlı AWS tarama terminali, topoloji haritası, 8 servisteki kanıtlar, AWS CLI/Terraform çözüm komutları ve ceza riski **seçtiğiniz kişiye özel olarak** oluşturulur.
* **Çift Skorlu Karar Mekanizması:** Yanlış bir karar verirseniz üstteki **Prod SLA** düşer ve kırmızı uyarı çıkar; kararınızı değiştirip düzelttiğinizde skorlar ve topoloji haritası anlık güncellenir.
* **Rapor Çıktısı & Çoklu Denetim:** İşlem bitince seçilen kişinin adına özel **Markdown (`.md`)**, **JSON (`.json`)** veya **PDF (Yazdır)** denetim raporu alabilir, **`👥 Başka Kullanıcı Seç`** diyerek aynı oturumda başka bir kullanıcıyı denetleyebilirsiniz *(tamamlanan kullanıcılar listede `✓ Denetlendi` olarak işaretlenir)*.

### 2. 🔬 Terraform (`.tf`) Tarayıcı
* Kendi AWS Terraform (`.tf`) dosyanızı yapıştırabilir veya yükleyebilirsiniz (hazır **Riskli** ve **KVKK Uyumlu** örnekler dahildir).
* Tarayıcı içinde çalışan kural motoru, kodunuzda gölge veri bırakacak ayarları **satır numarasıyla** bulur, `0–100` arası KVKK hazırlık puanı verir ve düzeltme kodunu gösterir.
* Hiçbir kod dışarıdaki bir sunucuya gönderilmez; her şey tarayıcınızda çalışır.

---

## Nasıl Çalıştırılır?

Kurulum yok, sunucu yok, internet bile gerekmez:

1. `veri-hayaleti.html` dosyasını indirin.
2. Dosyaya **çift tıklayın** — doğrudan tarayıcınızda açılır.

---

## Teknoloji

* Tek dosya: Saf **HTML + CSS + JavaScript** (harici kütüphane veya backend bağımlılığı yok)
* Türkçe karakter duyarsız canlı kullanıcı arama, filtreleme ve dinamik veri şablonlama motoru
* Aydınlık / Karanlık tema desteği ve yazdırma (`PDF`) uyumlu rapor görünümü
* Tamamen tarayıcı içi (offline) statik Terraform `.tf` kural motoru
](https://share.gemini.google/y7ohsh3LbCMA)
