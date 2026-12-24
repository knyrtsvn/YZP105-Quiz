# Spam skoruna göre karar kuralları

Bu bölümde A, B, C, D ve E e-postalarına verilen skorları kullanıyorum. Skor yükseldikçe sistemin iletiyi spam olarak değerlendirme eğilimi artıyor. Karar vermek için **%40 ve %80** olmak üzere iki eşik seçtim.

## Üç karar aralığı

| Spam skoru | Uygulanacak karar |
|---|---|
| %0 ≤ skor < %40 | Gelen kutusunda bırak |
| %40 ≤ skor < %80 | İnsan kontrolüne yönlendir |
| %80 ≤ skor ≤ %100 | Doğrudan spam klasörüne gönder |

Tam %40 alan bir ileti insan kontrolüne, tam %80 alan bir ileti spam klasörüne gider. Böylece her skor için tek bir karar vardır.

## Eşikleri neden seçtim?

İlk incelemede 16 normal ileti spam olarak işaretlenmiş, 10 gerçek spam ise gözden kaçmış. Üniversitede iki hatanın da sonucu önemli olabilir. Sınav duyurusunun kaybolması bir öğrencinin sınavı kaçırmasına, sahte bir burs teklifinin gelen kutusuna ulaşması ise öğrencinin bu mesaja güvenmesine yol açabilir.

- **Alt eşik (%40)** — Düşük skorlu iletileri doğrudan gelen kutusuna bırakarak kontrol edilecek mesaj sayısını sınırlamak istedim. Örneğin D’nin skoru %15. C’nin skoru ise %42 olduğu için onu bir kişinin incelemesini tercih ettim.
- **Üst eşik (%80)** — Önemli üniversite duyurularının yanlışlıkla ayrılma riskini azaltmak için otomatik spam kararını yüksek skorlara ayırdım. Örneğin %72 alan B’yi doğrudan spam klasörüne göndermek yerine önce kontrol ettiriyorum.

## Beş e-postanın değerlendirilmesi

| E-posta | Skor | Uygulanan koşul | Karar |
|:---:|---:|---|---|
| A | %95 | %80 ≤ %95 ≤ %100 | Doğrudan spam klasörüne gönder |
| B | %72 | %40 ≤ %72 < %80 | İnsan kontrolüne yönlendir |
| C | %42 | %40 ≤ %42 < %80 | İnsan kontrolüne yönlendir |
| D | %15 | %0 ≤ %15 < %40 | Gelen kutusunda bırak |
| E | %83 | %80 ≤ %83 ≤ %100 | Doğrudan spam klasörüne gönder |

Bu kurallara göre **2 ileti spam klasörüne gider, 2 ileti insan kontrolüne ayrılır ve 1 ileti gelen kutusunda kalır.**

## Üst eşiği değiştirirsem ne olur?

Üst eşiği %80’den %85’e çıkarırsam E’nin %83’lük skoru artık otomatik spam kararı için yeterli olmaz. E insan kontrolüne geçer ve incelenecek ileti sayısı 2’den 3’e yükselir. Diğer dört karar aynı kalır.

Bu eşikler örnek bir tercihtir. İlk 200 iletinin tek tek skorları ve A–E iletilerinin gerçek türleri verilmediği için hangi eşiklerin en az hatayı üreteceğini bu bilgilerle ölçemem.

[Çalışmanın ana sayfası](README.md) · [Prompt deneyleri](prompt_deneyleri.md)
