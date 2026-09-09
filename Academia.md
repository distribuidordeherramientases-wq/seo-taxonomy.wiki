Te propongo este texto como sección de la wiki interna del proyecto, ya redactado para que sirva como definición funcional y criterio de diseño de Academia.
Academia: procedimiento de enseñanza y entrenamiento del Dependiente
Objetivo
Academia es el sistema de formación del Dependiente. Su función no es limitarse a comprobar si el buscador responde correctamente, sino enseñarle previamente el conocimiento del catálogo y comprobar que ha aprendido a utilizarlo antes de que esas consultas lleguen de clientes reales.
El principio del sistema es:
Los clientes no deben entrenar al Dependiente desde cero. Academia debe haberlo entrenado previamente.
Para ello, Academia trabaja sobre una fotografía controlada del catálogo y del contenido canónico de PRO, utilizando Vocabulary como diccionario semántico común entre productos, categorías, páginas, posts y FAQs. �
ACADEMIA-V2.md
El objetivo final no es que Dependiente memorice preguntas concretas, sino que aprenda relaciones entre conceptos, objetos, características y necesidades. De este modo puede resolver posteriormente preguntas nuevas aunque no hayan sido formuladas exactamente de la misma manera durante el entrenamiento.
Fuentes de conocimiento
Academia construye su formación exclusivamente a partir de información canónica del sistema.
Los principales elementos son:
Productos: información propia de WordPress/WooCommerce, categorías, atributos, etiquetas y relaciones con Vocabulary.
Categorías: jerarquía del catálogo, etiquetas y relaciones semánticas con Vocabulary.
Páginas: etiquetas y conceptos definidos mediante Vocabulary.
Posts: etiquetas y conceptos definidos mediante Vocabulary.
FAQs: pregunta y respuesta, pero siempre contextualizadas mediante su propietario.
Vocabulary: diccionario común que define conceptos, grupos, términos, aliases y relaciones semánticas.
Las FAQs tienen además un propietario explícito mediante object_type y object_id: página/hub, categoría de producto o producto. Academia resuelve primero ese propietario y utiliza después su contexto semántico para interpretar correctamente la FAQ. �
ACADEMIA-V2.md
Por tanto, el conocimiento no debe verse como tablas independientes, sino como una red común:
Vocabulary → conceptos → objetos → atributos/etiquetas → relaciones → posibles necesidades del cliente.
Principio pedagógico
Academia debe enseñar relaciones, no respuestas.
Por ejemplo, no debería limitarse a memorizar que una determinada pregunta devuelve el producto X. Debe aprender previamente relaciones como:
cadena de remolque → tipo de producto
remolque y arrastre → aplicación
producto X → carga máxima 2448 kg
producto X → diámetro 8 mm
y posteriormente comprobar que Dependiente es capaz de combinar ese conocimiento para resolver preguntas como:
Necesito una cadena de 8 mm para arrastrar unas 2,4 toneladas.
Si después recibe de un cliente una formulación diferente, debe poder generalizar el conocimiento aprendido.
Aula aislada
La formación se realiza en un aula aislada del conocimiento utilizado por los clientes.
Las búsquedas normales utilizan únicamente conocimiento activo. Durante L1-L7, Academia puede utilizar tanto ese conocimiento activo como las reglas academy_stage correspondientes a la formación actual. Estas reglas permanecen invisibles para los clientes mientras están en fase de aprendizaje. �
ACADEMIA-V2.md
Esto permite que Dependiente aprenda, falle, sea reforzado y vuelva a ser evaluado sin introducir conocimiento todavía no validado en producción.
Cuando una lección termina correctamente y supera su control de calidad, el conocimiento staged puede promocionarse a conocimiento activo. Si la lección no supera el quality gate, ese conocimiento no se convierte en conocimiento operativo. �
ACADEMIA-V2.md
L8 es diferente: funciona como examen cerrado y utiliza solamente conocimiento activo, sin ayuda del aula. �
ACADEMIA-V2.md
Ciclo de enseñanza
El procedimiento deseado para L1-L7 es:
Fuente canónica → preparación del conocimiento → pregunta → respuesta de Dependiente → evaluación → diagnóstico → refuerzo → nueva formulación → validación → consolidación.
Cuando Dependiente falla una pregunta, Academia no debe limitarse a marcarla como incorrecta. Primero debe determinar qué ha fallado.
Puede ser que Dependiente:
no entienda correctamente el lenguaje de la consulta;
entienda la intención, pero no aplique correctamente los filtros;
recupere productos, pero ordene mal el resultado correcto;
solicite una aclaración innecesaria;
no conozca todavía una relación que debe aprender;
o que la propia pregunta preparada por Academia sea defectuosa.
La versión actual diferencia diagnósticos como parser_gap, retrieval_gap, ranking_gap, clarification_gap, curriculum_invalid y technical_error, además del conocimiento resuelto correctamente. �
ACADEMIA-V2.md
Esta distinción es fundamental porque no todos los fallos pertenecen al alumno; algunos pueden pertenecer al profesor.
Progresión del aprendizaje
La formación debe avanzar de lo simple a lo complejo.
Una relación no debería estrenarse directamente dentro de una pregunta con numerosas condiciones. Primero debe comprobarse individualmente y después combinarse con otras.
Una progresión típica puede ser:
Nivel básico
Identificación del objeto, categoría, tipo, rol o concepto.
Nivel fundamental
Una relación semántica más una característica.
Nivel combinado
Dos o más restricciones que Dependiente ya conoce individualmente.
Nivel profundo
Necesidades completas que requieren combinar aplicación, tipo, atributos, plataforma, etiquetas y otros conceptos.
Nivel de generalización
La misma necesidad expresada de formas diferentes, con sinónimos, unidades alternativas o lenguaje menos estructurado.
Nivel de discriminación
Productos muy similares en los que Dependiente debe identificar qué condición elimina o prioriza una opción.
L4 ya adopta explícitamente una progresión foundation → combined → deep. �
ACADEMIA-V2.md
Currículo
Academia organiza la formación en ocho grandes lecciones:
Mapa del catálogo. Categorías, jerarquía y Vocabulary asociado.
Inventario representativo. Reconocimiento del catálogo con diversidad semántica.
TIPO y ROL. Comprensión de qué es cada elemento y qué función desempeña.
Características y necesidades. Aplicaciones, plataformas, subtipos, atributos y etiquetas depuradas, aumentando progresivamente la dificultad.
Posts y páginas. Contenido editorial conectado con el catálogo mediante Vocabulary común.
FAQs contextualizadas. Comprensión de preguntas y respuestas utilizando el contexto semántico de su propietario.
Relaciones cruzadas. Conexiones entre catálogo, contenido editorial y otros objetos que comparten conceptos.
Examen integrado y regresión. Evaluación independiente de lo aprendido en L1-L7 sin apoyo del conocimiento staged. �
ACADEMIA-V2.md
La filosofía general es:
L1-L7 enseñan y consolidan.
L8 examina.
Calidad del temario
Que un dato exista en la base de datos no significa que automáticamente sea adecuado para crear una pregunta docente.
Academia debe seleccionar conocimiento con valor semántico.
Especialmente en las etiquetas, debe evitar utilizar como conceptos docentes valores que sean únicamente:
números aislados;
medidas sin contexto;
duplicados de un atributo;
duplicados de Vocabulary;
información técnica sin capacidad real de modificar una decisión;
ruido procedente de procesos históricos o automatizaciones.
En L4, el generador actual ya descarta etiquetas puramente numéricas, medidas aisladas y etiquetas redundantes con atributos o Vocabulary presentes. También distribuye la selección de forma determinista por todo el catálogo para evitar concentrar el entrenamiento en los primeros IDs. �
ACADEMIA-V2.md
El criterio debe ser siempre:
¿Esta relación puede ayudar a Dependiente a comprender una futura necesidad del cliente?
Si la respuesta es no, no debe formar parte del temario aunque técnicamente exista en el catálogo.
Preparación y auditoría del curso
La preparación del curso debe estar separada de su ejecución.
Academia debe poder generar previamente todas las preguntas previstas y permitir revisar el temario antes de iniciar la formación.
El export de una lección puede realizarse incluso antes de ejecutarla. Contiene las preguntas pendientes, su ground truth, dificultad, diagnósticos disponibles y una auditoría de la distribución del currículo. �
ACADEMIA-V2.md
Este mecanismo permite revisar:
qué fuentes está utilizando Academia;
qué conceptos piensa enseñar;
qué atributos y etiquetas aparecen;
cómo está distribuida la dificultad;
qué objetos están representados;
qué relaciones se están combinando;
y si existen preguntas incorrectas o pedagógicamente débiles.
Por tanto, también se evalúa al profesor.
Aprendizaje mediante los fallos
Durante las primeras generaciones de Academia, los errores obtenidos durante la formación tienen un valor adicional.
El proyecto está aprendiendo simultáneamente:
qué necesita aprender Dependiente;
qué sabe ya responder;
qué partes del motor necesitan mejorar;
qué preguntas son adecuadas para enseñarle;
y cómo debe diseñarse el propio sistema de formación.
Por este motivo no es necesario finalizar una generación completa del curso si las primeras lecciones demuestran que existe una mejora estructural clara.
Una ejecución puede conservarse como ronda experimental, exportar sus resultados y utilizar sus fallos para diseñar la siguiente versión de Academia.
El ciclo de desarrollo del sistema es, por tanto:
preparar → entrenar → observar → diagnosticar → mejorar Academia/Dependiente → reiniciar formación → comparar resultados.
A medida que Academia madura, las rondas experimentales deben dar paso a cursos cada vez más estables y reproducibles.
Seguridad y ejecución
La formación nunca debe iniciarse simplemente por abrir una pantalla administrativa.
El usuario inicia o reanuda explícitamente el proceso. A partir de ese momento, el Gestor de procesos puede mantenerlo en ejecución por lotes, pero el worker nunca debe decidir por sí mismo comenzar una nueva formación. �
ACADEMIA-V2.md
Además:
el entrenamiento no debe escribir consultas artificiales en el histórico de clientes;
no debe activar aprendizaje observacional como consecuencia de preguntas creadas por Academia;
el conocimiento en formación debe mantenerse aislado;
y ninguna lección fallida debe promover automáticamente conocimiento al sistema operativo. �
ACADEMIA-V2.md
Resultado esperado
Al terminar correctamente Academia, Dependiente no debería limitarse a reconocer productos concretos.
Debe haber construido una comprensión operativa de:
qué existe, qué es, para qué sirve, qué características tiene, con qué conceptos está relacionado, qué contenido lo explica y cómo utilizar todas esas relaciones para resolver una necesidad expresada por un cliente.
Por eso Academia forma parte esencial del sistema Entrenador.
El Entrenador prepara la enseñanza.
Academia imparte y valida esa enseñanza.
Dependiente aprende el conocimiento.
El cliente recibe el resultado de ese aprendizaje.
El objetivo final es que cuando aparezca una pregunta real, sea la primera vez que Dependiente ve esa frase, pero no la primera vez que comprende el conocimiento necesario para responderla.