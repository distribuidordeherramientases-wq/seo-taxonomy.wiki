# Ojeador

Observa el mercado externo por categorías y productos mediante Google Shopping.

## Pestañas
1. **Análisis y recomendaciones**
2. **Posición de precio**
3. **Comparador de productos**
4. **Operación y consultas**

La posición de precio utiliza tres estados operativos: competitivo, dentro de mercado y desfavorable.

Acciones principales: **Continuar / actualizar mercado**, **Detener**, **Recalcular**, filtros y exportaciones JSON.

<!-- SEO-TAXONOMY-MANUAL:Ojeador:START -->

## Manual operativo

Ojeador analiza el mercado por categorías utilizando Google Shopping y señales internas.

## Pestañas

- Análisis y recomendaciones
- Posición de precio
- Comparador de productos
- Operación y consultas

## Análisis y recomendaciones

Resume qué está diciendo el mercado y separa bloqueos operativos de recomendaciones comerciales.

## Posición de precio

Clasifica los productos con comparación fiable mediante un semáforo comercial.

Filtros disponibles:

- producto o SKU;
- proveedor;
- categoría;
- estado de precio;
- impresiones mínimas;
- orden;
- filas.

Acciones:

- **Aplicar filtros** — **[Consulta]**
- **Limpiar productos** — **[Consulta]**
- **Exportar JSON precios** — **[Exporta]**

Interpretación recomendada:

- **Verde**: precio objetivo competitivo frente al mercado comparable.
- **Amarillo**: precio dentro o cerca del mercado; puede requerir modulación.
- **Rojo**: precio objetivo poco competitivo; revisar margen o negociar proveedor.
- Sin color comercial: falta una comparación suficientemente fiable.

## Comparador de productos

Filtros:

- categoría;
- producto / marca / modelo;
- comercio;
- precio mínimo;
- precio máximo;
- rating mínimo;
- reviews mínimas;
- orden;
- filas;
- solo con descuento.

La tabla muestra categoría, producto, comercio, precio, descuento, rating/reviews, posición y fecha de observación.

## Operación y consultas

Incluye:

- estado de cada shopping_query;
- log de consultas;
- clave SerpApi;
- intervalo de actualización;
- categorías por paso;
- tiempo de reutilización de consulta;
- límite mensual local;
- mantenimiento automático.

Acciones:

- **Detener** — **[Proceso]**
- **Continuar / actualizar mercado** — **[Proceso][API]**
- **Guardar** — **[Guarda]**
- **Exportar JSON análisis** — **[Exporta]**
- **Exportar JSON completo (auditoría)** — **[Exporta]**
- **Exportar log JSON** — **[Exporta]**

El JSON de análisis debe utilizarse para decisiones; el JSON completo está orientado a auditoría y diagnóstico.

---

<!-- SEO-TAXONOMY-MANUAL:Ojeador:END -->
