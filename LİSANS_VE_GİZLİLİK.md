# Özel Yazılım Lisansı ve Gizlilik Politikası — Erişilebilir Ses Değiştirici

Telif Hakkı (c) 2026 **Ali Ücel** (`aliucel2011@gmail.com`).  
**Tüm Hakları Saklıdır.**

---

## 1. Mülkiyet ve Kapalı Kaynak Bildirimi
**Erişilebilir Ses Değiştirici (Accessible Voice Changer)**, **özel mülk ve kapalı kaynak (proprietary / closed-source)** bir yazılımdır.
Yazılımın tüm kaynak kodları, mimarisi, erişilebilirlik modülleri, kurulum sihirbazı ve özgün bileşenleri yalnızca geliştirici **Ali Ücel**'e aittir.

Bu yazılımın kaynak kodları açık kaynak **değildir**; kamuya açık olarak paylaşılmaz ve hiçbir şekilde üçüncü kişilerle paylaşılamaz, çoğaltılamaz veya dağıtılamaz.

## 2. Kullanım İzni
Kullanıcılara yalnızca resmi GitHub deposu (`https://github.com/ali-ucel/erisilebilir-ses-degistirici`) üzerinden yayınlanan resmi kurulum paketini (`Erişilebilir_Ses_Değiştirici_Kurulumu.exe`) indirip kendi bilgisayarlarında çalıştırmaları için sınırlı, devredilemez kişisel kullanım hakkı tanınır.

## 3. Yasaklanan İşlemler
Geliştirici **Ali Ücel**'in açık ve yazılı izni olmaksızın aşağıdakiler **kesinlikle yasaktır**:
1. Kaynak kodların veya iç modüllerin paylaşılması, yayınlanması, satılması veya yeniden dağıtılması.
2. Yazılımın veya `.data_pack` paketlerinin tersine mühendisliğe (reverse engineering) tabi tutulması, kaynak kodunun çıkarılmaya çalışılması veya değiştirilmesi.
3. Kurulum paketinin veya çalıştırılabilir dosyaların başka bir adla yeniden paketlenip dağıtılması.

## 4. Üçüncü Parti Bileşenler
Yazılımın kullandığı veya birlikte sunduğu üçüncü parti açık kaynak bileşenler (Python, wxPython, PyTorch, RVC, Demucs, NVDA Controller Client vb.) kendi özgün lisanslarına tabidir.

---

## 5. Gizlilik Politikası (Privacy Policy)
* **Yerel İşleme:** Mikrofon sesi, gerçek zamanlı ses dönüşümü, Demucs ses ayırma ve model eğitimi işlemleri doğrudan kullanıcının kendi bilgisayarında (CPU/GPU) yerel olarak çalışır.
* **Veri Toplama Yoktur:** Geliştirici tarafından hiçbir ses kaydı, mikrofon verisi, kişisel bilgi veya telemetri toplanmaz ve dış sunuculara gönderilmez.
* **İsteğe Bağlı Ağ İstekleri:** İnternet bağlantısı yalnızca kullanıcının kendi isteğiyle başlattığı işlemlerde (HuggingFace üzerinden isteğe bağlı ses modeli indirme, GitHub Releases üzerinden güncelleme denetimi vb.) kullanılır.
* **Yerel Depolama:** Ayarlar (`settings.json`), modeller (`models/`) ve günlükler (`logs/`) yalnızca kullanıcının kendi `C:\VoiceChanger` kurulum klasöründe saklanır.

İletişim ve izin talepleri için: **aliucel2011@gmail.com**
