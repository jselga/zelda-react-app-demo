# Zelda React Compendium – Demo

Aplicació web inspirada en el **Hyrule Compendium** de *The Legend of Zelda: Breath of the Wild*.

Aquest repositori conté únicament la **build de producció** de l'aplicació (`dist/`) amb l'objectiu de mostrar el funcionament de la interfície i servir com a **exemple de referència docent**.

L'objectiu és mostrar **l'estratègia de desenvolupament i l'arquitectura del frontend**, sense exposar directament tot el codi font.

---

# Badges

![React](https://img.shields.io/badge/React-18-blue?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![Vite](https://img.shields.io/badge/Vite-build-purple?logo=vite)
![Bootstrap](https://img.shields.io/badge/Bootstrap-UI-7952B3?logo=bootstrap)
![License](https://img.shields.io/badge/license-educational-lightgrey)

---

# Captura de la interfície

*(Afegir una captura del layout principal de l'aplicació)*

Exemple:

```
/docs/screenshot-grid.png
```

En GitHub es mostrarà automàticament:

```md
![Interfície del compendium](docs/screenshot-grid.png)
```

Aquest tipus de captura permet veure:

- el grid de materials
- el sistema de targetes
- l'estil inspirat en la Sheikah Slate

---

# Funcionalitats principals

- Visualització de materials del compendium
- Grid responsive amb targetes
- Vista detall en modal
- Crear nous materials
- Editar materials existents
- Eliminar materials
- Validació de formularis
- Estil visual inspirat en la Sheikah Slate

---

# Arquitectura del frontend

L'aplicació segueix una arquitectura pensada per **separar responsabilitats**.

```
API REST
   │
   ▼
API Layer (axios)
   │
   ▼
Custom Hooks
(useMaterials)
   │
   ▼
UI Components

App
 ├─ MaterialGrid
 │   └─ MaterialCard
 │
 └─ MaterialModal
     ├─ view
     ├─ edit
     └─ create
```

Aquesta estructura permet:

- separar la comunicació amb l'API
- centralitzar la gestió d'estat
- mantenir els components enfocats a la UI

---

# Estratègia de desenvolupament

El projecte s'ha construït seguint una estratègia incremental:

1. Consum bàsic de l'API
2. Llistat de dades
3. Componentització de la UI
4. Implementació del CRUD
5. Validació de formularis
6. Millora progressiva de la interfície

Aquesta manera de treballar permet que els estudiants entenguin com evoluciona una aplicació real.

---

# Estructura simplificada del projecte

Aquest repositori conté únicament la build compilada:

```
.
├── dist/        # build estàtica generada amb Vite
└── README.md    # documentació del projecte
```

La carpeta `dist` conté fitxers estàtics HTML, CSS i JavaScript que poden servir-se amb qualsevol servidor web.

---

# Executar el projecte en local

Cal tenir instal·lat **Node.js**.

## Opció 1 – http-server

Instal·lar:

```bash
npm install -g http-server
```

Executar des de l'arrel del projecte:

```bash
http-server dist
```

L'aplicació estarà disponible aproximadament a:

```
http://127.0.0.1:8080
```

---

## Opció 2 – serve

Instal·lar:

```bash
npm install -g serve
```

Executar:

```bash
serve dist
```

---

# Requisits

Aquesta aplicació funciona com a **client d'una API REST**.

Per tant, per utilitzar totes les funcionalitats CRUD cal disposar d'un backend compatible.

Sense backend:

- la interfície es carregarà correctament
- algunes operacions poden retornar errors

---

# Context docent

Aquest projecte s'ha desenvolupat com a **exemple de referència** per mostrar als estudiants una possible estructura de frontend amb React.

L'objectiu és que els alumnes puguin:

- analitzar una aplicació funcional
- comparar-la amb els seus propis projectes
- entendre l'organització del codi en una aplicació real

---

# Tecnologies utilitzades

- React
- TypeScript
- Vite
- Bootstrap
- React Hook Form
- Zod
- Axios

---

# Nota

Aquesta versió del repositori conté únicament la **build final** de l'aplicació.

El codi font complet es pot utilitzar en un context docent per analitzar l'arquitectura del projecte i la manera de treballar amb un frontend modern.

