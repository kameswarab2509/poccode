# 📊 Data-Driven PPT Generator — High-Level Plan

> **Version**: 3.1 | **Updated**: 2026-03-16
> **Frontend**: ✅ React + Fabric.js | **Backend**: ✅ Spring Boot 3.x + Apache POI
> **State Mgmt**: ✅ Zustand | **Storage**: ✅ Local FS | **Metadata DB**: ✅ H2 | **Migrations**: ✅ Liquibase | **Auth**: ⏭️ Phase 4

---

## Overview

A full-stack application that allows users to **visually design slide templates** on a Fabric.js canvas (React), bind them to dynamic data sources (CSV/Excel, REST API, or Database), and generate polished PowerPoint (`.pptx`) files via a Spring Boot backend service. Supports **repeat-slide** mode where each data row produces one unique slide.

---

## 🎯 Goals

- Allow users to **visually design slide layouts** (drag-and-drop text, images, charts, shapes)
- Support **three data sources**: uploaded CSV/Excel, external REST API, and relational Database
- Provide a **Database Config UI** to enter connection details, browse tables and select columns
- Bind slide placeholder fields to data source columns
- Support **repeat-slide**: one template slide × N data rows = N slides in the final `.pptx`
- Generate **production-ready `.pptx` files** on the backend using Apache POI
- **Live preview** of slides in browser before generation
- File storage on **local file system** (Phase 1)
- **No authentication** required in Phase 1

---

## 🔧 Confirmed Technology Stack

### Frontend — React + Fabric.js

| Layer | Technology | Purpose |
|---|---|---|
| Framework | **React 18 + TypeScript** | Component model, state management |
| Build Tool | **Vite** | Fast HMR, optimized bundling |
| Canvas Engine | **Fabric.js 6.x** | HTML5 canvas with full object model |
| State Management | **Zustand** ✅ | Global template & editor state (minimal boilerplate) |
| UI Components | **shadcn/ui** + **Tailwind CSS** | Panels, modals, sidebars, toolbar |
| Charts on Canvas | **Chart.js** → rendered as image into Fabric canvas | Chart elements |
| HTTP Client | **Axios** | REST API calls to Spring Boot |
| Routing | **React Router v6** | Multi-page navigation |
| File Upload | **react-dropzone** | CSV/Excel drag-drop upload |

### Backend — Spring Boot 3.x

| Layer | Technology | Purpose |
|---|---|---|
| Framework | **Spring Boot 3.x (Java 21)** | REST API, DI, auto-config |
| PPT Generation | **Apache POI 5.x (XSLF)** | `.pptx` creation from template + data |
| Data Source — Files | **Apache POI** / **OpenCSV** | Parse Excel / CSV uploads |
| Data Source — DB | **Spring Data JPA + JDBC** | Dynamic DB connection + query execution |
| Data Source — REST | **Spring WebClient** | Fetch data from external REST APIs |
| API Style | **REST (JSON)** | Frontend ↔ Backend communication |
| File Storage | **Local File System** ✅ | Store generated `.pptx` files (Phase 1) |
| Build Tool | **Maven** | Dependency management |
| Metadata DB | **H2 (in-memory/file)** ✅ | Templates, data source configs, jobs (Phase 1) |
| DB Migrations | **Liquibase** ✅ | Schema versioning and changelog management |

---

## 🏗️ High-Level Architecture

```
┌──────────────────────────────────────────┐       ┌──────────────────────────────────────────┐
│         FRONTEND (React + Fabric.js)      │       │           BACKEND (Spring Boot)           │
│                                           │       │                                          │
│  ┌────────────────────────────────────┐   │       │  ┌────────────────────────────────────┐  │
│  │   Slide Designer (Fabric.js)       │   │ REST  │  │   PPT Generation Service           │  │
│  │  - Canvas: text, image, shape      │◄──┼───────┼─►│  - Apache POI (XSLF)               │  │
│  │  - Drag / Resize / Rotate          │   │       │  │  - Template merge engine           │  │
│  │  - Placeholder tagging             │   │       │  │  - Repeat-slide: 1 row → 1 slide   │  │
│  │  - Multi-slide management          │   │       │  └────────────────────────────────────┘  │
│  └────────────────────────────────────┘   │       │                                          │
│                                           │       │  ┌────────────────────────────────────┐  │
│  ┌────────────────────────────────────┐   │       │  │   Data Source Adapters             │  │
│  │   Data Source Panel (3 types)      │   │       │  │  - CsvDataAdapter                  │  │
│  │  ┌──────────────────────────────┐  │   │       │  │  - ExcelDataAdapter                │  │
│  │  │ 📁 Tab: CSV / Excel Upload   │  │   │       │  │  - RestApiDataAdapter (WebClient)  │  │
│  │  │ 🌐 Tab: REST API Config      │  │   │       │  │  - DbDataAdapter (JDBC dynamic)    │  │
│  │  │ 🗄️  Tab: Database Config     │  │   │       │  └────────────────────────────────────┘  │
│  │  │   - Host/Port/DB name        │  │   │       │                                          │
│  │  │   - Username/Password        │  │   │       │  ┌────────────────────────────────────┐  │
│  │  │   - DB Type (PG/MySQL/MSSQL) │  │   │       │  │   Template Repository (DB)         │  │
│  │  │   - Table browser            │  │   │       │  │  - Save/load JSON template          │  │
│  │  │   - Column selector          │  │   │       │  └────────────────────────────────────┘  │
│  │  └──────────────────────────────┘  │   │       │                                          │
│  └────────────────────────────────────┘   │       │  ┌────────────────────────────────────┐  │
│                                           │       │  │   Local File Storage               │  │
│  ┌────────────────────────────────────┐   │       │  │  - Save .pptx to disk              │  │
│  │   Preview & Export Panel           │   │       │  │  - Serve download via stream       │  │
│  │  - Browser slide preview           │   │       │  └────────────────────────────────────┘  │
│  │  - Repeat-slide toggle             │   │       └──────────────────────────────────────────┘
│  │  - Generate + Download .pptx       │   │
│  └────────────────────────────────────┘   │
└──────────────────────────────────────────┘
```

---

## 🗄️ Database Configuration UI (Phase 1 Detail)

This is a dedicated panel inside the **Data Source** tab. The user fills in DB connection details and the UI dynamically fetches tables and columns from the backend.

### UI Flow

```
Step 1: Enter Connection Details
┌──────────────────────────────────────────────┐
│  DB Type:   [ PostgreSQL ▼ ]                  │
│  Host:      [ localhost        ]  Port: [5432]│
│  Database:  [ sales_db         ]              │
│  Username:  [ admin            ]              │
│  Password:  [ ••••••••         ]              │
│                    [ 🔌 Test Connection ]      │
└──────────────────────────────────────────────┘

Step 2: Select Table (dropdown populated after connect)
┌──────────────────────────────────────────────┐
│  Table:  [ sales_report ▼ ]                  │
│  [ Load Columns ]                             │
└──────────────────────────────────────────────┘

Step 3: Select Columns to use in slides
┌──────────────────────────────────────────────┐
│  ☑ product_name   → maps to → {{product}}    │
│  ☑ revenue        → maps to → {{revenue}}    │
│  ☑ region         → maps to → {{region}}     │
│  ☐ created_at                                │
│  ☐ internal_id                               │
│                                              │
│  Optional WHERE clause:                      │
│  [ WHERE region = 'APAC'        ]            │
│                                              │
│  [ Preview Data (first 5 rows) ]             │
└──────────────────────────────────────────────┘

Step 4: Data Preview Table
┌───────────────────────────────────────────────────┐
│  product_name  │  revenue   │  region              │
│  ─────────────────────────────────────────────    │
│  Widget A      │  $12,000   │  APAC                │
│  Widget B      │  $8,500    │  EMEA                │
│  Widget C      │  $21,000   │  NA                  │
└───────────────────────────────────────────────────┘
```

### Backend API for DB Config

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/datasources/db/test` | Test DB connection (returns ✅/❌) |
| `POST` | `/api/datasources/db/tables` | List tables for given connection |
| `POST` | `/api/datasources/db/columns` | List columns for a table |
| `POST` | `/api/datasources/db/preview` | Fetch first N rows with selected columns |
| `POST` | `/api/datasources/db/save` | Save DB config for use in generation |

---

## 🔄 Repeat-Slide Feature (Phase 1)

When **repeat-slide** is enabled, the template slide is used as a blueprint. For each row in the data source, a new slide is created with that row's values merged into the `{{placeholder}}` fields.

```
Data Source (3 rows):
  Row 1: { product: "Widget A", revenue: "$12,000", region: "APAC" }
  Row 2: { product: "Widget B", revenue: "$8,500",  region: "EMEA" }
  Row 3: { product: "Widget C", revenue: "$21,000", region: "NA"   }

Template Slide (1 slide with placeholders):
  Title:  "{{product}} — Sales Report"
  Body:   "Revenue: {{revenue}} | Region: {{region}}"

Generated .pptx (3 slides):
  Slide 1: "Widget A — Sales Report" / "Revenue: $12,000 | Region: APAC"
  Slide 2: "Widget B — Sales Report" / "Revenue: $8,500  | Region: EMEA"
  Slide 3: "Widget C — Sales Report" / "Revenue: $21,000 | Region: NA"
```

### UI Toggle for Repeat-Slide

In the **Preview & Export Panel**:
```
[ ] Repeat slide for each data row    ← checkbox toggle
  If checked: "Will generate 3 slides (1 per row)"
  If unchecked: "Will generate 1 slide using first row only"
```

---

## 🎨 Slide Designer — Fabric.js Capabilities

| Feature | Fabric.js API |
|---|---|
| Drag & drop elements | `fabric.Object` built-in move/resize/rotate |
| Rich text editing | `fabric.IText` / `fabric.Textbox` |
| Image embedding | `fabric.Image.fromURL()` |
| Shapes | `fabric.Rect`, `fabric.Circle`, `fabric.Line`, `fabric.Path` |
| Grouping | `fabric.Group` |
| Undo / Redo | Canvas JSON state stack |
| Zoom & Pan | `canvas.setZoom()`, `canvas.absolutePan()` |
| Export slide as image (preview) | `canvas.toDataURL()` |
| Serialize template | `canvas.toJSON()` → sent to backend |
| Load from template | `canvas.loadFromJSON()` |
| Placeholder binding | Custom property: `{ placeholder: '{{revenue}}' }` |

---

## 📋 Slide Template JSON Schema

```json
{
  "templateId": "uuid",
  "name": "Sales Report Slide",
  "repeatSlide": true,
  "slides": [
    {
      "slideIndex": 1,
      "background": "#FFFFFF",
      "fabricJson": {
        "version": "6.0.0",
        "objects": [
          {
            "type": "textbox",
            "left": 50, "top": 30,
            "width": 600, "height": 60,
            "text": "{{product}} — Sales Report",
            "placeholder": "product",
            "fontSize": 28, "fontWeight": "bold"
          },
          {
            "type": "textbox",
            "left": 50, "top": 120,
            "text": "Revenue: {{revenue}} | Region: {{region}}",
            "fontSize": 16
          }
        ]
      }
    }
  ],
  "dataSource": {
    "type": "DB",
    "columnMapping": {
      "product": "product_name",
      "revenue": "revenue",
      "region": "region"
    }
  }
}
```

---

## 📋 Phase 1 — Confirmed Scope

### ✅ Data Sources (All 3 in Phase 1)
- [ ] **CSV Upload**: User uploads `.csv` file; backend parses rows
- [ ] **Excel Upload**: User uploads `.xlsx` file; backend parses via Apache POI
- [ ] **REST API**: User provides URL, HTTP method, optional headers/auth token; backend fetches JSON and maps fields
- [ ] **Database**: User fills DB config form (host, port, DB name, user, pass, DB type); UI fetches tables + columns; user selects columns + optional WHERE clause; backend runs dynamic JDBC query

### ✅ Features
- [ ] Visual slide designer (Fabric.js canvas): text, shapes, images
- [ ] Placeholder tagging on canvas elements (`{{fieldName}}`)
- [ ] Column-to-placeholder mapping UI (side panel)
- [ ] **Repeat-slide**: 1 template × N rows = N slides in `.pptx` ✅
- [ ] Data preview table (first 5 rows) before generating
- [ ] DB Config UI: Test Connection → Browse Tables → Select Columns → Preview Data
- [ ] Template save/load (JSON → backend DB)
- [ ] Generate `.pptx` via Apache POI
- [ ] Download `.pptx` from local FS
- [ ] Browser slide preview (canvas image previews)

### ⏭️ Deferred to Later Phases
- Authentication & multi-tenancy → **Phase 4**
- Cloud file storage (S3/Azure) → **Phase 4**
- Scheduled/batch generation → **Phase 4**
- Template versioning → **Phase 4**
- Advanced data transforms → **Phase 3**
- Export as PDF → **Phase 4**

---

## 📁 Project Structure

```
ppt-generator/
│
├── frontend/                          # React + Vite + Fabric.js App
│   ├── src/
│   │   ├── components/
│   │   │   ├── canvas/
│   │   │   │   ├── SlideCanvas.tsx         # Fabric.js canvas component
│   │   │   │   ├── CanvasToolbar.tsx       # Add text/shape/image buttons
│   │   │   │   ├── SlideList.tsx           # Left panel: slide thumbnails
│   │   │   │   └── PropertiesPanel.tsx     # Right panel: object properties
│   │   │   ├── datasource/
│   │   │   │   ├── DataSourcePanel.tsx     # Tabbed panel (CSV/Excel/REST/DB)
│   │   │   │   ├── CsvUploader.tsx         # CSV/Excel drag-drop upload
│   │   │   │   ├── RestApiConfig.tsx       # REST API URL + headers config
│   │   │   │   ├── DbConfigForm.tsx        # DB connection form (host/port/user/pass/type)
│   │   │   │   ├── TableSelector.tsx       # Dropdown: browse & select table
│   │   │   │   ├── ColumnSelector.tsx      # Checkbox list: select columns + WHERE clause
│   │   │   │   ├── DataPreviewTable.tsx    # Show first N rows of fetched data
│   │   │   │   └── ColumnMapper.tsx        # Map columns → {{placeholders}}
│   │   │   ├── gallery/
│   │   │   │   └── TemplateGallery.tsx     # Browse & select saved templates
│   │   │   ├── preview/
│   │   │   │   └── SlidePreview.tsx        # Multi-slide image preview
│   │   │   └── shared/
│   │   │       ├── Header.tsx
│   │   │       └── Sidebar.tsx
│   │   ├── pages/
│   │   │   ├── DesignerPage.tsx            # Main editor layout
│   │   │   ├── GalleryPage.tsx             # Template gallery
│   │   │   └── GeneratePage.tsx            # Generate + download
│   │   ├── store/
│   │   │   ├── templateStore.ts            # Slides, canvas JSON, repeat-slide flag
│   │   │   └── dataSourceStore.ts          # Active source type, config, preview data
│   │   ├── services/
│   │   │   └── api.ts                      # Axios calls
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   └── vite.config.ts
│
└── backend/                           # Spring Boot App
    └── src/main/java/com/pptgenerator/
        ├── controller/
        │   ├── TemplateController.java
        │   ├── DataSourceController.java       # Handles all 3 source types + DB config
        │   └── GenerateController.java
        ├── service/
        │   ├── PptGenerationService.java       # Core: POI + template merge + repeat-slide
        │   ├── TemplateService.java
        │   ├── DataSourceService.java          # Routes to correct adapter
        │   └── adapters/
        │       ├── CsvDataAdapter.java
        │       ├── ExcelDataAdapter.java
        │       ├── RestApiDataAdapter.java      # WebClient, handles JSON response
        │       └── DbDataAdapter.java           # Dynamic JDBC: test, list tables/cols, query
        ├── model/
        │   ├── entity/
        │   │   ├── SlideTemplate.java
        │   │   └── GenerationJob.java
        │   └── dto/
        │       ├── TemplateDTO.java
        │       ├── GenerateRequestDTO.java
        │       ├── DbConfigDTO.java             # Host, port, dbName, user, pass, dbType
        │       ├── RestApiConfigDTO.java
        │       └── DataSourcePreviewDTO.java
        ├── repository/
        │   ├── SlideTemplateRepository.java
        │   └── GenerationJobRepository.java
        ├── config/
        │   └── CorsConfig.java
        └── util/
            ├── FileStorageUtil.java
            └── PlaceholderResolver.java        # Resolves {{key}} → row value
```

---

## 🔌 REST API Endpoints

### Templates
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/templates` | Save a slide template (JSON body) |
| `GET` | `/api/templates` | List all saved templates |
| `GET` | `/api/templates/{id}` | Get specific template |
| `PUT` | `/api/templates/{id}` | Update template |
| `DELETE` | `/api/templates/{id}` | Delete template |

### Data Sources
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/datasources/upload` | Upload CSV or Excel file |
| `POST` | `/api/datasources/rest/config` | Save REST API config (URL, method, headers) |
| `POST` | `/api/datasources/rest/preview` | Fetch & preview REST API data (first N rows) |
| `POST` | `/api/datasources/db/test` | Test DB connection → returns ✅/❌ |
| `POST` | `/api/datasources/db/tables` | List all tables for a given DB connection |
| `POST` | `/api/datasources/db/columns` | List columns for a selected table |
| `POST` | `/api/datasources/db/preview` | Run query and return first N rows |
| `POST` | `/api/datasources/db/save` | Save DB config for use in generation |

### PPT Generation
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/generate` | Submit generation job (templateId + dataSourceId + repeatSlide flag) |
| `GET` | `/api/generate/{jobId}/status` | Poll job status (PENDING / DONE / FAILED) |
| `GET` | `/api/generate/{jobId}/download` | Download `.pptx` from local storage |

---

## 📦 Key Dependencies

### Frontend (`package.json`)
```json
{
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "react-router-dom": "^6.x",
    "fabric": "^6.x",
    "axios": "^1.x",
    "zustand": "^4.x",
    "react-dropzone": "^14.x",
    "chart.js": "^4.x",
    "tailwindcss": "^3.x",
    "@radix-ui/react-tabs": "^1.x",
    "@radix-ui/react-dialog": "^1.x"
  },
  "devDependencies": {
    "vite": "^5.x",
    "typescript": "^5.x",
    "@types/fabric": "^5.x"
  }
}
```

### Backend (`pom.xml`)
```xml
<dependencies>
  <dependency><!-- Spring Boot Web --></dependency>
  <dependency><!-- Spring Data JPA --></dependency>
  <dependency><!-- H2 (in-memory/file DB for Phase 1) --></dependency>
  <dependency><!-- Liquibase Core (DB migration) --></dependency>
  <dependency><!-- Apache POI 5.x poi-ooxml --></dependency>
  <dependency><!-- OpenCSV 5.x --></dependency>
  <dependency><!-- Spring WebFlux (WebClient) --></dependency>
  <dependency><!-- Lombok --></dependency>
</dependencies>
```

---

## 🔄 Core Data Flow

```
[1] User designs slide in Fabric.js canvas
         │  Adds text boxes, shapes, images
         │  Tags elements with {{placeholder}} names
         ▼
[2] User configures data source
         │  CSV/Excel → upload file
         │  REST API  → enter URL + headers
         │  Database  → enter host/port/db/user/pass → test → pick table → pick columns
         ▼
[3] User maps columns → {{placeholders}} in side panel
         ▼
[4] User clicks "Generate PPT"
         │  repeatSlide: true/false 
         ▼
[5] POST /api/generate { templateId, dataSourceId, repeatSlide }
         ▼
[6] Backend: DataSourceService loads all rows
         │  CsvAdapter / ExcelAdapter / RestApiAdapter / DbAdapter
         ▼
[7] Backend: PptGenerationService
         │  - Reads Fabric.js JSON template
         │  - If repeatSlide=true: for each row → clone template → resolve placeholders → add slide
         │  - If repeatSlide=false: use first row only → single slide
         │  - Creates Apache POI XSLF slide with positioned text boxes, images
         ▼
[8] Saves .pptx to local file system → returns jobId
         ▼
[9] GET /api/generate/{jobId}/download → streams .pptx to browser
```

---

## ✅ All Phase 1 Decisions — Confirmed

| Decision | Choice |
|---|---|
| Frontend Framework | **React + Fabric.js** ✅ |
| State Management | **Zustand** ✅ |
| Data Sources (Phase 1) | **CSV, Excel, REST API, Database** ✅ (all 4) |
| DB Config UI | **Yes** — form for host/port/user/pass/type, table browser, column selector ✅ |
| Repeat-slide | **Yes** — in Phase 1 ✅ |
| File Storage | **Local File System** ✅ |
| Metadata DB | **H2** (in-memory/file mode) ✅ |
| DB Migrations | **Liquibase** ✅ |
| Authentication | **Skipped** — Phase 4 ✅ |
| PPT Library | **Apache POI 5.x** ✅ |

---

## 🗺️ Immediate Next Steps (Start Coding Phase 1)

1. **[ ]** Scaffold React + Vite + TypeScript: `npm create vite@latest frontend -- --template react-ts`
2. **[ ]** Install: `npm install fabric zustand axios react-dropzone chart.js tailwindcss`
3. **[ ]** Build `SlideCanvas.tsx` with Fabric.js: text, rect, image, placeholder tagging
4. **[ ]** Build `DataSourcePanel.tsx` with 3 tabs: CSV/Excel | REST API | Database
5. **[ ]** Build `DbConfigForm.tsx` → `TableSelector.tsx` → `ColumnSelector.tsx` → `DataPreviewTable.tsx`
6. **[ ]** Scaffold Spring Boot app (Spring Initializr: Web, JPA, **H2**, **Liquibase**, Lombok, DevTools, WebFlux)
7. **[ ]** Add Apache POI + OpenCSV to `pom.xml`
8. **[ ]** Create Liquibase `changelog` directory and initial `db.changelog-master.yaml` with schema for `slide_templates` and `generation_jobs` tables
9. **[ ]** Verify H2 console access at `http://localhost:8080/h2-console` during dev
10. **[ ]** Implement `DbDataAdapter.java` with dynamic JDBC (test, list tables/cols, query)
11. **[ ]** Implement `CsvDataAdapter.java` and `RestApiDataAdapter.java`
12. **[ ]** Implement `PptGenerationService.java` with repeat-slide logic
13. **[ ]** Wire frontend → backend end-to-end: DB data → template → generate → download
14. **[ ]** End-to-end test: DB connection → select table/cols → design slide → generate → download `.pptx`

---

*Version 3.1 | All Phase 1 decisions confirmed | H2 + Liquibase locked in | Ready for implementation*
