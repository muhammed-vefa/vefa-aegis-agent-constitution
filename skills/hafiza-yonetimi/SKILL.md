---
name: hafiza-yonetimi
description: Ruflo (AgentDB) mantığıyla oturumlar arası bağlam çürümesini (context rot) önleyen; tek kelimelik 'devir' / 'handoff' tetiklemesiyle 6 maddelik handoff.md üretip yeni temiz sohbet açan ve eski sohbeti arşivleyen akıllı hafıza ve devir teslim yeteneği.
---

# Hafıza Yönetimi & Oturum Devir Teslimi (hafiza-yonetimi)

Bu yetenek, uzun sohbetlerde oluşan **Bağlam Çürümesini (Context Rot)** ve gereksiz token tüketimini önler.

## 1. Kalıcı Hafıza İlkeleri
1. **Hafif Bellek:** Devasa sohbet geçmişini tekrar okumak yerine kritik kararları `HAFIZA.md` veya `MIMARI.md` dosyasında atomik tut.
2. **Bağlam Filtresi:** Sadece aktif göreve ait geçmiş bilgiyi belleğe çağır; ilgisiz geçmişi yok say.
3. **Kalıcı Durum Takibi:** Son çalışan stabil sürüm, kilitli tercihler (port, kütüphane) ve izole/yasaklı üretim alanları net tutulur.

## 2. Hızlı Oturum Devir Teslimi (`devir` / `handoff`)

Kullanıcı sohbette sadece **`devir`**, **`handoff`** veya **`yeni sayfa`** yazdığında şu 3 adım sırayla işletilir:

### Adım 1: 6 Maddelik `handoff.md` Üret
Aktif proje dizinine (UTF-8 ile) kısa ve net bir `handoff.md` yaz:
1. **Hedef:** Ne yapılmaya çalışılıyor?
2. **Son durum:** Şu an tam olarak nerede kalındı?
3. **İlgili dosyalar:** Dokunulan / kritik dosya yolları.
4. **Yapılan değişiklikler:** Tamamlanan ve doğrulanan adımlar.
5. **Neyin neden tutmadığı:** Denenip başarısız olan yollar (yeni oturumda tekrar denenmesin).
6. **Sıradaki adım:** İlk yapılacak net hamle.

### Adım 2: Yeni Temiz Sohbet Başlat
Antigravity `conversations` API'si (`CreateConversation`) ile aynı `projectId` altında sıfır bir sohbet aç ve başlangıç promptu olarak şu kısa komutu gönder:
```text
handoff.md oku, dosyaları kontrol et ve sıradaki adımdan devam et.
```

### Adım 3: Eski Sohbeti Temizle
- **Varsayılan (Güvenli):** Eski sohbeti `UpdateConversation` ile `archived: true` yaparak görünüm temizlenir (veri kaybı olmaz).
- **Kalıcı Silme:** Yalnızca kullanıcı açıkça *"eski sohbetleri sil"* derse onay sonrası `DeleteConversation` çalıştırılır.
