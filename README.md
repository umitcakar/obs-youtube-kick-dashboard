# OBS YouTube & Kick Dashboard

OBS Studio içinde **YouTube** ve **Kick** yayınlarının canlı istatistiklerini (izleyici, beğeni, görüntülenme, takipçi, yayın durumu) tek panelde gösteren ve iki platformun sohbetini tek tıkla açan, kurulum gerektirmeyen tek dosyalık bir **Custom Browser Dock**.

- Sunucu / hosting / kurulum yok — tek bir `dashboard.html` dosyası
- Ayarlar (API anahtarı dahil) sadece senin bilgisayarında, OBS dock'unun tarayıcı deposunda (localStorage) tutulur
- Sadece YouTube, sadece Kick veya ikisi birlikte kullanılabilir

## Özellikler

| YouTube | Kick |
| --- | --- |
| Anlık izleyici | Anlık izleyici |
| Beğeni sayısı | Takipçi sayısı |
| Toplam görüntülenme | Canlı / kapalı durumu |
| Yayın başlığı, bekliyor / canlı / bitti durumu | Yayın başlığı |
| Sohbeti açılır pencerede açma + dock linki | Sohbeti açılır pencerede açma + dock linki |

Ek olarak:
- Video linki yapıştırılabilir (`youtube.com/live/...`, `watch?v=...`, `youtu.be/...`) — ID otomatik ayıklanır
- **Canlıyı Bul**: Kanal ID'den o an yayındaki canlı videoyu bulur
- Ayarlanabilir yenileme aralığı, şeffaf arka plan seçeneği
- Hata mesajları (kota doldu, anahtar geçersiz, kanal bulunamadı vb.) panelde gösterilir

## Kurulum

1. Bu depoyu indir (**Code → Download ZIP**) veya sadece [`dashboard.html`](dashboard.html) dosyasını indir ve kalıcı bir klasöre koy.
2. OBS'de **Docks → Custom Browser Docks...** menüsünü aç.
3. **Dock Name**: `Yayın Paneli` (istediğin bir ad), **URL**: dosyanın yolu, örneğin:
   ```
   file:///C:/Users/KULLANICI/Documents/obs-dashboard/dashboard.html
   ```
   > Dosyayı tarayıcıya sürükleyip adres çubuğundaki yolu kopyalayabilirsin.
4. **Apply** de. Dock açılınca sağ üstteki **⚙ Ayarlar** butonundan bilgilerini gir ve **Kaydet**.

## YouTube API Anahtarı Alma

YouTube istatistikleri için ücretsiz bir YouTube Data API v3 anahtarı gerekir (Kick için gerekmez).

1. [Google Cloud Console](https://console.cloud.google.com/) → yeni bir proje oluştur.
2. **API'ler ve Hizmetler → Kitaplık** → **YouTube Data API v3** → **Etkinleştir**.
3. **API'ler ve Hizmetler → Kimlik Bilgileri → Kimlik bilgisi oluştur → API anahtarı**.
4. (Önerilir) Anahtarı **API kısıtlamaları** kısmından sadece *YouTube Data API v3* ile sınırla.
5. Anahtarı dashboard ayarlarına yapıştır.

**Kota:** Günlük ücretsiz kota 10.000 birimdir. İstatistik isteği 1 birim harcar; 15 saniyelik aralıkla 1 saatlik yayın ≈ 240 birim. **Canlıyı Bul** butonu ise her basışta 100 birim harcar.

**Kanal ID nerede?** YouTube Studio → Ayarlar → Kanal → Gelişmiş ayarlar, ya da [youtube.com/account_advanced](https://www.youtube.com/account_advanced). `UC` ile başlar.

## Sohbeti Ayrı Dock Olarak Sabitlemek

Ayarları kaydettikten sonra her sohbet kutusunun altında bir link oluşur. **Kopyala** deyip bu linki OBS → **Custom Browser Docks** içine yeni bir dock olarak eklersen sohbet OBS içinde kalıcı bir panel olur:

- YouTube: `https://www.youtube.com/live_chat?is_popout=1&v=VIDEO_ID`
- Kick: `https://kick.com/popout/KULLANICI_ADI/chat`

> YouTube sohbetinde yazı yazabilmek için dock içinde bir kez Google hesabına giriş yapman gerekebilir.

## URL Parametreleri (isteğe bağlı)

Ayar ekranı yerine dock URL'sine parametre ekleyebilirsin (API anahtarı güvenlik nedeniyle URL'den alınmaz):

| Parametre | Açıklama | Örnek |
| --- | --- | --- |
| `video` | YouTube video ID veya linki | `?video=aBcDeFgHiJk` |
| `channel` | YouTube kanal ID | `&channel=UCxxxx` |
| `kick` | Kick kullanıcı adı | `&kick=kanaladi` |
| `yt=0` | YouTube panelini gizle | `&yt=0` |
| `kickpanel=0` | Kick panelini gizle | `&kickpanel=0` |
| `transparent=1` | Şeffaf arka plan | `&transparent=1` |

Örnek: `file:///C:/obs/dashboard.html?kick=kanaladi&yt=0`

## Sık Sorulan Sorular

**Kick istatistikleri gelmiyor.**
Kick'in resmi olmayan herkese açık API'si (`kick.com/api/v2/channels/...`) kullanılır. Kick zaman zaman Cloudflare ile bu istekleri engelleyebilir; bu durumda panelde uyarı görünür. Sohbet butonu yine çalışır.

**"Kota doldu" hatası alıyorum.**
Yenileme aralığını 30–60 saniyeye çıkar. Kota her gün Pasifik saatiyle gece yarısı sıfırlanır.

**İzleyici "-" görünüyor.**
Yayın henüz başlamamış, bitmiş ya da video bir canlı yayın değil. Panelin altındaki durum mesajına bak.

**Ayarlarım güvende mi?**
Ayarlar yalnızca OBS'in yerleşik tarayıcısının yerel deposunda tutulur; dosyanın içine yazılmaz ve hiçbir yere gönderilmez (YouTube API isteği dışında). Dosyayı başkasıyla paylaşsan bile bilgilerin gitmez. Silmek için **Ayarlar → Ayarları Sıfırla**.

---

## English (short)

A single-file OBS **Custom Browser Dock** that shows live YouTube (viewers, likes, views) and Kick (viewers, followers, live status) stats and opens both chats. No server or install needed.

1. Download `dashboard.html`.
2. OBS → **Docks → Custom Browser Docks** → URL: `file:///path/to/dashboard.html`.
3. Click **⚙ Ayarlar** (Settings), enter your YouTube Data API v3 key + live video ID/link and/or your Kick username, then **Kaydet** (Save).

Settings are stored only in the dock's localStorage. Kick stats use Kick's unofficial public API and may be blocked by Cloudflare at times.

## Lisans

[MIT](LICENSE)
