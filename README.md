# PersonelNotes

The REST API of a multi-user notes app, built with Node-RED and MongoDB. Android client: [PersonelNoteKotlin](https://github.com/UmutGuvenUslu/PersonelNoteKotlin).

## Features

- Sign-up and sign-in, with bcrypt password hashing and JWT sessions
- Note, category and user operations
- Users without the admin role only see their own notes
- Bulk sync endpoints for the mobile client

## API

| Endpoints | Access |
| :--- | :--- |
| `POST /kayitol`, `POST /login` | Public |
| `GET /panel` | Public |
| `GET /notes`, `POST /note`, `PUT /note/:id`, `DELETE /note/:id` | Signed-in user |
| `GET /notsayisi`, `POST /notes/sync` | Signed-in user |
| `GET /kategori`, `POST /kategori/sync` | Signed-in user |
| `POST /kategoriEkle`, `PUT /kategoriDuzenle/:id`, `DELETE /kategori/:id` | Admin |
| `GET /user`, `POST /userEkle`, `PUT /userDuzenle/:id`, `DELETE /user/:id`, `POST /user/sync` | Admin |

Protected endpoints need an `Authorization: Bearer <token>` header.

## Getting started

You need Node.js, [Node-RED](https://nodered.org/docs/getting-started/local) and MongoDB (`localhost:27017`).

1. Install the required packages in the Node-RED user folder (`~/.node-red`):

   ```bash
   cd ~/.node-red
   npm install node-red-contrib-mongodb4 bcryptjs jsonwebtoken
   ```

2. Define the global values used by the flows in `~/.node-red/settings.js`:

   ```js
   functionGlobalContext: {
     bcrypt: require('bcryptjs'),
     jwt: require('jsonwebtoken'),
     JWT_SECRET: process.env.JWT_SECRET
   }
   ```

3. Set the `JWT_SECRET` environment variable to a long random value and run `node-red`.
4. Open `http://localhost:1880` and import `flows.json` with **Import** in the menu.
5. Edit the MongoDB connection node with your own details and click **Deploy**. The default database name is `PersonalNotes`.

## Flows

`flows.json` has five tabs: `Panel`, `NoteService`, `KategoriService`, `UserService` and `AuthService`.

## License

The source code is available under the [MIT License](LICENSE).
