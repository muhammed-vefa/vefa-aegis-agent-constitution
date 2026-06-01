# Antigravity Proje Hafızası (HAFIZA.md)

Bu dosya, yapay zeka ajanlarının (Antigravity) geçmişte çözdüğü spesifik sorunları, karşılaştığı tuzakları ve uyguladığı özel çözümleri unutmaması için tasarlanmış **Kalıcı Ortak Hafıza** (Knowledge Base) dosyasıdır.

**KURAL:** Ajan, bir bug'a müdahale etmeden veya "bu sorunu ilk kez görüyorum" yanılgısına düşmeden önce mutlaka bu dosyadaki kayıtları taramalıdır.

## 📝 Kronik Sorunlar ve Çözüm Arşivi

### [29.05.2026] - DevOps Engine Hayalet Import Hatası
* **Sorun:** Sistem başlatılırken (veya yetki kontrolünde) `No module named 'devops_engine'` hatası yaşanması.
* **Kök Neden:** `devops_engine` yapısının projeden silinmesine rağmen, `tools/main.py` içinde startup kontrolü ve `core/permissions.py` içinde safe_mode kontrolü için hala import edilmeye çalışılması.
* **Çözüm:** Kalan tüm import ve check (kontrol) satırları silinerek sistem temizlendi. Bu modül bir daha aranmamalıdır.

### [29.05.2026] - Toplu Yazıcı Ekleme/Kaldırma ve İkame Yazıcı Otomasyonu
* **İşleyiş Özeti:** Sistem, toplu yazıcı işlemlerini BIM'in API'si (`Handler.ashx`) üzerinden gerçekleştirir. Frontend (`UI_controller.js` içindeki `executeBatchPrinterAction` ve `handleAutomaticPrinterSwap`), seçilen PC'leri döngüyle **tek tek** işleyip her biri için backend'in `/printers/batch_action` rotasına istek atar. Backend (`printers_printers.py`), gelen PC ID'siyle veritabanından **anlık ve güncel IP adresini** çeker ve BIM API'ye `IpAddress` parametresi olarak iletir.
* **Kritik Payload Sözleşmesi:** Frontend'in yollayacağı JSON yapısı mutlaka backend'in beklentisiyle eşleşmelidir:
  `{ action: "add"|"remove", bim_function: "AddPrinter"|"RemovePrinter", command: "PR-001/01"|"PR-001", targets: [{type: "pc", value: <pc_id>}] }`
* **Geçmiş Tuzaklar ve Notlar:**
  1. **Hayalet Başarı (Sessiz Hata):** Geçmişte Frontend `targets` yerine `ips` and `action` göndermediği için, backend listeyi boş sanıp işlem yapmadan `success: true` dönüyordu. Bu payload uyumsuzluğu çözüldü.
  2. **İşletim Sistemi:** Hastane uç birimleri (PC'ler) **KeyOS (Pardus/Linux) tabanlıdır**. Dolayısıyla PowerShell veya CMD komutları ile (`ExecuteCommand`) Windows'a özgü arka kapı kodları çalışmaz. Kaldırma (Remove) işlemleri için BIM'in standart `RemovePrinter` parametreleri kullanılmaya devam edilmelidir.

### [29.05.2026] - Haftalık Mahal Değişikliği Envanter Raporu (PDF)
* **İşleyiş Özeti:** Sistem, son 7 gün içinde mahali (`location_code` veya `keyos_location`) değiştirilen tüm IT cihazlarının (Bilgisayar, Tablet, Sıramatik, Yazıcı vb.) bir listesini raporlar. 
* **Backend Endpoint:** `/api/inventory/weekly_location_report` (GET, `@require_auth` yetkisi gerektirir). `audit_logs` tablosunu `field_name IN ('location_code', 'keyos_location')` ve `timestamp >= DATEADD(day, -7, GETDATE())` kriterleriyle sorgular, ardından `mahal_list` tablosunu kullanarak eski ve yeni mahal kodlarını anlaşılır mahal adlarına dönüştürür.
* **Frontend Entegrasyonu:** Kullanıcı profil dropdown menüsüne "Envanter Haftalık Rapor" butonu (`#menu-weekly-report`) eklenmiştir. Tıklandığında, `jsPDF` ve `jsPDF-AutoTable` kütüphanelerini kullanarak detaylı yatay (landscape) PDF raporu oluşturup indirir.
* **Dosya Değişiklikleri:**
  - [inventory_core.py](file:///c:/Users/MUHAMMED-VEFA-IS/IT_Inventory/modules/inventory_core.py) (Yeni endpoint)
  - [index.html](file:///c:/Users/MUHAMMED-VEFA-IS/IT_Inventory/index.html) (Buton eklemesi)
  - [UI_controller.js](file:///c:/Users/MUHAMMED-VEFA-IS/IT_Inventory/frontend/UI_controller.js) (Frontend api çağrısı ve PDF oluşturma fonksiyonu)

### [01.06.2026] - Canlı Sunucu Konsolu (Real-Time Terminal Stream) Entegrasyonu
* **İşleyiş Özeti:** Admin kullanıcıların sunucu üzerinde çalışan terminal çıktısını web arayüzünden canlı izleyebilmesi için backend stdout akışı logs klasörüne aktarıldı ve 2 saniyelik interval ile tail api'sine bağlanarak real-time izleme sağlandı.
* **Backend Logger:** `tools/gui_launcher.py` python sunucusunun `subprocess` pipe çıktılarını utf-8 formatında `logs/server_console.log` dosyasına yazar. `modules/admin_reports.py` içerisindeki `resolve_file_id` yapısı güncellenerek dosya henüz bulunmuyorsa (development ortamında GUI olmadan çalıştırıldığında) 400 hatası dönmek yerine dosyayı otomatik oluşturması ve ilk akış satırını eklemesi sağlandı.
* **Frontend Controller:** `UI_controller.js` içerisine `toggleLiveConsoleStream`, `startLiveConsoleStream` ve `stopLiveConsoleStream` fonksiyonları eklendi. Canlı yayının aktifliğini simgelemek üzere `.live-pulse` animasyonu ve `.btn-live-active` stilleri `style.css`'e dahil edildi. Kullanıcı sekme değiştirdiğinde (`navigateTo`) veya sol menüden başka bir rapora tıkladığında canlı interval otomatik sonlandırılarak bellek/ağ sızıntısı engellendi.

---

## 🖥️ Önemli Kodlar ve Entegrasyon API Protokolleri

### 1. BİM Entegrasyonu (Yazıcı Ekleme / Kaldırma) API İstekleri
Sistem, yazıcı ekleme ve kaldırma işlemleri için Kocaeli Sağlık Hizmetleri BİM sunucusundaki `Handler.ashx` endpoint'i ile haberleşir.

#### A. Giriş (Login) Aşaması
BİM API üzerinde işlem yapabilmek için önce bir oturum (session ID) alınması gerekir:
* **URL**: `http://bim.kocaelish.com/Handler.ashx`
* **Yöntem**: POST
* **İstek Gövdesi (Form Data / URL Encoded)**:
  ```json
  {
    "Functions": "Login",
    "UserName": "<bim_user>",
    "Password": "<bim_pass>"
  }
  ```
* **Yanıt**: Başarılı durumda doğrudan session token string (örn. `ipa_session_id`) döndürülür. Hata durumunda ise `"Error"` string döner.

#### B. Yazıcı Ekleme (AddPrinter)
Bilgisayara yeni bir ağ yazıcısı tanımlamak için gönderilen istek:
* **URL**: `http://bim.kocaelish.com/Handler.ashx`
* **Yöntem**: POST
* **İstek Başlıkları (Headers)**:
  * `IPASession`: `<Login aşamasında alınan session_id>`
  * `User-Agent`: `Mozilla/5.0 (Windows NT 10.0; Win64; x64)...`
  * `Referer`: `http://bim.kocaelish.com/`
  * `Origin`: `http://bim.kocaelish.com`
* **İstek Gövdesi (Form Data / URL Encoded)**:
  ```json
  {
    "Functions": "AddPrinter",
    "UserName": "<bim_user>",
    "IPAddress": "<hedef_cihaz_ip>",
    "PrinterName": "PR-001/01"  // Tanımlanacak yazıcı kodu ve kuyruğu (Örn: PR-001/01)
  }
  ```

#### C. Yazıcı Kaldırma (RemovePrinter)
Bilgisayardan tanımlı bir ağ yazıcısını silmek için gönderilen istek:
* **URL**: `http://bim.kocaelish.com/Handler.ashx`
* **Yöntem**: POST
* **İstek Başlıkları**: Aynı (`IPASession`, `User-Agent`, `Referer`, `Origin`)
* **İstek Gövdesi (Form Data / URL Encoded)**:
  ```json
  {
    "Functions": "RemovePrinter",
    "UserName": "<bim_user>",
    "IPAddress": "<hedef_cihaz_ip>",
    "PrinterName": "PR-001"  // Kaldırılacak yazıcı adı (Örn: PR-001)
  }
  ```

---

### 2. Backend Toplu İşlem Rotası (Batch Action)
Uygulama sunucusunun kendi API'si üzerinden toplu eylemleri tetiklemek için kullanılan rota ve payload yapısı.

* **Rota**: `/printers/printers/batch_action` (veya `/printers/batch_action`)
* **Yöntem**: POST
* **Yetkilendirme**: `@require_editor`
* **Gönderilen JSON Verisi**:
  ```json
  {
    "action": "add" | "remove",
    "bim_function": "AddPrinter" | "RemovePrinter",
    "command": "PR-001/01" | "PR-001",
    "printer_id": <yazici_id_veya_null>,
    "targets": [
      { "type": "pc", "value": <hedef_pc_veritabani_id> }
    ],
    "user": "<aktif_kullanici_adi>",
    "bim_user": "<bim_kullanici_adi>",
    "bim_pass": "<bim_sifresi>"
  }
  ```

---

### 3. İkame Yazıcı Değişim Otomasyonu (Automatic Printer Swap)
Bir yazıcı arızalandığında veya bakıma alındığında, o yazıcıya bağlı olan tüm bilgisayarları yeni (ikame) yazıcıya geçirmek için tetiklenen frontend akışı (`frontend/UI_controller.js -> handleAutomaticPrinterSwap`):

1. **Hedef Tespiti**:
   Veritabanında `bagli_yazicilar` kolonunda eski yazıcı kodu (örn: `PR-001`) geçen bilgisayarlar filtrelenir.
2. **Kaldırma İsteği (Remove Old)**:
   Eski yazıcıyı kaldırmak için `/printers/printers/batch_action` endpoint'ine şu payload gönderilir:
   ```json
   {
       "action": "remove",
       "bim_function": "RemovePrinter",
       "command": "<eski_yazici_kodu>", // Örn: PR-001
       "printer_id": null,
       "targets": [{"type": "pc", "value": <pc_id>}],
       "user": "<aktif_kullanici>",
       "bim_user": "<bim_user>",
       "bim_pass": "<bim_pass>"
   }
   ```
3. **Ekleme İsteği (Add Substitute)**:
   Yeni ikame yazıcıyı kurmak için aynı endpoint'ye `/01` ekiyle ekleme payload'ı gönderilir:
   ```json
   {
       "action": "add",
       "bim_function": "AddPrinter",
       "command": "<yeni_yazici_kodu>/01", // Örn: PR-002/01
       "printer_id": null,
       "targets": [{"type": "pc", "value": <pc_id>}],
       "user": "<aktif_kullanici>",
       "bim_user": "<bim_user>",
       "bim_pass": "<bim_pass>"
   }
   ```

---

### 4. KeyOS MGT Doğrudan Güncelleme (Direct Update) API ve Algoritması

Sistem, bilgisayar envanter kartı düzenlenirken kullanıcının kendi yetkili hesabı ile KeyOS MGT sunucusunda mahal adı ve hostname bilgilerini doğrudan güncellemesini sağlar.

#### A. Backend Algoritması (`/keyos/update`)
- **Rota**: `/api/keyos/update` (POST, `@require_auth` gerektirir)
- **Parametreler**: `{ "serial": "Cihaz Seri No", "hostname": "Yeni Hostname", "placeId": "Yeni Mahal Adı" }`
- **İşleyiş Aşamaları**:
  1. **Kullanıcı Bilgileri**: Veritabanından aktif kullanıcının `keyos_user` ve şifreli `keyos_pass` bilgisi çekilir ve çözülür.
  2. **Giriş (Login)**: `KeyOSClient` ile KeyOS MGT (`https://keyosmgt.kocaelish.com/login`) sistemine giriş yapılır.
  3. **Cihaz Arama**: Seri numarası `getDataTable` endpoint'ine gönderilerek cihazın KeyOS üzerindeki benzersiz `computer_id` değeri tespit edilir.
  4. **Mahal Arama ve Retry**: Cihaz güncelleme sayfası (`/updateComputer?{computer_id}`) sorgulanarak select seçeneğinde hedef mahal aranır. Eğer ağ veya sunucu yükü nedeniyle mahal hemen yüklenmezse arama işlemi **3 kez tekrarlanır**.
  5. **Otomatik Mahal Ekleme**: Eğer mahal listede yoksa, `/addPlace/add` endpoint'ine POST isteği gönderilerek mahal otomatik oluşturulur. Ardından güncelleme sayfası tekrar okunarak yeni eklenen mahalin atanmış `place_id` değeri çözümlenir.
  6. **Güncelleme İşlemi**: `/updateComputer/update` endpoint'ine `id`, `serialNumber`, `placeId`, ve `hostName` parametreleri gönderilerek güncelleme tamamlanır.

#### Python Backend Kodu (`modules/keyos_service.py`):
```python
@keyos_service_bp.route('/update', methods=['POST'])
@require_auth
def update_keyos():
    try:
        data = request.json
        serial = data.get('serial')
        hostname = data.get('hostname')
        place_id_name = data.get('placeId') # Mahal ismi, örn. B-02-C1-229
        user_id = request.current_user.get('user_id')
        
        if not serial or not hostname or not place_id_name:
            return jsonify({"success": False, "error": "Seri no, hostname ve mahal bilgileri zorunludur."}), 400
            
        conn = get_db_connection()
        cursor = conn.cursor()
        cursor.execute("SELECT keyos_user, keyos_pass FROM users WHERE id = ?", (user_id,))
        row = cursor.fetchone()
        conn.close()
        
        if not row or not row[0] or not row[1]:
            return jsonify({"success": False, "error": "Profil ayarlarınızdan KeyOS MGT kullanıcı adı ve şifrenizi kaydetmelisiniz."}), 400
            
        keyos_u = row[0]
        enc_pass = row[1]
        keyos_p = decrypt_password(enc_pass)
        
        client = KeyOSClient(keyos_u, keyos_p)
        if not client.login():
            return jsonify({"success": False, "error": "KeyOS Girişi Başarısız! Lütfen KeyOS kullanıcı bilgilerinizi kontrol edin."}), 401
            
        # 3. Seri numarasını datatable üzerinden sorgula ve ID'sini bul
        api_url = KEYOS_LOGIN_URL.replace("/login", "/computers/getDataTable")
        ajax_payload = {
            'draw': 1, 'start': 0, 'length': 1000,
            'search[value]': serial, 'search[regex]': 'false'
        }
        resp_ajax = client.session.post(api_url, data=ajax_payload, timeout=30, verify=False)
        if resp_ajax.status_code != 200:
            return jsonify({"success": False, "error": "KeyOS bilgisayar tablosu sorgulanamadı."}), 500
            
        res_json = resp_ajax.json()
        data_list = res_json.get('data', [])
        computer_id = None
        target_serial = serial.strip().upper()
        for row_c in data_list:
            row_serial = str(row_c.get('serialNumber', '')).strip().upper()
            if row_serial == target_serial:
                computer_id = row_c.get('id')
                break
        
        if not computer_id:
            if len(data_list) == 1:
                computer_id = data_list[0].get('id')
            else:
                return jsonify({"success": False, "error": f"'{serial}' seri numaralı cihaz KeyOS'ta bulunamadı."}), 404

        # 4. Mahal bilgisini KeyOS edit sayfasında ara (3 kez deneme)
        edit_page_url = KEYOS_LOGIN_URL.replace("/login", f"/updateComputer?{computer_id}")
        place_id_val = None
        
        import time
        for attempt in range(1, 4):
            r_edit = client.session.get(edit_page_url, timeout=30, verify=False)
            if r_edit.status_code == 200:
                soup = BeautifulSoup(r_edit.text, 'html.parser')
                place_select = soup.find('select', attrs={'name': 'placeId'})
                if place_select:
                    for opt in place_select.find_all('option'):
                        val = opt.get('value')
                        text = opt.get_text(strip=True)
                        if text.strip().upper() == place_id_name.strip().upper():
                            place_id_val = val
                            break
            if place_id_val:
                break
            else:
                if attempt < 3: time.sleep(2.0)
                    
        # 5. Mahal bulunamadıysa ekleme yap
        if not place_id_val:
            add_place_url = KEYOS_LOGIN_URL.replace("/login", "/addPlace/add")
            add_payload = {"name": place_id_name}
            add_headers = {
                "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8",
                "X-Requested-With": "XMLHttpRequest"
            }
            body = json.dumps(add_payload)
            r_add = client.session.post(add_place_url, data=body, headers=add_headers, timeout=30, verify=False)
            
            # Eklenen mahalin ID'sini bulmak için düzenleme sayfasını tekrar sorgula
            r_edit2 = client.session.get(edit_page_url, timeout=30, verify=False)
            if r_edit2.status_code == 200:
                soup = BeautifulSoup(r_edit2.text, 'html.parser')
                place_select = soup.find('select', attrs={'name': 'placeId'})
                if place_select:
                    for opt in place_select.find_all('option'):
                        val = opt.get('value')
                        text = opt.get_text(strip=True)
                        if text.strip().upper() == place_id_name.strip().upper():
                            place_id_val = val
                            break
                            
            if not place_id_val:
                return jsonify({"success": False, "error": f"'{place_id_name}' mahali KeyOS'ta bulunamadı ve otomatik oluşturulamadı."}), 500

        # 6. Bilgisayar güncellemesini yap
        update_computer_url = KEYOS_LOGIN_URL.replace("/login", "/updateComputer/update")
        update_payload = {
            "id": str(computer_id),
            "serialNumber": serial,
            "placeId": str(place_id_val),
            "hostName": hostname
        }
        update_headers = {
            "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8",
            "X-Requested-With": "XMLHttpRequest"
        }
        body_update = json.dumps(update_payload)
        r_update = client.session.post(update_computer_url, data=body_update, headers=update_headers, timeout=30, verify=False)
        
        if r_update.status_code == 200 and "success" in r_update.text:
            return jsonify({"success": True, "message": "KeyOS başarıyla güncellendi!"})
        else:
            return jsonify({"success": False, "error": f"KeyOS Güncelleme Sunucu Hatası: {r_update.text}"}), 500
    except Exception as e:
        return jsonify({"success": False, "error": f"Güncelleme hatası: {str(e)}"}), 500
```

#### B. Frontend Entegrasyonu (`UI_controller.js`)
- Envanter kartı düzenleme modalının footer alanında (`loadEditFormFooter`) PC türü için "KeyOS Güncelle" butonu eklenmiştir.
- Butona basıldığında `app.executeKeyOSUpdateDirect()` çağrılır. Bu fonksiyon girilen mahal kodundaki noktaları tire işaretine çevirir (örn. `B.02.C1.229` -> `B-02-C1-229`) ve istek atar.
```javascript
executeKeyOSUpdateDirect: async function() {
    const btn = document.getElementById('btn-keyos-update-direct');
    const pcSerial = document.getElementById('edit-pc_serial') ? document.getElementById('edit-pc_serial').value : '';
    const hostname = document.getElementById('edit-hostname') ? document.getElementById('edit-hostname').value : '';
    const locationCodeInput = document.getElementById('edit-location_code');
    let rawPlaceId = locationCodeInput ? locationCodeInput.value : '';
    
    const item = this.state.inventory.find(i => i.id == this.state.editingId);
    const serial = pcSerial || (item ? item.pc_serial : '');
    
    if (!serial) return this.showToast('HATA: Cihaz seri numarası bulunamadı.', 'error');
    if (!hostname) return this.showToast('HATA: Cihaz hostname bilgisi bulunamadı.', 'error');
    if (!rawPlaceId) return this.showToast('HATA: Mahal bilgisi bulunamadı.', 'error');
    
    const activeUser = this.state.activeUser;
    if (!activeUser || !activeUser.keyos_user) {
        return alert('Lütfen profil ayarlarınızdan KeyOS MGT kullanıcı adı ve şifrenizi kaydedin.');
    }

    // Mahal adını noktalı formattan tireli formata çevir
    const placeId = rawPlaceId.replace(/\./g, '-').trim().toUpperCase();

    btn.disabled = true;
    const origText = btn.innerHTML;
    btn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Güncelleniyor...';
    
    try {
        const resp = await this.apiRequest('/keyos/update', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                serial: serial,
                hostname: hostname,
                placeId: placeId
            })
        });
        
        if (resp && (resp.success || resp.message)) {
            this.showToast('KeyOS bilgileri başarıyla güncellendi.', 'success');
        } else {
            throw new Error(resp.error || 'Bilinmeyen bir hata oluştu.');
        }
    } catch (e) {
        alert('KeyOS Güncelleme Hatası: ' + e.message);
    } finally {
        btn.disabled = false;
        btn.innerHTML = origText;
    }
}
```

---

### 5. CUPS Yazıcı Mahal ve Lokasyon Güncelleme (Update Mahal / Modify Location) API ve Algoritması

Sistem, yazıcı lokasyonunu yerel veritabanında güncellediğinde CUPS Print Server (10.241.1.21:49631) üzerindeki yazıcı mahal tanımını da senkronize eder.

#### A. Backend Algoritmaları (`modules/printers_printers.py`)

##### 1. Basit Mahal Senkronizasyonu (`/cups/update_mahal`)
- **İşlev**: SQL veritabanında `cups_location` alanını günceller ve CUPS sunucusundaki printer lokasyonunu değiştirmek için POST isteği gönderir. Başarısızlık durumunda veritabanı işlemini geri alır (rollback).
```python
@printers_printers_bp.route('/cups/update_mahal', methods=['POST'])
@require_editor
def update_cups_mahal():
    conn = get_db_connection()
    cursor = conn.cursor()
    try:
        data = request.json
        pr_no = data.get('pr_no')
        mahal = data.get('mahal')
        
        if not pr_no or not mahal:
            return jsonify({"error": "PR No ve Mahal bilgisi gereklidir."}), 400
            
        cursor.execute("INSERT INTO sync_status (operation, status, details) VALUES (?, ?, ?)", 
                       ("CUPS_SYNC", "STARTED", f"Printer: {pr_no}, New Mahal: {mahal}"))
        conn.commit()

        cursor.execute("SELECT cups_location FROM printers WHERE pr_no = ? AND is_deleted = 0", (pr_no,))
        row = cursor.fetchone()
        if not row: return jsonify({"error": "Yazıcı bulunamadı."}), 404
        old_location = row[0]

        cursor.execute("UPDATE printers SET cups_location = ? WHERE pr_no = ?", (mahal, pr_no))
        
        import requests
        cups_admin_url = f"http://10.241.1.21:49631/admin/"
        post_data = {
            "OP": "modify-printer", "PRINTER_NAME": pr_no,
            "PRINTER_LOCATION": mahal, "confirm": "Yes"
        }
        
        cups_success = False
        error_detail = ""
        for attempt in range(3):
            try:
                resp = requests.post(cups_admin_url, data=post_data, timeout=5, verify=False)
                if resp.status_code == 200:
                    cups_success = True
                    break
                else:
                    error_detail = f"Status: {resp.status_code}"
            except Exception as e:
                error_detail = str(e)
                continue
        
        if cups_success:
            conn.commit()
            cursor.execute("INSERT INTO sync_status (operation, status, details) VALUES (?, ?, ?)", 
                           ("CUPS_SYNC", "SUCCESS", f"Printer: {pr_no} synced successfully"))
            conn.commit()
            from modules.logs_manager import log_change
            log_change("printers", pr_no, pr_no, "cups_location", old_location, mahal, "system", "Admin")
            return jsonify({"success": True, "message": "SQL ve CUPS başarıyla güncellendi."})
        else:
            conn.rollback()
            cursor.execute("INSERT INTO sync_status (operation, status, details) VALUES (?, ?, ?)", 
                           ("CUPS_SYNC", "FAILED_COMPENSATED", f"Printer: {pr_no}, Error: {error_detail}"))
            conn.commit()
            return jsonify({"error": "CUPS senkronizasyonu başarısız, veritabanı işlemi geri alındı.", "details": error_detail}), 500
    except Exception as e:
        conn.rollback()
        return jsonify({"error": str(e)}), 500
    finally:
        conn.close()
```

##### 2. CUPS Gelişmiş Lokasyon Güncelleme Sihirbazı Otomasyonu (`/cups/modify_location`)
- **Gerekçe**: CUPS 2.2+ sürümleri admin panelindeki güvenlik/CSRF (org.cups.sid) kontrolleri nedeniyle tek bir POST isteğiyle lokasyon değiştirmeye izin vermeyebilir. Bu rota, CUPS'ın çok adımlı yazıcı değiştirme sihirbazını (Connection -> Details/Location -> Driver -> Finish) taklit eder:
```python
@printers_printers_bp.route('/cups/modify_location', methods=['POST'])
@require_editor
def modify_cups_location():
    try:
        data = request.json
        pr_no = data.get('pr_no')
        new_location = data.get('location')
        
        if not pr_no or not new_location:
            return jsonify({"error": "PR No ve Yeni Mahal bilgisi gereklidir."}), 400
            
        import requests, base64
        from bs4 import BeautifulSoup
        
        session = requests.Session()
        cups_user = os.getenv("CUPS_USER", "root")
        cups_pass = os.getenv("CUPS_PASS", "change_me_immediately")
        
        auth_str = f"{cups_user}:{cups_pass}"
        b64_auth = base64.b64encode(auth_str.encode('utf-8')).decode('utf-8')
        session.headers.update({'Authorization': f'Basic {b64_auth}'})
        
        # Step 0: Yazıcı sayfasını aç ve modify formunu (ve CSRF sid değerini) bul
        printer_url = f"http://10.241.1.21:49631/printers/{pr_no}"
        r0 = session.get(printer_url, verify=False, timeout=10)
        if r0.status_code != 200:
            return jsonify({"error": f"Yazıcı sayfası açılamadı (HTTP {r0.status_code})"}), 500
            
        soup0 = BeautifulSoup(r0.text, 'html.parser')
        modify_form = soup0.find(lambda tag: tag.name == 'form' and 'modify-printer' in str(tag))
        if not modify_form:
            return jsonify({"error": "Modify Printer formu bulunamadı. Yazıcı adı yanlış olabilir."}), 500
            
        post_url = "http://10.241.1.21:49631" + modify_form.get('action', '/admin/')
        data0 = {}
        for inp in modify_form.find_all('input'):
            if inp.get('name') and inp.get('value') is not None:
                data0[inp.get('name')] = inp.get('value')
        data0['OP'] = 'modify-printer'
                
        # Step 1: Bağlantı Seçim Sayfasına Geç
        r1 = session.post(post_url, data=data0, verify=False, timeout=10)
        soup1 = BeautifulSoup(r1.text, 'html.parser')
        form1 = soup1.find(lambda tag: tag.name == 'form' and tag.get('action') and '/admin' in tag.get('action'))
        if not form1: return jsonify({"error": "Sihirbaz Adım 1'e geçilemedi."}), 500
            
        data1 = {}
        for inp in form1.find_all('input'):
            if inp.get('type', '').lower() in ['radio', 'checkbox'] and not inp.has_attr('checked'): continue
            if inp.get('name') and inp.get('value') is not None and inp.get('type', '').lower() != 'submit':
                data1[inp.get('name')] = inp.get('value')
        for sel in form1.find_all('select'):
            name = sel.get('name')
            selected = sel.find('option', selected=True)
            data1[name] = selected.get('value') if selected else sel.find_all('option')[0].get('value')
        submit_btn1 = form1.find('input', type='submit')
        if submit_btn1 and submit_btn1.get('name'):
            data1[submit_btn1.get('name')] = submit_btn1.get('value')
        data1['printer_name'] = pr_no
        data1['OP'] = 'modify-printer'
                
        # Step 2: Detay ve Mahal Sayfasına Geç
        r2 = session.post(post_url, data=data1, verify=False, timeout=10)
        soup2 = BeautifulSoup(r2.text, 'html.parser')
        form2 = soup2.find(lambda tag: tag.name == 'form' and tag.get('action') and '/admin' in tag.get('action'))
        if not form2: return jsonify({"error": "Sihirbaz Adım 2'ye geçilemedi."}), 500
            
        data2 = {}
        for inp in form2.find_all('input'):
            if inp.get('type', '').lower() in ['radio', 'checkbox'] and not inp.has_attr('checked'): continue
            if inp.get('name') and inp.get('value') is not None and inp.get('type', '').lower() != 'submit':
                data2[inp.get('name')] = inp.get('value')
        for sel in form2.find_all('select'):
            name = sel.get('name')
            selected = sel.find('option', selected=True)
            data2[name] = selected.get('value') if selected else sel.find_all('option')[0].get('value')
        submit_btn2 = form2.find('input', type='submit')
        if submit_btn2 and submit_btn2.get('name'):
            data2[submit_btn2.get('name')] = submit_btn2.get('value')
                
        # Yeni lokasyon bilgisini buraya enjekte et
        data2['PRINTER_LOCATION'] = new_location
        data2['printer_name'] = pr_no
        data2['OP'] = 'modify-printer'
                
        # Step 3: Sürücü Seçim Sayfasına Geç
        r3 = session.post(post_url, data=data2, verify=False, timeout=10)
        soup3 = BeautifulSoup(r3.text, 'html.parser')
        form3 = soup3.find(lambda tag: tag.name == 'form' and tag.get('action') and '/admin' in tag.get('action') and not ('enctype' in tag.attrs and 'multipart' in tag.attrs['enctype']))
        if not form3:
            form3 = soup3.find(lambda tag: tag.name == 'form' and tag.get('action') and '/admin' in tag.get('action'))
        if not form3: return jsonify({"error": "Sihirbaz Adım 3'e geçilemedi."}), 500
            
        data3 = {}
        for inp in form3.find_all('input'):
            if inp.get('type', '').lower() in ['radio', 'checkbox'] and not inp.has_attr('checked'): continue
            if inp.get('name') and inp.get('value') is not None and inp.get('type', '').lower() != 'submit':
                data3[inp.get('name')] = inp.get('value')
        for sel in form3.find_all('select'):
            name = sel.get('name')
            selected = sel.find('option', selected=True)
            data3[name] = selected.get('value') if selected else sel.find_all('option')[0].get('value')
        submit_btn3 = form3.find('input', type='submit')
        if submit_btn3 and submit_btn3.get('name'):
            data3[submit_btn3.get('name')] = submit_btn3.get('value')
        data3['printer_name'] = pr_no
        data3['OP'] = 'modify-printer'
                
        # Step 4: Sonuç ve Kaydetme
        r4 = session.post(post_url, data=data3, verify=False, timeout=10)
        soup4 = BeautifulSoup(r4.text, 'html.parser')
        blockquote = soup4.find('blockquote')
        
        is_success = False
        if "successfully" in r4.text.lower() or "successful" in r4.text.lower() or "has been modified" in r4.text.lower():
            is_success = True
        elif r4.status_code == 200 and not blockquote:
            is_success = True
            
        if is_success:
            return jsonify({"success": True, "message": f"{pr_no} CUPS lokasyonu '{new_location}' olarak güncellendi."})
        else:
            err_msg = blockquote.text.strip() if blockquote else "Bilinmeyen CUPS Hatası"
            return jsonify({"error": f"CUPS İşlemi başarısız: {err_msg}"}), 500
    except Exception as e:
        return jsonify({"error": str(e)}), 500
```

