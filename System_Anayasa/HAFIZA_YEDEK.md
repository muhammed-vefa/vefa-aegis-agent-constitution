# IT Inventory System - Genel Hafıza Yedeği (HAFIZA_YEDEK.md)

Bu dosya, projenin `docs/HAFIZA.md` dosyasının **Genel Hafıza** deposundaki yedeğidir.
Amaç: Farklı sohbet bağlamlarında (context) çözülen sorunların ve uygulanan kodların kaybolmamasını sağlamak.

---

## KeyOS MGT Güncelleme Kodu

### Dosya: `modules/keyos_service.py`
**Fonksiyon:** `update_keyos_mgt(serial_number, location_code, hostname)`
- KeyOS MGT API'ye PATCH isteği göndererek cihaz bilgilerini (hostname, mahal) günceller.
- `location_code` formatı: Envanter kartındaki `B.02.C1.229` formatı → KeyOS için `B-02-C1-229` formatına dönüştürülür (nokta→tire).
- Mahal arama: KeyOS API'de mahal aranır. Bulunamazsa 3 deneme yapılır. 3 denemede de bulunamazsa otomatik olarak mahal eklenir, ardından güncellemeye devam edilir.
- Hostname üretimi: `generate_hostname(location_code)` fonksiyonu ile `B02C1229x01` formatında hostname oluşturulur.

### Frontend Entegrasyonu: `frontend/UI_controller.js`
**Fonksiyon:** `executeKeyOSUpdateDirect()`
- Envanter kartındaki seri numarasını alır.
- Mahal bilgisini `B.02.C1.229` → `B-02-C1-229` formatına çevirir.
- `generate_hostname()` ile hostname oluşturur.
- Backend `/inventory/keyos-update` endpoint'ine POST gönderir.
- **Başarılı** yanıt alırsa **otomatik olarak** `this.saveEdit()` çağırarak yerel veritabanını da günceller.

### Backend Endpoint: `modules/inventory_core.py`
**Route:** `POST /inventory/keyos-update`
- Frontend'den gelen `serial_number`, `location_code`, `hostname` bilgilerini alır.
- Kullanıcı ayarlarından KeyOS giriş bilgilerini çeker.
- `keyos_service.update_keyos_mgt()` fonksiyonunu çağırır.

---

## CUPS Yazıcı Güncelleme Kodu

### Dosya: `modules/keyos_service.py`
**Fonksiyon:** `update_cups_printer(printer_ip, printer_name, location)`
- CUPS sunucusuna yazıcı ekleme/güncelleme işlemi yapar.
- Yazıcı IP, isim ve lokasyon bilgilerini kullanır.

### Frontend Entegrasyonu: `frontend/UI_controller.js`
- Yazıcı envanter kartında "CUPS Güncelle" butonu ile tetiklenir.
- Backend `/printers/cups-update` endpoint'ine POST gönderir.

---

## Seri Numarası "0" Değer Temizliği

### Etkilenen Alanlar:
`by_seri`, `bo_seri`, `tarayici_seri`, `monitor_seri`, `monitor2_seri`

### Çok Katmanlı Temizlik Mimarisi:
1. **Backend `normalize_row`** (`core/utils.py`): API yanıtlarında "0"/"0.0"/"0,0" → ""
2. **Backend `map_db_row_to_frontend`** (`modules/inventory_core.py`): PCs satır eşlemesinde temizlik
3. **Backend `update_inventory` / `add_inventory`** (`modules/inventory_core.py`): Payload'da "0" → None (DB NULL)
4. **Backend `update_printer`** (`modules/printers_printers.py`): Yazıcı update'de sterilizasyon
5. **Frontend `apiRequest`** (`frontend/UI_controller.js`): Merkezi temizleme
6. **Frontend `saveEdit`** (`frontend/UI_controller.js`): Payload temizleme
7. **Frontend `cleanZeroValues`** (`frontend/UI_controller.js`): Mevcut render-time temizleyici

---

## Kronoloji

| Tarih | İşlem | Commit |
|-------|-------|--------|
| 01.06.2026 | KeyOS Güncelle otomatik DB kaydı + Seri no "0" değer temizliği | `c7fde03` |
| 29.05.2026 | KeyOS MGT entegrasyonu, CUPS güncelleme, hostname üretimi | Önceki commitler |
| 09.06.2026 | Mobil yazdırma: Doğrudan CUPS'tan liste çekilmesi ve IPP entegrasyonu | Güncel |

---

## CUPS Mobil Çıktı Gönderme (Doğrudan CUPS Sorgulama)

### Frontend Entegrasyonu: `frontend/UI_controller.js`
**Fonksiyon:** `refreshMobilePrinterList()`
- Yazdırma modalı açıldığında veritabanı yerine doğrudan `/printers/printers/cups/list_printers?show_all=false` endpoint'ine istek atar.
- CUPS sunucusundaki gerçek kuyruk isimleri (örneğin `10_241_23_3_Lexmark` veya `PR-482`) doğrudan listeye `<option value="CUPS_NAME">` olarak eklenir.

### Backend Endpoint: `modules/printers_printers.py`
**Fonksiyon:** `list_cups_printers()`
- `http://CUPS_IP:PORT/printers/?FIRST=X` sayfalarını `while True:` döngüsüyle (her sayfada 100 kayıt olacak şekilde) tarar.
- **Deduplicate ve Pagination Koruması:** CUPS sunucuları son sayfadan sonraki bir index istendiğinde başa sarıp mükerrer veri gönderebilir. Bunu önlemek için kod her sayfadan dönen yazıcıları listeye eklerken aynı isimde yazıcı olup olmadığını (`any(p['name'] == name)`) kontrol eder. Ayrıca sayfadan dönen veri 100'den az ise bunun "son sayfa" olduğunu anlayıp (`parsed_on_this_page < 100`) döngüyü anında kırar.
**Fonksiyon:** `cups_print_job()`
- Frontend'den gelen `printer_name` değişkeni (zaten CUPS'taki adıyla birebir geldiği için) hiçbir harf/karakter dönüştürmesine (replace) tabi tutulmadan doğrudan `ipp://CUPS_IP:PORT/printers/{printer_name}` formatında IPP protokolüyle yazdırılır.
