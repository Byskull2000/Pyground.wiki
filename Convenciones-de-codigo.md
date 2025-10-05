# PyGround - Plataforma Educativa de Python

## 📂 Estructura del Proyecto
El proyecto sigue una arquitectura **monorepo** con separación clara entre **backend** y **frontend**.

```
/project-root
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   └── user.controller.ts
│   │   ├── services/
│   │   │   └── user.service.ts
│   │   ├── repositories/
│   │   │   └── user.repository.ts
│   │   ├── routes/
│   │   │   ├── auth.ts
│   │   │   └── user.routes.ts
│   │   ├── types/
│   │   │   └── user.types.ts
│   │   ├── middlewares/
│   │   │   └── authMiddleware.ts
│   │   ├── utils/
│   │   ├── config/
│   │   │   └── passport.ts
│   │   └── server.ts
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── migrations/
│   ├── .env
│   └── package.json
│
├── frontend/
│   ├── app/
│   │   ├── page.tsx                
│   │   ├── layout.tsx           
│   │   ├── globals.css
│   │   ├── login/
│   │   │   └── page.tsx         
│   │   ├── auth/
│   │   │   └── callback/
│   │   │       └── page.tsx       
│   │   └── dashboard/
│   │       └── page.tsx           
│   ├── src/
│   │   ├── components/
│   │   │   ├── ProtectedRoute.tsx   
│   │   │   └── ui/               
│   │   ├── contexts/
│   │   │   └── AuthContext.tsx      
│   │   ├── features/
│   │   │   ├── courses/
│   │   │   │   ├── CoursesPage.tsx
│   │   │   │   ├── hooks/
│   │   │   │   │   └── useCourses.ts
│   │   │   │   ├── services/
│   │   │   │   │   └── courses.service.ts
│   │   │   │   └── types.ts
│   │   │   ├── laboratories/
│   │   │   └── topics/
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── lib/
│   │   │   └── api.ts             
│   │   └── utils/
│   │       └── helpers.ts
│   ├── public/
│   ├── .env.local
│   ├── next.config.js
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── package.json
│
├── docs/
├── .eslintrc.js
├── .prettierrc
├── tsconfig.json
├── package.json
└── README.md
```

---

## 🔤 Nomenclatura

### General
- **Variables, funciones y métodos:** `camelCase`
- **Archivos y carpetas:** `kebab-case`
- **Componentes React/Next.js:** `PascalCase`
- **Constantes y enums:** `UPPER_CASE`
- **Lenguaje empleado:** Predominantemente `inglés`, `español` en clases y atributos definidos (fidelidad al modelo de base de datos)

### Next.js Específico
- **Páginas (App Router):** `page.tsx`
- **Layouts:** `layout.tsx`
- **Loading states:** `loading.tsx`
- **Error boundaries:** `error.tsx`
- **Route groups:** `(auth)/`, `(dashboard)/`

---

## 🗄️ Prisma
- **Tablas Prisma:** `snake_case` → `user_roles`, `inscripciones`
- **Modelos Prisma:** `PascalCase` → `UserRole`, `Inscripcion`
- **Relaciones:** definidas explícitamente con `@relation`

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
- **Types:** formatos de entrada/salida.
- **Routes:** mapeo de rutas para consumo de servicios

**Ejemplo flujo:**  
`auth.routes.ts → auth.controller.ts → auth.service.ts → user.repository.ts → Prisma`

### Middlewares
- `authMiddleware` (JWT)
- `errorHandler`
- `validateRequest`

### Validación
- Entrada validada vía `zod` o `express-validator` en DTOs.

### Autenticación
- **OAuth 2.0** con Google (Passport.js)
- **JWT** para sesiones
- Tokens almacenados en `localStorage` (frontend)

---

## 🎨 Frontend (Next.js)

### Principios
- **Server Components por defecto** para mejor performance
- **Client Components** solo cuando sea necesario (`'use client'`)
- Uso de **React Server Actions** para mutaciones
- **Suspense boundaries** para loading states
- Composición y reutilización de componentes

### Context API
- **AuthContext** para gestión de autenticación global
- Proveedores en `app/layout.tsx`
- Hooks personalizados para acceder a contextos (`useAuth`)

### Routing
- **App Router**
- Rutas protegidas con `ProtectedRoute` component
- Grupos de rutas con `(auth)`, `(dashboard)`

### Estilos
- **Tailwind CSS** como framework principal
- Componentes con clases reutilizables

---

## 🔗 API y Comunicación

Las APIs siguen principios **RESTful** con endpoints semánticos:

```
GET    /api/v1/usuarios/:id
```

### Respuestas JSON

**Éxito:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "email": "usuario@ejemplo.com",
    "nombre": "Juan"
  },
  "error": null
}
```

**Error:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "AUTH_FAILED",
    "message": "Token inválido",
    "details": {}
  }
}
```
---

## 🛢️ Base de Datos

- ORM principal: **Prisma**.
- Migraciones versionadas en `prisma/migrations/`.
- Seeds incluidos para datos iniciales (admin user, roles).
- Convenciones:
  - Modelos → `PascalCase` (`Usuario`, `Curso`, `Laboratorio`)
  - Tablas → `snake_case` (`usuarios`, `cursos`, `laboratorios`)
  - Tablas de relación → `tabla1_tabla2` (`usuario_roles`, `curso_inscripciones`)
---

## 🖊️ Estilo de Código

- **ESLint** + **Prettier** para consistencia.
- Configuración estricta, priorizando legibilidad y mantenibilidad.
---

## 🌱 Git y Versionado

Se usa **Conventional Commits** y una estrategia de **GitFlow simplificado**.

### Commits
- `feat`: nueva funcionalidad
  ```
  feat(auth): add Google OAuth integration
  ```
- `fix`: corrección
  ```
  fix(dashboard): resolve user data loading issue
  ```
- `docs`: documentación
- `style`: formato, punto y coma faltantes, etc.
- `refactor`: refactorización sin cambiar funcionalidad
- `test`: añadir o modificar tests
- `chore`: tareas de mantenimiento

### Ramas
- `main` → producción
- `develop` → integración
- `feature/*` → desarrollo de features

### Versionado
Semántico (ej: `1.2.0`)
- **MAJOR**: cambios incompatibles
- **MINOR**: nuevas funcionalidades compatibles
- **PATCH**: correcciones de bugs

---

## 📝 Comentarios y Documentación

- Documentación concisa y al punto.
- Comentarios inline → solo cuando el código no sea autoexplicativo.
- Documentación API → **Postman collections** o **Swagger/OpenAPI**.
- README actualizado con instrucciones de instalación y configuración.