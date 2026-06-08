# Diagrama: Flujo IPC

## Estructura General del IPC

Cada dominio sigue el mismo patrón de tres capas. El renderer nunca toca Node.js directamente.

```mermaid
graph LR
    subgraph Renderer
        UI[Componente / Hook]
        Repo[Repository]
    end

    subgraph Preload
        CB[window.pos\ncontextBridge]
    end

    subgraph Main
        Handler["*.ipc.ts\nipcMain.handle()"]
        Core["*.core.ts\nLógica de negocio"]
        DB[(SQLite)]
    end

    UI -->|llama método| Repo
    Repo -->|window.pos.dominio.metodo| CB
    CB -->|ipcRenderer.invoke\n'dominio:metodo'| Handler
    Handler -->|delega| Core
    Core -->|query síncrona| DB
    DB -->|resultado| Core
    Core -->|retorna| Handler
    Handler -->|resuelve Promise| CB
    CB -->|resultado tipado| Repo
    Repo -->|datos| UI
```

---

## Dominios IPC Disponibles

```mermaid
mindmap
  root((window.pos))
    auth
      login
      logout
      me
      verifySupervisor
    sales
      create
      recent
      corte
      confirmCorte
      cashMovement
    products
      list
      get
      findByCode
      getBySku
    services
      list
      get
      getByCode
    inventory
      products
      stats
      chart
      movements
      registerMovement
    users
      list
      create
      update
      delete
    dashboard
      stats
    sync
      pullAll
      pullProducts
      pushPending
      conflicts
      diagnose
    mp
      listTerminals
      addTerminal
      setActiveTerminal
      deleteTerminal
      syncTerminals
      createPaymentIntent
      getPaymentIntent
      cancelPaymentIntent
```

---

## Flujo de una Venta Completa

```mermaid
sequenceDiagram
    participant Cajero
    participant SalesPage as SalesPage (React)
    participant IPC as sales.ipc.ts
    participant Core as sales.core.ts
    participant InvCore as inventory.core.ts
    participant DB as SQLite

    Cajero->>SalesPage: Escanea producto / busca item
    SalesPage->>IPC: products:findByCode(barcode)
    IPC-->>SalesPage: { product }
    SalesPage->>SalesPage: Agrega al carrito

    Cajero->>SalesPage: Confirma pago
    SalesPage->>IPC: sales:create({ items, payment })
    IPC->>Core: createSale(payload)

    Core->>DB: BEGIN TRANSACTION
    Core->>DB: INSERT INTO Sale
    Core->>DB: INSERT INTO SaleItem (con snapshots)
    Core->>InvCore: registrarMovimiento SALE por cada producto
    InvCore->>DB: INSERT INTO InventoryMovement
    InvCore->>DB: UPDATE Product SET stock = stock - qty
    Core->>DB: COMMIT
    DB-->>Core: { saleId }

    Core-->>IPC: { success: true, sale }
    IPC-->>SalesPage: resultado
    SalesPage->>Cajero: Muestra recibo con QR
```

---

## Flujo de Sincronización

```mermaid
sequenceDiagram
    participant Hook as useSync (React)
    participant IPC as sync.ipc.ts
    participant Supa as Supabase
    participant DB as SQLite

    Note over Hook: Al montar AppLayout
    Hook->>IPC: sync:pullAll()
    IPC->>Supa: SELECT * FROM Category
    Supa-->>IPC: [ categorías ]
    IPC->>DB: DELETE + INSERT Category

    IPC->>Supa: SELECT * FROM Product
    Supa-->>IPC: [ productos ]
    IPC->>DB: DELETE + INSERT Product

    IPC->>Supa: SELECT * FROM Service + ServiceSupply
    Supa-->>IPC: [ servicios ]
    IPC->>DB: DELETE + INSERT Service / ServiceSupply

    IPC-->>Hook: { pulled: N, errors: [] }
    Note over Hook: Re-programa para 6 horas después
```

---

## Manejo de Errores IPC

Todos los handlers IPC siguen la convención de retornar un objeto tipado:

```
// Éxito
{ success: true,  data: T }

// Error controlado
{ success: false, error: string }

// Error no controlado → rechaza la Promise (capturado en el renderer)
throw new Error("Mensaje descriptivo")
```

El renderer siempre verifica `result.success` antes de acceder a `result.data`.

---

## Ver También

- [Arquitectura general](arquitectura-general.md)
- [Modelo de datos](modelo-datos.md)
- [Documentación de módulos](../docs/modulos.md)
