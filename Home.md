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
