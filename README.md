# SIMEVAC — Front End (Estructura Inicial · Asignación III)

**Proyecto:** Sistema Inteligente de Monitoreo de Evaluaciones Académicas (SIMEVAC) — UAPA  
**Equipo:** Frontend · **Puesto responsable:** `FE-4` · **Líder:** `FE-1` (Alan Edberg Cabrera Gómez)  
**Stack propuesto:** React + Vite + TypeScript *(sujeto a nota de compatibilidad de `BE-2`)*

> **Alcance de la Asignación III:** Esta carpeta contiene únicamente la **estructura inicial base** del proyecto Front End, lista para iniciar el desarrollo en la siguiente asignación. No incluye pantallas funcionales programadas, autenticación ni consumo de API.

## Estructura de carpetas

```text
frontend/
├── public/                  # Recursos públicos estáticos
├── src/
│   ├── assets/              # Logotipos e identidad visual (SIMEVAC)
│   ├── components/          # Componentes reutilizables de interfaz
│   ├── pages/               # Las 4 pantallas principales del primer incremento
│   │   ├── login/           # Inicio de sesión (RF-03)
│   │   ├── dashboard/       # Panel principal (RF-32)
│   │   ├── evaluaciones/    # Gestión de evaluaciones (RF-05)
│   │   └── sesiones/        # Seguimiento de sesiones e incidencias (RF-07, RF-09, RF-14)
│   ├── routes/              # Definición de rutas y control por rol (RF-02)
│   ├── services/            # Cliente HTTP hacia la API REST de Backend
│   ├── types/               # Contratos y tipos TypeScript (Actores, SES, Eventos)
│   ├── App.tsx              # Componente raíz base
│   ├── index.css            # Estilos base
│   ├── main.tsx             # Punto de entrada
│   └── vite-env.d.ts        # Tipos de entorno de Vite
├── .env.example             # Plantilla de variables de entorno (sin credenciales)
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

## Comandos previstos (siguiente asignación)

```bash
npm install
npm run dev
npm run build
```
