# Markdown Çevirici

Dosya seçip Markdown'a çeviren, tamamen tarayıcıda çalışan basit bir web uygulaması. Dosyalar hiçbir sunucuya gönderilmez.

## Desteklenen dosyalar

| Tür | Uzantı | Notlar |
| --- | --- | --- |
| Word | `.docx` | Başlıklar, listeler, tablolar, kalın/italik, bağlantılar ve (isteğe bağlı) görseller |
| PDF | `.pdf` | Metin çıkarılır; yazı boyutuna bakarak başlıklar tahmin edilir. Taranmış (resim) PDF'lerde metin olmaz |
| Web sayfası | `.html`, `.htm` | Tablolar ve kod blokları dahil |
| Tablo | `.xlsx`, `.xls`, `.ods`, `.csv`, `.tsv` | Her sayfa bir Markdown tablosu olur |
| JSON | `.json` | Nesne dizileri tabloya, diğerleri kod bloğuna |
| Metin | `.txt`, `.md`, `.rtf` | Olduğu gibi (RTF'den biçim kodları temizlenir) |

## Kullanım

1. `index.html` dosyasını tarayıcıda aç (ya da GitHub Pages üzerinden yayınla).
2. Dosyayı seç veya sürükleyip bırak.
3. Soldaki Markdown'ı istersen düzenle, sağda önizlemesini gör.
4. **Kopyala** veya **.md olarak indir**.

## GitHub Pages ile yayınlama

Depo ayarlarında **Settings → Pages → Branch: `main` / `(root)`** seçip kaydet. Birkaç dakika içinde uygulama `https://<kullanıcı-adın>.github.io/markdownconverter/` adresinde açılır.

## Kullanılan kütüphaneler

[mammoth](https://github.com/mwilliamson/mammoth.js), [turndown](https://github.com/mixmark-io/turndown), [pdf.js](https://mozilla.github.io/pdf.js/), [SheetJS](https://sheetjs.com/), [marked](https://marked.js.org/), [DOMPurify](https://github.com/cure53/DOMPurify) — hepsi jsDelivr CDN üzerinden yüklenir.
