# 📝 PersonelNotes

Node-RED ve MongoDB ile hazırlanmış, çok kullanıcılı bir not uygulamasının REST API'si. Android istemcisi: [PersonelNoteKotlin](https://github.com/UmutGuvenUslu/PersonelNoteKotlin).

![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?logo=nodered&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

## Özellikler

- Kayıt ve giriş; bcrypt ile parola hash'leme, JWT ile oturum
- Not, kategori ve kullanıcı işlemleri
- Yönetici olmayan kullanıcı yalnızca kendi notlarına erişir
- Mobil istemci için toplu eşitleme uçları

## API

| Uçlar | Erişim |
| :--- | :--- |
| `POST /kayitol`, `POST /login` | Herkese açık |
| `GET /panel` | Herkese açık |
| `GET /notes`, `POST /note`, `PUT /note/:id`, `DELETE /note/:id` | Giriş yapmış kullanıcı |
| `GET /notsayisi`, `POST /notes/sync` | Giriş yapmış kullanıcı |
| `GET /kategori`, `POST /kategori/sync` | Giriş yapmış kullanıcı |
| `POST /kategoriEkle`, `PUT /kategoriDuzenle/:id`, `DELETE /kategori/:id` | Yönetici |
| `GET /user`, `POST /userEkle`, `PUT /userDuzenle/:id`, `DELETE /user/:id`, `POST /user/sync` | Yönetici |

Korumalı uçlar `Authorization: Bearer <token>` başlığı ister.

## Kurulum

Node.js, [Node-RED](https://nodered.org/docs/getting-started/local) ve MongoDB (`localhost:27017`) gerekir.

1. Node-RED kullanıcı klasöründe (`~/.node-red`) gerekli paketleri kurun:

   ```bash
   cd ~/.node-red
   npm install node-red-contrib-mongodb4 bcryptjs jsonwebtoken
   ```

2. `~/.node-red/settings.js` dosyasında akışların kullandığı genel değerleri tanımlayın:

   ```js
   functionGlobalContext: {
     bcrypt: require('bcryptjs'),
     jwt: require('jsonwebtoken'),
     JWT_SECRET: process.env.JWT_SECRET
   }
   ```

3. `JWT_SECRET` ortam değişkenine uzun ve rastgele bir değer verip `node-red` komutunu çalıştırın.
4. `http://localhost:1880` adresinde menüden **Import** ile `flows.json` dosyasını içe aktarın.
5. MongoDB bağlantı düğümünü kendi bilgilerinizle düzenleyip **Deploy** düğmesine basın. Varsayılan veritabanı adı `PersonalNotes`'tur.

## Akışlar

`flows.json` içinde beş sekme bulunur: `Panel`, `NoteService`, `KategoriService`, `UserService` ve `AuthService`.
