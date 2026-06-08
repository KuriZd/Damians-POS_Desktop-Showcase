# Base de Datos

## Estrategia Dual

El sistema utiliza dos bases de datos con responsabilidades complementarias:

| | SQLite Local | Supabase (PostgreSQL) |
|---|---|---|
| **Propósito** | Operación offline-first | Catálogo maestro + sincronización |
| **Ubicación** | `AppData` del usuario | Nube (servidor Supabase) |
| **Acceso** | Solo proceso principal | Proceso principal (admin) + renderer (anon) |
| **Conexión requerida** | No | Solo para sincronizar |

---

## SQLite Local

### Configuración

- Motor: `better-sqlite3` (síncrono, sin callbacks)
- Modo de journaling: **WAL** (Write-Ahead Logging) para lecturas concurrentes
- Llaves foráneas: **habilitadas**
- Ruta: `{userData}/data/pos-local.db`

### Migraciones

Las migraciones se ejecutan automáticamente al iniciar la app. Se dividen en tres fases:

1. **Pre-schema** — renombres de columnas, limpieza de esquemas anteriores
2. **DDL principal** — creación de tablas y columnas faltantes con `IF NOT EXISTS`
3. **Post-schema** — backfills de datos, normalización de enums, generación de snapshots

Este diseño permite actualizar la app sin perder datos y sin requerir herramientas externas de migración.

### Tablas Principales

#### `User`
Almacena los operadores locales con hash de contraseña. Los roles son: `ADMIN`, `SUPERVISOR`, `CASHIER`.

#### `Category`
Categorías de productos sincronizadas desde Supabase.

#### `Product`
Catálogo de productos con precio, costo, impuesto, margen y stock. Los montos se almacenan en **centavos enteros** (ej: $12.50 → `1250`).

#### `Service`
Servicios vendibles (corte de papel, plastificado, etc.) con sus insumos asociados.

#### `ServiceSupply`
Relación entre servicios y los productos que consumen al ejecutarse.

#### `Sale`
Encabezado de cada transacción de venta con totales, método de pago y referencia al cajero.

#### `SaleItem`
Líneas de detalle de una venta. Almacena **snapshots** del catálogo al momento de la venta:
- `itemNameSnapshot`, `itemCodeSnapshot`, `itemCategorySnapshot`
- `unitCostSnapshot`, `unitTaxRateBpSnapshot`
- `lineSubtotal`, `lineTax`, `lineCostTotal`, `lineProfit`

Esto garantiza que los reportes históricos no cambien si el catálogo se modifica después.

#### `InventoryMovement`
Registro inmutable de cada movimiento de stock. También almacena snapshots del producto para preservar la trazabilidad histórica.

#### `CashMovement`
Entradas y salidas de efectivo manuales (apertura de caja, retiros, depósitos).

#### `MercadoPagoTerminal`
Terminales físicas registradas con su número de serie y estado activo.

---

## Supabase (PostgreSQL)

### Uso Actual

- **Catálogo maestro:** `Category`, `Product`, `Service`, `ServiceSupply`
- El pull reemplaza las tablas locales con los datos de la nube en cada sincronización
- **Auditoría de ventas:** la vista `vw_ItemSalesAudit` consolida métricas históricas de ventas por ítem

### Vista de Auditoría

`vw_ItemSalesAudit` agrega, por cada producto o servicio, las siguientes métricas históricas:
- Cantidad total vendida
- Subtotal, impuesto, total, costo y ganancia acumulados
- Fecha de primera y última venta

Esta vista permite análisis de rentabilidad sin comprometer el detalle transaccional.

### Clientes Supabase

| Cliente | Clave | Proceso | Uso |
|---------|-------|---------|-----|
| `supabase` | anon key | Renderer | Lectura pública de catálogo |
| `supabaseAdmin` | service role | Main process únicamente | Gestión de usuarios |

> ⚠️ La service role key **nunca** se expone al renderer ni al preload.

---

## Convenciones de Datos

### Montos Monetarios

Todos los montos se almacenan como **enteros en centavos** para evitar errores de punto flotante:

```
Precio $129.50  →  almacenado como  12950
IVA 16%         →  almacenado como  1600  (basis points: 16% = 1600 bp)
Margen 30%      →  almacenado como  3000  (basis points)
```

La conversión a pesos se realiza en la capa de presentación.

### Snapshots en Ventas e Inventario

`SaleItem` e `InventoryMovement` almacenan copias inmutables de los datos del catálogo al momento del registro. Esto garantiza que:
- Los reportes históricos son estables
- Las ventas antiguas no se ven afectadas por cambios de precio o nombre
- La auditoría es posible incluso si un producto es eliminado del catálogo

---

## Ver También

- [Diagrama del modelo de datos](../diagrams/modelo-datos.md)
- [Arquitectura general](arquitectura.md)
- [Módulo de inventario](modulos.md#inventario)
