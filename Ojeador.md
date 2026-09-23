```markdown
# Ojeador

## Descripción

**Ojeador** es el módulo de inteligencia de mercado del sistema SEO desarrollado para `distribuidordeherramientas.es`.

Su función es observar de forma automatizada qué productos, precios y vendedores aparecen en el mercado para las categorías comerciales del catálogo, utilizando principalmente resultados estructurados de **Google Shopping** obtenidos mediante SerpApi.

Ojeador no pretende copiar catálogos externos ni sustituir a los proveedores. Su objetivo es generar una **base de conocimiento de mercado propia** que permita comparar la oferta externa con el catálogo interno y apoyar decisiones comerciales, de pricing, catálogo, SEO y promoción.

---

## Objetivo

Ojeador intenta responder preguntas como:

- ¿Qué productos está mostrando Google para una categoría?
- ¿Qué precios existen actualmente en el mercado?
- ¿Qué comercios aparecen con mayor frecuencia?
- ¿Cuál es el rango de precios habitual?
- ¿Qué productos o tipos de producto dominan una categoría?
- ¿Nuestro catálogo está bien alineado con lo que busca el mercado?
- ¿Tenemos productos con precios especialmente competitivos?
- ¿Existen productos con mucho potencial que deberíamos promocionar?
- ¿Podemos estar perdiendo ventas por precio, catálogo o posicionamiento?

El objetivo final no es únicamente recopilar precios, sino convertir información externa en **inteligencia comercial utilizable**.

---

## Estrategia: Category First

Ojeador utiliza actualmente una estrategia **Category First**.

En lugar de realizar una consulta por cada producto del catálogo, realiza una consulta representativa por categoría.

Esto es especialmente importante en un catálogo de más de 13.000 productos, donde una estrategia producto a producto tendría un coste de consultas excesivo.

El flujo básico es:

    Categoría WooCommerce
            ↓
    shopping_query aprobada
            ↓
      Google Shopping
            ↓
     resultados de mercado
            ↓
       normalización
            ↓
        base de datos
            ↓
    inteligencia comercial

Una única consulta puede proporcionar decenas de productos del mercado, lo que permite obtener una muestra significativa utilizando muy pocas consultas.

---

## Categorías elegibles

Ojeador no consulta indiscriminadamente todas las entidades del sistema.

Una categoría debe cumplir los siguientes requisitos:

- Ser una taxonomía WooCommerce `product_cat`.
- Tener al menos un producto.
- Disponer de un mapping de Google Schema con estado `approved`.
- Tener una `shopping_query` explícitamente aprobada.

Por tanto, quedan excluidos:

- Clusters.
- Hubs primarios.
- Hubs secundarios.
- Posts.
- Páginas.
- Categorías vacías.
- Categorías pendientes de revisión.
- Categorías sin consulta comercial aprobada.

---

## Priorización

El número de categorías del catálogo es superior al número de consultas disponibles cada mes, por lo que Ojeador debe decidir qué categorías estudiar primero.

Actualmente utiliza este orden de prioridad:

1. Categorías que todavía no disponen de una primera consulta válida.
2. Clics registrados por Analista durante los últimos 28 días.
3. Impresiones registradas por Analista.
4. Número de productos existentes en la categoría.
5. Antigüedad de la última observación.

Esto permite concentrar los recursos disponibles en las categorías con mayor actividad o mayor importancia comercial.

---

## Fuente de datos

La fuente principal actual es:

**Google Shopping → SerpApi**

Ojeador utiliza resultados estructurados y no realiza scraping directo del HTML de los comercios.

Para cada consulta intenta recuperar todos los bloques comerciales disponibles en la respuesta:

- `shopping_results`
- `categorized_shopping_results`
- `inline_shopping_results`
- `featured_shopping_results`

Los resultados se combinan, normalizan y deduplican antes de almacenarse.

Ojeador no realiza actualmente paginación ni múltiples variaciones automáticas de una misma búsqueda con el objetivo de evitar un consumo innecesario de consultas.

---

## Información almacenada

Cuando Google proporciona la información, Ojeador puede almacenar:

- Google Product ID.
- Immersive Product token.
- GTIN / EAN.
- MPN.
- Marca.
- Modelo.
- Título.
- Descripción o snippet.
- Comercio.
- Precio actual.
- Precio anterior.
- Moneda.
- Información comercial adicional.
- Rating.
- Número de reseñas.
- Imagen.
- URL del producto.
- Posición dentro de los resultados.
- Categoría de origen.
- Fecha de primera observación.
- Fecha de última observación.
- Fecha de captura.
- JSON original del resultado.

Además de los campos normalizados, se conserva un `raw_json` con la evidencia original proporcionada por la fuente.

Esto permite mejorar posteriormente los algoritmos de extracción sin necesidad de repetir la consulta externa.

---

## Persistencia histórica

Ojeador no está diseñado únicamente para obtener una fotografía puntual.

La intención es construir progresivamente un histórico que permita conocer:

- evolución de precios;
- aparición y desaparición de productos;
- cambios de vendedores;
- permanencia de determinados productos en Google Shopping;
- variación del mercado por categoría;
- evolución de la competitividad del catálogo propio.

De esta forma, los datos obtenidos mediante consultas externas se convierten con el tiempo en un **activo de datos propio**.

---

## Control de consumo

Las consultas externas son un recurso limitado.

Ojeador dispone de mecanismos para:

- controlar el número de consultas realizadas;
- consultar el consumo real del proveedor;
- detenerse al alcanzar el límite configurado;
- reutilizar temporalmente resultados recientes de consultas idénticas;
- registrar cada petición realizada;
- diferenciar consultas locales de consumo real del proveedor.

Cada búsqueda queda registrada en un log técnico con información como:

- categoría;
- consulta utilizada;
- estado;
- HTTP status;
- identificador de búsqueda del proveedor;
- resultados recibidos;
- resultados normalizados;
- resultados almacenados;
- duración;
- errores.

---

## Tratamiento de errores

Ojeador registra de forma diferenciada errores de:

- red;
- HTTP;
- API;
- JSON;
- parsing;
- base de datos;
- límite de consumo;
- consultas inválidas;
- excepciones internas.

Un error en una categoría no debe provocar que el proceso quede atrapado realizando indefinidamente la misma consulta.

---

## Calidad de los datos

Ojeador conserva la información tal como se observa en el mercado.

Esto significa que pueden aparecer:

- precios incorrectos publicados por terceros;
- productos usados o reacondicionados;
- productos parcialmente relacionados con la consulta;
- resultados promocionales;
- outliers;
- datos incompletos.

Estos registros no deben eliminarse automáticamente.

La estrategia consiste en conservar la evidencia original y aplicar posteriormente capas de análisis capaces de distinguir:

    dato observado
          ↓
    dato normalizado
          ↓
    dato comercial válido
          ↓
    outlier / anomalía / resultado secundario

---

## Relación con otros módulos

Ojeador forma parte de una arquitectura mayor.

### Analista

Aporta señales de demanda procedentes principalmente de Search Console y ayuda a determinar qué categorías deberían investigarse primero.

### Auditor

Puede utilizar posteriormente la información de mercado para detectar incoherencias entre catálogo, estructura y oferta real.

### Catálogo

Proporciona los productos propios, precios, stock, proveedores y estructura comercial contra los que se podrá comparar el mercado.

### Clasificador / Google Schema

Define qué categorías están aprobadas y cuál es la `shopping_query` que debe utilizar Ojeador.

---

## Inteligencia de mercado

La evolución natural de Ojeador es dejar de ser únicamente un recolector y convertirse en una capa de **Market Intelligence**.

Ejemplo:

    Google Shopping
          ↓
    mercado observado
          +
    catálogo propio
          +
    Search Console
          +
    precio
          +
    stock
          +
    margen
          ↓
    oportunidad comercial

Esto permitirá detectar escenarios como:

### Producto competitivo

Nuestro precio está por debajo de la mediana del mercado y existe demanda.

→ Candidato a promoción.

### Producto caro

Existe tráfico e interés, pero nuestro precio está claramente por encima del mercado.

→ Revisar precio o proveedor.

### Hueco de catálogo

Existe demanda y numerosos productos externos, pero nuestra oferta es limitada.

→ Evaluar ampliación del catálogo.

### Problema no relacionado con precio

Nuestro precio es competitivo pero el producto no recibe tráfico o no vende.

→ Investigar SEO, confianza, ficha, imagen, transporte u otros factores.

---

## Comparación exacta de productos

Ojeador mantiene preparada una segunda capa orientada a productos concretos.

Cuando exista suficiente interés comercial, podrá utilizar identificadores como:

- GTIN;
- EAN;
- MPN;
- marca + modelo;
- Google Product ID;
- Immersive Product token.

Esto permitiría comparar exactamente el mismo producto entre distintos vendedores.

Actualmente esta estrategia no se utiliza de forma masiva porque un catálogo de más de 13.000 productos requeriría un número excesivo de consultas.

La comparación individual se reserva para futuros productos estratégicos, productos vendidos o referencias de especial interés.

---

## Principio de diseño

Ojeador sigue un principio fundamental:

> **Maximizar el conocimiento obtenido por cada consulta externa.**

Por ello, actualmente se prioriza la amplitud del mercado por categoría frente a la investigación exhaustiva producto por producto.

La API externa proporciona los datos.

El valor de Ojeador consiste en **seleccionarlos, conservarlos, relacionarlos con el catálogo propio y convertirlos en conocimiento comercial acumulativo**.
```
