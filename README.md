# 📊 Abonelik Çetelesi

**Haftalık kullanımını takip et, bütçendeki görünmeyen abonelik sızıntılarını yakala.**

🔗 **Canlı Uygulama:** [Abonelik Çetelesi'ni Aç](https://CANLI_UYGULAMA_LINKIN.vercel.app)

![Abonelik Çetelesi Ana Ekran](./screenshots/hero-preview.png)

---

## 💡 Proje Açıklaması ve İlham Kaynağı

Dijital platformların yaygınlaşmasıyla birlikte her ay kartımızdan otomatik çekilen küçük tutarlı abonelikler zamanla fark edilmeyen ciddi bir bütçe yüküne dönüşüyor. Çoğu kişi bir uygulamaya haftada kaç kez girdiğini veya o aboneliğin gerçekten hakkını verip vermediğini takip edemiyor.

**Abonelik Çetelesi**, eski usul hesap tutma kültüründeki "çetele" kavramını modern, gizlilik odaklı ve yüksek etkileşimli bir web arayüzüyle birleştirir. Karmaşık banka entegrasyonları veya sunucu taraflı veri toplama olmadan, kullanıcının yalnızca birkaç saniyede aboneliklerini analiz etmesini, gereksiz ödemeleri simüle etmesini ve elde edeceği yıllık tasarrufu somut hedeflere dönüştürmesini sağlar.

---

## ✨ Öne Çıkan Özellikler

*   **Haftalık Kullanım Çetelesi:** Her aboneliğe haftada kaç kez girildiğini tek tıkla takip etme; kullanım sıklığına göre otomatik **Verimli (🟢)**, **Az Kullanım (🟡)** ve **Sızıntı (🔴)** durum tespiti.
*   **İptal Simülatörü ve Tasarruf Hedefi:** Gereksiz abonelikleri simülatör anahtarıyla kapatarak yıllık net kazancı anlık görme ve bu tutarı özelleştirilebilir somut hedeflerle (*Konser Bileti, Yeni Kulaklık, Tatil vb.*) eşleştirme.
*   **Gizlilik Korumalı Akıllı Metin Ayrıştırıcı:** Fatura özeti veya ekran süresi notlarını yapıştırarak servis adı, tutar ve kullanım sıklığını tarayıcı içinde (çevrimdışı) otomatik ayıklama; hassas kart/IBAN bilgilerini anında maskeleme.
*   **Kategori ve Sızıntı Filtreleri:** Eğlence, Müzik, Yapay Zeka ve Bulut gibi kategorilere veya doğrudan sadece "Sızıntı" etiketli ödemelere tek tıkla odaklanma.
*   **Takvim Hatırlatıcısı (`.ics`) ve Yedekleme:** Yenileme tarihlerinden önce uyarı almak için evrensel `.ics` takvim dosyası indirme ve verileri JSON formatında dışa/içe aktarma.
*   **Karanlık Mod & PWA Desteği:** Sistem temasına duyarlı karanlık mod, tam mobil uyumluluk ve telefon ana ekranına kurulabilir çevrimdışı uygulama (PWA) deneyimi.

---

## 📸 Ekran Görüntüleri

| Aydınlık Mod & Tasarruf Hedefi | Karanlık Mod & Sızıntı Filtresi |
| :---: | :---: |
| ![Aydınlık Mod](./screenshots/light-mode.png) | ![Karanlık Mod](./screenshots/dark-mode.png) |

| Akıllı Metin Ayrıştırıcı | Mobil Görünüm (PWA) |
| :---: | :---: |
| ![Metin Ayrıştırıcı](./screenshots/smart-paste.png) | ![Mobil Görünüm](./screenshots/mobile-view.png) |

---

## 🛠️ Kullanılan Teknolojiler

*   **Frontend:** React 18 + Vite
*   **Stil ve Tasarım:** Tailwind CSS + Lucide React İkonları
*   **Etkileşim & PWA:** `canvas-confetti`, `vite-plugin-pwa`, Web `localStorage` API
*   **Mimari:** %100 İstemci Taraflı (Client-Side) ve Sunucusuz (Serverless)

---

## 🚀 Yerel Ortamda Çalıştırma

Projeyi kendi bilgisayarınızda çalıştırmak için:

```bash
# Depoyu klonlayın
git clone [https://github.com/KULLANICI_ADIN/abonelik-cetelesi.git](https://github.com/KULLANICI_ADIN/abonelik-cetelesi.git)

# Proje dizinine girin
cd abonelik-cetelesi

# Bağımlılıkları yükleyin
npm install

# Geliştirme sunucusunu başlatın
npm run dev
