---
titulo: "Tabla de contenido"
curso: "Bases de datos"
url: https://aaramirez.github.io/bases-de-datos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Preguntarle a los datos

Qué es una base de datos, el modelo relacional que la sostiene y el SQL para consultarla.

### 01. De la hoja de cálculo a la base de datos

Qué problemas resuelve un sistema gestor de bases de datos que una hoja de cálculo no resuelve, y una historia breve de cómo llegamos aquí.

- La hoja de cálculo que creció demasiado: copias, duplicados y dos personas editando a la vez
- Qué hace un sistema gestor de bases de datos: guardar, consultar, proteger y compartir
- Historia: modelos jerárquico y en red, el artículo de Codd (1970), System R, SQL y la llegada de NoSQL
- Familias de hoy: relacionales, de documentos, clave-valor, de columnas, de grafos y vectoriales
- Cliente y servidor, o una base dentro de la aplicación: PostgreSQL frente a SQLite
- La base de la cadena de cafeterías: el ejemplo de todo el curso

**Laboratorios**

- La misma planilla de pedidos en una hoja y en tablas: cambia el precio de un producto y cuenta las celdas que hay que tocar
- Primera consulta: escribe `SELECT * FROM productos` en el navegador y mira la tabla que vuelve

**La idea clave:** Una base de datos separa los datos de los programas que los usan, y por eso muchos programas pueden compartirlos sin romperlos.

### 02. El modelo relacional y el álgebra relacional

Relaciones, tuplas, atributos y claves, la integridad referencial y las operaciones del álgebra relacional que hay debajo de cada consulta.

- Una tabla es una relación: tuplas, atributos y dominios (las relaciones n-arias como objeto matemático están en Matemáticas discretas)
- Claves: superclave, candidata, primaria y foránea
- Integridad de entidad e integridad referencial
- NULL: el valor que no es un valor
- Álgebra relacional: selección, proyección, producto, unión, diferencia y renombre
- Reunión natural, reunión theta y división
- El cálculo relacional y por qué SQL es declarativo

**Laboratorios**

- Álgebra en bloques: arma una consulta arrastrando operadores y mira la tabla intermedia de cada paso
- Integridad referencial: intenta borrar una sucursal con pedidos y mira qué lo impide

**La idea clave:** Cada consulta SQL es una expresión del álgebra relacional: describes qué quieres y el motor decide cómo obtenerlo.

### 03. Primeras consultas en SQL

SELECT, WHERE, ORDER BY y LIMIT, expresiones, fechas y textos, y la lógica de tres valores de NULL.

- Anatomía de un `SELECT`: el orden en que se escribe y el orden en que se evalúa
- Filtrar con `WHERE`: comparaciones, `BETWEEN`, `IN` y `LIKE`
- Ordenar y paginar: `ORDER BY`, `LIMIT` y `OFFSET`
- Expresiones, alias y funciones de texto, número y fecha
- NULL y la lógica de tres valores: por qué `x = NULL` nunca es verdadero
- `DISTINCT` y los duplicados
- Los dialectos: lo común a PostgreSQL, SQLite, MySQL y SQL Server

**Laboratorios**

- Editor de SQL con la base de las cafeterías: responde diez preguntas del gerente y mira el resultado al instante
- Orden de evaluación: escribe una consulta y mira resaltarse cada cláusula en el orden en que el motor la aplica
- Tabla de verdad de tres valores: combina verdadero, falso y desconocido con AND, OR y NOT

**La idea clave:** SQL se escribe empezando por `SELECT`, pero el motor lo lee empezando por `FROM`.

### 04. Reunir tablas y agrupar

Las reuniones internas y externas, los agregados con GROUP BY y HAVING, y las subconsultas.

- Reunir dos tablas: `INNER JOIN` y la condición de reunión
- Reuniones externas: `LEFT`, `RIGHT` y `FULL`, y las filas que no tienen pareja
- Autorreunión: el empleado y su jefe
- Agregados: `COUNT`, `SUM`, `AVG`, `MIN` y `MAX`
- `GROUP BY` y `HAVING`: ventas por sucursal y por mes
- Subconsultas escalares, con `IN`, con `EXISTS` y correlacionadas
- Errores típicos: el producto cartesiano accidental y el agregado que se multiplica

**Laboratorios**

- Diagrama de reunión: elige el tipo de `JOIN` y mira qué filas de cada tabla sobreviven y cuáles quedan con NULL
- Agrupar en cámara lenta: mira las filas repartirse en grupos, colapsar en una fila y pasar o no el `HAVING`

**La idea clave:** Reunir multiplica filas y agrupar las colapsa: casi todo reporte es una reunión seguida de una agrupación.

### 05. SQL avanzado: CTE, ventanas y recursión

Expresiones de tabla comunes, consultas recursivas, funciones de ventana, operaciones de conjuntos, vistas y JSON.

- Expresiones de tabla comunes (`WITH`) para leer una consulta larga de arriba abajo
- Consultas recursivas: el organigrama y el menú de categorías
- Funciones de ventana: `ROW_NUMBER`, `RANK`, `LAG`, totales acumulados y promedios móviles
- `CASE` y el pivote de filas a columnas
- `UNION`, `INTERSECT` y `EXCEPT`
- Vistas y vistas materializadas
- JSON dentro de una base relacional

**Laboratorios**

- Ventana deslizante: mueve el marco de la ventana y mira cambiar el promedio móvil de ventas día por día
- Recursión paso a paso: mira cada iteración de una consulta recursiva agregar un nivel del organigrama

**La idea clave:** Una función de ventana calcula sobre un grupo sin colapsarlo: cada fila conserva su identidad y ve a sus vecinas.

### 06. Definir el esquema y modificar los datos

CREATE TABLE, tipos y restricciones, INSERT, UPDATE y DELETE, permisos, procedimientos y disparadores.

- Crear tablas: tipos de datos y cuál elegir para dinero, fechas y textos
- Restricciones: `NOT NULL`, `UNIQUE`, `CHECK` y claves foráneas con `ON DELETE`
- Insertar, actualizar y borrar, y el `UPDATE` sin `WHERE` que todos temen
- `INSERT ... ON CONFLICT` y `MERGE`
- Usuarios, roles y permisos con `GRANT` y `REVOKE`
- Procedimientos almacenados y disparadores: cuándo ayudan y cuándo esconden lógica
- Consultas con parámetros frente a texto concatenado (la inyección SQL como ataque está en Seguridad informática)

**Laboratorios**

- Restricciones en acción: intenta insertar un pedido con precio negativo, sin cliente o duplicado y mira cuál restricción lo detiene
- Disparador de auditoría: cambia un precio y mira la fila que se escribe sola en la tabla de historial

**Prácticas**

- Instala la línea de comandos de SQLite (`sqlite3`) y crea una base vacía en tu carpeta de práctica con la tabla `productos` del capítulo. Qué observar: que toda la base es un solo archivo y qué pasa con él al insertar mil filas

**La idea clave:** Las reglas del negocio que viven en el esquema se cumplen siempre; las que viven solo en la aplicación, a veces.

## Parte 2 · Diseñar

Pasar de lo que el negocio necesita a un esquema que no se contradice a sí mismo.

### 07. Modelar con entidades y relaciones

Entidades, atributos, relaciones y cardinalidades, el diagrama entidad-relación y cómo se convierte en tablas.

- Escuchar al negocio: los sustantivos y los verbos de la cafetería
- Entidades, atributos y relaciones
- Cardinalidad y participación: uno a uno, uno a muchos y muchos a muchos
- Notaciones: Chen y pata de gallo
- Entidades débiles, jerarquías y atributos multivaluados
- Del diagrama a las tablas: reglas de traducción y la tabla intermedia
- Claves naturales frente a claves sustitutas

**Laboratorios**

- Editor de diagramas: dibuja entidades y relaciones y mira el `CREATE TABLE` que se genera
- Cambia una cardinalidad de uno a muchos a muchos a muchos y mira aparecer la tabla intermedia

**La idea clave:** El diagrama entidad-relación es la conversación con el negocio; las tablas son su traducción.

### 08. Dependencias funcionales y normalización

Anomalías, dependencias funcionales, axiomas de Armstrong, las formas normales hasta la de Boyce-Codd y la cuarta, y cuándo desnormalizar.

- Las anomalías de inserción, actualización y borrado en una tabla mal diseñada
- Dependencias funcionales y los axiomas de Armstrong
- El cierre de un conjunto de atributos y cómo encontrar las claves
- Primera, segunda y tercera forma normal
- La forma normal de Boyce-Codd y la descomposición sin pérdida
- Preservar las dependencias: cuándo la BCNF obliga a elegir
- Dependencias multivaluadas y la cuarta forma normal
- Desnormalizar a propósito, y por qué el *data warehouse* lo hace (el modelado dimensional está en Ingeniería de datos)

**Laboratorios**

- Detector de anomalías: edita la tabla gigante de pedidos y mira los datos contradecirse
- Calculadora de cierres: escribe dependencias funcionales y mira el cierre, las claves candidatas y la forma normal de la tabla
- Descompón paso a paso hasta BCNF y comprueba con una reunión que no se perdió ni se inventó ninguna fila

**La idea clave:** Cada hecho se guarda en un solo lugar: así un cambio no puede dejar la base contradiciéndose.

## Parte 3 · Dentro del motor

Cómo guarda el motor los datos, cómo elige el camino para responder y cómo sobrevive a las caídas y a muchos usuarios a la vez.

### 09. Almacenamiento e índices

Páginas y archivos, el árbol B+, índices hash, compuestos, de cobertura y parciales, y lo que cuesta mantenerlos.

- El índice de un libro como analogía: no leer todo para encontrar una página
- Cómo se guarda una tabla: páginas, filas y el archivo de montículo
- El árbol B+: nodos anchos, hojas enlazadas y altura de tres o cuatro niveles para millones de filas
- Índices hash y cuándo sirven
- Índices compuestos y el orden de las columnas
- Índices de cobertura, parciales y sobre expresiones
- Índices agrupados y no agrupados
- El precio de un índice: escrituras más lentas y espacio en disco; árboles LSM en una sección

**Laboratorios**

- Árbol B+ en vivo: inserta llaves, mira dividirse los nodos y sigue una búsqueda de la raíz a la hoja
- Con y sin índice: busca un pedido entre un millón y cuenta las páginas leídas en cada caso
- Índice compuesto: cambia el orden de las columnas y mira qué consultas lo pueden usar

**La idea clave:** Un índice cambia escrituras más caras por lecturas mucho más baratas; se crea para las consultas que de verdad se hacen.

### 10. Cómo se ejecuta una consulta

Del texto al plan: análisis, álgebra, algoritmos de reunión, el optimizador por costos y cómo leer un EXPLAIN.

- El viaje de una consulta: análisis, reescritura, optimización y ejecución
- El plan como árbol de operadores y el modelo de iteradores
- Recorrido secuencial frente a recorrido por índice
- Algoritmos de reunión: ciclos anidados, reunión por *hash* y reunión por mezcla
- El optimizador por costos de System R: estadísticas, cardinalidades y orden de las reuniones
- Leer `EXPLAIN` y `EXPLAIN ANALYZE` en PostgreSQL
- Por qué una consulta se vuelve lenta: estadísticas viejas, funciones sobre columnas y el problema N+1 (el N+1 desde un ORM está en Backend y APIs)

**Laboratorios**

- Visor de planes: escribe una consulta y mira el árbol de operadores con las filas estimadas y reales de cada nodo
- Tres reuniones: cambia el tamaño de las tablas y mira cuándo el optimizador prefiere ciclos anidados, *hash* o mezcla
- Rompe un índice a propósito con una función sobre la columna y mira cambiar el plan

**Prácticas**

- En la base de práctica de SQLite, ejecuta `EXPLAIN QUERY PLAN` sobre una consulta antes y después de crear un índice. Qué observar: el cambio de `SCAN` a `SEARCH ... USING INDEX`

**La idea clave:** El mismo SQL puede ejecutarse de muchas maneras; el optimizador elige con estadísticas, y `EXPLAIN` muestra lo que eligió.

### 11. Transacciones y recuperación ante fallas

ACID, el registro de escritura anticipada, puntos de control, el algoritmo ARIES y las copias de seguridad.

- Una transferencia de puntos de fidelidad: todo o nada
- Las propiedades ACID, una por una
- `BEGIN`, `COMMIT`, `ROLLBACK` y puntos de guardado
- El registro de escritura anticipada (WAL): escribir primero en el diario
- Recuperación tras una caída: rehacer y deshacer, y la idea de ARIES
- Puntos de control
- Copias de seguridad, réplicas y recuperación a un punto en el tiempo (la replicación como problema distribuido está en Sistemas distribuidos)

**Laboratorios**

- Desenchufa el servidor: corta la corriente en medio de una transacción y mira la recuperación leer el WAL, rehacer y deshacer
- Atomicidad: provoca un error a mitad de una transferencia y mira que no quede ninguna mitad aplicada

**La idea clave:** Escribir primero en el registro y después en los datos es lo que permite prometer durabilidad y atomicidad.

### 12. Concurrencia y niveles de aislamiento

Anomalías de concurrencia, los niveles de aislamiento, el bloqueo en dos fases, MVCC, aislamiento de instantánea y serializable.

- Dos cajeros venden el último pastel: el problema de la concurrencia
- Anomalías: lectura sucia, lectura no repetible, fantasmas, actualización perdida y sesgo de escritura
- Serializabilidad y el grafo de precedencia
- Bloqueo en dos fases (2PL), bloqueos compartidos y exclusivos, e interbloqueos (los interbloqueos en general están en Sistemas operativos)
- MVCC: cada transacción ve su propia versión
- Aislamiento de instantánea y el aislamiento serializable de instantánea (SSI)
- Los niveles de SQL y lo que hace de verdad cada motor
- `SELECT ... FOR UPDATE`, bloqueo optimista y la columna de versión

**Laboratorios**

- Dos sesiones lado a lado: ejecuta paso a paso dos transacciones en cada nivel de aislamiento y mira qué anomalía aparece
- Grafo de precedencia: arma un horario de operaciones y mira si tiene ciclo, es decir, si no es serializable
- MVCC por dentro: mira las versiones de una fila y cuál ve cada transacción según su instantánea

**La idea clave:** El aislamiento es un acuerdo entre rendimiento y corrección: cada nivel deja pasar anomalías distintas, y hay que saber cuáles.

## Parte 4 · Más allá de lo relacional

Bases que guardan documentos, pares clave-valor o grafos, y cómo pedirle a un asistente un esquema que llegue a producción.

### 13. Bases NoSQL y cómo modelar para ellas

Documentos, clave-valor, columnas anchas y grafos: qué resuelve cada familia y por qué se modela a partir de las consultas.

- Por qué nació NoSQL: escala horizontal, esquemas flexibles y datos que no son tablas
- Bases de documentos: incrustar o referenciar, con el menú de la cafetería en MongoDB
- Clave-valor: Redis y el carrito de compras (el uso como caché está en Backend y APIs)
- Columnas anchas: Cassandra y las tablas diseñadas para una consulta
- Grafos: nodos, aristas y consultas de caminos con Cypher
- Bases vectoriales, en una sección (cómo se usan en RAG está en Aplicaciones con IA)
- Consistencia eventual y el teorema CAP en una sección (a fondo en Sistemas distribuidos)
- Cómo elegir: relacional por defecto, otra familia cuando el patrón de acceso lo pide

**Laboratorios**

- Incrustar o referenciar: modela los pedidos como documentos de las dos maneras y compara las consultas y las actualizaciones
- Diseño por consulta: escribe las tres consultas de la app y mira la tabla de Cassandra que necesita cada una
- Grafo de clientes: busca quién compró lo mismo que tú con una consulta de caminos y con el SQL equivalente

**La idea clave:** En NoSQL el esquema se diseña a partir de las consultas, no de las entidades: primero cómo se lee, después cómo se guarda.

### 14. Prompts para diseñar y operar una base de datos de producción

Qué pedirle a un asistente de IA para que el esquema, las consultas y las migraciones que genera sean correctos, rápidos y seguros de aplicar.

- Lo que el asistente omite si no se pide: restricciones, índices, tipos para dinero y fechas, y el plan de reversa
- El archivo de instrucciones de la base: convenciones de nombres, tipos permitidos y reglas que no se negocian (el método general está en Ingeniería de software)
- Prompt para el esquema: entidades, normalización hasta la forma acordada y restricciones en la base, no solo en la aplicación
- Prompt para consultas e índices: pedir la consulta con su `EXPLAIN` y el índice que la justifica
- Prompt para migraciones seguras: expandir y contraer, sin bloquear tablas grandes y con reversa probada (las migraciones desde el código están en Backend y APIs)
- Revisar lo generado: la lista de criterios y las pruebas contra una copia con datos realistas

**Laboratorios**

- Demo o producción: el esquema de pedidos generado con un prompt corto y con uno completo, con la lista de criterios que cumple cada uno
- Migración bajo carga: aplica la misma migración ingenua y la de expandir y contraer mientras corren pedidos y mira cuál bloquea

**Prácticas**

- Pide a un asistente una tabla de reservas para la cafetería con el prompt del capítulo y cárgala en tu base de práctica de SQLite. Qué observar: qué restricciones e índices incluyó solo y cuáles tuviste que volver a pedir

**La idea clave:** Las restricciones, los índices y la reversa de una migración se piden por escrito y se comprueban; el asistente no los supone.
