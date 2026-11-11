# IT Inventory — Projeye Özel Kurallar (v4.0 Overlay)
# Bu dosya SADECE IT_Inventory projesinde aktifken yüklenir.
# Evrensel kurallar "vefa-anayasa" plugin'inden (Global Core) otomatik gelir.

## 1. Kök Dizin Kilidi
Sistemin root dizini SADECE aşağıdaki dosya ve klasörlerden oluşabilir:
- **Klasörler:** `.git`, `.agents`, `core/`, `database/`, `docs/`, `frontend/`, `logs/`, `modules/`, `monitoring/`, `ssl/`, `static/`, `tools/`, `uploads/`
- **Dosyalar:** `baslat.bat`, `githup_guncel_yukle.bat`, `guncelle_ve_baslat.bat`, `verileri_yonet.bat`, `index.html`, `sw.js`, `.gitignore`
- Bu listede olmayan her şey **İHLAL**dir ve ait olduğu alt klasöre taşınmalıdır.

## 2. SQL Schema Kilidi
Güncel SQL schema tek kaynak kabul edilir. Kolon tahmini yapılmaz.
- Eski kolonlar (mahal_kodu, keyos_mahal, sahada, depo, arizali vb.) yasaktır. Ortak lokasyon anahtarı `location_code`'dur.
- Tüm tablolarda şu 6 izleme kolonu zorunludur: `created_at`, `last_edit_date`, `last_edit_user`, `is_deleted`, `archive_date`, `deleted_at`.
- **Tablo Şeması:** audit_logs, pcs, queing_machines, tablets, technical_notes, closure_notes, troubleshooting_notes, monitors, printers, barcode_printers, barcode_readers, scanners, printer_service, shared_areas, printer_service_history, depot_items, consumable_items, mahal_list, user_activity_log, refresh_tokens, users.

## 3. Master Excel Koruması
`database/SQL_Server_Export_Final.xlsx` → dokunulmaz! Yazılamaz, silinemez. Yazma girişimi: CRITICAL FAIL.

## 4. BİM 3rd Party API Kuralı
- `RunCommand` isteği: parametre adı `Commands` (s harfiyle!), `Command` değil.
- URL boşluk encode: `urllib.parse.urlencode` fonksiyonunda `quote_via=urllib.parse.quote` ile `%20` kullanılır. `+` yasaktır.

## 5. Modül Sahipliği
Dashboard, Envanter, Bilgi Bankası, Yazıcılar, Tutanaklar vb. domain ownership korunur. Bir modül başka modülün tablosuna yazıyorsa `FOREIGN_WRITE` olarak raporlanır.

## 6. Dashboard Eşzamanlı Güncelleme
Diğer modüllerde veri yapısı değiştiğinde Dashboard modülü de incelenir ve bozulmadığı garanti edilir.

## 7. Users Modülü
`users` tablosu güncel schema ile çalışır. Liste görünmüyor diye migration yapılmaz. Sorunlar Click → JS → endpoint → route zincirinde aranır.

## 8. DevOps Engine Kalıntıları
Eski devops_engine yapısı ayrı kapsamda ele alınır. Başka işin içinde temizlenmez.

## 9. Frontend-Backend Enum/Mapping Uyumu
Frontend'den gelen cihaz/durum tanımları Backend'de `TABLE_MAP` eşlemesinden geçmelidir. Eşleşme hatasında varsayılan tabloya sessiz yazma → veri bozulması tehlikesi. Önce mapping doğrulanır.

## 10. Taslak Cihaz (Draft) ve Otomatik Arşivden Çıkarma
Eksik veriyle (Seri No veya MAC yok) gelen cihazlar `is_deleted = 1` (Arşiv/Taslak) olarak eklenir. Bilgileri doldurulduğunda update işlemi `is_deleted = 0` yapar. Silme-ekleme döngüsü yasaktır.

## 11. Boş Veri Placeholder ("0") UI Kuralı
Veritabanında IP, MAC, Seri No'da `0` veya `"0"` → "veri yok" demektir. Frontend'de `0` gösterilmez; yerine `-` (tire) veya boş render edilir.

## 12. Kesin ve Hedefli Arama (Strict Search)
Tüm alanları string'e çevirip global arama yapmak yasaktır. Arama sadece hedef kolonlar (Cihaz No, Mahal, IP) üzerinden yapılır.

## 13. Performans / Sekme Sistemi
Sekme grubu modüllerde tüm veriler aynı anda çekilmez. Aktif alt sekmenin verisi çekilir, tıklamalarda memory cache kullanılır.

## 14. Hafıza ve Rapor Dizinleri
- `docs/HAFIZA.md` ve `docs/OZEL_KODLAR.md` proje içi referans dosyalarıdır.
- Harici raporlar: `C:\Users\MUHAMMED-VEFA-IS\.gemini\antigravity\scratch\Antigravity_Genel_Hafiza_Yedek\IT_Inventory_Raporlar.md`
- Sonuç ZIP'leri: `C:\Users\MUHAMMED-VEFA-IS\.gemini\antigravity\scratch\SONUÇ_ZİPLERİ`

## 15. Devir Teslim Protokolü
Farklı sohbetlerde çalışılırken son durum harici hafıza raporuna yazılarak devir yapılır. Projenin içine (reports/) kayıt yapılmaz.
