<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
    <img src=".github/assets/logo.svg" alt="Locus" width="360">
  </picture>
</p>

<p align="center">
  <a href="../../releases"><img alt="Release" src="https://img.shields.io/github/v/release/sao-coding/locus?include_prereleases"></a>
  <a href="../../actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/sao-coding/locus/ci.yml?branch=main&label=CI"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <a href="LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-blue"></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>Türkçe</b></p>

# Locus

Windows için akıcılığını koruyan bir veritabanı istemcisi. GPU ile çizilen, Rust ile yazılmış, tek ve küçük bir exe.

Locus; MySQL / MariaDB, PostgreSQL, SQLite, Redis, Oracle ve SQL Server ile konuşur. Sonuçlar sorgu hala çalışırken ızgaraya akış halinde gelir ve iptal etmek sorguyu sunucuda gerçekten durdurur.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/screenshots/hero-dark.png">
    <img src=".github/assets/screenshots/hero-light.png" alt="300.000'den fazla satır üzerinde sorgu çalıştıran Locus" width="900">
  </picture>
</p>

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset=".github/assets/screenshots/prod-dark.png">
        <img src=".github/assets/screenshots/prod-light.png" alt="Bir Production bağlantısı kilidi açılana kadar yazma işlemini engeller">
      </picture>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset=".github/assets/screenshots/split-dark.png">
        <img src=".github/assets/screenshots/split-light.png" alt="Yan yana iki sorgu bölmesi">
      </picture>
    </td>
  </tr>
</table>

## Neden Locus

- **Donmaz.** Büyük sonuçlar sanallaştırılmış bir ızgaraya akar. Yavaş bir sorgu veya devasa bir tablo yazmayı, kaydırmayı veya sekme değiştirmeyi engellemez.
- **Üretim ortamına karşı dikkatlidir.** Production olarak işaretlenen bir bağlantı varsayılan olarak salt okunurdur. Yazma işlemleri süreli bir kilit açma gerektirir, her yazma deyimi kendi onayını ister ve her biri bir denetim günlüğüne kaydedilir. Kapı deyim metnini sınıflandırır; `SELECT` tarafından çağrılan işlevler, bilinen yerleşik işlevler (`nextval`, `pg_terminate_backend`, `GET_LOCK` ...) dışında yan etkiler açısından denetlenmez.
- **Ayağınıza dolaşmaz.** Tek pencere, dikey sekmeler, bölünmüş bölmeler ve diğer her şey için bir komut paleti.

## Özellikler

**Çalışma Alanı**
- Alanlar (Spaces): bağlantıları ve sekmeleri her biri kendi rengiyle gruplayın
- Dikey sekmeler; çalışma alanını en fazla 4 bölmeye ayırın (`Ctrl+Shift+M` birini geçici olarak büyütür)
- Komut paleti (`Ctrl+K`), sorgu geçmişi, açık / koyu / sistem teması, English, 简体中文 ve 繁體中文

**Bağlantılar**
- MySQL / MariaDB, PostgreSQL, SQLite ve Redis doğrudan Rust üzerinden bağlanır; Oracle ve SQL Server küçük bir Go yardımcısı (`sidecar.exe`, `locus.exe` içine gömülüdür) üzerinden geçer
- SSH tünelleri; parolalar Windows Kimlik Bilgileri Yöneticisi'nde saklanır
- Üretim koruması: varsayılan olarak salt okunur, süreli kilit açma, denetim günlüğü

**Sorgu**
- Sözdizimi vurgulama, bul / değiştir, biçimlendirme, tamamlama ve yabancı anahtarlardan alınan JOIN önerileri sunan SQL düzenleyicisi
- Sorgu parametreleri, kayıtlı sorgular ve kod parçacıkları
- Otomatik işleme (auto-commit) veya Commit / Rollback ile elle işlemler
- Yürütme planları

**Sonuçlar**
- Akışlı ızgara, sunucu tarafında iptal, filtreler, seçim istatistikleri
- Bir yabancı anahtarı başvurulan satıra kadar takip etme
- Hücreleri yerinde düzenleme; değişiklikler bir işlem (transaction) içinde uygulanır
- Değer görüntüleyici: metin, JSON ağacı, hex, resim

**Nesneler**
- Sayfalama ve sunucu tarafında arama özellikli nesne ağacı
- Tablo yapısı sekmesi, ilişki diyagramı
- Saklı yordamlar, işlevler, tetikleyiciler ve Oracle paketleri için kaynak kodu ve derleme

**İçe ve dışa aktarma**
- CSV ve Excel içe aktarma
- Tüm sonucu sunucudan akış halinde alma dahil olmak üzere CSV, xlsx, JSON, SQL INSERT, Markdown ve HTML dışa aktarma

**Yönetim**
- Sunucu etkinliği: oturumlar, sorgu sonlandırma, sunucu değişkenleri
- Redis: anahtar tarayıcısı, her değer türü için görüntüleyici, komut penceresi

## Performans

<p align="center">
  <img src=".github/assets/compare-load.gif" alt="1.000.000 satır yükleyen Locus (solda) ve DBeaver (sağda)" width="900">
</p>

`SELECT *` ile 1.000.000 satırlık, 12 sütunlu bir tabloyu yüklerken solda Locus, sağda DBeaver 26.0.5. Locus satırları daha gelirken gösterir ve sorguyu durdurmanıza olanak tanır; GIF gerçek zamanlıdır.

| | Locus | DBeaver |
|---|---|---|
| Yükleme süresi, 1.000.000 satır | 1,5 - 1,7 sn (3 çalıştırma) | 2,9 sn (1 çalıştırma; ikinci çalıştırma sürücü hatasıyla başarısız oldu) |
| Boştayken bellek | yaklaşık 100 MB | yaklaşık 340 MB |
| Yüklemeden hemen sonraki bellek | yaklaşık 360 MB | yaklaşık 1,3 GB (tepe 1,4 GB) |
| Sonucu kapattıktan sonraki bellek | saniyeler içinde yaklaşık 107 MB | yaklaşık 1,37 GB, serbest bırakılmadı |

Nasıl ölçüldü: Intel Core i5-14400F, 15,8 GB RAM, Windows 11, aynı makinede 127.0.0.1 üzerinden TLS olmadan MariaDB 11.8.5. Locus, sekme başına satır sınırı kapalı olan yayın derlemesidir (Ayarlar'da belirlenen ayrı bir 1.000.000 satırlık bellek sınırı hala geçerlidir; bu tabloda tam olarak o kadar satır vardır). DBeaver, getirme boyutu (fetch size) 1.000.000'a yükseltilmiş (varsayılanı 200) varsayılan 1 GB yığınını (heap) kullanır, bu nedenle her şeyi tek seferde yükler. Bellek, işlemin yaklaşık saniyede bir örneklenen özel belleğidir. İki program ayrı oturumlarda ve DBeaver yalnızca bir kez ölçüldü, bu yüzden DBeaver sütununu bir kıyaslama olarak değil, tek bir gözlem olarak okuyun. Locus her zaman daha hızlı değildir: 100.000 satırlık bir sonuçta ikisi de bir saniyenin altında tamamlandı.

## Kurulum

[Releases](../../releases) sayfasından indirin ve kurulum dosyasını `locus-<version>-windows-x64-setup.exe` (kullanıcı başına, yönetici izni gerekmez, Başlat menüsü girişi ve kaldırıcısı vardır) ya da hiçbir şey kurmadan tek dosya olarak taşınabilir `locus-<version>-windows-x64.exe` dosyasını çalıştırın. Oracle ve SQL Server desteği yerleşiktir, ek dosya gerekmez: ilk Oracle veya SQL Server bağlantısı `%LOCALAPPDATA%\Locus\sidecar\` içine küçük bir yardımcı açar.

Derlemeler kod imzalı değildir, bu nedenle SmartScreen ilk seferde uyarabilir. Bir indirmeyi doğrulamak için:

```powershell
# sürüm sayfasındaki .sha256 dosyasıyla karşılaştırın
Get-FileHash .\locus-<version>-windows-x64.exe -Algorithm SHA256

# GitHub CLI ile derleme kökeni (provenance)
gh attestation verify .\locus-<version>-windows-x64.exe --repo sao-coding/locus

# minisign imzası (anahtar minisign.pub içinde de bulunur)
minisign -Vm .\locus-<version>-windows-x64.exe -P RWRDNREpYa8EZ59rUGsAnTVNIMjNfUWhciyq6SgS2MpNZvMGj0yVAZ0s
```

Ayarlar, kayıtlı bağlantılar ve geçmiş `%APPDATA%\Locus` içinde yer alır. Sıfırlamak için klasörü silin. Bunun dışındaki tek dosya Oracle yardımcısıdır (`%LOCALAPPDATA%\Locus\sidecar\`); her şeyi kaldırmak için o klasörü de silin.

Günde yaklaşık bir kez Locus, GitHub'a daha yeni bir sürüm olup olmadığını sorar (yalnızca `User-Agent: Locus/<version>` gönderilir) ve bunu durum çubuğunda gösterir. Yeni bir sürüm arka planda indirilir ve yalnızca siz Yeniden Başlat ve Güncelle'yi seçtiğinizde kurulur; yalnızca minisign imzası `minisign.pub` içindeki anahtara aitse kurulur. Scoop kurulumu `scoop update` komutuna bırakılır. Her ikisi de Settings › About içinden değiştirilir.

## Klavye

| Tuşlar | Eylem |
|---|---|
| `Ctrl+K` / `Ctrl+Shift+P` | Komut paleti |
| `Ctrl+Enter` / `Ctrl+Shift+Enter` | İmleçteki deyimi / tüm betiği çalıştır |
| `Ctrl+E` | İmleçteki deyimi açıkla (Explain) |
| `Ctrl+S` | Sorguyu kaydet |
| `Ctrl+T` / `Ctrl+W` | Yeni sekme / sekmeyi kapat |
| `Ctrl+\` / `Ctrl+Shift+\` | Sağa böl / aşağı böl |
| `Ctrl+Shift+M` | Geçerli bölmeyi büyüt |
| `Ctrl+1…9` | Alan (Space) değiştir |
| `Ctrl+B` / `Ctrl+J` | Kenar çubuğu / sağ panel |
| `Ctrl+Shift+E` | Sonucu dışa aktar |
| `Ctrl+,` | Ayarlar |

Tam liste Ayarlar'da bulunur.

## SSS

**Hangi Windows sürümleri çalışır?** Windows 10 ve 11, 64-bit.

**Hangi veritabanları?** MySQL, MariaDB, PostgreSQL, SQLite, Redis, Oracle ve SQL Server. ClickHouse veya MongoDB desteği yoktur.

**Oracle için Oracle istemcisi gerekir mi?** Hayır. Yardımcı, saf Go sürücüsü ([go-ora](https://github.com/sijms/go-ora)) kullanır ve `locus.exe` içine gömülüdür, dolayısıyla kurulacak bir şey yoktur. İlk Oracle bağlantısında `%LOCALAPPDATA%\Locus\sidecar\` konumuna açılır.

**Parolam bir yere gönderiliyor mu?** Hayır. [Gizlilik](#gizlilik) bölümüne bakın.

## Sorun bildirme

Bir [issue](../../issues/new/choose) açın. Hangi veritabanına ve sürüme bağlandığınızı ve ne yaptığınızı belirtin. Asla parola veya bağlantı dizesi yapıştırmayın. Bir güvenlik sorunu için [SECURITY.md](SECURITY.md) dosyasına bakın ve herkese açık bir issue açmayın.

## Kaynak koddan derleme

Windows, güncel bir kararlı Rust ve Go (Oracle yardımcısı için) gerekir.

```powershell
cargo build --release -p app       # target\release\locus.exe
.\sidecar\build.ps1                # sidecar\bin\sidecar.exe
cargo test --workspace --lib --bins
```

`Cargo.lock` dosyasını yeniden oluşturmayın: `gpui-kit` bir anlık görüntüdür (snapshot) ve yeni bir çözümleme derlemeyi bozar.
Daha fazlası [CONTRIBUTING.md](CONTRIBUTING.md) dosyasındadır. Kaynak kodunun bir haritası [docs/README.md](docs/README.md) içindedir.

## Gizlilik

Locus'ta telemetri, hesap, güncelleme kontrolü ve kendi ağ trafiği yoktur. Yalnızca yapılandırdığınız veritabanlarına ve SSH ana bilgisayarlarına bağlanır. Parolalar hiçbir zaman bir dosyaya değil, Windows Kimlik Bilgileri Yöneticisi'ne gider. Sorgu geçmişi ve denetim günlükleri makinenizdeki `%APPDATA%\Locus` içinde kalır ve sonuç verileri oraya asla yazılmaz. Locus'un yazdığı diğer tek dosya `%LOCALAPPDATA%\Locus\sidecar\` içindeki Oracle yardımcısıdır.

## Teşekkürler

- Arayüz için [GPUI](https://www.gpui.rs/) ve `gpui-kit`
- Alanlar (Spaces) ve dikey sekmeler fikri için [Arc](https://arc.net)

Paketlenen tüm bileşenlerin lisansları [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) dosyasındadır.

## Lisans

[AGPL-3.0](LICENSE).
