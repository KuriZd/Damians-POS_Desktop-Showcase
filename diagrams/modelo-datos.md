# Diagrama: Modelo de Datos

## Entidades Principales

```mermaid
erDiagram
    User {
        int id PK
        string username
        string passwordHash
        enum role "ADMIN | SUPERVISOR | CASHIER"
        bool isActive
        datetime createdAt
    }

    Category {
        int id PK
        uuid publicId
        string name
    }

    Product {
        int id PK
        uuid publicId
        string sku
        string barcode
        string name
        int price "centavos"
        int cost "centavos"
        int taxRateBp "basis points"
        int profitPctBp "basis points"
        int stock
        bool isActive
        int categoryId FK
    }

    Service {
        int id PK
        uuid publicId
        string code
        string name
        int price "centavos"
        int cost "centavos"
        int taxRateBp "basis points"
        bool isActive
    }

    ServiceSupply {
        int id PK
        int serviceId FK
        int productId FK
        int quantityUsed
    }

    Sale {
        int id PK
        string folio
        int total "centavos"
        int subtotal "centavos"
        int tax "centavos"
        enum paymentMethod "CASH | CARD | TRANSFER | MP"
        int cashReceived "centavos"
        int change "centavos"
        int userId FK
        datetime createdAt
    }

    SaleItem {
        int id PK
        int saleId FK
        int productId FK "nullable, set null on delete"
        int serviceId FK "nullable, set null on delete"
        int originalProductId
        int originalServiceId
        enum itemType "PRODUCT | SERVICE"
        int qty
        int unitPrice "centavos"
        int discount "centavos"
        int lineSubtotal "centavos — snapshot"
        int lineTax "centavos — snapshot"
        int lineCostTotal "centavos — snapshot"
        int lineProfit "centavos — snapshot"
        string itemCodeSnapshot
        string itemNameSnapshot
        string itemCategorySnapshot
        int unitCostSnapshot "centavos"
        int unitTaxRateBpSnapshot
        bool inventoryTracked
    }

    InventoryMovement {
        int id PK
        int productId FK "nullable, set null on delete"
        int originalProductId
        enum sourceType "SALE | PURCHASE | ADJUSTMENT | RETURN | ..."
        int qty "positivo = entrada, negativo = salida"
        int unitCostSnapshot "centavos"
        int stockBefore
        int stockAfter
        int saleId FK "nullable"
        int saleItemId FK "nullable"
        int relatedServiceId FK "nullable"
        string productCodeSnapshot
        string productNameSnapshot
        json metaJson
        datetime createdAt
    }

    CashMovement {
        int id PK
        enum type "OPEN | WITHDRAW | DEPOSIT | CLOSE"
        int amount "centavos"
        string notes
        int userId FK
        datetime createdAt
    }

    MercadoPagoTerminal {
        int id PK
        string serialNumber
        string deviceName
        bool isActive
        datetime createdAt
    }

    Category ||--o{ Product : "tiene"
    Product ||--o{ ServiceSupply : "es insumo de"
    Service ||--o{ ServiceSupply : "requiere"
    User ||--o{ Sale : "realiza"
    Sale ||--|{ SaleItem : "contiene"
    Product }o--o{ SaleItem : "referenciado en"
    Service }o--o{ SaleItem : "referenciado en"
    Product ||--o{ InventoryMovement : "registra"
    Sale }o--o{ InventoryMovement : "origina"
    SaleItem }o--o{ InventoryMovement : "origina"
    Service }o--o{ InventoryMovement : "origina (insumos)"
    User ||--o{ CashMovement : "registra"
```

---

## Notas sobre el Modelo

### Snapshots (columnas `*Snapshot`)

Las tablas `SaleItem` e `InventoryMovement` contienen columnas de snapshot que guardan los valores del catálogo **al momento de la transacción**. Esto hace que el historial sea inmutable ante cambios futuros en precios o nombres.

### Relaciones con `SET NULL`

Las llaves foráneas a `Product` y `Service` en `SaleItem` e `InventoryMovement` usan `ON DELETE SET NULL`. Si un producto es eliminado del catálogo, los registros históricos se conservan usando los `original*Id` y `*Snapshot` para mantener trazabilidad.

### Montos en Centavos

Todos los campos monetarios son `INTEGER` representando centavos (ej: `12950` = $129.50 MXN). Los impuestos y márgenes se almacenan en **basis points** (ej: `1600` = 16%).

### `InventoryMovement.qty`

- **Positivo** → entrada de stock (compra, devolución, ajuste positivo, apertura)
- **Negativo** → salida de stock (venta, consumo de servicio, ajuste negativo)

---

## Sincronización con Supabase

Las tablas `Category`, `Product`, `Service` y `ServiceSupply` tienen un campo `publicId` (UUID) que las vincula con sus contrapartes en Supabase. En cada sincronización, la tabla local se reemplaza usando este campo como clave de reconciliación.

---

## Ver También

- [Arquitectura general](arquitectura-general.md)
- [Flujo IPC](flujo-ipc.md)
- [Documentación de base de datos](../docs/base-de-datos.md)
