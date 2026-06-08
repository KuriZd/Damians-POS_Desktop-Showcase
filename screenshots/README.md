# Capturas de Pantalla

Esta carpeta contiene las capturas de pantalla del sistema POS para documentación pública.

---

## Cómo Agregar Capturas

### Formato Recomendado

- **Tipo de archivo:** PNG (preferido) o JPG
- **Resolución:** mínimo 1280×720, preferiblemente 1920×1080
- **Nombre de archivo:** `{modulo}-{descripcion}.png` (todo en minúsculas, sin espacios)

### Convención de Nombres

```
login.png
dashboard-inicio.png
ventas-carrito.png
ventas-pago-efectivo.png
ventas-recibo.png
productos-lista.png
productos-editar.png
inventario-movimientos.png
inventario-registrar.png
usuarios-lista.png
sync-diagnostico.png
```

---

## Antes de Subir una Captura — Lista de Verificación

Revisa que la imagen **no contenga** información sensible:

- [ ] Sin datos de clientes reales (nombres, teléfonos, correos)
- [ ] Sin montos o transacciones de dinero real
- [ ] Sin credenciales, contraseñas o tokens visibles
- [ ] Sin URLs internas, IPs o nombres de servidores
- [ ] Sin datos personales del personal de la tienda
- [ ] Sin rutas absolutas del sistema operativo visibles
- [ ] Sin claves de API o configuraciones privadas en pantalla

> Si necesitas mostrar datos en la UI, usa datos de demostración obvios (ej: "Producto Demo", "$99.00", usuario "cajero_demo").

---

## Datos de Demostración Sugeridos

Para capturas con datos visibles, usa estos valores ficticios:

| Campo | Valor sugerido |
|---|---|
| Usuario | `demo` / `cajero_demo` |
| Productos | "Cuaderno A4", "Pluma BIC", "Folder Manila" |
| Precios | $12.00, $35.00, $55.00 |
| Categorías | "Útiles escolares", "Papelería", "Oficina" |
| Códigos | `PROD-001`, `PROD-002` |
| Totales | Cantidades de ejemplo sin relación con operación real |

---

## Capturas Actuales

> *Esta carpeta está vacía. Agrega capturas siguiendo las instrucciones anteriores.*

---

## Herramientas Sugeridas para Capturas

- **Windows:** `Win + Shift + S` (Snipping Tool) o ShareX para capturas con anotaciones
- **Edición:** Paint.net, GIMP o Figma para agregar anotaciones o difuminar datos sensibles
- **Redacción de datos sensibles:** Usa un rectángulo de color sólido sobre cualquier dato privado antes de publicar
