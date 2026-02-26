# Flujo de Navegación de Vistas - APP Gastronomía

Toda la aplicación gira en torno a estos flujos principales, que definen las interacciones clave de la gestión del restaurante.

## � Navegación Global (Bottom Nav Bar)
El componente principal de navegación en la parte inferior de la pantalla (`<nav class="... bottom-0 fixed ...">`) permite saltar entre las vistas raíz:
*   **A POS:** Click en el `<a>` secundario de la nav (ícono con clase `lucide-layout-grid`).
    *   ➡️ Navega a: **Vista POS (`/pos`)**.
*   **A Stock:** Click en el `<a>` iterativo de la nav (ícono con clase `lucide-package`).
    *   ➡️ Navega a: **Vista Stock (`/stock`)**.
*   *Nota:* Esta barra está presente en `/home`, `/pos`, y `/stock`.

## �🏛️ Flujo 1: Gestión de Stock (El Núcleo)
Este es el centro de operaciones. Todo nace desde la pestaña "Stock" en el menú inferior.

**1. Pantalla Inicial: Vista Stock (`/stock`)**

*   **Acción A:** Click en el `<input type="text" placeholder="Buscar insumo...">`.
    *   ➡️ Navega a: **Vista Detalle de Insumo (`/stock/product/:id`)**.
    *   *Desde aquí:* Si el usuario hace click en el `<button>` de clase outline "Ajustar Stock" → Abre Dialog Movimiento Rápido.
*   **Acción B:** Click en `<button>` "Ingreso Manual" o en el `<button>` con el ícono de varita mágica (`lucide-wand-2`) en un `<div class="p-4 bg-gray-800 ...">` (ítem de lista).
    *   ➡️ Abre Modal: **Dialog Movimiento Rápido (`<div role="dialog">`)**.
    *   *Lógica:* El usuario selecciona "Entrada" o "Salida" en un `<select>`, define la `<input type="number">` (cantidad), motivo y da click en el `<button class="w-full bg-red-500 ...">Guardar Ajuste</button>`. Al guardar, el modal se cierra y refresca la Vista Stock.
*   **Acción C:** Click en el `<div>` tipo Card "Planificar Compra".
    *   ➡️ Navega a: **Vista Planificar Compra (`/stock/shopping-list`)**.
    *   *Lógica:* Aquí ve las listas usando Tabs (`<div class="grid grid-cols-2">` con `<button>` hijos). Si selecciona "Proveedores" ve la lista por marcas. Si selecciona "Mercado" ve la lista de ingredientes sueltos.

## ⚡ Flujo 2: El "Magic Upload" (Ingreso de Facturas)
Este es el flujo lineal más complejo y el valor principal de tu App. Permite digitalizar albaranes y facturas escaneadas rápidamente.

**1. Punto de Partida:**
*   Desde Vista Stock, click en el `<div>` Card "Facturas" ➡️ Va a **Vista Historial de Ingresos (`/stock/invoices`)**.
*   *O alternativamente:* Desde el `<button class="fixed bottom-20 right-4 ... rounded-full">` (+) en el Historial de Ingresos.

**2. Inicio del Wizard:**
*   Pantalla: **Wizard Nuevo Ingreso (`/stock/invoices/new`)**.
*   Acción: Click en el `<button>` "Escanear" (Cámara) o el `<button>` "Galería".

**3. Procesamiento (Estado de Carga):**
*   Pantalla: `<div class="absolute inset-0 bg-black/80 ...">` (Overlay de estado de carga mostrando "Procesando...").
*   ➡️ Transición automática a: **Vista Verificación Factura (`/stock/invoices/new/verify`)**.

**4. Validación:**
*   Pantalla: **Vista Verificación Factura (`/stock/invoices/new/verify`)**.
*   *Usuario revisa:* Ítems con baja confianza marcados con `<span class="text-orange-400">` o `<span class="text-red-400">`.
*   Acción: Click en el `<button class="w-full ... bg-red-500 text-white">Guardar Ingreso</button>`.

**5. Éxito:**
*   ➡️ Navega a: **Vista Confirmación (`/stock/invoices/new/success`)** mostrando un `<div class="w-20 h-20 bg-green-500 ...">` (Check Verde).
*   Acción Final: Click en `<a href="..." class="w-full ... border-teal-500">Ir al Dashboard</a>` ➡️ Regresa a **Vista Stock (`/stock`)** (con los números actualizados).

## 📜 Flujo 3: Auditoría y Revisión (Drill-Down)
Para cuando el usuario quiere ver qué pasó ayer o revisar movimientos anteriores.

**1. Pantalla Inicial: Vista Historial de Ingresos (`/stock/invoices`)**
*   Muestra la lista de transacciones en elementos `<div class="p-4 bg-[--card] rounded-xl ...">`.

**2. Ver Detalle:**
*   Acción: Click en un `<div>` ítem de la lista (ej. `<p class="text-white ...">Compra Makro - F001-92</p>`).
*   ➡️ Navega a: **Vista Detalle de Ingreso (`/stock/invoices/:id`)**.

**3. Acciones en Detalle:**
*   *Ver Foto:* Click en `<button class="w-full ... bg-teal-500/20 ...">Ver Foto Original</button>` ➡️ Abre un visor de imagen a pantalla completa (Lightbox).
*   *Editar:* Click en `<button class="w-full ... border-red-500/30 ...">Editar Ingreso</button>` ➡️ Podría llevar de nuevo a la pantalla de Verificación Factura para corregir errores.

---

## 🧭 Mapa de Rutas Sugerido (Estructura de Código)
Si se mapea a una estructura estándar (tipo Next.js / React Router), la organización de carpetas y URL es la siguiente:

*   `/home` (Inicio)
*   `/pos` (POS - Grid de Mesas)
    *   `/pos/mesa/:id` (Detalle Mesa)
*   `/stock` (Vista Stock)
    *   `/stock/product/:id` (Detalle Insumo)
    *   `/stock/shopping-list` (Planificar Compra)
    *   `/stock/invoices` (Historial Facturas)
        *   `/stock/invoices/new` (Wizard Magic Upload)
            *   `/stock/invoices/new/verify` (Verificación)
            *   `/stock/invoices/new/success` (Confirmación)
        *   `/stock/invoices/:id` (Detalle Factura)

*(Nota: Los archivos HTML físicos se han estructurado en carpetas correspondientes a este mapa de rutas para un mejor flujo de desarrollo basado en componentes/páginas).*
