# YouTube Otomasyon (n8n)

Konu ve dil seçerek haftalık YouTube içerik planı çıkaran, yapay zekâ ile video üreten ve onay sonrası YouTube'a yükleyen iki n8n workflow'u.

## Workflow'lar

### 1. `youtube-otomasyon.json` (planlama)
1. Form üzerinden konu, hafta sayısı ve içerik dili girilir.
2. Gemini ile anahtar kelimeler üretilir.
3. Apify YouTube Scraper ile en çok izlenen videolar bulunur ve analiz tablosuna kaydedilir.
4. Gemini bu videolardan yeni video fikirleri, başlık, açıklama ve yayın takvimi üretir.
5. Takvim Telegram'dan onaya sunulur.
6. Onaylanan içerikler için sahne promptları yazılıp tabloya eklenir.

### 2. `youtube-paylasim.json` (üretim ve yayın)
1. Her gün saat 19:00'da çalışır.
2. Takvim tablosunda bugünün tarihine ait içeriği bulur.
3. Prototipal API ile video üretir.
4. Telegram'dan paylaşım onayı ister.
5. Onaylanırsa videoyu YouTube'a yükler. Reddedilirse yeniden üretim sorulur.

## Gereksinimler

- n8n
- Google Gemini API
- Google Sheets (OAuth)
- Telegram bot
- Apify hesabı (YouTube Scraper)
- Prototipal API anahtarı
- YouTube (OAuth)

## Kurulum

1. n8n'de yeni bir workflow aç, **⋯ → Import from file** ile her iki dosyayı ayrı ayrı içe aktar.
2. Credential'ları kendi hesaplarınla bağla (Google Sheets, Gemini, Telegram, YouTube).
3. İki Google Sheets tablosu oluştur ve ilgili node'lardaki tablo seçimini kendi tablolarınla değiştir.
4. Prototipal node'larında `Bearer ` kısmının sonuna kendi API anahtarını ekle.
5. Apify node'larında `token=` kısmının sonuna kendi token'ını ekle.

> API anahtarlarını JSON'a yazıp paylaşma. Mümkünse n8n credential sistemini kullan.

## Gerekli tablolar

**icerik-takvim** sütunları (adlar aynen yazılmalı, `fomat` yazımı dahil):

`tarih`, `baslik`, `aciklama`, `fomat`, `ana-tema`, `sahne-prompt`, `durum`

Tarih formatı: `29 Kasım 2026`

**analizler** sütunları:

`baslik`, `video-url`, `görüntülenme`, `begeni`, `aciklama`, `altyazi`, `sure`, `kanal-url`, `abone`, `ai-onerisi`

## Notlar

- Dosyalardaki `YOUR_...` ifadeleri yer tutucudur, kendi değerlerinle değiştirilmelidir.
- Workflow'lar Türkçe içerik ve Türkiye saat dilimi (UTC+3) için hazırlanmıştır.
