# Changelog

Todos los cambios notables de este proyecto se documentan aquí.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es/1.0.0/) y el proyecto sigue [Semantic Versioning](https://semver.org/lang/es/).

---

## [2.2.1] — 2025

### Added
- Integración completa con **MercadoPago Point**: registro de terminales físicas, creación, consulta y cancelación de intentos de pago
- Soporte para múltiples terminales con terminal activa por sesión
- Re-sincronización de terminales desde la cuenta de MercadoPago

### Changed
- Actualización de versión de app para distribución en producción
- Mejoras en la configuración de almacenamiento y paths de datos del usuario

---

## [2.2.0] — 2025

### Added
- Módulo completo de **inventario** con trazabilidad de movimientos
- Tipos de movimiento: `PURCHASE`, `ADJUSTMENT`, `RETURN`, `OPENING_STOCK`, `MANUAL`
- Consumo automático de insumos al registrar ventas de servicios (`SERVICE_CONSUMPTION`)
- Panel de diagnóstico de sincronización con estado de conexión y conflictos
- Soporte de snapshots en `SaleItem` e `InventoryMovement` para historial inmutable

### Changed
- Montos monetarios migrados a **centavos enteros** en toda la base de datos
- Relaciones de base de datos actualizadas a `ON DELETE SET NULL` para preservar historial
- Proceso de sincronización optimizado con procesamiento por lotes (`batch processing`)

### Fixed
- Corrección en el cálculo de totales con descuentos aplicados
- Normalización de `itemType` a `PRODUCT` / `SERVICE` en toda la app

---

## [1.2.0] — 2024–2025

### Added
- Sistema de **roles y permisos**: `ADMIN`, `SUPERVISOR`, `CASHIER`
- Autorización de supervisor mediante PIN para operaciones sensibles (descuentos, anulaciones)
- Módulo de **usuarios**: alta, edición y desactivación de operadores
- **Corte de caja**: cierre de turno con resumen por método de pago
- Movimientos de efectivo: apertura, retiros y depósitos manuales
- Módulo de **servicios** con insumos asociados
- Sincronización pull desde Supabase cada 6 horas (auto-sync en background)

### Changed
- Arquitectura IPC refactorizada en dominios independientes (`*.ipc.ts` + `*.core.ts`)
- Preload migrado a exposición total vía `contextBridge` (sin acceso directo a Node desde el renderer)

---

## [1.0.0] — 2024

### Added
- Aplicación de escritorio base con **Electron + React 19 + TypeScript**
- Base de datos local **SQLite** con modo WAL y migraciones automáticas
- **Login** con autenticación local (bcrypt) y remota (Supabase)
- Módulo de **ventas (POS)**: carrito, búsqueda de productos, cálculo de cambio
- Soporte para **lector de código de barras** (captura global HID)
- **Recibos digitales** con código QR por venta
- Métodos de pago: efectivo, tarjeta, transferencia
- Módulo de **productos**: lista, creación, edición y desactivación
- Catálogo sincronizado desde **Supabase** (categorías y productos)
- **Dashboard** con métricas del día (ventas totales, transacciones recientes)
- Empaquetado como instalador NSIS para Windows
- Branding personalizado para Papelería Damián

---

*Para el roadmap de próximas versiones, ver [`docs/roadmap.md`](docs/roadmap.md).*
