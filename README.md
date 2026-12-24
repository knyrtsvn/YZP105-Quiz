# YZP105 Quiz | Üniversite e-postalarında spam tespiti

**Kaan Yurtseven** · YZP105

## Sistemin amacı

Üniversitenin e-posta filtresi, istenmeyen iletileri ayırarak öğrencilerin ve çalışanların önemli mesajlara ulaşmasını kolaylaştırır. Örneğin sahte bir ödül mesajını yakalaması kadar sınav yeri değişikliğini bildiren bir duyuruyu gelen kutusunda bırakması da önemlidir.

## Sistemin girdileri ve çıktıları

| Aşama | Açıklama |
|---|---|
| Girdi | Sisteme gelen e-postadır. Gönderen adresi, konu başlığı, ileti metni ve varsa bağlantılar incelemede kullanılabilecek bilgilerdir. |
| Çıktı | İlk tablodaki sistem, iletiyi spam olarak işaretler veya işaretlemeden bırakır. Skor verilen ikinci örnekte ise 0 ile 100 arasındaki değer üç farklı karardan birine dönüştürülür. |

Bir iletinin gerçekte spam olup olmadığı, sistemin kararını sonradan kontrol etmek için kullanılır. Aşağıdaki tabloda satırlar gerçek türü, sütunlar sistemin kararını gösterir.

## 200 e-postanın inceleme sonuçları

| Gerçek tür | Spam olarak işaretlenen | Spam olarak işaretlenmeyen | Toplam |
|---|---:|---:|---:|
| Gerçek spam | 30 | 10 | 40 |
| Normal e-posta | 16 | 144 | 160 |
| **Toplam** | **46** | **154** | **200** |

## Sistemin hatalı kararları

- **Yanlış pozitif (16 ileti)** — Sistem normal bir e-postayı spam olarak işaretler. Örneğin sınav salonunun değiştiğini bildiren bir mesaj spam klasörüne giderse öğrenci eski salona gidebilir.
- **Yanlış negatif (10 ileti)** — Sistem gerçek bir spamı işaretlemeden geçirir. Örneğin sahte bir ödül mesajı gelen kutusuna ulaşabilir.

Sistem 30 spamı ve 144 normal iletiyi doğru sınıflandırmıştır. Böylece **174 doğru karar** (30 + 144) ve **26 hatalı karar** (16 + 10) vardır. Bu iki sayı toplam 200 iletiyi verir.

## Çalışmanın bölümleri

| Dosya | İçerik |
|---|---|
| [Olasılık hesaplamaları](hesaplamalar.md) | Dört sorunun işlem basamakları ve sonuçları |
| [Karar kuralları](karar_kurallari.md) | Eşiklerin seçimi ve beş e-postaya uygulanması |
| [Prompt deneyleri](prompt_deneyleri.md) | Üç kurgusal e-posta, iki prompt ve altı yanıtın karşılaştırılması |
| [Sonuç](sonuc.md) | Bireysel değerlendirme soruları |

Sayısal veriler ödev senaryosundan alınmıştır. Prompt deneyindeki tüm e-postalar kurgusaldır.
