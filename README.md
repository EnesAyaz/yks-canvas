# Lean Canvas sayfası

Ekibin linkle açıp ortak şifreyle düzenlediği kanvas. Hesap açmak gerekmez.
Sayfa GitHub Pages'te durur. İçerik, yorumlar ve sürümler Supabase'deki tabloda durur, bu depoda değil.

## Kurulum

### 1. Supabase
1. supabase.com'da ücretsiz bir proje aç.
2. **SQL Editor**'a `kurulum.sql` dosyasının tamamını yapıştırıp çalıştır. Bu dosyayı bu depoya koyma: depo herkese açık, dosyada kanvasın içeriği var.
3. **Authentication > Users** bölümünde yeni bir kullanıcı oluştur:
   - E-posta: `ekip@yks-canvas.local` (gerçek bir posta kutusu değil, aynen yaz)
   - Şifre: ekibin ortak şifresi. Uzun bir şey seç, örneğin dört rastgele kelime.
   - Kullanıcıyı onaylanmış olarak oluştur (**Auto Confirm**).
4. **Authentication** ayarlarında **Allow new users to sign up** seçeneğini kapat.
5. **Connect** penceresinden proje adresini (URL) ve **publishable** anahtarı al, `config.js` içine yaz. **secret** anahtarı hiçbir dosyaya yazma.

### 2. GitHub
1. Herkese açık (public) bir depo aç. Ücretsiz hesapta Pages yalnız herkese açık depolarda çalışıyor.
2. `index.html`, `config.js`, `supabase.js` ve `README.md` dosyalarını deponun en üst klasörüne yükle.
3. **Settings > Pages > Build and deployment** altında **Deploy from a branch**, sonra `main` ve `/ (root)` seçip kaydet.
4. Yayınlanması 10 dakikayı bulabilir. Çıkan linki ve şifreyi ekibe gönder, şifreyi ayrı bir mesajla.

## Kullanım
- **Enter** yeni madde, **Tab** alt madde, **Shift+Tab** bir düzey geri, **Alt+↑ / Alt+↓** sıra değiştirir. Telefonda aynı işler maddeye dokununca çıkan düğmelerde.
- Birkaç satırı birden yapıştırırsan her satır ayrı madde olur.
- **Sürümler**: şimdiki hali adıyla kaydet, farkları gör, eski sürüme dön. Her günün ilk düzenlemesinden önceki hal kendiliğinden saklanır.
- **Değişiklikler**: kim, neyi, ne zaman değiştirdi (son 300 kayıt).

## Bilinmesi gerekenler
- Şifre herkes için aynı. Adı kişi kendisi yazar, doğrulanmaz.
- Biri ekipten ayrılırsa Supabase'de bu kullanıcının şifresini değiştir ve açık oturumlarını kapat.
- Ücretsiz Supabase projesi yaklaşık bir hafta az kullanılırsa duraklatılır. Önce e-posta gelir, veriler silinmez; panelden **Resume project** ile bir yıl içinde yeniden açılır.

`supabase.js`: @supabase/supabase-js 2.119.2, MIT lisansı.
