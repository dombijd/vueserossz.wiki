# Gloster Iktatórendszer - 9 Napos Sprint Terv (Frissített)

## Stratégia
- **Cél:** Maximum működő funkció 9 nap alatt, párhuzamos backend fejlesztéssel
- **Elv:** Mindkét backend fejlesztő folyamatosan önállóan dolgozzon
- **Fókusz:** Számla iktatás teljes flow-ja éles integrációkkal
- **Valódi integráció:** SharePoint, Dataxo, BC - mock helyett

---

## 🎯 Csapatosztás & Felelősségek

### Backend Dev 1 - "Core & Workflow Lead"
- Dokumentum kezelés (CRUD, file handling)
- Workflow engine
- SharePoint integráció
- História/naplózás

### Backend Dev 2 - "Integration & API Lead"
- Auth & User management
- Dataxo integráció
- Business Central integráció
- Supplier/Company CRUD
- Search API

### Frontend Dev
- Teljes Vue 3 alkalmazás
- Komponensek, state management
- API integráció

---

## 📅 NAP 1-2: Párhuzamos Alapok (Backend Auth + Document Core)

### DONE: Backend Dev 1: Document Core (1.5 nap)

```csharp
✅ Login már kész
□ Document entitás + migráció (teljes séma):
  - Id, CompanyId, DocumentTypeId, SupplierId
  - ArchiveNumber (iktatószám), OriginalFilename, StoragePath
  - InvoiceNumber, IssueDate, PerformanceDate, PaymentDeadline
  - GrossAmount, Currency, Status, AssignedToUserId
  - CreatedBy, CreatedAt, ModifiedBy, ModifiedAt
□ DocumentType entitás + seed (Számla, TIG, Szerződés, Egyéb)
□ DocumentHistory entitás (automatikus audit trail)
□ Iktatószám generátor service:
  Pattern: {CompanyCode}-{DocType}-{YYMMDD}-{Seq}
  Daily sequence reset
□ Document Upload API:
  POST /api/documents/upload
  - Multipart form-data
  - PDF validation
  - Temp file save (helyi storage először)
  - Iktatószám generálás
  - Status: Draft
  - Return: DocumentId, ArchiveNumber
□ Document List API:
  GET /api/documents/my-tasks
  - Filter: AssignedToUserId vagy CreatedBy
  - Include: Company, Supplier, DocumentType
  - Order by: CreatedAt DESC
□ Document Detail API:
  GET /api/documents/{id}
  - Permission check!
  - Include all relations
```

### DONE: Backend Dev 2: Auth + Master Data (1.5 nap) 
```csharp
✅ JWT authentication működik
□ User service bővítés:
  - GetUsers (delegation céljára)
  - GetUsersByCompany
  - UpdateUser, DeactivateUser
□ Company CRUD API:
  GET/POST/PUT /api/companies
  - Seed: P92, P93 (2 teszt cég)
□ Supplier CRUD API:
  GET /api/suppliers
  POST /api/suppliers
  PUT /api/suppliers/{id}
  GET /api/suppliers/search?q={query} (autocomplete)
  - Validation: TaxNumber unique
□ Permission middleware setup:
  - Role-based (Admin, User, Approver, Accountant)
  - Document-level permission check
□ CORS + API verziókezelés setup
```

### Frontend Dev: Alapinfrastruktúra (2 nap)
```javascript
□ Vue 3 + Vite + TypeScript projekt inicializálás
□ Tailwind CSS vagy Vuetify 3 telepítés
□ Router setup:
  - /login (public)
  - /dashboard (protected)
  - /documents (protected)
  - /documents/:id (protected)
  - /suppliers (protected)
  - /search (protected)
□ Pinia stores:
  - authStore (user, token, login/logout)
  - documentStore (documents, filters)
  - supplierStore
□ Axios setup:
  - Base URL config
  - Request/Response interceptors (JWT, error handling)
  - API client wrapper
□ Login oldal:
  - Email + Password form
  - Validáció (Vee-Validate)
  - Error handling
  - Redirect to dashboard
□ Layout komponens:
  - Header (user menu, logout)
  - Sidebar (navigation)
  - Main content area
□ Protected route guard (auth check)
```

### 🎬 DEMO 1 (Nap 2 vége):
- ✅ Login működik
- ✅ Dashboard skeleton látható
- ✅ Backend: Dokumentum feltöltés API működik (Postman)
- ✅ Backend: Lista API működik

---

## 📅 NAP 3-4: Számla Feltöltés + SharePoint + UI

### DONE: Backend Dev 1: SharePoint Integráció (1.5 nap)
```csharp
□ SharePoint client setup:
  - Microsoft.Graph vagy SharePointPnP library
  - Service account konfiguráció (app registration, client secret)
  - Connection string / settings
□ SharePoint service:
  - UploadFile(stream, path): /Company/{CompanyCode}/Supplier/{SupplierName}/
  - DownloadFile(path): stream
  - DeleteFile(path)
  - RenameFile(oldPath, newPath)
□ File storage workflow refactor:
  1. Upload → temp folder (local)
  2. Draft save → move to SharePoint
  3. Fájlnév pattern: {SupplierName}_{InvoiceNumber}.pdf
     (speciális karakterek törlése: /, \, :, *)
□ Document Update API:
  PUT /api/documents/{id}
  - Update invoice fields
  - File rename (Draft → Saved)
  - Move to SharePoint
  - Validation
  - History auto-log
□ File Download API:
  GET /api/documents/{id}/download
  - Permission check
  - Stream from SharePoint
□ Comment API:
  POST /api/documents/{id}/comments
  GET /api/documents/{id}/comments
  - Comment entitás: DocumentId, UserId, Text, CreatedAt
```

### DONE: Backend Dev 2: Dataxo Integráció (1.5 nap)
```csharp
□ Dataxo API client setup:
  - Base URL, API key konfiguráció
  - HTTP client wrapper
□ Dataxo service:
  - SubmitInvoice(pdfStream, documentId):
    POST to Dataxo → visszakapott TransactionId
  - GetInvoiceData(transactionId):
    GET from Dataxo → invoice data JSON
  - Parse response → Document entity fields mapping
□ Background job (Hangfire vagy Hosted Service):
  - Figyeli Draft státuszú dokumentumokat, ahol DataxoTransactionId != null
  - Periodikusan (30 sec) lekérdezi Dataxo státuszt
  - Sikeres esetén frissíti Document mezőket:
    InvoiceNumber, IssueDate, GrossAmount, Currency, SupplierName
□ Dataxo submit API:
  POST /api/documents/{id}/submit-to-dataxo
  - Permission check
  - File upload to Dataxo
  - Store TransactionId
  - Status update: "Processing"
□ Dataxo status check API:
  GET /api/documents/{id}/dataxo-status
  - Return: processing/success/failed + data if success
□ ERROR HANDLING:
  - Dataxo timeout, retry logic
  - Failed esetén Status: "DataxoFailed"
```

### Frontend Dev: Feltöltés + Lista (1.5 nap)
```javascript
□ Dashboard oldal:
  - "Aktuális Ügyeim" widget:
    - API call: /api/documents/my-tasks
    - Táblázat (első 5):
      Iktatószám | Szállító | Számlaszám | Státusz | Létrehozva
    - "Összes megtekintése" link → /documents
  - "Új dokumentum iktatása" gomb → /documents/upload
  - Statisztikák (opcionális): Vázlat/Jóváhagyásra vár/Kész count
□ Dokumentum feltöltés oldal (/documents/upload):
  - Cég választó (dropdown) - ha több cég van
  - Dokumentumtípus választó (dropdown): Számla, TIG, Szerződés, Egyéb
  - File upload component:
    - Drag & drop
    - Multi-file support
    - File type validation (PDF only)
    - Progress bar per file
  - "Feltöltés" gomb → API: POST /api/documents/upload
  - Success: Toast notification + redirect /documents
  - Error handling: display errors
□ Aktuális Ügyeim lista oldal (/documents):
  - API: GET /api/documents/my-tasks
  - Táblázat:
    Checkbox | Iktatószám | Szállító | Számlaszám | Státusz | Létrehozva | Műveletek
  - Státusz badge (color coded)
  - "Megnyit" gomb → /documents/:id
  - Pagination (ha sok dokumentum)
  - Alapértelmezett szűrés: AssignedToUserId = currentUser
```

### 🎬 DEMO 2 (Nap 4 vége):
- ✅ Számla feltöltés működik (multi-file)
- ✅ SharePoint-ra kerül a fájl
- ✅ Lista látható, szűrhető
- ✅ Dataxo-ba elküldés működik (background job indul)

---

## 📅 NAP 5-6: Számla Karton + BC Integráció + Dataxo UI

### IN PROGRESS: Backend Dev 1: Workflow Engine (1.5 nap)
```csharp
□ WorkflowStatus enum bővítés:
  Draft, PendingApproval, ElevatedApproval, Accountant, Done, Rejected
□ Workflow State Machine:
  - Hardcoded transitions:
    Draft → PendingApproval → ElevatedApproval → Accountant → Done
    Any → Rejected (with reason)
  - Értékhatár logika (opcionális):
    Ha GrossAmount > threshold → ElevatedApproval, különben skip
□ Workflow Action API:
  POST /api/documents/{id}/workflow/advance
  - Validates current status
  - Moves to next status (state machine logic)
  - Assigns to next user (userId in body or auto-assign by group)
  - Log history: status change, user, timestamp
  
  POST /api/documents/{id}/workflow/reject
  - Status → Rejected
  - Body: { reason: string }
  - Comment auto-create with reason
  - Log history
  
  POST /api/documents/{id}/workflow/delegate
  - Body: { targetUserId }
  - Update AssignedToUserId
  - Log history
□ User group / role mapping setup (ha kell):
  - Approver group, Elevated Approver group, Accountant group
```

### DONE: Backend Dev 2: Business Central Integráció (1.5 nap)
```csharp
□ BC API client setup:
  - Base URL, authentication (OAuth vagy API key)
  - HTTP client wrapper
□ BC service - Master data lekérés:
  GET /api/bc/cost-centers?companyId={id}
  GET /api/bc/projects?companyId={id}
  GET /api/bc/gpt-codes?companyId={id}
  GET /api/bc/business-units?companyId={id}
  GET /api/bc/employees?companyId={id}
  - Cache-elés (Memory Cache, 1 óra TTL)
□ BC service - Invoice upload:
  POST to BC API: invoice data
  - Mapping Document entity → BC invoice format
  - Response: BC InvoiceId (store in Document.BcInvoiceId)
□ Document BC push API:
  POST /api/documents/{id}/push-to-bc
  - Permission check (csak Accountant státuszban)
  - Validate: all required fields filled
  - Push to BC
  - Update Document: BcInvoiceId, BcPushedAt, Status: Done
  - Log history
□ BC master data API wrappers (frontend számára):
  GET /api/bc-data/cost-centers?companyId={id}
  GET /api/bc-data/projects?companyId={id}
  ...
□ ERROR HANDLING:
  - BC connection failure, retry logic
  - Validation errors from BC
```

### Frontend Dev: Számla Karton + PDF Viewer (1.5 nap)
```javascript
□ Számla karton oldal (/documents/:id):
  Layout: 2 oszlopos grid
  
  **Bal oldal: Adatok űrlap**
  □ API: GET /api/documents/:id
  □ Read-only mode vs Edit mode toggle
  □ Mezők (Számla típus):
    - Cég (readonly)
    - Dokumentumtípus (readonly)
    - Iktatószám (readonly, prominent)
    - Szállító (autocomplete: /api/suppliers/search)
      + "Új szállító" gomb (inline form vagy modal)
    - Számlaszám
    - Kiállítás dátuma (date picker)
    - Teljesítés dátuma (date picker)
    - Fizetési határidő (date picker)
    - Bruttó összeg + Deviza (dropdown: HUF, EUR, USD)
    - Kategória (dropdown: BC cost-centers)
    - GPT (dropdown: BC GPT codes)
    - Üzletág (dropdown: BC business units)
    - Projekt (dropdown: BC projects)
    - Dolgozó (dropdown: BC employees)
    - Státusz (readonly, badge)
  □ BC adatok lekérése gomb (ha még nincs betöltve):
    - API: GET /api/bc-data/cost-centers?companyId=...
    - Dropdownok populálása
  □ "NAV adatok lekérése" gomb (Draft státuszban):
    - API: POST /api/documents/:id/submit-to-dataxo
    - Loading spinner
    - Success: "Feldolgozás folyamatban..."
  □ Auto-refresh (polling) Draft státuszban:
    - 10 sec-enként: GET /api/documents/:id/dataxo-status
    - Ha success: reload document data, fill fields
  □ "Mentés" gomb:
    - API: PUT /api/documents/:id
    - Validation (required fields)
    - Success: toast + reload
  □ Workflow gombok (státusz alapján conditional):
    - "Tovább jóváhagyáshoz" (Draft → PendingApproval)
    - "Jóváhagyás" (PendingApproval → Next)
    - "Emelt szintű jóváhagyás" (if needed)
    - "BC-be küldés" (Accountant → Done)
      API: POST /api/documents/:id/push-to-bc
    - "Elutasítás" (modal: indoklás textarea)
      API: POST /api/documents/:id/workflow/reject
    - "Delegálás" (modal: user dropdown)
      API: POST /api/documents/:id/workflow/delegate
  □ Form validation (VeeValidate)
  □ Error handling, toast notifications
  
  **Jobb oldal: PDF Viewer**
  □ API: GET /api/documents/:id/download (stream)
  □ PDF.js vagy vue-pdf-embed komponens
  □ Zoom, scroll controls
  □ "Letöltés" gomb
  
  **Alul: Megjegyzések + Történet**
  □ Megjegyzés textarea + "Beküldés" gomb
    - API: POST /api/documents/:id/comments
  □ Megjegyzések lista táblázat:
    Felhasználó | Létrehozva | Megjegyzés
    - API: GET /api/documents/:id/comments
    - Order by: CreatedAt DESC
  □ Historikus adatok (expandable/accordion):
    - API: GET /api/documents/:id/history
    - Táblázat: Időbélyeg | Felhasználó | Művelet | Változás
```

### 🎬 DEMO 3 (Nap 6 vége):
- ✅ Számla megnyitás, PDF látható
- ✅ Dataxo adatok automatikusan betöltődnek
- ✅ BC adatok legördülőkben
- ✅ Mentés működik
- ✅ Megjegyzés hozzáadás
- ✅ Workflow gombok láthatók

---

## 📅 NAP 7-8: Workflow Végigjárás + Szállító/Cég Management

### DONE: Backend Dev 1: Workflow Finomhangolás + Export (1.5 nap)
```csharp
□ Workflow testing & bugfix
□ Document status-based filtering:
  GET /api/documents?status=PendingApproval
  GET /api/documents?assignedToUserId={id}
□ Document history API (ha nincs):
  GET /api/documents/{id}/history
  - Return: chronological list of all changes
□ Export API:
  POST /api/documents/export/excel
  Body: { documentIds: [1,2,3] }
  - EPPlus library
  - Generate Excel: iktatószám, szállító, összeg, státusz...
  - Return: file stream
  
  POST /api/documents/export/pdf-zip
  Body: { documentIds: [...], includeRelated: bool }
  - Download PDFs from SharePoint
  - If includeRelated: fetch related documents
  - ZIP compression
  - Return: ZIP stream
  - Unique filenames in ZIP (generált nevek)
□ Batch operations:
  - Checkbox multi-select support
□ Permission checks minden export API-n
```

### Backend Dev 2: Advanced Search + Admin APIs (1.5 nap)
```csharp
□ Advanced Search API:
  GET /api/documents/search
  Query params:
  - companyId, supplierId, documentTypeId
  - status (multi-select)
  - assignedToUserId
  - createdFrom, createdTo
  - issueDateFrom, issueDateTo
  - paymentDeadlineFrom, paymentDeadlineTo
  - amountFrom, amountTo, currency
  - invoiceNumber, archiveNumber
  - fullTextSearch (search in: InvoiceNumber, Comments)
  - hasPermission (csak megtekintési joggal)
  - Pagination: page, pageSize
  - Sorting: sortBy, sortOrder (asc/desc)
  □ EF LINQ query builder (dynamic where clauses)
  □ Full-text search: SQL LIKE vagy Full-Text Index (ha van idő)
  □ Permission filter: csak azon dokumentumok, melyekhez joga van
□ Company CRUD finomhangolás:
  - PUT /api/companies/{id}
  - Soft delete: DELETE /api/companies/{id} → IsActive = false
□ Supplier CRUD finomhangolás:
  - PUT /api/suppliers/{id}
  - Soft delete: IsActive = false
□ User CRUD (admin):
  POST /api/admin/users
  PUT /api/admin/users/{id}
  DELETE /api/admin/users/{id} (soft delete)
  - Role assignment
  - Company assignment (user-company mapping table)
□ Seed data bővítés (demo céljára):
  - 5-6 user (különböző szerepkörökkel)
  - 10-15 supplier
  - 20-30 document (különböző státuszok)
```

### Frontend Dev: Workflow UI + Keresés (1.5 nap)
```javascript
□ Workflow gombok finomhangolás:
  - Conditional rendering (status-based)
  - Confirmation dialogs (modal)
  - Error handling
  - Success feedback (toast)
□ Státusz filter tabs (Aktuális Ügyeim oldalon):
  - Összes | Vázlat | Jóváhagyásra vár | Kész
  - API: GET /api/documents?status=...
□ Keresés oldal (/search):
  **Keresési form (accordion sections):**
  - Alap szűrők:
    Cég, Dokumentumtípus, Státusz (multi-select checkbox)
  - Dátum szűrők:
    Létrehozva, Kiállítás, Fizetési határidő (date range pickers)
  - Összeg szűrők:
    Bruttó összeg min/max, Deviza
  - Szöveg keresés:
    Iktatószám, Számlaszám, Szállító, Megjegyzés (full-text)
  - Hozzárendelt:
    Felhasználó dropdown
  - "Keresés" gomb → API: GET /api/documents/search?...
  - "Törlés" gomb → reset form
  
  **Találati lista táblázat:**
  - Checkbox | Iktatószám | Cég | Szállító | Számlaszám | Státusz | Összeg | Létrehozva | Műveletek
  - Pagination controls (page, pageSize)
  - Sorting (clickable headers)
  - "Megnyit" link → /documents/:id
  - Checkbox multi-select:
    - "Kijelölt exportálása" gombok:
      Excel: API POST /api/documents/export/excel
      ZIP: API POST /api/documents/export/pdf-zip
    - File download trigger (Blob URL)
□ Szállító management oldal (/suppliers):
  - Lista táblázat (név, adószám, aktív/inaktív)
  - "Új szállító" gomb → modal form
  - Szerkesztés, inaktiválás
  - API: GET/POST/PUT /api/suppliers
□ Loading states, skeletons
□ Error boundaries
```

### 🎬 DEMO 4 (Nap 8 vége):
- ✅ Teljes workflow végigjárható (Draft → Done)
- ✅ Delegálás működik
- ✅ Elutasítás működik
- ✅ Keresés összes szűrővel
- ✅ Export (Excel + ZIP)
- ✅ Szállító rögzítés/szerkesztés

---

## 📅 NAP 9: Polish + Bugfix + DEMO Prep 🎨

### Mindenki (teljes nap):

**Backend (mindkét dev):**
- [ ] Critical bugok javítása (tesztelés alapján)
- [ ] API dokumentáció (Swagger annotations check)
- [ ] Logging finomhangolás (Serilog)
- [ ] Error handling egységesítés
- [ ] Permission checks audit (security review)
- [ ] Performance optimization (DB indexek, query optimization)
- [ ] Seed data finomhangolás:
  - 30-40 dokumentum (különböző státuszok, cégek, szállítók)
  - 6-8 user (Admin, User, Approver, Accountant szerepkörökkel)
  - 15-20 supplier
  - 2-3 company
- [ ] README.md (setup lépések, connection stringek, appsettings config)
- [ ] Deployment prep (ha van környezet):
  - Connection stringek (SharePoint, Dataxo, BC)
  - Secrets kezelés
  - Azure vagy egyéb cloud deployment

**Frontend:**
- [ ] Critical bugok javítása
- [ ] UI/UX simítás:
  - Loading states (spinners, skeletons)
  - Error messages user-friendly
  - Toast notifications egységesítése
  - Form validáció feedback
  - Responsive check (alapvető)
- [ ] Empty states (amikor nincs adat)
- [ ] Browser compatibility check (Chrome, Edge minimum)
- [ ] Accessibility alapok (kontrasztok, semantic HTML)
- [ ] Build optimization (lazy loading, code splitting)
- [ ] Environment variables (.env setup)
- [ ] Deployment prep (build script, hosting)

**Közös (csapat):**
- [ ] **End-to-end tesztelés:**
  - User journey végigkövetve
  - Edge case-ek tesztelése
  - Permission checks manuális tesztelése
- [ ] **DEMO script elkészítése** (lépésről lépésre):
  1. Bejelentkezés (különböző szerepkörökkel)
  2. Dashboard áttekintés
  3. Számla feltöltés (1-2 fájl, multi-file demo)
  4. Aktuális Ügyeim lista
  5. Számla megnyitás, PDF nézet
  6. NAV adatok lekérése (Dataxo működés)
  7. BC adatok megjelenítése
  8. Adatok szerkesztése, mentés
  9. Megjegyzés hozzáadás
  10. Workflow lépések (Draft → PendingApproval → Done)
  11. Delegálás demo
  12. Elutasítás demo
  13. Keresés használata (összetett szűrők)
  14. Export (Excel + ZIP)
  15. Szállító rögzítés
  16. SharePoint file-ok ellenőrzése (backend)
- [ ] **DEMO környezet setup:**
  - Seed data betöltése
  - Clean state előkészítése
  - Teszt adatok generálása
- [ ] **Prezentáció anyag** (opcionális):
  - Architecture diagram
  - Feature list
  - Roadmap (mi maradt ki, mi következik)

---

## 🎬 FINAL DEMO (Nap 9 délután)

### Demo Flow (15-20 perc):

1. **Bejelentkezés & Dashboard** (2 perc)
   - Login különböző felhasználókkal
   - Dashboard widgets megjelenítése
   - Navigáció bemutatása

2. **Számla iktatás** (3 perc)
   - Multi-file upload
   - SharePoint-ra való mentés említése
   - Dataxo küldés automatizmus

3. **Számla feldolgozás** (4 perc)
   - Számla megnyitás
   - PDF viewer
   - NAV adatok automatikus betöltődése (Dataxo)
   - BC törzsadatok (költséghelyek, projektek)
   - Adatok szerkesztése, mentés
   - Megjegyzés hozzáadás

4. **Workflow** (3 perc)
   - Továbbléptetés (Draft → PendingApproval)
   - Jóváhagyás (másik userrel bejelentkezve)
   - Delegálás demo
   - Elutasítás demo (indoklással)

5. **Keresés & Export** (3 perc)
   - Összetett keresés (több szűrő)
   - Találati lista
   - Multi-select
   - Excel export
   - ZIP export (PDF-ek)

6. **Admin funkciók** (2 perc)
   - Szállító rögzítés
   - User management (röviden)

7. **Technikai highlights** (2 perc)
   - SharePoint integráció működés
   - Dataxo háttér feldolgozás
   - BC real-time adatlekérés
   - Security (permission checks)

---

## 📊 Technológiai Stack

### Backend (.NET 8)
```
✅ ASP.NET Core Web API
✅ Entity Framework Core 8
✅ MS SQL Server
✅ JWT Bearer Authentication
✅ FluentValidation
✅ AutoMapper
✅ Serilog
✅ Swagger/OpenAPI
✅ Microsoft.Graph (SharePoint)
✅ Hangfire (background jobs - Dataxo polling)
✅ EPPlus (Excel export)
✅ System.IO.Compression (ZIP)
✅ HttpClient (Dataxo, BC integráció)
```

### Frontend (Vue 3)
```
✅ Vue 3 (Composition API)
✅ Vite
✅ TypeScript (opcionális, de ajánlott)
✅ Vue Router
✅ Pinia
✅ Axios
✅ Tailwind CSS VAGY Vuetify 3
✅ VueUse
✅ PDF.js vagy vue-pdf-embed
✅ date-fns (dátum formázás)
✅ VeeValidate + Yup (form validation)
✅ Vue-Toastification (notifications)
```

---

## 🚨 Kihagyott Funkciók (MVP után)

**Ezeket NEM csináljuk most:**
- ❌ Admin UI (user/company management részletes GUI) - csak API
- ❌ Workflow editor UI (hardcoded workflow elég)
- ❌ Email feltöltés
- ❌ TIG/Szerződés/Egyéb dokumentumok (csak Számla, ha időnk van, TIG)
- ❌ Hozzárendelt dokumentumok (számla-TIG kapcsolat) - lehet később
- ❌ Értesítések (email/in-app)
- ❌ Real-time updates (WebSocket)
- ❌ Multi-language
- ❌ Responsive mobile (alapvető responsive elég)
- ❌ Audit log részletes UI (csak History táblázat)
- ❌ Document type dynamikus kezelés (hardcoded types)