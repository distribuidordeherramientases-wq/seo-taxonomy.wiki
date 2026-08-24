Welcome to the seo-taxonomy wiki!# SEO Taxonomy

### Arquitectura SEO y gestión semántica para catálogos WooCommerce

SEO Taxonomy es un plugin para WordPress y WooCommerce orientado a catálogos de productos grandes o complejos en los que la estructura tradicional de categorías deja de ser suficiente para organizar simultáneamente el catálogo, la navegación y la arquitectura SEO.

El proyecto nace de una idea sencilla:

> **La estructura comercial de un catálogo no tiene por qué ser exactamente la misma que su arquitectura SEO.**

SEO Taxonomy permite separar ambas capas y construir una estructura SEO explícita, manteniendo WooCommerce como fuente principal de los productos.

---

## ¿Qué problema intenta resolver?

En una tienda WooCommerce convencional, las categorías de producto suelen terminar haciendo demasiadas cosas a la vez:

- organizar productos;
- construir menús;
- definir URLs;
- estructurar la navegación;
- agrupar productos comercialmente;
- representar intenciones de búsqueda;
- construir páginas SEO;
- determinar relaciones entre contenidos.

Esto funciona bien en catálogos pequeños.

A medida que el catálogo crece, aparecen problemas: categorías creadas únicamente por SEO, árboles demasiado profundos, productos difíciles de clasificar, duplicidad de páginas y una dependencia excesiva entre la organización comercial y la estrategia de contenidos.

SEO Taxonomy introduce una capa adicional para separar esas responsabilidades.

---

# Arquitectura SEO

La estructura principal puede representarse así:

```text
Cluster
└── Hub primario
    └── Hub secundario
        └── Categoría WooCommerce
            └── Producto


Cluster

Representa una gran área temática del catálogo.

Ejemplo:

Herramientas eléctricas
Hub primario

Agrupa grandes familias dentro de un cluster.

Herramientas de corte
Hub secundario

Representa una intención o familia más específica.

Sierras
Categoría WooCommerce

Continúa siendo una categoría real del catálogo.

Sierras circulares
Producto

El producto continúa siendo gestionado por WooCommerce.

Relaciones explícitas

La arquitectura no depende únicamente de la relación padre/hijo de las categorías de WordPress.

SEO Taxonomy almacena relaciones explícitas entre los distintos niveles:

cluster
   ↓
hub primario
   ↓
hub secundario
   ↓
categoría
   ↓
productos

Esto permite modificar la arquitectura SEO sin necesidad de reconstruir completamente la organización comercial del catálogo.

Semántica de producto

Además de saber en qué categoría está un producto, SEO Taxonomy intenta responder otras preguntas:

¿Qué es?
¿Qué función tiene?
¿Para qué se utiliza?
¿Pertenece a alguna plataforma o ecosistema?
¿Existe un subtipo que ayude a diferenciarlo?

Para ello se utiliza un vocabulario semántico propio.

TIPO

Describe qué es el producto.

Ejemplos:

Taladro percutor
Disco de corte
Compresor
Batería
Guante de protección

Cada producto debe tener un TIPO principal.

ROL

Describe la función general que desempeña el producto dentro del catálogo.

Los roles principales son:

Herramienta
Equipamiento
Accesorio
Consumible
Repuesto

TIPO y ROL están relacionados entre sí para mantener una clasificación coherente.

APLICACIÓN

Describe para qué puede utilizarse el producto.

Ejemplos:

Perforación y fijación
Instalación fotovoltaica
Corte y mecanizado
Lijado y preparación de superficies
Tuberías, drenaje y desatasco

Un producto puede disponer de varias aplicaciones.

PLATAFORMA

Representa ecosistemas o plataformas compatibles.

Es especialmente útil en productos relacionados con herramientas a batería.

Ejemplos:

Makita LXT 18V
Bosch Professional 18V
DeWALT XR 18V
Milwaukee M18
Metabo 18V
Festool 18V
FEIN AMPShare 18V
SUBTIPO

Permite añadir una clasificación más concreta cuando aporta información útil respecto al TIPO principal.

La intención no es etiquetar todo indiscriminadamente, sino mantener un vocabulario controlado y reutilizable.

Semántica y atributos no son lo mismo

SEO Taxonomy diferencia dos tipos de información.

Información semántica
TIPO
ROL
APLICACIÓN
PLATAFORMA
SUBTIPO

Explica qué es un producto y cómo se relaciona conceptualmente con otros productos.

Información técnica
Potencia
Voltaje
Peso
Diámetro
Capacidad
Longitud
Material
etc.

Describe las características técnicas del producto.

Ambas capas pueden utilizarse conjuntamente, pero se almacenan y gestionan de forma independiente.

Plantillas

SEO Taxonomy incorpora un sistema propio de plantillas para distintos contextos de WordPress y WooCommerce.

Entre los contextos gestionados se encuentran:

Cluster
Hub primario
Hub secundario
Categoría
Producto
Tienda
Búsqueda
Carrito
Checkout
404

El objetivo es separar la lógica SEO y la estructura de contenidos del constructor visual o tema utilizado.

El proyecto comenzó utilizando Divi como parte importante de la capa de presentación, pero progresivamente la arquitectura y el renderizado se trasladaron al propio plugin.

De esta manera, la estructura SEO puede mantenerse aunque cambie el tema o el constructor visual.

Relaciones editoriales

La arquitectura SEO y la presentación editorial son conceptos diferentes.

Por ejemplo, un Cluster puede pertenecer estructuralmente a una determinada rama, pero el administrador puede decidir qué categorías concretas quiere destacar visualmente dentro de esa página.

SEO Taxonomy permite mantener ambas capas separadas:

ESTRUCTURA SEO
Cluster → Hub → Hub → Categoría

PRESENTACIÓN EDITORIAL
Categorías, tarjetas y enlaces que queremos mostrar

Esto evita modificar la arquitectura simplemente para cambiar la presentación de una página.

SEO Search

El proyecto incluye un sistema de búsqueda para WooCommerce capaz de utilizar tanto datos tradicionales como la nueva capa semántica.

Puede utilizar información como:

Título
SKU
Categorías
Atributos
TIPO
ROL
APLICACIÓN
PLATAFORMA
SUBTIPO

También se están desarrollando filtros avanzados basados en el vocabulario semántico.

Esto permite avanzar hacia una navegación por características e intención de uso, no únicamente por categorías.

Importación y exportación

SEO Taxonomy incluye herramientas para trabajar con catálogos grandes.

El sistema permite exportar productos incluyendo información procedente de diferentes capas:

WooCommerce
+
Arquitectura SEO
+
Vocabulario semántico
+
Atributos técnicos
+
Datos de proveedor

También permite trabajar con subconjuntos del catálogo utilizando filtros por jerarquía.

Proveedores y sincronización

El proyecto incluye un subsistema orientado a importar y sincronizar catálogos de proveedores.

El objetivo es disponer de un flujo común independientemente de cómo entregue los datos cada proveedor.

De forma conceptual:

Proveedor
    ↓
CSV / API / scraper / fuente externa
    ↓
Normalización
    ↓
Motor de importación
    ↓
Comparación
    ↓
Supplier Sync
    ↓
WooCommerce

Algunos procesos externos pueden ejecutarse fuera de WordPress y devolver posteriormente la información normalizada al plugin.

Esto evita utilizar WordPress para tareas pesadas que pueden ejecutarse de forma más eficiente en otros entornos.

Diagnóstico

Uno de los objetivos del proyecto es que el propio sistema pueda explicar qué partes del catálogo o de la instalación necesitan atención.

Se han desarrollado comprobaciones sobre:

Código del plugin
Plantillas
WordPress
WooCommerce
Productos
Categorías
Arquitectura SEO
Indexación
Contenido
FAQs
Atributos
Redirecciones
Sitemaps
Enlazado interno
Proveedores
Importaciones

El diagnóstico no pretende modificar automáticamente todo lo que considera incorrecto.

Su función principal es detectar, clasificar y presentar problemas para poder revisarlos de forma controlada.

Auditoría y operaciones seguras

Trabajar con miles de productos hace especialmente importante poder saber qué modificó el sistema.

Por este motivo, el proyecto incorpora progresivamente mecanismos para:

Registrar operaciones
Registrar cambios
Crear snapshots
Identificar el origen de una modificación
Mantener trazabilidad
Preparar rollback

El objetivo es evitar modificaciones masivas difíciles de auditar o revertir.

Un proyecto desarrollado sobre un catálogo real

SEO Taxonomy no nació como una demostración aislada.

Se está desarrollando y probando sobre un catálogo WooCommerce real con más de 13.000 productos.

Esto ha condicionado muchas decisiones del proyecto:

evitar operaciones masivas innecesarias;
procesar información por lotes;
separar datos semánticos de WordPress;
utilizar vocabularios controlados;
incorporar diagnósticos;
mantener trazabilidad;
preparar mecanismos de rollback;
diseñar herramientas que puedan trabajar con catálogos grandes.
Evolución del proyecto

El proyecto ha pasado por varias etapas.

Categorías WooCommerce
        ↓
Jerarquías basadas en categorías
        ↓
Presentación mediante Divi
        ↓
Clusters y Hubs
        ↓
Relaciones SEO explícitas
        ↓
Sistema propio de plantillas
        ↓
Separación respecto al constructor visual
        ↓
Importación / Exportación
        ↓
Motor de proveedores
        ↓
Vocabulario semántico
        ↓
TIPO / ROL / APLICACIÓN / PLATAFORMA / SUBTIPO
        ↓
Búsqueda y filtros semánticos
        ↓
Diagnóstico
        ↓
Auditoría y rollback

El proyecto continúa en desarrollo.

Estado del proyecto

SEO Taxonomy se encuentra actualmente en desarrollo activo.

Algunas partes son estables y se utilizan sobre un catálogo real, mientras que otras continúan evolucionando.

El repositorio utiliza GitHub Issues para registrar:

errores;
mejoras;
nuevas funcionalidades;
refactorizaciones;
tareas pendientes.

Las Issues abiertas representan trabajo real del proyecto y no únicamente una hoja de ruta teórica.

Contribuciones

El proyecto está siendo preparado para permitir colaboración externa.

Son bienvenidas contribuciones relacionadas con:

Código
Documentación
Pruebas
Informes de errores
Ideas
Optimización
UX
WordPress
WooCommerce
SEO técnico
Arquitectura de información

Antes de contribuir, consulta el archivo CONTRIBUTING.md del repositorio.

También puedes revisar las Issues abiertas para conocer problemas y mejoras actualmente en estudio.

Filosofía del proyecto

SEO Taxonomy parte de varios principios:

WooCommerce debe seguir siendo la fuente de verdad del producto.

La arquitectura SEO no debe depender completamente del árbol comercial de categorías.

La semántica del producto debe poder evolucionar independientemente de su presentación.

Los atributos técnicos y los conceptos semánticos son capas diferentes.

Las operaciones masivas deben poder auditarse y, siempre que sea posible, revertirse.

Un sistema para catálogos grandes debe ser capaz de detectar sus propios problemas.

Objetivo

El objetivo de SEO Taxonomy no es sustituir WooCommerce.

Es añadir sobre WooCommerce una capa especializada para trabajar con:

arquitectura SEO, semántica de producto, relaciones, navegación, plantillas, búsqueda y mantenimiento de catálogos complejos.

El proyecto seguirá evolucionando a medida que se prueben nuevas ideas sobre catálogos reales.

SEO Taxonomy — estructura el catálogo para las personas, los buscadores y las máquinas.


Una cosa que sí conservaría al final es esa última frase:

**“SEO Taxonomy — estructura el catálogo para las personas, los buscadores y las máquinas.”**

Funciona bastante bien como pequeño *claim* del proyecto porque resume las tres cosas que estás intentando juntar: **navegación humana + SEO + estructura de datos**.

Con esa sola página, aunque no vuelvas a tocar la Wiki durante meses, **ya no parece una sección abandonada o creada por accidente**. Y si algún día quieres ampliarla, simplemente conviertes apartados como “Arquitectura SEO” o “Vocabulario semántico” en páginas independientes.