<p align="center">
  <img src="ekran/logo.png" width="96" alt="Nöbetçi">
</p>

<h1 align="center">Nöbetçi</h1>
<p align="center"><b>Adil nöbet çizelgesi — kendi bilgisayarınızda, tek tıkla kurulum.</b></p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Son sürümü indir (Nobetci-Kurulum.zip)</b></a><br>
  <sub>Windows 10 / 11 · 64 bit · yönetici izni gerekmez</sub>
</p>

<p align="center">
  Zip'i açma parolası: <b><code>nobetci</code></b><br>
  <sub>Kurulum dosyası dijital imzalı olmadığı için tarayıcı indirmeyi engellemesin diye parolalı zip içindedir. Parola gizli bir şey değildir; zip'i açıp içindeki <code>NobetciKurulum.exe</code>'yi çalıştırın.</sub>
</p>

![Nöbet çizelgesi](ekran/02-panel.png)

## Neler yapar?

- **Adil çizelge:** Aylık nöbet çizelgesini; kıdem, mazeretler, tatiller ve geçmiş aylardaki yük dengesine göre kendisi yazar. Her nöbetin neden o kişiye verildiği açıklanır.
- **Mazeret ve tatil:** İzin, rapor, görev, sınav, kurs; resmi tatiller ve dini bayramlar (isteğe bağlı kura ile).
- **Çetele:** Kim hangi türden kaç nöbet tuttu; ay ay ya da toplam. Excel ve PDF olarak indirilir.
- **Yedekler ve telafiler:** Yedek nöbetçiler, nöbet devri, devralınan nöbetin bir sonraki ay telafisi.
- **Talepler:** Personel mazeret, nöbet değişimi ve devir talebinde bulunur; yönetici onaylar.
- **Nöbet grupları:** Birden çok ekibin (ör. Acil Servis, Yoğun Bakım) nöbeti ayrı çizelge, çetele ve kurallarla; her grubun kendi yöneticisi. Personel gruplar arasında çetelesiyle ya da çetelesiz taşınır.
- **Kendi kurallarınız:** Her ekip haftanın günleri için mesaiyi (tam / yarım / yok) ve nöbetten sonraki günü (istirahat / mesaiye devam) seçer; nöbetlerin zorluğu buna göre hesaplanır. Tatil sırasının kıdemliden mi kıdemsizden mi başlayacağı, günde kaç nöbetçi olacağı da ayarlanır. Değişiklik kaydedilmeden önce seçilen ay üzerinde önizlenir.
- **Bayram ve arife:** Arife yarım gün sayılır; tatil öncesi nöbet Cuma nöbeti gibi dengelenir. İdari izinle uzayan bayramda bütün günler bayram nöbetidir. Dini bayram tarihleri tek tıkla eklenir.
- **Güvenli oturum:** Oturum belirli süre sonra ve tarayıcı kapanınca kapanır; art arda hatalı girişte hesap geçici olarak kilitlenir.
- **Yedekleme ve güncelleme:** Sistem → Bakım sayfasından tek tıkla yedek alma, yedekten geri dönme ve güncelleme.

| Çetele | Raporlar | Telefonda |
|---|---|---|
| ![Çetele](ekran/10-cetele-nobet.png) | ![Raporlar](ekran/37-raporlar.png) | ![Telefon](ekran/39-telefon.png) |

## Kurulum

1. [Son sürüm](../../releases/latest) sayfasından **Nobetci-Kurulum.zip** dosyasını indirin.
2. Zip'e sağ tıklayıp **Tümünü ayıkla** (ya da 7-Zip / WinRAR ile aç); parola sorulunca **`nobetci`** yazın. İçinden **NobetciKurulum.exe** çıkar.
3. **NobetciKurulum.exe**'ye çift tıklayın. Windows “Bilgisayarınız korundu” derse **Ek bilgi → Yine de çalıştır**'a basın (dosya dijital imzasız olduğu için çıkar), sonra **Kur**'a basın. Bir dakika içinde Nöbetçi tarayıcınızda açılır.
4. Açılan ekranda **yönetici hesabınızı** (ad, kullanıcı adı, parola) oluşturun.
5. Uygulama açılınca **Sistem → Lisans** sayfasından size verilen **.lisans** dosyasını yükleyin. Lisansınız yoksa aşağıdaki **30 günlük deneme** dosyasını yükleyin.
6. **Başlarken** kartındaki adımları izleyin: personeli ekleyin, kuralları gözden geçirin, ilk çizelgeyi oluşturun.

> Lisans girilene kadar menülerde gezebilir, her şeye bakabilirsiniz; ekleme ve değiştirme kapalıdır. Lisans için uygulamayı size veren kişiyle görüşün.

## 30 günlük deneme

Nöbetçi'yi bütün özellikleriyle 30 gün ücretsiz deneyebilirsiniz:

1. **[Nobetci-Deneme-30-gun.lisans](Nobetci-Deneme-30-gun.lisans)** dosyasını açın, sağ üstteki **⬇ (Download raw file)** düğmesiyle indirin.
2. Nöbetçi'de **Sistem → Lisans → Lisans dosyasını seç** ile bu dosyayı yükleyin.

- Süre, dosyayı **o bilgisayarda ilk yüklediğiniz günden** başlar. Aynı bilgisayarda deneme bir kez kullanılır; dosyayı yeniden yüklemek süreyi uzatmaz.
- Deneme bitince uygulama **salt okunur** olur: verileriniz silinmez, çizelgelere bakabilir, indirebilir ve yedek alabilirsiniz. Kalıcı lisansı girince kaldığınız yerden devam edersiniz.
- Deneme için Nöbetçi'nin **1.1.1 ya da sonraki** sürümü gerekir.

## Belgeler

- **[Kullanıcı Kılavuzu](belgeler/kullanici-kilavuzu.pdf)** — bütün ekranlar ve işlemler, ekran görüntüleriyle
- **[Kurulum Kılavuzu (Windows)](belgeler/windows-kurulum-kilavuzu.pdf)** — kurulum, güncelleme, parola sıfırlama, kaldırma, sorun giderme

## Sık sorulanlar

**Verilerim nerede?** Yalnızca sizin bilgisayarınızda: `%LOCALAPPDATA%\Nobetci`. İnternete gönderilmez.

**Diğer bilgisayarlardan girilebilir mi?** Kurulumda “Ağdaki diğer bilgisayarlar da girebilsin” seçeneğini işaretleyin. Diğer bilgisayarlar `http://<bu-bilgisayarın-adı>:3000` adresinden girer. Windows Güvenlik Duvarı izin isterse onaylayın.

**Güncelleme nasıl yapılır?** Yeni sürüm çıkınca **Sistem → Bakım** sayfasında haber verilir; **Şimdi güncelle**'ye basmanız yeterli. Önce verileriniz kendiliğinden yedeklenir.

**Başka bilgisayara nasıl taşırım?** Bakım → **Taşıma dosyasını indir**. Yeni bilgisayarda Nöbetçi'yi kurun, yönetici hesabını oluşturun, Bakım → **Yedekten geri dön** ile dosyayı yükleyin.

**Kaldırırsam verilerim silinir mi?** Hayır. Yeniden kurduğunuzda kaldığınız yerden devam eder.

---

<sub>© Burak Koçer. Tüm hakları saklıdır. Bu depo yalnızca kurulum dosyalarını içerir.</sub>
