## **Comentarista**

### **Qué es**

**Comentarista** es el módulo que permite asociar a los productos opiniones y contenidos externos sin mezclarlos con las reseñas propias de WooCommerce.

Cada registro queda relacionado con el **ID del producto**.

### **Qué puede almacenar**

- **Comentarios y reseñas externas**
- **Vídeos de YouTube**
- **TikTok**
- **Instagram**
- **Artículos y otros enlaces**

Los comentarios se almacenan en nuestra base de datos junto con información como **autor, fecha, fuente, valoración y URL de origen**.

Los vídeos y publicaciones externas almacenan principalmente su **URL y datos necesarios para mostrarlos en la ficha**.

### **Cómo se añaden**

Los contenidos pueden incorporarse:

- **Manualmente desde Comentarista**
- Mediante **importación CSV** desde Importar / Exportar
- Mediante scripts externos que generen posteriormente un CSV compatible

**Comentarista no realiza scraping automáticamente.**

### **Cobertura**

La sección **Cobertura** permite conocer qué productos tienen contenido externo.

Los productos se clasifican en:

- **0 evidencias:** sin cobertura
- **1–4:** cobertura baja
- **5–10:** cobertura media
- **Más de 10:** cobertura alta

También se muestra por separado cuántos comentarios, YouTube, TikTok o Instagram tiene cada producto.

### **Uso en la ficha de producto**

La plantilla puede representar cada contenido de forma diferente:

- Comentario → **reseña textual**
- YouTube → **vídeo**
- TikTok / Instagram → **publicación social**
- Artículo / enlace → **referencia externa**

Las opiniones externas deben aparecer siempre diferenciadas de las **opiniones de clientes de nuestra propia tienda**.

### **Principio del sistema**

**Comentarista almacena y gestiona evidencias externas. La forma de obtenerlas es independiente del módulo.**