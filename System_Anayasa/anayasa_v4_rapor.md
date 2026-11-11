# 🛡️ Anayasa v4.0 — Yeniden Yapılandırma Raporu

## Ne Yapıldı?

Eski **tek parça 51 maddelik** anayasa, **iki katmanlı bir mimariye** dönüştürüldü ve Antigravity Plugin sistemine gömüldü.

---

## Yeni Mimari

```
┌──────────────────────────────────────────────────────┐
│  KATMAN 1: Global Plugin (vefa-anayasa)              │
│  📁 ~/.gemini/config/plugins/vefa-anayasa/           │
│  ├── plugin.json                                     │
│  └── rules/AGENTS.md  ← 39 evrensel madde            │
│                                                      │
│  ✅ Her projede, her sohbette OTOMATİK yüklenir      │
│  ✅ Sana "anayasaya bak" demene GEREK YOK             │
│  ✅ 7.961 karakter (~2.000 token)                     │
└──────────────────────────────────────────────────────┘
         │
         ▼ (IT Inventory projesine girildiğinde eklenir)
┌──────────────────────────────────────────────────────┐
│  KATMAN 2: Proje Overlay (IT Inventory)              │
│  📁 IT_Inventory/.agents/rules/AGENTS.md             │
│  └── 15 projeye özel madde                           │
│                                                      │
│  ✅ Sadece IT Inventory'de aktif                      │
│  ✅ Başka projede token harcamaz                      │
│  ✅ 3.843 karakter (~1.000 token)                     │
└──────────────────────────────────────────────────────┘
```

---

## Token Tasarrufu

| Metrik | Eski (v3.0) | Yeni (v4.0) | Fark |
| :--- | :--- | :--- | :--- |
| IT Inventory'de toplam yük | 19.650 kar. | 11.804 kar. | **%40 azalma** |
| IT dışı projelerde yük | 19.650 kar. | 7.961 kar. | **%59 azalma** |
| Genel sohbette (proje yok) | 19.650 kar. | 7.961 kar. | **%59 azalma** |

---

## Araştırmadan Eklenen 6 Yeni Koruma Maddesi

Global araştırmada (developer şikâyetleri ve LLM hata kalıpları analizinden) çıkan ve eski anayasada karşılığı olmayan **6 yeni madde** eklendi:

| # | Yeni Madde | Hangi Hatayı Önlüyor? |
| :--- | :--- | :--- |
| 29 | Hayalet API / Deprecated Method Yasağı | Model var olmayan API metodu / parametre uydurup yazdığında |
| 30 | Kapsam Dışı Dosya Dokunma Yasağı (Scope Creep) | "Buton rengini değiştir" denince auth dosyasını da değiştirmesi |
| 31 | Sessiz Regresyon Kontrolü | Bir bug'ı düzeltirken komşu fonksiyonu bozması |
| 32 | Bağlam Çürümesi Farkındalığı (Context Rot) | Uzun sohbette kuralları unutup saçmalaması |
| 33 | Paket Halüsinasyonu (Slopsquatting) Yasağı | Var olmayan pip/npm paketi kurdurmaya çalışması |
| 34 | Fiyat/Bilgi Doğrulama Zorunluluğu | Bellekteki eski fiyatı/bilgiyi güncel gibi sunması *(kulaklık vakası!)* |

> [!NOTE]
> **Madde 34** doğrudan senin yaşadığın kulaklık fiyat rezaletinden doğdu. Artık bir daha asla doğrulamadan fiyat/stok bilgisi vermem.

---

## Dosya Konumları

| Dosya | Yol |
| :--- | :--- |
| Global Plugin (Çekirdek) | [`AGENTS.md`](file:///C:/Users/MUHAMMED-VEFA-IS/.gemini/config/plugins/vefa-anayasa/rules/AGENTS.md) |
| IT Inventory Overlay | [`AGENTS.md`](file:///C:/Users/MUHAMMED-VEFA-IS/.gemini/antigravity/scratch/IT_Inventory/.agents/rules/AGENTS.md) |
| Eski Anayasa (Arşiv) | [`System_Anayasa.md`](file:///C:/Users/MUHAMMED-VEFA-IS/.gemini/antigravity/scratch/Antigravity_Genel_Hafiza/System_Anayasa/System_Anayasa.md) |

---

## Nasıl Çalışıyor?

1. **Herhangi bir sohbet açıldığında:** Global plugin (`vefa-anayasa`) otomatik yüklenir → 39 evrensel kural aktif.
2. **IT Inventory projesi açıldığında:** Üzerine `.agents/rules/AGENTS.md` eklenir → 39 + 15 = 54 kural aktif.
3. **Yeni bir proje başladığında:** Sadece 39 evrensel kural aktif. O projeye özel kurallar gerekirse, o projenin `.agents/rules/AGENTS.md` dosyasına yazılır.

> [!IMPORTANT]
> Artık **"anayasaya bak"** demenize gerek yok. Plugin sistemi sayesinde kurallar her sohbete otomatik enjekte edilir.
