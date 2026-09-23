<html>
<body>
<!--StartFragment--><h1 data-section-id="1wn9l09" dir="auto" data-start="0" data-end="32" class="PDq2pG_selectionAnchorContainer">Integración con Redes Sociales<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<p dir="auto" data-start="34" data-end="301">El módulo de <strong data-start="47" data-end="65">Redes Sociales</strong> de SEO System permite distribuir contenidos de <code data-start="113" data-end="144">DistribuidordeHerramientas.es</code> hacia distintas plataformas sociales desde WordPress, manteniendo el control sobre qué contenido se publica, en qué red, con qué plantilla y en qué momento.</p>
<p dir="auto" data-start="303" data-end="514">El objetivo no es convertir WordPress en una herramienta de gestión de redes sociales genérica, sino integrar las redes como <strong data-start="428" data-end="513">canales de distribución del contenido editorial y comercial generado en la tienda</strong>.</p>
<p dir="auto" data-start="516" data-end="616">Actualmente el sistema trabaja o está preparando integración con <strong data-start="581" data-end="615">Facebook, LinkedIn y Pinterest</strong>.</p>
<hr data-start="618" data-end="621">
<h2 data-section-id="v01n37" dir="auto" data-start="623" data-end="639">Estado actual</h2>
<div dir="auto" class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Red | Estado | Uso previsto
-- | -- | --
Facebook | ✅ Operativa | Publicación de posts y landings
LinkedIn | 🟠 Integración preparada / API pendiente de aprobación | Contenido profesional y B2B
Pinterest | 🟠 Cuenta Business activa / API pendiente / catálogo en preparación | Catálogo de productos + contenido editorial
Instagram | ⚪ No integrado actualmente | Posible fase futura
YouTube | ⚪ No integrado actualmente | Uso independiente para vídeo

</div></div>
<hr data-start="1128" data-end="1131">
<h1 data-section-id="14iuspa" dir="auto" data-start="1133" data-end="1143">Facebook</h1>
<p dir="auto" data-start="1145" data-end="1247">Facebook es actualmente la integración social más avanzada y se encuentra <strong data-start="1219" data-end="1246">operativa en producción</strong>.</p>
<p dir="auto" data-start="1249" data-end="1297">SEO System se conecta con la página corporativa:</p>
<p dir="auto" data-start="1299" data-end="1332"><strong data-start="1299" data-end="1332">Distribuidordeherramientas.es</strong></p>
<p dir="auto" data-start="1334" data-end="1358">mediante la API de Meta.</p>
<h3 data-section-id="1qq8jry" dir="auto" data-start="1360" data-end="1382">Funciones actuales</h3>
<p dir="auto" data-start="1384" data-end="1410">El sistema puede publicar:</p>
<ul data-start="1412" data-end="1563">
<li data-section-id="1otnukh" data-start="1412" data-end="1436">
entradas de WordPress;
</li>
<li data-section-id="15y82nx" data-start="1437" data-end="1458">
páginas y landings;
</li>
<li data-section-id="17w9roa" data-start="1459" data-end="1478">
imagen destacada;
</li>
<li data-section-id="1cbztbc" data-start="1479" data-end="1488">
título;
</li>
<li data-section-id="1lk2iq9" data-start="1489" data-end="1500">
extracto;
</li>
<li data-section-id="1hw0wz0" data-start="1501" data-end="1523">
enlace hacia la web;
</li>
<li data-section-id="183yttu" data-start="1524" data-end="1563">
textos generados mediante plantillas.
</li>
</ul>
<p dir="auto" data-start="1565" data-end="1598">Existen dos modos de publicación:</p>
<h3 data-section-id="msjpbe" dir="auto" data-start="1600" data-end="1631">Publicación mediante enlace</h3>
<p dir="auto" data-start="1633" data-end="1753">Facebook recibe el texto y la URL del contenido y genera la vista previa mediante los metadatos Open Graph de la página.</p>
<h3 data-section-id="1ehtoee" dir="auto" data-start="1755" data-end="1790">Publicación mediante fotografía</h3>
<p dir="auto" data-start="1792" data-end="1927">SEO System publica directamente la <strong data-start="1827" data-end="1847">imagen destacada</strong> del contenido como fotografía e incorpora el texto y el enlace correspondiente.</p>
<p dir="auto" data-start="1929" data-end="2045">Actualmente se utiliza preferentemente este segundo método porque proporciona una presencia visual mayor en el feed.</p>
<p dir="auto" data-start="2047" data-end="2162">La conexión con Facebook ha sido probada correctamente y ya se han realizado publicaciones reales desde SEO System.</p>
<hr data-start="2164" data-end="2167">
<h1 data-section-id="61y169" dir="auto" data-start="2169" data-end="2189">Programador social</h1>
<p dir="auto" data-start="2191" data-end="2302">SEO System dispone de un <strong data-start="2216" data-end="2249">Programador de Redes Sociales</strong> independiente de la publicación normal de WordPress.</p>
<p dir="auto" data-start="2304" data-end="2324">Permite seleccionar:</p>
<ul data-start="2326" data-end="2397">
<li data-section-id="idd1m4" data-start="2326" data-end="2338">
contenido;
</li>
<li data-section-id="15v1h2z" data-start="2339" data-end="2352">
red social;
</li>
<li data-section-id="1eokqre" data-start="2353" data-end="2361">
fecha;
</li>
<li data-section-id="163f9l3" data-start="2362" data-end="2369">
hora;
</li>
<li data-section-id="299qwv" data-start="2370" data-end="2397">
plantilla de publicación.
</li>
</ul>
<p dir="auto" data-start="2399" data-end="2467">Cada combinación contenido/red genera una publicación independiente.</p>
<p dir="auto" data-start="2469" data-end="2495">Esto permite, por ejemplo:</p>
<pre class="overflow-visible! px-0!" data-start="2497" data-end="2610"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Artículo A
 ├── Facebook → lunes 10:00
 ├── LinkedIn → miércoles 11:00
 └── Pinterest → viernes 10:30</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="2612" data-end="2705">De esta forma no es necesario publicar simultáneamente el mismo contenido en todas las redes.</p>
<p dir="auto" data-start="2707" data-end="2910">También se está orientando el sistema hacia una planificación editorial por lotes mediante importación/exportación CSV, manteniendo al mismo tiempo la posibilidad de programar contenidos individualmente.</p>
<hr data-start="2912" data-end="2915">
<h1 data-section-id="li0jzr" dir="auto" data-start="2917" data-end="2938">Plantillas sociales</h1>
<p dir="auto" data-start="2940" data-end="3006">Las publicaciones se generan a partir de plantillas configurables.</p>
<p dir="auto" data-start="3008" data-end="3054">Entre las variables disponibles se encuentran:</p>
<pre class="overflow-visible! px-0!" data-start="3056" data-end="3146"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{titulo}
{extracto}
{fecha}
{url}
{sitio}
{autor}
{tipo}
{categorias}
{imagen}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="3148" data-end="3195">Esto permite utilizar estilos diferentes según:</p>
<ul data-start="3197" data-end="3245">
<li data-section-id="15v1h2z" data-start="3197" data-end="3210">
red social;
</li>
<li data-section-id="vlct0p" data-start="3211" data-end="3222">
entradas;
</li>
<li data-section-id="11bgqsw" data-start="3223" data-end="3233">
páginas;
</li>
<li data-section-id="11mr76a" data-start="3234" data-end="3245">
landings.
</li>
</ul>
<p dir="auto" data-start="3247" data-end="3391">Las URL de destino y determinados elementos técnicos se gestionan independientemente de la plantilla cuando la API de la plataforma lo requiere.</p>
<hr data-start="3393" data-end="3396">
<h1 data-section-id="16aq58c" dir="auto" data-start="3398" data-end="3422">Seguimiento y métricas</h1>
<p dir="auto" data-start="3424" data-end="3471">SEO System registra cada publicación realizada.</p>
<p dir="auto" data-start="3473" data-end="3517">Los informes pueden distinguir estados como:</p>
<pre class="overflow-visible! px-0!" data-start="3519" data-end="3558"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Pendiente
Publicado
Fallido</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="3560" data-end="3656">También se almacenan datos de publicación y, cuando la plataforma lo permite, métricas sociales.</p>
<p dir="auto" data-start="3658" data-end="3811">Los enlaces pueden incorporar seguimiento propio para contabilizar las <strong data-start="3729" data-end="3810">visitas que una publicación social genera hacia DistribuidordeHerramientas.es</strong>.</p>
<p dir="auto" data-start="3813" data-end="3845">El objetivo es poder relacionar:</p>
<pre class="overflow-visible! px-0!" data-start="3847" data-end="3942"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Contenido
   ↓
Red social
   ↓
Publicación
   ↓
Interacciones
   ↓
Visitas a la web</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="3944" data-end="4044">y posteriormente utilizar esos datos para decidir qué contenidos y redes aportan mejores resultados.</p>
<hr data-start="4046" data-end="4049">
<h1 data-section-id="1sidt0g" dir="auto" data-start="4051" data-end="4061">LinkedIn</h1>
<p dir="auto" data-start="4063" data-end="4192">La integración técnica de LinkedIn se encuentra preparada, pero la publicación automática depende de la autorización de LinkedIn.</p>
<p dir="auto" data-start="4194" data-end="4221">Se ha creado la aplicación:</p>
<p dir="auto" data-start="4223" data-end="4253"><strong data-start="4223" data-end="4253">Distribuidordeherramientas</strong></p>
<p dir="auto" data-start="4255" data-end="4312">y se ha asociado correctamente con la página corporativa.</p>
<p dir="auto" data-start="4314" data-end="4356">La página ha sido verificada por LinkedIn.</p>
<p dir="auto" data-start="4358" data-end="4512">Actualmente está solicitada la autorización de <strong data-start="4405" data-end="4433">Community Management API</strong>, necesaria para poder publicar mediante API en nombre de la página de empresa.</p>
<p dir="auto" data-start="4514" data-end="4521">Estado:</p>
<pre class="overflow-visible! px-0!" data-start="4523" data-end="4789"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Aplicación LinkedIn          ✅
Página corporativa           ✅
Asociación app/página        ✅
Página verificada            ✅
OAuth preparado              ✅
Community Management API     ⏳ En revisión
Publicación automática       ⏳ Pendiente de autorización</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="4791" data-end="4895">Una vez concedido el acceso, LinkedIn quedará integrado con el mismo Programador utilizado por Facebook.</p>
<p dir="auto" data-start="4897" data-end="5018">El objetivo principal de LinkedIn será la distribución de contenido <strong data-start="4965" data-end="4986">B2B y profesional</strong>, especialmente relacionado con:</p>
<ul data-start="5020" data-end="5213">
<li data-section-id="1qx2l08" data-start="5020" data-end="5049">
herramientas profesionales;
</li>
<li data-section-id="1awhcbc" data-start="5050" data-end="5062">
industria;
</li>
<li data-section-id="1v8b85j" data-start="5063" data-end="5074">
talleres;
</li>
<li data-section-id="197m79v" data-start="5075" data-end="5091">
mantenimiento;
</li>
<li data-section-id="1sqim54" data-start="5092" data-end="5107">
electricidad;
</li>
<li data-section-id="1uv1vyd" data-start="5108" data-end="5123">
construcción;
</li>
<li data-section-id="2cauph" data-start="5124" data-end="5151">
equipamiento empresarial;
</li>
<li data-section-id="vy7iuu" data-start="5152" data-end="5169">
guías técnicas;
</li>
<li data-section-id="4zq2w7" data-start="5170" data-end="5213">
comparativas y contenidos especializados.
</li>
</ul>
<hr data-start="5215" data-end="5218">
<h1 data-section-id="1vk1wc0" dir="auto" data-start="5220" data-end="5231">Pinterest</h1>
<p dir="auto" data-start="5233" data-end="5329">Pinterest tendrá una integración diferente porque se utilizarán <strong data-start="5297" data-end="5328">dos canales complementarios</strong>.</p>
<h2 data-section-id="14tmvn4" dir="auto" data-start="5331" data-end="5358">1. Catálogo de productos</h2>
<p dir="auto" data-start="5360" data-end="5476">Está previsto entregar a Pinterest el catálogo completo de WooCommerce, actualmente superior a <strong data-start="5455" data-end="5475">13.000 productos</strong>.</p>
<p dir="auto" data-start="5478" data-end="5536">No se pretende publicar manualmente producto por producto.</p>
<p dir="auto" data-start="5538" data-end="5626">SEO System generará un <strong data-start="5561" data-end="5606">feed de catálogo compatible con Pinterest</strong>, que podrá incluir:</p>
<pre class="overflow-visible! px-0!" data-start="5628" data-end="5749"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>ID
Título
Descripción
URL
Imagen
Precio
Disponibilidad
Marca
Tipo de producto
Categoría
Etiquetas comerciales</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="5751" data-end="5846">La jerarquía propia de DistribuidordeHerramientas.es podrá trasladarse al campo <code data-start="5831" data-end="5845">product_type</code>:</p>
<pre class="overflow-visible! px-0!" data-start="5848" data-end="5920"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Cluster
   &gt;
Hub primario
   &gt;
Hub secundario
   &gt;
Categoría</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="5922" data-end="5930">Ejemplo:</p>
<pre class="overflow-visible! px-0!" data-start="5932" data-end="6030"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Automoción
&gt;
Taller mecánico
&gt;
Diagnóstico y electrónica de vehículos
&gt;
Escáneres OBD2</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="6032" data-end="6138">De esta forma Pinterest recibe un catálogo estructurado y no simplemente una colección plana de productos.</p>
<p dir="auto" data-start="6140" data-end="6224">El feed se actualizará periódicamente desde WooCommerce para mantener sincronizados:</p>
<ul data-start="6226" data-end="6300">
<li data-section-id="17pf27s" data-start="6226" data-end="6234">
altas;
</li>
<li data-section-id="1c60irs" data-start="6235" data-end="6243">
bajas;
</li>
<li data-section-id="1tkrzgi" data-start="6244" data-end="6254">
precios;
</li>
<li data-section-id="1lp0loz" data-start="6255" data-end="6263">
stock;
</li>
<li data-section-id="1i49fjg" data-start="6264" data-end="6275">
imágenes;
</li>
<li data-section-id="17bvymj" data-start="6276" data-end="6283">
URLs;
</li>
<li data-section-id="w6o5go" data-start="6284" data-end="6300">
clasificación.
</li>
</ul>
<p dir="auto" data-start="6302" data-end="6382">Pinterest podrá utilizar estos datos para generar y distribuir <strong data-start="6365" data-end="6381">Product Pins</strong>.</p>
<hr data-start="6384" data-end="6387">
<h2 data-section-id="1kr1ttv" dir="auto" data-start="6389" data-end="6414">2. Contenido editorial</h2>
<p dir="auto" data-start="6416" data-end="6468">Los posts y landings seguirán un circuito diferente:</p>
<pre class="overflow-visible! px-0!" data-start="6470" data-end="6569"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>WordPress
   ↓
SEO System
   ↓
Programador social
   ↓
Pinterest API
   ↓
Pin editorial</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="6571" data-end="6609">Estos Pines utilizarán principalmente:</p>
<ul data-start="6611" data-end="6734">
<li data-section-id="17w9roa" data-start="6611" data-end="6630">
imagen destacada;
</li>
<li data-section-id="1cbztbc" data-start="6631" data-end="6640">
título;
</li>
<li data-section-id="6f705a" data-start="6641" data-end="6655">
descripción;
</li>
<li data-section-id="13hnq89" data-start="6656" data-end="6686">
categorías o palabras clave;
</li>
<li data-section-id="16un0q2" data-start="6687" data-end="6707">
URL del contenido;
</li>
<li data-section-id="11z7vw9" data-start="6708" data-end="6734">
tablero correspondiente.
</li>
</ul>
<p dir="auto" data-start="6736" data-end="6874">Mientras la API no esté disponible, determinadas publicaciones pueden realizarse manualmente o mediante las herramientas CSV de Pinterest.</p>
<hr data-start="6876" data-end="6879">
<h2 data-section-id="1fn3nq2" dir="auto" data-start="6881" data-end="6903">Estado de Pinterest</h2>
<p dir="auto" data-start="6905" data-end="6917">Actualmente:</p>
<pre class="overflow-visible! px-0!" data-start="6919" data-end="7299"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Cuenta Business Pinterest      ✅
Perfil corporativo             ✅
Aplicación Developer creada    ✅
App ID asignado                ✅
Trial API                      ⏳ Pendiente de aprobación
Publicación vía API            ⏳ Pendiente
Catálogo de productos          🛠 En preparación
Publicación manual             ✅ Disponible
Carga mediante CSV             ✅ Disponible</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="7301" data-end="7424">También se prevé contactar con soporte de Pinterest debido al tiempo transcurrido con la solicitud de acceso API pendiente.</p>
<hr data-start="7426" data-end="7429">
<h1 data-section-id="6m0crq" dir="auto" data-start="7431" data-end="7454">Arquitectura prevista</h1>
<p dir="auto" data-start="7456" data-end="7490">La arquitectura social final será:</p>
<pre class="overflow-visible! px-0!" data-start="7492" data-end="8188"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                    SEO SYSTEM
                        │
            ┌───────────┴───────────┐
            │                       │
      CONTENIDO EDITORIAL        PRODUCTOS
            │                       │
     Posts / Landings           WooCommerce
            │                       │
      Programador Social       Feed Pinterest
            │                       │
     ┌──────┼──────┐                │
     │      │      │                ▼
 Facebook LinkedIn Pinterest   Catálogo Pinterest
     │      │      │                │
     ▼      ▼      ▼                ▼
 Publicaciones sociales        Product Pins
            │
            ▼
 DistribuidordeHerramientas.es</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="8190" data-end="8409">La filosofía del sistema es mantener <strong data-start="8227" data-end="8280">el control de la publicación dentro de SEO System</strong>, evitando depender innecesariamente de plugins externos pesados que añadan procesos, cron jobs o tareas permanentes al servidor.</p>
<p dir="auto" data-start="8411" data-end="8647">Las APIs oficiales se utilizan cuando aportan una ventaja clara, mientras que procesos masivos —como el catálogo de Pinterest— se diseñan mediante feeds estáticos y trabajos controlados para reducir consumo de CPU y conexiones externas.</p>
<h2 data-section-id="t8hbxf" dir="auto" data-start="8649" data-end="8660">Objetivo</h2>
<p dir="auto" data-start="8662" data-end="8822">La integración social pretende convertir las redes sociales en una capa adicional de distribución del ecosistema de contenidos de DistribuidordeHerramientas.es:</p>
<pre class="overflow-visible! px-0!" data-start="8824" data-end="9043"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Catálogo + conocimiento + contenido
                ↓
           SEO System
                ↓
 Search + Social + Shopping
                ↓
          Tráfico cualificado
                ↓
             Tienda</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="9045" data-end="9252" data-is-last-node="" data-is-only-node="">Facebook ya se encuentra operativo. LinkedIn y Pinterest son las siguientes integraciones en proceso de activación, manteniendo una arquitectura común de <strong data-start="9199" data-end="9251">plantillas, programación, seguimiento y medición</strong>.</p><!--EndFragment-->
</body>
</html>