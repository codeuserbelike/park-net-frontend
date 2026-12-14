# Park-Net Frontend

[![CI](https://github.com/codeuserbelike/park-net-frontend/actions/workflows/ci.yml/badge.svg)](https://github.com/codeuserbelike/park-net-frontend/actions/workflows/ci.yml)

Aplicación web desarrollada con **Vue 3**, **Vite**, **Pinia** y **Tailwind CSS** para la gestión de parqueaderos y sorteos en conjuntos residenciales (propiedad horizontal), conectada con la API REST de [park-net-backend](https://github.com/codeuserbelike/park-net-backend).

## Características principales

- **Autenticación y sesión persistente:** inicio de sesión integrado con el backend JWT y manejo de estado global con **Pinia** + `pinia-plugin-persistedstate` (`src/store/authStore.js`).
- **Panel de Administrador (`AdminView`):**
  - Gestión de cuentas y residentes (`TableAccount`, `Accounts.vue`).
  - Revisión y aprobación/rechazo de solicitudes de parqueadero (`TableRequest`, `InfoRequestAdmin.vue`).
  - Ejecución y consulta de sorteos de parqueaderos por periodo (`Lottery.vue`, `TableLottery`).
- **Panel de Residente (`UserView`):**
  - Consulta de información personal y zona de parqueadero asignada (`PersonalInfo.vue`, `ParkingZone.vue`).
  - Creación y seguimiento de solicitudes (`Request.vue`, `RequestPopup.vue`).
- **Notificaciones y UX:** alertas interactivas con `vue3-toastify`, modales de confirmación reutilizables y estilos responsivos con **Tailwind CSS v4**.

## Arquitectura

```mermaid
flowchart LR
    U[Usuario / Admin] --> V[Vistas Vue 3 + Vue Router]
    V --> P[Pinia Auth Store]
    V --> API[Clientes API: admin.js / user.js]
    API -->|HTTP + JWT| BE[park-net-backend FastAPI]
```

## Stack tecnológico

- **Framework:** Vue 3 (`^3.5`), Vue Router 4, Vite 6
- **Estado:** Pinia 3 + `pinia-plugin-persistedstate`
- **Estilos y UI:** Tailwind CSS 4 (`@tailwindcss/vite`), `vue3-toastify`
- **Calidad de código:** ESLint, Oxlint y Prettier
- **Backend relacionado:** [park-net-backend](https://github.com/codeuserbelike/park-net-backend) (Python + FastAPI + MongoDB)

## Cómo ejecutarlo localmente

### 1. Clonar e instalar dependencias

```bash
git clone https://github.com/codeuserbelike/park-net-frontend.git
cd park-net-frontend
npm install
```

### 2. Iniciar en modo desarrollo

```bash
npm run dev
```

### 3. Compilar para producción y revisar estilo

```bash
npm run build
npm run lint
```

## Estructura del proyecto

```text
park-net-frontend/
├── src/
│   ├── api/             # Consumo de endpoints (admin.js, user.js)
│   ├── components/      # Tablas, popups, inputs, botones, iconos y secciones por rol
│   ├── router/          # Configuración de rutas (Login, Admin, User)
│   ├── store/           # Estado de autenticación con Pinia (authStore.js)
│   ├── views/           # Vistas principales: LoginView, AdminView, UserView
│   ├── App.vue
│   └── main.js
├── package.json
└── vite.config.js
```

