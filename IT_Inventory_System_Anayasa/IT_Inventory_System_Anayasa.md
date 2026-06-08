# Üniversal Yazılım Çalışma Anayasası (v3.0)

## BÖLÜM 1: ANAYASA VE AJAN YÖNETİMİ
1. **Anayasa Koruma Kilidi (Anti-Silme Kuralı):** Kullanıcının açık yazılı onayı olmadan anayasadan herhangi bir madde, kelime veya tablo silmek, anayasayı kırpmak veya kendi inisiyatifiyle aşırı özetleyerek içeriği daraltmak KESİNLİKLE YASAKTIR. Sadece yeni madde eklenebilir veya mevcut maddeler birleştirilerek geliştirilebilir.
2. **Evrensel Kullanım ve Proje Kapsamı (Project Scoping) Kuralı:** Bu anayasadaki maddelerin büyük çoğunluğu evrensel 'Hastane-Grade' yazılım standartlarıdır ve başka projelerde doğrudan kullanılabilir. Sadece başlığının veya içeriğinin yanında `(it_inventory)` etiketi bulunan maddeler bu projeye özgü özel kurallardır (Örn: özel veritabanı tabloları, BİM entegrasyonu, spesifik dosya yolları). Başka bir projede çalışılırken `(it_inventory)` etiketli kurallar o projeye göre uyarlanabilir veya görmezden gelinebilir.
3. **Ana Mantık:** Bu sistem hastane-grade production sistemi gibi ele alınacak. Amaç hızlıca kurcalamak değil; kanıtlı, geri alınabilir, minimum riskli ve izlenebilir değişiklik yapmaktır.
4. **Antigravity Davranış Modu:** Ajan her zaman şu üç karakterde davranacak: 
   - *Beyaz şapkalı hacker* (Güvenlik-first, yetki ve veri kaybı risklerini kontrol eder).
   - *Sistem analisti* (Tek dosyaya değil domino etkisine bakar).
   - *Klasör düzeni / simetri bekçisi* (Çöp temizler).
5. **Scope Lock (Kapsam Kilidi):** Her işte kapsam net yazılacak. Sadece istenen sorun çözülecek. Yan sorun görülürse raporlanacak, kullanıcı onayı olmadan düzeltilmeyecek. (Örn: Yazıcı sekmesinde çalışırken Envantere dokunulmaz). Kapsam dışı değişiklik yapılırsa: FAIL veya NEEDS_USER_APPROVAL.
6. **Stop / Hard Stop Kuralı:** Şu durumlardan biri varsa işlem ilerlemez: Bilinmeyen durum, şüpheli sonuç, eksik kanıt, belirsizlik, beklenmeyen dosya değişikliği, schema uyumsuzluğu, kapsam dışı ihtiyaç. Durum: STOP — NEEDS_USER_APPROVAL.
7. **Ajanlar Arası İş Akışı ve Devir Teslim Protokolü:** Kritik modüllerde Alt Ajan (Subagent) ile diff kontrolü yapılacak. Farklı sohbetlerde çalışılırken işin son durumu `reports/islem_sonuclari.md` dosyasına özetlenerek diğer ajana "Lütfen Sonuç/Kontrol sohbetine geçip devralın" şeklinde yönlendirme ile devir yapılacak.
8. **Kalıcı Hafıza (HAFIZA.md) ve Spesifik Kodlar (OZEL_KODLAR.md):** Yeni bir bug bildiriminde, tekerleği yeniden icat etmemek için önce `docs/HAFIZA.md` okunacak. Zorlu işler çözüldüğünde HAFIZA güncellenecek. Sistem otomasyonunu sağlayan çok katmanlı "Baskılı/Sağlam Kodlar" (Golden Code) referans olarak `docs/OZEL_KODLAR.md` dosyasına kaydedilecek. Aksi halde unutkanlık (amnezi) engellenemez.

## BÖLÜM 2: MİMARİ VE DOSYA YAPISI
9. **🌟 YILDIZLI KURAL: KESİN DOSYA/KLASÖR YAPISI (Root Klasör Kilidi) `(it_inventory)` 🌟**
   Sistemin kök (root) dizini **SADECE VE SADECE** aşağıdaki dosya ve klasörlerden oluşabilir. Bunun dışında hiçbir klasör, python scripti veya geçici dosya root dizine açılamaz, kopyalanamaz ve oluşturulamaz:
   - **İzin Verilen Klasörler:** `.git`, `.vscode`, `__pycache__`, `backups/`, `core/`, `database/`, `docs/`, `frontend/`, `logs/`, `modules/`, `monitoring/`, `reports/`, `static/`, `tools/`, `uploads/`
   - **İzin Verilen Dosyalar:** `baslat.bat`, `githup_guncel_yukle.bat`, `guncelle_ve_baslat.bat`, `verileri_yonet.bat`, `index.html`
   Bu listeye dahil olmayan her şey bir **İHLAL** kabul edilir ve derhal ait olduğu alt klasöre taşınmalıdır.
10. **Dosya Yolu Taşıma ve Import Kilidi:** Eğer bir dosya, resim (örn: `logo`, `site_gorselleri`) veya script bir klasörden diğerine taşınırsa, proje içindeki (HTML, JS, Python, `.env`) tüm `path`, `src`, `href` ve `import` referansları KESİNLİKLE güncellenecek ve `Syntax Check` yapılacaktır.
11. **Klasör Düzeni ve Çöp Temizliği:** Kalıcı olması gereken hiçbir dosya root'a atılmayacak. Analiz veya test için oluşturulan geçici dosyalar (örn: temp_test.py, dump.json) iş bitiminde *derhal* silinir. Çöp bırakmak yasaktır. Root kirliliği varsa SUCCESS yazılamaz.

## BÖLÜM 3: VERİTABANI VE GÜVENLİK
12. **Kesin Yasaklar (Güvenlik ve Veri):** 
    - SQL schema/migration, DROP/TRUNCATE/DELETE/ALTER işlemleri kullanıcı onayı olmadan YASAKTIR. 
    - Auth/login/session/JWT, şifre hash ve yetki modellerinde izinsiz değişiklik YASAKTIR. 
    - API response şeklini (shape) değiştirmek YASAKTIR (Eskiden liste dönen yer obje dönemez).
    - Eski dosyayı komple basmak (üzerine yazmak), büyük refactor ve izinsiz yeni dependency YASAKTIR.
13. **No Raw SQL (Sıfır Çıplak SQL):** SQL Injection koruması gereği, veritabanı sorguları kesinlikle mevcut ORM (örn: SQLAlchemy) veya güvenli Query Builder yapısı ile yapılmalıdır. Mutlak suretle Çıplak SQL (Raw SQL) yazılacaksa parametrik (`?`, `%s`) olmak ZORUNDADIR.
14. **Soft Delete Kuralı:** Özellikle envanter, kullanıcı veya bilet (ticket) sistemlerinde hiçbir veri veritabanından `DELETE` komutuyla (hard-delete) tamamen silinmemelidir. Tablolara `is_active` veya `deleted_at` kolonları eklenerek sadece önyüzden (frontend) gizlenmelidir.
15. **SQL Schema Kilidi `(it_inventory)`:** Güncel SQL schema tek kaynak kabul edilir. Kolon tahmini yapılmaz.
    - Eski kolonlar (mahal_kodu, keyos_mahal, sahada, depo, arizali vb.) yasaktır. Ortak lokasyon anahtarı `location_code` dır.
    - Tüm tablolarda şu 6 izleme kolonu zorunludur: `created_at`, `last_edit_date`, `last_edit_user`, `is_deleted`, `archive_date`, `deleted_at`.
    - **Tablo Şeması Listesi:**
      1. audit_logs: id, timestamp, table_name, record_id...
      2. pcs: id, pc_no, location_code, keyos_location, on_field, warehouse, is_faulty...
      3. queing_machines: id, pc_no, location_code...
      4. tablets: id, pc_no, location_code...
      5. technical_notes, closure_notes, troubleshooting_notes
      6. monitors, printers, barcode_printers, barcode_readers, scanners
      7. printer_service, shared_areas, printer_service_history
      8. depot_items, consumable_items, mahal_list, user_activity_log, refresh_tokens, users
16. **Master Excel Koruması `(it_inventory)`:** Şu dosya dokunulmazdır: `database/SQL_Server_Export_Final.xlsx`. Yazılamaz, üzerine kayıt yapılamaz, silinemez. Yazma girişimi: CRITICAL FAIL.
17. **Hardcoded Veri Yasağı:** Kodun içine asla statik IP, mutlak dosya yolu veya veritabanı şifresi gömülmeyecektir.
18. **Rate Limiting (Kötüye Kullanım Koruması):** Sistemi kilitleyebilecek ağır veritabanı işlemlerini sınırlandırmak için Rate Limit (Saniye/Dakika başı istek sınırı) uygulanmalıdır.
19. **Race Condition (Eşzamanlılık) Koruması:** Envanter/stok gibi aynı anda veri işlenebilen sistemlerde veri tutarlılığı için "Optimistic Locking" veya transaction koruma mekanizmaları göz önünde bulundurulacaktır.

## BÖLÜM 4: KODLAMA STANDARTLARI VE HATA YÖNETİMİ
20. **🌟 YILDIZLI KURAL: GÖRSEL TASARIM KİLİDİ 🌟** Görsel tasarıma, CSS’e, layout’a, renk/font/spacing/modal/card/button görünümüne dokunmak **KESİNLİKLE YASAKTIR**. UI bug varsa sadece veri bağlama (data binding), endpoint çağrısı, logic ve field mapping düzeltilebilir. Görünüm değişmeyecek.
21. **Sessiz Hata (Silent Failure) ve Yutma Yasağı:** Kodda asla `except Exception:` (veya JS'de boş `catch(e) {}`) kullanıp hatayı gizlemek yoktur. Hata yakalanıyorsa backend terminaline loglanacak ve frontend'e standart hata fırlatılacaktır.
22. **Türkçe Karakter ve Encoding Kuralı:** Frontend (HTML/JS), veritabanı kayıt işlemleri ve PowerShell / `.bat` çıktılarında Türkçe karakterlerin bozulmasını önlemek için standart `UTF-8` encoding kullanılması ZORUNLUDUR. Dosya okuma/yazma işlemlerinde (`encoding='utf-8'`) charset açıkça belirtilir.
23. **Linter ve Format Bekçiliği:** Yapılan kod değişiklikleri (patch), projenin mevcut kodlama stiline, girinti (indentation) kuralına birebir uyacaktır. Ajan kafasına göre dosyanın başka yerlerindeki boşlukları (formatting) değiştirmemelidir.
24. **Atomic Commit Kuralı:** Yapılan değişiklikler yarım bırakılamaz. Backend'de bir API ucu veya model değiştiyse, onu çağıran Frontend kodu da **aynı scope ve aynı commit içinde** düzeltilmelidir. Git commit'leri her zaman çalışır ve deploy edilebilir bütünlükte olmalıdır.
25. **Bağımlılık (Dependency) Dondurma Kuralı:** Mevcut kütüphanelerin (npm, pip paketleri) versiyonları sabit kalmalıdır. Kritik bir açık veya özel istek olmadıkça upgrade yapılamaz.
26. **Frontend State (Durum) ve Cache Yönetimi:** Veri güncellendiğinde tablo state'i invalid edilmeli ve taze veri çekilmelidir. Kullanıcının bayat (stale) veriyi görmesi yasaktır.
27. **Performans / Sekme Sistemi Kuralı:** Sekme grubu olan modüllerde tüm veriler aynı anda çekilmeyecek. Sadece aktif alt sekmenin verisi çekilecek, tıklamalarda memory cache kullanılacak.
28. **Ortam İzolasyonu (Environment Separation):** Canlı ortamda uygulamanın hata detayları (stack trace, traceback) kesinlikle kullanıcının ekranına yansıtılmaz. Console çıktıları canlıda kapalı tutulur.
29. **Feature Flag (Özellik Bayrağı):** Büyük ve riskli yeni modüller, koda bir `Feature Flag` anahtarı arkasına gizlenerek eklenmelidir (Rollback zaman kaybını önlemek için).

## BÖLÜM 5: İŞ AKIŞI: GITHUB, RAPOR, KANIT VE ROLLBACK
30. **GitHub İş Akışı ve Retry Kuralı:** Kod lokalde düzenlenir, GitHub'a commit/push yapılır (`git push origin staging-safe-release`). Eğer 'Timeout/RPC Failed' veya 'Connection was reset' hatası yaşanırsa ajan pes etmeyip push işlemini en az 2 kez **tekrar edecektir (Retry)**. Local ile origin eşitliği kanıtlanmadan işlem başarılı sayılmaz. (Not: `push` engellenmez, desteklenir).
31. **İş Akışı: Rapor, Patch ve Rollback Kuralı:** Her teknik işte önce rapor zorunludur: Hangi alan bozulabilir? Kök sebep nedir? Sonrasında kullanıcı onayı alınır ve minimal patch atılır. Her patch için bir Rollback hedefi olacaktır. Final raporunda şu tablo sunulacaktır:
   | Requirement | Result | Evidence |
   |---|---|---|
   | Root cause found | | |
   | Minimal patch applied | | |
   | No visual design change | YES | |
   | No SQL/auth/shape change | YES | |
   | Git diff / Rollback provided | | |
   | User live validation pending | YES | User only |
32. **Kod Kalitesi ve Kanıt Zorunluluğu:** Değişiklik uygulandıktan hemen sonra (push öncesi) `python -m py_compile` ile derleme/sözdizimi kontrolü (Syntax Check) yapılacaktır. Raporda `git diff` ve `git status` kanıtları sunulacaktır.
33. **Live Validation Kuralı:** Canlı doğrulamayı yalnız kullanıcı yapabilir. Ajan şunu diyemez: "Canlıda test ettim", "UI canlıda düzeldi". Ajan sadece Local/static kanıt verebilir.
34. **"Dry-Run" (Provalı Çalıştırma) Kuralı:** Toplu veri güncelleme, silme (migration vb.) scriptler yazıldığında zorunlu olarak bir `--dry-run` modu olacaktır. Ajan önce dry-run çalıştırıp kanıt sunacaktır.
35. **Loglama Standartları Sözleşmesi:** Loglar standart bir formatta tutulacaktır: `[Tarih-Saat] [Modül] [Severity: INFO/WARN/ERROR] [User_ID] - Aksiyon/Hata Detayı`
36. **Otonom Terminal Komutu Kısıtlaması:** Okuma/durum komutları serbesttir ancak sistemi değiştirecek çalıştırılabilir dosyalar (`python migrate.py`, `npm run build` vb.) kullanıcı onayı olmadan çalıştırılamaz.

## BÖLÜM 6: PROJEYE ÖZEL ENTEGRASYONLAR
37. **🚨 3rd Party API ve BİM Entegrasyon Kuralı `(it_inventory)`:** BİM gibi 3. Parti sistemlere Python ile istek atarken aşağıdaki iki kural ölümcüldür:
    1. Parametre İsmi: `RunCommand` isteği gönderirken gönderilecek metin `Command` değil **`Commands`** (s harfiyle) olmalıdır. (Silent Failure önlemi).
    2. URL Encode Boşluk Karakteri (%20): Python varsayılan boşlukları `+` yapar. `urllib.parse.urlencode` fonksiyonunda muhakkak `quote_via=urllib.parse.quote` kullanılarak boşluklar `%20` şeklinde kodlanmalıdır. Aksi halde Linux makinesinde base64 komutlarınız bozulur.
38. **Modül Sahipliği `(it_inventory)`:** Kabul edilen domain ownership (Dashboard, Envanter, Bilgi Bankası, Yazıcılar, Tutanaklar vb.) korunur. Bir modül başka modülün tablosuna yazıyorsa `FOREIGN_WRITE` olarak raporlanır ve izinsiz taşınmaz.
39. **Dashboard'un Yaşayan Modül Olması `(it_inventory)`:** Diğer modüllerde veri yapısı değiştiğinde Dashboard modülü de eşzamanlı incelenecek ve bozulmadığı garanti edilecektir.
40. **Kullanıcılar Modülü Kuralları `(it_inventory)`:** `users` tablosu güncel schema ile çalışacak. Liste görünmüyor diye database migration yapılmaz. Sorunlar Click -> JS -> endpoint -> route zincirinde aranır.
41. **DevOps / Sistem Yönetim Merkezi Kalıntıları `(it_inventory)`:** Daha önce eklenen devops_engine yapısı yük bindiriyorsa ayrı kapsamda ele alınır. Başka işin içinde temizlenmez.

**ANAYASANIN ÖZETİ:**
Yazılı onay olmadan madde silinmez! Kanıtsız başarı yok, kapsam dışı değişiklik yok, görsel tasarıma dokunmak yok, SQL/auth izinsiz yok, sıfır çıplak SQL, önce rapor sonra minimal patch, atomik commit bütünlüğü, ortalıkta çöp bırakmak yok, 3rd party API parametreleri harfiyen doğru encode edilecek.
