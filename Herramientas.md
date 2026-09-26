# Herramientas

La pantalla agrupa utilidades avanzadas.

| Herramienta | Función |
|---|---|
| Taxonomy | Gestión de taxonomía SEO |
| Templates | Plantillas |
| Search | Configuración del buscador |
| Redirects | Redirecciones |
| Marketing | Marketing |
| Data Table | Vista tabular |
| Clean DB | Limpieza de base de datos |
| Import / Export | Importación y exportación |
| Procesos | Estado y velocidad de procesos |
| Logística | Pedidos ↔ proveedores |
| Conexiones con proveedores | Google, Amazon, Cloudflare, GitHub y servicios compartidos |
| FAQs | Preguntas frecuentes |
| Estado del servidor | Diagnóstico |
| Plugin Validation | Pruebas internas |
| Menu Manager | Gestión de menús |

Los módulos independientes pueden añadir tarjetas adicionales.

<!-- SEO-TAXONOMY-MANUAL:Herramientas:START -->

## Manual operativo

Ruta: **SEO Taxonomy → Herramientas**

Herramientas presenta accesos a módulos avanzados.

## 12.1 Taxonomy

Pestañas:

- Gestión SEO
- Taxonomía
- Semántica

Gestiona clusters, hubs, relaciones y reasignación estructural.

La tabla de reasignación permite cambiar el Hub actual de una categoría.

**Modificar** — **[Modifica]** la posición de la categoría dentro de la arquitectura.

## 12.2 Templates

Pestañas:

- Asignación a páginas
- Archivos de plantilla
- Disponibilidad y activación
- PRO → STAGING

Controles destacados:

- **Activar plantilla específica para teléfono y ordenador** — **[Guarda]**
- **Guardar modo por dispositivo** — **[Guarda]**
- **Guardar asignaciones y modo de renderizado** — **[Guarda]**
- **Subir y registrar principal** — **[Guarda]**
- **Registrar archivo principal** — **[Guarda]**
- **Guardar disponibilidad y activación** — **[Guarda]**
- **Copiar PRO → STAGING** — **[Modifica]**

La sincronización PRO → STAGING exige confirmación y puede reemplazar el registro de plantillas del entorno destino.

## 12.3 Search

Configura el buscador del sitio.

Entre los campos detectados se encuentran:

- resultados por página;
- página de resultados;
- parámetro de consulta;
- mínimo de caracteres de autocompletado;
- límite de autocompletado;
- límite de búsqueda fuzzy;
- sinónimos;
- claves meta adicionales;
- layout predeterminado;
- columnas del grid;
- taxonomía de marca;
- texto para resultados vacíos.

Los cambios son **[Guarda]** configuración del buscador.

## 12.4 Redirects

Gestor de redirecciones.

Campos de alta:

- URL origen
- URL destino
- Tipo

Incluye búsqueda, diagnóstico, hits, último uso y acciones.

Funciones:

- importar;
- exportar;
- analizar;
- importar solo nuevas;
- revisar registros señalados;
- añadir nueva redirección.

Una redirección debe apuntar a un destino semánticamente válido. Evitar cadenas y destinos artificiales.

## 12.5 Marketing

Ruta: **SEO Taxonomy → Herramientas → Marketing**

Marketing agrupa la gestión comercial del sitio. Las pestañas dependen de los módulos activos, pero actualmente incluye, entre otras, **Campañas**, **Redes sociales / Programador** y opciones de estilo visual.

Consultar también la página específica [Marketing](MARKETING.md).

### Campañas

Ruta: **SEO Taxonomy → Herramientas → Marketing → Campañas**

La pantalla organiza las campañas en cuatro grupos:

- **En curso**
- **Próximas**
- **Finalizadas**
- **Deshabilitadas**

Cada tarjeta muestra nombre, edición, periodo, número de productos, tipo de campaña y recurrencia.

#### Nueva campaña

**Nueva campaña** — **[Guarda]** crea una campaña nueva.

Campos principales:

- **Nombre**: nombre comercial de la campaña.
- **Edición**: normalmente el año o identificador de edición.
- **Tipo**: calendario comercial, táctica/puntual o producto estrella.
- **Repetición**: no recurrente, anual o nueva edición manual.
- **Creatividad social**: plantilla utilizada por las publicaciones automáticas de campaña.
- **Inicio / Fin**: periodo de vigencia.
- **Campaña habilitada**: permite que el sistema aplique/restaure precios conforme a las fechas.

Una campaña existente mantiene **Identificador** (`campaign_key`) y **Serie** (`series_key`) como referencias internas estables.

**Guardar cambios** — **[Modifica]** actualiza la campaña existente. Si cambian las fechas, se validan posibles solapamientos de sus productos con otras campañas.

#### Productos de la campaña

La tabla de productos muestra:

- producto y SKU;
- precio habitual;
- oferta actual;
- precio de campaña;
- estado **Aplicado**;
- casilla **Quitar**.

**Guardar productos y precios** — **[Modifica]** actualiza los precios de campaña y elimina únicamente los productos marcados para quitar.

Si un producto tenía el precio de campaña aplicado, retirarlo provoca primero la restauración segura de su oferta anterior.

#### Añadir productos

El catálogo no se carga completo. Utilizar **Buscar por nombre o SKU**.

La búsqueda permite seleccionar varios productos y definir su **Precio campaña**.

**Añadir seleccionados** — **[Guarda]** añade los productos o actualiza su precio si ya estaban en la campaña.

Los productos variables quedan fuera de esta versión del flujo.

Un mismo producto no puede participar simultáneamente en campañas habilitadas con periodos solapados.

#### Importar / Exportar campañas

La exportación completa admite **JSON** y **CSV** e incluye tanto la campaña como sus productos.

El formato actual distingue registros mediante:

- `record_type=campaign`
- `record_type=product`

Los registros de producto pueden incluir:

- `campaign_key`;
- `product_id`;
- `sku`;
- `campaign_price`;
- `position`.

La importación realiza alta/actualización por `campaign_key`.

**Importar / actualizar** — **[Guarda][Modifica]** procesa campañas y productos.

Comportamiento predeterminado:

- crea campañas inexistentes;
- actualiza campañas existentes;
- añade productos nuevos;
- actualiza precio y posición de productos ya asociados;
- **no elimina** productos que falten en el archivo;
- **no elimina** campañas ausentes del archivo.

La casilla **Sustituir completamente los productos de las campañas incluidas** cambia este comportamiento: para las campañas que contienen filas de producto en el archivo, los productos no declarados se retiran de la campaña.

El importador mantiene compatibilidad con archivos antiguos que solo contenían calendario. También detecta automáticamente filas de producto antiguas sin `record_type` cuando contienen datos como `product_id`, SKU o `campaign_price`.

La resolución de producto utiliza primero `product_id` y puede utilizar SKU como respaldo.

#### Crear nueva edición

**Crear nueva edición (+1 año)** — **[Guarda]** crea una nueva campaña de la misma serie desplazada un año.

No copia productos ni precios. La nueva edición se completa de forma independiente.

#### Gestión de la campaña

**Vaciar productos** — **[Elimina]** retira todos los productos de la campaña, pero conserva la campaña y su configuración.

Antes de retirar productos con precio aplicado, el sistema intenta restaurar su oferta anterior.

**Eliminar campaña** — **[Elimina]** elimina definitivamente la campaña y sus relaciones con productos.

Antes del borrado:

1. cancela las tareas programadas de aplicación/restauración;
2. restaura los precios de campaña que sigan aplicados;
3. elimina las relaciones con productos;
4. elimina la campaña.

La interfaz solicita confirmación antes de ejecutar estas acciones.

#### Aplicación y restauración de precios

Cuando una campaña habilitada entra en vigor, el sistema guarda una instantánea de la oferta anterior del producto y aplica:

- precio de campaña;
- fecha de inicio;
- fecha de finalización.

Al finalizar o deshabilitar la campaña intenta restaurar la oferta anterior.

Como protección, si durante la campaña alguien cambia manualmente el precio y ya no coincide con el precio de campaña, la restauración no pisa ese cambio manual.

#### Recomendación de operación

Para cambios masivos:

1. exportar la campaña actual si se necesita respaldo;
2. preparar el CSV/JSON;
3. probar primero en staging;
4. importar en modo fusión;
5. revisar productos, precios y fechas;
6. utilizar **Sustituir completamente** solo cuando el archivo sea deliberadamente la lista definitiva;
7. promover a producción después de validar el resultado.


## 12.6 Data Table

Pestañas:

- Resumen
- Explorar tablas
- Exportar / Backup
- Operaciones

Permite consultar tablas del sistema, filtrar filas, exportar CSV/SQL, crear backups y revisar operaciones.

**Revertir** — utiliza el historial de operaciones cuando existe rollback disponible.

## 12.7 Clean DB

Herramienta de diagnóstico y limpieza.

Incluye controles de integridad para:

- relaciones SEO;
- nodos sin objeto WordPress activo;
- duplicados;
- productos con múltiples ámbitos;
- jerarquía de categorías;
- restablecimiento manual de objetos SEO.

Acciones de limpieza deben ejecutarse después de revisar los registros detectados.

También ofrece exportación de BBDD y backup de WordPress o de las tablas SEO System.

## 12.8 Import / Export

Gestiona importaciones, exportaciones, proveedores, recetas, colas y catálogos.

La interfaz depende del tipo de entidad y del proveedor seleccionado.

Regla de uso: **cargar → validar → revisar → ejecutar → comprobar resultado**.

No iniciar dos importaciones incompatibles sobre el mismo conjunto de datos.

## 12.9 Procesos

Pestañas base:

- Procesos
- Gestor de workers

Otros módulos pueden registrar pestañas adicionales.

El gestor supervisa estado, velocidad y carga de procesos automáticos. Los controles de arrancar, parar, pausar o reanudar actúan sobre el proceso correspondiente, no sobre el catálogo completo.

## 12.10 Logística

Subáreas visibles:

- Gestión de pedidos
- Transporte

La gestión de pedidos cruza:

- pedido;
- estado;
- Object ID;
- producto WooCommerce;
- cantidad;
- proveedor;
- ID/SKU del proveedor;
- producto proveedor;
- compra.

Su finalidad es facilitar la tramitación de compras a proveedor a partir de pedidos WooCommerce.

## 12.11 Conexiones con proveedores

Centraliza credenciales y conexiones reutilizadas por varios módulos.

Incluye actualmente servicios como Cloudflare, Google, GitHub Actions, Amazon y otras conexiones activadas por módulos.

Consultar [Conexiones y credenciales](CONEXIONES-CREDENCIALES.md).

## 12.12 FAQs

Pestañas:

- Hubs SEO
- Categorías
- Productos
- Informe

Funciones principales:

- crear FAQ;
- editar FAQ;
- activar/desactivar;
- ordenar;
- buscar y filtrar;
- revisar duplicadas;
- revisar huérfanas;
- limpiar copias;
- analizar cobertura, calidad e interacción.

Acciones destructivas:

- **Eliminar copias seleccionadas**
- **Eliminar todas las copias**
- **Eliminar copias del grupo**
- **Eliminar seleccionadas**
- **Eliminar todas las huérfanas**

La relación técnica por ID no implica por sí sola que una FAQ esté mal asociada. Las detecciones semánticas deben revisarse antes de reasignar o eliminar.

## 12.13 Estado del servidor

Pestañas:

- Resumen
- PHP
- MySQL
- WordPress
- Seguridad
- Servidor
- WooCommerce
- Rendimiento
- Logs

**Ejecutar chequeo completo** — **[Proceso]** guarda una referencia completa y permite calcular tendencia.

**Rotar secreto** — **[Modifica]** el secreto utilizado por el monitor externo y obliga a actualizar el secreto correspondiente en GitHub.

## 12.14 Plugin Validation

Ejecuta comprobaciones internas del plugin. Debe utilizarse como diagnóstico y no como sustituto de una revisión funcional cuando una prueba señala un problema.

## 12.15 Menu Manager

Gestiona elementos de menú administrados por SEO Taxonomy.

Antes de retirar una entrada, comprobar que no sea necesaria para la navegación pública o administrativa.

---

<!-- SEO-TAXONOMY-MANUAL:Herramientas:END -->
