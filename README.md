# Ev Ağı Gece Trafiği Rehberi (AdGuard Home)

Ek donanım almadan, elindeki **Mac** veya **Windows** bilgisayarla evdeki tüm cihazların arka planda hangi adreslere bağlandığını görme rehberi.

İstersen önce **hiçbir şeyi engellemeden** sadece izleyebilir, istersen tek tıkla ev genelinde reklam ve takip korumasını açabilirsin.

---

## Nasıl çalışır?

Evdeki telefon, akıllı TV, robot süpürge ve akıllı prizler internette bir adrese bağlanmadan önce alan adını (ör. `ornek.com`) sormak için modemin verdiği DNS sunucusuna gider.

1. Bilgisayarına açık kaynaklı ve ücretsiz **[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)** kurarsın.
2. Modeminin **DHCP Sunucusu › Birincil DNS** alanına bu bilgisayarın yerel IP adresini yazarsın.
3. Evdeki her cihazın bağlantı istekleri önce bu bilgisayardan geçer, hız kaybetmeden normal internete çıkar ve tarayıcıdaki panelde (`http://127.0.0.1:3000`) cihaz cihaz görünür.

---

## Adım 1: Bilgisayarın yerel IP adresini öğren

### Mac
Terminal'i aç ve çalıştır:
```bash
ipconfig getifaddr en0 || ipconfig getifaddr en1
```
Çıkan adres `192.168.x.x` biçimindedir (ör. `192.168.1.50`).

### Windows
Komut İstemi (CMD) veya PowerShell'de:
```powershell
ipconfig
```
Aktif Wi-Fi veya Ethernet altındaki **IPv4 Adresi** (`192.168.x.x`).

> **İpucu:** Test boyunca bilgisayarın IP adresi değişmesin diye modem uygulamasında bu bilgisayar için **Adres Rezervasyonu (DHCP Reservation)** açman iyi olur.

---

## Adım 2: AdGuard Home'u indir ve başlat

Resmi sürüm sayfasından sistemine uygun arşivi indir:
- **Mac (Apple Silicon M1/M2/M3/M4):** `AdGuardHome_darwin_arm64.zip`
- **Mac (Intel):** `AdGuardHome_darwin_amd64.zip`
- **Windows (64-bit):** `AdGuardHome_windows_amd64.zip`
- İndirme: https://github.com/AdguardTeam/AdGuardHome/releases/latest

### Mac'te pasif (engellemesiz) başlatma
İndirip açtığın klasörde Terminal ile:
```bash
# Bilgisayar uyumasin diye caffeinate ile, port 53 icin sudo ile calistir:
caffeinate -s sudo ./AdGuardHome -c AdGuardHome.yaml -w ./data
```
*(Bu repodaki `AdGuardHome.example.yaml` dosyasını kullanabilir ya da ilk çalıştırmada açılan `http://127.0.0.1:3000` kurulum sihirbazından ilerleyebilirsin.)*

### Windows'ta başlatma
1. Klasörü açıp **PowerShell'i Yönetici olarak** çalıştır.
2. `.\AdGuardHome.exe` komutunu ver.
3. Windows Güvenlik Duvarı izin isterse **Özel ağlar (Private networks)** için izin ver.
4. Tarayıcıdan `http://127.0.0.1:3000` adresini açıp kurulumu tamamla.

> **Sadece izlemek (engelleme yapmamak) için:** Panelde üstten **Korumayı devre dışı bırak** düğmesine basabilir ya da `AdGuardHome.example.yaml` içindeki `protection_enabled: false` ayarıyla başlatabilirsin.

---

## Adım 3: Modem ayarını bilgisayara yönlendir

Modem / router arayüzünde veya uygulamasında (ör. TP-Link Deco, Keenetic, ASUS, Türk Telekom / Superonline modemler):

1. **İnternet (WAN) DNS'ine değil**, **Yerel Ağ / DHCP Sunucusu** bölümüne git.
   *(WAN DNS değiştirirsen tüm sorgular modemden geliyormuş gibi tek IP altında toplanır; cihazları ayrı göremezsin.)*
2. **Birincil DNS (Primary DNS):** Adım 1'de bulduğun bilgisayar IP'sini yaz (ör. `192.168.1.50`).
3. **İkincil DNS (Secondary DNS):** **Boş bırak.** *(İkincil alana başka DNS yazarsan cihazlar bilgisayarı atlayabilir.)*
4. **Kaydet.**

Cihazların hemen yeni ayarı alması için telefonun Wi-Fi'ını kapatıp açabilir ya da bilgisayarın IP'sini sabitledikten sonra modemi bir kez yeniden başlatabilirsin.

---

## Adım 4: Canlı izle ve cihazları isimlendir

Tarayıcıda **`http://127.0.0.1:3000`** adresini aç:
- **Sorgu Günlüğü:** Hangi cihazın saniye saniye hangi adrese istek attığını görürsün.
- **Ayarlar › İstemci Ayarları:** IP adreslerine isim verebilirsin (*Robot Süpürge*, *Akıllı Priz*, *Telefon* gibi).

### Önemli notlar
- **Özel DNS (Private DNS) açık Android telefonlar** veya **gömülü DNS kullanan bazı akıllı cihazlar** modemin verdiği DNS'i atlayabilir; bunlar panelde ya çok az görünür ya da hiç görünmez.
- **Reklam ve takip engellemeyi açmak istersen:** Panelde **Korumayı etkinleştir** düğmesini açıp **Filtreler › DNS Engelleme Listeleri** altından varsayılan *AdGuard DNS filter* listesini aktif etmen yeterli.

---

## Adım 5: Test bitince eski haline dönme

1. Modemde **DHCP Sunucusu › Birincil DNS** alanını tekrar **boş bırakıp Kaydet**.
2. Bilgisayarda AdGuard Home penceresini `Ctrl + C` ile kapat.
3. Gerekirse modemi yeniden başlat (veya cihazlarda Wi-Fi kapat-aç yap).

> **Uyarı:** Modem DNS'i hala bilgisayara bakarken bilgisayarı kapatırsan evdeki cihazlar adres çözemez. Önce modemden DNS'i temizle, sonra programı kapat.

---

## Örnek pasif yapılandırma

Bu repodaki [`AdGuardHome.example.yaml`](./AdGuardHome.example.yaml) dosyası:
- Engelleme **kapalı** (pasif gözlem modu),
- Hız sınırı (`ratelimit`) **kapalı** (gürültülü cihazların gerçek sayısı eksiksiz görünür),
- Web paneli yalnız kendi bilgisayarından erişilebilir (`127.0.0.1:3000`),
- Sorgular paralel olarak `1.1.1.1` ve `8.8.8.8` üzerinden çözülür.
