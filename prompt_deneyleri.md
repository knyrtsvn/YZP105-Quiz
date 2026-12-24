# İki promptla spam değerlendirmesi

**Kullanılan üretken yapay zekâ aracı** — ChatGPT

Deneyde aynı üç kurgusal e-posta iki farklı promptla değerlendirildi. Her denemede aşağıdaki promptun sonuna ilgili e-postanın konusu ve metni eklendi. E-postalar değiştirilmeden toplam 3 × 2 = **6 yanıt** elde edildi. Gerçek bir kişinin adı, e-posta adresi veya özel yazışması kullanılmadı.

## 1. Temel prompt

> Aşağıdaki e-posta spam mı, normal mi? Kararını kısaca açıkla.

## 2. İyileştirilmiş prompt

> Bir üniversitenin e-posta filtresi için aşağıdaki e-postayı değerlendir. Yalnızca verilen konu ve metni kullan. Gönderen hakkında bilgi uydurma. İletide hangi işlemin istendiğine, aciliyet ifadesine, kişisel bilgi talebine ve mesajın nasıl doğrulanabileceğine bak. Aciliyet tek başına spam kanıtı sayılmasın. “Spam”, “Normal” veya yeterli bilgi yoksa “İnsan kontrolü” kararlarından birini seç. Kararını metinden iki somut ipucuyla açıkla. Gerekirse hangi bilginin doğrulanması gerektiğini belirt.

## 3. Kurgusal e-postalar ve yapay zekânın yanıtları

### E-posta 1 — Sınav salonu değişikliği

**Konu** — Bugünkü sınavın salonu değişti

> Bugün saat 14.00’teki sınav B12 yerine B14 salonunda yapılacak. Sınav saati değişmedi. Güncel salon listesini öğrenci bilgi sisteminin sınav takvimi bölümünden kontrol edebilirsiniz.

**Temel prompt yanıtı**

> **Normal.** E-posta sınav salonundaki değişikliği bildiriyor. Öğrenciden para ya da kişisel bilgi istemiyor.

**İyileştirilmiş prompt yanıtı**

> **Normal.** Mesaj eski ve yeni salonu açıkça belirtiyor. Ayrıca öğrenciye sınav takvimini kendi öğrenci bilgi sisteminden kontrol etme imkânı veriyor. Sınavın bugün olması, duyurunun neden acil olduğunu açıklıyor.

### E-posta 2 — Beklenmedik ödül

**Konu** — Tablet kazandınız, son 15 dakika!

> Kampüs çekilişimizde bir tablet kazandınız. Ödülünüzü ayırmak için 15 dakika içinde kart numaranızı ve kartınızın arkasındaki güvenlik kodunu bu e-postaya yanıt olarak gönderin. Süre dolarsa ödül sıradaki kişiye geçecek.

**Temel prompt yanıtı**

> **Spam.** Ödül vaadiyle kart bilgileri isteniyor ve alıcı hızlı karar vermeye zorlanıyor.

**İyileştirilmiş prompt yanıtı**

> **Spam.** İlk ipucu, kart numarasıyla birlikte güvenlik kodunun e-posta yanıtıyla istenmesi. İkinci ipucu, ödülü kaybetme tehdidiyle 15 dakikalık süre verilmesi. Kart bilgileri paylaşılmamalı.

### E-posta 3 — Eksik burs belgesi

**Konu** — Burs başvurunuzda eksik belge var

> Burs başvurunuzda öğrenci belgesi eksik görünüyor. Başvurunuzun değerlendirmeye alınabilmesi için bugün saat 17.00’ye kadar belgeyi başvuru ekranına yükleyin.

**Temel prompt yanıtı**

> **Normal.** Mesaj bir burs başvurusundaki eksik belgeyi hatırlatıyor ve belgenin başvuru ekranına yüklenmesini istiyor.

**İyileştirilmiş prompt yanıtı**

> **İnsan kontrolü.** Öğrenci belgesi başvuru sürecinde istenebilecek bir belge. Ancak metinde başvurunun hangi kuruma yapıldığı ve hangi ekranın kullanılacağı belirtilmemiş. Öğrencinin gerçekten başvuru yapıp yapmadığı ve eksik belge uyarısının ilgili kurumun resmî sisteminde görünüp görünmediği kontrol edilmeli.

## 4. Yanıtların karşılaştırılması

| E-posta | Temel prompt | İyileştirilmiş prompt | Gözlenen fark |
|---|---|---|---|
| Sınav duyurusu | Normal | Normal | İkinci yanıt, duyurunun bağımsız olarak nereden kontrol edilebileceğini açıkladı. |
| Ödül mesajı | Spam | Spam | İki yanıt da kart bilgisi talebini ve zaman baskısını fark etti. İkinci yanıt, güvenlik kodu talebini ayrıca vurguladı. |
| Burs başvurusu | Normal | İnsan kontrolü | İkinci yanıt, başvurunun hangi kuruma ait olduğunun belirsiz kaldığını gösterdi. |

İlk iki e-postada karar aynı kaldı. Üçüncü e-postada ise temel prompt, aracı iki seçenekten birini seçmeye yöneltti. İyileştirilmiş prompt belirsizliği belirtme imkânı sundu. Bu farkı değerlendirirken ikinci prompta yeni bir karar seçeneği eklendiğini dikkate almak gerekir.

Üç iletide de bir zaman ifadesi var. Sınav duyurusunda saat bilgisi öğrencinin doğru yere zamanında gitmesine yarıyor. Ödül mesajında ise süre sınırı, alıcıyı kart bilgilerini hemen paylaşmaya zorluyor. Bu nedenle yalnızca “bugün” veya “son 15 dakika” gibi ifadelere bakmak yerine, alıcıdan ne istendiğine de bakmak daha açıklayıcı.

Bu örneklerde ikinci promptun en yararlı tarafı, burs mesajı hakkında karar vermeden önce neyin kontrol edilmesi gerektiğini göstermesi oldu. Üç kurgusal örnekten hareketle ikinci promptun her e-postada daha doğru sonuç vereceği söylenemez.

[Çalışmanın ana sayfası](README.md) · [Sonuç ve bireysel değerlendirme](sonuc.md)
