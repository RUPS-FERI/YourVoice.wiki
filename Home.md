**YourVoice - Projektna dokumentacija**

![Infrastrukturni program CORE@UM – FERI – Laboratorij za elektro-optične in  senzorske sisteme](https://icm.si/wp-content/uploads/2019/11/logo-um-feri-ang.png)

**Razvoj in upravljanje programskih sistemov**

**Avtorji:** Andraž Oset, Žak Ternik, Siniša Vučetić

Vsebina

[1. Opis projekta](#1-opis-projekta)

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

[3. Čelni del](#3-čelni-del)

[3.1. Tehnične Zahteve](#31-tehnične-zahteve)

[3.2. Struktura Datotek](#32-struktura-datotek)

[3.2.1. App.tsx](#321-apptsx)

[3.2.2. Routes (routes.tsx)](#322-routes-routestsx)

[3.2.3. UserContext (userContext.ts)](#323-usercontext-usercontextts)

[3.3. Glavne Komponente](#33-glavne-komponente)

[3.3.1. Home.tsx](#331-hometsx)

[3.3.2. Posts.tsx](#332-poststsx)

[3.3.3. PostDetail.tsx](#333-postdetailtsx)

[3.3.4. AddPostModal.tsx](#334-addpostmodaltsx)

[3.3.5. Register.tsx in Login.tsx](#335-registertsx-in-logintsx)

[3.3.6. Profile.tsx](#336-profiletsx)

[3.3.7. Header.tsx](#337-headertsx)

[3.3.8. Footer.tsx](#338-footertsx)

[3.4. Ostalo](#34-ostalo)

[3.4.1. ProtectedRoute.tsx](#341-protectedroutetsx)

[3.4.2. Upravljanje Uporabniškega Stanja (UserContext.ts)](#342-upravljanje-uporabniškega-stanja-usercontexttes)

[3.5. Uporabniška Izkušnja in varnost](#35-uporabniška-izkušnja-in-varnost)

## 1. Opis projekta

YourVoice je interaktivni forum, zasnovan za izmenjavo informacij in povezovanje uporabnikov. Aplikacija omogoča prijavljenim uporabnikom, da objavljajo svoje vsebine, komentirajo, ocenjujejo objave drugih ter urejajo svoj profil. Prijavljeni uporabniki lahko tudi aktivno sodelujejo pri predlogih in ocenjevanju izboljšav spletnega foruma. Neprijavljeni uporabniki lahko brskajo po objavah, vendar brez možnosti interakcije. Napredne funkcionalnosti vključujejo filtriranje in sortiranje objav, napredno iskanje ter ostale možnosti. Aplikacija vključuje tudi posebne funkcionalnosti ter pravice za moderatorje in administratorje. Za razvoj je uporabljen MERN sklad.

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

## 3. Čelni del

Čelni del spletne aplikacije YourVoice je implementiran z uporabo knjižnice **React** in predstavlja spletno platformo za interaktivni forum, kjer uporabniki ustvarjajo in komentirajo objave ter po potrebi upravljajo svoj profil. Aplikacija uporablja knjižnico **Chakra UI** za izgled strani, **Context API** za upravljanje stanja prijave, ter **react-router-dom** za usmerjanje in zaščito poti. Čelni del aplikacije vsebuje komponente za prikaz objav, podroben prikaz posamezne objave, urejanje objav, dodajanje komentarjev in upravljanje uporabniškega profila.  

### 3.1. Tehnične Zahteve

- **Razvojna knjižnica**: React
- **Upravljanje stanja**: Context API
- **Vizualna knjižnica**: Chakra UI
- **Usmerjanje**: react-router-dom
- **Knjižnice in orodja**:
  - react-router-dom za usmerjanje in zaščitene poti
  - Chakra UI za oblikovanje komponent
  - FontAwesome za ikone
  - TypeScript za tipizacijo komponent in podatkov

### 3.2. Struktura Datotek

#### 3.2.1. App.tsx

- **Opis:** Glavna komponenta, ki upravlja usmerjanje in inicializacijo.
- **Funkcionalnosti:**
  - **Usmerjanje:** Konfiguracija javnih in zaščitenih poti, ki so dostopne le prijavljenim uporabnikom.
  - **Globalna prijava uporabnika:** Z UserContext je omogočen dostop do podatkov o prijavi vsem komponentam aplikacije.
- **Povezane komponente:**
  - **Header in Footer:** Prikazani na vsaki strani aplikacije.
  - **Home:** Začetna stran.
  - **Posts in PostDetail:** Prikaz objav in podrobnosti posamezne objave.
  - **ProtectedRoute:** Komponenta za zaščito poti, dostopnih le prijavljenim uporabnikom.

#### 3.2.2. Routes (routes.tsx)

- **Opis:** Konfiguracija poti (strani) aplikacije, ki razdeli poti na javne (publicRoutes) in zaščitene (protectedRoutes).
- **Poti:**
  - **publicRoutes:** vključujejo poti (strani) "Domov", "Prijava", "Registracija" in "Objave".
  - **protectedRoutes:** vključujejo poti (strani) "Profil" in "Odjava", ki so vidne samo prijavljenim uporabnikom.

#### 3.2.3. UserContext (userContext.ts)

- **Opis:** Kontekst za globalno upravljanje podatkov prijavljenega uporabnika.
- **Funkcionalnosti:**
  - Hranjenje podatkov o uporabniku (user) in funkcija za posodabljanje (setUserContext), ki omogoča nastavitev ali odstranitev prijave.
  - Omogoča centralizirano prijavno stanje aplikacije.

### 3.3. Glavne Komponente

#### 3.3.1. Home.tsx

- **Opis**: Začetna stran aplikacije, kjer so opisane osnovne informacije o spletni aplikaciji.
- **Dostop**: Javno dostopna.
- **Funkcionalnosti**:
  - Prikazuje uvodni opis aplikacije, njene funkcionalnosti in gumb za preusmeritev na stran **Objave**.
- **Uporabljene knjižnice**: Chakra UI za oblikovanje strani, Font Awesome za ikone.

#### 3.3.2. Posts.tsx

- **Opis**: Stran za prikaz seznama objav.
- **Dostop**: Javno dostopna.
- **Funkcionalnosti**:
  - Prikazuje seznam vseh objav z možnostjo prikaza podrobnosti za vsako objavo.
  - Prijavljeni uporabniki lahko dodajajo nove objave, urejajo in brišejo svoje objave.
  - Modalno okno za dodajanje ali urejanje objave (**AddPostModal**).
- **Uporabljene knjižnice**: Chakra UI, useDisclosure za modalno okno, UserContext za preverjanje prijavnega stanja.

#### 3.3.3. PostDetail.tsx

- **Opis**: Prikaz podrobnosti posamezne objave, vključno s komentarji.
- **Dostop**: Javno dostopna.
- **Funkcionalnosti**:
  - Prikazuje naslov, vsebino, kategorijo, avtorja in komentarje objave.
  - Uporabniki lahko dodajo komentar (prijava je obvezna) ali izbrišejo svoje komentarje.
  - Modalno okno za dodajanje komentarjev.
- **Uporabljene knjižnice**: Chakra UI za oblikovanje in modalna okna, useParams in useNavigate za pridobivanje parametrov URL in navigacijo.

#### 3.3.4. AddPostModal.tsx

- **Opis**: Modalno okno za dodajanje ali urejanje objave.
- **Dostop**: Samo prijavljeni uporabniki.
- **Funkcionalnosti**:
  - Če uporabnik ureja svojo objavo, se mu vnosna polja napolnijo z trenutno obstoječimi podatki o objavi.
  - Pošlje POST ali PUT zahtevek na strežnik za ustvarjanje ali posodobitev objave.
- **Uporabljene knjižnice**: Chakra UI za modalno okno, useRef za začetno fokusiranje na polju z naslovom.

#### 3.3.5. Register.tsx in Login.tsx

- **Opis**: Strani za prijavo in registracijo uporabnikov.
- **Dostop**: Javno dostopni.
- **Funkcionalnosti**:
  - Uporabniki vnesejo svoje podatke (uporabniško ime, geslo, e-poštni naslov za registracijo) ter oddajo zahtevek na strežnik.
  - Prikaz sporočil o uspehu ali napaki z uporabo useToast.
- **Uporabljene knjižnice**: Chakra UI, UserContext za nastavitev stanja ob uspešni prijavi ali registraciji.

#### 3.3.6. Profile.tsx

- **Opis**: Stran za ogled profilnih podatkov uporabnika.
- **Dostop**: Samo prijavljeni uporabniki
- **Funkcionalnosti**:
  - Prikazuje podatke o uporabniku (uporabniško ime, e-poštni naslov, datum registracije).
  - Če uporabnik ni prijavljen, je preusmerjen na stran za prijavo.
- **Uporabljene knjižnice**: Chakra UI za oblikovanje, UserContext za dostop do podatkov uporabnika.

#### 3.3.7. Header.tsx

- **Opis**: Glava aplikacije, kjer se prikazuje navigacijski meni.
- **Funkcionalnosti**:
  - Prikazuje poti glede na prijavno stanje uporabnika: zaščitene poti za prijavljene uporabnike in javne poti za obiskovalce.
- **Uporabljene knjižnice**: react-router-dom za navigacijo, UserContext za preverjanje stanja prijave.

#### 3.3.8. Footer.tsx

- **Opis**: Spletno dno aplikacije.
- **Funkcionalnosti**:
  - Prikazuje informacije o aplikaciji in članih ekipe ter povezave do družbenih omrežij.
- **Uporabljene knjižnice**: Ikone za socialna omrežja z uporabo SVG ikon.

### 3.4. Ostalo

#### 3.4.1. ProtectedRoute.tsx

- **Opis**: Komponenta za zaščito poti, dostopnih le prijavljenim uporabnikom.
- **Funkcionalnosti**:
  - Če je uporabnik prijavljen (user je nastavljen), prikaže ustrezno komponento.
  - Če uporabnik ni prijavljen, ga preusmeri na stran za prijavo.

#### 3.4.2. Upravljanje Uporabniškega Stanja (UserContext.ts)

- **Opis**: UserContext zagotavlja globalno shranjevanje podatkov o prijavi in omogoča uporabo teh podatkov v celotni aplikaciji.
- **Funkcionalnosti**:
  - UserContext hrani stanje uporabnika (user) in funkcijo setUserContext za posodabljanje stanja prijave.
  - Uporablja se v vseh zaščitenih komponentah in pri določanju vidnosti poti v aplikaciji.

### 3.5. Uporabniška Izkušnja in varnost

- **Zaščitene poti**:

ProtectedRoute komponenta zagotavlja, da je dostop do zaščitenih poti (strani) omogočen le prijavljenim uporabnikom.

- **Prijaznost uporabniškega vmesnika**:
  - Chakra UI za lepo in enostavno oblikovanje.
  - Modalna okna za dodajanje ali urejanje vsebin, kot so objave in komentarji, kar zagotavlja uporabniku nemoteno uporabniško izkušnjo, brez potrebe po osveževanju strani.
- **Upravljanje napak**:

Komponente, kot je na primer **PostDetail**, vsebujejo ustrezno ravnanje z napakami pri pridobivanju, dodajanju in brisanju komentarjev. Ob pojavi napake se uporabniku prikaže sporočilo, kar izboljša preglednost in zagotavlja boljšo uporabniško izkušnjo.