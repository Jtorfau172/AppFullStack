<div align="center">

# 🚘 AppFullStack: Panel de Concesionario

**Aplicación web full stack para gestionar los coches, los clientes y las ventas de un concesionario.**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

</div>

---

## 📋 Descripción

Proyecto en equipo de 2º DAM. Tiene un **frontend en React**, una **API REST en Express** con **MongoDB** (Mongoose) y una infraestructura con **Docker Compose**. Hemos trabajado con ramas y *pull requests* en GitHub.

## ✨ Funcionalidades

- 🚗 **Coches:** alta, listado, edición y borrado, con buscador por filtros
- 👤 **Clientes:** registro y gestión
- 💶 **Ventas:** registro de una venta (cliente, coche, precio y método de pago) e historial
- 🏢 **Concesionario:** si no existe ninguno, al arrancar la API se crea uno por defecto
- ✅ **Tests de integración** de la API con Jest y Supertest

## 🏗️ Arquitectura

```mermaid
flowchart LR
    U([Usuario]) --> F[Frontend<br/>React + Vite + Tailwind]
    F -- HTTP / JSON --> A[API REST<br/>Express :3000]
    A -- Mongoose --> D[(MongoDB :27017)]
    subgraph Docker Compose
        A
        D
    end
```

```
AppFullStack/
├── backend/
│   ├── src/
│   │   ├── app.js            → servidor Express y rutas
│   │   ├── config/db.js      → conexión a MongoDB
│   │   ├── models/           → Coche, Cliente, Venta, Concesionario
│   │   ├── controllers/      → lógica de cada recurso
│   │   └── routes/           → endpoints /api/...
│   ├── tests/api.test.js     → tests de la API
│   └── Dockerfile
├── frontend/
│   └── src/
│       ├── components/       → formularios, listado, buscador, ventas
│       └── services/api.js   → cliente Axios
├── docker-compose.yml
└── .env.example
```

## 🔌 Endpoints de la API

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/coches` | Lista los coches |
| `GET` | `/api/coches/search` | Busca coches por filtros |
| `GET` · `PUT` · `DELETE` | `/api/coches/:id` | Consulta, edita o borra un coche |
| `POST` | `/api/coches` | Crea un coche |
| `GET` · `POST` | `/api/clientes` | Lista o crea clientes |
| `GET` · `PUT` · `DELETE` | `/api/clientes/:id` | Consulta, edita o borra un cliente |
| `POST` | `/api/ventas` | Registra una venta |
| `GET` | `/api/ventas/historial` | Historial de ventas |
| `GET` · `DELETE` | `/api/ventas/:id` | Consulta o borra una venta |
| `GET` | `/api/concesionarios` | Lista los concesionarios |

## ▶️ Cómo ejecutarlo

**Requisitos:** Docker y Node.js 20 o superior.

```bash
git clone https://github.com/Jtorfau172/AppFullStack.git
cd AppFullStack

# 1. Variables de entorno
cp .env.example .env        # y cambia la contraseña

# 2. Base de datos y API
docker compose up -d --build

# 3. Frontend
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

### Tests

Con MongoDB levantado (`docker compose up -d db`):

```bash
cd backend
npm install
npm test
```

## 👥 Equipo

Proyecto hecho en equipo en 2º DAM:

- [@Jtorfau172](https://github.com/Jtorfau172) (José Alberto Toro)
- [@DanielGS11](https://github.com/DanielGS11)
- anibaL

Parte de una plantilla base proporcionada en clase.
