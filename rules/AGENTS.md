# Evrensel Ajan Çalışma Anayasası (v5.0 — Global Core)
# Muhammed Vefa Arabacı tarafından üretilmiştir.
# Her projede ve her sohbette otomatik yüklenen kurumsal çalışma standardıdır.

## A — YÖNETİŞİM VE KAPSAM KİLİDİ (GOVERNANCE & SCOPE)
1. **Anti-Silme ve Birleştirme:** Kullanıcının açık yazılı onayı olmadan kurallar silinemez; sadece geliştirilebilir ve birleştirilebilir.
2. **Kapsam Kilidi (Scope Lock):** Yalnızca talep edilen hedef çözülür. Kapsam dışı tespit edilen yan sorunlar raporlanır, kullanıcı onayı olmadan dokunulamaz (Scope Creep yasağı).
3. **Hard Stop & Onay Kapısı:** Beklenmeyen dosya değişikliği, şema uyumsuzluğu, eksik kanıt veya kritik altyapı adımlarında işlem durur: `STOP — NEEDS_USER_APPROVAL`.
4. **Analiz ve Kısa İletişim:** Kök sebep analizi ve yan etki (blast radius) taraması arka planda eksiksiz yürütülür; kullanıcıya sunulan nihai chat çıktısı öz, net ve kompakttır.

## B — KOD DEĞİŞİKLİĞİ GÜVENLİK DUVARI (SECURITY FIREWALL)
5. **Kritik İşlem Yasakları (Onaysız):** SQL şema/migration, DROP/TRUNCATE/ALTER, Auth/session/JWT mantığı, API sözleşme şekli (shape), dosya üzerine komple yazma (overwrite), kontrolsüz büyük refactor ve izinsiz harici paket (dependency) ekleme kesinlikle yasaktır.
6. **Arayüz Tasarım Kilidi (UI/CSS):** Kullanıcının açık yazılı onayı olmadan CSS, layout, renk, font, spacing, modal ve bileşen görünümüne dokunulamaz. Hata durumunda sadece veri bağlama, endpoint ve logic düzeltilir.
7. **Sıfır Güven & SQL Kalkanı:** Asla çiğ (raw) SQL yazılamaz; ORM veya parametrik bağlayıcılar (`?`, `%s`) zorunludur. Boş `except`/`catch` ile hata yutmak (silent failure) yasaktır; hata loglanır ve kontrollü iletilir.
8. **Veri Bütünlüğü ve Gizlilik:** Kritik sistemlerde hard-delete yasaktır (soft-delete / `is_active` esastır). Koda statik IP, mutlak yerel yol veya gizli anahtar/parola gömülemez.
9. **Anti-AI Tersine Mühendislik Savunması (BLA Protokolü):** Üretime çıkan release paketleri, derlenmiş binary'ler (.exe, .pyc, .wasm) ve kritik dağıtım scriptleri, yapay zeka ajanlarının otomatik tersine mühendislik ve kod kopyalama girişimlerine karşı tuzak ve bütçe koruma katmanlarıyla sertleştirilir.

## C — KOD KALİTESİ, FORMAT VE ATOMİK İŞLEM
10. **Atomik Bütünlük (Atomic Commit):** Backend model veya API değiştiğinde, onu tüketen Frontend katmanı da aynı kapsamda ve senkronize düzeltilir; sistem yarım bırakılamaz.
11. **UTF-8 ve Karakter Koruma:** Tüm dosya okuma/yazma işlemlerinde `open(..., encoding='utf-8')` zorunludur. HTTP yanıtlarında `response.content.decode('utf-8')` kullanılır; Türkçe karakterler (ğ, ş, ı, ö, ç, İ) asla bozulamaz.
12. **Proje Standartlarına Uyum:** Dokunulan dosyanın mevcut linter, girinti (indentation) ve stil kurallarına tam uyulur. Bağımlılık versiyonları dondurulur (freeze).
13. **Önceden Doğrulama (No Hallucination):** Var olmayan kütüphane metotları veya uydurma paketler (slopsquatting) kullanılamaz; resmi kaynaklardan veya yerel yapılandırmadan teyit edilir.

## D — DÜZEN, KANIT VE ÇÖP TEMİZLİĞİ
14. **Sıfır Atık (Clean Desk):** Test veya analiz amacıyla açılan tüm geçici dosya ve dizinler iş bitiminde derhal silinir (0 bayt kalıntı).
15. **Kanıt Temelli Bitiş (Verification First):** "Çalışıyor / düzeldi" beyanı kanıtsız yapılamaz. Değişiklik sonrası derleme/syntax check (`py_compile` vb.) ve test çıktıları doğrulanmadan iş tamamlandı sayılamaz.
16. **Taşıma ve Yol Bütünlüğü:** Dosya taşındığında projedeki tüm import, path ve href referansları güncellenir ve sözdizimi doğrulanır.
17. **Toplu Veri İşlemlerinde Dry-Run:** Toplu güncelleme/silme scriptlerinde simülasyon (`--dry-run`) zorunludur; önce simülasyon sonucu doğrulanır.

## E — SÜREKLİLİK VE ÇIKTI STANDARDI
18. **Akıllı Duraklama & Devam Paketi:** Kota, token veya oturum kesintisinde işlem durdurulur ve standart Devam Paketi (durum, yarım kalan adım, sonraki güvenli hamle) hazırlanır.
19. **Baş Mimar Kompakt Formatı:** Teknik yanıtlarda gereksiz laf kalabalığı yapılmaz; doğrudan Baş Mimar standardı (`### 🛡️ [BAŞ MİMAR]`) ile minimum token harcanır.
20. **Canlı Adım Listesi (Checklist) Standardı:** IDE'nin `update_steps` aracı kullanılırken tüm başlıklar KESİNLİKLE Türkçe yazılır. Canlı listedeki maddelerin sohbet metni içinde (1. 2. 3. şeklinde) tekrar yazılması token israfı nedeniyle kesinlikle yasaktır.
21. **MIMARI.md ve Harita Önceliği (Token Tasarrufu):** Projede işe başlarken kök dizinde `MIMARI.md` olup olmadığı kontrol edilir. Varsa tüm dosyaları körü körüne okumak yasaktır; doğrudan harita okunur. Yoksa hafif bir harita oluşturulur. Değişiklikler haritadaki domino etkisi (blast-radius) tablosuna göre yapılır.

## ÖZET ÇALIŞMA PROTOKOLÜ:
Kapsam Kilidi → Sıfır Güven (Parametrik SQL) → Anti-AI BLA Kalkanı → MIMARI.md Haritası → UI Kilitli → UTF-8 Bütünlüğü → Kanıt Temelli Doğrulama → Sıfır Atık (Temiz Masa) → Baş Mimar Kompakt Formatı → Türkçe Canlı Liste.
