# Expense Tracker

[English](README.md) · [Español](README.es.md)

Los gastos de un viaje terminan repartidos entre tickets de papel, el resumen de la tarjeta y una nota del teléfono que nadie actualiza. Expense Tracker da a cada viaje o etapa un solo lugar para cargar gastos y ver totales y rankings por categoría al instante. Está pensado para viajeros y grupos chicos que necesitan control multimoneda y opcionalmente compartirlo sin armar un backend. Cargás los gastos a mano o subís una captura para que Tesseract.js los detecte por OCR, revisás las filas en un modal y cambiás entre varios trackers con cotizaciones configurables. El resultado es un solo `index.html` con localStorage, sincronización opcional con JSONBin y respaldo/importación en JSON.

## Funcionalidades

- **Multi-tracker**: varios trackers en paralelo, con uno activo a la vez.
- **Multi-moneda**: BRL / ARS / USD con cotizaciones configurables y una moneda principal para el hero.
- **OCR**: subís una captura o foto de movimientos; Tesseract.js detecta renglones que revisás antes de importar.
- **Hero**: total en la moneda principal, desglose en otras monedas y cantidad de paradas visitadas. Ya no muestra el resumen de ruta ni los promedios.
- **Itinerario**: recorrido entre destinos con kilómetros totales y por tramo, ruta confirmada y la lista de lugares que ya estuviste. El contador de paradas incluye todos los lugares visitados, tengan o no coordenadas; las distancias usan solo las que las tienen. Los lugares nuevos se agregan desde un menú expandible. El mapa ya no se usa; las coordenadas se aprovechan para calcular distancias.
- **Dashboard**: filtros por año, mes, lugar, categoría, moneda pagada, nota y orden; totales en ARS/BRL/USD, promedio por día y por mes (gastos contados divididos por los días efectivamente viajados según las fechas de los lugares; sin contar gastos generales ni las categorías excluidas en Configuración), gráfico por categoría, ranking de gasto por lugar y tarjetas visuales de “dónde se gastó” por lugar y categoría, que se acomodan sin scroll horizontal. Debajo de los totales aparecen dos bloques: el primero muestra el gasto por día con las exclusiones del bloque 1 y el total gastado en el viaje; el segundo muestra otro gasto por día y su total excluyendo además las categorías del bloque 2 (Rolé y Cosas necesarias por defecto). El historial completo queda solo en Gastos. Los lugares y meses desplegables salen de los datos cargados y los filtros de año, mes y lugar también aplican al historial de Gastos.
- **Categorías**: al renombrar una categoría se actualizan también todos los gastos guardados y las exclusiones del promedio.
- **Configuración**: se abre con el botón ⚙ arriba, fuera de las pestañas. Ahí se eligen las categorías que excluye cada uno de los dos bloques de promedios.
- **Estética**: paleta crema/bordo/negro/blanco, tipografía disruptiva y bordes y sombras duras estilo trash.
- **Nube opcional**: sincronización con JSONBin con tu Bin ID y API key. Sin configuración, todo queda local.
- **Respaldo**: exportá e importá todos los trackers en un archivo JSON.

## Cómo usarlo

Abrí `index.html` con doble clic o servilo local:

```bash
python3 -m http.server
# http://localhost:8000
```

1. Creá un tracker y elegí su moneda principal.
2. Cargá gastos a mano o subí una captura para OCR. Después de agregar un gasto, el formulario conserva la fecha elegida para que sigas cargando el mismo mes.
3. Revisá el recorrido y los lugares visitados en Itinerario, los totales y el historial en Gastos y los totales, promedios y filtros del Dashboard.
4. Ajustá cotizaciones, monedas y categorías desde el botón ⚙; renombrar una categoría actualiza los gastos anteriores.
5. Opcionalmente configurá JSONBin para sincronizar, o descargá el respaldo JSON.

> El OCR carga Tesseract.js desde CDN con idiomas español y portugués, así que el primer uso necesita internet.

[Read in English](README.md)
