# Damian's POS Desktop

> Sistema de Punto de Venta de escritorio para papelería — construido con Electron, React y SQLite.

---

## Descripción General

**Damian's POS** es una aplicación de escritorio desarrollada para cubrir las operaciones diarias de una papelería: ventas, inventario, catálogo de productos y servicios, corte de caja y sincronización con la nube. Funciona completamente **sin conexión a internet** gracias a su base de datos local, y sincroniza datos con Supabase cuando hay conectividad disponible.

El sistema está orientado a la confiabilidad, la seguridad de acceso por roles y la experiencia del operador de caja.

---

## Tecnologías Principales

| Capa | Tecnología |
|---|---|
| Desktop | Electron 39 |
| Frontend | React 19 + TypeScript 5 |
| Estilos | CSS Modules |
| Base de datos local | SQLite via `better-sqlite3` |
| Sincronización en la nube | Supabase (PostgreSQL) |
| Autenticación | bcryptjs + Supabase Auth |
| Pagos | MercadoPago Point (terminales físicas) |
| Build | Vite 7 + electron-vite |
| Empaquetado | electron-builder (NSIS para Windows) |
| Testing | Vitest |

---

## Características Principales

- **Ventas con lector de código de barras** — escaneo automático de productos en caja
- **Múltiples métodos de pago** — efectivo, tarjeta, transferencia y MercadoPago Point
- **Catálogo de productos y servicios** — sincronizado desde la nube, editable localmente
- **Gestión de inventario** — entradas, ajustes, devoluciones y consumos de servicio
- **Corte de caja** — cierre de turno con resumen de ingresos y movimientos
- **Roles de usuario** — Admin, Supervisor y Cajero con permisos diferenciados
- **Modo offline-first** — opera sin internet; sincroniza al reconectarse
- **Recibos con código QR** — generados en tiempo real por venta
- **Diagnóstico de sincronización** — panel de estado de conexión y conflictos

---

## Arquitectura General

La aplicación sigue la arquitectura estándar de Electron con tres procesos aislados:

```
┌─────────────────────────────────────────────────────┐
│                  Proceso Principal                   │
│   SQLite · IPC Handlers · Supabase Admin Client     │
└────────────────────┬────────────────────────────────┘
                     │ ipcMain.handle()
┌────────────────────▼────────────────────────────────┐
│                   Preload Script                     │
│        contextBridge → window.pos.*                 │
└────────────────────┬────────────────────────────────┘
                     │ ipcRenderer.invoke()
┌────────────────────▼────────────────────────────────┐
│              Proceso Renderer (React)                │
│   Páginas · Componentes · Hooks · Repositorios      │
└─────────────────────────────────────────────────────┘
```

Ver detalles en [`docs/arquitectura.md`](docs/arquitectura.md) y los diagramas en [`diagrams/`](diagrams/).

---

## Módulos del Sistema

| Módulo | Descripción |
|---|---|
| Autenticación | Login local + remoto, gestión de sesión |
| Dashboard | Métricas del día, ventas recientes |
| Ventas (POS) | Caja con carrito, descuentos, cobro y recibo |
| Productos | Catálogo con precios, costo, SKU y código de barras |
| Servicios | Servicios con insumos asociados y consumo automático |
| Inventario | Movimientos de stock con trazabilidad |
| Usuarios | Alta y administración de operadores |
| Sincronización | Pull de catálogo desde Supabase, diagnóstico |
| Pagos (MercadoPago) | Integración con terminales Point físicas |

Ver descripción completa en [`docs/modulos.md`](docs/modulos.md).

---

## Estado del Proyecto

| Área | Estado |
|---|---|
| Ventas y caja | ✅ Completo |
| Gestión de productos | ✅ Completo |
| Gestión de inventario | ✅ Completo |
| Autenticación y roles | ✅ Completo |
| Sincronización (pull) | ✅ Completo |
| MercadoPago Point | ✅ Completo |
| Corte de caja | ✅ Completo |
| Push de ventas a nube | 🔄 En desarrollo |
| Resolución de conflictos | 🔄 En desarrollo |
| Suite de pruebas (80%+) | 🔄 En progreso |

---

## Capturas de Pantalla

> Las capturas se encuentran en la carpeta [`screenshots/`](screenshots/).  
> Consulta [`screenshots/README.md`](screenshots/README.md) para instrucciones de contribución.

---

## Documentación

| Documento | Contenido |
|---|---|
| [`docs/arquitectura.md`](docs/arquitectura.md) | Diseño de los tres procesos Electron y capas |
| [`docs/modulos.md`](docs/modulos.md) | Descripción funcional de cada módulo |
| [`docs/base-de-datos.md`](docs/base-de-datos.md) | Modelo de datos, estrategia SQLite + Supabase |
| [`docs/decisiones-tecnicas.md`](docs/decisiones-tecnicas.md) | ADRs y razonamiento detrás de las elecciones |
| [`docs/roadmap.md`](docs/roadmap.md) | Funcionalidades planeadas |
| [`diagrams/arquitectura-general.md`](diagrams/arquitectura-general.md) | Diagrama Mermaid de la arquitectura |
| [`diagrams/flujo-ipc.md`](diagrams/flujo-ipc.md) | Diagrama del flujo de comunicación IPC |
| [`diagrams/modelo-datos.md`](diagrams/modelo-datos.md) | Diagrama entidad-relación simplificado |

---

## Roadmap

Ver [`docs/roadmap.md`](docs/roadmap.md) para el detalle completo de las próximas versiones.

---

## Nota sobre el Código Fuente

> **El repositorio principal de este proyecto es privado.**  
> Este repositorio de showcase existe para documentar la arquitectura, las decisiones técnicas y el estado del proyecto de forma pública, sin exponer código propietario, credenciales ni lógica de negocio sensible.

---

*Desarrollado para Papelería Damián · 2024–2025*
