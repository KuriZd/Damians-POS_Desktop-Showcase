# Diagrama: Arquitectura General

## Visión de Alto Nivel

```mermaid
graph TB
    subgraph Desktop["Aplicación de Escritorio (Electron)"]
        subgraph Main["Proceso Principal (Node.js)"]
            DB[(SQLite Local\nWAL Mode)]
            IPC[IPC Handlers\nauth · sales · products\nservices · inventory\nusers · sync · mp]
            SupaAdmin[Supabase Admin\nClient]
            Config[Runtime Config\n.env / pos-runtime.env]
        end

        subgraph Preload["Preload Script"]
            Bridge[contextBridge\nwindow.pos.*]
        end

        subgraph Renderer["Proceso Renderer (React 19)"]
            App[App.tsx\nRouting + Auth Check]
            Layout[AppLayout\nSidebar + TopNav]
            Pages[Páginas\nDashboard · Ventas · Productos\nInventario · Usuarios]
            Repos[Repositories\nwindow.pos.* wrappers]
            Hooks[Custom Hooks\nuseSync · useBarcodeScanner]
        end
    end

    subgraph Cloud["Servicios en la Nube"]
        Supa[Supabase\nPostgreSQL]
        MP[MercadoPago\nPoint API]
    end

    subgraph Hardware["Hardware Local"]
        Scanner[Lector de\nCódigo de Barras]
        Terminal[Terminal\nMercadoPago Point]
        Printer[Impresora\nde Tickets]
    end

    Pages -->|llama| Repos
    Repos -->|ipcRenderer.invoke| Bridge
    Bridge -->|ipcMain.handle| IPC
    IPC <-->|read / write| DB
    IPC <-->|pull catálogo| SupaAdmin
    SupaAdmin <-->|service role| Supa
    IPC <-->|payment intents| MP
    Terminal <-->|BT / USB| MP
    Scanner -->|keystrokes HID| Hooks
    Config -->|env vars| Main

    style Desktop fill:#1e1e2e,stroke:#cdd6f4,color:#cdd6f4
    style Cloud fill:#1a1a2e,stroke:#89b4fa,color:#cdd6f4
    style Hardware fill:#1a2e1a,stroke:#a6e3a1,color:#cdd6f4
```

---

## Descripción de Componentes

| Componente | Proceso | Responsabilidad |
|---|---|---|
| **SQLite** | Main | Almacenamiento local offline-first |
| **IPC Handlers** | Main | Lógica de negocio, acceso a datos |
| **Supabase Admin Client** | Main | Pull de catálogo, gestión de usuarios remotos |
| **Runtime Config** | Main | Carga de variables de entorno desde archivo externo |
| **contextBridge** | Preload | Exposición segura de la API IPC al renderer |
| **Repositories** | Renderer | Encapsulan llamadas a `window.pos.*` |
| **Custom Hooks** | Renderer | Lógica de UI: sincronización, escáner |
| **Pages** | Renderer | Vistas de cada módulo funcional |

---

## Flujo de Seguridad

```mermaid
sequenceDiagram
    participant R as Renderer
    participant P as Preload (contextBridge)
    participant M as Main Process
    participant DB as SQLite

    R->>P: window.pos.sales.create(payload)
    P->>M: ipcRenderer.invoke('sales:create', payload)
    Note over M: Valida payload, ejecuta lógica
    M->>DB: INSERT INTO Sale / SaleItem
    DB-->>M: { id: 123 }
    M-->>P: { success: true, data: {...} }
    P-->>R: Promise resuelve con resultado
    Note over R: Actualiza UI, muestra recibo
```

---

## Ver También

- [Flujo IPC detallado](flujo-ipc.md)
- [Modelo de datos](modelo-datos.md)
- [Documentación de arquitectura](../docs/arquitectura.md)
