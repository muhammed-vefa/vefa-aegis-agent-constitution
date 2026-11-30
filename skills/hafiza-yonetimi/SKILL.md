---
name: hafiza-yonetimi
description: Ruflo (AgentDB) mantığından uyarlanan, sohbetler arası bağlam çürümesini (context rot) önleyen, kritik bilgileri hafif ve yerel dosyalarda saklayıp geri çağıran hafıza yönetim yeteneği.
---

# Hafıza Yönetimi & Oturumlar Arası Süreklilik (hafiza-yonetimi)

Bu yetenek, Ruflo (ruflo-agentdb) mimarisinden ilham alarak ajanın oturumlar boyunca hafıza kaybı yaşamasını (amnesia) ve token israfını önler.

## 1. Temel Prensipler
1. **Hafif Bellek (Markdown/JSON):** Devasa sohbet geçmişini tekrar tekrar okumak yerine, kritik kararları `HAFIZA.md` veya `.memory/` dizininde atomik tut.
2. **Bağlam Filtresi:** Sadece aktif göreve ait geçmiş bilgiyi belleğe çağır; ilgisiz geçmişi yok say.
3. **Kalıcı Durum Takibi (State Persistence):**
   - Son çalışan stabil sürüm
   - Kilitli tercihler (portlar, kütüphaneler, şahsi kurallar)
   - Yasaklı ve izole alanlar (Örn: Hassas üretim veritabanı veya gizli operasyon dizinleri)

## 2. Bellek Güncelleme Standardı
Önemli bir mimari karar veya yapılandırma yapıldığında tek cümleyle özet hafızaya işlenir, token israfı yapılmaz.
