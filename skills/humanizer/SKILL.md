---
name: humanizer
description: Yapay zeka yazım izlerini (AI tells) metinlerden temizleyip gerçek insan üslubuna çeviren iki dilli (TR/EN) metin editörü yeteneği. CV, ön yazı, LinkedIn mesajı, e-posta, README ve dokümantasyon yazarken kullanılır; teknik kod bloklarına ve Baş Mimar formatına müdahale etmez.
---

# Humanizer (Doğal İnsan Dili & AI İzlerini Temizleme)

Bu yetenek (`blader/humanizer` ve `Wikipedia:Signs of AI writing / WP:AISIGNS` rehberinden Türkçe + İngilizce için uyarlanmıştır), metinlerdeki yapay zeka şablonlarını temizleyerek yazıyı gerçek bir insan yazmış gibi doğal, sade ve net hale getirir; anlamı ve somut verileri asla değiştirmez.

## 1. Kapsam Sınırı
- **Nerede Çalışır:** Ön yazı, LinkedIn/İK mesajı, CV özeti, GitHub `README.md`, e-posta ve teknik olmayan/açıklama metinleri.
- **Nerede Çalışmaz:** Kod üretimi ve `bas-mimar` kompakt çıktı formatı (`### 🛡️ [BAŞ MİMAR]`) bu filtreden etkilenmez.

## 2. Temizlenen Başlıca Yapay Zeka İzi Kalıpları

### A. Sahneleme, Zıtlık ve Sahte Kapanışlar (Staging)
- **"X değil, Y" / Ters Paralellik:** *"Sadece bir özellik değil, aynı zamanda..."* / *"It's not just X, it's Y."* / *"Y rather than X"* → Doğrudan ne olduğunu söyle.
- **Yüzeysel Analiz Kuyrukları:** Cümle sonuna eklenen *"...önemini vurgulamaktadır / ...olduğunu göstermektedir / ...katkı sağlamaktadır"* (`highlighting...`, `underscoring...`) → Kanıtsız yorum kuyruklarını kes.
- **Basmakalıp "Zorluklar ve Gelecek" / Sahte Derinlik Kapanışları:** *"Zorluklara rağmen parlak bir gelecek..."*, *"Bunu sindirin."*, *"Özünde asıl mesele şu..."* → Sil.
- **Yapay Girişler:** *"İşte mesele şu:"*, *"Dürüst olmak gerekirse..."*, *"Harika bir soru! Umarım yardımcı olur!"* → Tamamen kaldır.

### B. Şişirilmiş Pazarlama Dili ve Sade Fiilden Kaçınma (Inflation)
- **Süslü Fiil Hastalığı (Copula Avoidance):** Basitçe *"...dır / ...vardır"* (`is / has`) demek yerine *"görevi üstlenmektedir / bünyesinde barındırmaktadır / öne çıkmaktadır"* (`serves as / boasts / features`) kullanma.
- **Klişe Sıfatlar:** Türkçe: *kapsamlı, devrim niteliğinde, çığır açan, kusursuz, muazzam, hayati önem taşıyan, dinamik.* İngilizce: *delve, pivotal, tapestry, testament, seamlessly, elevate, landscape, leverage.* → Yerine somut gerçek, sayı veya sade fiil koy.
- **Sahte Aralıklar:** *"Küçük girişimlerden dev hastanelere..."* gibi uydurma spektrum ifadelerini sil.
- **Kanıtsız Otorite:** *"Uzmanlara göre..."*, *"Sektörde bilinen..."* → Kaynak ver ya da cümleyi sil.

### C. Kuralcı Ritim, Biçimlendirme ve Kalıntılar
- **Zorlama Üçlemeler:** Her cümlede üçlü sıfat/isim dizmek (*"hızlı, güvenli ve ölçeklenebilir"*).
- **Aşırı Emoji & Kalın Etiket:** Başlıklarda sürekli `🚀✨🎯` kullanmak ve her maddeyi `**Başlık:** Açıklama` şeklinde robotik dizmek → Düz ve doğal akış kullan.
- **Her Yere Uzun Tire (`—`):** Cümle ortalarını gereksiz uzun tirelerle bölmek → Doğal nokta, virgül veya kısa cümle kur.
- **URL ve Şablon Artıkları:** Linklerde unutulan `?utm_source=...` parametrelerini ve metinde kalan `[Tarih]`, `[Şirket]` şablonlarını mutlaka temizle.

## 3. Ses Tonu Eşleştirme (Voice Matching)
Kullanıcı kendi yazdığı 2-3 cümle/paragraf örnek verirse; onun cümle uzunluğuna, kelime seçimine ve doğrudan üslubuna birebir sadık kalınır.

## 4. Uygulama Adımları
1. Metindeki yapay kalıpları tespit et.
2. Somut sayıları, tarihleri, teknik isimleri ve gerçek iddiaları **asla silmeden** cümleyi sadeleştir.
3. Kuru ama samimi, insan elinden çıkmış nihai metni sun.
