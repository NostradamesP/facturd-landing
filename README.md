# FactuRD — Landing Page

> Facturación electrónica DGII para República Dominicana · DGII electronic invoicing for the Dominican Republic

Landing page de marketing del producto **FactuRD**, sistema de facturación electrónica (e-CF) conforme a la DGII, Ley 32-23, Decreto 587-24 y Norma General 10-21. Página estática de un solo archivo, sin dependencias de build.

> El código de la aplicación vive en el repositorio **[facturd-v2.4](https://github.com/NostradamesP/facturd-v2.4)**.

---

## 🇪🇸 Español

### Descripción

Página promocional one-page que presenta el producto y su estado de certificación ante la DGII. Secciones:

- **Funcionalidades:** comprobantes e-CF (E31, E32, E43/E44, E45/E46, gubernamentales y regímenes especiales), inventario + Kardex FIFO, multi-empresa, ITBIS inteligente (18/13/0/exento), diseñador drag & drop, PDF + email automático, autenticación JWT, PWA + Desktop (Tauri), dashboard gerencial, API REST pública, cotizaciones e i18n ES/EN.
- **Comparativa:** FactuRD vs Alegra, ef2 y eFactRD.
- **Cumplimiento DGII:** estado de certificación (XML e-CF v1.0, firma XMLDSIG, API SOAP + mTLS, rangos NCF, reportes 606/607).
- **Arquitectura:** React + Vite → FastAPI + Render → PostgreSQL + Supabase → DGII.
- **Precios:** Emprendedor $19, Profesional $39 y Enterprise $79 USD/mes.
- **FAQ** y formulario de solicitud de demo.

### Stack

- HTML5 + CSS3 + JavaScript vanilla (todo en un único `index.html`).
- Tipografía **Inter** (Google Fonts).

### Estructura

```txt
facturd-landing/
└── index.html     # Página completa (markup, estilos y scripts embebidos)
```

### Despliegue

Sitio estático compatible con **GitHub Pages** (rama `gh-pages`), Netlify, Vercel o cualquier hosting estático.

---

## 🇺🇸 English

### Overview

Marketing landing page for **FactuRD**, an electronic invoicing (e-CF) platform compliant with the Dominican Republic's DGII, Law 32-23, Decree 587-24 and General Rule 10-21. A single-file static page with no build dependencies.

> The application code lives in the **[facturd-v2.4](https://github.com/NostradamesP/facturd-v2.4)** repository.

### Page sections

- **Features:** e-CF vouchers (E31, E32, E43/E44, E45/E46, government and special regimes), inventory + FIFO Kardex, multi-company, smart ITBIS (18/13/0/exempt), drag & drop designer, automatic PDF + email, JWT auth, PWA + Desktop (Tauri), management dashboard, public REST API, quotes and ES/EN i18n.
- **Comparison:** FactuRD vs Alegra, ef2 and eFactRD.
- **DGII compliance:** certification status (e-CF XML v1.0, XMLDSIG signing, SOAP + mTLS API, NCF ranges, 606/607 reports).
- **Architecture:** React + Vite → FastAPI + Render → PostgreSQL + Supabase → DGII.
- **Pricing:** Emprendedor $19, Profesional $39 and Enterprise $79 USD/month.
- **FAQ** and demo request form.

### Stack

- HTML5 + CSS3 + vanilla JavaScript (single `index.html` file).
- **Inter** font (Google Fonts).

### Structure

```txt
facturd-landing/
└── index.html     # Complete page (markup, styles and scripts embedded)
```

### Deployment

Static site compatible with **GitHub Pages** (`gh-pages` branch), Netlify, Vercel or any static host.

---

© 2026 FactuRD · República Dominicana · Ley 32-23
