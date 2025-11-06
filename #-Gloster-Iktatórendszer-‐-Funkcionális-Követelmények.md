# Gloster Iktatórendszer - Funkcionális Követelmények

## 1. RENDSZER ÁTTEKINTÉS

### 1.1 Cél
Webes iktatórendszer papír és digitális dokumentumok (TIG, Szerződés, Számla, Egyéb) kezelésére, központi tárolására és jóváhagyási folyamatának kezelésére.

### 1.2 Technikai Követelmények
- Webes alkalmazás, böngészőben futó
- Multi-tenant architektúra (több cég támogatása)
- Jogosultság-alapú hozzáférés
- PDF dokumentumok kezelése
- Integráció: NAV (Dataxo), Business Central, SharePoint

---

## 2. ADMINISZTRÁCIÓS FUNKCIÓK

### FR-ADMIN-001: Felhasználó Kezelés
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Felhasználók teljes életciklus kezelése

**Funkcionális követelmények:**
- Új felhasználó létrehozása (név, email, jelszó, stb.)
- Felhasználó adatok módosítása
- Felhasználó inaktiválása (NEM törlés!)
- Inaktív felhasználók nem jelentkezhetnek be
- Inaktív felhasználók neve megjelenik historikus adatokban
- Felhasználó hozzárendelése felhasználói csoportokhoz
- Felhasználó hozzárendelése cégekhez (több cég is lehetséges)

**Technikai részletek:**
- Soft delete implementáció (is_active flag)
- Many-to-many kapcsolat: User ↔ UserGroup
- Many-to-many kapcsolat: User ↔ Company

---

### FR-ADMIN-002: Felhasználói Csoportok Kezelése
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Felhasználói csoportok és jogosultságaik kezelése

**Funkcionális követelmények:**
- Csoport létrehozása (név, leírás)
- Csoport módosítása
- Csoport törlése
- Jogosultságok hozzárendelése csoporthoz
- Felhasználók hozzárendelése csoporthoz
- Csoport törlése esetén: felhasználók automatikus eltávolítása, jogosultságok megszűnése

**Technikai részletek:**
- Many-to-many: UserGroup ↔ Permission
- Many-to-many: UserGroup ↔ User
- Cascade logika csoport törlésnél

---

### FR-ADMIN-003: Jogosultságok Kezelése
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Funkció-szintű jogosultságok definiálása és hozzárendelése

**Funkcionális követelmények:**
- Jogosultság típusok előre definiáltak (lásd melléklet)
- Jogosultságok csoportokhoz rendelése
- Jogosultságok eltávolítása csoportoktól
- **URL-szintű védelem:** jogosultság nélkül URL-en keresztül sem érhető el funkció

**Jogosultság kategóriák:**
- Iktatás indítása
- Dokumentum kezelés státuszonként
- Delegálás
- Keresés, export
- Admin funkciók

---

### FR-ADMIN-004: Cégek Kezelése
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Multi-tenant rendszer cégadatok kezelése

**Funkcionális követelmények:**
- Cég létrehozása (név, adószám, székhely, BC kapcsolat adatok, stb.)
- Cég módosítása
- Cég inaktiválása
- Cég törlése: **CSAK superadmin!**
  - Törlés hatása: összes dokumentum és fájl törlése
  - User-Company kapcsolatok megszűnése
- Business Central kapcsolat adatok tárolása cégenként

**Technikai részletek:**
- Soft delete (is_active)
- Hard delete csak superadmin jogkörrel
- BC connection string / API kulcs tárolása titkosítva

---

### FR-ADMIN-005: Szállítók Kezelése
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Külső partnerek (szállítók) adatbázisának kezelése

**Funkcionális követelmények:**
- Szállító létrehozása (név, adószám, cím, bankszámlaszám, kapcsolattartó, stb.)
- Szállító módosítása
- Szállító inaktiválása
- Inaktív szállítók nem választhatók új dokumentumoknál
- Inaktív szállítók meglévő dokumentumokon megjelennek
- **Jogosultság:** Admin ÉS iktatók is kezelhetik

**Technikai részletek:**
- Soft delete
- Céghez kötött szállítók (vagy globális?)

---

### FR-ADMIN-006: Workflow Konfiguráció
**Prioritás:** Kritikus  
**Érintett:** Backend (komplex logika) + Frontend

**Leírás:** Jóváhagyási folyamatok definiálása dokumentumtípusonként és cégenként

**Funkcionális követelmények:**
- Workflow létrehozása céghez + dokumentumtípushoz
- Lépések (státuszok) definiálása sorrendben
- Feltételek megadása lépésekhez:
  - Felhasználói csoport
  - Értékhatár (pl. 500.000 Ft felett emelt szintű jóváhagyás)
  - Egyéb szabályok
- Workflow módosítása
- Workflow törlése
- Elágazások támogatása (pl. összeghatár alapján)

**Példa workflow:**
```
Vázlat → Jóváhagyásra vár → (ha >500k) Emelt szintű jóváhagyás → Könyvelőnél → Kész
          ↓ (ha <500k)
          Könyvelőnél → Kész
```

**Technikai részletek:**
- Workflow engine implementálása
- JSON vagy külön táblák a workflow definícióhoz
- State machine pattern

---

### FR-ADMIN-007: Dokumentumtípusok Kezelése
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Dokumentumtípusok és mezőik konfigurálása

**Funkcionális követelmények:**
- Dokumentumtípus létrehozása (Számla, TIG, Szerződés, Egyéb)
- Mezők definiálása típusonként:
  - Mező név
  - Mező típus (szöveg, szám, dátum, lista, stb.)
  - Kötelező / opcionális
  - Validációs szabályok
- Típus módosítása
- Típus törlése (meglévő dokumentumok megmaradnak)

**Előre definiált típusok és mezőik:**
- **Számla:** Számlaszám, Kiállítás dátuma, Teljesítés dátuma, Fizetési határidő, Bruttó összeg, Deviza, Kategória, GPT, Üzletág, Projekt, Dolgozó
- **TIG:** Projekt, Dolgozó, Teljesítés dátuma
- **Szerződés:** Szerződés száma, Érvényesség kezdete, Érvényesség vége, Érték
- **Egyéb:** Leírás, Dátum

---

## 3. INTEGRÁCIÓ FUNKCIÓK

### FR-INT-001: NAV/Dataxo Integráció
**Prioritás:** Kritikus  
**Érintett:** Backend (komplex)

**Leírás:** Számla adatok automatikus lekérése NAV-tól Dataxo közvetítésen keresztül

**Funkcionális követelmények:**
- PDF számla feltöltése Dataxo-nak
- Polling mechanizmus: eredmény lekérdezése időközönként
- Visszakapott adatok parse-olása
- Adatok mentése számla mezőkbe
- Hibakezelés: sikertelen matching esetén kézi kitöltés
- **Manuális újra-lekérdezés** lehetősége a felületen

**API flow:**
1. POST /dataxo/upload → fájl küldése
2. GET /dataxo/status/{id} → polling (pár perc - napok)
3. GET /dataxo/result/{id} → adatok visszakapása
4. Parse és mentés

**Technikai részletek:**
- Aszinkron feldolgozás (queue/job)
- Webhook vagy polling
- Retry logika
- Timeout kezelés

---

### FR-INT-002: Business Central Integráció - Lekérdezés
**Prioritás:** Kritikus  
**Érintett:** Backend

**Leírás:** Törzsadatok lekérdezése BC-ből számlák és dokumentumok kitöltéséhez

**Funkcionális követelmények:**
- **Számla típus esetén** lekérdezni:
  - Kategória (költséghelyek)
  - GPT
  - Üzletág
  - Projekt dimenzió
  - Dolgozó
- **Egyéb dokumentumok** esetén:
  - Projekt
  - Dolgozó
- Lekérdezés cégenként (BC kapcsolat adatok alapján)
- Cache-elés teljesítmény optimalizáláshoz

**Technikai részletek:**
- BC OData API vagy egyedi endpoint
- Cégspecifikus BC connection string/auth
- Redis/memcached cache 1-24 óra TTL

---

### FR-INT-003: Business Central Integráció - Feltöltés
**Prioritás:** Kritikus  
**Érintett:** Backend

**Leírás:** Jóváhagyott számlák feltöltése BC-be könyveléshez

**Funkcionális követelmények:**
- Számla adatok POST BC-be workflow végeztével
- Státusz frissítés BC válasz alapján
- Hibakezelés: sikertelen feltöltés esetén újrapróbálkozás
- BC-ben tárolt számla ID visszamentése
- **PDF csatolása BC-be** (ha támogatott)

**API flow:**
1. Workflow utolsó lépés → BC feltöltés trigger
2. POST /bc/invoices → adatok küldése
3. BC válasz → sikeres/sikertelen
4. Státusz frissítés

---

### FR-INT-004: SharePoint Integráció
**Prioritás:** Kritikus  
**Érintett:** Backend

**Leírás:** PDF dokumentumok tárolása SharePoint-on meghatározott struktúrában

**Funkcionális követelmények:**
- Fájl feltöltés SharePoint-ra:
  - Struktúra: `/{Cég}/{Szállító}/{GeneráltFájlnév}.pdf`
  - Generált fájlnév minta: `{Szállító}_{Számlaszám}_{Dátum}.pdf`
- Fájl letöltés SharePoint-ról
- Fájl átnevezés (iktatószám + adatok kitöltése után)
- **Csak Iktatórendszernek van közvetlen hozzáférése**
- Jogosultság ellenőrzés letöltésnél

**Technikai részletek:**
- SharePoint REST API vagy Microsoft Graph API
- Service account authentication
- Fájlnév normalizálás (spec. karakterek eltávolítása)

---

## 4. DOKUMENTUM IKTATÁS FUNKCIÓK

### FR-DOC-001: Dokumentum Típus Választás
**Prioritás:** Kritikus  
**Érintett:** Frontend + Backend

**Leírás:** Feltöltéskor dokumentumtípus kiválasztása

**Funkcionális követelmények:**
- Legördülő lista: Számla, TIG, Szerződés, Egyéb
- Típus alapján megfelelő mezők betöltése
- Típus alapján workflow aktiválása

---

### FR-DOC-002: Manuális Dokumentum Feltöltés
**Prioritás:** Kritikus  
**Érintett:** Frontend + Backend

**Leírás:** Felhasználó PDF-et tölt fel manuálisan a webes felületen

**Funkcionális követelmények:**
- Cég kiválasztása (ha több céghez van hozzáférés)
- Dokumentumtípus kiválasztása
- **Több fájl kiválasztása egyszerre** (ugyanaz a típus)
- Drag & drop támogatás
- Fájl validáció:
  - Csak PDF formátum
  - Max. fájlméret: 50 MB / fájl
- Feltöltés után:
  - **Azonnali iktatószám generálás**
  - Státusz: "Vázlat"
  - Fájl átmeneti egyedi néven tárolva

**UI/UX:**
-Progress bar feltöltésnél
- Előnézet feltöltött fájlokról
- Hibakezelés megjelenítése

---

### FR-DOC-003: Email Dokumentum Feltöltés (Számla Only)
**Prioritás:** Közepes  
**Érintett:** Backend (külön service)

**Leírás:** Számlák automatikus beolvasása dedikált email címről

**Funkcionális követelmények:**
- **CSAK Számla típus** támogatott
- Külön email cím cégenként
- Email szolgáltatás figyeli a postafiókot
- Csatolmányok kiolvasása:
  - Csak PDF fájlok
  - Email törzse ignorálva
- Automatikus iktatás:
  - Cég azonosítása email cím alapján
  - Dokumentumtípus: Számla
  - Státusz: Vázlat
  - Iktatószám generálás
- **Feldolgozás után email archiválás/törlés**

**Technikai részletek:**
- IMAP/POP3 vagy Microsoft Graph API (Office365)
- Background job (cron: 5 percenként)
- Fájl kiolvasás, mentés, email flag beállítás

**Alternatív megoldás (javaslat specben):**
- Email feltöltés megszüntetése
- Helyette: multi-file upload a felületen

---

### FR-DOC-004: Iktatószám Generálás
**Prioritás:** Kritikus  
**Érintett:** Backend

**Leírás:** Egyedi, szekvenciális iktatószám generálása

**Funkcionális követelmények:**
- **Feltöltés után AZONNAL** generálás (még Vázlat státuszban)
- Egyedi, nem módosítható
- Minta: `{CégKód}-{DokTípus}-{ÉÉHHNN}-{Sorszám}`
  - Példa: `P-SZLA-250401-0001`
- Dokumentumtípus kódok:
  - SZLA: Számla
  - TIG: Teljesítés igazolás
  - SZ: Szerződés
  - E: Egyéb
- Sorszám napi szinten növekszik (reset éjfélkor)

**Technikai részletek:**
- Adatbázis szekvencia vagy Redis counter
- Thread-safe implementáció
- Transaction kezelés

---

### FR-DOC-005: Fájl Elnevezés és Tárolás
**Prioritás:** Magas  
**Érintett:** Backend

**Leírás:** PDF fájlok elnevezése és SharePoint-on történő tárolása

**Funkcionális követelmények:**
- **Eredeti fájlnév** tárolása DB-ben
- **Átmeneti név** feltöltéskor: `{UUID}.pdf`
- **Végleges név** workflow indításakor:
  - Számla: `{Szállító}_{Számlaszám}.pdf`
  - TIG/Szerződés/Egyéb: `{Típus}_{Iktatószám}.pdf`
- Spec. karakterek eltávolítása (`/`, `\`, stb.)
- Letöltésnél: végleges néven

**Tárolási struktúra SharePoint-on:**
```
/{Cég}/{Szállító}/
  - {Szállító}_{Számlaszám}.pdf
  - {TIG}_{P-TIG-250401-0001}.pdf
```

---

### FR-DOC-006: Historikus Életút Naplózás
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Minden dokumentum művelet naplózása

**Funkcionális követelmények:**
- Automatikus naplózás minden műveletnél:
  - Státusz változás
  - Mező módosítás (régi → új érték)
  - Felhasználó delegálás
  - Megjegyzés hozzáadás
  - Jóváhagyás / Elutasítás / Visszaléptetés
- Naplórekord tartalma:
  - Időbélyeg
  - Felhasználó neve
  - Művelet típusa
  - Módosított mező(k)
  - Régi és új érték
- **Csak olvasható** - nem módosítható, nem törölhető
- Megjelenítés dokumentum kartonon táblázatban

**Technikai részletek:**
- Audit log tábla
- Trigger-alapú vagy application-level logging
- JSON mező a változások tárolására

---

## 5. SZÁMLA SPECIFIKUS FUNKCIÓK

### FR-INV-001: Számla Iktatás Flow
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Számla dokumentum teljes iktatási folyamata

**Workflow:**
1. Feltöltés (manuális/email) → Vázlat státusz, iktatószám
2. Dataxo feldolgozás (automatikus háttérben)
3. Felhasználó megnyitja → BC adatok lekérése
4. Felhasználó kitölti kötelező mezőket
5. Mentés
6. Workflow indítás → státusz váltás
7. Jóváhagyási folyamat
8. BC-be feltöltés (workflow végén)
9. Kész státusz

---

### FR-INV-002: Számla Karton Megjelenítés
**Prioritás:** Kritikus  
**Érintett:** Frontend + Backend

**Leírás:** Számla részletes nézetének megjelenítése

**Layout:**
- **Bal oldal:** Űrlap mezőkkel
  - Dataxo-tól visszakapott adatok (pre-filled)
  - BC-ből lekérdezett adatok (dropdownok)
  - Kitölthető mezők (kategória, GPT, üzletág, projekt, dolgozó, stb.)
  - Megjegyzés szekció (hozzáfűzés + lista)
- **Jobb oldal:** PDF megjelenítő (beépített viewer)
- **Alul:** Historikus adatok táblázat

**Funkciók a kartonon:**
- Adatok szerkesztése (státusztól függően)
- Mentés gomb
- NAV újra-lekérdezés gomb
- Workflow gombok (Tovább / Elutasítás / Visszaléptetés)
- Delegálás gomb
- Dokumentum hozzárendelés
- Hozzárendelt dokumentumok megtekintése

---

### FR-INV-003: Számla Adatok Szerkesztése
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Számla mezők módosítása státusztól és jogosultságtól függően

**Funkcionális követelmények:**
- **Vázlat státuszban:** minden mező szerkeszthető
- **Workflow közben:** csak bizonyos mezők (jogosultságtól függően)
- **Kész státuszban:** csak olvasható (kivétel: superadmin)
- Validáció:
  - Kötelező mezők kitöltése
  - Számlaszám egyediség (cég + szállító + számlaszám)
  - Dátum formátumok
  - Összeg > 0
- Auto-save funkció (opcionális)

---

### FR-INV-004: NAV Manuális Lekérdezés
**Prioritás:** Közepes  
**Érintett:** Backend + Frontend

**Leírás:** Felhasználó manuálisan indít Dataxo lekérdezést

**Funkcionális követelmények:**
- Gomb a számla kartonon: "NAV adatok lekérése"
- Kattintásra: PDF újra-küldése Dataxo-nak
- Loading indikátor
- Eredmény visszatöltése mezőkbe
- Sikertelen lekérdezés esetén hibaüzenet

**Használati eset:**
- Első lekérdezés sikertelen volt
- Adatok frissítése

---

### FR-INV-005: Számla Mentése
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Számla adatok mentése és validálása

**Funkcionális követelmények:**
- Mentés gomb kattintásra:
  - Validáció
  - Adatok mentése DB-be
  - Fájl átnevezése végleges névre
  - Siker/hiba üzenet
- Mentés után:
  - Mezők **csak olvashatóvá** válnak (státusztól függően)
  - Workflow gombok aktiválódnak
- Historikus bejegyzés

---

### FR-INV-006: Számla Elutasítás
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Számla elutasítása indoklással

**Funkcionális követelmények:**
- **Vázlat és Workflow közben** lehetséges
- **Kész / BC-be küldött** számla NEM utasítható el (csak superadmin)
- Elutasítás gomb kattintásra:
  - Modal: indoklás kötelező (textarea)
  - Megerősítés
- Elutasítás után:
  - Státusz: "Elutasítva"
  - Indok mentése historikusan
  - **Csak speciális jogosultság** látja többé
- Visszavonhatatlan (kivétel: superadmin)

**Tisztázandó kérdések (specben):**
- Workflow melyik lépésig utasítható el?
- BC feltöltés után is elutasítható-e?

---

### FR-INV-007: Számlához Dokumentum Hozzárendelés
**Prioritás:** Közepes  
**Érintett:** Backend + Frontend

**Leírás:** TIG, Szerződés, Egyéb dokumentumok hozzárendelése számlához

**Funkcionális követelmények:**
- Gomb a számla kartonon: "Dokumentum hozzárendelése"
- Felugró modal: összetett keresés
- Keresési feltételek:
  - Dokumentumtípus
  - Iktatószám
  - Szállító
  - Dátum intervallum
  - Megjegyzés (full-text)
- Találati lista → kiválasztás (checkbox)
- Hozzárendelés mentése (many-to-many)
- Hozzárendelt dokumentumok listája a kartonon:
  - Fájlnév (link → dokumentum karton)
  - PDF megtekintés (popup)

**Technikai részletek:**
- Many-to-many: Document ↔ RelatedDocument
- PDF viewer modal vagy új tab

---

## 6. TIG/SZERZŐDÉS/EGYÉB DOKUMENTUM FUNKCIÓK

### FR-GEN-001: TIG/Szerződés/Egyéb Iktatás Flow
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Nem számla típusú dokumentumok iktatása

**Workflow:**
1. Feltöltés (csak manuális) → Vázlat, iktatószám
2. BC adatok lekérése (projekt, dolgozó)
3. Felhasználó kitölti mezőket
4. Mentés
5. Workflow indítás
6. Jóváhagyási folyamat (egyszerűbb, mint számlánál)
7. Kész státusz (nincs BC feltöltés)

---

### FR-GEN-002: TIG/Szerződés/Egyéb Karton
**Prioritás:** Magas  
**Érintett:** Frontend + Backend

**Leírás:** Nem számla dokumentumok karton nézete

**Layout:**
- Ugyanaz, mint számlánál (bal: űrlap, jobb: PDF)
- Egyszerűbb mezők (típusfüggő)
- Nincs NAV lekérdezés gomb
- Nincs BC feltöltés

**Funkciók:**
- Adatok szerkesztése
- Megjegyzés hozzáadás
- Dokumentum hozzárendelés (pl. TIG-hez számla)
- Delegálás
- Workflow gombok
- Historikus adatok

---

## 7. WORKFLOW ÉS JÓVÁHAGYÁS FUNKCIÓK

### FR-WF-001: Workflow Indítás
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Dokumentum továbbítása a jóváhagyási folyamat következő lépésére

**Funkcionális követelmények:**
- Gomb: "Tovább a jóváhagyáshoz" (vagy hasonló)
- Kattintásra:
  - Validáció (kötelező mezők)
  - Státusz váltás (Vázlat → Jóváhagyásra vár)
  - Következő jóváhagyó meghatározása (workflow alapján)
  - **Értékhatár ellenőrzés** (számla esetén)
  - Értesítés következő jóváhagyónak (email/belső)
- Dokumentum megjelenik következő jóváhagyó "Aktuális ügyeim" listáján

**Technikai részletek:**
- Workflow engine kiértékelése
- Email/notification service
- Státusz update transaction-nel

---

### FR-WF-002: Jóváhagyás (Továbbléptetés)
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Jóváhagyó továbblépteti a dokumentumot

**Funkcionális követelmények:**
- Gomb: "Jóváhagyás"
- Kattintásra:
  - Státusz váltás következő lépésre
  - Ha van következő lépés → következő jóváhagyóhoz
  - Ha nincs → **Iktatás lezárása** gomb
- Historikus bejegyzés
- Értesítés következő jóváhagyónak

---

### FR-WF-003: Visszaléptetés
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Dokumentum visszaküldése előző státuszba

**Funkcionális követelmények:**
- Gomb: "Visszaküldés"
- Kattintásra:
  - Modal: **megjegyzés kötelező** (indoklás)
  - Státusz váltás előző lépésre
  - Visszaadás előző jóváhagyónak (vagy iktatónak)
- Historikus bejegyzés (indoklással)
- Értesítés előző felelősnek

---

### FR-WF-004: Elutasítás (Workflow közben)
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Dokumentum elutasítása jóváhagyási folyamatban

**Funkcionális követelmények:**
- Gomb: "Elutasítás"
- Kattintásra:
  - Modal: **indoklás kötelező**
  - Státusz: Elutasítva
  - Dokumentum kikerül a workflow-ból
  - **Csak speciális jogosultság** látja
- Visszavonhatatlan (kivéve superadmin)

---

### FR-WF-005: Iktatás Lezárása
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Dokumentum végső jóváhagyása

**Funkcionális követelmények:**
- Gomb: "Iktatás lezárása" (workflow utolsó lépésénél)
- Kattintásra:
  - **Számla esetén:** BC-be feltöltés (FR-INT-003)
  - Státusz: Kész
  - Dokumentum nem szerkeszthető többé
  - Megjelenik "Iktatott dokumentumok" listában
- Sikeres lezárás után üzenet

---

### FR-WF-006: Delegálás
**Prioritás:** Közepes  
**Érintett:** Backend + Frontend

**Leírás:** Dokumentum átadása másik felhasználónak

**Funkcionális követelmények:**
- Gomb: "Átadás másnak"
- Modal: felhasználó választó (dropdown)
  - Csak azonos vagy magasabb jogosultságú felhasználók
  - Csak aktív felhasználók
- Kattintásra:
  - Dokumentum átkerül kiválasztott felhasználóhoz
  - Historikus bejegyzés
  - Értesítés új felelősnek
- Delegált dokumentum megjelenik új felelős "Aktuális ügyeim" listáján

---

## 8. DOKUMENTUM KERESÉS ÉS LISTÁZÁS

### FR-SEARCH-001: Aktuális Ügyeim Lista
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Bejelentkezett felhasználóhoz rendelt dokumentumok listája

**Funkcionális követelmények:**
- Automatikus szűrés:
  - Hozzárendelt dokumentumok (assigned_to = current_user)
  - Státusz != Elutasítva
  - Státusz != Kész (opcionálisan konfigurálható)
- Oszlopok:
  - Iktatószám
  - Dokumentumtípus
  - Szállító
  - Számlaszám / Leírás
  - Státusz
  - Létrehozva
  - Lejárati dátum (pl. fizetési határidő)
  - Műveletek (Megnyit gomb)
- Rendezés oszloponként
- Szín kódolás (pl. lejárt határidő → piros)
- Kattintva → dokumentum karton

**Technikai részletek:**
- Server-side pagination (50/oldal)
- Real-time frissítés (WebSocket/polling)

---

### FR-SEARCH-002: Összetett Keresés
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Iktatott dokumentumok keresése részletes szűrőkkel

**Keresési feltételek:**
- **Leányvállalat** (cég) - multi-select
- **Kategória** (költséghely) - multi-select
- **Státusz** - multi-select:
  - Vázlat
  - Jóváhagyásra vár
  - Emelt szintű jóváhagyásra vár
  - Könyvelőnél
  - Kész
  - Elutasítva (csak spec. jogosultsággal)
- **Bankba rögzítve** - radio (Igen/Nem/Mindkettő)
- **Szállító** - autocomplete
- **Szállító számla azonosító** - szöveg
- **Hozzárendelt felhasználó** - dropdown
- **Megjegyzés** - full-text search
- **Létrehozva** - dátum intervallum (től-ig)
- **Kiállítás dátuma** - dátum intervallum
- **Teljesítés határideje** - dátum intervallum
- **Fizetés határideje** - dátum intervallum
- **Bruttó érték** - összeg intervallum + deviza választó
- **Van megtekintési jogosultságom** - checkbox
- **Dokumentum típus** - multi-select

**Funkcionális követelmények:**
- Mentett keresések (user-specifikus)
- Export találati lista (lásd FR-SEARCH-004)
- Reset gomb (összes szűrő törlése)
- Keresési feltételek URL-ben (bookmark-olható)

**Technikai részletek:**
- Advanced query builder
- Elastic Search vagy PostgreSQL full-text
- Index optimalizálás

---

### FR-SEARCH-003: Találati Lista Megjelenítés
**Prioritás:** Kritikus  
**Érintett:** Frontend + Backend

**Leírás:** Keresési eredmények táblázatos megjelenítése

**Oszlopok:**
- Iktatószám
- Leányvállalat
- Szállító
- Szállító számla azonosító
- Státusz
- Hozzárendelt felhasználó
- Kategória
- Létrehozva
- Bankba rögzítve (Igen/Nem ikon)
- Kiállítás dátuma
- Teljesítés határideje
- Fizetés határideje
- Bruttó érték (HUF)
- Bruttó érték (eredeti deviza)
- **Link** (Megnyit / Letölt ikonok)

**Funkcionális követelmények:**
- Rendezés oszloponként (kattintásra)
- Pagination (50, 100, 200 /oldal)
- **Link oszlop:**
  - **Megtekint ikon:** dokumentum karton megnyitása (ha van jogosultság)
  - **Letölt ikon:** PDF letöltése (ha van jogosultság)
- Checkbox minden sornál (multi-select export/letöltéshez)
- Checkbox fejlécben (összes kijelölése)
- Összesítő sorok (pl. összes bruttó érték)

---

### FR-SEARCH-004: Dokumentumok Exportálása
**Prioritás:** Közepes  
**Érintett:** Backend + Frontend

**Leírás:** Találati lista vagy kijelölt dokumentumok exportálása

**Funkcionális követelmények:**
- **Excel export** (XLSX):
  - Találati lista adatai
  - Oszlopok: mint a táblázatban
- **PDF export** (több dokumentum):
  - Kijelölt dokumentumok PDF-jeinek letöltése ZIP-ben
  - Fájlnevek: generált név minta alapján
  - **Hozzárendelt dokumentumok** opcionális befoglalása:
    - Modal: "Letöltsem a kapcsolódó dokumentumokat is?"
    - Ha igen → kapcsolódó PDF-ek is a ZIP-ben
  - **Duplikáció elkerülése:** egy PDF csak egyszer kerül a ZIP-be
- **CSV export:** mint Excel, de CSV formátumban

**Technikai részletek:**
- Backend: ZIP generálás (library: archiver, zipfile)
- Stream-elt letöltés (nagy fájlok esetén)
- Progress bar UI-n

---

## 9. MEGJEGYZÉS FUNKCIÓK

### FR-COMMENT-001: Megjegyzés Hozzáadás
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Szöveges megjegyzés rögzítése dokumentumhoz

**Funkcionális követelmények:**
- Textarea a dokumentum karton alján
- "Megjegyzés beküldése" gomb
- Kattintásra:
  - Validáció (nem üres)
  - Mentés DB-be:
    - Dokumentum ID
    - Felhasználó ID
    - Szöveg
    - Időbélyeg
  - Megjegyzés megjelenik az alatta lévő táblázatban

---

### FR-COMMENT-002: Megjegyzések Megjelenítés
**Prioritás:** Magas  
**Érintett:** Frontend + Backend

**Leírás:** Dokumentumhoz tartozó megjegyzések listázása

**Funkcionális követelmények:**
- Táblázat oszlopai:
  - Felhasználó (név)
  - Létrehozva (dátum + idő)
  - Megjegyzés (szöveg)
- Rendezés: dátum szerint növekvő (legrégebbi felül)
- **Nem szerkeszthető, nem törölhető**
- Auto-refresh (új megjegyzés hozzáadásakor)

---

## 10. JOGOSULTSÁG ELLENŐRZÉS

### FR-PERM-001: URL-szintű Védelem
**Prioritás:** Kritikus  
**Érintett:** Backend (middleware)

**Leírás:** Minden endpoint jogosultság-alapú hozzáférés ellenőrzés

**Funkcionális követelmények:**
- Middleware minden API hívás előtt:
  - User autentikáció ellenőrzés
  - Jogosultság ellenőrzés az endpoint-ra
  - Ha nincs jog → 403 Forbidden
- Dokumentum-specifikus védelem:
  - User hozzáfér-e az adott céghez?
  - User hozzáfér-e az adott dokumentumhoz? (státusz, role alapján)

**Példa ellenőrzések:**
- `/documents/{id}` → megtekintési jog + cég egyezés
- `/documents/{id}/edit` → szerkesztési jog + státusz ellenőrzés
- `/admin/*` → admin jogosultság

---

### FR-PERM-002: Frontend Jogosultság Kezelés
**Prioritás:** Magas  
**Érintett:** Frontend

**Leírás:** UI elemek megjelenítése/elrejtése jogosultság alapján

**Funkcionális követelmények:**
- Gomb/menü láthatóság:
  - "Iktatás indítása" → csak iktatási joggal
  - "Admin" menü → csak adminoknak
  - "Szerkesztés" gomb → státusz + jog alapján
- Disabled állapotok:
  - Pl. "Jóváhagyás" gomb disabled, ha nincs jog
- **Backend ellenőrzés mindig elsődleges!**
  - Frontend csak UX javítás

---

## 11. ÉRTESÍTÉSEK

### FR-NOTIF-001: Email Értesítések
**Prioritás:** Közepes  
**Érintett:** Backend

**Leírás:** Automatikus email küldése felhasználóknak eseményekről

**Események:**
- Dokumentum hozzám rendelve
- Dokumentum jóváhagyásra vár (a workflow-ban rám került)
- Dokumentum visszaküldve hozzám
- Dokumentum elutasítva (ha én voltam a létrehozó)
- Dokumentum jóváhagyva (ha én voltam a létrehozó)

**Email tartalom:**
- Tárgy: Esemény típusa + dokumentum iktatószám
- Törzs:
  - Esemény leírása
  - Dokumentum adatok (szállító, összeg, stb.)
  - Link a dokumentum kartonra
  - Akcióra hívás (pl. "Nyisd meg a dokumentumot")

**Technikai részletek:**
- Email queue (background job)
- SMTP vagy transactional email service (SendGrid, Mailgun)
- Email template engine

---

### FR-NOTIF-002: Belső Értesítések (Opcionális)
**Prioritás:** Alacsony  
**Érintett:** Backend + Frontend

**Leírás:** In-app értesítési központ

**Funkcionális követelmények:**
- Értesítési ikon a fejlécben (harang)
- Kattintásra: dropdown lista
- Értesítések:
  - Olvasatlan jelölés (badge)
  - Időbélyeg
  - Szöveg + link
- "Összes olvasottnak jelölés" gomb
- Értesítések törlése (opcionális)

**Technikai részletek:**
- WebSocket vagy Server-Sent Events
- Real-time push

---

## 12. ADATIMPORT/EXPORT

### FR-IMPORT-001: Adatimport Régi Rendszerből
**Prioritás:** Magas  
**Érintett:** Backend (egyszeri script)

**Leírás:** Meglévő iktatórendszer adatainak migrálása

**Funkcionális követelmények:**
- Script futtatása:
  - Cégek importálása
  - Felhasználók importálása
  - Szállítók importálása
  - Dokumentumok importálása:
    - Iktatószám megőrzése
    - Fájlok másolása SharePoint-ra
    - Státusz, dátumok, megjegyzések
    - Historikus adatok
- Validáció minden rekordnál
- Hibakezelés: log fájl a sikertelen importokról
- **Integritás:** NAV törvényi követelmények

**Technikai részletek:**
- Bulk insert optimalizálás
- Transaction-ök (all-or-nothing per dokumentum)
- Rollback lehetőség

---

## 13. RENDSZER FUNKCIÓK

### FR-SYS-001: Felhasználói Munkamenet
**Prioritás:** Kritikus  
**Érintett:** Backend + Frontend

**Leírás:** Bejelentkezés, kijelentkezés, session kezelés

**Funkcionális követelmények:**
- Login oldal:
  - Email + jelszó
  - "Emlékezz rám" checkbox (opcionális)
  - Elfelejtett jelszó link
- Sikeres bejelentkezés:
  - Session / JWT token generálás
  - User adatok betöltése (név, jogosultságok, cégek)
  - Átirányítás Dashboard-ra
- Kijelentkezés:
  - Session törlése
  - Átirányítás login oldalra
- Auto-logout inaktivitás után (30 perc)

**Technikai részletek:**
- JWT vagy session-based auth
- Password hashing (bcrypt, argon2)
- HTTPS kötelező

---

### FR-SYS-002: Dashboard
**Prioritás:** Közepes  
**Érintett:** Frontend + Backend

**Leírás:** Főoldal bejelentkezés után

**Funkcionális követelmények:**
- Widgetek:
  - **Aktuális ügyeim** (top 10, link a teljes listára)
  - **Statisztikák:**
    - Rám váró dokumentumok száma (státuszonként)
    - Mai iktatások száma
    - Elutasított dokumentumok (ha jogosult)
  - **Gyors műveletek:**
    - Új dokumentum iktatása gomb
    - Keresés shortcut
- Cég váltó (ha több céghez van hozzáférés)

---

### FR-SYS-003: Naplózás és Monitoring
**Prioritás:** Közepes  
**Érintett:** Backend

**Leírás:** Rendszer események naplózása

**Funkcionális követelmények:**
- Application log:
  - Login/logout
  - API hívások (URL, user, időbélyeg)
  - Hibák (stack trace)
  - Performance metrikák
- Database audit log:
  - INSERT/UPDATE/DELETE műveletek
  - Felhasználó azonosítása
- Log szintek: DEBUG, INFO, WARNING, ERROR, CRITICAL

**Technikai részletek:**
- Centralized logging (ELK, Datadog, CloudWatch)
- Log rotation (file size, time-based)
- Sensitive data masking (jelszavak, API kulcsok)

---

### FR-SYS-004: Hibakezelés
**Prioritás:** Magas  
**Érintett:** Backend + Frontend

**Leírás:** Egységes hibaüzenetek és hibakezelés

**Funkcionális követelmények:**
- Backend:
  - Hibakódok (pl. INVOICE_NOT_FOUND, PERMISSION_DENIED)
  - HTTP status code-ok (400, 401, 403, 404, 500)
  - JSON hibaválasz:
    ```json
    {
      "error_code": "PERMISSION_DENIED",
      "message": "Nincs jogosultságod ehhez a művelethez",
      "details": {...}
    }
    ```
- Frontend:
  - Felhasználóbarát hibaüzenetek
  - Toast/notification megjelenítés
  - Retry mechanizmus (hálózati hibánál)

---

## 14. NEM-FUNKCIONÁLIS KÖVETELMÉNYEK

### NFR-001: Teljesítmény
**Prioritás:** Magas

**Követelmények:**
- Oldalak betöltése < 2 másodperc (normál terhelés)
- API válaszidő < 500 ms (95 percentile)
- PDF megjelenítés < 3 másodperc
- Keresési lekérdezés < 1 másodperc (10,000 dokumentum alatt)
- Párhuzamos felhasználók: min. 100

**Technikai megoldások:**
- Database indexelés
- Query optimalizálás
- Redis cache
- CDN PDF fájlokhoz
- Lazy loading, pagination

---

### NFR-002: Biztonság
**Prioritás:** Kritikus

**Követelmények:**
- HTTPS kötelező (TLS 1.2+)
- Password policy:
  - Min. 8 karakter
  - Kis- és nagybetű, szám, spec. karakter
- SQL injection védelem (prepared statements)
- XSS védelem (input sanitization)
- CSRF védelem (token)
- File upload védelem:
  - Fájl típus ellenőrzés (magic bytes)
  - Vírus scan (ClamAV vagy cloud)
- API rate limiting
- Audit log minden érzékeny műveletnél

---

### NFR-003: Rendelkezésre Állás
**Prioritás:** Magas

**Követelmények:**
- Uptime: 99.5% (havi ~3.6 óra downtime)
- Backup:
  - Napi automatikus DB backup (retention: 30 nap)
  - Hetente full backup (retention: 1 év)
  - SharePoint fájlok backup
- Disaster recovery terv:
  - Recovery Time Objective (RTO): 4 óra
  - Recovery Point Objective (RPO): 24 óra

---

### NFR-004: Skálázhatóság
**Prioritás:** Közepes

**Követelmények:**
- Horizontal scaling (load balancer + több app szerver)
- Database sharding lehetőség (cégek szerint)
- Aszinkron feldolgozás (queue-k):
  - Email küldés
  - PDF feldolgozás
  - Dataxo lekérdezés
  - BC integráció

---

### NFR-005: Karbantarthatóság
**Prioritás:** Magas

**Követelmények:**
- Kód dokumentáció (docstrings, comments)
- API dokumentáció (Swagger/OpenAPI)
- Unit tesztek (min. 70% coverage)
- Integration tesztek (kritikus workflow-k)
- CI/CD pipeline:
  - Auto testing
  - Auto deployment (staging, production)
- Version control (Git)
- Code review (pull requests)

---

### NFR-006: Használhatóság
**Prioritás:** Magas

**Követelmények:**
- Reszponzív design (desktop, tablet)
- Böngésző támogatás:
  - Chrome, Firefox, Edge (latest 2 verzió)
  - Safari (latest)
- Akadálymentesség (WCAG 2.1 Level A)
- Magyar nyelv (i18n későbbre)
- Intuitív UI (max. 3 kattintás bármely funkcióhoz)

---

## 15. ADATMODELL FŐVONALAK

### Entitások (fő táblák)

1. **User** (Felhasználó)
   - id, email, password_hash, name, is_active, created_at

2. **Company** (Cég)
   - id, name, tax_number, address, bc_connection, is_active

3. **Supplier** (Szállító)
   - id, name, tax_number, bank_account, is_active

4. **UserGroup** (Felhasználói csoport)
   - id, name, description

5. **Permission** (Jogosultság)
   - id, code, name, description

6. **DocumentType** (Dokumentumtípus)
   - id, name, code (SZLA, TIG, SZ, E)

7. **Document** (Dokumentum)
   - id, archive_number, document_type_id, company_id, supplier_id, status, assigned_to_user_id, file_path, original_filename, created_at, created_by_user_id
   - **Számla specifikus:** invoice_number, issue_date, performance_date, payment_deadline, gross_amount, currency
   - **TIG/Szerződés specifikus:** contract_number, valid_from, valid_to

8. **Workflow** (Workflow definíció)
   - id, company_id, document_type_id, name

9. **WorkflowStep** (Workflow lépés)
   - id, workflow_id, order, status_name, required_user_group_id, condition (JSON)

10. **DocumentHistory** (Életút napló)
    - id, document_id, user_id, action, old_value, new_value, timestamp

11. **Comment** (Megjegyzés)
    - id, document_id, user_id, text, created_at

12. **RelatedDocument** (Kapcsolódó dokumentumok)
    - id, document_id, related_document_id

13. **Notification** (Értesítés)
    - id, user_id, document_id, type, message, is_read, created_at

### Kapcsolatok

- User ↔ UserGroup: many-to-many
- User ↔ Company: many-to-many
- UserGroup ↔ Permission: many-to-many
- Document → User (assigned_to)
- Document → Company
- Document → Supplier
- Document → DocumentType
- Document ↔ Document (RelatedDocument): many-to-many
- Document → Comment: one-to-many
- Document → DocumentHistory: one-to-many
- Workflow → WorkflowStep: one-to-many

---

## 16. API ENDPOINT VÁZLAT

### Autentikáció
- `POST /auth/login` - Bejelentkezés
- `POST /auth/logout` - Kijelentkezés
- `POST /auth/refresh` - Token frissítés
- `POST /auth/forgot-password` - Jelszó reset

### Felhasználók
- `GET /users` - Lista (admin)
- `POST /users` - Létrehozás (admin)
- `GET /users/{id}` - Megtekintés
- `PUT /users/{id}` - Módosítás
- `DELETE /users/{id}` - Inaktiválás

### Cégek
- `GET /companies` - Lista
- `POST /companies` - Létrehozás (admin)
- `PUT /companies/{id}` - Módosítás
- `DELETE /companies/{id}` - Inaktiválás

### Szállítók
- `GET /suppliers` - Lista (cég szerinti szűrés)
- `POST /suppliers` - Létrehozás
- `PUT /suppliers/{id}` - Módosítás
- `DELETE /suppliers/{id}` - Inaktiválás

### Dokumentumok
- `POST /documents` - Feltöltés (iktatás indítás)
- `GET /documents/{id}` - Megtekintés (karton)
- `PUT /documents/{id}` - Módosítás
- `POST /documents/{id}/advance` - Továbbléptetés workflow-ban
- `POST /documents/{id}/reject` - Elutasítás
- `POST /documents/{id}/delegate` - Delegálás
- `GET /documents/{id}/file` - PDF letöltés
- `GET /documents/my-tasks` - Aktuális ügyeim
- `GET /documents/search` - Összetett keresés
- `POST /documents/export` - Export (Excel/ZIP)

### Workflow
- `GET /workflows` - Lista (cég + típus szerint)
- `POST /workflows` - Létrehozás (admin)
- `PUT /workflows/{id}` - Módosítás
- `DELETE /workflows/{id}` - Törlés

### Megjegyzések
- `POST /documents/{id}/comments` - Megjegyzés hozzáadás
- `GET /documents/{id}/comments` - Megjegyzések lista

### Integráció
- `POST /integrations/dataxo/submit` - Számla küldés Dataxo-nak
- `GET /integrations/dataxo/status/{id}` - Státusz lekérdezés
- `GET /integrations/bc/cost-centers` - Költséghelyek lekérése
- `POST /integrations/bc/invoices` - Számla feltöltés BC-be

---

## 17. TISZTÁZANDÓ KÉRDÉSEK

### Üzleti Logika
1. **Számla elutasítás határai:**
   - Workflow melyik lépésig utasítható el számla?
   - BC-be feltöltés után is elutasítható-e? Ha igen, mi történik a BC-ben?

2. **Könyvelőnél státusz:**
   - Ez csak számlákra vonatkozik?
   - Egyéb dokumentumok (TIG, Szerződés) is mehetnek könyvelőhöz?

3. **Bankba rögzítve mező:**
   - Mi állítja be? (Manuális vagy automatikus BC-ből?)
   - Milyen logika alapján?

4. **Email feltöltés:**
   - Megtartjuk, vagy manuális multi-upload jobb?
   - Ha megtartjuk: dedikált email cím cégenként vagy közös?

### Technikai
5. **SharePoint hozzáférés:**
   - Milyen auth? (Service account, OAuth?)
   - On-premise vagy SharePoint Online?

6. **Business Central API:**
   - Milyen verzió? (BC SaaS, On-premise?)
   - OData vagy egyedi REST API?
   - Dokumentáció elérhető?

7. **Dataxo API:**
   - Dokumentáció elérhető?
   - Webhook támogatás vagy csak polling?
   - Rate limit?

8. **Hosting:**
   - Cloud (AWS, Azure, GCP) vagy on-premise?
   - Infrastruktúra kinek a felelőssége?

### Jogosultságok
9. **Superadmin jogkör:**
   - Ki(k) kapják? Hány fő?
   - Külön szerepkör vagy admin flag?

10. **Megtekintési jog vs. Szerkesztési jog:**
    - Dokumentum státuszonként különbözik?
    - Pl. "Kész" státuszban mindenki csak megtekintheti?

---

## 18. KÖVETKEZŐ LÉPÉSEK (Implementáció)

### Fázis 1: Alapinfrastruktúra (2-3 hét)
**Backend:**
- Projekt setup (framework választás)
- Database schema implementálás
- Auth rendszer (login, JWT)
- User/Company/Supplier CRUD

**Frontend:**
- Projekt setup (React/Vue/Angular)
- Layout, navigáció
- Login oldal
- Dashboard vázlat

### Fázis 2: Dokumentum Iktatás Core (3-4 hét)
**Backend:**
- Dokumentum feltöltés API
- Iktatószám generálás
- Fájl tárolás (SharePoint integráció)
- Workflow engine alapok

**Frontend:**
- Dokumentum feltöltés UI
- Dokumentum karton (számla)
- Aktuális ügyeim lista

### Fázis 3: Workflow és Jóváhagyás (2-3 hét)
**Backend:**
- Workflow konfigurálhatóság
- Státusz átmenetek
- Delegálás, elutasítás, visszaléptetés
- Historikus napló

**Frontend:**
- Workflow gombok
- Workflow vizualizáció
- Historikus adatok megjelenítés

### Fázis 4: Integráció (3-4 hét)
**Backend:**
- Dataxo integráció (polling)
- Business Central integráció (lekérdezés + feltöltés)
- Email feldolgozás (opcionális)

### Fázis 5: Keresés és Export (2 hét)
**Backend:**
- Összetett keresés API
- Export funkciók (Excel, ZIP)

**Frontend:**
- Keresés UI (szűrők)
- Találati lista
- Export gombok

### Fázis 6: Admin Funkciók (2 hét)
**Backend:**
- Workflow admin API
- Jogosultság kezelés API

**Frontend:**
- Admin dashboard
- Workflow editor
- User/Group/Permission kezelő

### Fázis 7: Értesítések és Finomítások (1-2 hét)
**Backend:**
- Email értesítések
- (Opcionális) In-app értesítések

**Frontend:**
- Értesítési központ
- UI/UX finomítások

### Fázis 8: Tesztelés és Élesítés (2-3 hét)
- Unit/Integration tesztek írása
- UAT (User Acceptance Testing)
- Performance tesztelés
- Bug fixing
- Adatmigráció régi rendszerből
- Prod deployment

**Teljes becsült időigény: 18-24 hét (4.5-6 hónap)**

---

## 19. TECHNOLÓGIAI JAVASLATOK

### Backend
- **Framework:** Node.js (Express, NestJS) VAGY Python (Django, FastAPI) VAGY C# (.NET Core)
- **Database:** PostgreSQL (relációs, jó full-text search)
- **Cache:** Redis
- **Queue:** RabbitMQ, AWS SQS, vagy Bull (Node.js)
- **File Storage:** SharePoint SDK + local cache
- **Auth:** JWT + refresh token

### Frontend
- **Framework:** React (Next.js) VAGY Vue.js (Nuxt) VAGY Angular
- **UI Library:** Material-UI, Ant Design, Tailwind CSS
- **PDF Viewer:** PDF.js, react-pdf
- **State Management:** Redux, Zustand, Pinia

### DevOps
- **Hosting:** AWS (EC2, RDS, S3), Azure, GCP
- **CI/CD:** GitHub Actions, GitLab CI, Jenkins
- **Monitoring:** Sentry (errors), Datadog, CloudWatch
- **Logging:** ELK Stack,