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

Agrupa herramientas de campañas y redes sociales cuando están activas.

Las subpestañas pueden variar según los módulos cargados. Entre los servicios registrados actualmente se encuentran campañas y social/programador.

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
