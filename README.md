# StockFlow 2

**Punto de venta local, sin conexión, para un comercio con una sola caja.** Se escanea el código de barras, se ve el total, se guarda la venta y se imprime un comprobante de 58 mm. Los datos quedan en la computadora del local.

![Pantalla de Caja: un producto en el carrito con precio por cantidad, total y botón para confirmar la venta](docs/screenshots/caja.png)

> **Estado:** la versión 1.2.0-rc.4 es una **candidata**. La auditoría independiente la consideró apta para la prueba física y una instalación supervisada, con condiciones. **Todavía no está aprobada para producción**.
>
> Este repositorio es la vitrina del proyecto. El código del producto es privado.

## Qué hace

- **Caja:** lector de códigos de barras o carga manual, búsqueda por nombre, cantidades editables y precios por cantidad.
- **Productos y precios:** catálogo, precios por producto, actualización en grupo e historial de cambios.
- **Stock:** conteo de mercadería, existencias calculadas a partir de conteos, ventas, compras y ajustes, mínimos y aviso en Caja. El aviso no bloquea la venta.
- **Compras y costos:** proveedores, compras, costo por producto y margen bruto.
- **Ventas:** historial, detalle, reimpresión, exportación del día a CSV y comprobante no fiscal de 58 mm.

No incluye medios de pago, facturación fiscal, clientes ni varias sucursales.

## Capturas

Todas usan productos, proveedores y ventas inventados.

| Inicio | Aviso de stock en Caja |
|---|---|
| ![Pantalla de inicio con accesos a Caja, Ventas, Productos, Stock y Compras](docs/screenshots/inicio.png) | ![Caja con el aviso: quedan 3 unidades y se van a vender 9](docs/screenshots/caja-aviso-stock.png) |
| **Productos** | **Precios** |
| ![Catálogo de productos con código, precio, costo y estado](docs/screenshots/productos.png) | ![Precios base y precios por cantidad](docs/screenshots/precios.png) |
| **Existencias** | **Conteo de mercadería** |
| ![Existencias con mínimos y productos faltantes](docs/screenshots/stock.png) | ![Hoja de conteo con tres productos y sus cantidades](docs/screenshots/conteo.png) |
| **Compras** | **Costos y márgenes** |
| ![Compras registradas por proveedor](docs/screenshots/compras.png) | ![Costo por producto y margen bruto](docs/screenshots/costos.png) |
| **Ventas** | **Detalle de una venta** |
| ![Historial de ventas con exportación diaria](docs/screenshots/ventas.png) | ![Detalle de una venta con sus productos y la rentabilidad bruta](docs/screenshots/venta-detalle.png) |

**Comprobante de 58 mm**

<img src="docs/screenshots/comprobante-58mm.png" width="260" alt="Comprobante no fiscal de 58 mm con tres productos y el total">

## Cómo está construido

TypeScript estricto · Next.js 16 · React 19 · Prisma · SQLite · Vitest · ESLint · Ubuntu (systemd y CUPS)

```
Caja en el navegador (preparada para el lector)
        │  el servidor valida precios y calcula totales
        ▼
Reglas del negocio ──► Prisma ──► SQLite en la misma computadora
        │
        └──► Comprobante ──► diálogo de impresión ──► CUPS ──► impresora de 58 mm
```

Se entrega como un paquete para Ubuntu que incluye la aplicación y lo que necesita para ejecutarse.

## Qué cuida

- **Una venta no se duplica ni se pierde.** Cada cobro tiene una clave única y se guarda completo o no se guarda. Si la respuesta se pierde, se reintenta con la misma clave, también después de recargar o reiniciar.
- **Precios en centavos.** El dinero se guarda como número entero, sin decimales de punto flotante.
- **El historial no cambia.** Cada venta conserva el nombre, el código y el precio que tenía al cobrarse.
- **Copias verificadas.** Hay una copia local diaria, y cada copia pasa los controles de integridad de SQLite.
- **Funciona sin internet** una vez instalado.
- **Actualización con vuelta atrás.** Se puede volver a la versión anterior mientras no haya operaciones nuevas. Después se rechaza, para no perderlas.

Son las reglas con las que está diseñado y probado. La auditoría independiente de esta versión no encontró fallas bloqueantes y dejó dos límites conocidos: hay que cobrar siempre desde un mismo navegador y con la misma dirección, y después de un corte de luz conviene mirar Ventas antes de volver a cobrar.

## Cómo se prueba

Resultados de la 1.2.0-rc.4:

- **Linux:** 816 pruebas pasan; lint y tipos sin errores.
- **Windows:** 784 pasan, 31 se omiten y 1 falla por un problema conocido al borrar un archivo temporal (`EBUSY`).
- **Navegador:** recorridos automáticos de Caja, recuperación de ventas, dos pestañas, conteo de stock, historial y comprobante, con bases temporales.
- **Actualización:** ensayos de actualización y vuelta atrás en un Ubuntu aislado, sin fallas.

Se desarrolla con asistencia de IA (Claude y Codex) bajo dirección humana y con auditoría separada.

## Estado y hoja de ruta

- [x] Caja, productos, ventas y comprobante.
- [x] Precios por cantidad, proveedores, compras, costos y márgenes (1.1).
- [x] Control de stock, pantalla de inicio y nuevo diseño (1.2, candidata).
- [x] Auditoría independiente de la 1.2.0-rc.4: apta para prueba física e instalación supervisada.
- [ ] Pruebas con lector, impresora y pantalla táctil reales.
- [ ] Prueba en una PC física y aprobación para producción.

En evaluación: facturación electrónica.

## English summary

StockFlow 2 is a local, offline point of sale for a small shop with one checkout: barcode scanning, quantity pricing, stock control, purchases, costs and 58 mm non-fiscal receipts. Built with Next.js, TypeScript, Prisma and SQLite, packaged for Ubuntu. Version 1.2.0-rc.4 is a **release candidate**: the independent audit found it fit for physical testing and a supervised installation, with conditions; tests with a real scanner, printer and touch screen are pending, and it is **not approved for production**. The product source code is private. Developed with AI assistance (Claude and Codex) under human direction, with separate auditing. All screenshots use made-up data.

---

Hecho por [Emmanuel Jaime](https://github.com/emmanuel-jaime) · [Portfolio](https://portfolio-swiss-editorial.vercel.app/)
