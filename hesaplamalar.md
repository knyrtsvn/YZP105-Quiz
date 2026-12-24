# Olasılık hesaplamaları

[Veri tablosu](README.md) 200 e-postayı kapsıyor. Her soruda önce hangi grubun incelendiğini belirleyip o grupta istenen koşulu sağlayan ileti sayısını buluyorum.

**Olasılık = Koşulu sağlayan ileti sayısı / İncelenen gruptaki toplam ileti sayısı**

Yüzdeyi bulmak için bu oranı 100 ile çarpıyorum.

## 1. Rastgele seçilen bir e-postanın spam olma olasılığı

1. Tüm iletiler arasından seçim yapılıyor. Toplam ileti sayısı 40 + 160 = **200**.
2. İşaretlenen ve gözden kaçan gerçek spam iletilerinin toplamı 30 + 10 = **40**.
3. Olasılık = 40 / 200 = 1 / 5 = 0,20.
4. Yüzde = 0,20 × 100 = **%20**.

İncelenen 200 iletinin beşte biri gerçekte spamdır.

## 2. Gerçek bir spamın sistem tarafından spam olarak işaretlenme olasılığı

1. Bu kez yalnızca gerçek spam iletileri inceleniyor. Toplamları 30 + 10 = **40**.
2. Sistem bunların **30** tanesini spam olarak işaretlemiş.
3. Olasılık = 30 / 40 = 3 / 4 = 0,75.
4. Yüzde = 0,75 × 100 = **%75**.

Sistem her dört gerçek spamdan üçünü yakalamış, birini kaçırmıştır.

## 3. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

1. İncelenen grup normal e-postalardan oluşuyor. Toplamları 16 + 144 = **160**.
2. Sistem bu iletilerin **16** tanesini yanlışlıkla spam olarak işaretlemiş.
3. Olasılık = 16 / 160 = 1 / 10 = 0,10.
4. Yüzde = 0,10 × 100 = **%10**.

Her on normal iletiden biri yanlışlıkla spam klasörüne ayrılmıştır.

## 4. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

1. Spam olarak işaretlenen bütün iletiler inceleniyor. Bunların 30’u gerçek spam, 16’sı normal. Toplamları 30 + 16 = **46**.
2. Bu 46 ileti içinde gerçekte spam olanların sayısı **30**.
3. Olasılık = 30 / 46 = 15 / 23 = 0,6521739…
4. Yüzde = (15 / 23) × 100 = 65,21739… ≈ **%65,22**.

Sistemin spam olarak işaretlediği 46 iletinin yaklaşık %65,22’si gerçekten spamdır. Sonuç yüzde olarak iki ondalık basamağa yuvarlanmıştır.

## İkinci ve dördüncü sonuçlar neden farklı?

İki soruda da doğru tespit edilen 30 iletiyi sayıyoruz. İkinci soruda bu 30 iletiyi **40 gerçek spam** ile karşılaştırıyoruz. Dördüncü soruda ise **46 işaretli ileti** arasından seçim yapıyoruz. Başlangıç grubu değişince payda da değişiyor ve aynı 30 ileti farklı oranlar veriyor.

[Çalışmanın ana sayfası](README.md) · [Karar kuralları](karar_kurallari.md)
