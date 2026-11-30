# Antep Vitrin — Yöresel Ürünler E-Ticaret Platformu
 
Django, Bootstrap 5 ve Vanilla JavaScript (Fetch API) kullanılarak geliştirilmiş tam kapsamlı (full-stack) bir e-ticaret web uygulamasıdır. Gaziantep yöresel ürünlerinin satışı için tasarlanan sistem; üyelik zorunlu alışveriş akışı, kalıcı sepet yönetimi, stok doğrulama, atomik sipariş işleme ve kargo takip özelliklerini barındırır.
 
## Öne Çıkan Özellikler
 
### Vitrin ve Katalog
 
- **Dinamik Kategori Filtreleme:** Sayfa yapısını bozmadan URL parametreleri (`/?kategori=id`) üzerinden anlık kategori filtreleme.
- **Ürün Detay Sayfaları:** Ürün görselleri, açıklamalar, fiyat bilgisi ve doğrudan sepete ekleme aksiyonları.
### Kimlik Doğrulama ve Kullanıcı Profili
 
- **Üyelik Zorunlu Alışveriş:** Sepet ve sipariş işlemleri Django `@login_required` dekoratörü ve asenkron uç noktalar için `401 Unauthorized` JSON yanıtları ile korunur.
- **Profil Yönetimi:** `User` modeline `OneToOne` ilişkiyle bağlı `Profil` modeli üzerinden kişisel bilgi güncelleme, kayıtlı teslimat adresi yönetimi ve tamamlanan ("Teslim Edildi") sipariş geçmişi.
- **Otomatik Adres Doldurma:** Profilde kayıtlı teslimat adresi, ödeme ekranında otomatik olarak forma gelir.
### Asenkron Sepet, Güvenlik ve Modern UX
 
- **CSRF Korumalı Fetch API (`POST`):** Sepete ekleme, çıkarma ve sipariş tamamlama uç noktaları `@require_POST` ile korunur; tüm veri değiştiren istekler `X-CSRFToken` başlığıyla `POST` olarak gönderilir.
- **Stok ve Adres Doğrulaması:** Hem sepete ekleme hem de sipariş tamamlama aşamasında ürünlerin stok durumu (`stokta_var`) ve teslimat adresinin doluluğu sunucu tarafında doğrulanır.
- **Özel Bildirimler ve Modallar:** Tarayıcının varsayılan `alert`/`confirm` pencereleri yerine özel Bootstrap Toast bildirimleri ve Modal onay kutuları.
### Ödeme Simülasyonu ve Kargo Takibi
 
- **Doğrulamalı Ödeme Ekranı:** Kart numarası, son kullanma tarihi, CVV ve kart sahibi adı için anlık JavaScript formatlama/maskeleme ve HTML5 `pattern` doğrulaması. *(Gerçek ödeme entegrasyonu yoktur; eğitim/portfolyo amaçlı simülasyondur.)*
- **Atomik Sipariş Yönetimi:** `django.db.transaction.atomic()` kullanılarak geçici sepet kalemleri kalıcı `Siparis` ve `SiparisUrunu` tablolarına aktarılır (satın alma anındaki birim fiyat dondurulur) ve ardından sepet temizlenir.
- **Kargo Durum Çubuğu:** Otomatik üretilen takip numaraları ve kargo aşamasına göre (`Hazırlanıyor` → `Kargoya Verildi` → `Dağıtıma Çıktı` → `Teslim Edildi`) güncellenen görsel ilerleme çubuğu (Progress Bar).
- **Özelleştirilmiş Admin Paneli:** Sipariş kalemlerini satır içi görüntüleme (`TabularInline`) ve liste ekranından doğrudan kargo durumu/takip no güncelleme (`list_editable`).
## Kullanılan Teknolojiler
 
- **Backend:** Python, Django (MVT Mimarisi), SQLite, `python-dotenv`
- **Frontend:** HTML5, CSS3, Bootstrap 5, Vanilla JavaScript (Fetch API)
- **Dağıtım (Deployment):** PythonAnywhere
## Ekran Görüntüleri
 
![Ana Sayfa Vitrini](ana.png)
 
![Ürün Detay Sayfası](detay2.png)
 
## Yerel Kurulum
 
### 1. Repoyu klonlayın
 
```bash
git clone https://github.com/Dilara297/antep-vitrin.git
cd antep-vitrin
```
 
### 2. Sanal ortam oluşturun ve aktif edin
 
```bash
python -m venv venv
 
# Windows:
venv\Scripts\activate
 
# macOS/Linux:
source venv/bin/activate
```
 
### 3. Gerekli paketleri kurun
 
```bash
pip install -r antep_vitrin/requirements.txt
```
 
### 4. Ortam değişkenlerini tanımlayın
 
`antep_vitrin/` klasörünün içine (`manage.py` ile aynı dizine) `.env` dosyası oluşturun ve aşağıdaki değişkenleri ekleyin:
 
```env
SECRET_KEY=buraya-rastgele-bir-django-secret-key-yazin
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
```
 
### 5. Veritabanını hazırlayın ve yönetici hesabı oluşturun
 
Proje dizinine geçin, veritabanı göçlerini uygulayın ve yönetici hesabı oluşturun:
 
```bash
cd antep_vitrin
python manage.py migrate
python manage.py createsuperuser
```
 
### 6. Geliştirme sunucusunu başlatın
 
```bash
python manage.py runserver
```
 
Ardından tarayıcıdan <http://127.0.0.1:8000/> adresini açın. Yönetim paneli için <http://127.0.0.1:8000/admin/> adresini kullanabilirsiniz.
 