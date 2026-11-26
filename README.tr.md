<p align="center">
  <img src="assets/banner.png" alt="python-code-snippets — 14 küçük, bağımsız Python aracı" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT Lisansı"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-blue.svg" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/tools-14-orange.svg" alt="14 araç">
  <img src="https://img.shields.io/badge/deps-mostly%20stdlib-lightgrey.svg" alt="Çoğunlukla standart kütüphane">
</p>

<p align="center"><a href="README.md">English</a> · <b>Türkçe</b></p>

# python-code-snippets

Dosya yönetimi, medya dönüştürme, ağ ve proje kurulumu için **gerçekten kullandığım 14 küçük, bağımsız Python aracı.**

Bu repo bir framework değil. Her araç kendi klasöründe durur ve tek başına çalışır. Sadece ihtiyacın olanı kopyalaman yeterli. Çoğu yalnızca Python standart kütüphanesini kullanır. Ek paket gerektirenler aşağıdaki tabloda belirtilmiştir.

## Hızlı başlangıç

```bash
git clone https://github.com/Mefamex/python-code-snippets.git
cd python-code-snippets/netsweep      # istediğin araç klasörü
python main.py --help
```

## Araçlar

### 📁 Dosya ve dizin
| Araç | Ne yapar | Gereksinim |
| --- | --- | --- |
| [directory_explorer](directory_explorer/) | Dizin ağacını gezer, boyutları hesaplar, sonucu JSON ve TXT olarak dışa aktarır | stdlib |
| [file_analyzer.py](file_analyzer.py) | Bir klasörü özyinelemeli tarar, dosya türü, sayı ve boyut tablosu çıkarır | stdlib |
| [web_FileTreeCreator](web_FileTreeCreator/) | Web sitesi ya da doküman klasörü için JSON dosya ağacı oluşturur (boyut, tarih, tam URL) | stdlib |
| [web_LinkTreeCreator](web_LinkTreeCreator/) | `.html` dosyalarını tarayıp site gezintisi için JSON link ağacı kurar | stdlib |

### 🎞️ Medya
| Araç | Ne yapar | Gereksinim |
| --- | --- | --- |
| [convert_to_wav](convert_to_wav/) | Klasördeki tüm ses dosyalarını 44.1 kHz / 16-bit / mono WAV'a toplu dönüştürür | `ffmpeg` |
| [image-converter](image-converter/) | Görselleri Instagram boyut ve kalite sınırlarına göre yeniden boyutlandırır ve sıkıştırır (RAW ve HEIC dahil) | `Pillow` |
| [image_metadata_modify](image_metadata_modify/) | Fotoğrafların EXIF meta verisini okur, düzenler ve raporlar | `Pillow`, `piexif` |
| [m3u8_video_downloader](m3u8_video_downloader/) | `.m3u8` yayın bağlantısını indirip `.mp4` olarak kaydeder | `ffmpeg`, `requests` |

### 🌐 Ağ
| Araç | Ne yapar | Gereksinim |
| --- | --- | --- |
| [netsweep](netsweep/) | Yerel ağdaki canlı cihazları sürekli bulur ve portlarını paralel tarar. Linux ve Windows, JSON/CSV çıktı | stdlib (isteğe bağlı `nmap`) |
| [localHost-server](localHost-server/) | Bulunduğun klasörü HTTP üzerinden yayınlar, ilk boş portu kendisi seçer | stdlib |

### 🛠️ Geliştirme ve proje kurulumu
| Araç | Ne yapar | Gereksinim |
| --- | --- | --- |
| [check_file_dependencies](check_file_dependencies/) | Bir modülün bağımlılıklarını kontrol eder, eksikleri kurar, sürüm uyumunu doğrular | `packaging` |
| [pip_update_install_necessary](pip_update_install_necessary/) | Tüm pip paketlerini tek seferde günceller, kurulu paket listesini yedekler | `pip` |
| [python_project_structuring](python_project_structuring/) | Yeni bir Python projesi için hazır klasör yapısı oluşturur | stdlib |
| [multiThread](multiThread/) | Kendi betiklerine ekleyebileceğin küçük, thread-safe bir thread pool | stdlib |

Klasörlerin çoğunda kullanım ve örnekleri anlatan ayrı bir README var.

## Sorumlu kullanım

- **netsweep** bir port tarayıcıdır. Sadece sana ait ya da test izni olan ağları tara.
- **m3u8_video_downloader** yalnızca indirme hakkın olan içerikler içindir.

## Katkı

Bir hata buldun ya da buraya uyan küçük bir aracın mı var? [Issue](https://github.com/Mefamex/python-code-snippets/issues) aç ya da PR gönder. Kural basit: araç bağımsız olsun, her araç kendi klasöründe dursun ve kısa bir README'si olsun.

## Lisans

[MIT](LICENSE) © 2025-2026 [Mefamex](https://github.com/Mefamex)
