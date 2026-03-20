# UI Review - Plan de Accion con Prompts

> Generado desde `/ui-review` comparando contra `home/index.html` (referencia) y `flujo_vistas.md`.
> Cada item incluye el prompt listo para copiar a tu IA de diseno.

---

## PANTALLAS NUEVAS (Crear desde cero)

### 1. POS - Detalle de Mesa (`pos/mesa/index.html`)

**Prioridad:** CRITICA
**Motivo:** El flujo dice que al tocar una mesa ocupada se ve su pedido. Actualmente el POS solo tiene el grid de mesas y el action-sheet, pero no hay pantalla de detalle completo.

```
Context: The user tapped on an occupied table (Mesa 04) from the POS table grid. This is the full order detail view for that table, showing the current order items, allowing the user to add more items, split the bill, or proceed to payment.
Viewport: Mobile Portrait (360x800px).
Style: Professional "Dark Kitchen" UI. Background: #0A0A0A. Cards: #141414. Borders: #2A2A2A. Accent: #00F0FF (Electric Cyan). Fonts: Space Grotesk (headings), Inter (body). Icons: FontAwesome 6.

⚡ Screen Architecture:

1. Header:
   - Back arrow (fa-chevron-left) on the left.
   - Center: "Mesa 04" (White, Bold, Space Grotesk).
   - Right: Timer badge showing "45 min" with a clock icon, blue background (#3B82F6/20).
   - Below: Status pill "Ocupada · 2 personas" in gray text.

2. Order Summary Bar:
   - A horizontal bar below the header.
   - Left: "4 items" in gray text.
   - Right: "Total: S/. 145.00" in white bold (Space Grotesk).

3. Order Items List:
   - Each item is a card (#141414, rounded-xl, border #2A2A2A).
   - Item 1: "Ceviche Clasico" | Qty: 1 | S/. 38.00 | Status pill: "🟢 Servido" (green).
   - Item 2: "Lomo Saltado" | Qty: 1 | S/. 42.00 | Status pill: "🟡 En cocina" (orange).
   - Item 3: "Chicha Morada 1L" | Qty: 2 | S/. 24.00 | Status pill: "🟢 Servido" (green).
   - Item 4: "Pisco Sour" | Qty: 1 | S/. 28.00 | Status pill: "🔵 Preparando" (blue).
   - Each item row has a small "x" button on the far right to remove it.

4. IA Suggestion Banner (optional, differentiator):
   - A subtle card with cyan gradient border.
   - Robot icon + text: "IA sugiere ofrecer Suspiro Limeno como postre (67% de mesas similares lo piden)".
   - Small button: "Agregar" (cyan outline).

5. Sticky Bottom Action Bar:
   - Fixed above bottom-nav.
   - Two buttons side by side:
     - [+ Agregar Item] (outline, white text, border #2A2A2A).
     - [💳 Cobrar S/. 145] (solid cyan background, black text, bold).

6. Bottom Navigation:
   - "POS" icon is Active (Cyan). Others gray.
```

---

### 2. Chat IA (`chat/index.html`)

**Prioridad:** CRITICA
**Motivo:** El bottom-nav tiene un tab "Chat" con icono robot en TODAS las pantallas, pero no existe ninguna pantalla para el. Es el asistente IA de GastronomIA.

```
Context: This is the GastronomIA AI Chat assistant screen. The user tapped the "Chat" (robot icon) tab in the bottom navigation. This is a conversational AI interface where the chef can ask questions about their restaurant operations, get insights, and receive proactive suggestions.
Viewport: Mobile Portrait (360x800px).
Style: Professional "Dark Kitchen" UI. Background: #0A0A0A. Cards: #141414. Borders: #2A2A2A. Accent: #00F0FF (Electric Cyan). Fonts: Space Grotesk (headings), Inter (body). Icons: FontAwesome 6.

⚡ Screen Architecture:

1. Header:
   - Left: Robot icon (fa-robot) in cyan.
   - Center: "GastronomIA" (White, Bold, Space Grotesk).
   - Right: Three-dot menu button (fa-ellipsis-vertical).
   - Below title: Small text "Tu asistente de cocina inteligente" in gray.

2. Chat Messages Area (scrollable):
   - Message 1 (Bot - left aligned):
     - Avatar: Small cyan robot icon circle.
     - Bubble: #141414 background, rounded-2xl, border #2A2A2A.
     - Text: "Hola Chef Marco 👋 Hoy detecte 3 cosas importantes para tu restaurante."
     - Timestamp: "10:30 AM" in gray-500.

   - Message 2 (Bot - Proactive Alert Card):
     - A special card-style message with red-500/10 left border.
     - Icon: fa-triangle-exclamation in red.
     - Title: "Alerta de Margen" (bold white).
     - Body: "El Limon Sutil subio 25%. Tu Ceviche Clasico ahora tiene solo 18% de margen."
     - Two inline action buttons: [Ajustar Precio] (cyan small) | [Ignorar] (gray outline small).

   - Message 3 (User - right aligned):
     - Bubble: Cyan (#00F0FF) background, black text.
     - Text: "Cuanto vendi ayer?"

   - Message 4 (Bot - Data Response):
     - Bubble with embedded mini-card:
     - Text: "Ayer vendiste un total de S/. 3,280. Aqui el desglose:"
     - Mini stats grid (2 cols inside the bubble):
       - "Platos: S/. 2,100" | "Bebidas: S/. 1,180"
     - Text below: "Fue 12% mas que el miercoles anterior. 📈"

3. Quick Suggestion Chips (above input):
   - Horizontal scroll row of pill buttons:
     - "📊 Ventas de hoy"
     - "📦 Stock critico"
     - "🍽️ Plato mas vendido"
     - "💰 Margen promedio"

4. Chat Input Bar (sticky bottom, above nav):
   - Input field: #141414 background, rounded-xl, placeholder "Preguntale a GastronomIA..."
   - Right: Send button (cyan circle with fa-paper-plane icon).
   - Left (optional): Microphone icon (fa-microphone) for voice input.

5. Bottom Navigation:
   - "Chat" icon (robot) is Active (Cyan). Others gray.
```

---

### 3. Menu / Configuracion (`menu/index.html`)

**Prioridad:** ALTA
**Motivo:** El tab "Menu" (icono hamburguesa) existe en el bottom-nav pero no tiene pantalla.

```
Context: This is the "Menu" screen accessed from the bottom navigation bar. It serves as the settings/profile hub for the restaurant app. Shows the chef's profile, restaurant info, and navigation to secondary features.
Viewport: Mobile Portrait (360x800px).
Style: Professional "Dark Kitchen" UI. Background: #0A0A0A. Cards: #141414. Borders: #2A2A2A. Accent: #00F0FF (Electric Cyan). Fonts: Space Grotesk (headings), Inter (body). Icons: FontAwesome 6.

⚡ Screen Architecture:

1. Profile Header Section:
   - Large avatar circle (80x80px) with initials "CM" on a cyan/10 background.
   - Name: "Chef Marco" (White, Bold, Space Grotesk, text-2xl).
   - Role: "Administrador" in gray-400.
   - Restaurant: "Cevicheria El Pacifico" with a small green pulse dot and "Abierto" text.

2. Quick Stats Row:
   - Three mini stat cards in a horizontal row:
     - "Hoy: S/. 2,450" (with green up arrow).
     - "Mesas: 14/20" (with cyan percentage).
     - "Alertas: 3" (with orange dot).

3. Menu List Sections:

   Section "Restaurante":
   - [🍽️ Carta & Recetas] - arrow right chevron.
   - [👥 Equipo & Permisos] - arrow right chevron.
   - [📊 Reportes Avanzados] - arrow right chevron.
   - [⚙️ Configuracion General] - arrow right chevron.

   Section "GastronomIA":
   - [🤖 Configurar IA] - with cyan "PRO" badge.
   - [📱 Integraciones] - subtitle: "WhatsApp, POS, Proveedores".
   - [🔔 Notificaciones] - arrow right chevron.

   Section "Cuenta":
   - [❓ Ayuda & Soporte] - arrow right chevron.
   - [🚪 Cerrar Sesion] - text in red-500.

   Each row: #141414 background, border-b #2A2A2A, icon left, text center, chevron-right icon on far right. Padding py-4 px-5. Min-height 56px for touch targets.

4. App Version Footer:
   - Centered gray-600 text: "GastronomIA v1.0.0"
   - Below: "Powered by GastronomIA" in cyan.

5. Bottom Navigation:
   - "Menu" icon (fa-bars) is Active (Cyan). Others gray.
```

---

## PANTALLAS A EDITAR (Agregar dialogs/modals/acciones)

### 4. Home - Agregar dialog "Ajustar Precio" (`home/index.html`)

**Prioridad:** ALTA
**Que editar:** Agregar un modal/dialog que se abre al tocar "Ajustar Precio" en la alerta de Limon Sutil. Tambien corregir los links "Ver Lista de Compra" y "Ver Detalles".

```
Context: EDIT the existing home/index.html. Add a bottom-sheet modal dialog that appears when the user taps the "Ajustar Precio" button in the "Margen en Riesgo: Limon Sutil" alert card. Also fix the two broken links: "Ver Lista de Compra" should link to /stock/shopping-list/index.html and "Ver Detalles" should link to a details view.
Viewport: Mobile Portrait (360x800px).
Style: Must match existing Dark Kitchen UI exactly. Background: #0A0A0A. Cards: #141414. Borders: #2A2A2A. Accent: #00F0FF. Fonts: Space Grotesk / Inter. Icons: FontAwesome 6.

⚡ Changes Required:

1. NEW: "Ajustar Precio" Bottom Sheet Modal:
   - Overlay: fixed inset-0, bg-black/80, z-50, flex items-end.
   - Modal container: bg-charcoal (#141414), rounded-t-3xl, max-h-[85vh].
   - Modal header:
     - Title: "Ajustar Precio de Venta" (White, Bold, Space Grotesk).
     - Close X button on the right.
   - Content:
     - Affected dish card: "Ceviche Clasico" with current margin shown.
     - Current price display: "S/. 35.00" in large white text.
     - IA Recommended price: "S/. 38.00" highlighted in cyan with sparkles icon.
     - Explanation: "Aumentar S/. 3 recupera el margen al 26%".
     - Margin comparison: Before (18% in red) → After (26% in green) with visual bar.
     - Custom input: Allow user to type their own price with a number input.
   - Footer (sticky):
     - [Aplicar Precio Sugerido] - Full width, cyan background, black text, bold.
     - [Definir Manualmente] - Full width, outline style, below.
   - JavaScript: Toggle modal visibility on button click. Close on X or overlay click.

2. FIX: "Ver Lista de Compra" link:
   - Change href="#" to href="/stock/shopping-list/index.html".

3. FIX: "Ver Detalles" link:
   - Change href="#" to a meaningful destination or open an inline detail expansion.

4. FIX: Bottom Navigation - Convert all <button> elements to <a> tags:
   - Home: href="/home/index.html" (active state).
   - POS: href="/pos/index.html".
   - Stock: href="/stock/index.html".
   - Chat: href="/chat/index.html".
   - Menu: href="/menu/index.html".
```

---

### 5. Stock Dashboard - Hacer cards navegables (`stock/index.html`)

**Prioridad:** ALTA
**Que editar:** Las 3 cards de accion y el FAB no navegan a nada. Los botones "Pedir" tampoco hacen nada.

```
Context: EDIT the existing stock/index.html. The three action cards ("Planificar Compra", "Ingreso Manual", "Facturas") and the floating action button (FAB) are not interactive. They need to be linked to their respective destinations. The "Pedir" buttons on critical items also need actions.
Viewport: Mobile Portrait (360x800px).
Style: Must match existing Dark Kitchen UI exactly.

⚡ Changes Required:

1. FIX: Card "Planificar Compra" (id: card-planning):
   - Wrap in <a href="/stock/shopping-list/index.html"> or add onclick navigation.
   - Add cursor-pointer and hover:border-electric-cyan/50 transition.

2. FIX: Card "Ingreso Manual" (id: card-manual-entry):
   - On click: Open the Movimiento Rapido dialog (bottom sheet modal).
   - Either inline the modal from stock/product/movimiento-rapido.html or navigate to it.
   - Recommended: Inline a simplified version as a bottom-sheet modal in this same page.

3. FIX: Card "Facturas" (id: card-invoices):
   - Wrap in <a href="/stock/invoices/index.html"> or add onclick navigation.

4. FIX: FAB Button (id: fab-button, wand icon):
   - On click: Open the same Movimiento Rapido bottom-sheet modal (same as Ingreso Manual).

5. FIX: "Pedir" buttons on priority items (Cafe Premium, Pan Hamburguesa, Aceite de Oliva):
   - On click: Either navigate to /stock/shopping-list/index.html with that item pre-selected, or show a quick toast/confirmation "Agregado a lista de compra ✓".

6. FIX: Bottom Navigation - Convert all <button> to <a> tags with correct hrefs:
   - Home: href="/home/index.html".
   - POS: href="/pos/index.html".
   - Stock: active state (current).
   - Chat: href="/chat/index.html".
   - Menu: href="/menu/index.html".

7. NEW: Add inline Movimiento Rapido bottom-sheet modal (hidden by default):
   - Copy the structure from stock/product/movimiento-rapido.html.
   - Overlay: fixed inset-0, bg-black/80, z-50, hidden by default.
   - Toggle with JavaScript on "Ingreso Manual" card click and FAB click.
```

---

### 6. Stock Product Detail - Conectar "Ajustar Stock" (`stock/product/index.html`)

**Prioridad:** ALTA
**Que editar:** El boton "Ajustar Stock" debe abrir el dialog de movimiento rapido que ya existe en `movimiento-rapido.html`.

```
Context: EDIT the existing stock/product/index.html. The "Ajustar Stock" button (id: btn-adjust-stock) should open the Movimiento Rapido bottom-sheet modal. The modal content already exists in stock/product/movimiento-rapido.html but needs to be inlined into this page. Also connect the "Agregar Compra" button.
Viewport: Mobile Portrait (360x800px).
Style: Must match existing Dark Kitchen UI exactly.

⚡ Changes Required:

1. FIX: "Ajustar Stock" button (id: btn-adjust-stock):
   - On click: Show the Movimiento Rapido bottom-sheet modal (inlined from movimiento-rapido.html).
   - The modal should pre-fill the product name with "Limon Sutil".

2. FIX: "Agregar Compra" button (id: btn-add-purchase):
   - On click: Navigate to /stock/invoices/new/index.html (the Magic Upload wizard).
   - OR open a simplified "quick purchase entry" modal.

3. NEW: Inline the Movimiento Rapido modal into this page:
   - Take the modal structure from stock/product/movimiento-rapido.html.
   - Wrap in a container that is hidden by default (display:none).
   - Add JavaScript to show/hide on button click.

4. FIX: Bottom Navigation - Convert to <a> tags with correct hrefs.
```

---

### 7. Success Page - Fix URLs rotas (`stock/invoices/new/success/index.html`)

**Prioridad:** ALTA
**Que editar:** Los dos botones de navegacion apuntan a rutas que no existen.

```
Context: EDIT the existing stock/invoices/new/success/index.html. Two buttons have broken navigation URLs that need to be fixed. The "Ir al Dashboard" button points to "/dashboard" (doesn't exist) and "Ingresar Otra Factura" points to "/nueva-factura" (doesn't exist).
Viewport: Mobile Portrait (360x800px).
Style: Must match existing Dark Kitchen UI exactly.

⚡ Changes Required:

1. FIX: "Ir al Dashboard" button (id: dashboard-btn):
   - Change window.location.href from '/dashboard' to '/stock/index.html'.
   - This takes the user back to the Stock dashboard with updated numbers as described in flujo_vistas.md.

2. FIX: "Ingresar Otra Factura" button (id: new-invoice-btn):
   - Change window.location.href from '/nueva-factura' to '/stock/invoices/new/index.html'.
   - This restarts the Magic Upload wizard.
```

---

### 8. POS - Hacer mesas clickeables (`pos/index.html`)

**Prioridad:** ALTA
**Que editar:** Las mesas del grid no navegan al detalle. Los botones "Agregar Item" y "Cobrar" no tienen accion.

```
Context: EDIT the existing pos/index.html. The table grid items are not clickable - tapping a table should navigate to the table detail view. The action sheet buttons "Agregar Item" and "Cobrar" also need actions. Free tables should allow opening a new order.
Viewport: Mobile Portrait (360x800px).
Style: Must match existing Dark Kitchen UI exactly.

⚡ Changes Required:

1. FIX: All table cards in the grid:
   - Occupied tables (Mesa 04, 05, 06, 08): On click navigate to /pos/mesa/index.html?id=XX.
   - Free tables (Mesa 01, 02, 03, 07, 09, 10): On click show a quick bottom-sheet "Abrir Mesa" dialog.
   - Add cursor-pointer to all table cards.
   - Add JavaScript click handlers.

2. FIX: "Agregar Item" button in action-sheet:
   - On click: Navigate to /pos/mesa/index.html?id=04 (or the currently selected table's detail).

3. FIX: "Cobrar" button in action-sheet:
   - On click: Open a payment bottom-sheet modal with:
     - Total amount display.
     - Payment method selector (Efectivo, Tarjeta, Yape/Plin).
     - [Confirmar Pago] button.

4. NEW: "Abrir Mesa" mini bottom-sheet for free tables:
   - Small modal: "Abrir Mesa 01?"
   - Input: "Numero de personas" (number input).
   - Button: [Abrir Mesa] (cyan, full width).

5. FIX: Bottom Navigation - Convert to <a> tags with correct hrefs.
```

---

### 9. Invoices History - Fix CSS y hacer items clickeables (`stock/invoices/index.html`)

**Prioridad:** MEDIA
**Que editar:** Los items de la lista no navegan al detalle. Falta la clase CSS `hide-scrollbar`. El FAB no navega.

```
Context: EDIT the existing stock/invoices/index.html. The movement history items should be clickable and navigate to the invoice detail view. The FAB (+) button should navigate to the new invoice wizard. Also add the missing hide-scrollbar CSS class.
Viewport: Mobile Portrait (360x800px).
Style: Must match existing Dark Kitchen UI exactly.

⚡ Changes Required:

1. FIX CSS: Add missing hide-scrollbar class to the <style> block:
   .hide-scrollbar::-webkit-scrollbar { display: none; }
   .hide-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

2. FIX: All movement row items (movement-row-1 through movement-row-9):
   - Wrap each in an <a> tag or add onclick navigation.
   - Scanned invoices (row-1, row-4, row-5, row-8): Navigate to /stock/invoices/_id/index.html.
   - Add cursor-pointer and hover:border-electric-cyan/30 transition to each card.

3. FIX: FAB button (id: fab-button):
   - On click: Navigate to /stock/invoices/new/index.html (Magic Upload wizard).
   - Add onclick="window.location.href='/stock/invoices/new/index.html'".

4. FIX: Bottom Navigation - Convert to <a> tags with correct hrefs.
```

---

## CORRECCIONES GLOBALES (Aplicar a TODOS los archivos)

### 10. Bottom Nav funcional en TODAS las pantallas

**Prioridad:** ALTA
**Archivos:** TODOS (14 archivos HTML)
**Que hacer:** En cada archivo, reemplazar los `<button>` del bottom-nav por `<a>` con las rutas correctas.

```
Apply this change to ALL HTML files in the project. Replace the bottom navigation <button> elements with <a> elements that have proper href navigation. Keep the exact same styling classes.

The navigation links should be:
- Home: href="/home/index.html"
- POS: href="/pos/index.html"
- Stock: href="/stock/index.html"
- Chat: href="/chat/index.html"
- Menu: href="/menu/index.html"

The currently active tab (matching the page's section) should keep its cyan color and remain as-is. All other tabs should be gray and link to their respective pages.
```

---

### 11. Uniformar color rojo

**Prioridad:** BAJA
**Archivos:** `pos/index.html`, `stock/product/index.html`, `stock/invoices/new/verify/index.html`, `stock/invoices/new/success/index.html`, `stock/product/movimiento-rapido.html`
**Que hacer:** Usar un solo nombre: `alert-red: '#EF4444'` en todos los archivos. Reemplazar `error-red`, `danger-red`, y los `red-500` de Tailwind por `alert-red`.

---

### 12. Uniformar icono de "volver"

**Prioridad:** BAJA
**Archivos:** `stock/product/index.html`, `stock/shopping-list/index.html`, `stock/shopping-list/lista-inteligente.html` (usan `fa-chevron-left`) vs `stock/invoices/index.html`, `stock/invoices/_id/index.html`, `stock/invoices/new/verify/index.html` (usan `fa-arrow-left`)
**Que hacer:** Elegir uno y aplicar en todos. Recomendado: `fa-chevron-left` (mas comun en apps moviles).

---

### 13. Accesibilidad basica

**Prioridad:** BAJA
**Archivos:** TODOS
**Que hacer:**
- Agregar `lang="es"` al tag `<html>` de todos los archivos.
- Agregar `aria-label` a botones que solo tienen icono (FABs, back buttons, close buttons).

---

## RESUMEN DE ESFUERZO

| # | Accion | Tipo | Prioridad | Archivos |
|---|--------|------|-----------|----------|
| 1 | Detalle Mesa POS | NUEVO | Critica | `pos/mesa/index.html` |
| 2 | Chat IA | NUEVO | Critica | `chat/index.html` |
| 3 | Menu/Config | NUEVO | Alta | `menu/index.html` |
| 4 | Dialog Ajustar Precio + fix links | EDITAR | Alta | `home/index.html` |
| 5 | Cards navegables + modal movimiento | EDITAR | Alta | `stock/index.html` |
| 6 | Conectar Ajustar Stock a modal | EDITAR | Alta | `stock/product/index.html` |
| 7 | Fix URLs rotas | EDITAR | Alta | `stock/invoices/new/success/index.html` |
| 8 | Mesas clickeables + modals | EDITAR | Alta | `pos/index.html` |
| 9 | Fix CSS + items clickeables | EDITAR | Media | `stock/invoices/index.html` |
| 10 | Bottom nav funcional | EDITAR | Alta | Todos (14 archivos) |
| 11 | Uniformar color rojo | EDITAR | Baja | 5 archivos |
| 12 | Uniformar icono volver | EDITAR | Baja | 6 archivos |
| 13 | Accesibilidad basica | EDITAR | Baja | Todos |
