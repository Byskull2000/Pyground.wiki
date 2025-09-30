## 📂 Estructura del Proyecto

El proyecto seguirá una arquitectura **monorepo** con separación clara entre **backend** y **frontend**.

```
/project-root
├── backend/
│ ├── src/
│ │ ├── controllers/
│ │ │ └── user.controller.ts
│ │ ├── services/
│ │ │ └── user.service.ts
│ │ ├── repositories/
│ │ │ └── user.repository.ts
│ │ ├── routes/
│ │ │ └── user.routes.ts
│ │ ├── types/
│ │ │ └── user.types.ts
│ │ ├── middlewares/
│ │ ├── utils/
│ │ ├── config/
│ │ └── server.ts
│ ├── prisma/
│ │ ├── schema.prisma
│ │ └── migrations/
│ └── package.json
├── frontend/
│ ├── src/
│ │ ├── components/
│ │ │ └── templates/
│ │ ├── features/
│ │ │ └── user/
│ │ │ ├── UserPage.tsx
│ │ │ ├── hooks/
│ │ │ ├── services/
│ │ │ └── types.ts
│ │ ├── store/
│ │ ├── hooks/
│ │ └── utils/
│ └── package.json
├── docs/
├── .eslintrc.js
├── .prettierrc
├── tsconfig.json
├── package.json
└── README.md

```

---

## 🔤 Nomenclatura

- **Variables, funciones y métodos:** `camelCase`
- **Archivos y carpetas:** `kebab-case` → `user-service.ts`, `user-controller.ts`
- **Componentes React:** `PascalCase` → `UserCard.tsx`
- **Constantes y enums:** `UPPER_CASE` → `DEFAULT_PAGE_SIZE`
- **Lenguaje empleado:** Predominantemente `ingles`, `español` en clases y atributos definidos (fidelidad al modelo)

---

## 🗄️ Prisma

- **Tablas Prisma:** `snake_case` → `user_roles`
- **Modelos Prisma:** `PascalCase` → `UserRole`

---

## 📘 TypeScript

La configuración de TypeScript priorizará **strict mode** para máxima seguridad de tipos.

- Se prefieren **interfaces** sobre `types` para objetos.
- Nomenclatura descriptiva para tipos personalizados.
- Manejo de tipos opcionales y `nullable`.

---

## ⚙️ Backend (Node.js + Express + Prisma)

Arquitectura en capas con separación clara entre responsabilidades:

- **Controller:** recibe request/response (sin lógica de negocio).
- **Service:** lógica de negocio.
- **Repository:** acceso a base de datos vía Prisma.
- **DTOs:** contrato de entrada/salida.

**Ejemplo flujo:**  
`pedido-routes.ts → pedido-controller.ts → pedido-service.ts → pedido-repository.ts → Prisma`

### Middlewares

- `authMiddleware` (JWT/Sessions)

### Validación

- Entrada validada vía `zod` o `express-validator` en DTOs.

---

## 🎨 Frontend (React)

- Principios de **composición** y **reutilización**.
- Uso de **hooks funcionales** sobre componentes de clase.
- Separación clara entre lógica de negocio y presentación.

---

## 🔗 API y Comunicación

Las APIs seguirán principios **RESTful** con endpoints semánticos:

**/api/v1/usuarios/:id**

### Respuestas JSON

```json
{
  "success": true,
  "data": {
    "id": 1,
    "status": true
  },
  "error": null
}
```

- **Errores uniformes** → código, mensaje y detalles.

---

## 🛢️ Base de Datos

- ORM principal: **Prisma**.

- Migraciones versionadas en `prisma/migrations/`.

- Seeds incluidos para datos iniciales (ej: admin user, roles).

- Convenciones:

  - Modelos → `PascalCase` (User, Pedido)

  - Tablas → `snake_case` plural (users, pedidos)

---

## 🖊️ Estilo de Código

- **ESLint** para consistencia.

- Configuración estricta, priorizando legibilidad y mantenibilidad.

---

## 🌱 Git y Versionado

Se usará **Conventional Commits** y una estrategia de **GitFlow simplificado**.

- **Commits**:

  - `feat`: nueva funcionalidad

  - `fix`: corrección

- **Ramas:**

  - `main` → producción

  - `develop` → integración

  - `feature/*` → desarrollo de features

- **Versionado**: semántico (ej: `1.2.0`)

---

## 📝 Comentarios y Documentación

- Documentación concisa.

- Comentarios inline → solo cuando el código no sea autoexplicativo.

- Documentación API → **Postman collections**.