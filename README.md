<div align="center">

# Tahliye Krokisi Hazırlayıcı

**Tahliye planı ve gıda güvenliği yerleşim şeması (BRCGS / IFS) hazırlama programı**

[![Son sürüm](https://img.shields.io/github/v/release/pys60/tahliye-krokisi-releases?label=son%20s%C3%BCr%C3%BCm&color=2e7d32)](https://github.com/pys60/tahliye-krokisi-releases/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-.exe-1565c0)](https://github.com/pys60/tahliye-krokisi-releases/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-.dmg-333333)](https://github.com/pys60/tahliye-krokisi-releases/releases/latest)

## [⬇️ Son sürümü indir](https://github.com/pys60/tahliye-krokisi-releases/releases/latest)

</div>

---

> ⚠️ **v1.0.5 ve öncesini kullanıyorsanız:** Güncelleme sunucusu değişti; bir defaya mahsus **v1.0.6'yı elle** kurmanız gerekir. Sonrasında otomatik güncelleme yeniden çalışır. Ayrıntılar: **[Duyuru →](DUYURU.md)**

---

## Tanıtım

**Tahliye Krokisi Hazırlayıcı**, işletmelerin **acil durum tahliye planlarını** ve **gıda güvenliği yerleşim şemalarını**
tek elden, hızlı ve standartlara uygun şekilde çizip belgelendirmesini sağlayan bir masaüstü programıdır.

- **Kimler için:** İSG uzmanları, gıda güvenliği / kalite yöneticileri (BRCGS, IFS, ISO 22000), tesis yöneticileri ve danışmanlar.
- **Ne kazandırır:** ISO 7010 sembollerle hızlı plan çizimi; denetimlerde istenen **akış yönleri ve KKN / OPRP / GHP** işaretlemeleri; tek tıkla PDF / DXF çıktısı ve baskıya hazır görünüm.
- **Kurulumu kolay:** İndir, kur, çizmeye başla. Çevrimdışı çalışır.

## Ekran görüntüleri

**Çizim araçları ve plan görünümü**

![Giriş sekmesi ve örnek plan](screenshots/01-giris.png)

**Gıda güvenliği: akışlar, KKN / OPRP / GHP ve risk bölgeleri**

![Gıda güvenliği sekmesi](screenshots/02-gida-guvenligi.png)

**ISO 7010 güvenlik sembolleri galerisi**

![ISO 7010 sembolleri](screenshots/03-iso-7010-sembolleri.png)

**Yangın tüpleri: otomatik numara + tür bazlı takip listesi**

![Yangın tüpleri](screenshots/04-yangin-tupleri.png)

**Son Dosyalar (geçmiş) — tek tıkla yeniden açma**

![Son dosyalar](screenshots/05-son-dosyalar.png)

## Kısa kullanım rehberi

1. **Plan oluşturun.** Soldaki **PLANLAR** panelinden `+ Bina` ve `+ Kat` ile yapı ve kat ekleyin. Çizim seçili kat üzerinde yapılır.
2. **Çizim yapın.** **Giriş** sekmesindeki araçlardan birini seçin (Oda, Duvar, Yol, Merdiven, ...) ve tuval üzerine sürükleyin. `Seç` aracı ile nesneleri taşıyıp boyutlandırın.
3. **Sembol ve ölçü ekleyin.** **Ekle** sekmesinden Acil çıkış, Toplanma, Yangın tüpü, Kapı, Ölçü vb. ekleyin; tüm semboller için **Simgeler** galerisini kullanın (ISO 7010 dahil).
4. **Gıda güvenliği.** **Gıda** sekmesinden personel / ürün / atık / su / hammadde **akış oklarını**, **KKN (CCP)**, **OPRP**, **GHP** noktalarını ve **riskli bölgeleri** (yüksek / düşük / kirli) yerleştirin.
5. **Yangın tüplerini takip edin.** **Ekle › Yangın tüpü** ile plana ekleyin; her tüpe **otomatik numara** verilir ve üzerinde numara rozeti görünür. **Yangın tüpü listesi** düğmesinden tüm tüpleri **numara, tür (CO₂, Kuru Kimyevi Toz, Köpük, Su, Diğer), konum ve plana** göre görüp düzenleyin; `Git` ile ilgili plana gidin, `Yeniden Numaralandır` ile sıralayın, `Listeyi Kopyala` ile Excel'e yapıştırın.
6. **Düzenleyin.** Bir nesneyi seçince sağdaki **Biçim** panelinden renk, yazı, ölçü, yön ve dönüş ayarlarını yapın. Metni değiştirmek için etikete çift tıklayın.
7. **Antet seçin / düzenleyin.** **Sayfa Düzeni › Antet** menüsünden hazır bir başlık seçin (ör. *Yerleşim Planı*) veya **Antet düzenle** ile başlığı ve tüm başlık alanlarını (bina/kat etiketi, açıklamalar, acil telefonlar, alt not) kendiniz yazın.
8. **Hazır şablon.** **Şablonlar** düğmesinden Küçük / Orta / Büyük İşletme örnek yerleşimlerini tek tıkla ekleyin.
8. **Kaydedin, paylaşın, geri dönün.** **Dosya** sekmesinden `Kaydet` (JSON), `PDF`, `DXF`, `SVG` dışa aktarın veya `Yazdır` ile çıktı alın. `Son Dosyalar` ile son kaydettiğiniz / açtığınız dosyaları tek tıkla yeniden açın.
9. **Güncelleme.** Program açılışta yeni sürümü otomatik kontrol eder.
10. **Dil değiştirin.** Başlık çubuğundaki **TR / EN** düğmesiyle arayüz dilini değiştirin.

> **Kısayollar:** `Ctrl+Z` geri al · `Ctrl+Y` ileri al · `Ctrl+C/V` kopyala-yapıştır · `Delete` sil · Fare tekerleği ile yakınlaştır

## İndirme

| İşletim sistemi | Dosya | Açıklama |
| --- | --- | --- |
| **Windows 10 / 11 (64-bit)** | `TahliyeKrokisi-Setup-<sürüm>.exe` | Kurulum sihirbazı |
| **macOS 11+** | `TahliyeKrokisi-Setup-<sürüm>.dmg` | Disk imajı |

➡️ Tüm sürümler: **https://github.com/pys60/tahliye-krokisi-releases/releases**

## Kurulum

1. Yukarıdaki bağlantıdan işletim sisteminize uygun dosyayı indirin.
2. **Windows:** `.exe` dosyasını çalıştırıp adımları izleyin.
   **macOS:** `.dmg` dosyasını açıp uygulamayı *Applications* klasörüne sürükleyin.
3. macOS sürümü imzasız olduğundan ilk açılışta uygulamaya **sağ tıklayıp › Aç** seçin.

> **macOS — "uygulama hasarlı / geliştirici doğrulanamadı" hatası:** Sürüm notarize edilmediği için macOS karantina uyarısı verir. Uygulamayı *Applications* klasörüne taşıdıktan sonra **Terminal**'de aşağıdaki komutu çalıştırıp yeniden açın:
>
> ```bash
> xattr -cr "/Applications/Tahliye Krokisi Hazırlayıcı.app"
> ```
>
> Sonra uygulamaya sağ tıklayıp **Aç** seçin. (Bu adım yalnızca macOS için gereklidir.)

## Güncelleme

Program açılışta yeni sürümü otomatik kontrol eder ve indirir.
"Yeni sürüm hazır" bildirimi çıktığında yeniden başlatarak güncelleyebilirsiniz.

## Özellikler

- Office tarzı şerit menü; açık / koyu / kontrast temaları
- 66 ISO 7010 piktogramı (kategorili: Acil durum, Yangın, Uyarı, Zorunlu, Yasak)
- Kurum › bina › kat ağacı ve genel bakış
- Gıda güvenliği: akış okları, KKN / OPRP / GHP, taralı risk bölgeleri
- Ölçekli ölçüler, Z / L açılı oklar, şablon kütüphanesi
- **Antet (başlık):** hazır antetler (Yerleşim Planı, Acil Durum Tahliye Planı, Gıda Güvenliği Yerleşim Şeması, BRCGS/IFS...) ve tam düzenlenebilir başlık alanları
- **Yangın tüpleri:** otomatik numaralandırma ve tür bazlı takip listesi (CO₂, Kuru Kimyevi Toz, Köpük, Su, Diğer)
- **Son Dosyalar:** son kaydedilen / açılan dosyalara hızlı erişim
- **Türkçe / English:** başlık çubuğundaki TR/EN düğmesiyle arayüz dili; araçlar, menüler ve 66 ISO sembol adı dahil
- **Çift çizgi duvarlar:** duvarlar çift çizgi olarak çizilir; planda kolayca ayırt edilir
- **Trafik planı menüsü:** forklift/araç yolu (**sarı**), yürüyüş yolu (**yeşil**), yol, forklift, **hız limiti**, yaya ve trafik işaretleri
- **Ok ucu ekleme:** çizgi, yay, yol ve tahliye yönü öğelerine ok ucu (yok / sonda / iki uçta)
- **Tahliye yönü oku etiketi** ve **ilk yardım (hilal)** alternatifi
- **Odalara kapı ekleme:** oda seçilip **Kapı ekle** ile duvara tıklanır; kapı otomatik hizalanır
- **Hız limiti değeri düzenlenebilir:** hız tabelasındaki sayı panelden değiştirilir
- PDF ve DXF çıktısı, yazdırma önizlemesi, arka plan görseli

## Sistem gereksinimleri

- Windows 10 / 11 (64-bit) veya macOS 11 Big Sur ve üzeri
- 200 MB boş disk alanı

## Sık Sorulan Sorular

- **Ücretli mi?** Hayır, program ücretsizdir.
- **İnternet gerekli mi?** Hayır; program çevrimdışı çalışır. İnternet yalnızca otomatik güncelleme için kullanılır.
- **Planlarım nerede saklanır?** Bilgisayarınızda saklanır ve güncelleme kurulumunda silinmez. `Dosya › Kaydet` ile JSON olarak yedekleyebilirsiniz.
- **DWG dosyası açılıyor mu?** Doğrudan açılmaz; DWG'yi DXF'e çevirip `Dosya › DXF İçe Aktar` ile alabilirsiniz.
- **Eski bir sürümdeyim, güncellenmiyor.** v1.0.5 ve öncesi için bir defaya mahsus elle kurulum gerekir: **[Duyuru →](DUYURU.md)**
- **macOS "hasarlı / geliştirici doğrulanamadı" diyor.** Uygulamaya sağ tıklayıp **Aç** seçin (sürüm imzasızdır).

## Geliştirici

Mesut Deniz · info@renasakademi.com

---

## Sürüm notları

Her sürümün notları ilgili sürüm sayfasında listelenir: **[Releases](https://github.com/pys60/tahliye-krokisi-releases/releases)**
