# Sonuç ve bireysel değerlendirme

## 1. Yapay zekâ neden her zaman doğru sonuç vermez?

**Cevabım**

Model, eğitim verilerini ezberleyip yeni örneklerde hata yapabilir (aşırı öğrenme, *overfitting*) ya da veriler arasındaki temel ilişkileri yeterince öğrenemeyebilir (yetersiz öğrenme, *underfitting*). Eğitim verileri hatalı veya yetersiz olabilir. Verilerin sisteme yanlış ya da eksik girilmesi de modelin yanlış ilişkiler öğrenmesine neden olabilir. Örneğin, eğitim sırasında normal sınav duyuruları yanlışlıkla spam olarak etiketlenirse model daha sonra benzer duyuruları da spam olarak işaretleyebilir.

Üretken yapay zekâ, gerçekte var olmayan bilgileri doğruymuş gibi sunabilir (halüsinasyon). Ayrıca yanlış ya da eksik bir prompt, yapay zekânın soruyu yanlış yorumlamasına yol açabilir. Bu nedenle promptun açık, anlaşılır ve gerekli bilgileri içerecek şekilde yazılması gerekir.

## 2. Yüksek güven skoru sonucun kesinlikle doğru olduğunu gösterir mi?

**Cevabım**

Hayır, yüksek güven skoru sonucun kesinlikle doğru olduğunu göstermez. Model, daha önce karşılaşmadığı türde bir e-postayı yanlış sınıflandırdığı hâlde kararına yüksek bir güven skoru verebilir. Bu nedenle yapay zekânın sunduğu önemli bilgileri güvenilir kaynaklardan doğrulamak gerekir.

## 3. Yanlış kararların azaltılması için neler yapılabilir?

**Cevabım**

Eğitim verilerinin doğruluğu kontrol edilmeli ve hatalı ya da eksik kayıtlar düzeltilmelidir. Model eğitilirken aşırı öğrenme (*overfitting*) ve yetersiz öğrenme (*underfitting*) sorunlarına dikkat edilmelidir. Üretken yapay zekâya verilen istem (*prompt*) açık olmalı ve gerekli bilgileri içermelidir.

Eğitim verileri farklı türde normal e-postalar ve spam örnekleriyle çeşitlendirilmeli, yeni spam yöntemlerine göre düzenli olarak güncellenmelidir. Kullanıcıların geri bildirimleri de değerlendirilmelidir. Örneğin, bir öğrenci sınav duyurusunu “Spam değil” olarak işaretlediğinde bu bildirim incelenebilir. Hata doğrulanırsa duyuru, eğitim verilerine normal bir e-posta örneği olarak eklenebilir.

## 4. Bu sistemde insan kontrolü neden önemlidir?

**Cevabım**

Yapay zekânın verdiği kararı doğrulamadan kesin olarak kabul edemeyiz. İnsan kontrolü, özellikle kararsız kalınan durumlarda önemlidir. İletiyi inceleyen kişi, gönderenin kimliğini ve mesajın içeriğini kontrol ederek sistemin yanlış sınıflandırdığı e-postaları fark edebilir ve bu hataları düzeltebilir.
