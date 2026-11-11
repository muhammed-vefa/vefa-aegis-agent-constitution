---
name: issue-cards
description: Local, file-based issue and task tracking system for AI agents and developers. Keeps coding sessions disciplined, tracks linear tasks in markdown (.issues/), and prevents agent distraction or scope drift.
---

# Issue Cards (Yerel & Dosya Tabanlı Görev Takipçisi)

## Genel Bakış
Issue Cards, karmaşık projelerde yapay zekânın odaklanmasını (focus) kaybetmesini ve kapsam dışına çıkmasını (scope drift) önlemek için tasarlanmış **tamamen yerel, Markdown tabanlı bir görev takip sistemidir.**

Tüm veriler projenin içindeki `.issues/` klasöründe düz Markdown kartları olarak saklanır. Harici bir bulut, hesap veya Jira/Trello gerektirmez.

---

## Ne Zaman Kullanılmalı?
* **Çok adımlı geliştirmelerde:** 3'ten fazla dosya veya aşama içeren özellik/hata düzeltmelerinde.
* **Bağlam kaybını önlemek için:** Uzun oturumlarda "en son nerede kalmıştık?" sorusuna tek komutla dönmek için.
* **Takım / Git uyumunda:** Görev kartları Git reposuna otomatik stage edilerek proje tarihçesiyle birlikte yaşar.

---

## Temel İş Akışı & Komutlar

Sistem Node.js kurulu ortamlarda doğrudan `npx issue-cards <komut>` veya yerel binary ile çalışır.

### 1. Projeyi Başlatma
```bash
npx issue-cards init
```
Proje kökünde `.issues/` dizinini ve şablonları oluşturur.

### 2. Yeni Görev / Özellik Kartı Açma
```bash
# Yeni bir özellik kartı
npx issue-cards create feature --title "Gelişmiş Yazıcı Filtreleme Sistemi"

# Bir bug düzeltme kartı
npx issue-cards create bug --title "Excel Dışa Aktarımda Türkçe Karakter Bozulması"

# Genel bakım / refactor kartı
npx issue-cards create chore --title "Veritabanı İndekslerinin Optimize Edilmesi"
```

### 3. Aktif Görevi Görme (Ajanın Pusulası)
```bash
npx issue-cards current
```
Ajanın şu anda üzerinde çalışması gereken **tek bir görevi** ve onun tüm bağlamını ekrana döker. Ajan bu görev bitmeden başka işe atlayamaz!

### 4. Görevi Tamamlama & Sıradakine Geçme
```bash
npx issue-cards complete-task
```
Mevcut alt görevi tamamlandı olarak işaretler ve sıradaki adıma geçer.

### 5. Tüm Kartları Listeleme
```bash
npx issue-cards list
npx issue-cards show <KART_ID>
```

---

## Ajan Disiplin Kuralları
1. **Tek Görev Odaklılığı:** `issue-cards current` çıktısında görünen görev dışındaki hiçbir alana dokunulmaz.
2. **Kanıtla Kapatma:** Bir görev `complete-task` yapılmadan önce test veya derleme kanıtı sunulur.
3. **Kartlar Git'e Dahildir:** `.issues/` altındaki kartlar kod değişiklikleriyle birlikte commit edilir; böylece projenin hafızası asla kaybolmaz.
