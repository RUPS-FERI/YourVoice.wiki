[2. Zaledni del](#2-zaledni-del)

[2.1. User API](#21-user-api)

[2.1.1. Pregled](#211-pregled)

[2.1.2. Namestitev in konfiguracija](#212-namestitev-in-konfiguracija)

[2.1.3. Uporabi API-ja](#213-uporabi-api-ja)

[2.1.3.1. Pridobitev seznama uporabnikov](#2131-pridobitev-seznama-uporabnikov)

[2.1.3.2. Pridobitev enega uporabnika](#2132-pridobitev-enega-uporabnika)

[2.1.3.3. Registracija uporabnika](#2133-registracija-uporabnika)

[2.1.3.4. Prijava uporabnika](#2134-prijava-uporabnika)

[2.1.3.5. Posodobitev uporabnikovih podatkov](#2135-posodobitev-uporabnikovih-podatkov)

[2.1.3.6. Brisanje uporabnika](#2136-brisanje-uporabnika)

[2.2. Post API](#22-post-api)

[2.2.1. Upravljanje objav](#221-upravljanje-objav)

[2.2.1.1. Pridobitev seznama objav](#2211-pridobitev-seznama-objav)

[2.2.1.2. Pridobitev posamezne objave](#2212-pridobitev-posamezne-objave)

[2.2.1.3. Kreiranje objave](#2213-kreiranje-objave)

[2.2.1.4. Posodabljanje objave](#2214-posodabljanje-objave)

[2.2.1.5. Brisanje objave](#2215-brisanje-objave)

[2.2.2. Upravljanje komentarjev](#222-upravljanje-komentarjev)

[2.2.2.1. Dodaj komentar k objavi](#2221-dodaj-komentar-k-objavi)

[2.2.2.2. Brisanje komentarja iz objave](#2222-brisanje-komentarja-iz-objave)

## 2. Zaledni del

API privzeto deluje na **vratih 3000**, vendar se lahko v nastavitvah po potrebi poljubno konfigurira.

Uporabljene knjižnice:

- express: za upravljanje strežnika in definiranje poti
- mongoose: za komunikacijo z MongoDB
- bcrypt: za hashiranje gesel
- express-session: za upravljanje sej uporabnikov

### 2.1. User API

#### 2.1.1. Pregled

User API omogoča upravljanje uporabnikov v aplikaciji. API vključuje funkcionalnosti za registracijo, prijavo, ogled profila, posodabljanje uporabniških podatkov ter brisanje uporabnikov. Vključuje tudi zaščito z uporabo hashiranja gesel in preverjanje moči gesel.

#### 2.1.2. Namestitev in konfiguracija

1. Kloniramo projekt iz git-a:

<https://github.com/zakternik/YourVoice.git>

cd YourVoice

npm install

1. Nastavitev podatkovne baze: V datoteki dbdata.js zagotovite pravilne podatke za povezavo z MongoDB.
2. Zagon strežnika:

npm start

#### 2.1.3. Uporabi API-ja

#### 2.1.3.1. Pridobitev seznama uporabnikov

**Pot: GET /user**

Pridobi seznam vseh uporabnikov, pri čemer so gesla izključena iz pridobljenih atributov.

**Primer odziva:**

\[

{

"\_id": "userId",

"username": "user123",

"email": "<user@example.com>",

"role": "user",

"bio": "",

"avatar": "",

"isBanned": false,

"createdAt": "2024-01-01T12:00:00Z"

}

\]

#### 2.1.3.2. Pridobitev enega uporabnika

**Pot: GET /user/:id**

Pridobi podatke o enem uporabniku po ID-ju.

**Primer odziva ob uspehu:**

{

"\_id": "userId",

"username": "user123",

"email": "<user@example.com>",

"role": "user",

"bio": "",

"avatar": "",

"isBanned": false,

"createdAt": "2024-01-01T12:00:00Z"

}

**Primer odziva pri napaki:**

{

"message": "No such User"

}

#### 2.1.3.3. Registracija uporabnika

**Pot: POST /user**

Ustvari novega uporabnika z vnesenimi parametri.

**Parametri:**

- **username (obvezno, unique):** uporabniško ime
- **email (obvezno, unique):** veljaven email naslov
- **password (obvezno):** mora biti dolgo vsaj 8 znakov, z vsaj eno veliko črko in eno številko

**Primer odziva ob uspehu:**

{

"\_id": "userId",

"username": "user123",

"email": "<user@example.com>",

"role": "user"

}

**Primer odziva ob napaki:**

{

"message": "Username already taken. Please choose another.",

"error": {

"code": 11000,

"keyPattern": {

"username": 1

}

}

}

#### 2.1.3.4. Prijava uporabnika

**Pot: POST /user/login**

Preveri uporabniške podatke in ustvari sejo, če so pravilni.

**Parametri:**

- **username (obvezno):**
- **password (obvezno):**

**Primer odziva ob uspehu:**

{

"\_id": "userId",

"username": "user123",

"email": "<user@example.com>",

"role": "user"

}

#### 2.1.3.5. Posodobitev uporabnikovih podatkov

**Pot: PUT /user/:id**

Posodobi podatke o uporabniku, vključno z geslom, biografijo in avatarjem.

**Parametri:**

- **password (opcijsko):** novo geslo (mora biti validirano)
- **bio (opcijsko):** opis uporabnika
- **avatar (opcijsko):** URL slike za avatar

**Primer odziva ob uspehu:**

{

"message": "User updated successfully"

}

**Primer odziva ob napaki:**

{

"message": "Geslo mora biti dolgo vsaj 8 znakov in vsebovati vsaj eno veliko črko in eno številko."

}

#### 2.1.3.6. Brisanje uporabnika

**Pot: DELETE /user/:id**

Izbriše uporabnika iz podatkovne baze.

**Parametri:**

- **id (obvezno):** ID uporabnika

**Primer odziva ob uspehu:**

**// Ni vsebine, HTTP status koda: 204 No Content**

**Primer odziva ob napaki:**

{

"message": "No such User"

}

### 2.2. Post API

API omogoča upravljanje objav in komentarjev v vaši aplikaciji, z vključitvijo osnovnih operacij (ustvarjanje, posodabljanje, brisanje) za objave in komentarje.

#### 2.2.1. Upravljanje objav

#### 2.2.1.1. Pridobitev seznama objav

**Pot: GET /post**

Pridobi seznam vseh objav.

**Primer odziva:**

\[

{

"\_id": "postId",

"upvotes": 0,

"downvotes": 0,

"title": "Primer objave",

"content": "Vsebina objave",

"category": "Kategorija objave",

"comments":\[\],

"userId": "userId",

" updatedAt": "2024-01-01T12:00:00Z"

"createdAt": "2024-01-01T12:00:00Z"

}

\]

#### 2.2.1.2. Pridobitev posamezne objave

**Pot: GET /post/:id**

Pridobi podrobnosti določene objave na podlagi njenega ID-ja, vključno s pripadajočimi komentarji.

**Primer odziva:**

\[

{

"\_id": "postId",

"upvotes": 0,

"downvotes": 0,

"title": "Primer objave",

"content": "Vsebina objave",

"category": "Kategorija objave",

"comments":\[\],

"userId": "userId",

" updatedAt": "2024-01-01T12:00:00Z"

"createdAt": "2024-01-01T12:00:00Z"

}

\]

**Primer odziva pri napaki:**

{

"message": "No such Post"

}

#### 2.2.1.3. Kreiranje objave

**Pot: POST /post**

Ustvari novo objavo s polji: naslov (title), vsebina (content), kategorija (category) in uporabnikov ID (userId).

**Primer odziva:**

\[

{

"title": "Primer objave",

"content": "Vsebina objave",

"category": "Kategorija objave",

"userId": "userId",

}

\]

**Primer odziva pri napaki:**

{

"message": "Error when creating Post."

}

#### 2.2.1.4. Posodabljanje objave

**Pot: PUT /post/:id**

Posodobi objavo s polji: naslov (title), vsebina (content), kategorija (category) in uporabnikov ID (userId).

**Primer odziva:**

\[

{

"title": "Primer objave",

"content": "Vsebina objave",

"category": "Kategorija objave",

"userId": "userId",

}

\]

**Primer odziva pri napaki:**

{

"message": "Error when updating Post."

}

#### 2.2.1.5. Brisanje objave

**Pot: DELETE /post/:id**

Izbriše določeno objavo na podlagi njenega ID-ja.

**Uspešen odziv:** Brez vsebine, HTTP statusna koda 204.

**Primer odziva pri napaki:**

{

"message": "Error when deleting Post."

}

#### 2.2.2. Upravljanje komentarjev

#### 2.2.2.1. Dodaj komentar k objavi

**Pot: POST /post/:id/coment**

Doda nov komentar k določeni objavi na podlagi njenega ID-ja. Obvezni polji sta userId in vsebina (content).

**Primer odziva:**

\[

{

"\_id": "postId",

"upvotes": 0,

"downvotes": 0,

"title": "Primer objave",

"content": "Vsebina objave",

"category": "Kategorija objave",

"comments": \[

{

"\_id": "commentId",

"content": "Primer komentarja",

"userId": "userId",

}

\],

"userId": "userId",

" updatedAt": "2024-01-01T12:00:00Z"

"createdAt": "2024-01-01T12:00:00Z"

}

\]

#### 2.2.2.2. Brisanje komentarja iz objave

**Pot: DELETE /post/:id/coment/:comentId**

Opis: Odstrani določen komentar iz objave na podlagi ID-ja komentarja.

**Uspešen odziv:** Brez vsebine, HTTP statusna koda 204. Odziv ob napaki:

**Primer odziva pri napaki:**

{

"message": "No such comment."

}

[🔙 Nazaj na glavno stran](Home)