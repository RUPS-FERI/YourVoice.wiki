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

[🔙 Nazaj na glavno stran](Home)