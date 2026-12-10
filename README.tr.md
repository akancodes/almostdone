<p align="center">
  <img src="src-tauri/icons/128x128@2x.png" width="112" height="112" alt="">
</p>

<h1 align="center">almostdone</h1>

<p align="center">
  <b>Windows, macOS ve Linux için ücretsiz, açık kaynak bir IDM alternatifi.</b><br>
  İndirmeleriniz biter. Benim uyku düzenim bitmez.
</p>

<p align="center">
  <a href="https://github.com/akancodes/almostdone/releases/latest"><b>İndir</b></a> ·
  Sonsuza dek ücretsiz, çünkü ödeme sayfası eklemeyi unuttum ·
  Reklam yok, hesap yok, takip yok ·
  <a href="README.md">English</a> ·
  <a href="https://madeat3am.dev">madeat3am.dev</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
  <img src="docs/screenshot-light.png" alt="Kartları dolan iki indirme, sırasını bekleyen bir dosya ve biten bir dosyayla, iş bitince bilgisayarı kapatmaya ayarlı almostdone">
</picture>

## Neden almostdone

Tarayıcınız dosyayı tek bağlantıdan, saat başı para alıyormuş gibi indirir. Çoğu sunucu tek bir bağlantının
hızını sınırlar; büyük dosya sürünür, ilerleme çubuğu da yirmi dakika boyunca "neredeyse bitti" der.

almostdone dosyayı parçalara böler, parçaları birkaç bağlantıdan yan yana indirir, sonra birleştirir. Internet
Download Manager'la (IDM) aynı fikir; lisans anahtarı, açılır pencereler ve 2004'ten kalma arayüz hariç. Bir
pencere, linki yapıştıracağınız bir alan ve kısa bir ayarlar sayfası. Ürünün tamamı bu. Biliyorum.

Sabah 9'da sınavı olan bir mühendislik öğrencisi tarafından gece 3'te yazıldı. Çalışıyor. En azından benim
makinemde, bir de Windows, macOS ve Linux CI makinelerinde; onlar benden daha az affedici.

## Neler yapar

- **Parça parça indirir.** Her parça kendi bağlantısından gelir, varsayılan olarak 8 bağlantı. Bağlantı başına
  hız sınırı koyan bir CDN'de bu birkaç kat hız demek: 148 MB'lık bir Linux çekirdeği arşivi 8,6 saniye yerine
  2,6 saniyede indi.
- **Her bağlantıyı meşgul tutar.** Erken biten bir bağlantı, hâlâ inmekte olan en büyük parçanın yarısını
  devralır; böylece indirmenin sonu tek bir yavaş bağlantıyı beklemez. Susan ya da damla damla akan bir
  bağlantının parçasının tamamı devralınır.
- **Sunucu isterse geri çekilir.** Bazı sunucular çok bağlantı açanları yavaşlatır ya da fazlasını
  "429 Too Many Requests" ile geri çevirir. almostdone bunu fark eder, bir süre tek bağlantıyla dener ve hangisi
  hızlıysa onda kalır. Amacı hiçbir zaman tarayıcınızdan yavaş olmamak.
- **Duraklatır ve devam eder.** Bir indirmeyi durdurup sonra devam ettirebilirsiniz; almostdone'u kapatsanız ya da
  bilgisayarı yeniden başlatsanız bile. Sunucudaki dosya değişirse, indirme sürerken de olsa arada da olsa, almostdone
  bunu anlar ve iki sürümü karıştırmak yerine baştan başlar.
- **Kopan bağlantıya takılmaz.** Kopan ya da takılan bir bağlantı tam kaldığı yerden yeniden açılır. GitHub'ın
  sürüm indirmeleri gibi, süresi dolan imzalı bir adrese götüren linklere yeniden sorulur.
- **Sıra bekletir.** On link yapıştırın, üçü aynı anda iner; diğerleri sıralarını bekler ve kendiliğinden başlar.
  *Start now* biriyle sırayı atlatır, *Pause all* her şeyi durdurur.
- **Başkalarına da yer bırakır.** Bir hız sınırı bütün indirmeleri toplamda, diyelim saniyede 5 MB'ta tutar;
  evdeki diğerleri film izlemeye devam edebilir. Sınır hemen, sürmekte olan indirmelere de uygulanır.
- **İş bitince uyutur ya da kapatır.** İnecek bir şey kalmayınca bilgisayarı uyku moduna almasını, kapatmasını
  ya da kendisinin kapanmasını söyleyin. Önce bir dakika bekler; başındaysanız fikrinizi değiştirebilirsiniz.
  Sorun yüzünden duran bir indirme varsa bunu da söyler. Bir şey inerken bilgisayar kendiliğinden uykuya
  geçmez, ekran yine de kapanabilir.
- **Dosya hazır olunca haber verir;** almostdone önde değilse bir bildirimle.
- **Kopyalanan linki yakalar.** Tarayıcıda bir link kopyalayıp almostdone'a geçin: link alanda hazırdır, geriye
  Enter'a basmak kalır. Bir indirmeye sağ tıklayarak linkini kopyalayabilir, yeniden indirebilir ya da
  klasöründe gösterebilirsiniz.
- **Ne yaptığını gösterir.** Her indirme soldan dolan bir karttır, adının yanında büyük bir yüzde durur: bayt
  gelirken çizgili, sırasını beklerken kesik kenarlı, bitince dolu. Bir karta
  tıklayınca her biri kendi başlangıcından dolan parçalar, linki ve klasörü görünür.
- **Her pencereye uyar.** Genişlettikçe kartlar iki, sonra üç sütuna dizilir; pencere bıraktığınız yerde ve
  boyutta açılır.
- **Bir şeride küçülür.** *Mini mode* pencerenin yerine her şeyin üstünde duran, bütün indirmelerle birlikte dolan
  küçük bir şerit koyar. Geri dönmek için tıklayın, istediğiniz yere sürükleyin.
- **Ayağınıza dolanmaz.** Açık ve koyu tema sisteminizi izler. İlerleme görev çubuğundaki düğmede ya da
  Dock simgesinde de görünür.

## İndir

| Sistem | Dosya |
| --- | --- |
| Windows 10 ve 11 | [almostdone-windows-setup.exe](https://github.com/akancodes/almostdone/releases/latest/download/almostdone-windows-setup.exe); kurmadan çalıştırmak için [almostdone-windows-portable.exe](https://github.com/akancodes/almostdone/releases/latest/download/almostdone-windows-portable.exe) |
| macOS 11 ve sonrası, Apple Silicon ve Intel | [almostdone-mac.dmg](https://github.com/akancodes/almostdone/releases/latest/download/almostdone-mac.dmg) |
| Linux | [AppImage](https://github.com/akancodes/almostdone/releases/latest/download/almostdone-linux-amd64.AppImage) · Debian, Ubuntu ve Mint için [.deb](https://github.com/akancodes/almostdone/releases/latest/download/almostdone-linux-amd64.deb) · Fedora ve openSUSE için [.rpm](https://github.com/akancodes/almostdone/releases/latest/download/almostdone-linux-x86_64.rpm) |

### İlk açılışta

almostdone ücretli bir Apple ya da Microsoft sertifikasıyla imzalı değil, bu yüzden sisteminiz ilk çalıştırmada bir
kez sorar:

- **Windows:** SmartScreen *Windows bilgisayarınızı korudu* derse **Ek bilgi**'ye, sonra **Yine de çalıştır**'a
  tıklayın. Kurulum yalnızca sizin kullanıcınız için yapılır, yönetici izni gerekmez.
- **macOS:** almostdone'u bir kez açın. macOS uygulamayı denetleyemediğini söyleyince **Sistem Ayarları →
  Gizlilik ve Güvenlik**'e gidin, aşağı kaydırıp **Yine de Aç**'a tıklayın.
- **Linux:** AppImage dosyasını çalıştırılabilir yapın (`chmod +x almostdone-linux-amd64.AppImage`) ve çalıştırın;
  ya da .deb veya .rpm paketini kurun.

## Kullanımı

1. Bir dosyanın linkini kopyalayın. Tarayıcıda indirme linkine sağ tıklayıp *Bağlantıyı kopyala*'yı seçin.
2. almostdone'a yapıştırıp Enter'a basın. Her satıra bir link olmak üzere birkaç linki birden yapıştırabilir ya da
   bir linki pencereye sürükleyebilirsiniz.
3. Bu kadar. Bir indirmenin üstüne gelince duraklatabilir, devam ettirebilir, dosyayı açabilir ya da klasöründe
   gösterebilirsiniz; gerisi için sağ tıklayın, ayrıntıları için tıklayın.

Sağ alttaki **⋯** menüsünde When done, Clear finished, Mini mode ve Settings var. **Ayarlar**'da indirmelerin nereye kaydedileceği (başta İndirilenler klasörünüz), her indirmenin kaç
bağlantı açabileceği (1, 2, 4, 8 ya da 16), aynı anda kaç indirmenin süreceği (başta 3) ve bir hız sınırı (başta
kapalı) var. **When done** hiçbir şey kalmayınca bilgisayarı uyutur, kapatır ya da almostdone'dan çıkar; seçiliyken
⋯ düğmesinde bir nokta olur ve durum satırı ne olacağını söyler. **Kısayollar:** Ctrl+L (Mac'te ⌘L) link
alanına götürür, Ctrl+, (⌘,) Ayarlar'ı açar, Ctrl+M (Mac'te ⌘M küçülttüğü için ⇧⌘M) mini şeride
geçirir.

## Nasıl çalışır

1. **Önce küçük bir soru.** almostdone sunucudan dosyanın yalnızca ilk baytını ister. `206 Partial Content` cevabı,
   sunucunun dosyanın istenen her parçasını gönderebildiğini ve dosyanın ne kadar büyük olduğunu söyler.
   Gönderemeyen bir sunucudan dosya tek, sıradan bir bağlantıyla alınır.
2. **Dosya bölünür.** Her bağlantıya bir tane düşecek, hiçbiri 1 MB'tan küçük olmayacak şekilde eşit parçalara.
   Her bağlantı kendi parçasını bir HTTP `Range` isteğiyle ister; sunucuda değişen bir dosya fark edilsin diye
   isteğe `If-Range` de eklenir. Parça, indirmenin sonunda duracağı yerin yanındaki `.almostdone` dosyasında doğrudan
   kendi yerine yazılır. Bağlantılar bilerek HTTP/1.1 konuşur: HTTP/2 hepsini tek bir
   TCP bağlantısından taşırdı, indirme yöneticisinin kaçındığı şey de tam olarak bu.
3. **Boşa çıkan bağlantılar diğerlerine yardım eder.** İşini bitiren bir bağlantı, hâlâ inmekte olan en büyük
   parçanın ikinci yarısını devralır. 5 saniyedir hiçbir şey göndermeyen ya da başka bir bağlantının hızının
   on altıda birinde sürünen bir bağlantının parçasının tamamı devralınır ve o bağlantı kapanır; bazı sunucular
   fazladan açılan bağlantılara bilerek damla damla gönderir.
4. **Hız izlenir.** Bağlantılar böyle sürünürse almostdone birkaç saniyeliğine tek bağlantı dener ve hepsinin
   toplamından iyiyse onda kalır.
5. **Diske ulaşmayan hiçbir şey sayılmaz.** almostdone iki saniyede bir, yazdıklarını kalıcı olarak diske koyması için
   sisteme seslenir; kaydettiği ilerleme yalnızca o baytları sayar. Çökme ya da elektrik kesintisi en fazla
   birkaç saniyeye mal olur. Her bayt yerine
   gelince `.almostdone` dosyası asıl adını alır. Var olan bir dosyanın üzerine asla yazılmaz: ikinci bir
   `rapor.pdf`, `rapor (1).pdf` olur.
6. **Hız sınırı için tek bütçe.** Sınır konunca her indirmenin her bağlantısı, aldığını tutmadan önce saniyedeki
   bayt bütçesinden payını alır; bütçe bitmişse bekler. Bekleyen bağlantı hiçbir şey okumaz, böylece sunucu da
   ona göre yavaşlar; sırasını bekleyen bir bağlantı da asla takılmış sanılmaz.

İndirme motoru [`engine/`](engine) klasöründe, kendi başına bir Rust kütüphanesi. Testleri; yavaşlayabilen,
bağlantı koparan, fazla bağlantıyı reddeden, damla damla gönderen, susan ya da dosyayı yolda değiştiren yerel bir
sunucudan indirme yapar. Terminalden de çalışır:

```bash
cargo run --release -p almostdone-engine --example get -- https://example.com/buyuk.iso
```

## Bilmekte fayda var

İnce yazılar, çoğunlukla uyanıkken yazıldı.

- **Oturum açmanızı isteyen linkler çalışmaz.** Bazı bulut depolama, ders ve ücretli indirme siteleri dosyayı
  yalnızca çerezlerinizi bilen tarayıcınıza verir; almostdone'da o çerezler yok. Doğrudan linkler çalışır: sürüm
  sayfaları, yansı sunucular, CDN'ler ve herkese açık dosya linkleri.
- **Gizlilik.** almostdone, sizin başlattığınız indirmeler dışında hiçbir yere bir şey göndermez; açılırken GitHub'a
  yalnızca yeni bir sürüm çıkıp çıkmadığını sorar. Çıktıysa durum çubuğundaki bir not o sürüme götürür. Panoya
  yalnızca penceresini öne getirdiğinizde bakar ve orada bulduğunu yalnızca baştan sona linkse kullanır.
- **Bir Mac'i kapatmak** System Events üzerinden olur; bu yüzden *Shut down*'ı ilk seçtiğinizde macOS, almostdone'un
  buna izni olup olmadığını sorar. Hayır dediyseniz **Sistem Ayarları → Gizlilik ve Güvenlik → Otomasyon**'dan
  izin verebilirsiniz.
- **Nerede ne tutulur.** İndirme listesi ve ayarlar, uygulama verisi klasörünüzdeki iki küçük JSON dosyasıdır:
  Windows'ta `%APPDATA%\dev.madeat3am.almostdone`, macOS'ta `~/Library/Application Support/dev.madeat3am.almostdone`, Linux'ta
  `~/.local/share/dev.madeat3am.almostdone`.
- **Adlar temizlenir.** Sunucudan gelen bir addan Windows, macOS ya da Linux'un kaldıramayacağı karakterler ve
  `rapor.exe`'yi PDF gibi gösterebilecek görünmez karakterler çıkarılır.
- **Wayland kullanan Linux'ta** pencerelerin nerede açılacağına masaüstü karar verir; bu yüzden almostdone pencereyi ve
  mini şeridi bıraktığınız yere geri koyamaz, şerit de her zaman üstte kalmayabilir. X11, Windows ve macOS'ta
  ikisi de çalışır.
- **Bir indirmeyi kaldırmak** onu listeden çıkarır. Bitmiş dosya olduğu yerde kalır; bitmemiş birinin `.almostdone`
  dosyası silinir.

## Kaynaktan derlemek

[Rust](https://rustup.rs), Node.js 18 ya da sonrası, Linux'ta da Tauri'nin
[gereksinimlerindeki](https://v2.tauri.app/start/prerequisites/) sistem kütüphaneleri (WebKitGTK ve diğerleri)
gerekir.

```bash
npm install
npm run dev      # uygulama; ui/ klasörünü değiştirdikçe yenilenir
npm run build    # sisteminiz için bir kurulum dosyası, target/release/bundle içinde
cargo test       # bütün testler; motorunkiler pencere gerektirmez
node --test 'tests/ui/*.test.cjs'   # pencerenin kendi mantığı, pencere olmadan
```

Pencereyi düz bir tarayıcıda görmek için depoyu sunun (`python3 -m http.server`) ve
`/tests/ui/preview.html?fixture=mixed` adresini açın; `ui/` klasörünü uygulamanın yerine geçen bir taklitle çalıştırır.

| Klasör | İçinde ne var |
| --- | --- |
| [`engine/`](engine) | İndirme motoru: ilk soru, parçalar, bağlantılar, hız izleme ve kaldığı yerden devam. Arayüzü yok. |
| [`src-tauri/`](src-tauri) | Onu saran, [Tauri](https://tauri.app) ile yapılmış masaüstü uygulaması: liste, ayarlar ve pencerenin çağırdığı komutlar. |
| [`ui/`](ui) | Pencere ve mini şerit: düz HTML, CSS ve JavaScript; derleme adımı yok. |
| [`tests/`](tests) | Pencerenin mantık testleri, tarayıcı önizlemesi ve gerçek pencerelerin Xvfb altındaki kontrolleri. |

Hata bildirimleri ve pull request'ler memnuniyetle karşılanır; issue açın, zaten uyanığım. almostdone küçük kalmak
istiyor, bu yüzden yeni bir özelliğin yerini hak etmesi gerekiyor; "ama IDM'de var" tek başına bir sebep değil.

## Gece 3'te yapıldı

almostdone, [madeat3am.dev](https://madeat3am.dev)'deki küçük araçlardan biri: kimsenin istemediği, uyumam
gereken saatlerde yapılmış şeyler. Garanti yok. Canlıda test edildi. Hiç toplantı yapılmadı.

## Lisans

[MIT](LICENSE) © 2026 Bayram Akan. `ui/fonts/` içindeki [Geist](https://github.com/vercel/geist-font) yazı tipleri
[SIL Open Font License](ui/fonts/OFL.txt) ile gelir.
