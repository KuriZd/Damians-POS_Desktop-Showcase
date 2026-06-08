# Arquitectura del Sistema

## Visión General

Damian's POS es una aplicación **Electron** estructurada en tres procesos aislados que se comunican exclusivamente a través del mecanismo IPC nativo del framework. Esta separación garantiza seguridad, estabilidad y un límite claro entre la lógica de datos y la interfaz de usuario.

---

## Los Tres Procesos

### 1. Proceso Principal (`main`)

Es el proceso de Node.js con acceso completo al sistema operativo. Sus responsabilidades son:

- **Base de datos local** — gestión de la instancia SQLite con modo WAL y llaves foráneas activadas
- **Migraciones automáticas** — el esquema se actualiza al arrancar la app sin intervención del usuario
- **Handlers IPC** — registra todos los canales `ipcMain.handle()` organizados por dominio
- **Cliente Supabase privilegiado** — usa la service role key exclusivamente para gestión de usuarios; nunca se expone al renderer
- **Configuración de runtime** — carga variables de entorno desde archivo externo en la ruta del usuario

### 2. Proceso Preload

Actúa como puente de seguridad entre el proceso principal y el renderer. Usa la API `contextBridge` de Electron para exponer un objeto `window.pos` con métodos tipados. Reglas clave:

- **No contiene lógica de negocio** — solo re-expone llamadas IPC
- **Todo es `ipcRenderer.invoke()`** — comunicación asíncrona y tipada
- **Superficie mínima** — solo se expone lo estrictamente necesario al renderer

### 3. Proceso Renderer (React)

SPA de React 19 que corre en un contexto web aislado:

- `nodeIntegration: false` — el renderer no puede llamar a Node directamente
- `contextIsolation: true` — el contexto de JavaScript del renderer está aislado
- `sandbox: false` — desactivado para permitir que `better-sqlite3` funcione en el proceso principal

---

## Capas del Renderer

```
App.tsx
 └─ AppLayout
     ├─ Sidebar (navegación, perfil)
     ├─ TopNav (cabecera, diagnóstico)
     └─ [Página activa]
          ├─ Repository (abstracción de datos → window.pos.*)
          ├─ Custom Hooks (estado, lógica de UI)
          └─ Componentes (modales, tablas, formularios)
```

### Patrón Repository

El renderer nunca llama a `window.pos.*` directamente desde los componentes. En cambio, los datos fluyen a través de una capa de repositorios que encapsula los contratos de IPC y permite tipado fuerte.

---

## Estrategia de Almacenamiento

### SQLite Local (offline-first)

- Ruta: `AppData/Roaming/{AppName}/data/pos-local.db`
- Modo WAL para lecturas concurrentes sin bloqueo
- Llaves foráneas habilitadas para integridad referencial
- Migraciones incrementales en cada inicio de la app

### Supabase (sincronización en la nube)

- **Pull-only hoy:** el catálogo (categorías, productos, servicios) se jala desde Supabase
- **Push en desarrollo:** las ventas locales se sincronizarán hacia la nube en una próxima versión
- Dos clientes separados: anon key (renderer) y service role key (solo main process)

---

## Flujo de Arranque

```
1. main/index.ts inicia
2. Se abre/crea la base de datos SQLite
3. Se ejecutan migraciones pendientes
4. Se registran todos los handlers IPC
5. Se crea la BrowserWindow con preload
6. El renderer carga y verifica sesión activa
7. Si hay sesión → AppLayout; si no → LoginPage
8. useSync hook inicia sincronización de catálogo en background
```

---

## Seguridad

- Credenciales de Supabase nunca viajan al renderer
- Contraseñas almacenadas como hashes bcrypt en SQLite local
- La sesión de usuario vive solo en memoria del proceso principal (se borra al cerrar la app)
- El supervisor puede autorizar operaciones sensibles mediante un PIN separado

---

## Ver También

- [Diagrama de arquitectura general](../diagrams/arquitectura-general.md)
- [Flujo IPC detallado](../diagrams/flujo-ipc.md)
- [Decisiones técnicas](decisiones-tecnicas.md)
