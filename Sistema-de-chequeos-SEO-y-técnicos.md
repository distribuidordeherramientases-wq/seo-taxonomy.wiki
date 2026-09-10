
El sistema de chequeos de SEO Taxonomy es la capa de control y diagnóstico encargada de comprobar de forma periódica el estado técnico, funcional y SEO de la web. Su objetivo no es únicamente detectar errores visibles, sino verificar de forma estructurada que los distintos componentes del sitio continúan funcionando correctamente a medida que evolucionan WordPress, WooCommerce, las plantillas, los proveedores y la infraestructura.

El sistema combina comprobaciones ejecutadas directamente desde WordPress con procesos externos que utilizan GitHub Actions y workers. Esto permite separar las comprobaciones rápidas o locales de los trabajos que requieren recorrer un número elevado de URLs, hacer peticiones HTTP o controlar cuidadosamente la carga generada sobre el servidor.

Chequeos generales del sistema

Los chequeos generales evalúan diferentes áreas del proyecto: integridad del plugin, disponibilidad de archivos y módulos, configuración de WordPress y WooCommerce, indexación, sitemap, robots.txt, datos estructurados, respuesta HTTP, contenido, catálogo y otras condiciones necesarias para el correcto funcionamiento del sitio.

Cada comprobación genera un estado y una evidencia asociada. Los resultados se clasifican según su importancia para poder distinguir entre errores críticos, incidencias importantes, avisos y comprobaciones correctas.

El sistema intenta basar cada diagnóstico en evidencia concreta. Por ejemplo, el chequeo de indexación consulta directamente robots.txt, el estado de publicación de WordPress, páginas públicas representativas y el sitemap. Los resultados se incorporan posteriormente al diagnóstico general del sistema.

El informe global consolida los resultados para evitar contar varias veces una misma incidencia y proporciona una puntuación general del estado del proyecto.

Chequeos masivos de páginas, posts e imágenes

Páginas, entradas e imágenes disponen además de un sistema de comprobación masiva independiente.

Cada uno utiliza un workflow específico de GitHub:

page-health.yml
post-health.yml
image-health.yml

WordPress mantiene el inventario de elementos que deben comprobarse y registra cuáles están pendientes, comprobados, correctos o presentan incidencias. Los workers se ejecutan mediante GitHub Actions y devuelven posteriormente los resultados a WordPress a través de la API REST.

El funcionamiento normal está diseñado para realizar un chequeo completo del inventario. WordPress no limita artificialmente el número total de páginas, posts o imágenes enviados al proceso. La regulación de la carga corresponde al worker y al Gestor de procesos.

Esto permite que un chequeo iniciado una sola vez continúe hasta cubrir todos los elementos pendientes sin necesidad de lanzar manualmente bloques sucesivos.

Control de velocidad y workers

El Gestor de procesos permite establecer la capacidad con la que deben trabajar los chequeos remotos.

La concurrencia, el número de workers y los intervalos entre peticiones se envían al runner dentro de la configuración control. De esta forma es posible aumentar o reducir la velocidad de los chequeos sin modificar el número total de elementos que deben comprobarse.

La arquitectura separa por tanto dos conceptos:

Cobertura
Todos los elementos que deben ser comprobados.

Velocidad
Ritmo al que el worker procesa esos elementos.

Esto es especialmente importante en inventarios grandes, ya que permite completar auditorías extensas sin saturar el servidor web.

El Test de carga seguro constituye una excepción. Este modo utiliza deliberadamente una muestra limitada de URLs porque su finalidad es comprobar qué nivel de concurrencia soporta correctamente la infraestructura antes de aplicar esa configuración a un chequeo completo.

Inventario y cobertura

Cada área mantiene información sobre el progreso del chequeo. En la interfaz pueden consultarse el número de elementos activos, comprobados, pendientes, correctos y con errores, además del porcentaje de cobertura.

También se conserva información sobre la última ejecución, su estado, duración, número de elementos procesados y posibles errores.

Esto permite diferenciar claramente entre:

"No se han encontrado errores"

y

"No se ha comprobado todavía todo el inventario"

La cobertura es por tanto una parte fundamental del diagnóstico.

Filosofía del sistema

Los chequeos están diseñados como una infraestructura de vigilancia permanente.

No deben utilizarse únicamente cuando aparece un problema. Su valor principal está en poder ejecutar las mismas comprobaciones de forma repetible después de cambios de código, actualizaciones, despliegues, modificaciones SEO o cambios de infraestructura.

El sistema responde principalmente a la pregunta:

¿Está la web funcionando y configurada como esperamos?

Para responder a otra pregunta diferente —¿estamos mejorando nuestra presencia y rendimiento en Google?— existe el módulo Analista.

Analista SEO

Analista es la capa de interpretación del sistema SEO. Mientras que los chequeos técnicos buscan errores, configuraciones incorrectas o elementos que requieren intervención, Analista estudia la evolución real del sitio y transforma los datos disponibles en una lectura orientada a decisiones.

Su objetivo es responder de forma sencilla a tres preguntas:

Dónde estamos → cómo estamos evolucionando → hacia dónde debemos dirigir el trabajo.

Por este motivo el módulo se organiza alrededor de las vistas Dónde estamos, Comparación y Hacia dónde vamos.

Fuentes de información

Analista combina datos procedentes de varias fuentes.

La principal fuente de rendimiento orgánico es Google Search Console, desde donde se obtienen impresiones, posición media, consultas y páginas visibles. También puede incorporar información de Google Analytics 4, búsquedas internas de la web y datos propios de la estructura del catálogo.

El módulo está preparado para que una fuente pueda no estar disponible. Por ejemplo, si una instalación de STAGING no dispone de conexión con GA4 o Search Console, esa ausencia no debe impedir que el resto del informe pueda utilizarse.

Indicadores principales

En la vista principal se muestran los indicadores que permiten obtener rápidamente una fotografía del periodo analizado.

El Índice de visibilidad es una métrica propia basada en la distribución de posiciones del sitio.

Las impresiones indican cuántas veces Google ha mostrado alguna URL del dominio en los resultados de búsqueda.

La posición media permite observar la evolución general del ranking. En esta métrica una reducción del valor representa normalmente una mejora.

Las keywords visibles representan las consultas diferentes para las que el sitio ha obtenido impresiones durante el periodo.

Las páginas visibles indican cuántas URLs distintas del sitio han aparecido en Search Console.

El CTR relaciona los clics recibidos con las impresiones obtenidas.

Cuando GA4 está disponible, también se incorporan las sesiones registradas por Analytics.

Finalmente, las búsquedas internas permiten observar qué intentan encontrar los usuarios dentro de la propia tienda y cuántas de esas búsquedas no producen resultados.

Estas métricas se generan directamente en la vista principal de Analista.

Comparación temporal

Una cifra aislada tiene un valor limitado. Por ello Analista compara el periodo seleccionado con el periodo anterior equivalente.

Así puede mostrar si aumentan o disminuyen las impresiones, si mejora la posición media, si aparecen más consultas, si crece el número de páginas visibles o si el CTR evoluciona de forma positiva o negativa.

El objetivo no es únicamente mostrar datos, sino aportar contexto.

Por ejemplo, una caída temporal de clics puede interpretarse de forma muy diferente si simultáneamente las impresiones y el número de páginas visibles están creciendo. En ese escenario podría existir una fase de expansión de visibilidad antes de que las nuevas URLs alcancen posiciones capaces de generar tráfico significativo.

Visibilidad y distribución de posiciones

Analista no utiliza exclusivamente la posición media.

El sistema estudia también la distribución de las consultas entre diferentes rangos de posiciones. Esa información permite construir el índice de visibilidad y detectar movimientos que una media global puede ocultar.

Una web puede mantener prácticamente la misma posición media y, sin embargo, estar acumulando numerosas keywords entre las posiciones 11 y 30. Ese escenario tiene especial interés porque indica que existe un conjunto creciente de consultas próximas a entrar en la primera página.

El módulo utiliza precisamente la distribución de posiciones como una de las bases de su índice propio de visibilidad.

Lectura estratégica

Analista debe utilizarse como una herramienta de tendencia y priorización, no como un sustituto de Search Console o Analytics.

Search Console proporciona los datos originales. Analista los reorganiza y los relaciona con información propia del proyecto para ofrecer una lectura más directa.

El interés principal está en detectar patrones como crecimiento de impresiones, aumento de keywords visibles, incorporación de nuevas páginas a los resultados, desplazamientos de posiciones, pérdida de CTR o aparición de oportunidades SEO.

La información se utiliza posteriormente para decidir dónde concentrar el trabajo: mejorar páginas ya próximas al Top 10, reforzar categorías, revisar contenido con visibilidad pero CTR bajo, desarrollar búsquedas que todavía no tienen una respuesta adecuada o detectar áreas del catálogo que Google todavía no está descubriendo suficientemente.

Relación entre Analista y los chequeos

Chequeos y Analista cumplen funciones diferentes pero complementarias.

CHEQUEOS
¿Está todo funcionando correctamente?
¿Existen errores técnicos?
¿La web puede rastrearse e indexarse?
¿Hay problemas en páginas, posts o imágenes?

ANALISTA
¿Está creciendo nuestra visibilidad?
¿Para cuántas búsquedas aparecemos?
¿Cuántas páginas está mostrando Google?
¿Estamos ganando o perdiendo posiciones?
¿Dónde existen oportunidades de crecimiento?

Un sitio técnicamente perfecto no garantiza crecimiento SEO. Del mismo modo, una web puede estar creciendo en Google mientras mantiene incidencias técnicas que terminarán limitando ese crecimiento.

La combinación de ambas capas permite controlar tanto la salud del sistema como su evolución orgánica real.