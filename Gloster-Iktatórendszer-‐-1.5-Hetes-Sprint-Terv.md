# Gloster Iktatórendszer - 1.5 Hetes Sprint Terv

## Stratégia
- **Cél:** Működő, bemutatható MVP (Minimum Viable Product)
- **Elv:** Vertikális szeletelés - minden lépés teljes funkcióval zárul
- **Fókusz:** Számla iktatás alapfolyamat (a legkomplexebb use case)
- **Kihagyások:** Admin UI, összetett workflow editor, email feltöltés

---

## NAPOK 1-2: Alapinfrastruktúra + Auth ✅ BEMUTATHATÓ

### Backend (1.5 nap - 2 fejlesztő párhuzamosan)

**Fejlesztő 1:**
- [ ] .NET 8 Web API projekt setup
- [ ] MS SQL database setup
- [ ] Entity Framework Core konfiguráció
- [ ] Core entitások migráció:
  ```
  User, Company, Supplier, DocumentType, Document (egyszerűsített)
  ```
- [ ] Seed data script (1 admin user, 1 cég, pár szállító, dokumentumtípusok)

**Fejlesztő 2:**
- [ ] JWT authentication implementáció
- [ ] Login/Logout API endpoints
- [ ] User service (GetCurrentUser, GetUsers)
- [ ] Role/Permission alap struktúra (egyszerű: Admin, User)
- [ ] CORS konfiguráció

### Frontend (2 nap - 1 fejlesztő)
- [ ] Vue 3 + Vite projekt setup
- [ ] Tailwind CSS / Vuetify telepítés
- [ ] Router konfiguráció (login, dashboard, documents)
- [ ] Axios setup (API client, interceptors)
- [ ] Pinia store (auth, user)
- [ ] **Login oldal** (email + password)
- [ ] **Protected route** logic (auth guard)
- [ ] **Layout komponens** (header, sidebar vázlat)

### DEMO 1: Bejelentkezés működik, védett oldal látható ✅

---

## NAPOK 3-4: Számla Feltöltés + Lista ✅ BEMUTATHATÓ

### Backend (1.5 nap)

**Fejlesztő 1:**
- [ ] Document entitás bővítés:
  ```csharp
  // Számla specifikus mezők
  InvoiceNumber, IssueDate, PerformanceDate, PaymentDeadline, 
  GrossAmount, Currency, Status, AssignedToUserId, 
  ArchiveNumber, FilePath, OriginalFilename
  ```
- [ ] **Iktatószám generátor service**
  - Pattern: `{CompanyCode}-SZLA-{YYMMDD}-{Seq}`
  - Daily sequence reset logic
- [ ] **Document Upload API:**
  ```
  POST /api/documents/upload
  - Multipart file upload
  - PDF validation
  - File save (local temp folder először)
  - Iktatószám generálás
  - DB insert (Status: Draft)
  ```

**Fejlesztő 2:**
- [ ] **Document List API:**
  ```
  GET /api/documents/my-tasks
  - Filter: AssignedToUserId = CurrentUser
  - Include: Company, Supplier, DocumentType
  - Order by: CreatedAt DESC
  ```
- [ ] **Document Detail API:**
  ```
  GET /api/documents/{id}
  - Include all relations
  - Permission check
  ```
- [ ] **Supplier CRUD API** (egyszerű):
  ```
  GET /api/suppliers
  POST /api/suppliers
  ```

### Frontend (1.5 nap)
- [ ] **Dashboard oldal:**
  - "Aktuális Ügyeim" widget (első 5 dokumentum)
  - "Új dokumentum iktatása" gomb
- [ ] **Dokumentum feltöltés oldal:**
  - Cég választó (ha több van)
  - Dokumentumtípus választó (legördülő)
  - File upload component (drag & drop, multi-file)
  - Progress bar
  - Feltöltés gomb → API hívás
  - Sikeres üzenet + redirect lista oldalra
- [ ] **Aktuális Ügyeim lista oldal:**
  - Táblázat (Iktatószám, Szállító, Számlaszám, Státusz, Létrehozva)
  - "Megnyit" gomb minden sornál
  - Alapértelmezett szűrés: hozzám rendelt

### DEMO 2: Számla feltöltés + lista működik ✅

---

## NAPOK 5-6: Számla Karton + Alapadatok ✅ BEMUTATHATÓ

### Backend (1.5 nap)

**Fejlesztő 1:**
- [ ] **Document Update API:**
  ```
  PUT /api/documents/{id}
  - Update invoice fields
  - Validation
  - History logging (új tábla: DocumentHistory)
  ```
- [ ] **DocumentHistory implementáció:**
  - Automatic trigger minden update-nél
  - Store: user, timestamp, action, old/new value
- [ ] **File Download API:**
  ```
  GET /api/documents/{id}/download
  - Permission check
  - Stream file from storage
  ```

**Fejlesztő 2:**
- [ ] **Comment API:**
  ```
  POST /api/documents/{id}/comments
  GET /api/documents/{id}/comments
  ```
- [ ] **Szállító autocomplete API:**
  ```
  GET /api/suppliers/search?q={query}
  ```
- [ ] **BC Mock API (törzsadatok):**
  ```
  GET /api/bc/cost-centers
  GET /api/bc/projects
  - Hardcoded mock data (egyelőre)
  ```

### Frontend (1.5 nap)
- [ ] **Számla karton oldal (DocumentDetail.vue):**
  - **Layout:** két oszlop
    - **Bal:** Űrlap mezők
      - Szállító (autocomplete)
      - Számlaszám, kiállítás dátuma, teljesítés, fizetési határidő
      - Bruttó összeg, deviza
      - Kategória (dropdown - BC-ből)
      - Projekt (dropdown - BC-ből)
      - Státusz (readonly)
      - Mentés gomb
    - **Jobb:** PDF viewer (iframe vagy pdf.js)
  - **Alul:** 
    - Megjegyzés textarea + "Beküldés" gomb
    - Megjegyzések lista (táblázat)
    - Historikus adatok táblázat (expandable)
- [ ] **PDF Viewer komponens**
- [ ] **Validációs feedback** (form errors)

### DEMO 3: Számla megnyitás, szerkesztés, mentés, PDF nézet ✅

---

## NAPOK 7-8: Egyszerű Workflow (Hardcoded) ✅ BEMUTATHATÓ

### Backend (1.5 nap)

**Fejlesztő 1:**
- [ ] **Workflow State Machine (egyszerűsített, hardcoded):**
  ```
  Draft → Pending Approval → Accountant → Done
  ```
- [ ] **Status enum:**
  ```csharp
  Draft, PendingApproval, Accountant, Done, Rejected
  ```
- [ ] **Workflow Action API:**
  ```
  POST /api/documents/{id}/advance
  - Validates current status
  - Moves to next status
  - Assigns to next user (egyszerű logika)
  - Logs history
  
  POST /api/documents/{id}/reject
  - Status → Rejected
  - Requires reason (comment)
  ```

**Fejlesztő 2:**
- [ ] **Delegation API:**
  ```
  POST /api/documents/{id}/delegate
  Body: { targetUserId }
  - Update AssignedToUserId
  - Log history
  ```
- [ ] **User list API:**
  ```
  GET /api/users
  - For delegation dropdown
  ```
- [ ] **Status-based filtering:**
  ```
  GET /api/documents?status=PendingApproval
  ```

### Frontend (1.5 nap)
- [ ] **Workflow gombok a kartonon:**
  - "Tovább a jóváhagyáshoz" (Draft → PendingApproval)
  - "Jóváhagyás" (PendingApproval → Accountant)
  - "Iktatás lezárása" (Accountant → Done)
  - "Elutasítás" (modal: indoklás kötelező)
  - "Delegálás" (modal: user választó)
- [ ] **Státusz badge** színkódolással
- [ ] **Action gombok conditional rendering** (státusz alapján)
- [ ] **Lista szűrés státusz szerint** (tabs vagy dropdown)

### DEMO 4: Teljes workflow végigvihető Draft → Done ✅

---

## NAPOK 9-10: SharePoint + Dataxo Stub ✅ BEMUTATHATÓ

### Backend (1.5 nap)

**Fejlesztő 1:**
- [ ] **SharePoint integráció:**
  - NuGet: `Microsoft.Graph` vagy `SharePointPnPCoreOnline`
  - Service account konfiguráció
  - Upload method: `/Company/Supplier/filename.pdf`
  - Download method
  - **File átnevezés:** Draft → mentéskor végleges név
- [ ] **File storage refactor:**
  - Draft: temp local folder
  - Mentés után: SharePoint-ra mozgatás

**Fejlesztő 2:**
- [ ] **Dataxo Mock Service (stub):**
  ```
  POST /api/integrations/dataxo/submit
  - File save to temp
  - Mock response: processing...
  
  GET /api/integrations/dataxo/status/{id}
  - Mock response after 10 sec: success + mock data
  
  Automatikus háttér job (Background Service):
  - Ellenőrzi Draft státuszú számlákat
  - 30 sec után "lekéri" mock adatokat
  - Update document fields
  ```
- [ ] **Mock invoice data visszatöltés** mezőkbe

### Frontend (1 nap)
- [ ] **"NAV adatok lekérése" gomb:**
  - API hívás
  - Loading spinner
  - Eredmény visszatöltése mezőkbe
  - Toast notification (siker/hiba)
- [ ] **Auto-refresh** draft dokumentumoknál (polling):
  - 10 másodpercenként ellenőrzi, frissült-e a Dataxo adat

### DEMO 5: SharePoint tárolás + Dataxo mock működik ✅

---

## NAP 11: Admin Funkciók Backend (Csak API) ⚠️ DEMO NÉLKÜL (opcionális)

### Backend (1 nap - mindkét fejlesztő)
- [ ] **User CRUD API:**
  ```
  POST /api/admin/users
  PUT /api/admin/users/{id}
  DELETE /api/admin/users/{id} (soft delete)
  ```
- [ ] **Company CRUD API**
- [ ] **Supplier CRUD API** (ha még nincs)
- [ ] **DocumentType API** (ha dinamikus kell)
- [ ] **Authorization middleware** (role check)

**Frontend:** NINCS (CLI-ből vagy Swagger-ből tesztelhető)

---

## NAP 12-13: Keresés + Export ✅ BEMUTATHATÓ

### Backend (1 nap)

**Fejlesztő 1:**
- [ ] **Advanced Search API:**
  ```
  GET /api/documents/search
  Query params:
  - companyId, supplierId, status, assignedToUserId
  - dateFrom, dateTo (created, issue, payment)
  - amountFrom, amountTo, currency
  - invoiceNumber, archiveNumber
  - Full-text: comment search (SQL LIKE vagy Full-Text Index)
  ```
- [ ] **Pagination + sorting** implementálás

**Fejlesztő 2:**
- [ ] **Export API:**
  ```
  POST /api/documents/export/excel
  Body: { documentIds: [...] }
  Response: Excel file (EPPlus library)
  
  POST /api/documents/export/pdf-zip
  Body: { documentIds: [...], includeRelated: bool }
  Response: ZIP file stream
  ```

### Frontend (1 nap)
- [ ] **Keresés oldal:**
  - Összetett szűrő form (accordion sections)
  - Keresés gomb
  - Reset gomb
  - Találati lista táblázat (mint Aktuális Ügyeim, de több oszlop)
  - Pagination controls
  - Checkbox minden sornál
  - "Kijelölt exportálása" gombok (Excel, ZIP)
- [ ] **Export letöltés kezelés** (file download trigger)

### DEMO 6: Keresés + Export működik ✅

---

## NAP 14 (utolsó fél nap): Polish + Bugfix 🎨

### Mindenki:
- [ ] **Critical bugok javítása**
- [ ] **UI/UX simítás:**
  - Loading states mindenütt
  - Error handling javítása
  - Toast notifications egységesítése
  - Responsive fixes (ha van idő)
- [ ] **Seed data bővítés** demo céljára:
  - 20-30 mintadokumentum különböző státuszokban
  - 5-6 felhasználó különböző szerepkörökkel
  - 10-15 szállító
- [ ] **README írás** (setup lépések)
- [ ] **Deployment prep** (ha van hova)

### FINAL DEMO: Teljes flow bemutatása ✅
1. Bejelentkezés
2. Dashboard áttekintés
3. Számla feltöltés (multi-file)
4. Aktuális ügyeim lista
5. Számla megnyitás, szerkesztés, mentés
6. PDF megtekintés
7. Megjegyzés hozzáadás
8. Workflow végigjátszás (Draft → Done)
9. Delegálás
10. Keresés használata
11. Export (Excel + ZIP)
12. (Dataxo mock működés)

---

## Feladat Allokáció (3 fős csapat)

### Backend Fejlesztő 1 (Senior)
- Fókusz: Core domain logic
- Iktatószám generátor
- Workflow engine
- SharePoint integráció
- Export funkciók

### Backend Fejlesztő 2 (Mid/Senior)
- Fókusz: API endpoints, integráció
- Auth + JWT
- CRUD API-k
- Dataxo mock service
- Comment, History
- Search API

### Frontend Fejlesztő
- Teljes Vue 3 app
- Komponensek, oldalak
- State management (Pinia)
- API integráció (Axios)
- UI/UX

---

## Kihagyott Funkciók (MVP után)

❌ **Most NEM csináljuk:**
- Admin UI (user/company management GUI)
- Workflow editor UI (hardcoded workflow elég)
- Email feltöltés
- TIG/Szerződés/Egyéb dokumentumok (csak Számla)
- BC valódi integráció (mock elég)
- Dataxo valódi integráció (mock elég)
- Értesítések (email/in-app)
- Real-time updates (WebSocket)
- Hozzárendelt dokumentumok (számla-TIG kapcsolat)
- Elutasított dokumentumok speciális kezelése
- Superadmin funkciók
- Multi-language
- Responsive mobile
- Audit log részletes UI

---

## Technológiai Stack Konkrétan

### Backend (.NET 8)
```
- ASP.NET Core Web API
- Entity Framework Core 8
- MS SQL Server 2022
- JWT Bearer Authentication
- FluentValidation
- AutoMapper
- Serilog (logging)
- Swagger/OpenAPI
- (Optional) Hangfire (background jobs Dataxo-hoz)
- EPPlus (Excel export)
- System.IO.Compression (ZIP)
```

### Frontend (Vue 3)
```
- Vue 3 (Composition API)
- Vite
- Vue Router
- Pinia (state management)
- Axios
- Tailwind CSS VAGY Vuetify 3
- VueUse (utilities)
- PDF.js vagy vue-pdf-embed
- date-fns (dátum formázás)
- Vee-Validate (form validation)
```

---

## Napi Standup Agenda Javaslat

### Reggel 9:00 (15 perc)
- Mit csináltam tegnap?
- Mit csinálok ma?
- Van-e blocker?
- Kinek kell segítség?

### Délután 16:00 (10 perc)
- Hol tartunk?
- Holnap mit kell mindenképp befejezni?
- Van-e scope change szükség?

---

## Siker Kritériumok (1.5 hét után)

✅ **MINIMUM (Must Have):**
1. Számla feltöltés működik
2. Lista látható, megnyitható
3. Karton megjeleníti adatokat + PDF-et
4. Mentés működik
5. Egyszerű workflow végigjárható (Draft → Done)
6. Bejelentkezés + jogosultság alap működik

✅ **KÖZEPES (Should Have):**
7. Megjegyzések működnek
8. Historikus adatok láthatók
9. Keresés alapfunkciók
10. Delegálás
11. Elutasítás

✅ **JÓ (Nice to Have):**
12. SharePoint integráció élesben
13. Dataxo mock működik
14. Export (Excel + ZIP)
15. UI/UX polírozott

---

## Rizikó Kezelés

### Magas Rizikó:
- **SharePoint hozzáférés:** Ha nincs teszt environment → mock file storage (local folder)
- **BC integráció:** Mock elég, ne veszítsünk időt
- **Dataxo integráció:** Mock elég első körben

### Mitigáció:
- **Nap 1-en:** SharePoint/BC hozzáférés tesztelése
- Ha nem megy → **azonnal mock**-ra váltás
- **Scope freeze** nap 3 után (új feature kérés = NEM)

---

## Daily Checklist (Minden Nap Vége)

- [ ] Code commit + push (feature branch)
- [ ] Pull request review (ha kész feature)
- [ ] Merge to `develop` branch
- [ ] Manuális teszt (smoke test)
- [ ] Holnapi taskok előkészítése (GitHub Issues)

---

## Összegzés

**Nap 2 vége:** Login + védett oldal ✅  
**Nap 4 vége:** Számla feltöltés + lista ✅  
**Nap 6 vége:** Karton + szerkesztés + PDF ✅  
**Nap 8 vége:** Workflow működik ✅  
**Nap 10 vége:** SharePoint + Dataxo mock ✅  
**Nap 13 vége:** Keresés + Export ✅  
**Nap 14 vége:** DEMO-ready MVP ✅

**Bemutatható:** Végig működő számla iktatási rendszer workflow-val!

Sok sikert! 🚀