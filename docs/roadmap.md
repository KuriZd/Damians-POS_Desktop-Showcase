# Roadmap

## Estado Actual — v2.2.x

La versión actual cubre el ciclo completo de ventas presenciales, gestión de catálogo, inventario, corte de caja y pagos con MercadoPago Point. La sincronización funciona en modo pull (la nube actualiza el local).

---

## Próximas Versiones

### v2.3 — Sincronización Bidireccional

**Objetivo:** Enviar ventas, movimientos de inventario y cortes de caja a Supabase para consolidar reportes multi-sucursal.

- [ ] Implementar `pushPending()` para ventas y movimientos
- [ ] Resolución de conflictos (política last-write-wins configurable)
- [ ] Cola de operaciones pendientes con reintentos automáticos
- [ ] Indicador visual de estado de sincronización en tiempo real
- [ ] Historial de sincronizaciones con log de errores

---

### v2.4 — Reportes y Analítica

**Objetivo:** Panel de reportes para el dueño del negocio con datos históricos.

- [ ] Reporte de ventas por período (día, semana, mes)
- [ ] Reporte de rentabilidad por producto y categoría
- [ ] Reporte de inventario con valoración de stock
- [ ] Exportación a CSV/Excel
- [ ] Gráficas de tendencias de venta
- [ ] Integración con `vw_ItemSalesAudit` de Supabase

---

### v2.5 — Corte de Caja Completo

**Objetivo:** Completar el flujo de corte de caja con soporte para múltiples cajeros.

- [ ] Apertura de caja con fondo inicial
- [ ] Registro de retiros y depósitos durante el turno
- [ ] Corte por cajero individual
- [ ] Resumen imprimible del turno
- [ ] Historial de cortes anteriores
- [ ] Cuadre de efectivo con diferencia real vs. esperada

---

### v3.0 — Multi-Sucursal

**Objetivo:** Soportar varias tiendas con catálogo compartido y reportes consolidados.

- [ ] Gestión de sucursales en Supabase
- [ ] Catálogo maestro compartido con sobrescrituras por sucursal
- [ ] Dashboard consolidado multi-sucursal
- [ ] Transferencias de inventario entre sucursales
- [ ] Roles y permisos por sucursal

---

### Mejoras Continuas

Estas mejoras están planeadas sin versión asignada:

- **Suite de pruebas completa** — cobertura al 80%+ con Vitest (unit + integration)
- **Pruebas E2E** — flujos críticos con Playwright
- **Auto-actualización** — `electron-updater` para distribución silenciosa de updates
- **Impresión de tickets** — integración con impresoras térmicas (ESC/POS)
- **Backup automático** — copia de la base de datos local en horario configurable
- **Modo de pantalla dividida** — display de cliente mientras el cajero opera
- **Gestión de proveedores** — registro de proveedores y órdenes de compra
- **Códigos de barras personalizados** — generación e impresión de etiquetas

---

## Ítems Descartados

| Ítem | Razón |
|---|---|
| App móvil complementaria | Fuera del alcance del proyecto actual |
| Integración con contabilidad (SAT/CFDI) | Requiere certificados fiscales; evaluado para v3.x |
| PWA / versión web | El requisito offline-first y el acceso a hardware requieren Electron |

---

## Ver También

- [Estado del proyecto en README](../README.md#estado-del-proyecto)
- [Decisiones técnicas](decisiones-tecnicas.md)
- [CHANGELOG](../CHANGELOG.md)
