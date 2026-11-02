# Müsvedde Gizlilik Politikası

Son güncelleme: 2 Kasım 2026

Müsvedde kişisel kullanım için geliştirilmiş bir not uygulamasıdır.

## Toplanan veriler

Uygulama hiçbir kişisel veri toplamaz; geliştiriciye ait bir sunucusu, analiz ya da reklam aracı yoktur.

## Notların saklanması

Notlar kullanıcının cihazında, kullanıcının ana parolasından türetilen anahtarla şifrelenmiş olarak saklanır. Geliştirici dahil hiç kimse bu anahtar olmadan notlara erişemez.

## Google Drive

Kullanıcı senkronizasyonu açarsa uygulama, kullanıcının kendi Google Drive hesabında yalnızca bu uygulamaya ait gizli bir klasöre erişir (drive.appdata izni). Android'de otomatik yedekler de (AES-256 ile şifreli ZIP) bu klasöre kaydedilir. Bu klasöre gönderilen her şey cihazda önceden şifrelenir; Google ve geliştirici içeriği okuyamaz. Uygulama, kullanıcının Drive'daki diğer dosyalarını göremez.

Google hesabının e-posta adresi yalnızca uygulamanın içinde, hangi hesabın bağlı olduğunu göstermek için kullanılır; hiçbir yere gönderilmez.

## Yedekler

Bilgisayarda yedekler, kullanıcının seçtiği klasöre şifreli 7-Zip arşivi olarak kaydedilir. Telefonda yedekler şifreli ZIP olarak kullanıcının kendi Google Drive'ındaki uygulama klasörüne gider. Yedek parolası ana paroladan ayrıdır ve cihazda şifreli olarak saklanır.

## Parmak izi ve PIN

Parmak izi doğrulaması Android'in kendi sistemiyle cihazda yapılır; uygulama parmak izi verisine erişmez. PIN ve ilgili anahtarlar yalnızca cihazda, şifreli olarak saklanır.

## Güncelleme denetimi

Windows sürümü, yeni sürüm olup olmadığını öğrenmek için bu depodaki sürüm bilgisini GitHub üzerinden indirir. Bu sırada GitHub'ın kendi gizlilik politikası geçerlidir. Android sürümü Google Play üzerinden güncellenir.

## Verilerin silinmesi

Uygulama kaldırıldığında cihazdaki tüm veriler silinir. Google Drive'daki uygulama verilerini silmek için: Google Drive → Ayarlar → Uygulamaları yönet → Müsvedde → Seçenekler → Gizli uygulama verilerini sil.

## İletişim

Sorular için: musveddeapp@gmail.com
