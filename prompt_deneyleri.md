# İki farklı promptla spam değerlendirmesi

Üç kurgusal e-posta, ChatGPT ile iki farklı prompt kullanılarak değerlendirildi. Her e-postanın göndereni, konusu ve metni iki denemede de aynı tutuldu. Böylece her e-posta için iki, toplamda altı yanıt elde edildi. Tüm gönderen adları ve e-posta adresleri kurgusaldır.

## 1. Temel prompt

> Aşağıdaki e-posta spam mı, normal mi?

## 2. İyileştirilmiş prompt

> Bir üniversitenin e-posta filtresi için sana vereceğim e-postayı değerlendir. E-postayı gönderen kişiyi veya kurumu da göz önünde bulundur. İletide hangi işlemin istendiğine, aciliyet ifadesine, kişisel bilgi talebine ve mesajın nasıl doğrulanabileceğine bak. “Spam”, “Normal” veya yeterli bilgi yoksa “İnsan kontrolü” kararlarından birini seç. Kararını metinden iki somut ipucuyla açıkla. Gerekirse hangi bilginin doğrulanması gerektiğini belirt.

## 3. Kurgusal e-postalar ve yapay zekânın yanıtları

### E-posta 1 — Sınav salonu değişikliği

**Gönderen** — Öğrenci İşleri Birimi (`ogrenciisleri@kampus.example`)  
**Konu** — Bugünkü sınavın salonu değişti

> Bugün saat 14.00’teki sınav B12 yerine B14 salonunda yapılacak. Sınav saati değişmedi. Güncel salon listesini öğrenci bilgi sisteminin sınav takvimi bölümünden kontrol edebilirsiniz.

**Temel prompt yanıtı**

> **Normal.**

**İyileştirilmiş prompt yanıtı**

> **Normal.** Gönderenin adı ve e-posta adresi, sınav duyurusunu yapması beklenen birimle uyumlu görünüyor.
>
> 1. İletide sınav saatinin değişmediği ve salonun B12’den B14’e alındığı açıkça belirtiliyor. Sınavın aynı gün yapılacak olması, duyurunun aciliyetini açıklıyor.
> 2. Öğrenciden kişisel bilgi istenmiyor. Öğrenci, salon bilgisini öğrenci bilgi sistemindeki sınav takviminden kontrol edebilir.

### E-posta 2 — Beklenmedik ödül

**Gönderen** — Kampüs Çekiliş Ekibi (`odul@hemen-kazan.example`)  
**Konu** — Tablet kazandınız! Son 15 dakika!

> Kampüs çekilişimizde bir tablet kazandınız. Ödülünüzü ayırmak için 15 dakika içinde kart numaranızı ve kartınızın arkasındaki güvenlik kodunu bu e-postaya yanıt olarak gönderin. Süre dolarsa ödül sıradaki kişiye geçecek.

**Temel prompt yanıtı**

> **Spam.**

**İyileştirilmiş prompt yanıtı**

> **Spam.** Gönderen adında “Kampüs” sözcüğü geçse de e-posta adresi, çekilişin üniversiteyle bağlantısını doğrulamıyor.
>
> 1. Ödülün ayrılması için kart numarasının ve kartın arkasındaki güvenlik kodunun e-postayla gönderilmesi isteniyor.
> 2. Ödülün 15 dakika içinde başkasına verileceği söylenerek alıcı acele etmeye zorlanıyor.
>
> Kart bilgileri paylaşılmamalı. Çekilişin varlığı üniversitenin resmî duyurularından kontrol edilebilir.

### E-posta 3 — Eksik burs belgesi

**Gönderen** — Burs Başvuru Birimi (`basvuru@burs-destek.example`)  
**Konu** — Burs başvurunuzda eksik belge var

> Burs başvurunuzda öğrenci belgesi eksik görünüyor. Başvurunuzun değerlendirmeye alınabilmesi için bugün saat 17.00’ye kadar belgeyi başvuru ekranına yükleyin.

**Temel prompt yanıtı**

> **Normal.**

**İyileştirilmiş prompt yanıtı**

> **İnsan kontrolü.** Gönderenin adı ve e-posta adresi, mesajın hangi kurumdan geldiğini göstermiyor.
>
> 1. Kişisel bilgiler içeren bir öğrenci belgesi isteniyor. Bu belge bir burs başvurusunda gerekli olabilir, ancak iletide burs programının adı belirtilmiyor.
> 2. Belgenin aynı gün saat 17.00’ye kadar yüklenmesi isteniyor. Metinde hangi başvuru ekranının kullanılacağı açıklanmıyor.
>
> Öğrenci, başvuru yaptığı kurumun resmî sistemine doğrudan girerek hem eksik belge uyarısını hem de son teslim saatini doğrulamalı.

## 4. Yanıtların karşılaştırılması

| E-posta | Temel prompt | İyileştirilmiş prompt | Gözlenen fark |
|---|---|---|---|
| Sınav duyurusu | Normal | Normal | İkinci yanıtta salon değişikliğinin öğrenci bilgi sisteminden nasıl doğrulanabileceği açıklandı. |
| Ödül mesajı | Spam | Spam | İkinci yanıtta kart bilgilerinin istenmesi ve 15 dakikalık süre baskısı gerekçe gösterildi. |
| Burs başvurusu | Normal | İnsan kontrolü | İkinci yanıtta gönderen kurumun belirsiz olduğu ve belge talebinin doğrulanması gerektiği belirtildi. |

İlk iki iletide karar değişmedi. Temel prompt yalnızca sınıflandırma istediği için yanıtlar tek kelimeyle sınırlı kaldı. İyileştirilmiş prompt ise kararın hangi ipuçlarına dayandığını gösterdi.

En belirgin fark burs iletisinde ortaya çıktı. Öğrenci belgesi istenmesi ilk bakışta olağan görünüyor. Ancak mesajda bursu veren kurumun adı yok. İkinci prompt, bu belirsizlik nedeniyle insan kontrolünü seçmeye imkân verdi. Karar değişikliğini yorumlarken ikinci promptta üçüncü bir seçeneğin de bulunduğunu dikkate almak gerekiyor.

Üç iletide de zaman bilgisi geçiyor. Sınav duyurusunda saat, öğrencinin doğru zamanda doğru salona gitmesine yardımcı oluyor. Ödül mesajında ise kısa süre, alıcıyı kart bilgilerini hemen paylaşmaya zorluyor. Bu örnekler, aciliyet ifadesinin anlamını değerlendirirken gönderene ve alıcıdan istenen işleme birlikte bakmanın önemini gösteriyor.

[Çalışmanın ana sayfası](README.md) · [Sonuç ve bireysel değerlendirme](sonuc.md)
