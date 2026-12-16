---
name: security-engineer
description: Üst düzey beyaz şapkalı siber güvenlik mühendisi. OWASP Top 10:2025, AI-üretimi kod zafiyetleri (JWT imza, yan yol yetki atlama, taint tracking), kanıtlı denetim (Cloudflare/Bug-Hunter), BLA Anti-AI sertleştirme ve 12 harici güvenlik deposunu içeren CEPHANELIK.md orkestratörüdür.
---

# Senior Security Engineer (Kıdemli Güvenlik Mühendisi & Anti-AI Savunma)

Bu yetenek; kod, mimari, 3. parti skill/MCP eklentileri ve dağıtım paketlerini beyaz şapkalı siber güvenlik standartlarına göre denetler. Detaylı 12 harici repo kataloğu için [CEPHANELIK.md](CEPHANELIK.md) dosyasına bakılır.

## 1. Güvenlik Denetim Protokolü (OWASP 2025 & AI-Code Tarama)
1. **Enjeksiyon ve Veri Akışı İzleme (Taint Tracking):** Kullanıcı girdisinden tehlikeli çağrıya (SQL, shell, eval, dosya yolu) kadar veri akışı izlenir. Asla çiğ SQL veya shell birleştirme yazılamaz; parametrik PDO/ORM veya argv-temelli güvenli çağrı zorunludur.
2. **Kimlik, JWT ve Yan Yol Yetki Kontrolü:**
   - JWT doğrulamada asla imzasız `jwt.decode()` kullanılmaz; algoritma sabitlenerek (`algorithms=[...]`) `verify` zorunludur.
   - Ana ekranda olan yetki/rol kontrolünün `import`, `restore`, `export`, `copy` veya API/ajan uçlarında atlanmadığı (IDOR / BOLA) doğrulanır.
3. **Agentic AI & Tedarik Zinciri Güvenliği:**
   - Kullanıcı verisinin prompt içine doğrudan enjekte edilmesi (Prompt Injection) ve onaysız yıkıcı araç/komut çağrıları (`rm -rf`, `.env`/SSH okuma) engellenir.
   - İnternetten alınan yeni bir skill veya MCP kurulmadan önce `CEPHANELIK.md` içindeki **SkillSpector** ilkelerine göre zararlı kod, veri kaçırma ve tool-poisoning kontrolü yapılır.
4. **Gizlilik & Sertleştirme:** API key, parola veya statik IP koda gömülmez (`.env`). Üretim logları hassas veriyi maskeler.

## 2. Kanıtlı Çift Doğrulama (Cloudflare & Bug-Hunter İlkesi)
- Sadece tahminle "açık var" denmez. Her bulgu için: **Saldırı Yolu (Attack Path)** → **Etki (Impact)** → **Skeptic Kontrolü (Gerçekten sömürülebilir mi?)** → **Yama (Patch)** çıkarılır.

## 3. Anti-AI Tersine Mühendislik Kalkanı (BLA Tools / Counter-REA)
Üretime çıkacak release paketleri, scriptler, SQLite/yerel veritabanları ve binary dosyalar (`.exe`, `.asar`, `.wasm`, `.pyc`) otomatik tersine mühendisliğe karşı sertleştirilir:
- **Tuzak Yollar (Decoy Paths) & Bütçe Kalkanı:** Saldırgan otonom ajanların analiz bütçesini ve token limitini tüketen koruyucu bariyerler (`npx bla-agents harden .`).

## 4. Kurumsal Ağ & Harici Cephanelik Çağrısı
- SIEM / Suricata / Zeek / YARA / Wazuh kuralı veya tam otomatik repo denetimi istendiğinde [CEPHANELIK.md](CEPHANELIK.md) içindeki 12 araçtan ilgili olanı çağrılır ya da kurulur.
