# IT Inventory System Çalışma Anayasası (v2.0)

Aşağıdaki anayasa, sistemin "Hastane-Grade Production Sistemi" standartlarında, geri alınabilir ve minimum riskli olarak yönetilmesi için kategorize edilmiş ve geçmiş deneyimlere (hafızaya) dayalı olarak güncellenmiştir.

## KATEGORİ 1: TEMEL FELSEFE VE AJAN DAVRANIŞI
1. **Ana Mantık:** Amaç hızlıca kurcalamak değil; kanıtlı, geri alınabilir ve izlenebilir değişiklik yapmaktır. Ajan her zaman Beyaz Şapkalı Hacker (Güvenlik-first), Sistem Analisti (Domino etkisini hesaplar) ve Simetri Bekçisi (Çöp temizler, düzeni korur) gibi davranır.
2. **Scope Lock (Kapsam Kilidi):** Her işte kapsam net yazılır. Yan sorun görülürse raporlanır ancak kullanıcı onayı olmadan düzeltilmez (Örn: Yazıcı sekmesinde çalışırken Envantere dokunulmaz).
3. **Stop / Hard Stop:** Bilinmeyen durum, şüpheli sonuç, schema uyumsuzluğu, eksik kanıt veya beklenmeyen dosya değişikliği varsa İŞLEM DURDURULUR ve onay istenir (`NEEDS_USER_APPROVAL`).

## KATEGORİ 2: MİMARİ VE KLASÖR DÜZENİ
4. **🌟 YILDIZLI KURAL: KESİN DOSYA/KLASÖR YAPISI (Root Klasör Kilidi) 🌟**
   Sistemin kök (root) dizini SADECE VE SADECE aşağıdaki dosya ve klasörlerden oluşabilir:
   - **İzin Verilen Klasörler:** `.git`, `.vscode`, `__pycache__`, `backups/`, `core/`, `database/`, `docs/`, `frontend/`, `logs/`, `modules/`, `monitoring/`, `reports/`, `static/`, `tools/`, `uploads/`
   - **İzin Verilen Dosyalar:** `baslat.bat`, `githup_guncel_yukle.bat`, `guncelle_ve_baslat.bat`, `verileri_yonet.bat`, `index.html`
   Bu liste dışındaki her şey **İHLAL** kabul edilir ve ait olduğu alt klasöre taşınmalıdır.
5. **[YENİ] Dosya Yolu Taşıma ve Import Kilidi:** Eğer bir dosya, resim (örn: `logo`, `site_gorselleri`) veya script bir klasörden diğerine taşınırsa, proje içindeki (HTML, JS, Python, `.env`) tüm `path`, `src`, `href` ve `import` referansları KESİNLİKLE güncellenecek ve derhal test (Syntax Check) edilecektir.
6. **Çöp Temizliği:** Analiz/test için oluşturulan geçici dosyalar (örn: temp_test.py, dump.json) iş bitiminde *derhal* silinir. Çöp bırakmak KESİNLİKLE yasaktır.

## KATEGORİ 3: KESİN YASAKLAR VE GÖRSEL TASARIM
7. **🌟 YILDIZLI KURAL: GÖRSEL TASARIM KİLİDİ 🌟**
   Görsel tasarıma, CSS’e, layout’a, renk/font/spacing/modal/card/button görünümüne dokunmak **KESİNLİKLE YASAKTIR**.
   UI bug varsa sadece veri bağlama (data binding), endpoint çağrısı, logic ve field mapping düzeltilebilir. Görünüm (Arayüz) %100 aynı kalacaktır.
8. **Kesin Yasaklar:**
   - SQL schema/migration kullanıcı onayı olmadan YASAKTIR. Yeni tablo/kolon/index yok.
   - Auth/login/session/JWT değişikliği YASAKTIR.
   - API response şeklini (shape) değiştirmek YASAKTIR (Eskiden liste dönen yer obje dönemez).
   - `git push --force`, `git reset --hard` gibi agresif komutlar YASAKTIR.
   - "Canlı test yaptım" iddiası YASAKTIR (Canlı test sadece kullanıcıya aittir).

## KATEGORİ 4: VERİTABANI VE GÜVENLİK
9. **Sıfır Çıplak SQL (No Raw SQL):** SQL Injection koruması gereği, veritabanı sorguları ORM veya güvenli Query Builder ile yapılacaktır. Çıplak SQL yazılacaksa parametrik (`?`, `%s`) olmak ZORUNDADIR.
10. **Soft Delete Kuralı:** Hiçbir veri `DELETE` komutuyla (hard-delete) tamamen silinmez. Tablolarda `is_active` veya `is_deleted` kolonları kullanılarak ön yüzden gizlenir.
11. **Master Excel Koruması:** `database/SQL_Server_Export_Final.xlsx` dokunulmazdır. Yazılamaz, silinemez, üzerine kayıt yapılamaz. Sadece okunabilir (Read-Only).
12. **Veritabanı İzleme Kolonları Zorunluluğu:** Tüm yeni tablolarda `created_at`, `last_edit_date`, `last_edit_user`, `is_deleted`, `archive_date`, `deleted_at` sütunları zorunlu olarak yer alır.
13. **Rate Limiting:** Sistemi kilitleyebilecek ağır veritabanı işlemleri veya toplu rapor üretimlerinde sınırlandırma uygulanmalıdır.

## KATEGORİ 5: KODLAMA, HATA YÖNETİMİ VE ENTEGRASYONLAR
14. **Sessiz Hata Yutma Yasağı (Silent Failure):** Kodda asla `except Exception:` ile hata gizlenemez. Backend'e loglanıp frontend'e standart hata fırlatılmalıdır.
15. **Syntax Check Kuralı:** Python değişiklikleri sonrası muhakkak sözdizimi doğrulaması (Örn: `python -m py_compile dosya.py`) yapılır.
16. **[YENİ] Türkçe Karakter ve Encoding Kuralı:** Frontend (HTML/JS), veritabanı kayıt işlemleri ve PowerShell / `.bat` çıktılarında Türkçe karakterlerin bozulmasını önlemek için standart `UTF-8` encoding kullanılması ZORUNLUDUR. Dosya okuma/yazma işlemlerinde (`encoding='utf-8'`) charset açıkça belirtilir.
17. **3rd Party API (BİM) ve Encode Kuralı:** BİM gibi legacy sistemlere istek atılırken `Commands` (s harfi ile) parametresi kullanılır. Boşluk karakterleri `urllib.parse.quote` ile kesinlikle `%20` formatında kodlanmalıdır, aksi takdirde hedef sunucuda base64 scriptler bozulur.
18. **Atomic Commit & Uyum:** Bir API endpoint'i değiştiyse onu çağıran Frontend kodu da **AYNI COMMIT İÇİNDE** düzeltilir. Sistem asla "Backend hazır, Frontend bozuk" bırakılamaz.

## KATEGORİ 6: GITHUB, TEST VE DEVİR TESLİM
19. **[YENİ] GitHub Senkronizasyon ve Timeout Retry Kuralı:** Çalışmalar bitince KESİNLİKLE `git push origin staging-safe-release` ile gönderilecektir. Eğer GitHub tarafında ağ yoğunluğundan 'Timeout 408' veya 'RPC Failed' hatası yaşanırsa, ajan pes etmeyip push işlemini arka planda **tekrar deneyecektir (Retry)**. Local ile origin eşitliği kanıtlanmadan işlem başarılı sayılmaz.
20. **Önce Rapor, Sonra Patch:** Teknik işlerde önce "Kök sebep nedir? Etkilenen 3 alan nedir?" raporu verilir, onay alınırsa koda geçilir. Toplu DB güncellemelerinde **Dry-Run** (Provalı Çalıştırma) yapılarak öncelikli kanıt istenir.
21. **Ajanlar Arası Hafıza Aktarımı:** Zora sokan bir sorun çözüldüğünde `docs/HAFIZA.md` ve gerekiyorsa `docs/OZEL_KODLAR.md` güncellenecektir. Farklı ajanlara (Subagent) iş devri yapılırken `reports/islem_sonuclari.md` dosyası köprü olarak kullanılır.
22. **Final Yönlendirmesi:** Tüm aşamalar tamamlandığında standart tablo raporu verilir ve kullanıcıya *"Değişikliklerin canlıya geçmesi için sunucunuzda `guncelle_ve_baslat.bat` dosyasını çalıştırın"* uyarısı mutlaka yapılır.
