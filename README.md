# 777 discord-bot

# 🎰 777 Bot — Kurulum Kılavuzu

## Ne yapar?

Her sunucuya eklenebilen, kanal ve ses odası navigasyon botu. Slash komutlarla çalışır, autocomplete destekler.

## Komutlar

| Komut | Açıklama |
|---|---|
| `/goto` | Kanal adı yazarak autocomplete ile seç ve git |
| `/goto [kanal]` | Doğrudan kanal adı veya ID yaz |
| `/kanallar` | Tüm kanalları kategori bazlı listele |
| `/sesodalar` | Aktif ses odalarını ve içindeki üyeleri göster |
| `/777` | Bot hakkında bilgi |

---

## Kurulum

### 1. Discord Developer Portal

1. https://discord.com/developers/applications adresine git
2. "New Application" → isim: **777**
3. Sol menüden **Bot** → "Add Bot"
4. Token'i kopyala (bir kez gösterilir, sakla!)
5. **Privileged Gateway Intents** bölümünde şunları aç:
   - ✅ Server Members Intent
   - ✅ Message Content Intent

### 2. Botu Sunucuna Ekle

Sol menüden **OAuth2 → URL Generator**:

**Scopes:** `bot` + `applications.commands`

**Bot Permissions:**
- View Channels
- Send Messages
- Embed Links
- Read Message History
- Connect (ses odaları için)

Oluşan URL'yi tarayıcıda aç ve sunucunu seç.

### 3. Projeyi Çalıştır

```bash
# Bağımlılıkları yükle
npm install

# .env.example → .env
cp .env.example .env
# .env dosyasını aç ve TOKEN + CLIENT_ID'yi gir

# Çalıştır
npm start
```

### 4. dotenv kullanmak istersen

```bash
npm install dotenv
```

`index.js`'in en üstüne ekle:
```js
require('dotenv').config();
```

---

## Özellikler



