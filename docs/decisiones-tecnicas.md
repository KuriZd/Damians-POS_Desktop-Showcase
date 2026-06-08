# Decisiones Técnicas

Este documento recoge las decisiones arquitectónicas relevantes (ADRs simplificados) tomadas durante el desarrollo del sistema.

---

## ADR-001 — Electron como plataforma de escritorio

**Decisión:** Usar Electron en lugar de una aplicación web o nativa.

**Contexto:** El negocio requiere operación offline completa, acceso a hardware (impresora de tickets, lector de códigos de barras) y distribución controlada en Windows.

**Consecuencias positivas:**
- Acceso completo al sistema de archivos y puertos del sistema operativo
- Base de código compartida (TypeScript/React) entre proceso principal y UI
- Empaquetado como instalador NSIS con auto-actualización futura

**Consecuencias negativas:**
- Mayor tamaño de instalador respecto a una app nativa
- Gestión más compleja del ciclo de vida de procesos

---

## ADR-002 — SQLite como base de datos primaria (offline-first)

**Decisión:** Toda la operación transaccional ocurre en SQLite local; Supabase es secundario.

**Contexto:** La papelería puede operar con internet inestable o sin conexión. La caja no puede depender de disponibilidad de red.

**Consecuencias positivas:**
- Ventas e inventario funcionan sin internet
- Consultas locales en microsegundos (sin latencia de red)
- Sin costos variables por volumen de lecturas/escrituras

**Consecuencias negativas:**
- El catálogo maestro vive en la nube; sin internet no se pueden incorporar nuevos productos hasta la siguiente sincronización
- La lógica de push y resolución de conflictos es más compleja

---

## ADR-003 — Montos en centavos enteros (no floats)

**Decisión:** Todos los precios, costos, impuestos y totales se almacenan como enteros (`INTEGER` en SQLite, `int4` en PostgreSQL) representando centavos.

**Contexto:** Los cálculos financieros con `FLOAT` o `DOUBLE` acumulan errores de redondeo. En un POS esto puede generar descuadres en el corte de caja.

**Consecuencias positivas:**
- Aritmética exacta en todos los cálculos
- Sin errores de redondeo acumulativo
- Consistente entre SQLite, PostgreSQL y JavaScript

**Consecuencias negativas:**
- La capa de presentación debe dividir entre 100 para mostrar pesos
- Requiere convención documentada para nuevos desarrolladores

---

## ADR-004 — Snapshots en SaleItem e InventoryMovement

**Decisión:** Al registrar una venta o movimiento, se copian los datos actuales del catálogo (nombre, código, costo, impuesto) en el registro de la transacción.

**Contexto:** Los precios y nombres de productos cambian. Sin snapshots, los reportes históricos se alterarían retroactivamente.

**Consecuencias positivas:**
- Historial de ventas completamente estable e inmutable
- Auditoría posible incluso tras eliminar un producto del catálogo
- Sin necesidad de JOINs para reportes históricos

**Consecuencias negativas:**
- Mayor uso de almacenamiento en disco
- Los snapshots deben ser calculados correctamente al momento de la inserción

---

## ADR-005 — Contexto aislado (contextIsolation) en Electron

**Decisión:** `contextIsolation: true`, `nodeIntegration: false`, exposición exclusivamente vía `contextBridge`.

**Contexto:** Electron permite deshabilitar estas protecciones para simplificar el desarrollo, pero hacerlo expone la app a ataques de inyección de código si el renderer carga contenido externo.

**Consecuencias positivas:**
- El renderer no puede acceder a Node.js ni al sistema de archivos directamente
- Cualquier ataque XSS en el renderer no puede escalar al sistema operativo
- Superficie de API controlada y tipada

**Consecuencias negativas:**
- Toda la comunicación debe pasar por el preload y los handlers IPC
- Ligeramente más código boilerplate para exponer nuevas funciones

---

## ADR-006 — React 19 sin gestor de estado global

**Decisión:** No usar Redux, Zustand ni Context API global. El estado se gestiona con hooks locales y `localStorage` para persistencia ligera.

**Contexto:** La app es un SPA con flujos bien definidos. La mayoría del estado es local a cada página (carrito de ventas, filtros de inventario).

**Consecuencias positivas:**
- Código más simple y predecible
- Sin dependencias adicionales de gestión de estado
- Fácil de razonar sobre el origen de cada cambio

**Consecuencias negativas:**
- Compartir estado entre módulos no relacionados requiere `prop drilling` o subir el estado
- No hay devtools de estado globales para depuración

---

## ADR-007 — better-sqlite3 sobre node-sqlite3

**Decisión:** Usar `better-sqlite3` (API síncrona) en lugar de `node-sqlite3` (API async/callback).

**Contexto:** Las operaciones de base de datos en el proceso principal de Electron no bloquean el renderer. La API síncrona simplifica el código de los handlers IPC y elimina la necesidad de callbacks o promesas innecesarias.

**Consecuencias positivas:**
- Código de acceso a datos más limpio y legible
- Sin riesgo de condiciones de carrera en escrituras concurrentes
- Transacciones SQLite nativas y simples

**Consecuencias negativas:**
- Requiere rebuild nativo al cambiar versión de Node/Electron (`npm run rebuild:native`)
- No apto para uso en renderer o workers (solo proceso principal)

---

## ADR-008 — CSS Modules sobre Tailwind u otras soluciones

**Decisión:** Usar CSS Modules estándar para todos los estilos de componentes.

**Contexto:** La app tiene un diseño personalizado para hardware de POS (pantallas táctiles, resoluciones específicas). Tailwind añadiría sobrecarga de clases utilitarias para un diseño tan específico.

**Consecuencias positivas:**
- Estilos completamente scoped por componente (sin colisiones)
- CSS estándar sin abstracciones adicionales
- Tamaño de bundle más controlado

**Consecuencias negativas:**
- Más archivos `.module.css` que mantener
- Sin utilidades de diseño rápido

---

## Ver También

- [Arquitectura del sistema](arquitectura.md)
- [Base de datos](base-de-datos.md)
- [Roadmap](roadmap.md)
