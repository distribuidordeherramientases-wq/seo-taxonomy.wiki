
Objetivo

El plugin SEO Taxonomy dispone de un sistema propio de plantillas que decide qué archivo PHP debe renderizar cada tipo de página del sitio.

El sistema separa tres conceptos que no deben confundirse:

Registro de la plantilla en base de datos: define qué plantilla existe y cómo debe utilizarse.
Archivo PHP de la plantilla: contiene el código que genera la página.
Resolución de plantilla: determina qué plantilla debe cargarse para la URL que está visitando el usuario.

La existencia del archivo PHP por sí sola no hace que una plantilla se utilice. La plantilla debe estar correctamente registrada, activa y ser resoluble por el cargador.

Componentes principales
Registro de plantillas

Las plantillas se registran en:

wp_seo_templates

Esta tabla actúa como catálogo y configuración del sistema.

Entre sus campos principales están:

template_key
template_name
template_file
is_active
template_type
is_public
is_assignable
assignment_mode
display_order
description
device_variants_enabled

template_key es la identidad lógica de la plantilla y es especialmente importante. El código no debería depender del nombre visible de la plantilla, sino de esta clave.

Ejemplos:

front_page
shop
single_product
taxonomy_product_cat
cart
checkout
search
cluster
hub_primary
hub_secondary

template_file indica el archivo PHP principal asociado:

shop                 → template-shop.php
single_product       → template-product.php
taxonomy_product_cat → template-category.php
front_page           → template-front.php
Archivos PHP

Los archivos de plantilla se encuentran en:

seo-system/templates/

Por ejemplo:

template-shop.php
template-product.php
template-category.php
template-front.php
template-cart.php
template-checkout.php

El archivo principal es siempre la referencia registrada en wp_seo_templates.

No se debe asignar directamente una variante móvil o de escritorio a una página.

Plantillas por dispositivo

Una plantilla puede disponer de tres archivos:

template-product.php
template-product-mobile.php
template-product-desktop.php

La misma estructura se utiliza para tienda, categorías y otras plantillas que soporten variantes.

Cuando:

device_variants_enabled = 1

el sistema puede resolver automáticamente la versión correspondiente al dispositivo.

Conceptualmente:

template-product.php
        │
        ├── móvil       → template-product-mobile.php
        │
        └── escritorio  → template-product-desktop.php

La plantilla principal sigue siendo template-product.php.

Las variantes:

template-product-mobile.php
template-product-desktop.php

son archivos secundarios y no deben convertirse en asignaciones independientes.

Esto es importante porque evita crear dos sistemas de asignaciones distintos para móvil y escritorio. En el Gestor de Plantillas la interfaz muestra precisamente la plantilla principal y, cuando procede, sus secundarias por dispositivo.

Cómo se selecciona una plantilla

El responsable de decidir qué plantilla se carga es:

includes/template-loader.php

El cargador identifica el contexto de WordPress/WooCommerce y solicita la template_key correspondiente.

Por ejemplo:

Portada                 → front_page
Tienda WooCommerce      → shop
Producto individual     → single_product
Categoría de producto   → taxonomy_product_cat
Carrito                 → cart
Checkout                → checkout
Búsqueda                → search

El flujo general es:

URL solicitada
      ↓
WordPress / WooCommerce identifica el contexto
      ↓
template-loader.php
      ↓
busca la template_key en wp_seo_templates
      ↓
comprueba que está activa
      ↓
resuelve variante móvil/escritorio si procede
      ↓
carga el archivo PHP efectivo

Por tanto, una plantilla puede existir físicamente y estar registrada correctamente y, aun así, no cargarse si el template-loader.php no contempla ese contexto.

Esto ocurrió, por ejemplo, cuando la plantilla de tienda existía pero faltaba la resolución correspondiente a is_shop(). Este tipo de fallo debe detectarse mediante los tests funcionales del plugin y no únicamente comprobando que existe el archivo PHP.

Dos tipos de asignación
Plantillas automáticas

Hay páginas cuyo tipo puede determinarse directamente por el contexto de WordPress o WooCommerce.

Por ejemplo:

Producto
Categoría de producto
Tienda
Carrito
Checkout
Búsqueda
404
Portada

Estas plantillas no necesitan que un administrador asigne manualmente cada URL.

El sistema identifica la petición y selecciona automáticamente su template_key.

Para este tipo de plantilla normalmente se utiliza:

assignment_mode = automatic
Plantillas asignables

Otras plantillas pueden utilizarse en páginas concretas de la arquitectura SEO.

Por ejemplo:

cluster
hub_primary
hub_secondary
landing
corporate_page

Estas pueden asignarse desde Gestor de Plantillas → Asignación a páginas.

Una página se asigna siempre a una plantilla principal. Las variantes móvil y escritorio pertenecen a dicha plantilla y nunca se asignan de forma independiente.

La pantalla del gestor muestra las páginas actualmente asignadas y las disponibles para cada plantilla.

Gestor de Plantillas

La administración se realiza desde:

SEO Taxonomy
→ Gestor de Plantillas

El gestor está organizado en varias pestañas.

Asignación a páginas

Permite asociar las plantillas asignables con las páginas correspondientes.

También muestra si una plantilla utiliza renderizado específico para teléfono y ordenador.

Archivos de plantilla

Permite revisar los archivos físicos asociados a cada plantilla.

Debe mantenerse la correspondencia:

registro de BBDD
        ↕
archivo PHP existente

Modificar un archivo no modifica el registro de la plantilla y modificar el registro no modifica automáticamente el PHP.

Disponibilidad y activación

Controla qué plantillas forman parte actualmente del sistema y cuáles están activas.

Una plantilla con:

is_active = 0

no debe ser utilizada por el cargador aunque su archivo exista.

PRO y STAGING

El código de las plantillas forma parte del plugin y debe distribuirse mediante Git/GitHub y las releases.

La configuración almacenada en wp_seo_templates, sin embargo, es estado de base de datos.

Por esta razón se diferencian:

CÓDIGO
GitHub → STAGING → release → PRO

CONFIGURACIÓN DE PLANTILLAS
PRO → STAGING mediante sincronización controlada

El objetivo es que STAGING pueda reproducir exactamente la configuración real de las plantillas de producción sin realizar una copia completa de la base de datos.

Sincronización PRO → STAGING

El Gestor de Plantillas dispone de una pestaña específica:

PRO → STAGING

Su función es copiar exclusivamente wp_seo_templates de producción hacia staging.

No debe copiar:

productos
pedidos
usuarios
páginas
seo_nodes
asignaciones de contenido
otras tablas
archivos PHP

La conexión con producción debe utilizar las credenciales de solo lectura configuradas en el sistema Importar/Exportar. La configuración existente mantiene conexiones diferenciadas para Producción y Staging.

La dirección permitida es:

PRO
hosting160568eu_kAqx7hSq.wp_seo_templates
                ↓
             copia
                ↓
STAGING
hosting160568eu_ZcwwyvP1.wp_seo_templates

Nunca se debe escribir en PRO desde esta función.

Antes de sustituir los registros de STAGING debe crearse un backup de su tabla actual.

La copia debe hacerse siempre especificando las columnas por nombre. No debe utilizarse:

INSERT INTO tabla
SELECT * FROM otra_tabla;

porque dos instalaciones pueden tener las mismas columnas en diferente orden.

Procedimiento para crear o modificar una plantilla

Cuando se crea una plantilla nueva hay que verificar conjuntamente su registro, sus archivos y su resolución.

El procedimiento es:

1. Crear el archivo PHP principal.
2. Crear mobile/desktop si la plantilla los necesita.
3. Registrar la template_key en wp_seo_templates.
4. Configurar template_file.
5. Activar la plantilla.
6. Configurar si admite variantes por dispositivo.
7. Decidir si es automática o asignable.
8. Si es automática, añadir/revisar su resolución en template-loader.php.
9. Si es asignable, comprobar que aparece correctamente en el Gestor.
10. Ejecutar los tests del plugin.
11. Probar móvil y escritorio en STAGING.

No debe considerarse terminada una plantilla simplemente porque el PHP exista.

Regla importante sobre template_key

La template_key forma parte del contrato entre la base de datos y el código.

Por ejemplo, si el loader busca:

seo_template_get_registered_template('single_product');

tener únicamente una fila denominada:

product

no garantiza que funcione.

Por eso las claves no deben renombrarse, duplicarse o eliminarse sin revisar previamente el código que las consume.

Los nombres visibles sí pueden ser descriptivos; las claves deben mantenerse estables.

Validación antes de una release

El sistema de tests debe comprobar dos niveles distintos.

Primero, la integridad estática:

archivo existe
archivo es legible
PHP tiene sintaxis válida
plantilla está registrada
plantilla está activa

Y después, la integridad funcional:

la URL puede resolverse
HTTP responde correctamente
la plantilla esperada realmente se ejecuta
el contenido esperado aparece en HTML

El test actual ya distingue algunas comprobaciones de navegación real: por ejemplo, una categoría y un producto representativos pueden validarse mediante HTTP y comprobación del contenido renderizado.

La condición para aprobar una release no debería ser simplemente:

"template-shop.php existe"

sino:

/tienda/
→ responde correctamente
→ el loader selecciona shop
→ se ejecuta template-shop
→ se utiliza la variante correcta para el dispositivo
Principio de diseño

La arquitectura debe mantener siempre esta separación:

wp_seo_templates
        =
qué plantilla debe utilizarse

template-loader.php
        =
cuándo debe utilizarse

seo-system/templates/*.php
        =
cómo se renderiza

template-manager.php
        =
cómo se administra

Esta separación permite modificar el diseño de una plantilla sin alterar las asignaciones, modificar una asignación sin editar el PHP y validar de forma independiente el registro, el routing y el renderizado.

GitHub es la fuente de verdad del código. PRO es la referencia operativa de configuración de wp_seo_templates, y STAGING debe reproducir esa configuración cuando se necesite probar una release antes de producción.