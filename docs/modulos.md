# Módulos del Sistema

## Resumen de Módulos

El sistema está organizado en dominios funcionales independientes. Cada dominio tiene su propio handler IPC en el proceso principal, su representación en el preload y su página o sección de UI en el renderer.

---

## Autenticación

**IPC domain:** `auth`

Gestiona el ciclo completo de sesión de usuario.

- Login con credenciales locales (hash bcrypt en SQLite)
- Verificación de sesión al arrancar la app
- Logout con limpieza de sesión en memoria
- Autorización de supervisor mediante PIN separado para operaciones sensibles
- Roles soportados: `ADMIN`, `SUPERVISOR`, `CASHIER`

**Acceso por rol:**

| Módulo | ADMIN | SUPERVISOR | CASHIER |
|--------|:-----:|:----------:|:-------:|
| Dashboard | ✅ | ✅ | ❌ |
| Ventas | ✅ | ✅ | ✅ |
| Productos | ✅ | ✅ | ❌ |
| Inventario | ✅ | ✅ | ❌ |
| Usuarios | ✅ | ✅ | ❌ |

---

## Dashboard

**IPC domain:** `dashboard`

Panel de inicio con métricas del día actual.

- Total de ventas del día (monto e cantidad de transacciones)
- Ventas recientes con detalle de items
- Saludo contextual con fecha y hora
- Acceso rápido al módulo de ventas

---

## Ventas (POS)

**IPC domain:** `sales`

Módulo central de punto de venta.

- **Búsqueda de productos** por nombre, SKU o código de barras
- **Lector de código de barras** integrado (captura global de teclado para escáneres HID)
- **Carrito de compras** con edición de cantidades y descuentos por línea
- **Métodos de pago:** efectivo (con cálculo de cambio), tarjeta, transferencia bancaria y MercadoPago Point
- **Recibo digital** con detalle de items, totales, impuestos y código QR
- **Corte de caja** — cierre de turno con resumen de ingresos por método de pago y movimientos de efectivo
- Autorización de supervisor requerida para aplicar descuentos o anular ventas

---

## Productos

**IPC domain:** `products`

Administración del catálogo de productos.

- Lista paginada y filtrable de productos
- Creación, edición y desactivación de productos
- Campos: nombre, SKU, código de barras, precio de venta, costo, categoría, imagen, impuesto, margen de ganancia
- Todos los montos se almacenan en **centavos enteros** (sin decimales flotantes)
- El catálogo se sincroniza desde Supabase; los cambios locales se propagan en la siguiente versión push

---

## Servicios

**IPC domain:** `services`

Catálogo de servicios (no-inventariables) que pueden venderse junto con productos.

- Servicios con código, nombre, precio, costo e impuesto
- Cada servicio puede tener **insumos asociados** (productos que se consumen al vender el servicio)
- El consumo de insumos genera movimientos de inventario automáticamente (`SERVICE_CONSUMPTION`)

---

## Inventario

**IPC domain:** `inventory`

Trazabilidad completa de los movimientos de stock.

- Vista de inventario actual por producto (stock, costo, valor total)
- Registro de movimientos con tipo, cantidad, costo y notas
- **Tipos de movimiento:**
  - `PURCHASE` — entrada por compra a proveedor
  - `ADJUSTMENT` — corrección manual de stock
  - `RETURN` — devolución de mercancía
  - `SALE` — descuento automático al registrar una venta
  - `SALE_CANCEL` — reposición automática al cancelar una venta
  - `SERVICE_CONSUMPTION` — consumo de insumos al prestar un servicio
  - `OPENING_STOCK` — inventario inicial
  - `MANUAL` — movimiento genérico
- Estadísticas de valor total del inventario y productos con bajo stock
- Gráfica de movimientos por período

---

## Usuarios

**IPC domain:** `users`

Gestión de operadores del sistema (solo accesible para Admin y Supervisor).

- Lista de usuarios con rol y estado activo/inactivo
- Creación de nuevos usuarios con asignación de rol y contraseña
- Edición de datos y contraseña de usuarios existentes
- Desactivación de usuarios (soft delete)

---

## Sincronización

**IPC domain:** `sync`

Mantiene el catálogo local actualizado desde Supabase.

- `pullAll()` — descarga categorías, productos y servicios desde la nube y reemplaza la copia local
- Se ejecuta automáticamente al arrancar la app y cada 6 horas
- Panel de diagnóstico con estado de la última sincronización y posibles conflictos
- `pushPending()` — en desarrollo; sincronizará ventas y movimientos hacia la nube

---

## Pagos — MercadoPago Point

**IPC domain:** `mp`

Integración con terminales físicas MercadoPago Point.

- Registro y gestión de terminales por número de serie
- Creación y cancelación de intentos de pago
- Consulta del estado de un pago en curso
- Soporte para múltiples terminales con una activa por sesión
- Re-sincronización de terminales desde la cuenta de MercadoPago

---

## Ver También

- [Arquitectura del sistema](arquitectura.md)
- [Modelo de datos](base-de-datos.md)
- [Diagrama de flujo IPC](../diagrams/flujo-ipc.md)
