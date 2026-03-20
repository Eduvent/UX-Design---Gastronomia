# UX Design - Gastronomía (Dashboard IA para restaurantes peruanos)

## Estilo Visual (de dashboard.html)
- Tailwind + Space Grotesk/Inter, deep-black bg, electric-cyan accents
- Header: "Hola, Chef [Nombre]", fecha PE, status pulse-glow
- Cards: min-w-[280px] charcoal rounded-2xl, FontAwesome icons
- Bottom-nav: house/POS/stock/robot/menu (active: electric-cyan)
- Responsive: mobile-first, hide-scrollbar, no overflow issues

## Estructura Flujos (ver flujo_vistas.md)
- Home: KPIs carousel + Alertas GastronomIA (cost/inventory/recomendaciones)
- POS: mesas + orders
- Stock: products/invoices/shopping-list
- Cada botón acción → dialog/modal (ej: "Ajustar Precio", "Ver Lista")

## Comandos Claude
/ui-review → Escanea gaps: pantallas faltantes, botones sin dialog, inconsistencias
/missing-screens [path] → Genera HTML faltante (ej: pos/mesa/index.html)
/add-dialog [file] [button] → Agrega modal a botón específico

## Verificación Auto
- Siempre compara con home/index.html como reference
- Chequea: responsive (viewport), accesibilidad (contraste), IA elements (forecast/chat)
