# Bases de datos

> Modelo relacional, SQL que se ejecuta en el navegador, diseño y normalización, índices, planes de ejecución, transacciones, aislamiento y bases NoSQL, de la primera consulta a lo que pasa dentro del motor.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/bases-de-datos/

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

---

# De la hoja de cálculo a la base de datos

*Casi toda empresa empieza llevando sus datos en una hoja de cálculo, y casi toda empresa llega un día en que esa hoja ya no aguanta: hay tres copias del archivo, el mismo cliente escrito de cuatro formas y dos personas pisándose el trabajo. Este capítulo cuenta qué hace un sistema gestor de bases de datos que la hoja no puede hacer, de dónde viene la idea, qué familias existen hoy, cuándo conviene un servidor y cuándo una base dentro de la aplicación, y presenta la cadena de cafeterías cuya base recorrerá todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html.

El material de Computación está en proceso de curado: puede tener errores.

## La hoja de cálculo que creció demasiado: copias, duplicados y dos personas editando a la vez

Una cadena de cafeterías, **Café Ejemplo**, nace con una sola sucursal y una hoja de cálculo. En la primera pestaña, la planilla de pedidos: una fila por cada producto vendido, con la fecha, la sucursal, el cliente, su correo, el producto, la categoría, el precio y la cantidad. Funciona de maravilla durante meses. Cinco sucursales y tres meses después, esa misma planilla tiene 3.237 filas, y todo lo que era cómodo se vuelve una trampa.

Así se ven las primeras filas (abreviamos «Café Ejemplo Centro» a «Centro»):

| pedido | fecha | sucursal | cliente | correo | producto | categoría | precio | cant. |
|---|---|---|---|---|---|---|---|---|
| 1001 | 2026-01-01 | Centro | Leticia Serrano | leticia.serrano@correo.example | Café frío | Bebidas frías | 3,25 | 1 |
| 1001 | 2026-01-01 | Centro | Leticia Serrano | leticia.serrano@correo.example | Galleta de avena | Pastelería | 1,25 | 1 |
| 1002 | 2026-01-01 | Centro | Gloria Quintero | gloria.quintero@correo.example | Capuchino | Café | 2,50 | 1 |
| 1002 | 2026-01-01 | Centro | Gloria Quintero | gloria.quintero@correo.example | Croissant | Pastelería | 1,75 | 1 |
| 1002 | 2026-01-01 | Centro | Gloria Quintero | gloria.quintero@correo.example | Pastel de zanahoria | Pastelería | 3,50 | 1 |
| 1002 | 2026-01-01 | Centro | Gloria Quintero | gloria.quintero@correo.example | Sándwich de pavo | Salados | 4,50 | 1 |

> **Imagínalo así.** Imagina una libreta de anotaciones donde, cada vez que vendes algo, copias de nuevo la dirección completa del cliente, el nombre del producto y su categoría. Mientras la libreta es corta, escribir de más es inofensivo. Cuando tiene miles de renglones, un solo cambio de dirección significa buscar y corregir cada renglón donde aparece, y basta olvidar uno para que la libreta diga dos cosas distintas. Un archivero con fichas (una ficha por cliente, otra por producto, y en la venta solo el número de cada ficha) resuelve el problema de raíz. Una base de datos es ese archivero, con un bibliotecario muy rápido.

Miremos con calma qué se rompe, porque cada grieta tiene su propio remedio más adelante en el curso.

**Datos repetidos.** El correo de cada cliente aparece en todas las líneas de todos sus pedidos, y el nombre y la categoría de cada producto aparecen en cada venta. Si un cliente cambia de correo hay que tocar decenas de celdas, y si se olvida una, la hoja se contradice a sí misma. Los especialistas llaman a esto **anomalías de actualización** (*update anomalies*); el [capítulo 8](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html) las estudia y da la cura sistemática, la **normalización** (*normalization*).

**Copias.** Alguien quiere trabajar en casa y manda el archivo por correo. Otro lo guarda como `pedidos_final_v3_NUEVO.xlsx`. En una semana hay cuatro versiones y nadie sabe cuál es la verdadera. Una hoja es un **archivo**, y un archivo se copia con toda facilidad: no hay una única fuente de verdad.

**Dos personas a la vez.** Si dos cajeras abren la misma planilla y cada una agrega sus ventas, quien guarda al final se lleva el archivo, y los cambios de la otra desaparecen sin aviso. Los programas de hojas en línea mejoran esto, pero siguen sin dar garantías sobre qué pasa cuando dos cambios chocan. Es el problema de la **concurrencia** (*concurrency*), que el [capítulo 12](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html) resuelve con **transacciones** y niveles de aislamiento.

**Nada impide el error.** Una celda de precio acepta «2,50», «dos con cincuenta» y «n/a». Una fecha puede ser «31/02». El mismo producto puede estar escrito «Capuchino» y «capucino», y para la hoja son productos distintos. La hoja no sabe qué significa cada columna, así que no puede defenderla.

**Un límite de tamaño.** Un libro de Excel moderno admite 1.048.576 filas por hoja, según las especificaciones publicadas por Microsoft. Parece mucho, pero una cadena con miles de ventas diarias lo alcanza, y mucho antes la hoja se vuelve lenta. El límite del formato antiguo, `.xls`, era de 65.536 filas.

**Preguntar es trabajo manual.** «¿Cuántos capuchinos vendió Mirador en febrero?» obliga a filtrar, contar y rezar para que el filtro no se haya quedado a medio aplicar. Las tablas dinámicas ayudan, pero cada pregunta nueva se arma a mano. En una base de datos, la misma pregunta es una frase en **SQL** (*Structured Query Language*, lenguaje de consulta estructurado) y se responde en un instante.

*Diagrama: **La misma información, en una hoja plana y en tablas separadas.** A la izquierda, la planilla: cada línea repite el cliente, su correo, el producto y su categoría, y se resaltan las celdas que dicen lo mismo («Capuchino», «Café», el nombre de Gloria). Solo se dibujan algunas filas de la planilla. A la derecha, el mismo contenido repartido: una tabla de clientes, una de productos, una de pedidos y una de líneas de detalle que apuntan a las demás con un número. Cada dato vive en un solo lugar.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html#01-diagrama-1))

> **Laboratorio interactivo: La misma planilla en una hoja y en tablas: cambia un dato y cuenta cuántas celdas hay que tocar**
>
> Elige qué quieres cambiar (el precio de un producto, el nombre de un cliente, el nombre de una sucursal) y mira cuántas celdas hay que tocar en la hoja y cuántas en las tablas. Después simula que solo alcanzas a corregir una parte de las filas de la hoja y mira qué dice entonces la planilla. Prueba con el capuchino: tiene dos precios en la historia, y la hoja no distingue «el precio» de «el precio de ese día».
>
> Los números salen de la base de Café Ejemplo: la planilla completa tiene 3.237 filas, una por cada línea de detalle de los 1.800 pedidos. Cada cuadro de la hoja representa una o varias filas que contienen el dato.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html#01-lab-1

> **Un caso real.** En octubre de 2020, Public Health England, la agencia de salud pública de Inglaterra, dejó de reportar casi 16.000 casos de covid-19 durante unos días. La causa, según la BBC (*British Broadcasting Corporation*, la radiotelevisión pública británica), fue que unos procesos automáticos juntaban los resultados de las pruebas en plantillas de Excel en el formato antiguo `.xls`, que solo admite unas 65.000 filas. Como cada caso ocupaba varias filas, cada plantilla se llenaba con unos 1.400 casos y los demás se perdían sin que nadie lo notara. No fue un error de cálculo: fue usar una hoja de cálculo como si fuera una base de datos. Una base de datos habría rechazado o al menos avisado, y no habría tenido ese tope.

## Qué hace un sistema gestor de bases de datos: guardar, consultar, proteger y compartir

Una **base de datos** (*database*) es un conjunto organizado de datos relacionados entre sí, guardados de forma que muchos programas y personas puedan usarlos a la vez. Un **sistema gestor de bases de datos**, SGBD (*database management system*, DBMS), es el programa que la administra: ejemplos son PostgreSQL, MySQL, SQLite, SQL Server y Oracle Database. En la conversación diaria se dice «la base de datos» para ambas cosas, y mientras no cause confusión, haremos lo mismo.

> **Imagínalo así.** Piensa en una biblioteca con un bibliotecario excelente. Guarda cada libro en su sitio con un sistema de clasificación, te lo encuentra en segundos aunque haya cien mil, no deja que nadie se lleve un libro sin registrarlo ni que alguien rompa las páginas del archivo, y atiende a cuarenta lectores a la vez sin que dos se queden con el mismo ejemplar. Tú no vas a los estantes: le pides al bibliotecario lo que quieres. El SGBD es ese bibliotecario, y los datos de la empresa son los libros.

Ese bibliotecario hace cuatro trabajos, y cada uno corresponde a una promesa que la hoja de cálculo no puede cumplir.

| Trabajo | Qué promete | En Café Ejemplo | Dónde se estudia |
|---|---|---|---|
| **Guardar** | Los datos tienen estructura, tipos y reglas, y se escriben en disco de forma ordenada | Un precio es un número positivo; un pedido tiene fecha | Capítulos 2, 6 y 9 |
| **Consultar** | Preguntar «qué quiero» y recibir la respuesta rápido aunque haya millones de filas | «Ventas por sucursal en febrero» | Capítulos 3 a 5, 9 y 10 |
| **Proteger** | Datos íntegros, cambios que se hacen completos o no se hacen, recuperación tras una caída y permisos | Un pedido no puede apuntar a una sucursal que no existe | Capítulos 2, 6 y 11 |
| **Compartir** | Muchos usuarios a la vez sin pisarse | Dos cajeros cobrando en la misma sucursal | Capítulo 12 |

Lo más importante no está en la tabla: el SGBD **separa los datos de los programas que los usan**. La caja registradora, la aplicación de reportes y la hoja de la contadora piden datos al mismo sistema; ninguna sabe en qué archivos ni en qué orden se guardan. Esa separación se llama **independencia de los datos** (*data independence*) y tiene dos mitades. Con la **independencia física**, el administrador puede cambiar cómo se guardan los datos (añadir un **índice** o *index*, una estructura auxiliar que acelera las búsquedas como el índice de un libro, o mover un archivo) sin que los programas cambien. Con la **independencia lógica**, puede agregar una columna o crear una **vista** (*view*, una consulta guardada con nombre que se usa como si fuera una tabla) sin romper los programas existentes. Esta idea viene de los años 70, cuando un comité de estándares de Estados Unidos propuso describir un sistema en tres niveles (la arquitectura **ANSI/SPARC**, del *American National Standards Institute*, el instituto estadounidense de normalización, y su comité SPARC, *Standards Planning and Requirements Committee*), y sigue siendo la razón de ser de todo el campo.

El lenguaje en que las aplicaciones y las personas le hablan al SGBD es SQL (se dice «ese-cu-ele» o «síquel»). SQL es **declarativo**: dices qué quieres, no cómo obtenerlo. Un ejemplo, ya contra la base de la cadena:

```
SELECT nombre, precio FROM productos WHERE precio >= 4 ORDER BY precio DESC;
```

Cuando el SGBD recibe esa frase, la analiza (los compiladores hacen algo parecido con el código de un programa; está en [Compiladores](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html)), un **optimizador** (*query optimizer*) elige la manera más barata de responderla, un **ejecutor** (*executor*) la lleva a cabo y un **gestor de almacenamiento** (*storage manager*) lee las páginas del disco que hagan falta. Ese recorrido, de la frase a las páginas leídas, tiene su propio capítulo: el [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html) abre esa caja; por ahora basta saber que existe.

*Diagrama: **Dónde está el SGBD.** Arriba, tres programas distintos: la caja registradora, la aplicación de reportes y la hoja de la contadora. Todos le hablan en SQL al sistema gestor. Dentro del sistema gestor, de arriba abajo: el analizador del texto SQL, el optimizador, el ejecutor, el gestor de transacciones y de concurrencia, y el gestor de almacenamiento. Debajo, los archivos en disco: las tablas, los índices y el registro de cambios. A la derecha, los cuatro trabajos: guardar, consultar, proteger y compartir.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html#01-diagrama-2))

Una última palabra sobre las promesas de «proteger». Los SGBD relacionales agrupan sus garantías en la sigla **ACID** (*atomicity, consistency, isolation, durability*: atomicidad, consistencia, aislamiento y durabilidad). Por ahora basta con quedarse con la intuición: un grupo de cambios se hace completo o no se hace, y lo que el sistema dijo que guardó sigue guardado aunque se vaya la luz. El [capítulo 11](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) explica cada letra con un ejemplo y el 12, la del aislamiento.

## Historia: modelos jerárquico y en red, el artículo de Codd (1970), System R, SQL y la llegada de NoSQL

Las bases de datos actuales son la respuesta a una cadena de problemas, y conocer la cadena ahorra memorizar.

**Antes de las bases de datos: archivos.** En los años 50, cada programa guardaba sus datos en archivos propios, con su propio formato. Si dos programas necesitaban los mismos datos, cada uno tenía su copia. Es la hoja de cálculo, pero con tarjetas perforadas.

**Los modelos jerárquico y en red (años 60).** Charles Bachman diseñó en General Electric el **IDS** (*Integrated Data Store*, almacén integrado de datos, desde 1963), que guardaba los registros enlazados por **punteros** (*pointers*, la dirección donde está otro registro). De ahí salió el **modelo en red** (*network model*), que el comité CODASYL estandarizó en 1969: un registro puede apuntar a varios, y el programa «navega» siguiendo punteros. Por su lado, IBM construyó **IMS** (*Information Management System*) a partir de 1966 para el programa Apollo: el **modelo jerárquico** (*hierarchical model*) organiza los datos como un árbol, donde cada registro tiene un solo padre. Ambos modelos eran rápidos, pero obligaban al programador a conocer el camino físico hasta cada dato. Cambiar la estructura obligaba a reescribir los programas.

**El artículo de Codd (1970).** Edgar F. Codd, matemático de IBM, publicó en junio de 1970 en *Communications of the ACM* (*Association for Computing Machinery*, asociación de computación) «A Relational Model of Data for Large Shared Data Banks». Su propuesta era simple y radical: guardar los datos como **relaciones** (lo que hoy llamamos tablas), basadas en la teoría de conjuntos, y que el usuario describa **qué** quiere sin decir **cómo** encontrarlo. Esa separación, la independencia de los datos, le daba la libertad al sistema de elegir el camino. El [capítulo 2](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html) desarrolla el modelo. Codd recibió el Premio Turing en 1981; Bachman, el de 1973.

**System R, Ingres y SQL (años 70).** IBM Research, en San José, construyó entre 1974 y 1979 el prototipo **System R**, para probar que el modelo relacional podía ser tan rápido como los anteriores. Su lenguaje, creado por Donald Chamberlin y Raymond Boyce, se llamó **SEQUEL** (*Structured English Query Language*) y después, por un conflicto de marca, **SQL**. En paralelo, en la Universidad de California en Berkeley, Michael Stonebraker y Eugene Wong construían **Ingres**. System R dejó dos ideas que siguen vigentes: el optimizador de consultas basado en costos, que el [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html) explica, y las transacciones, del [capítulo 11](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html).

**Productos y estándar (años 80).** En 1979, Relational Software, Inc. (hoy Oracle) lanzó la primera base relacional comercial con SQL. IBM siguió con SQL/DS (1981) y DB2 (1983). En 1986, el instituto ANSI publicó el primer estándar de SQL, adoptado por ISO (*International Organization for Standardization*, organización internacional de normalización) en 1987. Desde entonces el estándar se amplía cada pocos años.

**Código abierto y embebidas (años 90 y 2000).** MySQL salió en 1995. De Postgres, el sucesor de Ingres creado por Stonebraker en Berkeley, nació **PostgreSQL** en 1996, cuando el proyecto adoptó SQL y su nombre actual. Y en el año 2000, D. Richard Hipp publicó **SQLite**, una base completa que cabe en una biblioteca y un solo archivo.

**La llegada de NoSQL (2006 a hoy).** Empresas como Google y Amazon tenían tanto tráfico que una sola máquina no alcanzaba y las garantías de las bases relacionales eran caras de mantener en muchas máquinas. Google publicó **Bigtable** en 2006 y Amazon, **Dynamo** en 2007. En 2009, una reunión en San Francisco sobre estas bases le dio el nombre **NoSQL**, hoy leído «no solo SQL» (*not only SQL*). Nacieron MongoDB, Cassandra, Redis y muchas más. Después, los sistemas **NewSQL** como Google Spanner (2012) intentaron combinar la escala de NoSQL con SQL y transacciones. En la década de 2020 aparecieron los índices **vectoriales** (*vector indexes*), para buscar por parecido de significado, que son la base de gran parte de las aplicaciones con inteligencia artificial.

*Diagrama: **Seis décadas, cada una arregla un problema de la anterior.** Línea de tiempo de 1960 a hoy. Años 60: archivos, IDS e IMS, rápidos pero atados a la estructura física. 1970: el artículo de Codd, que separa el qué del cómo. 1974–1979: System R, Ingres y SQL. 1979–1987: primeros productos comerciales y el estándar SQL. 1995–2000: MySQL, PostgreSQL y SQLite. 2006–2012: Bigtable, Dynamo, NoSQL y NewSQL. Años 2020: bases vectoriales. Debajo de cada tramo, el problema que dejó abierto.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html#01-diagrama-3))

Para ver por qué importó el cambio de Codd, compara cómo se le pregunta algo a un modelo de punteros y a SQL. La pregunta es: «¿qué compró la cliente 15?».

```
-- Modelo navegacional (pseudocódigo): el programa recorre los punteros
ir al registro de la cliente 15
para cada pedido enlazado a ese registro:
    para cada línea enlazada a ese pedido:
        ir al producto enlazado y mostrar su nombre

-- Modelo relacional (SQL): se describe el resultado
SELECT DISTINCT pr.nombre
FROM pedidos p
JOIN detalle_pedido d ON d.pedido_id = p.id
JOIN productos pr ON pr.id = d.producto_id
WHERE p.cliente_id = 15;
```

La primera forma funciona mientras el camino sea ese. Si mañana la empresa decide guardar las líneas de otra manera, hay que reescribir el programa. La segunda no menciona caminos: el SGBD los elige, y si el diseño físico cambia, la consulta sigue valiendo.

## Familias de hoy: relacionales, de documentos, clave-valor, de columnas, de grafos y vectoriales

Hoy no hay una sola clase de base de datos, sino varias familias, cada una con una forma distinta de guardar y de preguntar. No compiten como equipos: son herramientas, como en una cocina donde hay cuchillos, batidoras y ollas.

> **Imagínalo así.** Piensa en cómo guardas cosas en casa. Los cubiertos van en una gaveta con divisiones, todos del mismo tipo y en filas ordenadas: eso es una tabla. Los recibos del mes los metes juntos en un sobre, cada uno con lo que trae: es un documento. La llave del auto cuelga de un gancho con su etiqueta: lo único que haces es pedirla por el nombre. Y el árbol genealógico es un dibujo de personas unidas por flechas: un grafo.

| Familia | Cómo guarda | Ejemplos | Buena para | En Café Ejemplo |
|---|---|---|---|---|
| **Relacional** (*relational*) | Tablas con filas y columnas, enlazadas por claves | PostgreSQL, MySQL, SQLite, SQL Server, Oracle | Datos estructurados con reglas, consultas variadas y transacciones | Pedidos, clientes, productos |
| **De documentos** (*document*) | Documentos JSON (*JavaScript Object Notation*, notación de objetos de JavaScript) anidados | MongoDB, CouchDB | Datos que se leen como un todo y cambian de forma | El menú con sus productos incrustados |
| **Clave-valor** (*key-value*) | Una clave y un valor opaco | Redis, DynamoDB | Búsquedas por clave a velocidad extrema, **cachés** (*caches*, copias rápidas de datos de uso frecuente) y **sesiones** (*sessions*, lo que se recuerda de un usuario mientras está conectado) | El carrito de un cliente |
| **De columnas anchas** (*wide-column*) | Filas con columnas flexibles, repartidas por clave | Cassandra, HBase, Bigtable | Volúmenes enormes con escritura constante | Los pedidos de cada cliente, ordenados por fecha |
| **De grafos** (*graph*) | Nodos y aristas con propiedades | Neo4j | Preguntas sobre relaciones y caminos | Quién compró qué (recomendaciones) |
| **Vectoriales** (*vector*) | Listas de números que representan significado | pgvector, Qdrant, Milvus | Buscar lo más parecido, no lo igual | «Bebidas parecidas a un latte» |

Hay que aclarar un par de cosas. Primero, «columnas» significa dos ideas distintas: las bases de **columnas anchas** como Cassandra reparten filas flexibles por clave, mientras que las bases **columnares** como ClickHouse o DuckDB guardan cada columna junta para analizar millones de filas; las segundas, que pertenecen al análisis de datos, se estudian en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html). Segundo, las fronteras se difuminan: PostgreSQL guarda documentos JSON con el tipo `jsonb` y búsquedas vectoriales con la extensión pgvector, así que una base relacional moderna puede cubrir varias familias. Por último, para las bases vectoriales como apoyo de un asistente de inteligencia artificial, mira [Aplicaciones con inteligencia artificial](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html).

*Diagrama: **Seis familias, un mismo pedido.** Cada recuadro muestra cómo guardaría esa familia un dato de Café Ejemplo: filas en tablas enlazadas (relacional), un documento con el pedido y sus líneas incrustadas (documentos), la clave `carrito:15` con su valor (clave-valor), una fila de `pedidos_por_cliente` agrupada por cliente y por fecha (columnas anchas), nodos de cliente y producto unidos por una arista «compró» (grafos) y un punto en un espacio donde los productos parecidos quedan cerca (vectorial).* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html#01-diagrama-4))

Una empresa real suele usar varias a la vez, una idea llamada **persistencia políglota** (*polyglot persistence*). Este curso dedica casi todo su tiempo a la familia relacional, porque es la base conceptual de las demás y la que más se usa para guardar los datos del negocio, y el [capítulo 13](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html) recorre las otras con el mismo ejemplo de las cafeterías.

## Cliente y servidor, o una base dentro de la aplicación: PostgreSQL frente a SQLite

Hay dos maneras de armar un SGBD, y se entienden con una cocina.

> **Imagínalo así.** Un restaurante tiene una cocina central con cocineros que atienden las órdenes de todas las mesas: los comensales no entran, piden y esperan. Es la cocina de un **servidor**. En tu casa, en cambio, la cocina es tuya, vive dentro de tu casa y no necesita a nadie más: preparas lo que quieres cuando quieres, pero solo cocinas tú. Es una base **embebida**. Ninguna es mejor: una sirve a cientos de personas a la vez, y la otra no necesita personal ni horarios.

**Cliente y servidor** (*client-server*). El SGBD es un programa que corre por su cuenta (un **servidor**) y escucha en un puerto de red; la aplicación y las personas son **clientes** que se conectan, se identifican con un usuario y mandan consultas. PostgreSQL, MySQL, SQL Server y Oracle funcionan así: escuchan por defecto en los puertos 5432, 3306, 1433 y 1521. El servidor controla quién entra, reparte el trabajo entre muchas conexiones y es el único que toca los archivos de datos.

**Embebida** (*embedded*). El SGBD es una **biblioteca** que la aplicación enlaza en su propio programa, y la base entera es **un solo archivo** en el disco. No hay servidor, ni puerto, ni usuarios de la base: la aplicación abre el archivo y lo lee y lo escribe directamente. **SQLite** es el ejemplo más conocido y, según el propio proyecto, el motor de bases de datos más desplegado y usado del mundo: está en teléfonos, navegadores, televisores y automóviles, y es probable que el aparato en que lees esto tenga varias bases SQLite.

|  | **PostgreSQL** (cliente y servidor) | **SQLite** (embebida) |
|---|---|---|
| Instalación | Un servicio que alguien instala y administra | Una biblioteca; el «servidor» es tu programa |
| Dónde viven los datos | Un directorio de archivos que solo el servidor toca | Un archivo `.db` que tu programa abre |
| Quién se conecta | Muchos clientes por red, con usuarios y permisos | El mismo programa que la incluye |
| Escrituras a la vez | Muchas, controladas por el servidor | Una a la vez (con el modo WAL, *write-ahead logging*, registro anticipado, las lecturas pueden seguir) |
| Tipos de datos | Estrictos: una columna de enteros rechaza texto | Flexibles: SQLite acepta casi cualquier valor en cualquier columna |
| Ideal para | Datos compartidos de una organización | Datos locales de una aplicación, pruebas, formatos de archivo |

*Diagrama: **Dos arquitecturas.** A la izquierda, cliente y servidor: tres clientes (la caja de Centro, la caja de Puerto y la aplicación de reportes) se conectan por la red al servidor PostgreSQL, que es el único que accede a los archivos de datos. A la derecha, la base embebida: una sola aplicación contiene la biblioteca SQLite y lee el archivo `cafeteria.db` directamente, sin red.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html#01-diagrama-5))

Entonces, ¿cuál se elige? La documentación de SQLite lo resume con una frase memorable: SQLite no compite con los servidores, **compite con `fopen()`**, la función con que un programa abre un archivo de texto. Si necesitas guardar los datos de **una** aplicación en **un** dispositivo, SQLite casi siempre es mejor que inventar un formato de archivo. Si **muchos** programas o personas deben escribir al mismo tiempo sobre los datos de una organización, necesitas un servidor.

En este curso usamos las dos, y sin instalar nada: los laboratorios ejecutan **SQLite** y **PostgreSQL** dentro de tu navegador, compilados a **WebAssembly** (*WebAssembly*, un formato de código que los navegadores ejecutan casi a la velocidad de un programa instalado). Para las prácticas en tu equipo basta SQLite, que es lo más rápido de poner en marcha. Casi todo el SQL del curso corre igual en ambos; cuando difieren, el texto lo dice.

### Práctica (en la terminal): Crea la base de Café Ejemplo en tu equipo: una base completa que es un solo archivo

Vas a descargar el script de la base de la cadena, cargarla en SQLite y comprobar que todo vive en un archivo. Te damos dos caminos: con la línea de órdenes de SQLite (`sqlite3`) o, sin instalar nada, con Python. Elige un solo camino de carga, el A o el B, no los dos. En Windows usa PowerShell; si instalas `sqlite3` con `winget`, abre una terminal nueva antes de usarlo.

Primero, la descarga, igual para los dos caminos:

```
# Windows (PowerShell)
mkdir bd
cd bd
curl.exe -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql

# macOS y Linux
mkdir bd
cd bd
curl -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
```

**Camino A, con `sqlite3`:**

```
# Windows (PowerShell)
winget install SQLite.SQLite
sqlite3 cafeteria.db ".read cafeteria.sql"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM pedidos;"
dir cafeteria.db

# macOS
sqlite3 cafeteria.db ".read cafeteria.sql"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM pedidos;"
ls -l cafeteria.db

# Linux
sudo apt install sqlite3
sqlite3 cafeteria.db ".read cafeteria.sql"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM pedidos;"
ls -l cafeteria.db
```

**Camino B, solo con Python** (si ya hiciste el A, salta este bloque):

```
# Windows (PowerShell)
python -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"
python -c "import sqlite3; print(sqlite3.connect('cafeteria.db').execute('SELECT COUNT(*) FROM pedidos').fetchone())"
dir cafeteria.db

# macOS y Linux
python3 -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"
python3 -c "import sqlite3; print(sqlite3.connect('cafeteria.db').execute('SELECT COUNT(*) FROM pedidos').fetchone())"
ls -l cafeteria.db
```

1. Carga la base una sola vez: si repites la carga, el script intentará crear tablas que ya existen y dará error. Si pasa, borra `cafeteria.db` y empieza de nuevo.
2. Compara el tamaño de `cafeteria.sql` (unos 176 KB de texto) con el de `cafeteria.db`.

**Qué observar:** que la cuenta es **1800** pedidos, y que toda la base (ocho tablas, miles de filas) vive en el archivo `cafeteria.db`: puedes copiarlo, enviarlo o borrarlo como cualquier otro. Esa es la cara «embebida» de SQLite. Con PostgreSQL no habría un archivo tuyo: los datos estarían en el directorio del servidor, y solo tendrías una conexión.

## La base de la cadena de cafeterías: el ejemplo de todo el curso

Desde aquí, todo el curso usa una misma base: la de **Café Ejemplo**, una cadena de cafeterías de **Ciudad Ejemplo**, con cinco sucursales que llevan el nombre de los barrios de la Línea 1 del metro (Centro, Puerto, Mirador, San Rafael y Bellavista) y una sexta, **Los Cedros**, que acaba de abrir y todavía no ha vendido nada. La base guarda los pedidos del 1 de enero al 31 de marzo de 2026, de 7:00 a 20:00. Es inventada, pero se comporta como una base de verdad: tiene datos faltantes, un producto descontinuado y un precio que cambió a mitad del trimestre.

La base tiene **ocho tablas**:

| Tabla | Qué guarda | Filas |
|---|---|---|
| `sucursales` | Las cafeterías: nombre, barrio y fecha de apertura | 6 |
| `empleados` | Gerentes, baristas, cajeros y el equipo central; cada uno con su jefe | 21 |
| `categorias` | Bebidas y comida, en un árbol de tres niveles | 8 |
| `productos` | El menú, con su categoría, su precio y si sigue activo | 21 |
| `clientes` | Quienes se registraron en el programa de fidelidad, con sus puntos | 60 |
| `pedidos` | Cada venta: quién la cobró, dónde, cuándo y si se pagó o se anuló | 1.800 |
| `detalle_pedido` | Las líneas de cada pedido: producto, cantidad y precio de ese día | 3.237 |
| `inventario` | Existencias de pastelería y salados por sucursal | 48 |

Cuatro detalles de los datos, que usaremos una y otra vez, merecen estar a la vista desde ahora:

- **El precio del momento.** El Capuchino costaba 2,50 USD hasta el 28 de febrero y 2,75 desde el 1 de marzo. Por eso `detalle_pedido` guarda su propio `precio_unitario`, el de ese día, y no lo calcula a partir de `productos`: si lo hiciera, subir el precio reescribiría las ventas del pasado. De las 344 líneas de detalle que tienen capuchino, 205 se vendieron a 2,50 y 139 a 2,75.
- **Datos que faltan.** De los 1.800 pedidos, 982 no tienen cliente (`cliente_id` vacío): son ventas de mostrador de quien no se registró. Y 14 de los 60 clientes no dejaron teléfono. Vacío no quiere decir error; el [capítulo 2](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html) explica qué es exactamente ese vacío.
- **Una sucursal sin ventas y un cliente que nunca compró.** Los Cedros no tiene pedidos, y los clientes 51 y 60 nunca compraron. Sirven para ver qué pasa con lo que «no tiene pareja» al reunir tablas.
- **El dinero.** Las ventas pagadas del trimestre suman **9.933,00 USD** y el ticket promedio es de **5,63 USD**. Las ventas se calculan siempre sobre los pedidos pagados, no sobre los anulados (35 en total).

*Diagrama: **El mapa de la base de Café Ejemplo.** Ocho tablas con sus columnas principales y el número de filas. Las flechas van de cada **clave foránea** (*foreign key*, una columna cuyo valor apunta a una fila de otra tabla) a la tabla que apunta: los empleados y los pedidos apuntan a su sucursal, los pedidos apuntan al cliente y al empleado que los cobró, las líneas de detalle apuntan al pedido y al producto, los productos apuntan a su categoría, y las categorías y los empleados también apuntan a sí mismos (la categoría padre y el jefe).* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html#01-diagrama-6))

Ya puedes preguntarle algo. El editor siguiente ejecuta SQLite de verdad, dentro de tu navegador, contra esta base. Es la misma consulta que viste arriba, y puedes cambiarla.

> **Laboratorio interactivo: Primera consulta: escribe `SELECT * FROM productos` y mira la tabla que vuelve**
>
> Pulsa «Ejecutar» o usa los botones de ejemplo. Cambia la consulta: pide solo el nombre y el precio, filtra los de 3 USD o más, ordena de mayor a menor precio. Después escribe mal a propósito el nombre de una tabla y lee el mensaje de error: el motor te dice exactamente qué no entendió.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html#01-lab-2

### Práctica (en la terminal): Compara el precio del capuchino en el menú y en las ventas

Vas a comprobar con dos consultas que el precio actual vive en una sola fila de `productos`, mientras que el precio de cada venta vive en `detalle_pedido`. Usa la base `cafeteria.db` de la práctica anterior, desde la carpeta `bd`.

**Camino A, con `sqlite3`:**

```
# Windows (PowerShell)
sqlite3 cafeteria.db "SELECT nombre, precio FROM productos WHERE nombre = 'Capuchino';"
sqlite3 cafeteria.db "SELECT precio_unitario, COUNT(*) FROM detalle_pedido WHERE producto_id = 3 GROUP BY precio_unitario;"

# macOS y Linux
sqlite3 cafeteria.db "SELECT nombre, precio FROM productos WHERE nombre = 'Capuchino';"
sqlite3 cafeteria.db "SELECT precio_unitario, COUNT(*) FROM detalle_pedido WHERE producto_id = 3 GROUP BY precio_unitario;"
```

**Camino B, solo con Python:**

```
# Windows (PowerShell)
python -c "import sqlite3; c = sqlite3.connect('cafeteria.db'); print(c.execute('SELECT nombre, precio FROM productos WHERE id = 3').fetchall()); print(c.execute('SELECT precio_unitario, COUNT(*) FROM detalle_pedido WHERE producto_id = 3 GROUP BY precio_unitario').fetchall())"

# macOS y Linux
python3 -c "import sqlite3; c = sqlite3.connect('cafeteria.db'); print(c.execute('SELECT nombre, precio FROM productos WHERE id = 3').fetchall()); print(c.execute('SELECT precio_unitario, COUNT(*) FROM detalle_pedido WHERE producto_id = 3 GROUP BY precio_unitario').fetchall())"
```

1. Anota el precio que devuelve la primera consulta y los dos precios de la segunda, con sus cuentas.
2. Suma las dos cuentas y compáralas con las 344 líneas del laboratorio de la planilla.

**Qué observar:** `productos` dice que el capuchino cuesta 2,75 hoy, en **una** fila; `detalle_pedido` conserva el precio del día de cada venta: 205 líneas a 2,50 y 139 a 2,75, que suman las 344. Cambiar el precio de hoy no toca el pasado, y en una hoja plana nada distingue los dos casos.

## La idea clave

Una base de datos **separa los datos de los programas que los usan**, y por eso muchos programas pueden compartirlos sin romperlos. Una hoja de cálculo mezcla datos, reglas y presentación en un archivo que se copia, se repite y se pisa; un SGBD guarda cada dato **una vez**, lo defiende con reglas, responde preguntas en un lenguaje declarativo (SQL), protege los cambios y atiende a muchos a la vez. Las ideas de Codd (1970) hicieron posible esa separación, y hoy existen varias familias para distintos problemas, desde el servidor compartido hasta el archivo único dentro de un teléfono. El resto del curso abre esa caja, empezando por el modelo relacional.

## Pruébate

### Pruébate

- **¿Qué problema tiene repetir el correo de un cliente en cada línea de la planilla de pedidos?**
  Respuesta: Que un cambio obliga a corregir todas las filas donde aparece, y si se olvida una, la hoja dice dos cosas distintas (una anomalía de actualización). En tablas separadas, el correo vive en una sola fila de `clientes`.
- **¿Cuáles son los cuatro trabajos de un sistema gestor de bases de datos?**
  Respuesta: Guardar (estructura, tipos y reglas), consultar (SQL y respuestas rápidas), proteger (integridad, transacciones, recuperación y permisos) y compartir (muchos usuarios a la vez).
- **¿Qué es la independencia de los datos y qué ganan los programas con ella?**
  Respuesta: Es la separación entre cómo se guardan los datos y cómo los ven los programas. Con ella, el administrador puede añadir un índice o una columna sin que los programas existentes tengan que reescribirse.
- **¿Qué cambió Codd en 1970 respecto a los modelos jerárquico y en red?**
  Respuesta: Propuso guardar los datos como relaciones y que el usuario describa qué quiere, no el camino para encontrarlo. Antes, el programa navegaba por punteros y dependía de la estructura física.
- **¿Por qué `detalle_pedido` guarda su propio `precio_unitario` en lugar de usar el precio de `productos`?**
  Respuesta: Porque el precio de un producto cambia con el tiempo y cada venta debe conservar el precio del día. Si lo tomara de `productos`, subir el precio reescribiría las ventas del pasado.
- **¿Qué cambia el modo WAL de SQLite para lectores y escritores?**
  Respuesta: Que las lecturas pueden seguir mientras alguien escribe, porque los cambios nuevos van primero a un registro aparte.
- **¿Cuándo conviene SQLite y cuándo un servidor como PostgreSQL?**
  Respuesta: SQLite, para los datos locales de una aplicación o dispositivo (un solo archivo, sin servidor). Un servidor, cuando muchos programas o personas escriben a la vez sobre los datos compartidos de una organización.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué era CODASYL y por qué su modelo en red perdió frente al relacional?
   Pista: busca «CODASYL network model history».
2. ¿Qué son las «12 reglas de Codd» y por qué casi ningún producto las cumple todas?
   Pista: busca «Codd twelve rules relational».
3. ¿Qué es la búsqueda del vecino más cercano aproximado en pgvector y qué es un índice HNSW (*Hierarchical Navigable Small World*)?
   Pista: busca «pgvector HNSW index».
4. ¿Qué fue el programa Apollo para IBM IMS y por qué esa base jerárquica todavía se usa en bancos?
   Pista: busca «IBM IMS history Apollo».
5. ¿Qué es DuckDB y por qué se le llama «el SQLite de la analítica»?
   Pista: busca «DuckDB embedded analytical database».

## Para saber más

### Para saber más

- [Codd, «A Relational Model of Data for Large Shared Data Banks» (1970)](https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf) · el artículo que lo empezó todo, en inglés
- [Hellerstein, Stonebraker y Hamilton, «Architecture of a Database System»](https://dsf.berkeley.edu/papers/fntdb07-architecture.pdf) · cómo está hecho por dentro un SGBD, en inglés
- [SQLite: «Appropriate Uses For SQLite»](https://sqlite.org/whentouse.html) · cuándo sí y cuándo no, en inglés
- [SQLite: «Most Widely Deployed and Used Database Engine»](https://sqlite.org/mostdeployed.html) · por qué SQLite está en todos lados, en inglés
- [PostgreSQL: «Architectural Fundamentals»](https://www.postgresql.org/docs/current/tutorial-arch.html) · el modelo cliente-servidor de PostgreSQL, en inglés
- [BBC: «Covid: Test and trace error because of Excel limit»](https://www.bbc.com/news/technology-54423988) · el caso de las 16.000 pruebas perdidas, en inglés

---

# El modelo relacional y el álgebra relacional

*Detrás de cada tabla de una base de datos hay una idea matemática simple: un conjunto de filas que dicen cosas verdaderas con la misma plantilla. Este capítulo la nombra con precisión (relaciones, tuplas, atributos, dominios y claves), explica por qué una base de datos no puede apuntar a algo que no existe, qué es exactamente el NULL, y presenta las pocas operaciones del álgebra relacional con las que se puede construir cualquier consulta. Al final se ve por qué SQL describe lo que quieres y deja al motor decidir cómo obtenerlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una tabla es una relación: tuplas, atributos y dominios

En el [capítulo anterior](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html) guardamos los datos de Café Ejemplo en ocho tablas sin preguntarnos qué es, exactamente, una tabla. Edgar Codd, en 1970, la definió con una palabra tomada de las matemáticas: una **relación** (*relation*).

> **Imagínalo así.** Piensa en la lista de asistencia de un curso. Cada renglón dice un hecho verdadero («esta persona asistió») con la misma plantilla: nombre, fecha, firma. El orden de los renglones no cambia lo que la lista significa, y escribir dos veces exactamente el mismo renglón no agrega información. Esa lista, con su plantilla fija y sus renglones sin orden ni repetición, es una relación.

Mira la tabla de sucursales de Café Ejemplo:

| id | nombre | barrio | apertura |
|---|---|---|---|
| 1 | Café Ejemplo Centro | Centro | 2019-03-01 |
| 2 | Café Ejemplo Puerto | Puerto | 2020-06-15 |
| 3 | Café Ejemplo Mirador | Mirador | 2021-02-01 |
| 4 | Café Ejemplo San Rafael | San Rafael | 2022-09-01 |
| 5 | Café Ejemplo Bellavista | Bellavista | 2024-04-10 |
| 6 | Café Ejemplo Los Cedros | Los Cedros | 2026-04-15 |

Cada columna es un **atributo** (*attribute*): tiene un nombre y un **dominio** (*domain*), el conjunto de valores que puede tomar. El dominio de `apertura` son las fechas; el de `id`, los enteros. Cada fila es una **tupla** (*tuple*): una lista de un valor por atributo, por ejemplo `(1, 'Café Ejemplo Centro', 'Centro', '2019-03-01')`. La lista de atributos con sus dominios es el **esquema de la relación** (*relation schema*), y el conjunto de tuplas que hay en un momento dado es la **instancia** (*instance*).

**Definición 2.1** (relación). Un **esquema de relación** $R(A_1\!:\!D_1, \dots, A_n\!:\!D_n)$ es una lista de atributos $A_i$ con sus dominios $D_i$. Una **relación** $r$ sobre ese esquema es un **conjunto** finito de tuplas $(v_1, \dots, v_n)$ con $v_i \in D_i$; es decir, un subconjunto del producto cartesiano $D_1 \times \dots \times D_n$. El **grado** (*degree*) de $r$ es $n$, y su **cardinalidad** (*cardinality*) es el número de tuplas $|r|$.

La tabla de sucursales tiene grado 4 y cardinalidad 6; la de clientes, grado 7 y cardinalidad 60. Que una relación sea un **conjunto** tiene tres consecuencias que se olvidan con facilidad:

- **Las filas no tienen orden.** «La primera fila» no significa nada en el modelo. Si necesitas un orden, lo pides al consultar (`ORDER BY`), y el resultado, que ya no es un conjunto, está ordenado solo para quien lo lee.
- **No hay filas repetidas.** Dos tuplas iguales serían la misma tupla. SQL se aparta aquí del modelo: una tabla de SQL admite filas repetidas si no tiene una clave que lo impida, y por eso decimos que SQL trabaja con **multiconjuntos** (*bags*), no con conjuntos. Más adelante, `DISTINCT` los vuelve conjuntos.
- **Cada valor es atómico.** Cada celda guarda un solo valor, no una lista. Guardar «Capuchino, Croissant» en una celda de `pedidos` rompería esto, y el [capítulo 8](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html) lo convierte en la primera forma normal.

Los atributos tampoco tienen orden en el modelo: lo que cuenta es su nombre. En la práctica, SQL sí recuerda el orden de las columnas, y por eso conviene escribir `SELECT nombre, precio` en lugar de `SELECT *` en el código de una aplicación.

Los **dominios** se materializan en SQL como **tipos de datos** (*data types*) y **restricciones** (*constraints*). Una columna `precio NUMERIC(8,2) CHECK (precio > 0)` dice: números con hasta ocho cifras y dos decimales, y siempre positivos; `puntos INTEGER CHECK (puntos >= 0)` dice que un cliente nunca tiene puntos negativos. Cuánto defiende el tipo depende del motor: PostgreSQL rechaza `INSERT ... precio = 'barato'` con el error «invalid input syntax for type numeric», pero **SQLite lo acepta**, porque sus tipos son flexibles (el capítulo anterior lo anticipó) y compara cualquier texto como mayor que cualquier número, así que `'barato' > 0` pasa el `CHECK`. Moraleja: el dominio que importa es el que escribes en las restricciones, no el que la columna parece sugerir.

Las relaciones de más de dos atributos (las *relaciones n-arias*) son un objeto matemático que se estudia con calma en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html); aquí nos quedamos con su cara de tabla.

*Diagrama: **Anatomía de una relación.** La tabla de sucursales de Café Ejemplo con sus partes rotuladas: el nombre de la relación, los atributos con su dominio (la cabecera), una tupla (una fila), un valor atómico (una celda), el grado (4 columnas) y la cardinalidad (6 filas). A la derecha, la traducción al vocabulario de las hojas de cálculo y de SQL: relación es tabla, atributo es columna y tupla es fila.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html#02-diagrama-1))

## Claves: superclave, candidata, primaria y foránea

Si la relación es un conjunto, ¿cómo distingue el sistema una tupla de otra y cómo señala una fila concreta desde otra tabla? Con las **claves**.

**Definición 2.2** (superclave, clave candidata, primaria y foránea). Sea $R$ un esquema con atributos $U$.

- Un conjunto de atributos $K \subseteq U$ es una **superclave** (*superkey*) si en toda instancia legal de $R$ no hay dos tuplas distintas que coincidan en todos los atributos de $K$.
- $K$ es una **clave candidata** (*candidate key*) si es una superclave **mínima**: ningún subconjunto propio de $K$ es superclave.
- La **clave primaria** (*primary key*) es la clave candidata que se elige para identificar las tuplas. Las demás candidatas se llaman **claves alternas** (*alternate keys*).
- Un conjunto de atributos $F$ de $R_1$ es una **clave foránea** (*foreign key*) que referencia a $R_2$ si, en toda instancia, el valor de $F$ en cada tupla de $R_1$ es nulo o coincide con el valor de una clave candidata de alguna tupla de $R_2$.

Con la tabla de sucursales todo se ve en concreto. El atributo `id` identifica cada sucursal, así que $\{id\}$ es una superclave; y como es de un solo atributo, es mínima: una **clave candidata**. El `nombre` también es único por diseño (`UNIQUE`), así que $\{nombre\}$ es **otra** candidata. El conjunto $\{id, nombre\}$ también identifica, pero no es mínimo (basta con `id`): es una superclave que **no** es candidata. De los 15 subconjuntos no vacíos de los cuatro atributos, 12 son superclaves (todos los que contienen `id` o `nombre`) y solo 2 son candidatas.

Hay una trampa fina: **las claves son una propiedad del esquema, no de los datos de hoy**. En la instancia actual, `barrio` tampoco se repite entre las seis sucursales, pero eso es casualidad: mañana la cadena puede abrir una segunda cafetería en El Prado. Por eso $\{barrio\}$ **no** es una clave, aunque hoy no haya repetidos. Decidir qué es una clave es una decisión sobre las reglas del negocio («¿puede haber dos sucursales con el mismo barrio?»), no un descubrimiento al mirar la tabla. Lo mismo pasa con el `nombre` de un cliente: los 60 de hoy son distintos, pero mañana llega un segundo «Simón Ríos».

*Diagrama: **Los 15 subconjuntos de atributos de `sucursales`.** Un diagrama por niveles: arriba el conjunto completo de cuatro atributos y abajo los de uno solo. Cada recuadro es un subconjunto de {id, nombre, barrio, apertura}; una línea une cada subconjunto con los que le añaden un atributo. En azul, las superclaves (12); en verde, las claves candidatas, que son las superclaves mínimas: {id} y {nombre}; en gris, los subconjuntos que no identifican (3: {barrio}, {apertura} y {barrio, apertura}).* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html#02-diagrama-2))

Otros casos de Café Ejemplo:

- **`clientes`**: `id` y `correo` son candidatas. Se eligió `id` como primaria, y `correo` queda como clave alterna (`UNIQUE`).
- **`detalle_pedido`**: ni `pedido_id` ni `producto_id` bastan solos (un pedido tiene varias líneas y un producto aparece en muchos pedidos), pero juntos sí: la clave primaria es **compuesta** (*composite key*), $\{pedido\_id, producto\_id\}$.
- **`inventario`**: también compuesta, $\{sucursal\_id, producto\_id\}$: una fila por producto y sucursal.

En el esquema, esto se escribe así (recortado de `cafeteria.sql`):

```
CREATE TABLE pedidos (
  id           INTEGER PRIMARY KEY,
  sucursal_id  INTEGER NOT NULL REFERENCES sucursales (id),
  cliente_id   INTEGER REFERENCES clientes (id),
  fecha        TIMESTAMP NOT NULL
  -- ...
);
```

`PRIMARY KEY` declara la clave primaria, `UNIQUE` una alterna y `REFERENCES` una clave foránea. Observa que `cliente_id` no es `NOT NULL`: los 982 pedidos de mostrador no apuntan a ningún cliente, y eso está permitido por la definición de clave foránea (nulo o coincide).

**Natural o sustituta.** Una clave **natural** (*natural key*) sale de los datos: el correo, el número de documento. Una clave **sustituta** (*surrogate key*) es un número sin significado que el sistema asigna, como el `id` de cada tabla. Las sustitutas son estables (un cliente puede cambiar de correo; su `id` no cambia) y compactas, y por eso casi todas las tablas de Café Ejemplo las usan, dejando la natural como `UNIQUE`. El [capítulo 7](https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html) vuelve sobre esta decisión de diseño.

## Integridad de entidad e integridad referencial

El modelo relacional pide dos reglas que el sistema debe hacer cumplir **siempre**, sin que cada programa las recuerde:

- **Integridad de entidad** (*entity integrity*): ninguna parte de la clave primaria puede ser nula, y no puede repetirse. Si `id` pudiera ser vacío, no habría forma de señalar esa fila.
- **Integridad referencial** (*referential integrity*): toda clave foránea es nula o apunta a una fila que existe. Un pedido no puede decir «se cobró en la sucursal 99» si la sucursal 99 no existe.

Las llamamos reglas de **integridad** (*integrity*), y se suman a la de dominio (el valor está en el tipo y cumple su `CHECK`) y a las que define el negocio. La integridad referencial es la que más trabajo hace: es lo que convierte un conjunto de tablas sueltas en una base **coherente**.

El sistema las cumple rechazando cualquier sentencia que las rompa. Hay tres maneras de romper la integridad referencial, y cada una se comprueba al ejecutarla:

1. **Insertar** una fila con una clave foránea que no existe (el pedido para la sucursal 99).
2. **Borrar** una fila a la que otras apuntan (la sucursal 1, que tiene pedidos, empleados e inventario).
3. **Cambiar la clave** de una fila a la que otras apuntan (cambiar el `id` de una sucursal).

Para los casos 2 y 3, SQL permite elegir qué hacer con las filas que apuntan, con la cláusula `ON DELETE` (y su pareja, `ON UPDATE`):

| Acción | Qué ocurre al borrar la fila referenciada | Ejemplo en Café Ejemplo |
|---|---|---|
| `NO ACTION` o `RESTRICT` | Se rechaza el borrado mientras haya filas que apuntan (es lo normal) | No se puede borrar una sucursal con pedidos |
| `CASCADE` | Se borran también las filas que apuntan | Borrar un pedido borra sus líneas de detalle |
| `SET NULL` | La clave foránea de las que apuntan pasa a nulo | Borrar un cliente deja sus pedidos «sin cliente» |
| `SET DEFAULT` | Pasa a su valor por omisión | Poco usada |

La diferencia entre `NO ACTION` y `RESTRICT` es sutil (cuándo se comprueba, si al final de la sentencia o de inmediato) y casi nunca importa; PostgreSQL la explica en su documentación. Lo que sí importa es elegir con cuidado: `CASCADE` es cómodo, pero un solo `DELETE` puede arrastrar miles de filas. En `cafeteria.sql` no se usó nada de esto: todas las claves foráneas rechazan, que es la opción más segura.

> **Laboratorio interactivo: Integridad referencial: intenta borrar una sucursal con pedidos y mira qué lo impide**
>
> Primero prueba sentencias sobre la base real de Café Ejemplo (con las claves foráneas activadas): borra la sucursal 1, inserta un pedido para una sucursal que no existe y mira por qué la sucursal 6, que no tiene pedidos, tampoco se deja borrar de golpe. Después, en un mundo de juguete, cambia la acción de la clave foránea (`NO ACTION`, `CASCADE` o `SET NULL`) y mira qué le pasa a los pedidos cuando se borra una sucursal.
>
> Las dos partes ejecutan SQLite de verdad en tu navegador. La parte A usa las tablas reales de Café Ejemplo, donde ninguna clave foránea tiene acción (todas rechazan). La parte B crea dos tablas pequeñas con tres sucursales y tres pedidos reales (1001, 1002 y 1006) para que veas qué cambia con cada acción.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html#02-lab-2

Hay un detalle práctico que ahorra sustos: **SQLite no hace cumplir las claves foráneas a menos que se lo pidas** con `PRAGMA foreign_keys = ON;` en cada conexión (un **pragma** es una orden propia de SQLite que cambia su configuración) (viene apagado por compatibilidad con versiones antiguas). PostgreSQL, MySQL con el motor InnoDB, SQL Server y Oracle las comprueban siempre. En los laboratorios del curso ya está encendido; en la práctica siguiente lo comprobarás con tus manos.

Una nota sobre la integridad de entidad en SQLite: según su documentación, por un error de las primeras versiones una columna `PRIMARY KEY` que no sea de tipo `INTEGER` puede aceptar valores nulos, algo que la norma SQL no permite. En PostgreSQL, toda clave primaria es `NOT NULL`.

### Práctica (en la terminal): Prueba la integridad referencial con y sin el pragma de las claves foráneas

Vas a trabajar sobre una **copia** de la base de la práctica del capítulo anterior (`cafeteria.db`, dentro de la carpeta `bd`), porque el primer borrado, con las claves apagadas, sí se ejecuta y deja la base incoherente. Si no tienes `sqlite3`, usa las órdenes de Python.

```
# Windows (PowerShell)
copy cafeteria.db prueba.db
sqlite3 prueba.db "DELETE FROM sucursales WHERE id = 1; SELECT COUNT(*) FROM sucursales;"
sqlite3 prueba.db "PRAGMA foreign_keys = ON; DELETE FROM sucursales WHERE id = 2;"
sqlite3 prueba.db "PRAGMA foreign_keys = ON; INSERT INTO pedidos (id, sucursal_id, empleado_id, fecha, estado) VALUES (9999, 99, 11, '2026-04-01 10:00:00', 'pagado');"
sqlite3 prueba.db "PRAGMA foreign_keys = ON; INSERT INTO sucursales (id, nombre, barrio, apertura) VALUES (3, 'Café Ejemplo Norte', 'Norte', '2026-05-01');"
# Sin sqlite3, solo con Python:
python -c "import sqlite3; c = sqlite3.connect('prueba.db'); c.execute('PRAGMA foreign_keys = ON'); c.execute('DELETE FROM sucursales WHERE id = 2')"

# macOS y Linux
cp cafeteria.db prueba.db
sqlite3 prueba.db "DELETE FROM sucursales WHERE id = 1; SELECT COUNT(*) FROM sucursales;"
sqlite3 prueba.db "PRAGMA foreign_keys = ON; DELETE FROM sucursales WHERE id = 2;"
sqlite3 prueba.db "PRAGMA foreign_keys = ON; INSERT INTO pedidos (id, sucursal_id, empleado_id, fecha, estado) VALUES (9999, 99, 11, '2026-04-01 10:00:00', 'pagado');"
sqlite3 prueba.db "PRAGMA foreign_keys = ON; INSERT INTO sucursales (id, nombre, barrio, apertura) VALUES (3, 'Café Ejemplo Norte', 'Norte', '2026-05-01');"
# Sin sqlite3, solo con Python:
python3 -c "import sqlite3; c = sqlite3.connect('prueba.db'); c.execute('PRAGMA foreign_keys = ON'); c.execute('DELETE FROM sucursales WHERE id = 2')"
```

1. Anota qué respondió cada sentencia. La primera no devuelve error. Con Python, un rechazo aparece como un error `sqlite3.IntegrityError`.
2. Cuando termines, borra la copia (`del prueba.db` en Windows, `rm prueba.db` en macOS y Linux): la base original quedó intacta.

**Qué observar:** con el pragma apagado, SQLite borró la sucursal 1 aunque tenía pedidos (ahora hay 5 sucursales y los pedidos de Centro apuntan a la nada: datos huérfanos). Con el pragma encendido, el borrado de la sucursal 2 se rechaza con `FOREIGN KEY constraint failed`, el pedido a la sucursal 99 también, y repetir el `id` 3 dispara `UNIQUE constraint failed: sucursales.id` (la integridad de entidad). Los tres mensajes cuentan lo mismo: el motor hace cumplir las reglas, **si** están activas.

## NULL: el valor que no es un valor

Falta una pieza que ya apareció dos veces: el vacío. Catorce de los 60 clientes no dejaron teléfono, y 982 de los 1.800 pedidos no tienen cliente. En SQL esa ausencia se escribe `NULL`, y es lo que más confunde a quien llega, porque **`NULL` no es un valor: es la marca de que falta un valor**.

> **Imagínalo así.** Una casilla en blanco de un formulario puede significar cosas distintas: «no tengo teléfono», «no quise decirlo», «se me olvidó» o «esta pregunta no aplica a mi caso». El formulario, en blanco, no dice cuál. Si dos personas dejan el teléfono en blanco, ¿tienen el mismo teléfono? No se puede saber. De ahí sale toda la lógica de NULL: una comparación con algo desconocido tiene un resultado desconocido.

En el modelo hay un detalle que importa: `NULL` puede significar al menos dos cosas distintas, **desconocido** (el cliente tiene teléfono, pero no lo sabemos) y **no aplica** (el pedido fue de mostrador y no hay cliente). Codd mismo propuso más tarde distinguir ambos casos con dos marcas; SQL, en cambio, tiene un solo `NULL`, y es responsabilidad de quien diseña la base saber qué significa en cada columna.

Como `NULL` es «desconocido», casi cualquier comparación con él da desconocido. Esto lleva a una lógica de **tres valores** (*three-valued logic*): verdadero, falso y desconocido (`UNKNOWN`), y a reglas que sorprenden:

- `NULL = NULL` **no** es verdadero: es desconocido (¿dos casillas en blanco son iguales? No se sabe). Tampoco lo es `NULL <> NULL`.
- Un `WHERE` deja pasar **solo** las filas cuya condición da verdadero: las que dan falso **y las que dan desconocido** se descartan.
- `AND`, `OR` y `NOT` también trabajan con los tres valores. Cómo se pregunta por una ausencia sin tropezar con esto es tema del [capítulo 3](https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html).

La figura resume cómo se combinan los tres valores con `AND`, `OR` y `NOT`.

*Diagrama: **La lógica de tres valores.** Tres tablas de verdad, para `AND`, `OR` y `NOT`, con los valores verdadero (V), falso (F) y desconocido (D). Se resaltan los casos en que el desconocido no se propaga: `F AND D` es falso (con un falso, el resultado ya no depende del otro) y `V OR D` es verdadero. El resto de las combinaciones con D dan D.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html#02-diagrama-3))

La consecuencia más cara de esta lógica, con los datos de la cadena:

```
SELECT COUNT(*) FROM pedidos WHERE cliente_id <> 15;                         -- 774, no 1756
SELECT COUNT(*) FROM pedidos WHERE cliente_id <> 15 OR cliente_id IS NULL;   -- 1756
```

Los pedidos «de otro cliente que no es el 15» son 1.756 (1.800 menos los 44 del cliente 15), pero la condición `cliente_id <> 15` solo devuelve 774: para los 982 pedidos sin cliente la comparación es `NULL <> 15`, desconocido, y se descartan (44 + 774 + 982 = 1.800). Es la causa de errores de reportes más común del lenguaje.

Existe una trampa más, que es la misma lógica en otro disfraz: `NOT IN` con una lista que contiene un `NULL` no devuelve **nada**. Para encontrar los clientes que nunca compraron, `WHERE id NOT IN (SELECT cliente_id FROM pedidos)` da 0 filas, porque la lista incluye el `NULL` de los pedidos de mostrador y `id <> NULL` es desconocido para todos. La forma segura, `NOT EXISTS` o excluir los nulos de la lista, está en el [capítulo 4](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html); con cualquiera de las dos aparecen los dos clientes (51 y 60) que nunca compraron.

### Práctica (en la terminal): Descubre qué hace NULL con tres consultas

Vas a ejecutar las consultas anteriores sobre `cafeteria.db` y comprobar las cuentas. Son de solo lectura.

```
# Windows (PowerShell)
sqlite3 cafeteria.db "SELECT COUNT(*) FROM pedidos WHERE cliente_id <> 15;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM pedidos WHERE cliente_id <> 15 OR cliente_id IS NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE id NOT IN (SELECT cliente_id FROM pedidos);"
# Sin sqlite3, solo con Python:
python -c "import sqlite3; print(sqlite3.connect('cafeteria.db').execute('SELECT COUNT(*) FROM pedidos WHERE cliente_id <> 15').fetchone())"

# macOS y Linux
sqlite3 cafeteria.db "SELECT COUNT(*) FROM pedidos WHERE cliente_id <> 15;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM pedidos WHERE cliente_id <> 15 OR cliente_id IS NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE id NOT IN (SELECT cliente_id FROM pedidos);"
# Sin sqlite3, solo con Python:
python3 -c "import sqlite3; print(sqlite3.connect('cafeteria.db').execute('SELECT COUNT(*) FROM pedidos WHERE cliente_id <> 15').fetchone())"
```

1. Anota las tres cuentas.
2. Cambia `cliente_id <> 15` por `telefono <> '555-9385'` sobre la tabla `clientes` (la que tiene 14 teléfonos vacíos) y compara con lo que esperabas.

**Qué observar:** las cuentas son 774, 1756 y 0. La primera pierde los 982 pedidos sin cliente hasta que se agrega `IS NULL` (segunda); la tercera, que `NOT IN` contra una lista con un `NULL` no devuelve ni una fila, aunque hay dos clientes que nunca compraron. En el paso 2, los 14 clientes sin teléfono tampoco aparecen: el desconocido nunca pasa el `WHERE`.

## Álgebra relacional: selección, proyección, producto, unión, diferencia y renombre

Para hablar de consultas, Codd definió un **álgebra relacional** (*relational algebra*): un conjunto de operaciones que **reciben relaciones y devuelven relaciones**. Como el resultado de una operación es otra relación, las operaciones se pueden encadenar, igual que las de la aritmética. Es el lenguaje matemático detrás de cada consulta SQL.

> **Imagínalo así.** Piensa en una cadena de montaje con estaciones: a una le llega una bandeja de piezas y la siguiente la recorta, la completa o la combina con otra bandeja. Cada estación recibe bandejas y entrega bandejas, así que las estaciones se pueden conectar en el orden que quieras. Las operaciones del álgebra son esas estaciones y las tablas son las bandejas.

Bastan seis operaciones para construir todas las demás. Los ejemplos usan las tablas de Café Ejemplo.

**Selección** (*selection*), $\sigma$: se queda con las **filas** que cumplen una condición. $\sigma_{\text{precio} > 3}(\text{productos})$ devuelve los 8 productos de más de 3 USD. En SQL es el `WHERE`.

**Proyección** (*projection*), $\pi$: se queda con ciertas **columnas**, y como el resultado es un conjunto, elimina las filas repetidas. $\pi_{\text{cargo}}(\text{empleados})$ devuelve 7 cargos distintos aunque haya 21 empleados. En SQL es la lista del `SELECT`, **más** `DISTINCT` para eliminar duplicados (sin `DISTINCT`, SQL los conserva).

**Producto cartesiano** (*Cartesian product*), $\times$: combina **cada** fila de la primera relación con **cada** fila de la segunda. $\text{sucursales} \times \text{categorias}$ tiene $6 \times 8 = 48$ filas. Casi nunca es lo que quieres solo: se usa como paso previo a una selección, y lo veremos con la reunión.

**Unión** (*union*), $\cup$, y **diferencia** (*set difference*), $-$: combinan relaciones **compatibles**, las que tienen los mismos atributos. $\pi_{\text{barrio}}(\text{clientes}) - \pi_{\text{barrio}}(\text{sucursales})$ da los barrios donde hay clientes pero no hay cafetería: El Prado y La Vega. En SQL son `UNION` y `EXCEPT`. La **intersección** $\cap$ se deriva: $R \cap S = R - (R - S)$.

**Renombre** (*rename*), $\rho$: cambia el nombre de una relación o de un atributo. $\rho_{\text{cat\_id} \leftarrow \text{id}}(\text{categorias})$ renombra la columna `id` a `cat_id`. Parece un detalle, pero es lo que permite combinar una tabla consigo misma o con otra que repite los nombres. En SQL es `AS`.

| Operación | Símbolo | Qué hace | SQL |
|---|---|---|---|
| Selección | $\sigma_{\text{cond}}(R)$ | Filtra filas | `WHERE` |
| Proyección | $\pi_{A,B}(R)$ | Elige columnas, sin repetidas | `SELECT DISTINCT A, B` |
| Producto | $R \times S$ | Todas las parejas de filas | `CROSS JOIN` |
| Unión | $R \cup S$ | Filas de una o de otra | `UNION` |
| Diferencia | $R - S$ | Filas de $R$ que no están en $S$ | `EXCEPT` |
| Renombre | $\rho_{B \leftarrow A}(R)$ | Cambia un nombre | `AS` |

Dos consultas completas con las seis, sobre la base de Café Ejemplo. Los nombres de los atributos van en el subíndice, y el resultado de cada una es una relación:

$$
\pi_{\text{nombre},\ \text{precio}}\bigl(\sigma_{\text{precio} > 3}(\text{productos})\bigr)
$$

```
SELECT DISTINCT nombre, precio FROM productos WHERE precio > 3;
```

$$
\pi_{\text{id}}(\text{clientes}) \;-\; \rho_{\text{id} \leftarrow \text{cliente\_id}}\bigl(\pi_{\text{cliente\_id}}(\text{pedidos})\bigr)
$$

```
SELECT id FROM clientes EXCEPT SELECT cliente_id FROM pedidos;
```

La segunda devuelve los clientes 51 y 60, los que nunca compraron. Observa que el `NULL` de los pedidos de mostrador no estorba aquí: `EXCEPT`, como `UNION` y `DISTINCT`, trata dos `NULL` como iguales, a diferencia de `=`.

*Diagrama: **Las seis operaciones sobre tablas pequeñas.** Seis recuadros, cada uno con las tablas de entrada y la de salida. Selección: de las 6 sucursales, las 2 abiertas desde 2024. Proyección: de 5 empleados, solo la columna cargo, que queda con tres valores distintos. Producto: dos sucursales por dos categorías raíz dan cuatro filas. Unión: dos listas de barrios que comparten Puerto dan su unión sin repetidos. Diferencia: los barrios de clientes menos los barrios con sucursal dan El Prado y La Vega. Renombre: la columna id de categorías pasa a llamarse cat_id.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html#02-diagrama-4))

Se consideran las operaciones **fundamentales**: ninguna se puede expresar con las otras cinco, y todo lo demás, incluso la reunión, se deriva de ellas.

> **Laboratorio interactivo: Álgebra en bloques: arma una consulta con operadores y mira la tabla intermedia de cada paso**
>
> Parte de una relación, agrega bloques (selección, proyección, renombre, producto, reunión, unión y diferencia) arrastrándolos o con un clic, y reordénalos. Cada bloque muestra la tabla que produce, y abajo ves la expresión en álgebra y su SQL, que puedes ejecutar en SQLite para comprobar que da el mismo resultado. Prueba las recetas: la reunión de productos con categorías te obliga a usar un renombre.
>
> Las relaciones de partida son las tablas pequeñas de Café Ejemplo (sucursales, categorías, productos, empleados y clientes). Los bloques usan semántica de conjuntos: la proyección, la unión y la diferencia eliminan filas repetidas, y el orden de las filas no importa. Las comparaciones con NULL dan desconocido y descartan la fila, como en SQL.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html#02-lab-1

## Reunión natural, reunión theta y división

Combinar dos tablas es la operación más frecuente de toda base de datos, y se obtiene con las seis anteriores. Si quieres cada producto con el nombre de su categoría, el primer intento es el producto cartesiano: $\text{productos} \times \text{categorias}$ tiene $21 \times 8 = 168$ filas, y solo 21 son sensatas: aquellas en que la `categoria_id` del producto coincide con el `id` de la categoría. Una **selección** sobre el producto se queda con ellas. Esa pareja, producto seguido de selección, se usa tanto que tiene nombre propio.

**Definición 2.3** (reunión theta y reunión natural). La **reunión theta** (*theta join*) de $R$ y $S$ con la condición $\theta$ es $R \bowtie_\theta S = \sigma_\theta(R \times S)$. Si $\theta$ solo usa igualdades entre atributos de $R$ y de $S$, se llama **equirreunión** (*equijoin*). La **reunión natural** (*natural join*) $R \bowtie S$ es la equirreunión sobre **todos los atributos que tienen el mismo nombre** en ambas relaciones, y los deja una sola vez en el resultado.

En SQL, la reunión theta es `JOIN … ON condición`. Con la selección escrita aparte o con `ON`, el resultado es el mismo:

```
SELECT * FROM productos, categorias WHERE productos.categoria_id = categorias.id;
SELECT * FROM productos JOIN categorias ON productos.categoria_id = categorias.id;
```

Ambas devuelven las 21 filas. La condición $\theta$ no tiene que ser una igualdad: cualquier comparación sirve (`<`, `>=`, `<>`), pero en la vida real casi todas las reuniones son equirreuniones por clave foránea.

La **reunión natural** parece más elegante, pero tiene una trampa que justifica que casi no se use. Las tablas `productos` y `categorias` comparten **dos** nombres de atributo: `id` y `nombre`. Una reunión natural exigiría que coincidan los dos, y el `id` de un producto casi nunca es el `id` de una categoría. El resultado, `SELECT * FROM productos NATURAL JOIN categorias`, es una tabla **vacía**, sin ningún error. Por eso, en SQL se prefiere la reunión con `ON`, que dice qué columnas se comparan, y en el álgebra se usa el renombre para evitar los choques de nombres.

Los tamaños muestran por qué la reunión importa más que el producto. $\text{pedidos} \times \text{detalle\_pedido}$ tendría $1.800 \times 3.237 = 5.826.600$ filas; $\text{pedidos} \bowtie_{\text{id} = \text{pedido\_id}} \text{detalle\_pedido}$ tiene 3.237, una por línea de detalle. El motor **nunca** construye el producto para después filtrarlo: la sentencia se parece, pero el plan que ejecuta no. El [capítulo 4](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html) enseña a escribir reuniones y el [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html) muestra cómo las ejecuta el motor.

*Diagrama: **Del producto a la reunión.** Una cuadrícula de 21 filas (los productos) por 8 columnas (las categorías): son las 168 combinaciones del producto cartesiano. Se resaltan las 21 que cumplen productos.categoria_id = categorias.id, una por fila: la reunión es el producto filtrado. A la derecha, los tres tamaños: 168 filas en el producto, 21 en la reunión por clave foránea y 0 en la reunión natural (que exige también que coincidan id y nombre).* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html#02-diagrama-5))

**División** (*division*). Es la operación que responde a «para todo»: ¿qué clientes han comprado **en todas** las sucursales? Se define para una relación $R(X, Y)$ y una $S(Y)$: $R \div S$ devuelve los valores de $X$ que aparecen en $R$ emparejados con **todos** los valores de $S$. Se deriva con las demás:

$$
R \div S \;=\; \pi_X(R) \;-\; \pi_X\bigl((\pi_X(R) \times S) - R\bigr)
$$

La lectura de la fórmula: tomas todos los $X$, los empareja con todos los $Y$ de $S$ ($\pi_X(R) \times S$), restas lo que de verdad existe ($-R$) y te quedan las parejas que **faltan**; los $X$ que tienen alguna pareja faltante se descartan. Con Café Ejemplo, la división

$$
\pi_{\text{cliente\_id},\ \text{sucursal\_id}}\bigl(\sigma_{\text{cliente\_id}\ \text{no es NULL}}(\text{pedidos})\bigr) \;\div\; \pi_{\text{id}}(\text{sucursales con pedidos})
$$

devuelve **29 clientes**: los que han comprado en las cinco sucursales que venden. Pero hay un detalle que enseña mucho: si el divisor son **las seis** sucursales, el resultado es vacío, porque Los Cedros todavía no ha vendido y nadie puede haber comprado «en todas».

SQL no tiene un operador de división, y se escribe con una doble negación («no existe una sucursal en la que el cliente no haya comprado»):

```
SELECT c.id FROM clientes c
WHERE NOT EXISTS (
  SELECT 1 FROM sucursales s
  WHERE s.id <> 6
    AND NOT EXISTS (
      SELECT 1 FROM pedidos p WHERE p.cliente_id = c.id AND p.sucursal_id = s.id));
```

*Diagrama: **La división, con una matriz.** Filas: seis clientes (2, 3, 5, 7, 11 y 51); columnas: las seis sucursales. Una marca indica que el cliente compró allí. El cliente 2 y el 3 compraron en las cinco con ventas, el 5 en cuatro, el 7 en dos, el 11 en tres y el 51 en ninguna. Dividir por las cinco sucursales con ventas devuelve los clientes 2 y 3 (en toda la base, 29 clientes); dividir por las seis no devuelve ninguno, porque la columna de Los Cedros está vacía para todos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html#02-diagrama-6))

## El cálculo relacional y por qué SQL es declarativo

El álgebra describe **cómo** construir un resultado: «primero filtra, luego proyecta». Codd propuso también una segunda forma de decir lo mismo, sin pasos: el **cálculo relacional** (*relational calculus*), basado en la lógica de primer orden, que describe **qué propiedades** debe cumplir lo que buscas. Los productos de más de 3 USD son, en el cálculo relacional de tuplas:

$$
\{\, t \mid t \in \text{productos} \;\wedge\; t.\text{precio} > 3 \,\}
$$

Se lee: «el conjunto de todas las tuplas $t$ que están en productos y cuyo precio es mayor que 3». Los clientes que nunca compraron:

$$
\{\, c.\text{nombre} \mid c \in \text{clientes} \;\wedge\; \neg\,\exists\, p \in \text{pedidos}\; (p.\text{cliente\_id} = c.\text{id}) \,\}
$$

«los nombres de los clientes para los que no existe un pedido que apunte a ellos». Si has visto cuantificadores (el «existe» $\exists$ y el «para todo» $\forall$), reconocerás la lógica de primer orden de [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html). Existe también una versión con **variables sobre dominios** (*domain relational calculus*), pero la de tuplas es la que inspiró a SQL.

Aquí aparece un problema: no toda fórmula del cálculo tiene sentido como consulta. $\{ t \mid \neg(t \in \text{productos}) \}$ pide «todo lo que no es un producto», un conjunto infinito. Las fórmulas **seguras** (*safe*) son las que siempre dan un resultado finito, y el siguiente resultado dice que no se pierde nada al limitarse a ellas.

**Teorema 2.4** (Codd, 1972: completitud relacional). El álgebra relacional y el cálculo relacional de tuplas **seguro** tienen el mismo poder expresivo: toda consulta que se puede escribir en uno se puede escribir en el otro.

La consecuencia práctica del teorema es enorme. Se dice que un lenguaje de consulta es **relacionalmente completo** (*relationally complete*) si puede expresar toda consulta del álgebra, y SQL lo es. El teorema garantiza que el álgebra, que se **puede ejecutar** paso a paso, es una traducción posible de lo que dices en el cálculo, que solo **describe**. SQL es un híbrido: su aspecto es el del cálculo (`SELECT ... FROM ... WHERE`, una descripción), y por dentro se traduce al álgebra.

Eso es lo que significa que SQL sea **declarativo** (*declarative*): el texto SQL dice **qué** quieres, no en qué orden ni con qué algoritmo. El motor recorre este camino:

1. **Analiza** el texto SQL y lo convierte en un árbol de operadores del álgebra (un **plan lógico**, *logical plan*), por ejemplo $\pi(\sigma(\text{productos}))$. El análisis del texto SQL es el mismo problema de [Compiladores](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html).
2. El **optimizador** reescribe ese árbol con equivalencias del álgebra (filtrar antes de reunir, por ejemplo) y escoge, entre muchas formas de ejecutarlo, la de menor costo estimado: el **plan físico** (*physical plan*).
3. El **ejecutor** corre el plan físico y devuelve filas.

Una consulta puede, entonces, escribirse de muchas maneras equivalentes (con `JOIN`, con una subconsulta, con producto y `WHERE`) y el optimizador debería llegar al mismo plan. Es el beneficio que prometía Codd en 1970: quien consulta no necesita saber si hay un índice, ni en qué orden se guardan las filas, y la base puede cambiar su organización física sin romper ninguna consulta. El [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html) dibuja ese recorrido completo, con su propio diagrama, y lo abre con un plan real.

La práctica final cuenta las filas de tres maneras de combinar dos tablas, para que veas por tu cuenta la diferencia entre producto, reunión y reunión natural.

### Práctica (en la terminal): Cuenta cuántas filas tienen el producto, la reunión y la reunión natural

Vas a comparar, sobre `cafeteria.db`, las tres formas de combinar `productos` con `categorias`. Son consultas de solo lectura.

```
# Windows (PowerShell)
sqlite3 cafeteria.db "SELECT COUNT(*) FROM productos, categorias;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM productos JOIN categorias ON productos.categoria_id = categorias.id;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM productos NATURAL JOIN categorias;"
sqlite3 cafeteria.db "EXPLAIN QUERY PLAN SELECT * FROM productos JOIN categorias ON productos.categoria_id = categorias.id;"
# Sin sqlite3, solo con Python:
python -c "import sqlite3; print(sqlite3.connect('cafeteria.db').execute('SELECT COUNT(*) FROM productos NATURAL JOIN categorias').fetchone())"

# macOS y Linux
sqlite3 cafeteria.db "SELECT COUNT(*) FROM productos, categorias;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM productos JOIN categorias ON productos.categoria_id = categorias.id;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM productos NATURAL JOIN categorias;"
sqlite3 cafeteria.db "EXPLAIN QUERY PLAN SELECT * FROM productos JOIN categorias ON productos.categoria_id = categorias.id;"
# Sin sqlite3, solo con Python:
python3 -c "import sqlite3; print(sqlite3.connect('cafeteria.db').execute('SELECT COUNT(*) FROM productos NATURAL JOIN categorias').fetchone())"
```

1. Anota las tres cuentas y la salida del plan.
2. Lee el plan: ¿aparece alguna línea que hable de «producto cartesiano» o de «escanear» ambas tablas completas?

**Qué observar:** el producto da **168** filas (21 por 8), la reunión con `ON` da **21** y la reunión natural da **0**, porque exige que coincidan también `id` y `nombre`. El plan de la reunión no recorre las 168 combinaciones: SQLite recorre una tabla y, para cada fila, busca directamente la categoría por su clave. La consulta *dice* producto más filtro; el motor hace otra cosa. Eso es SQL declarativo.

> **En la práctica.** **El álgebra está en todas partes.** Las operaciones de este capítulo reaparecen, con otros nombres, en casi toda herramienta de datos: `merge` en la biblioteca pandas de Python y los verbos `inner_join` y `left_join` de dplyr, en R, son reuniones; `filter` y `select` de dplyr son selección y proyección. Motores como Apache Spark representan cada consulta como un árbol de operadores relacionales, el plan lógico, que su optimizador reescribe antes de ejecutarla. Aprender el álgebra una vez da el mapa de todas ellas.

## La idea clave

Cada consulta SQL es una **expresión del álgebra relacional**: describes qué quieres y el motor decide cómo obtenerlo. El modelo reduce una base a conjuntos de tuplas, identificadas por **claves** y enlazadas por **claves foráneas**; la **integridad** impide que una fila apunte a la nada; y el **`NULL`**, que es ausencia y no valor, obliga a una lógica de tres valores. Con seis operaciones (selección, proyección, producto, unión, diferencia y renombre) se obtiene todo lo demás, incluidas la reunión y la división, y el teorema de Codd garantiza que lo que se puede decir en el cálculo se puede ejecutar en el álgebra.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una superclave y una clave candidata?**
  Respuesta: Una superclave es cualquier conjunto de atributos que identifica de forma única cada tupla. La clave candidata es una superclave mínima: ningún subconjunto propio suyo sigue identificando. En `sucursales`, {id, nombre} es superclave pero no candidata; {id} y {nombre} son candidatas.
- **¿Por qué `barrio` no es una clave de `sucursales` aunque hoy no se repita?**
  Respuesta: Porque las claves son propiedades del esquema, no de los datos de hoy: nada impide abrir mañana una segunda cafetería en el mismo barrio.
- **¿Qué tres operaciones pueden romper la integridad referencial y qué hace el motor?**
  Respuesta: Insertar una clave foránea que no existe, borrar una fila a la que otras apuntan y cambiar la clave de una fila a la que otras apuntan. Con la acción por omisión, el motor rechaza la sentencia; con `CASCADE` o `SET NULL`, propaga el cambio.
- **¿Qué resultado da `NULL = NULL` y por qué un `WHERE` descarta las filas donde la condición da ese resultado?**
  Respuesta: Desconocido, no verdadero: dos valores que faltan no se pueden declarar iguales. El `WHERE` solo deja pasar lo verdadero, así que descarta tanto lo falso como lo desconocido.
- **¿Por qué `cliente_id <> 15` devuelve 774 pedidos y no 1.756?**
  Respuesta: Porque los 982 pedidos sin cliente comparan `NULL <> 15`, que es desconocido, y el `WHERE` los descarta.
- **¿Cuántas filas tiene `productos × categorias`, cuántas la reunión por clave foránea y cuántas la reunión natural?**
  Respuesta: 168 (21 por 8), 21 y 0, porque la natural exige que coincidan también `id` y `nombre`.
- **¿Qué significa que SQL sea declarativo?**
  Respuesta: Que el texto describe qué resultado se quiere, no los pasos ni los algoritmos; el optimizador traduce la descripción a un plan del álgebra relacional y elige cómo ejecutarlo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **reunión externa** (*outer join*) y cómo se expresa con el álgebra?
   Pista: busca «outer join relational algebra».
2. ¿Qué lógica de tres valores usa SQL, la de Kleene o la de Łukasiewicz, y en qué casos darían resultados distintos?
   Pista: busca «Kleene Lukasiewicz three-valued logic implication».
3. ¿Qué hace `IS NOT DISTINCT FROM` y qué motores lo aceptan para comparar valores tratando dos NULL como iguales?
   Pista: busca «IS NOT DISTINCT FROM SQL standard SQLite PostgreSQL».
4. ¿Qué distingue `MATCH SIMPLE` de `MATCH FULL` en una clave foránea compuesta cuando una de sus columnas es NULL?
   Pista: busca «foreign key MATCH FULL MATCH SIMPLE composite NULL».
5. ¿Qué dos marcas de «valor faltante» propuso Codd en 1986 y por qué SQL no las adoptó?
   Pista: busca «Codd missing information applicable inapplicable A-mark I-mark».

## Para saber más

### Para saber más

- [Codd, «A Relational Model of Data for Large Shared Data Banks» (1970)](https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf) · el artículo original, que define relaciones, claves e integridad, en inglés
- [SQLite: claves foráneas](https://www.sqlite.org/foreignkeys.html) · cómo se activan y qué acciones admite, en inglés
- [SQLite: el manejo de NULL en distintos motores](https://sqlite.org/nulls.html) · una comparación de cómo se comportan los motores ante NULL, en inglés
- [PostgreSQL: restricciones](https://www.postgresql.org/docs/current/ddl-constraints.html) · claves primarias, foráneas, CHECK y NOT NULL, en inglés
- [Silberschatz, Korth y Sudarshan, «Database System Concepts»](https://www.db-book.com/) · el libro de texto estándar; los capítulos 2 y 6 cubren el modelo y el álgebra, en inglés
- [Spark SQL: semántica de NULL](https://spark.apache.org/docs/latest/sql-ref-null-semantics.html) · la lógica de tres valores en otro motor, en inglés

---

# Primeras consultas en SQL

*El gerente de Café Ejemplo quiere saber cuántos pedidos se anularon, cuáles productos cuestan 3 USD o más y qué clientes nunca dejaron un teléfono. Antes dependía de que alguien le armara el reporte; ahora le puede preguntar a la base directamente. Este capítulo enseña a hacerlo con SQL, el lenguaje de casi todas las bases de datos: elegir filas y columnas, ordenar, calcular, saber preguntar por lo que falta (NULL) y reconocer qué parte del lenguaje es de todos los motores y cuál es de cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html.

El material de Computación está en proceso de curado: puede tener errores.

## Anatomía de un `SELECT`: el orden en que se escribe y el orden en que se evalúa

Hasta aquí la base de datos ha sido algo que se mira. Ahora se le habla. Imagina que la base es un archivo enorme con ocho carpetas (sucursales, empleados, productos, clientes, pedidos y las demás) y que tú le escribes una nota al **archivista**: «de la carpeta de productos, tráeme el nombre y el precio de los que cuestan 3 dólares o más, del más caro al más barato, y solo los tres primeros». No le dices dónde está cada hoja ni cómo recorrer los estantes: le dices **qué** quieres, y él decide **cómo** conseguirlo.

> **Imagínalo así.** El archivista es el motor de la base de datos y tu nota es la consulta. Una nota bien escrita describe el resultado («los tres productos más caros de 3 USD o más») y no el camino («abre el cajón 4, revisa hoja por hoja…»). Por eso se dice que SQL es **declarativo** (*declarative*): declaras lo que quieres y el motor elige el plan. Si mañana el archivo se reorganiza con un listado nuevo para encontrar cosas más rápido, tu nota sigue valiendo igual y simplemente se atiende más rápido.

**SQL** (*Structured Query Language*, lenguaje estructurado de consultas) nació en los laboratorios de IBM a principios de los años setenta, con el nombre SEQUEL, de la mano de Donald Chamberlin y Raymond Boyce (su artículo es de 1974). Estaba pensado para que alguien sin formación de programador pudiera consultar los datos relacionales de Codd. ANSI (*American National Standards Institute*, el instituto de normas de Estados Unidos) lo estandarizó en 1986 y la ISO (*International Organization for Standardization*, organización internacional de normalización) en 1987, y desde entonces el estándar se revisa cada pocos años (SQL-92, SQL:1999, SQL:2003, SQL:2011, SQL:2016 y SQL:2023). Una **consulta** (*query*) es una sentencia de SQL que lee datos, y la más usada de todas es el `SELECT`. Esta es la primera:

```
SELECT nombre, precio
FROM productos
WHERE precio >= 3
ORDER BY precio DESC, id
LIMIT 3;
```

El resultado es una tabla de tres filas y dos columnas: Sándwich de pavo (4,50), Tostada de aguacate (4,25) y Cheesecake (3,75). La consulta termina con `, id` para desempatar: Cheesecake y la Quiche de espinaca cuestan lo mismo (3,75) y, sin ese desempate, el motor podría entregar cualquiera de las dos (la sección 3 lo explica). Cada trozo que empieza con una palabra reservada es una **cláusula** (*clause*): `SELECT` dice qué columnas quieres, `FROM` de qué tabla, `WHERE` qué filas, `ORDER BY` en qué orden y `LIMIT` cuántas. Las cláusulas van siempre en ese orden, y el punto y coma cierra la sentencia. Las mayúsculas en las palabras reservadas son costumbre y no obligación (`select` funciona igual), y los saltos de línea tampoco importan: sirven para leer.

Fíjate en dos cosas de la consulta. Primero, filtra **filas** con `WHERE` y elige **columnas** con `SELECT`. Esas son las dos operaciones más básicas del álgebra relacional del [capítulo 2](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html): la **selección** (σ, recorta en horizontal) y la **proyección** (π, recorta en vertical). Segundo, el resultado de una consulta es otra tabla, y por eso se puede volver a consultar (cap. 4 y 5).

*Diagrama: **Filtrar filas, elegir columnas.** A la izquierda, nueve filas de `productos`. `WHERE precio >= 3` conserva tres (las verdes) y `SELECT nombre, precio` conserva dos de las cuatro columnas mostradas (las rosadas). A la derecha queda el resultado: tres filas y dos columnas. La figura solo filtra esas nueve filas, sin `ORDER BY` ni `LIMIT`; por eso no coincide con la consulta de arriba, que sí ordena y corta sobre toda la tabla.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-diagrama-2))

Ahora lo que hace especial a SQL, y que confunde a casi todos al principio: **el orden en que se escribe una consulta no es el orden en que el motor la lee.** Se escribe empezando por `SELECT`, pero el motor empieza por `FROM`: primero necesita saber de qué tabla hablamos; después descarta las filas con `WHERE`; si hay agrupación, la hace; recién entonces calcula las columnas del `SELECT`, quita duplicados con `DISTINCT`, ordena con `ORDER BY` y corta con `LIMIT`. Es como el archivista: antes de leer qué campos quieres, abre la carpeta.

*Diagrama: **Se escribe en un orden y se evalúa en otro.** A la izquierda, las cláusulas tal como las escribes. A la derecha, el orden en que el motor las aplica con una consulta sobre `clientes`, y cuántas filas quedan en cada paso: 60, 46, 46, 8, 8 y 3. Las flechas punteadas unen cada cláusula escrita con su turno de evaluación; `SELECT` es la que más se desplaza.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-diagrama-1))

La figura sigue esta consulta, que pide los tres primeros barrios, en orden alfabético, donde viven clientes con teléfono registrado:

```
SELECT DISTINCT barrio
FROM clientes
WHERE telefono IS NOT NULL
ORDER BY barrio
LIMIT 3;
```

Esto no es un detalle académico: explica errores que verás todos los días. Un alias que defines en el `SELECT` (lo vemos en la sección 4) todavía no existe cuando corre el `WHERE`, así que PostgreSQL rechaza una consulta que lo use ahí (SQLite, más permisivo, la acepta). En cambio `ORDER BY` se evalúa después del `SELECT`, y sí ve los alias. Y explica por qué el `WHERE` no puede usar funciones de agregación como `SUM`: cuando se aplica, los grupos todavía no existen (para eso está `HAVING`, en el [capítulo 4](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html)).

> **Laboratorio interactivo: Orden de evaluación: escribe una consulta y mira resaltarse cada cláusula en el orden en que el motor la aplica**
>
> Pulsa «Siguiente paso» para recorrer las cláusulas en el orden del motor: verás cuál se resalta y cuántas filas quedan después de cada una (el motor de SQLite las cuenta de verdad). Cambia la consulta, por ejemplo el umbral de `precio` o el criterio de `ORDER BY`, y observa en qué paso cambia el número de filas. Una consulta con `DISTINCT` muestra por qué ese paso va después del `SELECT`. El ejemplo «alias en el WHERE» falla a propósito: el laboratorio sigue el orden del motor, el `WHERE` corre antes del `SELECT`, y su mensaje explica por qué PostgreSQL rechaza esa consulta aunque SQLite la acepte.
>
> El laboratorio parte tu consulta en cláusulas y ejecuta de verdad, en SQLite, cada paso parcial para contar las filas que quedan. Entiende una sentencia con `SELECT`, `FROM` (con sus `JOIN`), `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` y `OFFSET`; no entiende subconsultas ni varias sentencias. El ejemplo del alias en el `WHERE` falla a propósito: es la forma de ver por qué.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-lab-2

Las otras dos piezas del lenguaje que no son consultas se verán más adelante: las que definen tablas (`CREATE TABLE`) y las que cambian datos (`INSERT`, `UPDATE`, `DELETE`) están en el [capítulo 6](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html). Y para el curioso: el motor, antes de ejecutar la nota, la **analiza** como un compilador analiza un programa, separando palabras y comprobando que la gramática esté bien (eso se cuenta en [Compiladores, análisis léxico](https://aaramirez.github.io/compiladores/02-analisis-lexico.html) y [análisis sintáctico](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html)).

## Filtrar con `WHERE`: comparaciones, `BETWEEN`, `IN` y `LIKE`

El `WHERE` lleva un **predicado** (*predicate*): una condición que cada fila cumple o no. La fila entra al resultado solo si el predicado es verdadero. Los operadores de comparación son los de siempre: `=`, `<>` (distinto; casi todos los motores aceptan también `!=`), `<`, `<=`, `>`, `>=`. Se combinan con `AND`, `OR` y `NOT`, y se agrupan con paréntesis.

```
SELECT nombre, cargo, salario
FROM empleados
WHERE cargo = 'Barista' AND salario >= 950;
```

Los textos van entre **comillas simples** (`'Barista'`); las dobles son para nombres de tablas y columnas. Si el texto lleva una comilla, se duplica (`'L''Étoile'`). Un error clásico es mezclar `AND` y `OR` sin paréntesis: `AND` se evalúa antes que `OR`, igual que la multiplicación antes que la suma. `WHERE cargo = 'Gerente' OR cargo = 'Barista' AND salario > 1000` significa «gerentes de cualquier sueldo, o baristas con más de 1.000», y quizá no es lo que querías. Cuando mezcles los dos, pon paréntesis aunque no hagan falta.

Para no escribir comparaciones largas hay tres atajos.

**`BETWEEN`** pregunta si un valor está en un rango, **con los dos extremos incluidos**: `precio BETWEEN 2 AND 3` equivale a `precio >= 2 AND precio <= 3`.

**`IN`** pregunta si un valor está en una lista: `barrio IN ('Centro', 'Puerto')` equivale a `barrio = 'Centro' OR barrio = 'Puerto'`, pero se lee mejor y escala a veinte opciones. La lista puede ser también el resultado de otra consulta (una subconsulta, en el capítulo 4).

**`LIKE`** busca patrones en un texto, con dos **comodines** (*wildcards*): `%` reemplaza cualquier cantidad de caracteres (incluso ninguno) y `_` reemplaza exactamente uno. `nombre LIKE 'C%'` encuentra los productos cuyo nombre empieza con C (Café frío, Capuchino, Cheesecake, Chocolate caliente y Croissant); `'%ca%'` los que llevan «ca» en cualquier parte; `'_s%'`, los que tienen una *s* como segunda letra. Para buscar un `%` de verdad se le antepone un carácter de escape con `ESCAPE`. Si el patrón empieza con `%`, el motor no puede usar un **índice** (*index*, una estructura auxiliar ordenada que acelera las búsquedas, como el índice alfabético de un libro) ordenado (el capítulo 9 explica por qué): buscar «que empiece con» es barato y «que contenga» es caro.

```
SELECT id, nombre, barrio
FROM clientes
WHERE barrio IN ('Centro', 'Puerto')
  AND nombre LIKE 'M%';
```

Hay una trampa en `BETWEEN` que arruina reportes enteros. Las fechas de los pedidos de Café Ejemplo no son solo días: son **marcas de tiempo** (*timestamps*) como `2026-02-28 14:30:00`. Entonces `fecha BETWEEN '2026-02-01' AND '2026-02-28'` se lee como «hasta las 00:00:00 del 28», y todos los pedidos del 28 de febrero después de la medianoche se quedan fuera. Con la base real da **503** pedidos y la respuesta correcta es **520**: se pierden 17. La forma segura de pedir un mes es un rango **semiabierto**, que incluye el inicio y excluye el final:

```
SELECT COUNT(*) FROM pedidos
WHERE fecha >= '2026-02-01' AND fecha < '2026-03-01';   -- 520
```

> **Un caso real.** Una contadora compara las ventas de febrero de una cadena de cafeterías contra el cierre de caja y la caja registra más ventas que el reporte: faltan pedidos. El analista había escrito `BETWEEN '2026-02-01' AND '2026-02-28'` y, sin darse cuenta, descartó todo lo vendido el último día del mes después de la medianoche, porque la columna guardaba fecha y hora. El error no produce ningún mensaje: el reporte sale limpio, con cifras plausibles y equivocadas. Es el patrón de la mayor parte de los errores de SQL, los que no fallan sino que **responden otra pregunta**. La defensa es contrastar cada cifra con un total que ya conozcas (aquí, 520 pedidos de febrero) antes de enviarla.

## Ordenar y paginar: `ORDER BY`, `LIMIT` y `OFFSET`

Una tabla relacional **no tiene orden**: es un conjunto de filas, y la base puede devolverlas en el que le salga más barato. Si el orden importa, hay que pedirlo con `ORDER BY`. Sin él, que hoy salgan en el orden de inserción es una coincidencia, y puede cambiar mañana después de una actualización o un cambio de plan.

```
SELECT nombre, salario
FROM empleados
ORDER BY salario DESC, nombre;
```

`ASC` (ascendente) es lo normal y se puede omitir; `DESC` invierte. Se pueden poner varias columnas: la segunda desempata la primera. Se puede ordenar por una expresión, por un alias del `SELECT` o por la posición de la columna (`ORDER BY 2`, que conviene evitar porque se rompe al cambiar el `SELECT`). Los textos se ordenan según la **colación** (*collation*), la regla de comparación del idioma: en la colación binaria de SQLite todas las mayúsculas van antes que las minúsculas, y en una colación española «Álvaro» va junto a «Alberto». Y dónde caen los NULL en el orden ascendente depende del motor (sección 7): en SQLite quedan al principio y en PostgreSQL, al final.

`LIMIT n` corta el resultado a las primeras *n* filas, y `OFFSET m` se salta las primeras *m* antes de contar. Con ellos se **pagina** (*pagination*): una pantalla que muestra los productos de a tres por página pide `LIMIT 3 OFFSET 0`, luego `LIMIT 3 OFFSET 3`, luego `OFFSET 6`. `LIMIT` sin `ORDER BY` devuelve «las primeras n que encuentre», lo cual casi nunca es lo que se quiere: `LIMIT` y `ORDER BY` van juntos.

*Diagrama: **Paginar.** Los productos, ordenados por precio descendente y desempatados por `id`, en páginas de tres. Cada página es la misma consulta con un `OFFSET` distinto. El motor ordena todo, cuenta las filas del `OFFSET` y las descarta, y devuelve las siguientes; por eso un `OFFSET` enorme cuesta caro.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-diagrama-6))

Para que las páginas sean estables, el `ORDER BY` debe terminar con una columna **única** (casi siempre el `id`). Dos productos cuestan 3,75 (Cheesecake y Quiche de espinaca) y otros dos cuestan 3,50. Si ordenas solo por `precio`, el motor es libre de ponerlos en cualquier orden, y un producto podría saltarse o repetirse entre una página y la siguiente. Con `ORDER BY precio DESC, id` el orden es total y cada fila aparece una sola vez. `OFFSET` tiene otro defecto: para llegar a la página 500 el motor debe producir y tirar las 1.500 filas anteriores. Cuando eso importa se usa la **paginación por llave** (*keyset pagination*): en vez de «salta 1.500», se pide «los que vienen después del último que vi» (`WHERE id > 1500 ORDER BY id LIMIT 3`), que aprovecha un índice (capítulo 9).

El estándar SQL llama a esto `OFFSET … ROWS FETCH FIRST n ROWS ONLY`; `LIMIT` es una abreviatura de PostgreSQL, SQLite y MySQL que, en la práctica, usa casi todo el mundo (SQL Server usa `TOP`; sección 7).

> **Laboratorio interactivo: Editor de SQL con la base de las cafeterías: responde diez preguntas del gerente y mira el resultado al instante**
>
> Elige una pregunta, escribe tu consulta y pulsa «Ejecutar» para ver la tabla; «Comprobar» la compara con la respuesta correcta que calcula el mismo motor. Si te atascas, «Una pista» te dice qué cláusula usar y «Ver una solución» escribe una consulta que funciona. Las preguntas 3, 9 y 10 usan `IS NULL` y `DISTINCT`, que se explican en las secciones 5 y 6: puedes dejarlas para después. El editor también acepta cualquier otra consulta que se te ocurra.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-lab-1

Las diez preguntas del gerente son estas, con la respuesta que debe dar la base:

| # | Pregunta | Respuesta |
|---|---|---|
| 1 | ¿Cuántos pedidos hay registrados en el trimestre? | 1.800 |
| 2 | ¿Qué productos cuestan 3 USD o más, del más caro al más barato? | 9 productos, del Sándwich de pavo (4,50) al Latte (3,00) |
| 3 | ¿Cuántos clientes no dejaron teléfono? | 14 |
| 4 | ¿Cuáles son los cinco pedidos más recientes? | 2791, 2786, 2797, 2799 y 2794 (todos del 31 de marzo) |
| 5 | ¿Cuántos pedidos se anularon? | 35 |
| 6 | ¿Qué clientes viven en Centro o Puerto? | 17 clientes |
| 7 | ¿Qué productos empiezan con la letra C? | Café frío, Capuchino, Cheesecake, Chocolate caliente y Croissant |
| 8 | ¿Cuántos pedidos hubo en febrero de 2026? | 520 |
| 9 | ¿Cuántos pedidos son de mostrador, sin cliente registrado? | 982 |
| 10 | ¿En qué barrios hay clientes, sin repetir? | 8 barrios |

Si la 4 te devuelve otro orden, mira cómo desempatas, y si la 8 te da 503, vuelve a la trampa de `BETWEEN`.

## Expresiones, alias y funciones de texto, número y fecha

El `SELECT` no solo elige columnas: calcula. Cada elemento de su lista es una **expresión** (*expression*), que puede ser una columna, un literal, una operación entre ellas o una función. Y cada una puede llevar un **alias** (*alias*), un nombre nuevo para la columna del resultado, con `AS`:

```
SELECT nombre,
       salario,
       salario * 12 AS salario_anual
FROM empleados
WHERE cargo = 'Gerente'
ORDER BY salario_anual DESC, nombre;
```

Tomando el salario como mensual, los dos gerentes mejor pagados ganan 18.000 al año, los dos siguientes 17.400 y los dos de las sucursales más nuevas, 16.800. Aritmética hay la de siempre (`+`, `-`, `*`, `/`, y `%` para el resto), y con ella un cuidado de principiante: **la división de enteros**. En SQLite y PostgreSQL, `7 / 2` da `3`, no `3,5`, porque ambos operandos son enteros; para obtener decimales hay que escribir `7 / 2.0` o convertir el tipo con `CAST` (*cast*, conversión de un valor a otro tipo), como en `CAST(7 AS REAL)`. MySQL, en cambio, da 3,5 con el mismo `/` (para la división entera tiene `DIV`). Es el tipo de diferencia que no avisa.

Funciones hay cientos; las que más se usan, y que existen con el mismo nombre en casi todos los motores, son pocas:

- **Texto:** `UPPER(x)` y `LOWER(x)` cambian mayúsculas; `LENGTH(x)` cuenta caracteres; `SUBSTR(x, inicio, largo)` extrae un trozo (se cuenta desde 1); `TRIM(x)` quita espacios de los extremos; `REPLACE(x, a, b)` cambia un texto por otro. Para pegar textos, el estándar usa `||`: `nombre || ' (' || barrio || ')'` da «Fabiola Cárdenas (Puerto)». MySQL y SQL Server usan otra forma (sección 7).
- **Número:** `ABS`, `ROUND(x, decimales)`, `MIN` y `MAX` de dos valores (en SQLite, `MAX(a, b)`; en otros, `GREATEST`).
- **Fecha:** aquí los dialectos divergen más. SQLite guarda las fechas como texto y ofrece `date(x)`, `strftime('%Y-%m', x)` para extraer partes y `julianday(x)` para restar fechas. PostgreSQL tiene tipos de fecha verdaderos y funciones como `EXTRACT(MONTH FROM x)`, `date_trunc('month', x)` y `to_char`. Todos tienen `CURRENT_DATE`.

```
SELECT nombre,
       ingreso,
       CAST(julianday('2026-03-31') - julianday(ingreso) AS INTEGER) AS dias_en_la_empresa
FROM empleados
ORDER BY ingreso
LIMIT 3;
```

Para Teresa Ibarra, la directora, eso da 2.637 días al cierre del trimestre. (El `CAST` convierte el resultado a entero. En PostgreSQL la misma cuenta se escribe `DATE '2026-03-31' - ingreso`, que ya da días.) Una fecha es un tipo, no un texto: no la guardes como `'31/03/2026'`, porque no se ordena bien y no se puede restar; usa siempre el formato `AAAA-MM-DD` (ISO 8601, la norma internacional para escribir fechas y horas), que además se ordena alfabéticamente como se ordena cronológicamente.

Dos precisiones sobre los alias. En SQLite se pueden usar en el `WHERE` (`SELECT precio + 0.5 AS grande FROM productos WHERE grande >= 4` funciona), y en PostgreSQL no: ahí hay que repetir la expresión, porque el `SELECT` se evalúa después, como mostró la sección 1. Y un alias con espacios o tildes va entre comillas dobles; mejor evitarlo y usar `snake_case` (*snake case*, palabras en minúsculas unidas con guion bajo, como `salario_anual`), igual que las tablas del curso. Además, el `CASE` (una expresión condicional, «si precio ≥ 3 entonces 'caro' si no 'barato'») y las funciones de ventana llegan en el [capítulo 5](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html).

## NULL en las consultas: `IS NULL`, `COALESCE` y los conteos

Algunos clientes no dejaron teléfono. ¿Qué se guarda en esa columna? No un cero ni una cadena vacía: se guarda **NULL**, la marca de «aquí no hay valor». Y 982 de los 1.800 pedidos no tienen cliente (venta de mostrador, sin registrarse), así que su `cliente_id` también es NULL. Qué significa exactamente ese vacío, y por qué una comparación con él da **desconocido** en lugar de verdadero o falso, es la lógica de tres valores del [capítulo 2](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html); aquí solo está lo que necesitas para escribir consultas con NULL sin que se te pierdan filas.

> **Imagínalo así.** Piensa en una libreta de teléfonos con algunas casillas en blanco. Para saber a quién le falta el teléfono no le pides al archivista «los que tengan un teléfono igual a nada», porque «nada» no es un número con el que se pueda comparar: le pides «los que tengan la casilla vacía». Si vas a imprimir la libreta, tú decides qué escribir en las casillas vacías («sin teléfono»), y si cuentas cuántos teléfonos hay, no cuentas las casillas vacías. Preguntar por la casilla, rellenarla y contar sin ella son las tres herramientas de esta sección.

*Diagrama: **Qué escribir para cada pregunta sobre NULL.** Una tabla de seis filas con la base de Café Ejemplo: preguntar si falta el teléfono (`telefono IS NULL`, 14 clientes), preguntar si lo dejaron (`telefono IS NOT NULL`, 46), contar filas y contar datos (`COUNT(*)` da 60 y `COUNT(telefono)` da 46), mostrar un texto donde falta (`COALESCE`), evitar dividir entre cero (`NULLIF`) y, en rojo, lo que no funciona: `telefono = NULL`, que no devuelve ninguna fila.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-diagrama-3))

**Preguntar por la ausencia.** Como cualquier comparación con NULL da desconocido y el `WHERE` solo deja pasar lo verdadero, `x = NULL` no encuentra nada, ni siquiera las filas que sí tienen NULL. Para preguntar por la ausencia existen dos predicados propios, `IS NULL` e `IS NOT NULL`:

```
SELECT COUNT(*) FROM clientes WHERE telefono = NULL;        -- 0: nunca es verdadero
SELECT COUNT(*) FROM clientes WHERE telefono IS NULL;       -- 14
SELECT COUNT(*) FROM clientes WHERE telefono IS NOT NULL;   -- 46
```

*Diagrama: **Adónde van los 60 clientes.** Para tres condiciones sobre `telefono`, cada barra reparte a los clientes entre verdadero, falso y desconocido. `telefono = NULL` deja a todos como desconocidos y no devuelve nada; `telefono IS NOT NULL` conserva a los 46 que dejaron teléfono; `telefono IS NULL` es la manera correcta de buscar a los 14 que no.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-diagrama-4))

> **Laboratorio interactivo: Tabla de verdad de tres valores: combina verdadero, falso y desconocido con AND, OR y NOT**
>
> Es la tabla del capítulo 2, aquí para jugar con ella. Elige un operador y dos valores y mira el resultado, resaltado en la tabla completa. Después prueba el interruptor «WHERE»: aplica la regla de que solo pasan las filas verdaderas a seis filas de ejemplo con teléfono y sin él, y muestra cuáles se quedan según el predicado que elijas.
>
> Los seis clientes son filas reales de la base de Café Ejemplo: tres con teléfono (uno de ellos, el 1, es el de la comparación) y tres sin él. La columna «valor» muestra qué da la condición (verdadero, falso o desconocido) para cada fila.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-lab-3

**Contar.** `COUNT(*)` cuenta filas y `COUNT(columna)` cuenta solo las que **no** son NULL: los agregados ignoran los NULL. Por eso `SELECT COUNT(*), COUNT(telefono) FROM clientes` da 60 y 46, y la diferencia, 14, son las casillas en blanco. Es la forma más rápida de saber cuántos datos faltan en una columna.

**Rellenar y evitar errores.** NULL se contagia: `precio + NULL` es NULL y `'Hola ' || NULL` también. Para que un reporte no muestre un vacío hay dos funciones. `COALESCE(x, y, ...)` devuelve el primer valor que no es NULL (`COALESCE(telefono, 'sin teléfono')` muestra el teléfono si existe y el texto si falta), y `NULLIF(x, y)` devuelve NULL si los dos son iguales, lo que sirve para evitar una división entre cero: `a / NULLIF(b, 0)`. Y un detalle que sorprende: `ORDER BY`, `DISTINCT` y `GROUP BY` tratan los NULL como iguales entre sí (los agrupan en un solo bloque), aunque la comparación `=` no lo haga. La última trampa clásica, `NOT IN` con una lista que trae NULL, se explica en el capítulo 2 y se resuelve en el [capítulo 4](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html).

### Práctica (en la terminal): Ejecuta las consultas con NULL y compara con las cifras del capítulo

Vas a correr seis consultas sobre la base de Café Ejemplo y a comparar cada resultado con el capítulo. Necesitas la base `cafeteria.db` de la práctica del capítulo 1. Si todavía no la tienes: crea la carpeta `bd`, descarga `cafeteria.sql` en ella (`curl.exe -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql` en Windows; `curl -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql` en macOS y Linux) y cárgala con Python, como se explica allí. Todo ocurre en un archivo de tu carpeta, sin tocar nada más.

Primero, con la línea de órdenes de SQLite (`sqlite3`; en Windows se instala con `winget install SQLite.SQLite`, en macOS ya viene y en Linux con `sudo apt install sqlite3`):

```
# Windows (PowerShell)
cd $HOME\bd
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE telefono = NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE telefono IS NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE telefono IS NOT NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*), COUNT(telefono) FROM clientes;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE COALESCE(telefono, 'sin teléfono') = 'sin teléfono';"

# macOS y Linux
cd ~/bd
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE telefono = NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE telefono IS NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE telefono IS NOT NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*), COUNT(telefono) FROM clientes;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes WHERE COALESCE(telefono, 'sin teléfono') = 'sin teléfono';"
```

Si prefieres no instalar nada más que Python, guarda este programa como `nulos.py` en la carpeta `bd` y córrelo (con `python nulos.py`, o `python3 nulos.py` en macOS y Linux):

```
import sqlite3

db = sqlite3.connect("cafeteria.db")
consultas = [
    "SELECT COUNT(*) FROM clientes WHERE telefono = NULL",
    "SELECT COUNT(*) FROM clientes WHERE telefono IS NULL",
    "SELECT COUNT(*) FROM clientes WHERE telefono IS NOT NULL",
    "SELECT COUNT(*), COUNT(telefono) FROM clientes",
    "SELECT COUNT(*) FROM clientes WHERE COALESCE(telefono, 'sin teléfono') = 'sin teléfono'",
]
for c in consultas:
    print(db.execute(c).fetchone(), "<-", c)
```

**Qué observar:** que la primera consulta devuelve 0 aunque haya 14 clientes sin teléfono (la segunda devuelve 14 y la tercera 46), que `COUNT(*)` da 60 y `COUNT(telefono)` da 46, y que con `COALESCE` los 14 vacíos se vuelven el texto «sin teléfono» y se pueden contar con un `=` normal. Cambia `COALESCE(telefono, 'sin teléfono')` por `COALESCE(telefono, '')` y comprueba que el resultado de la comparación cambia: el valor de relleno lo eliges tú.

## `DISTINCT` y los duplicados

En las tablas de la base no debería haber filas repetidas, pero los **resultados** de las consultas sí las tienen. `SELECT barrio FROM clientes` devuelve 60 filas, una por cliente, con cada barrio repetido muchas veces. Para quedarse con una de cada una se escribe `DISTINCT` justo después de `SELECT`: `SELECT DISTINCT barrio FROM clientes` devuelve las **8** que hay, de Bellavista a San Rafael.

`DISTINCT` no actúa sobre una columna, sino sobre **la fila entera del resultado**: `SELECT DISTINCT barrio, alta` quita solo las parejas repetidas de barrio y fecha de alta, y casi no quita nada. Cuenta los NULL como iguales entre sí: `SELECT DISTINCT cliente_id FROM pedidos` devuelve 59 filas, los 58 clientes que compraron y una más para el NULL del mostrador. Y tiene una versión dentro de los agregados: `COUNT(DISTINCT cliente_id)` cuenta valores distintos, ignorando los NULL, y da 58.

Que SQL devuelva duplicados no es un descuido: una tabla en SQL es un **multiconjunto** (*bag*, o *multiset*), que admite repetidos, y el modelo relacional de Codd es un conjunto, que no (el capítulo 2 y [Matemáticas discretas, relaciones](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html) lo explican). Quitar duplicados no es gratis: el motor debe ordenar o crear una **tabla hash** (*hash table*, una estructura que ubica cada valor con una cuenta hecha sobre él) con todo el resultado, y para eso los algoritmos de [ordenamiento](https://aaramirez.github.io/algoritmos/03-ordenamiento.html) y las [tablas hash](https://aaramirez.github.io/algoritmos/05-tablas-hash.html) del curso de Algoritmos. Si tu consulta ya produce filas únicas, un `DISTINCT` de más solo hace más lento el resultado.

Y hay un uso que debe despertar sospecha: `DISTINCT` como **curita**. Cuando una consulta con reuniones (capítulo 4) devuelve filas repetidas que no deberían estar, la tentación es escribir `DISTINCT` para que «se vea bien». Casi siempre eso esconde un error en la reunión, y el resultado queda mal de otra manera, por ejemplo con una suma multiplicada. Antes de añadir `DISTINCT`, pregunta de dónde vienen los duplicados.

## Los dialectos: lo común a PostgreSQL, SQLite, MySQL y SQL Server

Todo lo que viste vale casi igual en cualquier motor, porque el núcleo de SQL (`SELECT`, `FROM`, `WHERE`, `ORDER BY`, `GROUP BY`, las reuniones y los agregados) es estándar y se ha mantenido estable durante décadas. Pero cada fabricante tiene su **dialecto** (*dialect*): extensiones, atajos y decisiones propias que el estándar no cubre o que cubre de otra forma. Aprender SQL es aprender, sobre todo, el núcleo común; los dialectos son un apéndice del que hay que saber que existe.

Este curso usa dos motores: **SQLite**, una biblioteca de un solo archivo que corre dentro de tu navegador y de tu teléfono, y **PostgreSQL**, el motor de código abierto más completo, para lo que SQLite no hace. Los otros dos grandes, **MySQL** (y su hermano MariaDB) y **SQL Server** (de Microsoft; su dialecto se llama T-SQL, de *Transact-SQL*), hacen cosas distintas. La figura lista las diferencias que más muerden.

*Diagrama: **Lo que cambia entre motores.** Siete filas con la misma intención escrita de cuatro maneras: limitar el resultado, concatenar textos, obtener año y mes de una fecha, comparar con `LIKE`, ordenar con NULL, dividir 7 entre 2 y poner comillas a un nombre. Lo común es la mayor parte del lenguaje; lo que cambia es lo de la tabla.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html#03-diagrama-5))

Tres consejos prácticos. **Primero**, escribe lo más cerca del estándar que puedas: `COALESCE` en vez de la función propia de cada motor, `CASE` en vez de `IF`, `FETCH FIRST` si el motor lo admite, `CURRENT_DATE` en vez de `GETDATE()` o `NOW()`. **Segundo**, nunca copies una consulta de un foro sin saber para qué motor es: el error más común al migrar es una función de fechas o un `LIMIT`. **Tercero**, **verifica en el motor que usará tu equipo**: una consulta que funciona en SQLite puede fallar en PostgreSQL, porque SQLite es más permisivo (acepta alias en el `WHERE`, columnas sin agrupar y tipos mezclados en una columna). Si puedes elegir con cuál probar, elige el más estricto, que rechaza lo dudoso en vez de callarlo. Los laboratorios del curso corren SQLite dentro del navegador, y PostgreSQL (también dentro del navegador) en los capítulos que lo necesitan.

Un asistente de inteligencia artificial escribe SQL muy bien, pero casi siempre en el dialecto más frecuente en sus datos de entrenamiento (muchas veces PostgreSQL o MySQL). Dile siempre el motor y la versión, y pídele la consulta con el esquema pegado: el [capítulo 14](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html) trata esa práctica.

## La idea clave

SQL es **declarativo**: describes el resultado que quieres y el motor decide cómo obtenerlo. Una consulta se escribe empezando por `SELECT`, pero el motor la lee empezando por `FROM`, y el orden es `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `DISTINCT`, `ORDER BY` y `LIMIT`. `WHERE` conserva solo las filas para las que el predicado es **verdadero**; con NULL las comparaciones dan **desconocido** y esas filas se pierden, por eso se pregunta con `IS NULL` y no con `= NULL`. Para pedir un mes de fechas con hora se usa un rango semiabierto, para paginar hay que ordenar con una columna única, y lo que cambia entre PostgreSQL, SQLite, MySQL y SQL Server es un conjunto pequeño y conocido. SQL se escribe empezando por `SELECT`, pero el motor lo lee empezando por `FROM`.

## Pruébate

### Pruébate

- **¿En qué orden evalúa el motor las cláusulas de un `SELECT`, y por qué un alias del `SELECT` no se puede usar en el `WHERE` de PostgreSQL?**
  Respuesta: `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `DISTINCT`, `ORDER BY` y `LIMIT`. El alias se crea en el `SELECT`, que se evalúa después del `WHERE`, así que cuando el `WHERE` corre el alias todavía no existe. `ORDER BY` sí lo ve, porque va después.
- **¿Por qué `WHERE fecha BETWEEN '2026-02-01' AND '2026-02-28'` pierde pedidos si la columna guarda fecha y hora, y cómo se corrige?**
  Respuesta: `'2026-02-28'` equivale a las 00:00:00 de ese día, así que todo lo posterior del 28 queda fuera (503 pedidos en vez de 520). Se corrige con un rango semiabierto: `fecha >= '2026-02-01' AND fecha < '2026-03-01'`.
- **Hay 60 clientes y 14 no tienen teléfono. ¿Qué devuelven `COUNT(*)` y `COUNT(telefono)`, y por qué?**
  Respuesta: 60 y 46. `COUNT(*)` cuenta filas y `COUNT(columna)` cuenta solo los valores que no son NULL.
- **¿Por qué `WHERE telefono = NULL` devuelve cero filas aunque haya clientes sin teléfono?**
  Respuesta: Porque cualquier comparación con NULL da desconocido, no verdadero, y el `WHERE` solo conserva las filas verdaderas. Para buscar ausencias se usa `IS NULL`.
- **¿Qué hace `COALESCE(telefono, 'sin teléfono')` y en qué se diferencia de `telefono IS NULL`?**
  Respuesta: `COALESCE` devuelve el primer valor que no es NULL: el teléfono si existe y el texto si falta, y sirve para mostrar. `IS NULL` es una condición para filtrar las filas donde falta.
- **¿Para qué sirve agregar el `id` al final de un `ORDER BY` cuando se pagina con `LIMIT` y `OFFSET`?**
  Respuesta: Para que el orden sea total: sin una columna única, las filas con el mismo valor pueden salir en distinto orden entre una consulta y la siguiente, y una fila se repite o se salta entre páginas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿En qué se diferencia `LIKE` de una expresión regular (`~` en PostgreSQL, `REGEXP` en MySQL) y cuándo conviene cada una?
   Pista: busca «LIKE vs regular expressions PostgreSQL performance».
2. ¿Cómo se consigue el efecto de `NULLS LAST` en MySQL y SQL Server, que no tienen esa cláusula?
   Pista: busca «MySQL order by nulls last emulate».
3. ¿Cómo se declara una colación que no distinga mayúsculas ni tildes en PostgreSQL (con ICU) y en SQLite (`COLLATE NOCASE`), y qué límite tiene?
   Pista: busca «PostgreSQL nondeterministic collation accent insensitive».
4. ¿Por qué Oracle trata la cadena vacía como NULL, y qué problemas trae al migrar a otro motor?
   Pista: busca «Oracle empty string NULL migration PostgreSQL».
5. ¿Qué hace `TABLESAMPLE` para tomar una muestra aleatoria de filas sin leer toda la tabla?
   Pista: busca «TABLESAMPLE SYSTEM BERNOULLI PostgreSQL».
6. ¿Qué cambios trajo `FETCH FIRST ... ROWS ONLY` al estándar y qué es `WITH TIES`?
   Pista: busca «SQL:2008 FETCH FIRST WITH TIES».

## Para saber más

### Para saber más

- [Julia Evans, «SQL queries don't start with SELECT»](https://jvns.ca/blog/2019/10/03/sql-queries-don-t-start-with-select/) · el orden de evaluación explicado con ejemplos, en inglés
- [SQLBolt, lecciones interactivas de SQL](https://sqlbolt.com/) · ejercicios de SELECT, WHERE, ORDER BY y LIMIT en el navegador, en inglés
- [SQLite, «NULL handling»](https://www.sqlite.org/nulls.html) · cómo se comportan los NULL en SQLite frente a otros motores, en inglés
- [PostgreSQL, documentación de SELECT](https://www.postgresql.org/docs/current/sql-select.html) · la sintaxis completa de la sentencia, en inglés
- [Use The Index, Luke: paginar con llaves](https://use-the-index-luke.com/sql/partial-results/fetch-next-page) · por qué OFFSET se vuelve lento y qué usar en su lugar, en inglés
- [E. F. Codd, «A Relational Model of Data for Large Shared Data Banks» (1970)](https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf) · el artículo que dio origen al modelo que SQL consulta, en inglés

---

# Reunir tablas y agrupar

*Casi ningún reporte sale de una sola tabla. «Ventas por sucursal y por mes» necesita pedidos, sus líneas de detalle y las sucursales, y después sumar. Este capítulo enseña las dos herramientas que lo hacen posible: la reunión (JOIN), que pega filas de tablas distintas, y la agrupación (GROUP BY), que las colapsa en totales. También muestra las subconsultas y, sobre todo, los errores que hacen que una consulta corra sin quejarse y responda otra pregunta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html.

El material de Computación está en proceso de curado: puede tener errores.

## Reunir dos tablas: `INNER JOIN` y la condición de reunión

En la base de Café Ejemplo, un pedido no guarda el nombre de su sucursal: guarda solo `sucursal_id`, un número. Los nombres viven una sola vez, en la tabla `sucursales`. Es a propósito (el [capítulo 8](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html) explica por qué): si el nombre de «Café Ejemplo Centro» estuviera copiado en 494 pedidos, cambiarlo exigiría tocar 494 filas. Pero ese orden tiene un costo: para ver el nombre al lado del pedido hay que **volver a pegar** las dos tablas.

> **Imagínalo así.** Es la función `BUSCARV` (*VLOOKUP*) de una hoja de cálculo, pero para todas las filas a la vez y sin arrastrar fórmulas. Tienes una lista de pedidos con un número de sucursal y otra lista con la ficha de cada sucursal: para cada pedido, buscas la ficha cuyo número coincide y pegas los datos al lado. Cada línea del resultado es un pedido con su ficha. Si un pedido apuntara a una sucursal que no existe, no habría ficha que pegar.

Eso es una **reunión** (*join*) y se escribe con `JOIN` más una **condición de reunión** (*join condition*) en `ON`:

```
SELECT p.id, p.fecha, s.nombre
FROM pedidos p
JOIN sucursales s ON s.id = p.sucursal_id;
```

`JOIN` solo, sin adjetivo, es la reunión **interna** (`INNER JOIN`): para cada fila de `pedidos` busca las filas de `sucursales` que cumplen la condición, y produce una fila de resultado por cada pareja. Dos detalles de la consulta: `p` y `s` son **alias de tabla** (*table aliases*), apodos cortos que hacen falta para decir de cuál tabla es cada columna (las dos tienen una columna `id`), y la condición compara la **clave foránea** `p.sucursal_id` con la **clave primaria** `s.id`, las dos piezas del [modelo relacional](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html).

*Diagrama: **`INNER JOIN` con cuatro pedidos.** A la izquierda, cuatro filas de `pedidos` con su `sucursal_id`; a la derecha, las seis sucursales. Cada línea une un pedido con la sucursal cuyo `id` coincide. Abajo, el resultado: cuatro filas, cada una con el pedido y el nombre de su sucursal. Las sucursales sin ningún pedido de la muestra no aparecen.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html#04-diagrama-1))

En el álgebra relacional del capítulo 2 la reunión es el operador ⋈ (el **producto cartesiano**, *Cartesian product*, de las dos tablas seguido de una selección: *«todas las parejas posibles, y de ellas me quedo con las que cumplen la condición»*). Ese es el modelo mental correcto, aunque el motor no la ejecuta así: no construye el producto entero, sino que busca parejas con algoritmos más baratos (los ciclos anidados o *nested loop*, las tablas hash o *hash join* y el ordenamiento por mezcla o *merge join*), que veremos en el [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html). Y para el que quiera la versión matemática, una reunión es una **relación n-aria** sobre varios conjuntos: [Matemáticas discretas, relaciones](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html).

Se pueden encadenar tantas reuniones como haga falta, una tras otra. Para saber qué productos y de qué categoría tiene el pedido 1001:

```
SELECT d.pedido_id, pr.nombre AS producto, c.nombre AS categoria, d.cantidad, d.precio_unitario
FROM detalle_pedido d
JOIN productos pr  ON pr.id = d.producto_id
JOIN categorias c  ON c.id  = pr.categoria_id
WHERE d.pedido_id = 1001;
```

Devuelve dos filas: Café frío (Bebidas frías, 1 × 3,25) y Galleta de avena (Pastelería, 1 × 1,25). Cada `JOIN` agrega una tabla a la derecha de lo que ya hay. Se lee de arriba abajo: «las líneas del pedido 1001, con su producto, y con la categoría de ese producto».

Tres reglas de buena conducta. **Primera**: pon la condición en `ON` y los filtros en `WHERE`. En una reunión interna dan el mismo resultado, pero `ON` dice «cómo se relacionan» y `WHERE` dice «cuáles me interesan», y en las reuniones externas (sección siguiente) la diferencia importa. **Segunda**: escribe siempre la condición de la reunión, siempre con la clave que relaciona las tablas. **Tercera**: evita `NATURAL JOIN`, que reúne por todas las columnas que se llamen igual, sin que lo veas, y se rompe el día que alguien agregue una columna. Existe también `JOIN … USING (columna)`, útil cuando las dos tablas llaman igual a la columna de unión, y la sintaxis antigua con coma (`FROM pedidos p, sucursales s WHERE …`), que funciona pero invita al error de la sección 7.

## Reuniones externas: `LEFT`, `RIGHT` y `FULL`, y las filas que no tienen pareja

La reunión interna tiene una consecuencia que pasa inadvertida: **las filas sin pareja desaparecen.** Si preguntas «¿cuántos pedidos tiene cada sucursal?» con un `INNER JOIN` de `sucursales` y `pedidos`, Los Cedros no aparece: abrió en abril de 2026 y no tiene pedidos, así que ninguna fila de `pedidos` la apunta. Pero la gerencia quiere ver las seis sucursales, con un cero en la que no ha vendido. Para eso están las **reuniones externas** (*outer joins*).

`LEFT JOIN` conserva **todas** las filas de la tabla de la izquierda (la que se nombra primero), tengan pareja o no. Cuando no hay pareja, las columnas de la tabla derecha se rellenan con **NULL**:

```
SELECT s.nombre, COUNT(p.id) AS pedidos
FROM sucursales s
LEFT JOIN pedidos p ON p.sucursal_id = s.id
GROUP BY s.id, s.nombre;
```

Contando todos los pedidos, pagados y anulados, la sucursal de Centro muestra 494, Puerto 392, Mirador 354, San Rafael 257, Bellavista 303 y Los Cedros 0 (el reporte de ventas de la sección 5 cuenta solo los pagados, por eso allí salen 486, 387, 346, 253 y 293). Observa que se cuenta `COUNT(p.id)` y no `COUNT(*)`: la fila de Los Cedros existe (con NULL en todo `p`), así que `COUNT(*)` la contaría como 1; `COUNT(p.id)` ignora los NULL y cuenta 0. Esa es la forma correcta de contar «cuántas parejas».

Las variantes son simétricas. `RIGHT JOIN` conserva todas las filas de la derecha y `FULL JOIN`, las de los dos lados. `RIGHT` es un `LEFT` con las tablas intercambiadas, y casi nadie lo usa: se reescribe cambiando el orden. `FULL JOIN` existe en PostgreSQL, SQL Server y, desde 2022 (versión 3.39), en SQLite; **MySQL no lo tiene**, y se imita con un `UNION` de un `LEFT` y un `RIGHT` (el `UNION` está en el [capítulo 5](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html)).

La base de Café Ejemplo tiene el caso perfecto para las tres, porque hay filas sin pareja **en los dos lados** entre `clientes` y `pedidos`:

- Hay **2 clientes que nunca compraron** (el 51, Benjamín Montes, y el 60, Arturo Cárdenas): están en `clientes` y ningún pedido los apunta.
- Hay **982 pedidos sin cliente** (venta de mostrador, `cliente_id` NULL): están en `pedidos` y no apuntan a ningún cliente.
- Hay **818 parejas** cliente-pedido.

*Diagrama: **Los tres bloques y lo que conserva cada reunión.** Entre `clientes` y `pedidos` hay tres tipos de filas: 2 clientes sin pedidos, 818 parejas y 982 pedidos sin cliente. `INNER JOIN` conserva solo las parejas (818); `LEFT JOIN` agrega los clientes sin pedidos (820); `RIGHT JOIN`, los pedidos sin cliente (1.800); `FULL JOIN`, todo (1.802).* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html#04-diagrama-2))

Una técnica que verás en todas partes aprovecha los NULL: para encontrar las filas **sin pareja** se hace un `LEFT JOIN` y se queda con las que tienen NULL del otro lado. Se llama **anti-reunión** (*anti-join*):

```
SELECT c.id, c.nombre
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id
WHERE p.id IS NULL;      -- los clientes 51 y 60
```

Se pregunta por `p.id IS NULL` (la clave primaria, que en una fila real nunca es NULL), no por otra columna que pudiera ser NULL de verdad. Y hay una trampa clásica con los filtros. Si quieres contar solo los pedidos **pagados** por sucursal y pones `WHERE p.estado = 'pagado'`, el `WHERE` se aplica **después** de la reunión: la fila de Los Cedros tiene `p.estado` NULL, la comparación da desconocido (la lógica de tres valores del [capítulo 2](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html)) y la fila se descarta; Los Cedros desaparece otra vez, y la reunión externa se volvió interna sin avisar. La solución es mover el filtro a la condición de la reunión:

```
FROM sucursales s
LEFT JOIN pedidos p ON p.sucursal_id = s.id AND p.estado = 'pagado'
```

Con el filtro en `ON`, el motor busca solo pedidos pagados al formar las parejas y, si no encuentra ninguno, conserva igual la sucursal con NULL. Con el filtro en `WHERE`, devuelve 5 sucursales; con el filtro en `ON`, las 6. **Regla:** en un `LEFT JOIN`, los filtros sobre la tabla de la derecha van en el `ON`.

> **Laboratorio interactivo: Diagrama de reunión: elige el tipo de `JOIN` y mira qué filas de cada tabla sobreviven y cuáles quedan con NULL**
>
> Cambia el tipo de reunión y mira qué filas de clientes y de pedidos se conservan (azul), cuáles se rellenan con NULL (rosa) y cuáles se pierden (apagadas), con la tabla resultado debajo. Después cambia la condición por una equivocada, como `p.id = c.id`, y comprueba que la consulta corre igual pero las parejas no significan nada. El botón de abajo repite las cuatro reuniones con la base completa: 818, 820, 1.800 y 1.802 filas.
>
> Cinco clientes y seis pedidos reales de Café Ejemplo: los clientes 51 y 60 nunca compraron, y los pedidos 1004 y 1008 son de mostrador (sin cliente). Azul: la fila sobrevive en el resultado. Rosa: completa con NULL. Apagada: se pierde. El botón ejecuta las mismas reuniones sobre las tablas completas, con la condición correcta.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html#04-lab-1

### Práctica (en la terminal): Encuentra a los clientes sin pedidos y cuenta los pedidos de mostrador

Vas a ejecutar tres reuniones sobre la base de Café Ejemplo y comprobar las cifras de esta sección. Necesitas la base `cafeteria.db` de la práctica del capítulo 1 (carpeta `bd`). Solo lee datos: no modifica nada. Ejecútalos desde la carpeta `bd`.

```
sqlite3 cafeteria.db "SELECT c.id, c.nombre FROM clientes c LEFT JOIN pedidos p ON p.cliente_id = c.id WHERE p.id IS NULL;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes c JOIN pedidos p ON p.cliente_id = c.id;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes c RIGHT JOIN pedidos p ON p.cliente_id = c.id;"
sqlite3 cafeteria.db "SELECT COUNT(*) FROM clientes c FULL JOIN pedidos p ON p.cliente_id = c.id;"
```

Si no tienes la línea de órdenes `sqlite3`, guarda este programa como `reuniones.py` en la carpeta `bd` y córrelo con `python reuniones.py` (`python3` en macOS y Linux):

```
import sqlite3

db = sqlite3.connect("cafeteria.db")
print("versión de SQLite:", sqlite3.sqlite_version)
print(db.execute("SELECT c.id, c.nombre FROM clientes c LEFT JOIN pedidos p ON p.cliente_id = c.id WHERE p.id IS NULL").fetchall())
for tipo in ("INNER", "LEFT", "RIGHT", "FULL"):
    n = db.execute(f"SELECT COUNT(*) FROM clientes c {tipo} JOIN pedidos p ON p.cliente_id = c.id").fetchone()[0]
    print(tipo, n)
```

**Qué observar:** que la primera consulta devuelve a los clientes 51 y 60, y que las cuentas son 818 (`INNER`), 820 (`LEFT`, que suma los 2 clientes sin pedidos), 1.800 (`RIGHT`, que suma los 982 pedidos de mostrador) y 1.802 (`FULL`). Si tu SQLite es anterior a la versión 3.39 (2022), `RIGHT` y `FULL` darán error de sintaxis: actualiza `sqlite3` o usa los laboratorios del curso, que corren una versión reciente.

## Autorreunión: el empleado y su jefe

A veces las filas que hay que emparejar están en **la misma tabla**. En `empleados`, cada fila tiene un `jefe_id` que apunta al `id` de otro empleado: el organigrama de Café Ejemplo (21 personas en cuatro niveles) está guardado en una sola tabla. Para mostrar cada empleado junto al nombre de su jefe hay que reunir `empleados` consigo misma: una **autorreunión** (*self join*).

> **Imagínalo así.** Es como una libreta de direcciones donde cada contacto anota «mi jefe es el contacto número 4». Para escribir «Daniel Soto, jefe: Manuel Ochoa» necesitas dos copias de la libreta abiertas a la vez: una para leer al empleado y otra para buscar a su jefe por número. La autorreunión es eso: la misma tabla, leída dos veces con dos apodos.

Los **alias** pasan de cómodos a obligatorios, porque el motor necesita distinguir las dos copias: `e` para el empleado y `j` para el jefe.

```
SELECT e.nombre AS empleado, j.nombre AS jefe
FROM empleados e
LEFT JOIN empleados j ON j.id = e.jefe_id
ORDER BY e.id;
```

*Diagrama: **La misma tabla, dos veces.** Con cuatro empleados: `e` es el empleado y `j` el jefe. La condición `j.id = e.jefe_id` une a Javier Duarte (jefe_id 1) con Teresa Ibarra (id 1), a Manuel Ochoa (jefe_id 2) con Javier Duarte y a Daniel Soto (jefe_id 4) con Manuel Ochoa. Teresa Ibarra tiene `jefe_id` NULL: no tiene pareja, y por eso hace falta `LEFT JOIN` para conservarla.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html#04-diagrama-3))

Aquí la reunión externa es indispensable. La directora general no tiene jefe (`jefe_id` es NULL), así que con `INNER JOIN` el resultado trae **20** filas y ella falta; con `LEFT JOIN` trae las **21**, y su jefe aparece como NULL. Otras cosas que se responden con la misma idea:

- **Cuántas personas dependen de cada jefe:** `JOIN` interno, `GROUP BY j.id` y `COUNT(*)`. Javier Duarte, el jefe de operaciones, tiene 6 a su cargo (los seis gerentes); Manuel Ochoa, el gerente de Centro, tiene 3.
- **Quién gana más que su jefe:** se añade `WHERE e.salario > j.salario`. En este organigrama no hay nadie: devuelve 0 filas.
- **Parejas de compañeros de la misma sucursal:** `JOIN empleados e2 ON e1.sucursal_id = e2.sucursal_id AND e1.id < e2.id`. La condición `e1.id < e2.id` evita emparejar a alguien consigo mismo y repetir cada pareja al revés. En Mirador salen 3 parejas, de los 3 empleados que tiene.

La autorreunión llega a un solo nivel: «el jefe». ¿Y el jefe del jefe, hasta la directora? Se podrían encadenar más copias (`j2`, `j3`), pero no se sabe cuántos niveles hay. Para recorrer una jerarquía de profundidad arbitraria, SQL ofrece las consultas recursivas, que son el tema del [capítulo 5](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html).

## Agregados: `COUNT`, `SUM`, `AVG`, `MIN` y `MAX`

Hasta ahora cada fila del resultado venía de filas de las tablas. Una **función de agregación** (*aggregate function*) hace otra cosa: toma **muchas filas** y devuelve **un solo valor**. Las cinco básicas:

| Función | Qué devuelve | Ejemplo con Café Ejemplo |
|---|---|---|
| `COUNT(*)` | cuántas filas | 1.800 pedidos |
| `COUNT(x)` | cuántas filas tienen `x` no NULL | 818 pedidos con `cliente_id` |
| `COUNT(DISTINCT x)` | cuántos valores distintos | 58 clientes que compraron |
| `SUM(x)` | la suma | 570 unidades en el inventario: `SUM(existencias)` |
| `AVG(x)` | el promedio | precio promedio de los productos: 2,67 |
| `MIN(x)`, `MAX(x)` | el menor y el mayor | precio mínimo 1,00 (Agua mineral) y máximo 4,50 (Sándwich de pavo) |

Sin `GROUP BY`, un agregado **colapsa toda la tabla en una fila**:

```
SELECT COUNT(*) AS pedidos, MIN(fecha) AS primero, MAX(fecha) AS ultimo
FROM pedidos;
```

Hay cuatro cosas que saber sobre los agregados, y las cuatro rompen reportes.

**Los NULL se ignoran** (ya lo viste con `COUNT(telefono)` en el [capítulo 3](https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html)). `COUNT(cliente_id)` cuenta 818 y `COUNT(*)` cuenta 1.800, porque 982 pedidos no tienen cliente. `AVG(x)` es la suma de los no NULL dividida entre **la cantidad de no NULL**, no entre el total de filas: no es lo mismo que `SUM(x) / COUNT(*)`.

**Un agregado sobre cero filas.** `COUNT` de ningún dato da 0, pero `SUM`, `AVG`, `MIN` y `MAX` dan **NULL**: una suma de nada no es cero, es «no hay nada que sumar». Por eso en el reporte de ventas por sucursal, Los Cedros muestra NULL, no 0. Si quieres un cero, `COALESCE(SUM(...), 0)`.

**La división de enteros.** En SQLite, `SUM(salario) / COUNT(*)` da 1.302 porque los salarios se guardan como enteros y dividir enteros descarta los decimales; `AVG(salario)` da 1.302,38. (PostgreSQL, con una columna `NUMERIC`, daría decimales, pero con columnas enteras tropieza igual.) Cuando necesites un promedio con decimales, usa `AVG`, o multiplica por `1.0` antes de dividir.

**Las ventas se calculan siempre igual.** Una venta es una línea de detalle: `cantidad * precio_unitario`, y solo cuentan los pedidos **pagados**. La fórmula del curso es:

```
SELECT SUM(d.cantidad * d.precio_unitario) AS ventas
FROM detalle_pedido d
JOIN pedidos p ON p.id = d.pedido_id
WHERE p.estado = 'pagado';        -- 9933.00
```

El total del trimestre son **9.933,00 USD**. Si olvidas el filtro y sumas todas las líneas, da 10.120,75: los pedidos anulados se cuelan. Y si divides entre el número de pedidos pagados, 1.765, sale el **ticket promedio** de **5,63 USD** (9.933,00 / 1.765 = 5,6278). Hay que contar pedidos y no líneas: `COUNT(DISTINCT d.pedido_id)`, porque un pedido tiene varias líneas (3.179 líneas pagadas contra 1.765 pedidos). Se usa `precio_unitario`, el precio de la línea, y no `productos.precio`, porque el precio cambia: el Capuchino costaba 2,50 hasta febrero y 2,75 desde marzo, y las ventas históricas deben quedarse con el precio que se cobró.

Dos agregados más, para texto: `GROUP_CONCAT` en SQLite y MySQL (`STRING_AGG` en PostgreSQL y SQL Server) pega los valores en una sola cadena, por ejemplo, los nombres de las personas de una sucursal.

## `GROUP BY` y `HAVING`: ventas por sucursal y por mes

Un agregado sobre toda la tabla da un solo número; lo que casi siempre se quiere es **un número por categoría**: ventas *por sucursal*, pedidos *por mes*, unidades *por producto*. Eso hace `GROUP BY`: reparte las filas en **grupos** (*groups*), uno por cada valor distinto de la clave, y aplica el agregado a cada grupo.

> **Imagínalo así.** Imagina los tickets del día sobre una mesa. Los repartes en montones, uno por sucursal. Cada montón es un grupo. Después, de cada montón no te interesan los tickets sueltos, sino un resumen: el total, la cantidad, el mayor. Cada montón se convierte en una sola fila de resumen. Si además dices «solo quiero los montones que sumen más de 2.000», esa condición se aplica **después** de haber hecho los resúmenes: eso es `HAVING`.

El reporte «ventas por sucursal» completo, con todas las piezas del capítulo:

```
SELECT s.nombre,
       COUNT(DISTINCT p.id) AS pedidos,
       SUM(d.cantidad * d.precio_unitario) AS ventas
FROM sucursales s
LEFT JOIN pedidos p ON p.sucursal_id = s.id AND p.estado = 'pagado'
LEFT JOIN detalle_pedido d ON d.pedido_id = p.id
GROUP BY s.id, s.nombre
ORDER BY ventas DESC NULLS LAST;
```

El resultado, que suma 9.933,00:

| sucursal | pedidos | ventas (USD) |
|---|---|---|
| Café Ejemplo Centro | 486 | 2.685,50 |
| Café Ejemplo Puerto | 387 | 2.198,50 |
| Café Ejemplo Mirador | 346 | 1.930,50 |
| Café Ejemplo Bellavista | 293 | 1.577,50 |
| Café Ejemplo San Rafael | 253 | 1.541,00 |
| Café Ejemplo Los Cedros | 0 | NULL |

Hay un `LEFT JOIN` para no perder Los Cedros, la condición del estado dentro del `ON`, un `COUNT(DISTINCT p.id)` porque tras reunir con el detalle cada pedido aparece una vez por línea, y `NULLS LAST` para que la sucursal sin ventas quede al final también en PostgreSQL (que, a diferencia de SQLite, pone los NULL **primero** en un orden descendente; MySQL y SQL Server no tienen esa cláusula y lo resuelven con otra expresión en el `ORDER BY`). Fíjate además en el orden de evaluación del capítulo 3: `FROM` y las reuniones, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`.

*Diagrama: **Repartir, colapsar y filtrar.** Siete pedidos pagados de ejemplo, con su sucursal y su importe. `GROUP BY sucursal` los reparte en tres cajas (Centro, Puerto, Mirador). `SUM(importe)` colapsa cada caja en una sola fila: 25,00, 6,75 y 17,50. `HAVING SUM(importe) > 10` descarta el grupo de Puerto, porque 6,75 no supera 10. Tras el `GROUP BY`, los pedidos sueltos ya no existen.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html#04-diagrama-4))

Para agrupar por **mes** hay que sacarlo de la fecha. En SQLite se hace con `strftime('%Y-%m', p.fecha)`; en PostgreSQL, con `to_char(p.fecha, 'YYYY-MM')` o `date_trunc('month', p.fecha)`:

```
SELECT strftime('%Y-%m', p.fecha) AS mes,
       COUNT(DISTINCT p.id) AS pedidos,
       SUM(d.cantidad * d.precio_unitario) AS ventas
FROM pedidos p
JOIN detalle_pedido d ON d.pedido_id = p.id
WHERE p.estado = 'pagado'
GROUP BY mes
ORDER BY mes;
```

Da enero con 601 pedidos y 3.477,50 USD; febrero con 513 pedidos y 2.739,75; y marzo con 651 pedidos y 3.715,75 (febrero es el mes corto, y baja). Se pueden agrupar por **dos claves** a la vez (`GROUP BY s.id, mes` da una fila por sucursal y mes: 15 filas, ya que Los Cedros no vendió). Y con `GROUP BY` el cinco más vendido sale con `ORDER BY unidades DESC LIMIT 5` sobre `SUM(d.cantidad)` agrupado por producto: Capuchino con 424, Americano con 351, Latte con 321, Croissant con 296 y Espresso con 268.

La regla del `SELECT` con `GROUP BY`: **cada columna que aparece sin agregado debe estar en el `GROUP BY`**, porque después de agrupar hay una fila por grupo y una columna que no es ni clave ni agregado no tiene un valor único. PostgreSQL, SQL Server y MySQL moderno rechazan la consulta que la rompe. SQLite, más permisivo, la acepta y devuelve el valor de *alguna* fila del grupo, sin avisar: es un error que no se ve.

`WHERE` y `HAVING` filtran, pero en momentos distintos: `WHERE` descarta **filas** antes de agrupar y no puede usar agregados; `HAVING` descarta **grupos** después de agregar y sí puede. «Las sucursales con ventas superiores a 2.000» es `HAVING SUM(d.cantidad * d.precio_unitario) > 2000` y deja Centro y Puerto. «Las ventas de los pedidos de más de 5 USD» es un `WHERE`. Si una condición se puede escribir antes de agrupar, escríbela en `WHERE`: descarta antes, y el motor trabaja menos. Y en `HAVING` repite el agregado completo, porque PostgreSQL no admite ahí el alias del `SELECT`.

> **Laboratorio interactivo: Agrupar en cámara lenta: mira las filas repartirse en grupos, colapsar en una fila y pasar o no el `HAVING`**
>
> Avanza paso a paso con «Siguiente paso»: las 18 filas, el `WHERE`, el reparto en cajas, el colapso en una fila por grupo y el `HAVING`. Cambia la clave de agrupación (sucursal, mes o ambas) y el agregado (suma, cuenta, promedio o máximo), y mueve los controles de `WHERE` y de `HAVING` para ver la diferencia: el primero tacha filas, el segundo tacha grupos enteros.
>
> Son 18 pedidos pagados reales de Café Ejemplo (dos por sucursal y mes, de las sucursales Centro, Puerto y Mirador). «importe» es la suma de `cantidad * precio_unitario` de cada pedido. El filtro de WHERE actúa sobre filas antes de agrupar; el de HAVING, sobre grupos ya calculados. Con los filtros en 0 no se descarta nada.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html#04-lab-2

### Práctica (en la terminal): Reproduce el reporte de ventas y compara con 9.933,00

Vas a calcular las ventas del trimestre y por sucursal con la fórmula del curso y a comprobar que cuadran. Necesitas la base `cafeteria.db` de la práctica del capítulo 1, en la carpeta `bd`. Solo lee datos.

```
sqlite3 -header -column cafeteria.db "SELECT SUM(d.cantidad * d.precio_unitario) AS ventas FROM detalle_pedido d JOIN pedidos p ON p.id = d.pedido_id WHERE p.estado = 'pagado';"
sqlite3 -header -column cafeteria.db "SELECT s.nombre, COUNT(DISTINCT p.id) AS pedidos, SUM(d.cantidad * d.precio_unitario) AS ventas FROM sucursales s LEFT JOIN pedidos p ON p.sucursal_id = s.id AND p.estado = 'pagado' LEFT JOIN detalle_pedido d ON d.pedido_id = p.id GROUP BY s.id, s.nombre ORDER BY ventas DESC;"
sqlite3 -header -column cafeteria.db "SELECT strftime('%Y-%m', p.fecha) AS mes, COUNT(DISTINCT p.id) AS pedidos, SUM(d.cantidad * d.precio_unitario) AS ventas FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id WHERE p.estado = 'pagado' GROUP BY mes ORDER BY mes;"
```

Con solo Python, guarda esto como `ventas.py` en la carpeta `bd` y córrelo (`python ventas.py`, o `python3 ventas.py` en macOS y Linux):

```
import sqlite3

db = sqlite3.connect("cafeteria.db")
total = db.execute("""SELECT SUM(d.cantidad * d.precio_unitario)
                      FROM detalle_pedido d JOIN pedidos p ON p.id = d.pedido_id
                      WHERE p.estado = 'pagado'""").fetchone()[0]
print("ventas del trimestre:", total)
por_sucursal = db.execute("""SELECT s.nombre, COUNT(DISTINCT p.id), SUM(d.cantidad * d.precio_unitario)
                             FROM sucursales s
                             LEFT JOIN pedidos p ON p.sucursal_id = s.id AND p.estado = 'pagado'
                             LEFT JOIN detalle_pedido d ON d.pedido_id = p.id
                             GROUP BY s.id, s.nombre ORDER BY 3 DESC""").fetchall()
for fila in por_sucursal:
    print(fila)
print("suma por sucursal:", sum(f[2] or 0 for f in por_sucursal))
```

**Qué observar:** que el total es 9.933,00 y que la suma de las seis sucursales da lo mismo (Los Cedros aparece con NULL, que el programa trata como cero); que el reporte por mes da 601, 513 y 651 pedidos; y, si quitas `AND p.estado = 'pagado'` de la primera consulta, que el total sube a 10.120,75. Después prueba mover `AND p.estado = 'pagado'` de la reunión a un `WHERE` y mira cuántas sucursales quedan.

## Subconsultas escalares, con `IN`, con `EXISTS` y correlacionadas

Una **subconsulta** (*subquery*) es un `SELECT` escrito dentro de otro, entre paréntesis. Sirve cuando una pregunta depende de la respuesta a otra: «¿qué productos cuestan más que el promedio?». Primero hay que saber el promedio, y después comparar. Hay cuatro formas, que se distinguen por **qué devuelve** la consulta de adentro.

*Diagrama: **Cuatro formas de subconsulta.** Escalar: la de adentro devuelve un valor. Con `IN`: devuelve una lista. Con `EXISTS`: se pregunta si devuelve al menos una fila. Correlacionada: usa una columna de la consulta de afuera, así que se evalúa una vez por cada fila de afuera.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html#04-diagrama-5))

**Escalar** (*scalar subquery*): devuelve **una fila con una columna**, un solo valor, y se puede usar donde iría un número.

```
SELECT nombre, precio
FROM productos
WHERE precio > (SELECT AVG(precio) FROM productos);   -- 10 productos
```

El promedio de los precios es 2,67, y 10 de los 21 productos superan ese valor. Si la subconsulta devolviera más de una fila, PostgreSQL daría un error («más de una fila devuelta por una subconsulta usada como expresión»); SQLite, más tolerante, toma la primera sin avisar.

**Con `IN`**: devuelve una **lista** de valores, y se pregunta si el valor de afuera está en ella.

```
SELECT id, nombre
FROM clientes
WHERE id IN (SELECT cliente_id FROM pedidos WHERE sucursal_id = 3);   -- 46 clientes
```

Son los 46 clientes que alguna vez compraron en Mirador. (Un `JOIN` daría lo mismo, pero repetiría al cliente por cada pedido; `IN` lo devuelve una sola vez.) Su versión negativa, `NOT IN`, tiene una trampa que es pura lógica de NULL, explicada en el [capítulo 2](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html): si la lista de adentro contiene un NULL, no devuelve **ninguna fila**. Como `pedidos.cliente_id` tiene 982 NULL (los pedidos de mostrador), buscar con `NOT IN` a los clientes que nunca compraron da 0 filas en vez de 2. Se arregla excluyendo los NULL de la lista (`WHERE cliente_id IS NOT NULL`) o, mejor, con `NOT EXISTS`, que sigue.

**Con `EXISTS`**: ya no importa qué devuelve la de adentro, sino **si devuelve algo**. La subconsulta se evalúa para cada fila de afuera y la fila pasa si encuentra al menos una.

```
SELECT c.id, c.nombre
FROM clientes c
WHERE NOT EXISTS (SELECT 1 FROM pedidos p WHERE p.cliente_id = c.id);   -- los clientes 51 y 60
```

El `SELECT 1` es costumbre: lo que se selecciona no importa. `EXISTS` es el cuantificador existencial de la lógica de predicados («existe un pedido tal que…»; ver [Lógica simbólica, predicados y cuantificadores](https://aaramirez.github.io/logica-simbolica/04-predicados-y-cuantificadores.html)) y `NOT EXISTS` es su negación, que no tiene el problema de los NULL: es la forma segura de decir «los que no tienen ninguno».

**Correlacionada** (*correlated subquery*): la de adentro **usa una columna de la de afuera**, así que no se puede evaluar sola. Es una pregunta con «de su propio grupo»:

```
SELECT p.nombre, p.precio
FROM productos p
WHERE p.precio > (SELECT AVG(p2.precio)
                  FROM productos p2
                  WHERE p2.categoria_id = p.categoria_id);
```

«Los productos que cuestan más que el promedio de **su** categoría» devuelve 10 productos, entre ellos el Capuchino (2,75, contra un promedio de 2,55 en la categoría Café). Conceptualmente la subconsulta se ejecuta **una vez por cada fila de afuera**, como un ciclo dentro de otro; los motores modernos suelen reescribirla como una reunión con una agrupación, de modo que no siempre es lenta (el [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html) lo muestra con el plan). Esa forma de «una consulta por fila» es la misma que, a nivel de aplicación, produce el problema N+1 de los ORM (*Object-Relational Mapping*, herramientas que traducen objetos del programa a filas de la base): [Backend, persistencia](https://aaramirez.github.io/backend/09-persistencia.html).

Una subconsulta también puede ir en el `FROM`, como una **tabla derivada** (*derived table*), que se trata como si fuera una tabla con nombre. Así se saca, por ejemplo, el promedio **de los totales por pedido**, que es otra vez el ticket promedio de 5,63:

```
SELECT AVG(total) AS ticket_promedio
FROM (SELECT SUM(d.cantidad * d.precio_unitario) AS total
      FROM detalle_pedido d
      JOIN pedidos p ON p.id = d.pedido_id
      WHERE p.estado = 'pagado'
      GROUP BY d.pedido_id) AS por_pedido;
```

Primero se calcula la suma de cada pedido (una agrupación), y encima se promedia (otra). Cuando las subconsultas se anidan tanto que cuesta leerlas, se reescriben con `WITH`, las **expresiones de tabla comunes** (*common table expressions*, CTE) del [capítulo 5](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html), que dan nombre a cada paso y se leen de arriba abajo.

## Errores típicos: el producto cartesiano accidental y el agregado que se multiplica

Los errores más serios de SQL no producen un mensaje: producen un número equivocado, de aspecto razonable. Son tres, todos relacionados con reuniones, y conviene reconocerlos.

*Diagrama: **Tres errores con cifras reales.** Sin condición de reunión: 1.800 pedidos por 6 sucursales dan 10.800 filas. Reunir tablas de «uno a muchos» (*one-to-many*: una fila de una tabla tiene muchas en la otra) dos veces y contar: 4 empleados por 494 pedidos dan 1.976 filas en vez de 494. `INNER JOIN` con `clientes`: los 982 pedidos de mostrador se pierden y las ventas bajan de 9.933,00 a 4.504,00 USD.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html#04-diagrama-6))

**Primero, el producto cartesiano accidental.** Si en una reunión olvidas la condición, el motor no se queja: devuelve **todas las parejas posibles**, el producto cartesiano. `SELECT COUNT(*) FROM pedidos, sucursales` (la sintaxis con coma, sin `WHERE`) o `FROM pedidos CROSS JOIN sucursales` devuelve 1.800 × 6 = **10.800** filas. Con dos tablas pequeñas es una molestia; con dos tablas de millones, una consulta que no termina y que se come la memoria del servidor. La señal de alarma es un resultado con muchísimas más filas que cualquiera de las tablas. Con `JOIN … ON` el error es más difícil de cometer, porque la sintaxis te obliga a escribir la condición (aunque se pueda escribir una condición equivocada, como en el laboratorio de la sección 2).

**Segundo, el agregado que se multiplica.** Quieres, por sucursal, cuántos empleados y cuántos pedidos tiene. La reunión parece obvia: sucursales, con empleados, con pedidos.

```
SELECT s.nombre, COUNT(*) AS filas
FROM sucursales s
JOIN empleados e ON e.sucursal_id = s.id
JOIN pedidos p   ON p.sucursal_id = s.id
GROUP BY s.id, s.nombre;
```

Para Centro devuelve **1.976**, y no 494 ni 4. Cada uno de los 4 empleados de Centro se empareja con cada uno de sus 494 pedidos: 4 × 494 = 1.976 filas, y `COUNT(*)` cuenta esas filas. La reunión de dos relaciones «uno a muchos» desde la misma sucursal produce un producto, no una suma. Si en vez de contar se sumara una columna, el número saldría multiplicado: un salario sumado 494 veces. La detección es sencilla: **antes de agregar, cuenta las filas** que da la reunión y compáralas con lo que esperabas. Y el arreglo, o bien contar valores distintos (`COUNT(DISTINCT e.id)` y `COUNT(DISTINCT p.id)`, que dan 4 y 494), o bien, mejor, **agregar cada tabla por separado** y unir los resultados, por ejemplo con dos subconsultas escalares en el `SELECT` (una para cada conteo). `COUNT(DISTINCT)` arregla los conteos pero no una suma, porque `SUM(DISTINCT x)` también descartaría valores repetidos legítimos.

**Tercero, el `INNER JOIN` que pierde filas.** Para mostrar las ventas junto al nombre del cliente, se reúne `pedidos` con `clientes` en una reunión interna. El resultado parece bien, pero se perdieron los pedidos sin cliente, 982 de 1.800, porque no tienen pareja: las ventas pagadas pasan de 9.933,00 a **4.504,00** USD, menos de la mitad. Si necesitas el nombre cuando exista y conservar el resto, es un `LEFT JOIN` desde `pedidos` hacia `clientes`.

Y un cuarto, que combina los anteriores: **`DISTINCT` como curita**. Cuando una reunión devuelve filas repetidas, escribir `DISTINCT` las esconde sin arreglar la causa. La reunión está mal escrita o multiplica filas, y quitar los duplicados puede además quitar filas que son legítimas y producir otro número equivocado. **El hábito que protege de todos:** reconciliar cada cifra con un total que conozcas. Si el trimestre vendió 9.933,00 y tu reporte suma otra cosa, hay un error, aunque el reporte «se vea bien». Así se encuentran, antes de enviarlos, los errores que ninguna herramienta señala.

> **Un caso real.** Es un tropiezo muy común en equipos de finanzas y de ventas: un reporte reúne ventas, vendedores y metas mensuales en una sola consulta, y el total sale varias veces mayor que el del sistema contable. Nadie lo nota al principio, porque cada sucursal «tiene cifras razonables». La causa es la reunión con la tabla de metas: cada venta se repite una vez por cada meta del vendedor. La corrección es agregar las ventas por su lado y las metas por el suyo, y recién entonces unirlas. El control que previene el error es una línea de cuadre: la suma del reporte debe coincidir con el total del sistema contable antes de enviarse.

### Práctica (en la terminal): Provoca los tres errores y mide cuánto se equivocan

Vas a ejecutar las tres consultas erróneas de esta sección, a ver sus cifras y a compararlas con las correctas. Necesitas la base `cafeteria.db` de la práctica del capítulo 1, en la carpeta `bd`. No modifica nada. Guarda esto como `errores.py` en la carpeta `bd` y córrelo (`python errores.py`, o `python3 errores.py` en macOS y Linux):

```
import sqlite3

db = sqlite3.connect("cafeteria.db")

def uno(sql):
    return db.execute(sql).fetchone()[0]

print("1. cartesiano:", uno("SELECT COUNT(*) FROM pedidos, sucursales"), "(esperado: 1800 pedidos)")

malo = db.execute("""SELECT s.nombre, COUNT(*) FROM sucursales s
                     JOIN empleados e ON e.sucursal_id = s.id
                     JOIN pedidos p ON p.sucursal_id = s.id
                     WHERE s.id = 1 GROUP BY s.id""").fetchone()
print("2. agregado multiplicado:", malo, "(esperado: 494 pedidos y 4 empleados)")
bien = db.execute("""SELECT COUNT(DISTINCT e.id), COUNT(DISTINCT p.id) FROM sucursales s
                     JOIN empleados e ON e.sucursal_id = s.id
                     JOIN pedidos p ON p.sucursal_id = s.id WHERE s.id = 1""").fetchone()
print("   con COUNT(DISTINCT):", bien)

ventas = "SUM(d.cantidad * d.precio_unitario)"
total = uno(f"SELECT {ventas} FROM detalle_pedido d JOIN pedidos p ON p.id = d.pedido_id WHERE p.estado = 'pagado'")
con_cliente = uno(f"SELECT {ventas} FROM detalle_pedido d JOIN pedidos p ON p.id = d.pedido_id JOIN clientes c ON c.id = p.cliente_id WHERE p.estado = 'pagado'")
print("3. ventas pagadas:", total, "contra", con_cliente, "con INNER JOIN a clientes")
```

**Qué observar:** que el primer error da 10.800 filas, el segundo da 1.976 en vez de 494 y el tercero 4.504,00 en vez de 9.933,00; que ninguna de las tres consultas lanza un error; y que `COUNT(DISTINCT)` devuelve 4 y 494, las cifras verdaderas. Después cambia el `JOIN clientes` del tercer error por un `LEFT JOIN` y comprueba que la suma vuelve a 9.933,00.

## La idea clave

Una **reunión** pega filas de tablas distintas con una condición, normalmente clave foránea contra clave primaria. `INNER JOIN` conserva solo las parejas; `LEFT`, `RIGHT` y `FULL` conservan además las filas sin pareja, rellenadas con **NULL**, y los filtros de la tabla derecha de un `LEFT JOIN` van en el `ON`. Una autorreunión pega una tabla consigo misma con dos alias. Los **agregados** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) colapsan muchas filas en un valor e ignoran los NULL; `GROUP BY` reparte las filas en grupos y los colapsa a una fila por grupo, `WHERE` filtra filas antes de agrupar y `HAVING` filtra grupos después. Las subconsultas (escalares, con `IN`, con `EXISTS` y correlacionadas) responden preguntas que dependen de otra respuesta, y `NOT EXISTS` es la manera segura de pedir «los que no tienen ninguno». Los peores errores no fallan: el producto cartesiano, el agregado que se multiplica y el `INNER JOIN` que pierde filas dan números plausibles y equivocados, y se detectan cuadrando cada cifra con un total conocido. Reunir multiplica filas y agrupar las colapsa: casi todo reporte es una reunión seguida de una agrupación.

## Pruébate

### Pruébate

- **¿Por qué un `INNER JOIN` entre `sucursales` y `pedidos` no muestra a Los Cedros, y cómo se logra que aparezca con 0?**
  Respuesta: Porque Los Cedros no tiene ningún pedido y, sin pareja, la fila desaparece. Con un `LEFT JOIN` desde `sucursales` se conserva con NULL en las columnas de `pedidos`, y `COUNT(p.id)` (no `COUNT(*)`) cuenta 0.
- **¿Qué diferencia hay entre poner `p.estado = 'pagado'` en el `ON` y en el `WHERE` de un `LEFT JOIN`?**
  Respuesta: En el `ON` se filtran los pedidos al formar las parejas y las sucursales sin pedidos pagados se conservan (6 filas); en el `WHERE` se filtra después de la reunión, y las filas con NULL se descartan: Los Cedros desaparece (5 filas) y el `LEFT JOIN` actúa como interno.
- **¿Para qué se necesita un alias distinto en una autorreunión y por qué el empleado sin jefe exige `LEFT JOIN`?**
  Respuesta: Para distinguir las dos copias de la misma tabla (`e` y `j`). La directora general tiene `jefe_id` NULL, sin pareja; con `INNER JOIN` salen 20 filas y ella falta, con `LEFT JOIN` salen las 21.
- **¿Qué diferencia hay entre `WHERE` y `HAVING`?**
  Respuesta: `WHERE` descarta filas antes de agrupar y no puede usar agregados; `HAVING` descarta grupos después de agregar y sí puede. «Sucursales con ventas mayores que 2.000» necesita `HAVING`.
- **¿Por qué `WHERE id NOT IN (SELECT cliente_id FROM pedidos)` devuelve 0 filas en lugar de los 2 clientes que nunca compraron?**
  Respuesta: Porque `pedidos.cliente_id` tiene NULL (982 pedidos de mostrador), `id <> NULL` es desconocido para todas las filas y `NOT IN` no devuelve nada. Se arregla con `NOT EXISTS` o excluyendo los NULL de la lista.
- **Reúnes `sucursales` con `empleados` y con `pedidos` y cuentas con `COUNT(*)`: Centro da 1.976. ¿Qué pasó y cómo se corrige?**
  Respuesta: Los 4 empleados se emparejan con cada uno de los 494 pedidos (4 × 494 = 1.976). Se corrige contando valores distintos (`COUNT(DISTINCT ...)`) o agregando cada tabla por separado antes de unirlas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué algoritmos usa un motor para ejecutar un `JOIN` (ciclos anidados, tabla hash y mezcla), y cómo elige entre ellos?
   Pista: busca «nested loop join hash join merge join PostgreSQL EXPLAIN».
2. ¿Qué es un `LATERAL JOIN` (o `CROSS APPLY` en SQL Server) y qué problema resuelve frente a una subconsulta correlacionada?
   Pista: busca «LATERAL join PostgreSQL top N per group».
3. ¿Cómo ejecuta el optimizador un `SEMI JOIN` (lo que hay detrás de `EXISTS` e `IN`) y por qué, a diferencia de un `JOIN`, no multiplica las filas?
   Pista: busca «semi join anti join EXISTS optimizer».
4. ¿Qué hace `GROUPING SETS`, `ROLLUP` y `CUBE`, y para qué sirven en un reporte con subtotales?
   Pista: busca «GROUP BY ROLLUP CUBE GROUPING SETS PostgreSQL».
5. ¿Por qué PostgreSQL permite seleccionar una columna no agrupada si el `GROUP BY` incluye la clave primaria de su tabla?
   Pista: busca «functional dependency GROUP BY primary key PostgreSQL».
6. ¿Para qué sirve la cláusula `FILTER (WHERE ...)` de un agregado frente a un `CASE` dentro del `SUM`?
   Pista: busca «PostgreSQL aggregate FILTER clause vs CASE».

## Para saber más

### Para saber más

- [PostgreSQL: tutorial de reuniones entre tablas](https://www.postgresql.org/docs/current/tutorial-join.html) · INNER, LEFT, RIGHT y autorreunión con ejemplos, en inglés
- [PostgreSQL: tutorial de funciones de agregación](https://www.postgresql.org/docs/current/tutorial-agg.html) · GROUP BY y HAVING explicados paso a paso, en inglés
- [SQLBolt: consultas con reuniones](https://sqlbolt.com/lesson/select_queries_with_joins) · lección interactiva de INNER JOIN en el navegador, en inglés
- [Mode: tutorial de reuniones en SQL](https://mode.com/sql-tutorial/sql-joins) · los tipos de reunión con diagramas y ejemplos, en inglés
- [PostgreSQL: expresiones de subconsulta](https://www.postgresql.org/docs/current/functions-subquery.html) · EXISTS, IN, ANY y ALL, en inglés
- [SQLite: funciones de agregación](https://www.sqlite.org/lang_aggfunc.html) · COUNT, SUM, AVG, GROUP_CONCAT y sus reglas con NULL, en inglés

---

# SQL avanzado: CTE, ventanas y recursión

*Con SELECT, JOIN y GROUP BY ya se responde casi todo, pero algunas preguntas se vuelven ilegibles: el promedio de los últimos siete días, el organigrama completo, el producto más vendido de cada categoría, las ventas por mes en columnas. Este capítulo trae las herramientas que las vuelven cortas y claras: expresiones de tabla comunes, consultas recursivas, funciones de ventana, CASE, operaciones de conjuntos, vistas y JSON. Todo se ejecuta en tu navegador sobre la base de Café Ejemplo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html.

El material de Computación está en proceso de curado: puede tener errores.

Hasta ahora, cada pregunta cabía en una sola consulta que se leía de una vez. Las preguntas reales del gerente no siempre son así. «¿Cuánto se apartó cada sucursal del promedio?» necesita calcular un promedio de totales, es decir, un cálculo sobre otro cálculo. «¿Quién trabaja bajo el jefe de operaciones, a cualquier nivel?» no se sabe de antemano cuántos niveles tiene. «¿Cómo van las ventas de esta semana frente a las seis anteriores?» pide mirar a las filas vecinas.

Todo eso se puede escribir con lo que ya sabes, pero con subconsultas dentro de subconsultas que nadie quiere leer. SQL tiene herramientas para que la consulta se lea como una receta. Usaremos la base de Café Ejemplo de los capítulos anteriores; los ejemplos corren igual en SQLite y en PostgreSQL, salvo donde se diga.

## Expresiones de tabla comunes (`WITH`) para leer una consulta larga de arriba abajo

> **Imagínalo así.** Una receta larga se puede escribir como una sola frase interminable («bate los huevos que mezclaste con el azúcar que pesaste antes de…») o como una lista de pasos con nombre: «1. Mezcla seca. 2. Mezcla húmeda. 3. Une las dos». El resultado es el mismo, pero solo la segunda se puede leer, revisar y corregir sin perderse. Una **expresión de tabla común** es la lista de pasos.

Una **expresión de tabla común** (*common table expression*, CTE) es una consulta a la que le pones nombre al principio de la sentencia con `WITH`, y que luego usas como si fuera una tabla. Vive solo durante esa sentencia: no se guarda en la base.

Queremos saber cuánto se apartó cada sucursal del promedio de ventas. Hay que calcular los totales por sucursal, luego su promedio, y por último restar. En tres pasos con nombre:

```
WITH ventas AS (
  SELECT p.sucursal_id, SUM(d.cantidad * d.precio_unitario) AS total
  FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
  WHERE p.estado = 'pagado'
  GROUP BY p.sucursal_id),
promedio AS (
  SELECT AVG(total) AS media FROM ventas)
SELECT s.nombre, v.total, ROUND(v.total - pr.media, 2) AS contra_promedio
FROM ventas v
JOIN sucursales s ON s.id = v.sucursal_id
CROSS JOIN promedio pr
ORDER BY v.total DESC;
```

| nombre | total | contra_promedio |
|---|---|---|
| Café Ejemplo Centro | 2685.50 | 698.90 |
| Café Ejemplo Puerto | 2198.50 | 211.90 |
| Café Ejemplo Mirador | 1930.50 | -56.10 |
| Café Ejemplo Bellavista | 1577.50 | -409.10 |
| Café Ejemplo San Rafael | 1541.00 | -445.60 |

La media de las cinco sucursales con ventas es de 1.986,60 USD (Los Cedros no aparece: todavía no tiene pedidos). `ventas` es el paso 1, `promedio` usa a `ventas` en el paso 2, y el `SELECT` final las junta. Las CTE se separan con comas y solo hay un `WITH` al principio.

*Diagrama: **La misma consulta, de adentro hacia afuera o de arriba abajo.** A la izquierda, con subconsultas anidadas: tres capas de `SELECT` una dentro de otra, y la que se ejecuta primero es la del centro. A la derecha, con `WITH`: tres pasos con nombre, de arriba abajo. ① `ventas`, una fila por sucursal con su total. ② `promedio`, una fila con la media, 1.986,60. ③ el `SELECT` final, que une las dos y calcula la diferencia.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html#05-diagrama-1))

Tres razones para preferirlas a las subconsultas anidadas:

- **Se leen en orden.** Cada paso tiene un nombre que dice qué es, y puedes probarlo solo: ejecuta el `SELECT` de `ventas` y mira si los totales cuadran con los 9.933,00 USD del trimestre antes de seguir.
- **Se reutilizan.** Una CTE se puede nombrar varias veces en la misma sentencia (`ventas` la usa `promedio` y también el `SELECT` final), sin copiar el texto.
- **Preparan el terreno** para lo que viene: las consultas recursivas y las funciones de ventana casi siempre se escriben dentro de una CTE.

Un detalle de motor: PostgreSQL, hasta su versión 11, calculaba cada CTE una vez y guardaba el resultado; desde la 12, una CTE que se usa una sola vez se expande dentro de la consulta como si fuera una subconsulta, y se puede pedir lo contrario con `WITH ventas AS MATERIALIZED (...)`. SQLite las trata como subconsultas, o las guarda si le conviene. Para el lector de este curso lo importante es que **una CTE ordena el texto**; el rendimiento lo decide el motor, y de cómo lo decide trata el [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html).

## Consultas recursivas: el organigrama y el menú de categorías

Hay preguntas cuya profundidad no se conoce de antemano. En el organigrama de Café Ejemplo la directora tiene a su cargo al jefe de operaciones y a la contadora, el jefe de operaciones tiene seis gerentes y cada gerente su equipo: cuatro niveles. Pero una empresa más grande podría tener diez, y la consulta debería funcionar igual. Un `JOIN` por cada nivel no sirve: habría que escribir uno nuevo cada vez que la empresa crezca.

> **Imagínalo así.** Imagina que llegas a una oficina y preguntas a la directora: «¿quién te reporta a ti?». Anotas los nombres. Luego vas con cada uno de ellos y les haces la misma pregunta; anotas los nuevos nombres y repites con cada uno de esos. Terminas cuando preguntas y nadie más contesta. No necesitaste saber cuántos pisos tiene la empresa: la misma pregunta, repetida, la recorre sola.

Una **consulta recursiva** (*recursive query*) hace exactamente eso. Se escribe con `WITH RECURSIVE` y tiene dos partes unidas por `UNION ALL`: el **ancla** (*anchor member*), que produce las filas de partida, y el **paso recursivo** (*recursive member*), que se refiere a la propia CTE y produce filas nuevas a partir de las que acaban de aparecer.

```
WITH RECURSIVE org(id, nombre, cargo, nivel, camino) AS (
  SELECT id, nombre, cargo, 1, nombre
  FROM empleados
  WHERE jefe_id IS NULL
  UNION ALL
  SELECT e.id, e.nombre, e.cargo, o.nivel + 1, o.camino || ' > ' || e.nombre
  FROM empleados e
  JOIN org o ON e.jefe_id = o.id)
SELECT nivel, nombre, cargo FROM org ORDER BY camino;
```

El ancla trae a quien no tiene jefe: Teresa Ibarra, nivel 1. El paso recursivo busca a los empleados cuyo `jefe_id` es el `id` de alguien que ya está en `org`, y les pone nivel + 1. El motor lo repite con las filas nuevas de cada vuelta hasta que una vuelta no produce nada. Devuelve 21 filas, una por persona; ordenadas por `camino`, cada jefe queda justo encima de su equipo:

| nivel | nombre | cargo |
|---|---|---|
| 1 | Teresa Ibarra | Directora general |
| 2 | Javier Duarte | Jefe de operaciones |
| 3 | Adriana Lozano | Gerente |
| 4 | Nadia Zamora | Barista |
| 3 | Clara Mejía | Gerente |
| 4 | Elisa Vargas | Barista |
| … | … | … |

Contando por nivel salen 1, 2, 6 y 12 personas: el ancla y las tres vueltas que producen filas en la figura (una cuarta vuelta no encuentra a nadie y detiene la recursión).

*Diagrama: **Cómo se ejecuta la consulta recursiva del organigrama.** Cinco columnas, de izquierda a derecha. El ancla produce 1 fila: Teresa Ibarra, nivel 1. La vuelta 1 produce 2 filas: Javier Duarte y Silvia Cabrera, nivel 2. La vuelta 2 produce 6: los gerentes, nivel 3. La vuelta 3 produce 12: baristas y cajeros, nivel 4. La vuelta 4 no encuentra a nadie y la recursión se detiene. En total, 21 filas.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html#05-diagrama-2))

> **Laboratorio interactivo: Recursión paso a paso: mira cada iteración de una consulta recursiva agregar un nivel del organigrama**
>
> Pulsa «Ejecutar el ancla» y luego una vuelta a la vez. Fíjate en que cada vuelta trabaja solo con las filas que apareció la vuelta anterior. Cambia el ancla a «Javier Duarte» o a un gerente: la consulta recorre solo esa rama. Cambia el árbol a «Menú» para ver las categorías de productos.
>
> El árbol atenuado muestra lo que todavía no existe. Cambia el ancla: empezar en un gerente o en «Bebidas calientes» recorre solo su rama. El resultado es el que devuelve el motor; el laboratorio solo lo revela por vueltas.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html#05-lab-2

El mismo patrón sirve para el menú de categorías, que es otro árbol (`padre_id` en `categorias`). Con `substr` para sangrar según el nivel, el menú se dibuja solo:

```
WITH RECURSIVE arbol(id, nombre, nivel, ruta) AS (
  SELECT id, nombre, 1, nombre FROM categorias WHERE padre_id IS NULL
  UNION ALL
  SELECT c.id, c.nombre, a.nivel + 1, a.ruta || ' > ' || c.nombre
  FROM categorias c JOIN arbol a ON c.padre_id = a.id)
SELECT substr('      ', 1, 2 * (nivel - 1)) || nombre AS menu
FROM arbol ORDER BY ruta;
```

```
Bebidas
  Bebidas calientes
    Café
    Té e infusiones
  Bebidas frías
Comida
  Pastelería
  Salados
```

Y se puede combinar con lo que ya sabes. ¿Cuánto vendió cada rama principal? Se lleva cada categoría a su raíz con la recursión y se suma el detalle de pedidos pagados: **Bebidas 5.933,50** y **Comida 3.999,50**, que suman los 9.933,00 USD de siempre. Sin recursión, esa pregunta obligaría a escribir una unión por nivel.

Dos cuidados:

- **Los ciclos.** Si por error dos filas se apuntan entre sí (la directora con un `jefe_id` que sea el de una gerente que le reporta a ella), el paso recursivo daría vueltas para siempre. Hay tres defensas: poner un tope (`WHERE o.nivel < 10`), usar `UNION` en lugar de `UNION ALL` (descarta las filas repetidas, así que el ciclo se corta solo, siempre que las columnas no incluyan un contador que las haga distintas) o, en PostgreSQL, la cláusula `CYCLE`. Se probó con la variante más simple: se forzó el error con `UPDATE empleados SET jefe_id = 4 WHERE id = 1` (la directora reportando a un gerente), el ancla fue `WHERE id = 1` y la consulta recursiva llevaba solo la columna `id`. Con `UNION`, devolvió 21 filas y se detuvo. Con `UNION ALL` y `WHERE o.nivel < 10`, devolvió 64 filas con las mismas personas repetidas. Con la consulta del capítulo, que lleva `nivel` y `camino`, `UNION` no protege: cada vuelta produce filas distintas por tener un nivel nuevo, y la recursión no se detiene sola.
- **Los números también se generan.** Una recursión puede inventar filas desde cero. Con `WITH RECURSIVE dias(dia) AS (SELECT '2026-01-01' UNION ALL SELECT date(dia, '+1 day') FROM dias WHERE dia < '2026-03-31')` obtienes los 90 días del trimestre, aunque ningún pedido haya caído en ellos. Con un `LEFT JOIN` contra las ventas de Bellavista se descubre que hay siete días sin ventas (6 de enero, 10 y 11 de febrero, 26 de febrero, 8, 16 y 31 de marzo): un dato que la sección siguiente va a necesitar.

El análisis del texto de la consulta (cómo el motor entiende `WITH RECURSIVE`) usa las técnicas de los cursos de [Compiladores](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html); aquí solo importa que, en este curso, lo recursivo vive en el *dato* y no en el programa.

### Práctica (en la terminal): Un promedio móvil y el organigrama sobre tu propia base

Vas a correr las dos consultas del capítulo desde Python, sin instalar nada más (el módulo `sqlite3` ya viene con Python). Necesitas la base `cafeteria.db` de la carpeta `bd` del capítulo 1. Si ya la tienes, sáltate los dos bloques siguientes (el segundo fallaría con «table sucursales already exists»). Solo si no tienes `cafeteria.db`, ejecuta esos dos bloques: descargan `cafeteria.sql` y crean la base. Guarda el programa como `avanzado.py` dentro de `bd`.

```
# Windows (PowerShell)
cd bd
curl.exe -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql

# macOS y Linux
cd bd
curl -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
```

```
# Windows (PowerShell)
python -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"

# macOS y Linux
python3 -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"
```

```
import sqlite3

db = sqlite3.connect("cafeteria.db")
print("SQLite", db.execute("select sqlite_version()").fetchone()[0])

filas = db.execute("""
WITH diarias AS (
  SELECT date(p.fecha) AS dia, SUM(d.cantidad * d.precio_unitario) AS ventas
  FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
  WHERE p.estado = 'pagado'
  GROUP BY date(p.fecha))
SELECT dia, ventas,
       ROUND(AVG(ventas) OVER (ORDER BY dia ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2)
FROM diarias ORDER BY dia""").fetchall()
for dia, ventas, prom in filas[:8] + filas[-3:]:
    print(dia, f"{ventas:8.2f} {prom:8.2f}")

print()
for nivel, nombre, cargo in db.execute("""
WITH RECURSIVE org(id, nombre, cargo, nivel, camino) AS (
  SELECT id, nombre, cargo, 1, nombre FROM empleados WHERE jefe_id IS NULL
  UNION ALL
  SELECT e.id, e.nombre, e.cargo, o.nivel + 1, o.camino || ' > ' || e.nombre
  FROM empleados e JOIN org o ON e.jefe_id = o.id)
SELECT nivel, nombre, cargo FROM org ORDER BY camino"""):
    print("    " * (nivel - 1) + nombre, "-", cargo)
```

```
# Windows (PowerShell)
python avanzado.py

# macOS y Linux
python3 avanzado.py
```

**Qué observar:** que el promedio del primer día es igual a sus ventas (92,00) y que el del día 7 (115,82) es el primero calculado con siete valores completos; que el último día del trimestre (31 de marzo) tiene ventas de 57,75 y un promedio de 123,54, mucho más alto, porque el marco recuerda los seis días anteriores; y que el organigrama sale sangrado, con 21 líneas, una por persona. Si tu `sqlite_version` es anterior a 3.25, las ventanas no existen: actualiza Python.

## Funciones de ventana: `ROW_NUMBER`, `RANK`, `LAG`, totales acumulados y promedios móviles

`GROUP BY` resume: de noventa días con ventas saca una fila. Muchas veces eso es justo lo que no se quiere. Si pides el total del trimestre pierdes los días; si quieres comparar cada día con el anterior, necesitas que cada día siga ahí.

> **Imagínalo así.** En un salón de clases, calcular el promedio del grupo es resumir: de treinta alumnos queda un número. Pero la maestra también puede escribir en la boleta de *cada* alumno su nota, el promedio del grupo y su posición. Nadie desaparece: cada boleta conserva a su dueño y además «ve» al resto del salón. Una función de ventana es esa boleta.

Una **función de ventana** (*window function*) calcula un valor para cada fila mirando a un conjunto de filas relacionadas, la **ventana** (*window*), sin colapsarlas. Se reconoce por la palabra `OVER`, que describe la ventana con tres piezas:

- `PARTITION BY` divide las filas en grupos independientes (por categoría, por sucursal). Es opcional: sin él hay un solo grupo.
- `ORDER BY` ordena las filas dentro de cada grupo; dice quién es «la anterior» y «la siguiente».
- El **marco** (*frame*) dice, para cada fila, cuáles de sus vecinas entran en el cálculo, por ejemplo `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`: las seis filas anteriores y la actual.

*Diagrama: **Una función de ventana calcula sobre vecinas sin colapsar las filas.** A la izquierda, diez días de enero con sus ventas y su promedio móvil. Para el 9 de enero, el marco abarca siete filas, del 3 al 9, y su promedio es 116,18. A la derecha, las tres piezas de `OVER`: `PARTITION BY`, `ORDER BY` y el marco. Abajo: `GROUP BY` colapsa 90 días en 1 fila; `OVER` conserva las 90 filas, con 90 promedios.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html#05-diagrama-3))

### Numerar y ordenar: `ROW_NUMBER`, `RANK` y `DENSE_RANK`

Las tres numeran las filas según un orden; difieren en qué hacen con los empates. Los salarios de Café Ejemplo tienen varios:

```
SELECT nombre, salario,
       ROW_NUMBER() OVER (ORDER BY salario DESC, id) AS fila,
       RANK()       OVER (ORDER BY salario DESC)     AS rango,
       DENSE_RANK() OVER (ORDER BY salario DESC)     AS rango_denso
FROM empleados
ORDER BY salario DESC, id
LIMIT 10;
```

| nombre | salario | fila | rango | rango_denso |
|---|---|---|---|---|
| Teresa Ibarra | 3200 | 1 | 1 | 1 |
| Javier Duarte | 2400 | 2 | 2 | 2 |
| Silvia Cabrera | 1900 | 3 | 3 | 3 |
| Manuel Ochoa | 1500 | 4 | 4 | 4 |
| Gabriela Pineda | 1500 | 5 | 4 | 4 |
| Pablo Arias | 1450 | 6 | 6 | 5 |
| Clara Mejía | 1450 | 7 | 6 | 5 |
| Víctor Navarro | 1400 | 8 | 8 | 6 |
| Adriana Lozano | 1400 | 9 | 8 | 6 |
| Daniel Soto | 950 | 10 | 10 | 7 |

`ROW_NUMBER` da un número distinto a cada fila, y entre empatados el orden es arbitrario salvo que le añadas un desempate (aquí, `id`). `RANK` da el mismo puesto a los empatados y **salta** los números siguientes (dos en el 4.º, así que viene el 6.º), como en una competencia deportiva. `DENSE_RANK` también empata, pero no salta (4, 4, 5).

Con `PARTITION BY` se obtiene la pregunta clásica: **los dos productos más vendidos de cada categoría**. Como las funciones de ventana se calculan *después* de `WHERE`, no puedes filtrar por su resultado en la misma consulta; el truco es calcularlas en una CTE y filtrar afuera:

```
WITH u AS (
  SELECT c.nombre AS categoria, pr.nombre AS producto, SUM(d.cantidad) AS unidades
  FROM detalle_pedido d
  JOIN pedidos p ON p.id = d.pedido_id AND p.estado = 'pagado'
  JOIN productos pr ON pr.id = d.producto_id
  JOIN categorias c ON c.id = pr.categoria_id
  GROUP BY c.nombre, pr.nombre),
r AS (
  SELECT *, RANK() OVER (PARTITION BY categoria ORDER BY unidades DESC) AS puesto FROM u)
SELECT categoria, producto, unidades, puesto
FROM r WHERE puesto <= 2
ORDER BY categoria, puesto;
```

| categoria | producto | unidades | puesto |
|---|---|---|---|
| Bebidas calientes | Chocolate caliente | 204 | 1 |
| Bebidas frías | Café frío | 185 | 1 |
| Bebidas frías | Limonada | 159 | 2 |
| Café | Capuchino | 424 | 1 |
| Café | Americano | 351 | 2 |
| Pastelería | Croissant | 296 | 1 |
| Pastelería | Brownie | 190 | 2 |
| Salados | Empanada de queso | 215 | 1 |
| Salados | Sándwich de pavo | 187 | 2 |
| Té e infusiones | Té verde | 127 | 1 |
| Té e infusiones | Manzanilla | 113 | 2 |

(Las unidades son las de los pedidos pagados; «Bebidas calientes» solo tiene un producto directo, el chocolate, porque Café y Té e infusiones son sus subcategorías.)

### Mirar al vecino: `LAG` y `LEAD`

`LAG(valor)` trae el valor de la fila anterior; `LEAD`, el de la siguiente. Es la manera de comparar un mes con el que le precede, sin autorreunión:

```
WITH m AS (
  SELECT strftime('%Y-%m', p.fecha) AS mes, SUM(d.cantidad * d.precio_unitario) AS ventas
  FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
  WHERE p.estado = 'pagado'
  GROUP BY 1)
SELECT mes, ventas,
       LAG(ventas) OVER (ORDER BY mes) AS mes_anterior,
       ROUND(100.0 * (ventas - LAG(ventas) OVER (ORDER BY mes)) / LAG(ventas) OVER (ORDER BY mes), 1) AS cambio_pct
FROM m;
```

| mes | ventas | mes_anterior | cambio_pct |
|---|---|---|---|
| 2026-01 | 3477.50 | NULL | NULL |
| 2026-02 | 2739.75 | 3477.50 | -21.2 |
| 2026-03 | 3715.75 | 2739.75 | 35.6 |

Febrero cayó 21,2 % (tiene menos días) y marzo subió 35,6 %. La primera fila no tiene anterior: `LAG` devuelve `NULL`, o el valor por omisión que le pidas, `LAG(ventas, 1, 0)`. (En PostgreSQL el mes se saca con `to_char(p.fecha, 'YYYY-MM')`; `strftime` es de SQLite.)

### Acumulados y promedios móviles: el marco

Si a una función de agregado (`SUM`, `AVG`, `COUNT`) le añades `OVER`, deja de colapsar y se convierte en una función de ventana. Con `ORDER BY` y sin marco explícito, calcula **desde la primera fila hasta la actual**: un total acumulado. Con un marco explícito, desliza una ventana. Primero se calculan las ventas diarias en una CTE y luego:

```
WITH diarias AS (
  SELECT date(p.fecha) AS dia, SUM(d.cantidad * d.precio_unitario) AS ventas
  FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
  WHERE p.estado = 'pagado'
  GROUP BY date(p.fecha))
SELECT dia, ventas,
       SUM(ventas) OVER (ORDER BY dia) AS acumulado,
       ROUND(AVG(ventas) OVER (ORDER BY dia ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2) AS prom7
FROM diarias
ORDER BY dia;
```

| dia | ventas | acumulado | prom7 |
|---|---|---|---|
| 2026-01-01 | 92.00 | 92.00 | 92.00 |
| 2026-01-02 | 94.75 | 186.75 | 93.38 |
| 2026-01-03 | 125.75 | 312.50 | 104.17 |
| 2026-01-04 | 217.00 | 529.50 | 132.38 |
| 2026-01-05 | 114.00 | 643.50 | 128.70 |
| 2026-01-06 | 58.50 | 702.00 | 117.00 |
| 2026-01-07 | 108.75 | 810.75 | 115.82 |
| 2026-01-08 | 115.50 | 926.25 | 119.18 |

El acumulado termina el 31 de marzo en **9.933,00**, exactamente el total de ventas del trimestre: buena comprobación. El **promedio móvil de 7 días** (*moving average*) suaviza el vaivén diario: un solo día de 217,00 (el 4 de enero, el mejor del trimestre) sube el promedio de esa semana, pero no lo vuelve el nuevo normal. Las primeras seis filas promedian menos de siete valores porque todavía no hay seis días anteriores.

> **Laboratorio interactivo: Ventana deslizante: mueve el marco de la ventana y mira cambiar el promedio móvil de ventas día por día**
>
> Pulsa «Calcular con SQLite» y mueve el día con el control: la zona sombreada es el marco y la línea verde es el promedio que devuelve el motor. Cambia a «Centrada» (mira tres días antes y tres después) y a «Acumulada». Con Bellavista, compara «7 días» con «7 filas»: faltan siete días y la ventana de filas se estira.
>
> Las barras son las ventas pagadas de cada día; la línea verde es el promedio que devuelve el motor. Las barras azules son las que entran en el marco del día elegido (la roja es el propio día). Con Bellavista y «7 filas» prueba la diferencia: la ventana se estira cuando faltan días.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html#05-lab-1

Esa última comparación es una trampa real. `ROWS` cuenta **filas**, no tiempo. Con las ventas de todas las sucursales hay una fila por cada uno de los 90 días y «6 filas antes» equivale a «6 días antes». Pero Bellavista tuvo 83 días con ventas, y con `ROWS` su ventana de «7 filas» a veces abarca nueve días naturales. Si lo que se quiere es una semana de calendario, se usa `RANGE` sobre un valor numérico del tiempo: en SQLite, `ORDER BY julianday(dia) RANGE BETWEEN 6 PRECEDING AND CURRENT ROW`; en PostgreSQL, `ORDER BY dia RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW`. Para Bellavista, ambos marcos dan promedios distintos en 29 de sus 83 días.

Las funciones de ventana se calculan después de `WHERE`, `GROUP BY` y `HAVING`, y antes de `ORDER BY` y `LIMIT`. Por eso ven a las filas ya filtradas y agrupadas, y por eso no puedes escribirlas en el `WHERE`.

### Práctica (en la terminal): Dónde se rompe el promedio móvil: filas frente a días

Con `cafeteria.db` en la carpeta `bd`, vas a calcular el promedio móvil de Bellavista (sucursal 5) de las dos maneras y a contar en cuántos días difieren. Guarda esto como `marcos.py`; solo lee la base.

```
import sqlite3

db = sqlite3.connect("cafeteria.db")
base = """WITH diarias AS (
  SELECT date(p.fecha) AS dia, SUM(d.cantidad * d.precio_unitario) AS ventas
  FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
  WHERE p.estado = 'pagado' AND p.sucursal_id = 5
  GROUP BY date(p.fecha))
SELECT dia, ventas, AVG(ventas) OVER (ORDER BY %s) FROM diarias ORDER BY dia"""
filas = db.execute(base % "dia ROWS BETWEEN 6 PRECEDING AND CURRENT ROW").fetchall()
dias = db.execute(base % "julianday(dia) RANGE BETWEEN 6 PRECEDING AND CURRENT ROW").fetchall()
print(len(filas), "días con ventas")
distintos = [(a[0], round(a[2], 2), round(b[2], 2)) for a, b in zip(filas, dias) if abs(a[2] - b[2]) > 1e-9]
print(len(distintos), "días en que los dos marcos no coinciden")
for d in distintos[:4]:
    print(d)
```

```
# Windows (PowerShell)
python marcos.py

# macOS y Linux
python3 marcos.py
```

**Qué observar:** que salen 83 días con ventas (no 90) y 29 días en que los marcos difieren; el primero es el 9 de enero (`ROWS` da 20,61 y `RANGE` 22,5, porque el 6 de enero no hubo ventas y la ventana de filas llega un día más atrás). Ninguno de los dos está «mal»: responden preguntas distintas, y por eso el marco hay que escribirlo a propósito.

## `CASE` y el pivote de filas a columnas

`CASE` es el «si… entonces… si no» de SQL: una expresión que devuelve un valor según una condición. Sirve para clasificar. ¿Cuántos pedidos son pequeños (menos de 4 USD), medianos (de 4 a menos de 8) y grandes?

```
WITH t AS (
  SELECT p.id, SUM(d.cantidad * d.precio_unitario) AS total
  FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
  WHERE p.estado = 'pagado'
  GROUP BY p.id)
SELECT CASE WHEN total < 4 THEN 'pequeño'
            WHEN total < 8 THEN 'mediano'
            ELSE 'grande' END AS tamano,
       COUNT(*) AS pedidos,
       ROUND(SUM(total), 2) AS ventas
FROM t
GROUP BY 1
ORDER BY MIN(total);
```

| tamano | pedidos | ventas |
|---|---|---|
| pequeño | 692 | 1730.50 |
| mediano | 671 | 3818.50 |
| grande | 402 | 4384.00 |

Los 1.765 pedidos pagados se reparten en tres grupos, y los 402 grandes (el 23 %) traen 4.384,00 USD, el 44 % de las ventas. Las ramas se evalúan en orden y gana la primera que se cumple; sin `ELSE`, lo que no entra en ninguna rama queda `NULL`.

**Pivotar** (*pivot*) es girar una tabla: que los valores de una columna se conviertan en columnas. Los informes casi siempre se leen en ancho (una fila por sucursal, una columna por mes), pero los datos se guardan en largo (una fila por pedido). La técnica clásica es un `CASE` dentro de cada agregado: cada columna nueva suma solo las filas de su mes.

```
SELECT s.nombre AS sucursal,
       SUM(CASE WHEN strftime('%m', p.fecha) = '01' THEN d.cantidad * d.precio_unitario ELSE 0 END) AS enero,
       SUM(CASE WHEN strftime('%m', p.fecha) = '02' THEN d.cantidad * d.precio_unitario ELSE 0 END) AS febrero,
       SUM(CASE WHEN strftime('%m', p.fecha) = '03' THEN d.cantidad * d.precio_unitario ELSE 0 END) AS marzo,
       SUM(d.cantidad * d.precio_unitario) AS total
FROM sucursales s
JOIN pedidos p ON p.sucursal_id = s.id AND p.estado = 'pagado'
JOIN detalle_pedido d ON d.pedido_id = p.id
GROUP BY s.nombre
ORDER BY total DESC;
```

| sucursal | enero | febrero | marzo | total |
|---|---|---|---|---|
| Café Ejemplo Centro | 961.50 | 692.25 | 1031.75 | 2685.50 |
| Café Ejemplo Puerto | 807.00 | 635.25 | 756.25 | 2198.50 |
| Café Ejemplo Mirador | 724.00 | 529.75 | 676.75 | 1930.50 |
| Café Ejemplo Bellavista | 543.75 | 457.50 | 576.25 | 1577.50 |
| Café Ejemplo San Rafael | 441.25 | 425.00 | 674.75 | 1541.00 |

*Diagrama: **Pivote: los valores de una columna se vuelven columnas.** A la izquierda, una tabla larga con una fila por sucursal y mes (Centro y Puerto, de enero a marzo). Una flecha con `SUM(CASE WHEN mes = '01' THEN ventas END)` los convierte, a la derecha, en una tabla ancha con una fila por sucursal y una columna por mes. Los seis valores son los mismos; cambia la forma.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html#05-diagrama-4))

Cada fila de `ventas` pasa por tres `CASE`, y solo uno de ellos la deja entrar a la suma; los otros le dan 0. Los cinco totales por sucursal suman los 9.933,00 de siempre. Tres notas prácticas:

- PostgreSQL y SQLite también aceptan una forma más legible, `SUM(d.cantidad * d.precio_unitario) FILTER (WHERE strftime('%m', p.fecha) = '01')`, y en PostgreSQL el mes se pide con `EXTRACT(MONTH FROM p.fecha) = 1`. Algunos motores traen un operador `PIVOT` propio (SQL Server, Oracle) o una extensión (`crosstab` de PostgreSQL); la solución con `CASE` funciona en todos.
- Las columnas hay que nombrarlas **en el texto de la consulta**: si mañana hay un abril, alguien tiene que añadir la columna. Un informe que cambia de columnas se arma desde la aplicación, que escribe el SQL.
- Los pivotes necesitan cuidado con `NULL`: Los Cedros no aparece arriba porque no tiene pedidos. Con `LEFT JOIN` aparecería, con 0 en los meses (por el `ELSE 0`) pero `NULL` en el total, porque la suma de nada es `NULL`; `COALESCE(SUM(...), 0)` lo arregla.

## `UNION`, `INTERSECT` y `EXCEPT`

Las **operaciones de conjuntos** (*set operations*) combinan los resultados de dos consultas **una debajo de la otra**, no una al lado de la otra como `JOIN`. Las dos consultas deben devolver el mismo número de columnas, con tipos compatibles; los nombres de columna los pone la primera.

- `UNION`: todas las filas de las dos, **sin repetidas**.
- `INTERSECT`: solo las filas que están en las dos.
- `EXCEPT`: las de la primera que no están en la segunda (en Oracle se llama `MINUS`).

Una pregunta de negocio: ¿en qué barrios hay clientes pero no una sucursal?

```
SELECT barrio FROM clientes
EXCEPT
SELECT barrio FROM sucursales
ORDER BY 1;
```

| barrio |
|---|
| El Prado |
| La Vega |

Los 60 clientes viven en 8 barrios; Café Ejemplo tiene sucursales en 6 de ellos, y los otros dos (El Prado y La Vega) son candidatos a una próxima apertura. Con `INTERSECT` obtendrías los 6 barrios que tienen ambas cosas, y con `UNION`, los 8 barrios que aparecen en alguna de las dos. Un `ORDER BY` final ordena el resultado completo.

La diferencia entre `UNION` y `UNION ALL` importa: `UNION` compara todas las filas para eliminar duplicados, lo que cuesta; `UNION ALL` simplemente las pega. Los barrios de clientes y de sucursales juntos son 66 filas con `UNION ALL` (60 + 6) y 8 con `UNION`. Si sabes que no hay repetidas, o te dan igual, `UNION ALL` es más rápido y más honesto.

Otra pregunta de negocio: los clientes registrados que compraron en enero y en marzo, y los que compraron en enero y no volvieron en marzo.

```
SELECT cliente_id FROM pedidos
WHERE strftime('%m', fecha) = '01' AND cliente_id IS NOT NULL
INTERSECT
SELECT cliente_id FROM pedidos
WHERE strftime('%m', fecha) = '03' AND cliente_id IS NOT NULL;
```

Compraron en enero 50 clientes y en marzo 54; **47 compraron en los dos meses** (INTERSECT), 3 solo en enero (EXCEPT, que son los que «se perdieron» para el gerente), y la unión de ambos meses es de 57 (50 + 54 − 47).

*Diagrama: **`UNION`, `INTERSECT` y `EXCEPT` sobre dos listas de clientes.** Tres diagramas de dos círculos que se solapan: los clientes que compraron en enero (50) y en marzo (54), con 47 en común, 3 solo de enero y 7 solo de marzo. `UNION` sombrea todo y devuelve 57 clientes; `INTERSECT`, la intersección, 47; `EXCEPT`, enero menos marzo, 3. `UNION ALL` no quita repetidos: sumaría 50 + 54 = 104.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html#05-diagrama-5))

`EXCEPT` también responde «¿quién nunca compró?», y de paso muestra una trampa famosa. Los clientes sin pedidos son el 51 y el 60:

```
SELECT id FROM clientes
EXCEPT
SELECT cliente_id FROM pedidos;
```

Esa consulta devuelve a los dos. La versión con `NOT IN`, que parece equivalente, devuelve **cero filas**:

```
SELECT id FROM clientes WHERE id NOT IN (SELECT cliente_id FROM pedidos);
```

La razón: 982 pedidos tienen `cliente_id` `NULL` (ventas de mostrador sin registrarse), así que la subconsulta devuelve un `NULL` entre sus valores. `id NOT IN (1, 2, NULL)` no es verdadero para nadie, porque no se sabe si el `id` es igual a ese `NULL` desconocido. Las operaciones de conjuntos, en cambio, tratan dos `NULL` como iguales. La corrección con `NOT IN` es añadir `WHERE cliente_id IS NOT NULL` a la subconsulta, o usar `NOT EXISTS` o un `LEFT JOIN` con `IS NULL`.

## Vistas y vistas materializadas

> **Imagínalo así.** Una **vista** es una receta guardada en el cuaderno: no contiene comida, solo explica cómo prepararla cada vez que alguien la pide. Una **vista materializada** es el plato ya cocinado en el refrigerador: sirve al instante, pero puede llevar días ahí, y alguien tiene que decidir cuándo volver a cocinarlo.

Una **vista** (*view*) es una consulta guardada con nombre. No guarda datos: cada vez que la consultas, el motor sustituye su nombre por su definición y ejecuta todo.

```
CREATE VIEW ventas_por_sucursal AS
SELECT s.id AS sucursal_id, s.nombre AS sucursal,
       COUNT(DISTINCT p.id) AS pedidos,
       SUM(d.cantidad * d.precio_unitario) AS ventas
FROM sucursales s
LEFT JOIN pedidos p ON p.sucursal_id = s.id AND p.estado = 'pagado'
LEFT JOIN detalle_pedido d ON d.pedido_id = p.id
GROUP BY s.id, s.nombre;

SELECT * FROM ventas_por_sucursal ORDER BY ventas DESC;
```

Devuelve las seis sucursales; Los Cedros, con 0 pedidos y `NULL` en ventas. A partir de aquí, la gerente escribe `SELECT sucursal, ventas FROM ventas_por_sucursal WHERE ventas > 2000` y no necesita saber nada de las tres tablas del `JOIN`. Para eso sirven las vistas:

- **Simplificar.** Quien consulta usa un nombre y no repite una consulta de veinte líneas; si el cálculo cambia, se corrige en un solo lugar.
- **Ocultar columnas.** Una vista `empleados_publico` con `id, nombre, cargo, sucursal_id, jefe_id, ingreso` expone el directorio sin el salario. En el capítulo siguiente se le da permiso a un rol solo sobre la vista.
- **Compatibilidad.** Si cambia el diseño de las tablas, una vista puede conservar la forma antigua para los informes que ya existen.

Lo que **no** hace una vista es acelerar nada: cada consulta paga el cálculo completo.

Cuando el cálculo es caro y los datos no cambian a cada segundo, se materializa. Una **vista materializada** (*materialized view*) guarda el resultado de la consulta como si fuera una tabla. PostgreSQL la tiene como objeto propio; SQLite no, y se imita con una tabla que se rehace a mano.

```
CREATE MATERIALIZED VIEW ventas_mensuales AS
SELECT to_char(p.fecha, 'YYYY-MM') AS mes, SUM(d.cantidad * d.precio_unitario) AS ventas
FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
WHERE p.estado = 'pagado'
GROUP BY 1;

SELECT * FROM ventas_mensuales ORDER BY mes;
```

Devuelve 3.477,50 para enero, 2.739,75 para febrero y 3.715,75 para marzo. Si ahora se registra un pedido nuevo del 31 de marzo (cuatro capuchinos a 2,75, o 11,00 USD) en una copia de la base, la vista materializada **sigue diciendo 3.715,75**: guardó una foto. Se actualiza a mano:

```
REFRESH MATERIALIZED VIEW ventas_mensuales;
```

y entonces marzo pasa a 3.726,75. Con un índice único sobre la vista, `REFRESH MATERIALIZED VIEW CONCURRENTLY` rehace el contenido sin bloquear a quienes la leen.

*Diagrama: **Una vista guarda la pregunta; una vista materializada guarda la respuesta.** Arriba, la vista `ventas_por_sucursal`: cada `SELECT` se expande a su definición y lee las tablas base, siempre al día, pagando el cálculo cada vez. Abajo, la vista materializada `ventas_mensuales`: el resultado se guardó una vez; consultarla es leer esa tabla, rápido, pero con datos que pueden estar viejos hasta el siguiente `REFRESH`.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html#05-diagrama-6))

La decisión es de negocio, no técnica: ¿cuánta antigüedad tolera el reporte? Un tablero de ventas del mes puede refrescarse cada noche; el inventario de un cajero que vende el último pastel, no. La misma idea, a gran escala, sostiene los almacenes de datos que se tratan en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html).

## JSON dentro de una base relacional

Casi todo en Café Ejemplo cabe en columnas: un producto tiene nombre y precio. Pero hay datos que varían de una fila a otra. Las preferencias de los clientes, por ejemplo: uno pide la leche de avena y es alérgico a las nueces; otro, nada de eso, pero quiere que le avisen por correo. Una columna por cada posible preferencia dejaría la tabla llena de huecos, y cada preferencia nueva exigiría cambiar el diseño.

> **Imagínalo así.** Una ficha de cliente de papel tiene campos impresos (nombre, teléfono) y, al reverso, una nota libre donde cada cliente tiene algo distinto. JSON es ese reverso: un espacio con forma flexible dentro de una ficha que, por lo demás, tiene forma fija.

**JSON** (*JavaScript Object Notation*) es un formato de texto para datos anidados: objetos entre llaves con pares «nombre: valor», listas entre corchetes. Los motores modernos lo guardan en una columna y saben consultar por dentro. PostgreSQL tiene un tipo `jsonb` (binario, indexable); SQLite guarda JSON como texto y trae funciones para leerlo. Una tabla de preferencias, con tres clientes de ejemplo:

```
CREATE TABLE preferencias (
  cliente_id INTEGER PRIMARY KEY REFERENCES clientes (id),
  ajustes    TEXT NOT NULL CHECK (json_valid(ajustes)));

INSERT INTO preferencias VALUES
  (15, '{"leche":"avena","tamano":"grande","alergias":["nueces"]}'),
  (2,  '{"leche":"entera","tamano":"mediano","alergias":[]}'),
  (10, '{"tamano":"pequeno","alergias":["gluten","nueces"],"notificaciones":{"correo":true,"sms":false}}');
```

El `CHECK` rechaza texto que no sea JSON válido (`json_valid('{"a":1')` da 0). Para leer, se usan operadores que entran por una «ruta»:

```
SELECT c.nombre,
       json_extract(p.ajustes, '$.leche')            AS leche,
       p.ajustes ->> '$.tamano'                       AS tamano,
       json_array_length(p.ajustes, '$.alergias')     AS n_alergias
FROM preferencias p JOIN clientes c ON c.id = p.cliente_id
ORDER BY c.id;
```

| nombre | leche | tamano | n_alergias |
|---|---|---|---|
| Simón Ríos | entera | mediano | 0 |
| Mauricio Tapia | NULL | pequeno | 2 |
| Cecilia Salazar | avena | grande | 1 |

Una clave que no existe da `NULL`, sin error: Mauricio no dijo nada de la leche. Para tratar cada elemento de una lista como una fila, `json_each` (en PostgreSQL, `jsonb_array_elements_text`) la abre: de las preferencias salen tres alergias, dos de Mauricio y una de Cecilia. En PostgreSQL, además, `ajustes @> '{"alergias": ["nueces"]}'` pregunta «¿contiene?» y devuelve a los clientes 10 y 15, y un índice `GIN` (*Generalized Inverted Index*, índice invertido generalizado) sobre la columna `jsonb` acelera esa pregunta.

El camino inverso también existe: construir JSON desde las tablas. Así queda el pedido 1001 como un documento, con sus líneas anidadas:

```
SELECT json_object('id', p.id, 'fecha', p.fecha, 'cliente', p.cliente_id,
         'lineas', (SELECT json_group_array(json_object('producto', pr.nombre, 'cantidad', d.cantidad, 'precio', d.precio_unitario))
                    FROM detalle_pedido d JOIN productos pr ON pr.id = d.producto_id
                    WHERE d.pedido_id = p.id)) AS doc
FROM pedidos p WHERE p.id = 1001;
```

```
{"id":1001,"fecha":"2026-01-01 10:45:40","cliente":49,"lineas":[{"producto":"Café frío","cantidad":1,"precio":3.25},{"producto":"Galleta de avena","cantidad":1,"precio":1.25}]}
```

Eso es lo que una aplicación web pide a una base para pintar un recibo, y es el formato en que hablan las interfaces de programación; cómo lo recibe y lo convierte el código está en [Backend y APIs](https://aaramirez.github.io/backend/09-persistencia.html). Los almacenes de documentos del [capítulo 13](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html) llevan esta idea al extremo: toda la base son documentos.

¿Cuándo sí y cuándo no? JSON es buena idea para lo **flexible y poco consultado**: preferencias, configuraciones, respuestas de servicios externos que se guardan tal cual. Es mala idea para lo que se filtra, se suma, se une o se protege todos los días. Dentro de un JSON el motor no impone tipos, ni claves foráneas, ni `NOT NULL` por campo, y las consultas son más lentas y más difíciles de escribir. Una regla práctica: si una clave del JSON aparece en un `WHERE` o un `JOIN` de todas las consultas, ya merece ser una columna. Lo que `PRIMARY KEY` y `CHECK` hacen por una tabla (restricciones que el motor cumple siempre) es el tema del capítulo siguiente.

> **Un caso real.** Una cadena de cafeterías de la región llevaba sus reportes en una hoja de cálculo que cada mañana alguien actualizaba a mano. Cuando pasó los datos a una base, escribió primero las consultas de siempre y notó que dos de ellas, el promedio móvil de ventas y el organigrama completo, eran justo las que no se podían hacer en la hoja sin fórmulas enormes. Con funciones de ventana y una consulta recursiva, cada una cabía en diez líneas. Las vistas dieron a los gerentes un nombre fácil para cada informe, y una vista materializada nocturna evitó que el tablero de ventas recalculara el trimestre completo cada vez que alguien lo abría. Nada de eso exigió cambiar el diseño de las tablas.

## La idea clave

Una **CTE** (`WITH`) pone nombre a los pasos de una consulta para leerla de arriba abajo; con `WITH RECURSIVE`, un **ancla** y un **paso recursivo** recorren árboles de profundidad desconocida, como el organigrama (1 + 2 + 6 + 12 = 21 personas) o el menú de categorías. Una **función de ventana** (`OVER`) calcula con las filas vecinas de un **marco** (`PARTITION BY`, `ORDER BY`, `ROWS` o `RANGE`), así que numera (`ROW_NUMBER`, `RANK`), mira al vecino (`LAG`), acumula y promedia sin colapsar nada: el acumulado diario termina en 9.933,00. `CASE` clasifica y, dentro de un `SUM`, pivota filas a columnas. `UNION`, `INTERSECT` y `EXCEPT` combinan resultados como conjuntos y tratan los `NULL` como iguales, a diferencia de `NOT IN`. Una **vista** guarda la pregunta; una **vista materializada**, la respuesta, con datos que envejecen hasta el siguiente `REFRESH`. **JSON** da flexibilidad dentro de una tabla, a costa de las garantías del esquema.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `GROUP BY` y una función de ventana con `PARTITION BY`?**
  Respuesta: `GROUP BY` colapsa cada grupo en una sola fila. La función de ventana calcula sobre el grupo pero conserva todas las filas, y cada una recibe el resultado.
- **En una consulta recursiva, ¿qué hacen el ancla y el paso recursivo, y cuándo se detiene la recursión?**
  Respuesta: El ancla produce las filas de partida (por ejemplo, la directora, que no tiene jefe). El paso recursivo se aplica a las filas nuevas de la vuelta anterior (los empleados cuyo `jefe_id` está entre ellas). Se detiene cuando una vuelta no produce filas nuevas; si los datos tienen un ciclo, hace falta un tope o `UNION`.
- **Dos empleados empatan en el 4.º lugar por salario (1500). ¿Qué número recibe el siguiente (1450) con `RANK` y con `DENSE_RANK`?**
  Respuesta: Con `RANK` recibe el 6, porque salta los puestos que ocupó el empate (4 y 5 son del empate; el siguiente es el 6). Con `DENSE_RANK` recibe el 5, porque no salta. `ROW_NUMBER` daría 6, pues numera una por una.
- **¿Por qué `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` no siempre es «los últimos 7 días»?**
  Respuesta: Porque `ROWS` cuenta filas, no tiempo. Si faltan días en los datos (Bellavista tiene 83 días con ventas de 90), las siete filas abarcan más de siete días. Para días de calendario se usa `RANGE` sobre la fecha.
- **¿Por qué `id NOT IN (SELECT cliente_id FROM pedidos)` devuelve cero filas aunque haya dos clientes que nunca compraron?**
  Respuesta: Porque algunos `cliente_id` son `NULL` (982 ventas de mostrador), y `id NOT IN (…, NULL)` nunca es verdadero. `EXCEPT`, `NOT EXISTS` o filtrar los `NULL` de la subconsulta dan los dos clientes correctos (el 51 y el 60).
- **¿Cuándo conviene una vista materializada y cuál es su riesgo?**
  Respuesta: Cuando el cálculo es caro y los lectores toleran datos con cierta antigüedad, como un tablero de ventas nocturno. El riesgo es que los datos queden viejos entre un `REFRESH` y el siguiente: una vista normal siempre está al día.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un `LATERAL JOIN` (o `CROSS APPLY` en otros motores) y qué problema resuelve que una reunión normal no resuelve?
   Pista: busca «LATERAL join PostgreSQL top N per group».
2. ¿Qué hacen `ROLLUP`, `CUBE` y `GROUPING SETS`, y en qué se diferencian de un pivote con `CASE`?
   Pista: busca «SQL GROUPING SETS ROLLUP CUBE subtotals».
3. ¿Qué son `NTILE`, `FIRST_VALUE`, `LAST_VALUE` y `PERCENT_RANK`, y por qué `LAST_VALUE` da resultados sorprendentes con el marco por omisión?
   Pista: busca «LAST_VALUE default frame RANGE UNBOUNDED PRECEDING».
4. ¿Qué es el marco `GROUPS` y qué cambió el estándar SQL:2011 en las ventanas?
   Pista: busca «window frame ROWS RANGE GROUPS EXCLUDE».
5. ¿Cómo se actualiza o se agrega una sola clave dentro de una columna `jsonb` sin reescribir todo el documento?
   Pista: busca «PostgreSQL jsonb_set jsonb_insert concatenation operator».
6. ¿Cómo se recorren grafos con ciclos en SQL con las cláusulas `SEARCH` y `CYCLE`?
   Pista: busca «PostgreSQL 14 CYCLE clause recursive CTE».

## Para saber más

### Para saber más

- [SQLite: funciones de ventana](https://www.sqlite.org/windowfunctions.html) · todas las funciones y marcos con ejemplos ejecutables, en inglés
- [PostgreSQL: consultas WITH (CTE y recursivas)](https://www.postgresql.org/docs/current/queries-with.html) · la referencia oficial de WITH, MATERIALIZED, SEARCH y CYCLE, en inglés
- [PostgreSQL: tutorial de funciones de ventana](https://www.postgresql.org/docs/current/tutorial-window.html) · una introducción corta con el mismo enfoque de este capítulo, en inglés
- [PostgreSQL: vistas materializadas](https://www.postgresql.org/docs/current/rules-materializedviews.html) · cómo se crean y se refrescan, en inglés
- [SQLite: funciones y operadores JSON](https://www.sqlite.org/json1.html) · json_extract, ->>, json_each y compañía, en inglés

---

# Definir el esquema y modificar los datos

*Hasta aquí consultaste una base que ya existía. Este capítulo es el de quien la construye y la cambia: cómo se declaran las tablas y qué tipo elegir para el dinero y las fechas, cómo el propio esquema impide los datos imposibles, qué hacen INSERT, UPDATE y DELETE (y por qué un UPDATE sin WHERE da miedo), cómo repartir permisos, cuándo un disparador ayuda y cuándo esconde lógica, y por qué nunca se arma una consulta pegando texto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html.

El material de Computación está en proceso de curado: puede tener errores.

Los capítulos 3 a 5 fueron de **leer**: `SELECT` no cambia nada, así que no se puede romper nada. Este capítulo trata de las sentencias que sí cambian cosas: las que definen la **estructura** (`CREATE`, `ALTER`, `DROP`), llamadas **lenguaje de definición de datos** (*data definition language*, DDL), y las que cambian el **contenido** (`INSERT`, `UPDATE`, `DELETE`), el **lenguaje de manipulación de datos** (*data manipulation language*, DML). Con ellas, quien escribe SQL pasa de visitante a dueño de la base, y por eso el capítulo insiste en las defensas: restricciones, transacciones, permisos y parámetros.

## Crear tablas: tipos de datos y cuál elegir para dinero, fechas y textos

> **Imagínalo así.** Una tabla es un formulario de papel con casillas. Antes de repartir el primero, alguien decide qué casillas lleva y qué cabe en cada una: «nombre: texto», «fecha de alta: día/mes/año», «precio: cantidad con dos decimales». `CREATE TABLE` es diseñar ese formulario, y un buen diseño impide que alguien escriba «ayer por la tarde» donde va una fecha.

La tabla de productos de Café Ejemplo se declara así:

```
CREATE TABLE productos (
  id            INTEGER PRIMARY KEY,
  nombre        TEXT NOT NULL UNIQUE,
  categoria_id  INTEGER NOT NULL REFERENCES categorias (id),
  precio        NUMERIC(8,2) NOT NULL CHECK (precio > 0),
  activo        BOOLEAN NOT NULL DEFAULT TRUE
);
```

Cada columna lleva un nombre, un **tipo de dato** (*data type*) y, a veces, restricciones. Las restricciones son la siguiente sección; primero el tipo, que decide qué valores se aceptan, cuánto espacio ocupan y qué operaciones se pueden hacer con ellos. La tabla resume cuál elegir:

| Qué guardas | Tipo recomendado | Qué evitar |
|---|---|---|
| Números enteros (cantidades, puntos) | `INTEGER` (`BIGINT` si pueden pasar de 2.000 millones) | Guardarlos como texto |
| **Dinero** | `NUMERIC(8,2)` (decimal exacto) o enteros en centavos | `FLOAT`, `REAL`, `DOUBLE` |
| Fecha sola | `DATE` | Texto como «3/4/26», ambiguo |
| Fecha y hora | `TIMESTAMP`, o `TIMESTAMPTZ` si hay varias zonas horarias | Dos columnas separadas, o texto libre |
| Texto | `TEXT` (o `VARCHAR(n)` si hay un límite real) | `CHAR(n)` para nombres: rellena con espacios |
| Sí o no | `BOOLEAN` | `'S'`/`'N'`, `0`/`1` sin explicación |
| Datos flexibles | `JSON` o `JSONB` (capítulo 5) | Usarlo para lo que se filtra a diario |

### El dinero nunca va en coma flotante

Los tipos `FLOAT`, `REAL` y `DOUBLE PRECISION` guardan números en binario, y muchos decimales sencillos no existen en binario, igual que 1/3 no existe en decimal. El resultado es el error más clásico de la programación:

```
SELECT 0.1 + 0.2, 0.1 + 0.2 = 0.3;
```

SQLite devuelve `0.30000000000000004` y `0`: **0,1 + 0,2 no es igual a 0,3**. En un libro contable, esas diferencias se acumulan y un total no cuadra por un centavo sin que nadie sepa por qué. PostgreSQL muestra el contraste: con `double precision` pasa lo mismo, y con `numeric` el resultado es exactamente `0.3`.

`NUMERIC(8,2)` (sinónimo: `DECIMAL(8,2)`) significa «hasta 8 dígitos en total, 2 de ellos decimales» y guarda decimales **exactos**. En PostgreSQL, además, **redondea al declarado**: insertar 3,025 en una columna `numeric(8,2)` guarda 3,03, e insertar 1.234.567,89 falla con `numeric field overflow`. SQLite, en cambio, no tiene un decimal exacto: acepta `NUMERIC(8,2)` por compatibilidad, pero guarda el número como binario y no redondea. Un `UPDATE productos SET precio = precio * 1.10` deja el Capuchino en `3.0250000000000004`. Por eso los precios de Café Ejemplo son múltiplos de 0,25, que sí existen en binario, y las sumas del curso salen exactas en SQLite. Con un motor sin decimal exacto, la solución estándar es **guardar centavos como enteros** (275 en lugar de 2,75) y dividir solo al mostrar.

### Fechas y textos

Una fecha debe guardarse como fecha, no como texto, para poder restar, comparar y ordenar. PostgreSQL tiene tipos de fecha de verdad y rechaza la basura: insertar `'ayer por la tarde'` en una columna `timestamp` da `invalid input syntax for type timestamp`. SQLite no tiene tipo de fecha: guarda el texto que le des, y **acepta** `'ayer por la tarde'` sin quejarse. Su costumbre es guardar texto en formato ISO (`2026-03-31 15:10:31`), que se ordena bien como texto, y trae funciones (`date`, `strftime`) para trabajar con él. Si el esquema no impone el formato, lo debe imponer un `CHECK` o la aplicación.

`TIMESTAMP` guarda fecha y hora sin zona; `TIMESTAMPTZ` guarda un instante absoluto y lo muestra en la zona de quien consulta, útil si hay sucursales en varios países. Café Ejemplo está en una sola ciudad y usa el primero.

Para el texto, `TEXT` y `VARCHAR(n)` funcionan igual en PostgreSQL, salvo que `VARCHAR(5)` rechaza `'Capuchino'` con `value too long for type character varying(5)` (SQLite ignora el límite). Elige `VARCHAR(n)` solo si el límite es una regla del negocio, como un código de 3 letras.

### Modificar la estructura: `ALTER TABLE`

Los diseños cambian. `ALTER TABLE productos ADD COLUMN costo NUMERIC(8,2);` agrega una columna, y las filas existentes quedan con `NULL` en ella. `DROP TABLE productos;` la borra con todos sus datos y sin pedir confirmación: otra razón para los permisos de la sección 5. Cómo se aplican esos cambios en producción sin parar el servicio está en el [capítulo 14](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html); las migraciones que lanza el código son de [Backend y APIs](https://aaramirez.github.io/backend/09-persistencia.html).

### Práctica (en la terminal): Una base de datos es un solo archivo: crea `practica.db` y llénala

Vas a instalar la línea de comandos de SQLite, crear una base vacía con la tabla `productos` de este capítulo y meterle mil filas. Solo crea archivos nuevos en tu carpeta de práctica `bd`; no toca nada más.

```
# Windows (PowerShell)
winget install SQLite.SQLite

# macOS (ya viene instalado: solo comprueba la versión)
sqlite3 --version

# Linux
sudo apt install sqlite3
```

En Windows, cierra y vuelve a abrir la terminal después de instalar. Verifica que funciona y crea la base:

```
# Windows (PowerShell)
cd bd
sqlite3 --version
sqlite3 practica.db "CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL UNIQUE, precio NUMERIC(8,2) NOT NULL CHECK (precio > 0), activo BOOLEAN NOT NULL DEFAULT TRUE);"
Get-Item practica.db | Select-Object Name, Length

# macOS y Linux
cd bd
sqlite3 --version
sqlite3 practica.db "CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL UNIQUE, precio NUMERIC(8,2) NOT NULL CHECK (precio > 0), activo BOOLEAN NOT NULL DEFAULT TRUE);"
ls -l practica.db
```

Ahora inserta mil filas con una consulta recursiva del capítulo 5, mira el tamaño del archivo y haz que la base rechace dos filas:

```
# Windows (PowerShell)
sqlite3 practica.db "WITH RECURSIVE n(i) AS (SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 1000) INSERT INTO productos (nombre, precio) SELECT 'Producto ' || i, 1 + (i % 10) * 0.25 FROM n;"
sqlite3 practica.db "SELECT COUNT(*), MIN(precio), MAX(precio) FROM productos;"
Get-Item practica.db | Select-Object Name, Length
sqlite3 practica.db "INSERT INTO productos (nombre, precio) VALUES ('Gratis', -1);"
sqlite3 practica.db "INSERT INTO productos (nombre, precio) VALUES ('Producto 1', 2);"

# macOS y Linux
sqlite3 practica.db "WITH RECURSIVE n(i) AS (SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 1000) INSERT INTO productos (nombre, precio) SELECT 'Producto ' || i, 1 + (i % 10) * 0.25 FROM n;"
sqlite3 practica.db "SELECT COUNT(*), MIN(precio), MAX(precio) FROM productos;"
ls -l practica.db
sqlite3 practica.db "INSERT INTO productos (nombre, precio) VALUES ('Gratis', -1);"
sqlite3 practica.db "INSERT INTO productos (nombre, precio) VALUES ('Producto 1', 2);"
```

Si no puedes instalar `sqlite3`, el módulo `sqlite3` de Python crea la misma base. Esta línea reemplaza a la de `CREATE TABLE`, y las demás sentencias se pasan igual con `db.execute(...)` (guarda con `db.commit()`):

```
# Windows (PowerShell)
python -c "import sqlite3; db = sqlite3.connect('practica.db'); db.execute('CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL UNIQUE, precio NUMERIC(8,2) NOT NULL CHECK (precio > 0), activo BOOLEAN NOT NULL DEFAULT TRUE)'); db.commit()"

# macOS y Linux
python3 -c "import sqlite3; db = sqlite3.connect('practica.db'); db.execute('CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL UNIQUE, precio NUMERIC(8,2) NOT NULL CHECK (precio > 0), activo BOOLEAN NOT NULL DEFAULT TRUE)'); db.commit()"
```

**Qué observar:** que toda la base es **un solo archivo**, `practica.db`, que puedes copiar, enviar por correo o borrar: tablas, índices, restricciones y datos viven dentro. Vacía, con la tabla y el índice de la columna `UNIQUE`, ocupó 12.288 bytes en una prueba (tres páginas de 4.096); con mil filas, 65.536 (16 páginas). El tamaño crece de a páginas, no de a filas, y el tuyo puede variar un poco. La consulta debe dar `1000|1|3.25`. Las dos últimas sentencias no insertan nada y devuelven `CHECK constraint failed: precio > 0` y `UNIQUE constraint failed: productos.nombre`.

## Restricciones: `NOT NULL`, `UNIQUE`, `CHECK` y claves foráneas con `ON DELETE`

> **Imagínalo así.** Piensa en los guardias de un edificio. Uno revisa que nadie entre sin nombre (`NOT NULL`), otro que no haya dos personas con el mismo carné (`UNIQUE`), otro que se cumplan las reglas de la casa (`CHECK`) y otro que quien dice ir al piso 4 tenga a alguien esperándola allá (clave foránea). Los guardias están en el edificio, no en cada oficina: no importa por qué puerta entres. Esa es la idea de las **restricciones** (*constraints*): reglas del negocio que el propio esquema hace cumplir siempre.

Una **restricción** es una regla declarada en la tabla que el motor comprueba en cada `INSERT`, `UPDATE` y `DELETE`. Si una fila la viola, el motor rechaza **toda la sentencia** y no cambia nada. Café Ejemplo usa cinco:

- **`NOT NULL`**: la columna no puede quedar vacía. Un pedido sin sucursal no tiene sentido: `sucursal_id INTEGER NOT NULL`.
- **`PRIMARY KEY`**: identifica la fila; no se repite y no puede ser `NULL`. Puede ser de varias columnas: la de `detalle_pedido` es `(pedido_id, producto_id)`, así que un producto aparece una sola vez por pedido.
- **`UNIQUE`**: el valor no se repite, aunque no sea la clave primaria: `correo` en `clientes`.
- **`CHECK`**: una condición que debe ser verdadera: `precio_unitario > 0`, `cantidad > 0`, `puntos >= 0`, `estado IN ('pagado', 'anulado')`.
- **Clave foránea** (*foreign key*): el valor debe existir en otra tabla: `pedidos.cliente_id REFERENCES clientes (id)`. Un pedido no puede ser de un cliente que no existe. Ya conoces la idea del modelo relacional; aquí se declara.

*Diagrama: **Cada fila nueva pasa por las restricciones del esquema antes de entrar.** Un `INSERT INTO pedidos` baja por cuatro guardias. `NOT NULL`: un pedido sin sucursal. `CHECK`: `precio_unitario = -2.75`. `UNIQUE` y `PRIMARY KEY`: el correo de otro cliente o el pedido 1001 otra vez. `FOREIGN KEY`: `cliente_id = 999`. Si las pasa todas, la fila se guarda; si falla una sola, no se guarda nada.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html#06-diagrama-1))

Los mensajes de error dicen qué guardia detuvo la fila. Así lo dice SQLite en cuatro intentos reales sobre la base de Café Ejemplo (con `PRAGMA foreign_keys = ON`, que se explica abajo), y así lo dice PostgreSQL:

| Intento | SQLite | PostgreSQL |
|---|---|---|
| Pedido sin sucursal | `NOT NULL constraint failed: pedidos.sucursal_id` | `null value in column "sucursal_id" of relation "pedidos" violates not-null constraint` |
| Precio unitario de -2,75 | `CHECK constraint failed: precio_unitario > 0` | `new row for relation "detalle_pedido" violates check constraint "detalle_pedido_precio_unitario_check"` |
| Correo de otro cliente | `UNIQUE constraint failed: clientes.correo` | `duplicate key value violates unique constraint "clientes_correo_key"` |
| Pedido del cliente 999 | `FOREIGN KEY constraint failed` | `insert or update on table "pedidos" violates foreign key constraint "pedidos_cliente_id_fkey"` |

> **Laboratorio interactivo: Restricciones en acción: intenta insertar un pedido con precio negativo, sin cliente o duplicado y mira cuál restricción lo detiene**
>
> Elige un intento (o escribe el tuyo) y pulsa «Ejecutar»: el laboratorio marca la restricción que lo detuvo. Dos intentos sí funcionan: un pedido sin cliente (`cliente_id` admite `NULL`) y borrar al cliente 51. Prueba «borrar Los Cedros»: ¿qué tablas lo impiden?
>
> La línea marcada es la restricción que detuvo la sentencia. Fíjate en lo que sí pasa: un pedido sin cliente (venta de mostrador) y borrar a un cliente que nunca compró son legales. Para hacer ese intento dos veces tendrás que pulsar «Volver a empezar», porque el primero ya cambió la base.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html#06-lab-1

Fíjate en que un pedido sin cliente **sí** entra. No es un descuido: 982 de los 1.800 pedidos son ventas de mostrador, y `cliente_id` se declaró sin `NOT NULL` a propósito. Cada restricción es una decisión de negocio escrita en el esquema.

Una advertencia que ha costado muchos sustos: **SQLite no comprueba las claves foráneas a menos que se lo pidas**, por compatibilidad con bases antiguas. En cada conexión hay que ejecutar `PRAGMA foreign_keys = ON;` antes de hacer nada más; el laboratorio lo hace por ti, y la herramienta `sqlite3` y el módulo de Python, no. Sin la orden, SQLite borra al cliente 15 aunque tenga pedidos y deja pedidos huérfanos. PostgreSQL siempre las comprueba.

### Qué pasa al borrar: `ON DELETE`

Las claves foráneas, además de impedir un pedido de un cliente inexistente, deciden qué hacer cuando alguien **borra** al cliente que otras filas referencian. La cláusula `ON DELETE` elige entre tres respuestas:

- **`RESTRICT` o `NO ACTION`** (la de por omisión): rechazar el borrado mientras existan filas que dependan de la fila. Es lo que pasa hoy en Café Ejemplo: `DELETE FROM clientes WHERE id = 15` falla con `FOREIGN KEY constraint failed`, porque el cliente 15 tiene pedidos. Borrar al cliente 51, que nunca compró, funciona.
- **`CASCADE`**: borrar también las filas que dependen. Adecuada para lo que no tiene sentido sin su dueño: las líneas de un pedido sin pedido.
- **`SET NULL`**: dejar las filas, con la referencia en `NULL`. Adecuada si la fila hija vale por sí sola: el pedido de un cliente que pidió que lo borraran se queda como una venta de mostrador.

*Diagrama: **`DELETE FROM clientes WHERE id = 15` con tres acciones `ON DELETE`.** Un cliente con dos pedidos, antes y después. Con `RESTRICT` o `NO ACTION`, el borrado se rechaza. Con `CASCADE`, se borran el cliente y sus pedidos. Con `SET NULL`, se borra el cliente y los pedidos quedan con `cliente_id` vacío. Café Ejemplo usa la primera.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html#06-diagrama-2))

En el esquema se declara así, sobre una base de prueba de tres tablas:

```
CREATE TABLE pedidos (
  id          INTEGER PRIMARY KEY,
  cliente_id  INTEGER REFERENCES clientes (id) ON DELETE SET NULL);

CREATE TABLE lineas (
  pedido_id  INTEGER NOT NULL REFERENCES pedidos (id) ON DELETE CASCADE,
  producto   TEXT NOT NULL,
  PRIMARY KEY (pedido_id, producto));
```

En una base de práctica pequeña (un cliente 15 con dos pedidos inventados, 2001 y 2002; en Café Ejemplo el cliente 15 tiene 44), `DELETE FROM clientes WHERE id = 15` dejó los dos pedidos con `cliente_id` en `NULL`; y borrar después el pedido 2001 se llevó consigo sus líneas. Un `CASCADE` mal puesto puede llevarse, de golpe, la historia de compras de un cliente. Muchas empresas prefieren marcar la fila como inactiva (el `activo = FALSE` de la Quiche); cuánto se conservan los datos y cuándo se borran de verdad está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html).

La regla que resume esta sección: **lo que vive en el esquema se cumple siempre; lo que vive solo en la aplicación, a veces.** Una aplicación puede validar que el precio no sea negativo, pero hay otra aplicación, un script de carga, una persona con acceso directo: el esquema es el único guardia en todas las puertas.

## Insertar, actualizar y borrar, y el `UPDATE` sin `WHERE` que todos temen

### `INSERT`: agregar filas

```
INSERT INTO clientes (id, nombre, correo, barrio, alta)
VALUES (61, 'Cliente de prueba', 'prueba@correo.example', 'Centro', '2026-04-01');
```

Se nombran las columnas, y las que se omiten toman su valor por omisión (`puntos` vale 0 y `telefono` queda en `NULL`). Se pueden insertar varias filas con un solo `VALUES` o copiar el resultado de una consulta con `INSERT ... SELECT`, como hizo la práctica de arriba con sus mil filas.

### `UPDATE`: cambiar filas

```
UPDATE productos SET precio = 3.00 WHERE id = 3;
```

Con una sentencia de esta forma, el 1 de marzo el Capuchino pasó de 2,50 a 2,75. Los pedidos anteriores conservan su 2,50 en `detalle_pedido.precio_unitario`, que es la razón de que el precio de un pedido se guarde en el pedido y no se lea del catálogo. `SET` puede llevar varias columnas, y el valor puede ser una expresión que use la propia fila: `SET existencias = existencias - 1`.

### `DELETE`: quitar filas

```
DELETE FROM clientes WHERE id = 51;
```

Borra al cliente 51, que nunca compró. Todo borrado es definitivo: no hay papelera, y antes conviene preguntarse si basta con marcar la fila como inactiva.

### El `UPDATE` sin `WHERE`

Dos de las sentencias que más daño han hecho se escriben igual de fácil que las inofensivas: `UPDATE` y `DELETE` **sin `WHERE`**. Se aplican a **todas las filas**.

```
UPDATE productos SET precio = precio * 1.10;
```

Alguien quiso subir un 10 % el Capuchino, olvidó el `WHERE id = 3` y el motor, obediente, subió los 21 productos. No avisó de nada: solo respondió «21 filas cambiadas», un número que alarma a quien esperaba ver «1». Los hábitos que lo evitan:

1. **Escribe primero el `WHERE`.** Empieza por `SELECT * FROM productos WHERE id = 3;`, mira qué filas se afectarían y recién entonces cambia `SELECT *` por `UPDATE ... SET`.
2. **Mira el número de filas.** Si esperabas una y el motor dice 21, algo salió mal.
3. **Usa una transacción** (*transaction*): `BEGIN;` abre un espacio de prueba, y `ROLLBACK;` deshace todo lo hecho desde entonces; `COMMIT;` lo confirma. Se hace el cambio, se revisa y solo entonces se confirma; el [capítulo 11](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) explica cómo lo garantiza el motor.
4. **Trabaja con un rol sin permisos de más** (sección 5) y confirma en producción solo lo que ya probaste en una copia.

Algunos clientes ayudan (el de MySQL tiene un modo `--safe-updates` que se niega a ejecutar un `UPDATE` o `DELETE` sin `WHERE` sobre una clave), pero PostgreSQL y SQLite no: el hábito es tuyo. El laboratorio de la sección 6 muestra la escena con un `UPDATE` sin `WHERE` y su `ROLLBACK`. Un detalle cómodo: `RETURNING` (PostgreSQL y SQLite desde la 3.35) devuelve las filas tocadas, como en `UPDATE productos SET precio = 3.00 WHERE id = 3 RETURNING id, nombre, precio;`.

## `INSERT ... ON CONFLICT` y `MERGE`

Una situación de todos los días: llega mercancía a una sucursal. Si el producto ya está en el inventario de esa sucursal, hay que **sumar** las unidades; si no está, hay que **crear** la fila. Hecho a mano, serían dos pasos: preguntar si existe (`SELECT`) y luego insertar o actualizar según la respuesta. Pero entre el `SELECT` y el `INSERT` otra persona puede crear la fila, y el segundo paso fallará (o, peor, saldrán dos filas). El motor puede hacerlo todo de una vez.

> **Imagínalo así.** Llega una caja de pasteles al almacén. Si en la estantería ya hay una pila de ese pastel, la añades a la pila; si no, abres un hueco nuevo. Mira y actúa en un solo movimiento. Eso es un *upsert* (de *update* e *insert*).

La forma estándar de PostgreSQL y de SQLite (3.24 en adelante) es `INSERT ... ON CONFLICT`. El **conflicto** es la violación de una restricción de unicidad: aquí, la clave primaria `(sucursal_id, producto_id)` de `inventario`.

```
INSERT INTO inventario (sucursal_id, producto_id, existencias)
VALUES (3, 14, 10)
ON CONFLICT (sucursal_id, producto_id)
DO UPDATE SET existencias = inventario.existencias + excluded.existencias;
```

Llegan 10 pasteles de zanahoria (producto 14) a Mirador (sucursal 3). La fila ya existe, con 1 existencia: hay un conflicto, y `DO UPDATE` la actualiza a 1 + 10 = **11**. `excluded` es la fila que se quiso insertar. Si la clave no existiera, la fila simplemente se inserta. En la base de práctica no hay un caso real (Los Cedros ya tiene filas para los productos 13 a 20), así que es hipotético: `VALUES (6, 22, 5)`, un Muffin de arándanos dado de alta antes. Y si solo se quiere ignorar a los repetidos, `ON CONFLICT DO NOTHING` descarta la fila nueva sin error (con la fila nueva `(3, 14, 99)`, las existencias siguen en 11).

*Diagrama: **`INSERT ... ON CONFLICT`: una sola sentencia que decide entre insertar y actualizar.** Llega la fila `(3, 14, 10)`. Si la clave no existe, se inserta. Si existe, hay un conflicto: `DO UPDATE` suma (1 + 10 = 11) o `DO NOTHING` descarta la fila nueva.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html#06-diagrama-3))

Para tareas más grandes, el estándar SQL tiene `MERGE`: se compara una tabla fuente (por ejemplo, el resumen de entregas del día) con el destino, y se decide fila por fila qué hacer. PostgreSQL lo incluye desde su versión 15 (Oracle y SQL Server lo tienen hace años); SQLite no lo tiene, y ahí se usa `ON CONFLICT`.

```
MERGE INTO inventario i
USING entregas e
  ON i.sucursal_id = e.sucursal_id AND i.producto_id = e.producto_id
WHEN MATCHED THEN
  UPDATE SET existencias = i.existencias + e.cantidad
WHEN NOT MATCHED THEN
  INSERT (sucursal_id, producto_id, existencias)
  VALUES (e.sucursal_id, e.producto_id, e.cantidad);
```

Sobre la base original (sin el `ON CONFLICT` anterior), con una tabla temporal `entregas` de (3, 14, 6), (3, 15, 4), (6, 14, 12) y (6, 22, 8), el `MERGE` actualizó tres filas existentes (Mirador pasó de 1 a 7 pasteles de zanahoria; Los Cedros, de 0 a 12) y creó una (8 muffins hipotéticos). `MERGE` también puede borrar. Bajo concurrencia, dos sesiones que insertan la misma clave a la vez pueden dar un error de unicidad incluso con `MERGE` ([capítulo 12](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html)); para una sola fila, `ON CONFLICT` es más simple.

## Usuarios, roles y permisos con `GRANT` y `REVOKE`

Una base con una sola contraseña que todos conocen es una casa con una sola llave. La cajera no debería ver los salarios, la contadora no debería poder borrar pedidos y el analista no necesita modificar nada. El principio es el del **mínimo privilegio** (*least privilege*): cada persona y cada programa reciben solo los permisos que su trabajo exige.

> **Imagínalo así.** En un edificio hay llaves distintas: la de la puerta principal, la del archivo, la de la caja fuerte. Nadie reparte la llave maestra; se reparten **llaveros por puesto**, y al cambiar de puesto se cambia el llavero. En una base de datos, el llavero es un **rol** (*role*) y cada llave es un **privilegio** (*privilege*): `SELECT`, `INSERT`, `UPDATE`, `DELETE`, entre otros.

En PostgreSQL, usuarios y grupos son **roles**: uno con `LOGIN` es una persona o un programa que puede conectarse; uno sin `LOGIN` es un grupo de permisos. Se dan permisos con `GRANT` a los roles, y las personas entran a los roles:

```
CREATE ROLE analista;
GRANT SELECT ON sucursales, productos, pedidos, detalle_pedido TO analista;

CREATE VIEW empleados_publico AS
  SELECT id, nombre, cargo, sucursal_id, jefe_id, ingreso FROM empleados;
GRANT SELECT ON empleados_publico TO analista;

CREATE ROLE ana LOGIN;
GRANT analista TO ana;
```

El analista lee ventas y productos, y el directorio de empleados **a través de la vista** que no trae el salario (la vista del capítulo 5, ahora con una razón de seguridad), pero no la tabla `empleados`. Para probarlo se asume el rol con `SET ROLE analista;`:

```
SELECT nombre, salario FROM empleados LIMIT 2;
-- ERROR: permission denied for table empleados

SELECT id, nombre, cargo FROM empleados_publico ORDER BY id LIMIT 2;
-- (1, Teresa Ibarra, Directora general) y (2, Javier Duarte, Jefe de operaciones)

UPDATE productos SET precio = 1 WHERE id = 3;
-- ERROR: permission denied for table productos
```

`REVOKE` quita lo dado: tras `REVOKE SELECT ON pedidos FROM analista;`, `SELECT COUNT(*) FROM pedidos` también da `permission denied`. Los permisos pueden ser tan finos como una columna: `GRANT SELECT (id, nombre, cargo) ON empleados TO analista;` permite esas tres columnas, y pedir `salario` sigue dando error; `GRANT UPDATE (precio, activo) ON productos TO gerencia;` deja que la gerencia cambie el precio y la disponibilidad, pero no el nombre.

*Diagrama: **Los permisos se dan a roles; las personas entran a los roles.** Tres roles (`analista`, `caja`, `gerencia`) y cinco objetos. El analista solo lee y no entra a `empleados`. Caja inserta pedidos y detalle, y solo lee productos. Gerencia lee todo y actualiza precio y activo. `GRANT analista TO ana` hace que Ana herede los permisos del rol.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html#06-diagrama-4))

PostgreSQL tiene además **seguridad por fila** (*row-level security*, `CREATE POLICY`): por ejemplo, que el gerente de Mirador solo vea los pedidos de su sucursal. SQLite **no tiene usuarios ni permisos**: la base es un archivo, y quien pueda abrirlo puede cambiarlo todo; la protección es la del sistema operativo y la de la aplicación. La autenticación y el cifrado son de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html), y las obligaciones legales sobre datos personales (salarios, correos, teléfonos), de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). La regla práctica: **da permisos a roles, no a personas; empieza sin ninguno y agrega los necesarios; revisa quién tiene qué.**

## Procedimientos almacenados y disparadores: cuándo ayudan y cuándo esconden lógica

Un **procedimiento almacenado** (*stored procedure*) es un programa guardado dentro de la base, con nombre, que se invoca con `CALL`. Un **disparador** (*trigger*) es un programa que el motor ejecuta **solo**, cuando ocurre un evento en una tabla (`INSERT`, `UPDATE` o `DELETE`). Ambos viven con los datos, y se escriben en el lenguaje procedural del motor (PL/pgSQL, *Procedural Language/PostgreSQL*, en PostgreSQL; SQLite no tiene procedimientos, y sus disparadores usan SQL simple).

> **Imagínalo así.** Un procedimiento es una receta de la casa con nombre («anular pedido»): el cocinero no la reinventa, la invoca. Un disparador es un sensor en la puerta: suena el timbre cada vez que alguien la abre, sin que nadie lo pulse. Es útil si siempre debe sonar; es peligroso si, tres años después, nadie recuerda por qué suena.

Un procedimiento que anula un pedido pagado, en PostgreSQL:

```
CREATE PROCEDURE anular_pedido(p_pedido integer)
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE pedidos SET estado = 'anulado' WHERE id = p_pedido AND estado = 'pagado';
  IF NOT FOUND THEN
    RAISE EXCEPTION 'El pedido % no existe o ya está anulado', p_pedido;
  END IF;
END;
$$;

CALL anular_pedido(1001);
```

El primer `CALL` deja el pedido 1001 en `anulado`; el segundo falla con `El pedido 1001 no existe o ya está anulado`. La regla vive en un solo lugar, sea cual sea la aplicación que llame.

### El disparador de auditoría

El caso en que los disparadores brillan es la **auditoría** (*audit trail*): dejar rastro de quién cambió qué. Queremos que cada cambio de precio quede registrado. La tabla de historial y, en SQLite, el disparador:

```
CREATE TABLE historial_precios (
  producto_id      INTEGER NOT NULL REFERENCES productos (id),
  precio_anterior  NUMERIC(8,2) NOT NULL,
  precio_nuevo     NUMERIC(8,2) NOT NULL,
  cambiado_en      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP);

CREATE TRIGGER trg_historial_precios
AFTER UPDATE OF precio ON productos
FOR EACH ROW WHEN OLD.precio <> NEW.precio
BEGIN
  INSERT INTO historial_precios (producto_id, precio_anterior, precio_nuevo)
  VALUES (OLD.id, OLD.precio, NEW.precio);
END;
```

`OLD` es la fila antes del cambio y `NEW`, la fila después. `AFTER UPDATE OF precio` dice «después de que cambie la columna precio»; `FOR EACH ROW`, que se dispara una vez por cada fila tocada; y `WHEN`, que no se dispara si el precio quedó igual. En PostgreSQL el disparador necesita una función aparte:

```
CREATE FUNCTION registrar_cambio_precio() RETURNS trigger AS $$
BEGIN
  INSERT INTO historial_precios (producto_id, precio_anterior, precio_nuevo)
  VALUES (OLD.id, OLD.precio, NEW.precio);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_historial_precios
AFTER UPDATE OF precio ON productos
FOR EACH ROW WHEN (OLD.precio IS DISTINCT FROM NEW.precio)
EXECUTE FUNCTION registrar_cambio_precio();
```

Con `UPDATE productos SET precio = 3.00 WHERE id = 3;`, el historial recibe la fila `(3, 2.75, 3.00)` sin que nadie lo pida. Repetir el mismo `UPDATE` (precio igual) no agrega nada, por el `WHEN`.

*Diagrama: **Un disparador escribe la auditoría sin que nadie se lo pida.** ① La gerente ejecuta el `UPDATE`. ② La tabla cambia el Capuchino de 2,75 a 3,00. ③ El motor activa el disparador con la fila vieja y la nueva. ④ El disparador inserta `(3, 2.75, 3.00, ahora)` en el historial. ⑤ Los dos cambios se confirman juntos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html#06-diagrama-5))

> **Laboratorio interactivo: Disparador de auditoría: cambia un precio y mira la fila que se escribe sola en la tabla de historial**
>
> Prepara la base, elige un producto y cambia su precio: aparece una fila en el historial. Prueba el mismo precio, uno negativo, el `UPDATE` sin `WHERE` (21 filas) y el mismo cambio dentro de `BEGIN … ROLLBACK`. Por último, apaga el disparador: el cambio queda sin auditar.
>
> Cambia el precio de un producto y mira la fila que aparece sola en el historial. Prueba el mismo precio (el disparador se calla), un precio negativo (lo detiene el CHECK de la tabla), el UPDATE sin WHERE (una fila de historial por cada producto) y el ROLLBACK (el historial también se deshace). Si apagas el disparador, los cambios dejan de auditarse sin ningún aviso.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html#06-lab-2

### Cuándo ayudan y cuándo esconden lógica

El disparador de auditoría tiene tres virtudes: **no se puede olvidar** (ninguna aplicación, script ni persona puede cambiar un precio sin dejar rastro), **vive junto a los datos** y **es atómico**: forma parte de la transacción del cambio. Es la regla del capítulo aplicada. Los procedimientos aportan lo mismo para las operaciones delicadas: una sola implementación, con sus validaciones.

Pero la misma capacidad de actuar sin que nadie lo vea es su riesgo:

- **Lógica invisible.** Quien lee `UPDATE productos SET precio = 3.00` no sabe que también se escribe un historial. Con varios disparadores encadenados, nadie puede razonar sobre lo que pasa y depurar se vuelve arqueología.
- **Costo escondido.** El `UPDATE` sin `WHERE` de arriba escribió 21 filas en el historial; una carga masiva de un millón de filas dispara un millón de veces el disparador.
- **Portabilidad y pruebas.** Cada motor tiene su sintaxis, el código vive en la base y no en el repositorio de la aplicación, y las revisiones suelen olvidarlo. Quien «restaura solo las tablas» pierde la lógica.
- **Se pueden apagar sin avisar**, como muestra el laboratorio: quien cargue datos con los disparadores deshabilitados deja un hueco que nada señala.

La regla práctica: **usa disparadores y procedimientos para lo que debe cumplirse siempre y es pequeño y sin sorpresas (auditoría, marcas de «modificado el», invariantes entre tablas); deja en la aplicación los flujos del negocio** (enviar un correo, cobrar, decidir un descuento), que cambian a menudo, se prueban en el código y no deben depender de que un evento de la base ocurra. Y documenta los que dejes.

## Consultas con parámetros frente a texto concatenado (la inyección SQL como ataque está en Seguridad informática)

Hay una forma de construir una consulta que parece natural y es peligrosísima: **pegar el texto que escribió el usuario dentro de la sentencia**.

> **Imagínalo así.** En un restaurante, el mesero lleva una comanda con espacios en blanco: «plato: ____, sin: ____». Lo que el cliente dicta se escribe en los espacios y nada más: si dice «sin cebolla y regala la caja registradora», se lee como una extraña petición de plato, no como una orden al cajero. Una consulta con parámetros es esa comanda; el texto concatenado equivale a copiar lo que dicta el cliente directo al sistema de la cocina, y que se ejecute lo que diga.

Una aplicación pide el nombre de un cliente y busca. La versión ingenua arma el texto:

```
sql = f"SELECT id, nombre FROM clientes WHERE nombre = '{nombre}'"
```

Con `nombre = "Simón Ríos"` todo bien. Pero si alguien escribe `x' OR '1'='1`, la sentencia queda `... WHERE nombre = 'x' OR '1'='1'`, y como `'1'='1'` es siempre verdadero, devuelve a **los 60 clientes**. Con `x' UNION SELECT id, nombre FROM empleados WHERE '1'='1`, devolvería, mezclados, los 21 empleados. El texto que debía ser un dato cambió la estructura de la consulta: eso es una **inyección SQL** (*SQL injection*), de las vulnerabilidades más viejas y más explotadas. Y aun sin mala intención, un nombre como `O'Brien` rompe la consulta con `syntax error`, porque el apóstrofo cierra el texto antes de tiempo.

La solución es separar la sentencia de los datos. Una **consulta con parámetros** (*parameterized query*, o *prepared statement*, sentencia preparada) lleva un marcador donde va cada valor, y los valores viajan por otro canal:

```
db.execute("SELECT id, nombre FROM clientes WHERE nombre = ?", (nombre,))
```

El motor analiza la sentencia **antes** de ver los datos y después compara la columna con el valor tal cual, apóstrofos incluidos. Con `x' OR '1'='1` devuelve 0 filas (nadie se llama así) y con `O'Brien`, 0 filas sin error: no hay que «escapar» comillas a mano.

*Diagrama: **Con parámetros, lo que escribe el usuario es un dato, nunca una instrucción.** Arriba, con texto concatenado, el motor recibe un solo texto y con `x' OR '1'='1` devuelve los 60 clientes. Abajo, la sentencia viaja con un marcador `?` por un canal y el valor por otro: 0 filas.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html#06-diagrama-6))

PostgreSQL ofrece lo mismo en SQL con `PREPARE` y `EXECUTE`: tras `PREPARE cliente_por_nombre (text) AS SELECT id, nombre, barrio FROM clientes WHERE nombre = $1;`, `EXECUTE cliente_por_nombre('Simón Ríos');` devuelve el cliente 2, y con `x' OR '1'='1` no devuelve nada. En las bibliotecas el marcador cambia (`?`, `%s`, `$1`, `:nombre`) pero la idea es la misma, y todo ORM (*Object-Relational Mapping*, mapeo objeto-relacional) serio la usa por debajo ([Backend y APIs](https://aaramirez.github.io/backend/09-persistencia.html)). Dos límites: los parámetros reemplazan **valores**, no nombres de tablas ni de columnas (esos se validan contra una lista fija), y no sustituyen a los permisos: una cuenta que solo puede leer limita el daño aunque algo se escape. Cómo se explota y se detecta la inyección es tema de Seguridad informática.

### Práctica (en la terminal): Inyecta texto en una consulta de tu base, y deténlo con un parámetro

Vas a correr, sobre tu `cafeteria.db`, la misma búsqueda armada con texto y con parámetro, con cuatro entradas. Solo hace `SELECT` sobre tu copia local. Guarda este programa como `parametros.py` dentro de `bd`.

```
import sqlite3

db = sqlite3.connect("cafeteria.db")

def buscar_mal(nombre):
    sql = f"SELECT id, nombre FROM clientes WHERE nombre = '{nombre}'"
    return db.execute(sql).fetchall()

def buscar_bien(nombre):
    return db.execute("SELECT id, nombre FROM clientes WHERE nombre = ?", (nombre,)).fetchall()

entradas = ["Simón Ríos", "x' OR '1'='1", "O'Brien",
            "x' UNION SELECT id, nombre FROM empleados WHERE '1'='1"]
for entrada in entradas:
    print("Entrada:", entrada)
    try:
        print("  concatenado:", len(buscar_mal(entrada)), "filas")
    except sqlite3.Error as e:
        print("  concatenado: ERROR,", e)
    print("  con parámetro:", len(buscar_bien(entrada)), "filas")
```

```
# Windows (PowerShell)
cd bd
python parametros.py

# macOS y Linux
cd bd
python3 parametros.py
```

**Qué observar:** con «Simón Ríos», las dos versiones devuelven 1 fila. Con `x' OR '1'='1`, la concatenada devuelve 60 filas (toda la tabla de clientes) y la de parámetro 0. Con `O'Brien`, la concatenada falla con `near "Brien": syntax error` y la de parámetro devuelve 0 filas sin queja. Con el `UNION`, la concatenada devuelve 21 filas, que son los empleados, de una tabla que la búsqueda ni siquiera debía tocar; con parámetro, 0. Cambia la entrada por otras (un nombre real, uno con comillas dobles) y compara.

> **Un caso real.** En una cadena de cafeterías de la región, la aplicación del gerente tenía un cuadro de búsqueda de clientes. Un día, un cliente con un apóstrofo en el apellido no apareció en los reportes: la consulta, armada con texto, fallaba en silencio. Al corregirlo, el equipo encontró otras búsquedas armadas igual y las pasó a parámetros; además movió el cambio de precios a un único procedimiento y agregó un disparador de auditoría. Meses después, una discrepancia en el costo de un producto se resolvió en minutos: el historial mostraba quién lo cambió, cuándo y de cuánto a cuánto.

## La idea clave

`CREATE TABLE` define la estructura con **tipos** a propósito: dinero en decimal exacto (`NUMERIC`) o en centavos enteros, nunca en coma flotante (0,1 + 0,2 no es 0,3), y fechas como fechas. Las **restricciones** (`NOT NULL`, `PRIMARY KEY`, `UNIQUE`, `CHECK` y claves foráneas con `ON DELETE`) hacen cumplir las reglas del negocio en toda puerta de entrada, y rechazan la sentencia entera si una fila las viola. `INSERT`, `UPDATE` y `DELETE` cambian los datos, y sin `WHERE` actúan sobre todas las filas: escribe primero el `WHERE`, mira cuántas filas dice el motor y usa una transacción. `INSERT ... ON CONFLICT` (y `MERGE`) deciden entre insertar y actualizar en una sola sentencia. Los **roles** reparten permisos con `GRANT` y `REVOKE` bajo el principio del mínimo privilegio. Los **disparadores** y **procedimientos** valen para lo pequeño y obligatorio, como la auditoría, y esconden lógica cuando se les carga el negocio. Y las **consultas con parámetros** separan los datos de la instrucción, la única defensa sólida contra la inyección SQL. Las reglas del negocio que viven en el esquema se cumplen siempre; las que viven solo en la aplicación, a veces.

## Pruébate

### Pruébate

- **¿Por qué no se guarda el dinero en una columna `FLOAT` o `REAL`?**
  Respuesta: Porque esos tipos son binarios y muchos decimales sencillos no existen en binario: `0.1 + 0.2` da `0.30000000000000004` y no es igual a `0.3`. Los errores se acumulan y los totales no cuadran. Se usa `NUMERIC(8,2)` (decimal exacto) o enteros en centavos.
- **¿Qué hace el motor si una sola fila de un `INSERT` de mil filas viola un `CHECK`?**
  Respuesta: Rechaza toda la sentencia: no se inserta ninguna de las mil.
- **En la base de Café Ejemplo, ¿por qué falla `DELETE FROM clientes WHERE id = 15` y no `DELETE FROM clientes WHERE id = 51`?**
  Respuesta: Porque el cliente 15 tiene pedidos que lo referencian y la clave foránea usa la acción por omisión, `NO ACTION`/`RESTRICT`, que rechaza el borrado. El cliente 51 nunca compró, así que ninguna fila depende de él.
- **Alguien ejecuta `UPDATE productos SET precio = precio * 1.10;` queriendo subir solo el Capuchino. ¿Qué pasó y cómo se evita?**
  Respuesta: Sin `WHERE`, la sentencia cambió las 21 filas. Se evita escribiendo primero el `WHERE` (empezando con un `SELECT`), mirando cuántas filas dice el motor, y haciendo el cambio dentro de una transacción para poder usar `ROLLBACK`.
- **¿Por qué una consulta con parámetros detiene la inyección SQL, y qué no puede parametrizar?**
  Respuesta: Porque la sentencia se analiza antes de ver los datos y el valor se trata siempre como un dato, aunque contenga comillas o palabras como `OR`. Los parámetros solo reemplazan valores, no nombres de tablas o columnas; esos se validan contra una lista fija.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son `GENERATED ALWAYS AS IDENTITY`, `SERIAL` y `AUTOINCREMENT`, y en qué se diferencian al generar claves automáticas?
   Pista: busca «PostgreSQL identity column vs serial» y «SQLite AUTOINCREMENT».
2. ¿Qué es la afinidad de tipos (*type affinity*) de SQLite y por qué permite guardar texto en una columna `INTEGER`?
   Pista: busca «SQLite datatypes type affinity STRICT tables».
3. ¿Qué son las restricciones `DEFERRABLE` y para qué sirve posponer una clave foránea hasta el `COMMIT`?
   Pista: busca «PostgreSQL DEFERRABLE INITIALLY DEFERRED foreign key».
4. En una política de seguridad por fila, ¿qué diferencia hay entre `USING` y `WITH CHECK`, y cómo se define una política distinta para cada rol?
   Pista: busca «PostgreSQL row level security USING WITH CHECK policy TO role».
5. ¿Qué es una restricción de exclusión (`EXCLUDE`) y qué problema resuelve que `UNIQUE` no resuelve, como dos reservas de la misma mesa que se traslapan?
   Pista: busca «PostgreSQL exclusion constraint tsrange».

## Para saber más

### Para saber más

- [PostgreSQL: restricciones](https://www.postgresql.org/docs/current/ddl-constraints.html) · CHECK, UNIQUE, claves foráneas y ON DELETE con ejemplos, en inglés
- [SQLite: tipos de datos](https://www.sqlite.org/datatype3.html) · por qué SQLite es flexible con los tipos y cómo funciona la afinidad, en inglés
- [SQLite: claves foráneas](https://www.sqlite.org/foreignkeys.html) · incluye el PRAGMA foreign_keys y las acciones ON DELETE, en inglés
- [PostgreSQL: GRANT](https://www.postgresql.org/docs/current/sql-grant.html) · todos los privilegios y cómo se dan a roles, en inglés
- [OWASP: guía de consultas con parámetros](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html) · la defensa contra la inyección SQL en varios lenguajes, en inglés

---

# Modelar con entidades y relaciones

*Antes de escribir un solo `CREATE TABLE` hay que saber qué hay en el negocio y cómo se conecta. El diagrama entidad-relación es la herramienta para esa conversación: se dibuja con el gerente y con la contadora, no con el motor, y después se traduce a tablas con unas pocas reglas mecánicas. Este capítulo recorre una entrevista en la cafetería, los ingredientes del diagrama, las cardinalidades, las dos notaciones que usa la industria y las reglas que convierten cada figura en tablas, claves foráneas y la tabla intermedia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Escuchar al negocio: los sustantivos y los verbos de la cafetería

Hasta ahora el curso consultó con SQL (*Structured Query Language*, lenguaje de consulta estructurado) una base que ya estaba hecha. Aquí se hace al revés: se parte de una conversación y se llega a las tablas. El error más caro de un proyecto de datos no es una consulta lenta, es un esquema (*schema*, la estructura de tablas y columnas) que no refleja cómo funciona el negocio, porque corregirlo después obliga a mover datos que ya están en uso.

> **Imagínalo así.** Un arquitecto no empieza por los ladrillos: empieza por un plano que le pueda enseñar al dueño. En el plano, el dueño ve que la cocina da al comedor y que el baño no queda junto a la puerta, y puede decir «eso está mal» sin saber construir. El diagrama entidad-relación es ese plano: lo entiende quien conoce el negocio y lo traduce a tablas quien conoce el motor.

Imagina a la analista entrevistando al gerente de la cadena. Esto es lo que cuenta, tal cual lo diría cualquiera:

> «Tenemos varias **sucursales**, cada una en un **barrio**. En cada sucursal trabajan **empleados**: baristas, cajeros y un gerente. Cada empleado responde a un **jefe**. Los **clientes** se registran con su correo y acumulan **puntos**. Un **pedido** lo **atiende** un empleado en una sucursal, y lo **hace** un cliente registrado o nadie (venta de mostrador). Un pedido **incluye** varios **productos**, cada uno con su cantidad y el precio de ese día. Cada producto **pertenece** a una **categoría**, y las categorías se agrupan dentro de otras: Café dentro de Bebidas calientes, y esta dentro de Bebidas. Cada sucursal **cuenta** sus existencias de pasteles y salados.»

El método más simple es leer el texto con dos lápices. Los **sustantivos** son candidatos a **entidades** (las cosas de las que se guardan datos) o a **atributos** (los datos de esas cosas). Los **verbos** son candidatos a **relaciones** (cómo se conectan las entidades). Los adjetivos y los números suelen ser atributos o restricciones: «cada empleado responde a *un* jefe» ya dice cuántos.

*Diagrama: **De la entrevista al esquema.** A la izquierda, tres frases del gerente con los sustantivos subrayados en un color y los verbos en otro. A la derecha, lo que cada una produce: «Un pedido lo atiende un empleado en una sucursal» da las entidades pedido, empleado y sucursal y las relaciones «atiende» y «se toma en»; «incluye varios productos, cada uno con su cantidad» da la relación pedido–producto con el atributo cantidad; «las categorías se agrupan dentro de otras» da una relación de la entidad categoría consigo misma.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html#07-diagrama-1))

Hay tres trampas en esta lectura. La primera: no todo sustantivo es una entidad. «Barrio» podría ser una entidad (con su población, su zona) o un simple dato de la sucursal. La prueba: si solo hace falta guardar su nombre, es un atributo; si tiene datos propios o se conecta con varias cosas, es una entidad. En la base de Café Ejemplo, `barrio` es un atributo de `sucursales` y de `clientes`, y eso es una decisión de diseño, no una verdad. La segunda: «precio» aparece dos veces, como dato del producto y como dato de cada línea del pedido. Son hechos distintos (el precio de lista de hoy y el precio que se cobró aquel día), y el capítulo 8 usará esa diferencia. La tercera: el negocio habla con sinónimos («orden», «venta», «comanda» para lo mismo): hay que acordar un nombre por concepto, igual que en el glosario del cliente.

Esta conversación no es un trámite. Un diagrama que el gerente pueda leer es la mejor defensa contra el «eso no era lo que pedí» seis meses después.

## Entidades, atributos y relaciones

El **modelo entidad-relación** (*entity-relationship model*, ER) lo propuso Peter Chen en 1976, en el artículo «The Entity-Relationship Model: Toward a Unified View of Data». Su idea fue que el mundo se puede describir con solo tres ingredientes.

- Una **entidad** (*entity*) es algo identificable de lo que el negocio guarda datos: un cliente, un producto, una sucursal. Lo que se dibuja es el **conjunto de entidades** (*entity set*): «cliente» como tipo, no un cliente concreto. En la base, cada conjunto acaba siendo una tabla y cada entidad concreta, una fila.
- Un **atributo** (*attribute*) es una propiedad de la entidad: el correo del cliente, el precio del producto. Cada atributo toma valores de un dominio (texto, fecha, número), como se vio en el capítulo 2.
- Una **relación** (*relationship*) conecta entidades: «el cliente *hace* un pedido». También puede tener atributos propios: en «el pedido *incluye* el producto», la cantidad no es del pedido ni del producto, es de la pareja.

Los atributos vienen en varias clases, y conviene reconocerlas porque cada una se traduce distinto:

- **Atributo clave** (*key attribute*): identifica a la entidad. Se subraya en el diagrama. En `clientes` es `id`, que será su clave primaria (*primary key*, la columna que identifica cada fila).
- **Atributo compuesto** (*composite attribute*): se divide en partes con sentido. Una dirección son calle, número y barrio. Se traduce a varias columnas.
- **Atributo derivado** (*derived attribute*): se puede calcular a partir de otros. La edad de un cliente se deriva de su fecha de nacimiento; los `puntos` de fidelidad de la base se derivan de lo que gastó el cliente. Se dibuja con línea punteada, y el capítulo 8 vuelve sobre el riesgo de guardarlos.
- **Atributo multivaluado** (*multivalued attribute*): una entidad puede tener varios valores a la vez, como los teléfonos de un cliente. Se dibuja con doble óvalo y se resuelve con una tabla aparte (sección 5).

*Diagrama: **Los ingredientes de un diagrama de Chen.** Un rectángulo «Cliente» con óvalos alrededor: `id` subrayado (clave), `nombre`, `correo`, `puntos` con línea punteada (derivado) y `teléfono` con doble contorno (multivaluado). Un óvalo compuesto «dirección» con sus tres partes. A la derecha, un rombo «hace» que une Cliente con Pedido, con su fecha como atributo de Pedido. Una leyenda explica cada símbolo.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html#07-diagrama-2))

Un detalle de método: las entidades se nombran en singular y los atributos no se repiten. Si dos entidades parecen tener los mismos atributos (`direccion` en `clientes` y en `sucursales`), no es un error, pero si además el negocio las trata igual, quizá son la misma entidad con dos papeles.

## Cardinalidad y participación: uno a uno, uno a muchos y muchos a muchos

La **cardinalidad** (*cardinality ratio*) de una relación dice con cuántas entidades de un lado se puede conectar una del otro. Hay tres casos, y con un ejemplo de la cafetería se entienden todos:

- **Uno a uno** (1:1): cada sucursal tiene un solo gerente y cada gerente dirige una sola sucursal. Es raro, y suele indicar que dos entidades podrían ser una.
- **Uno a muchos** (1:N): una sucursal tiene muchos empleados, pero cada empleado trabaja en una sola. Un cliente hace muchos pedidos, y cada pedido es de un solo cliente. Es el caso más común.
- **Muchos a muchos** (N:M): un pedido incluye muchos productos, y un producto aparece en muchos pedidos. Una sucursal tiene existencias de muchos productos, y cada producto está en muchas sucursales.

La **participación** (*participation constraint*) dice si cada entidad *tiene que* estar en la relación. Es **total** (*total*) si sí y **parcial** (*partial*) si no. Cada pedido tiene que ser de una sucursal (total), pero no tiene que ser de un cliente: 982 de los 1.800 pedidos de la base no tienen cliente (parcial). Y un cliente puede no haber comprado nunca: los clientes 51 y 60 están registrados y no tienen ningún pedido. La cardinalidad dice «a lo más cuántos» y la participación dice «al menos uno o ninguno»; juntas se escriben como una pareja **(mínimo, máximo)**: un pedido está con su cliente en `(0,1)` y un cliente con sus pedidos en `(0,N)`.

| Relación de la cafetería | Cardinalidad | Quién participa de forma total |
|---|---|---|
| sucursal *dirige* gerente | 1:1 | la sucursal (cada una tiene gerente) |
| sucursal *emplea* empleado | 1:N | casi todos: 3 empleados de oficina no tienen sucursal |
| empleado *responde a* jefe | N:1 sobre la misma entidad | todos menos la directora general |
| cliente *hace* pedido | 1:N | el pedido no (982 sin cliente) |
| sucursal *toma* pedido | 1:N | el pedido (siempre tiene sucursal) |
| pedido *incluye* producto | N:M, con cantidad y precio | el pedido (nunca vacío: 1 a 4 líneas) |
| producto *pertenece a* categoría | N:1 | el producto (siempre tiene categoría) |
| categoría *es parte de* categoría | N:1 sobre la misma entidad | las raíces no tienen padre |
| sucursal *cuenta* producto | N:M, con existencias | ninguna |

La relación «sucursal dirige gerente» merece una advertencia: la base no la guarda como una columna aparte. El gerente se reconoce porque su `cargo` es «Gerente» y hay uno por sucursal. Es una regla del negocio que el esquema no hace cumplir; si importara, se agregaría una columna `gerente_id` con `UNIQUE`.

Para decidir la cardinalidad, no mires los datos de hoy: pregunta al negocio la regla. En la base, cada cliente que compró tiene entre 1 y 73 pedidos, cada pedido tiene entre 1 y 4 líneas y cada producto aparece en entre 26 y 344 pedidos. Esos números describen lo que *ocurrió*; lo que el esquema debe expresar es lo que *puede* ocurrir. «Un pedido tiene como máximo cuatro líneas» no es una regla del negocio, es una casualidad del trimestre.

> **Laboratorio interactivo: Cambia una cardinalidad de uno a muchos a muchos a muchos y mira aparecer la tabla intermedia**
>
> Elige la cardinalidad de «un pedido incluye productos». Con 1:N (un producto solo en un pedido) o N:1 (un pedido con un solo producto) las tablas no necesitan nada más que una clave foránea (*foreign key*, una columna que apunta a la clave primaria de otra tabla), pero algunas filas reales de la base ya no caben: el laboratorio las marca. Con N:M, aparece la tabla intermedia y todas las filas caben. Prueba también la relación «una sucursal cuenta con un producto».
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html#07-lab-2

## Notaciones: Chen y pata de gallo

El mismo diagrama se puede dibujar de varias maneras, y es útil leerlas todas porque cada herramienta y cada libro usa la suya.

La **notación de Chen** (*Chen notation*) es la original: rectángulos para entidades, **rombos** para relaciones, óvalos para atributos, y una letra (1, N, M) sobre cada línea para la cardinalidad. Es la de los libros de texto: muestra las relaciones como objetos con nombre y atributos, y por eso es buena para pensar y para enseñar. Pero ocupa mucho espacio, y con cuarenta entidades el papel se llena de óvalos.

La **notación de pata de gallo** (*crow's foot notation*) es la que usan casi todas las herramientas de la industria. Cada entidad es un rectángulo dividido en dos partes (el nombre y la lista de atributos con sus claves), las relaciones son simples líneas con un verbo, y la cardinalidad se dibuja en **cada extremo de la línea** con un símbolo:

- una **raya** (|) significa «uno», y una **rayita doble** (||) significa «uno y solo uno»;
- un **círculo** (○) significa «cero» (la participación es parcial);
- los **tres dedos** (la pata de gallo, ⪪) significan «muchos».

Se combinan: «cero o muchos» es círculo y pata; «uno o muchos» es raya y pata; «cero o uno» es círculo y raya. La relación muchos a muchos se puede dibujar directamente (línea con patas en los dos extremos) o, como en los diagramas de las herramientas que ya piensan en tablas, con la entidad intermedia explícita.

*Diagrama: **La misma relación en las dos notaciones.** Arriba, «cliente hace pedido» en notación de Chen: rectángulos, un rombo «hace» y las etiquetas 1 y N sobre las líneas, con la participación parcial del pedido (sin doble línea: 982 pedidos no tienen cliente). Abajo, la misma frase en pata de gallo: dos tablas unidas por una línea, con «raya y círculo» del lado del cliente (cero o uno) y «círculo y pata» del lado del pedido (cero o muchos). A la derecha, la leyenda de los símbolos de pata de gallo.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html#07-diagrama-3))

También existen otras: la de UML (*Unified Modeling Language*) escribe la cardinalidad como `0..1`, `1`, `0..*` o `1..*` sobre la línea y es la que se ve en los diagramas de clases; la de Barker, que usó Oracle, escribe la obligatoriedad con línea continua o punteada. Todas dicen lo mismo, y el criterio para elegir es práctico: la que entienda tu equipo y tu herramienta. Este curso usa pata de gallo en los diagramas de tablas y Chen cuando importa distinguir la relación como objeto.

> **En la práctica.** **Diagramas que se leen de una base que ya existe.** Casi todas las herramientas de administración dibujan el diagrama a partir de las claves foráneas de una base real: pgAdmin (con su «ERD Tool»: *Entity-Relationship Diagram*, ERD, diagrama entidad-relación), DBeaver, MySQL Workbench («reverse engineer») y SchemaSpy. Es lo más rápido para entender una base heredada, con una advertencia: solo ven lo que el esquema declara. Una relación que la aplicación respeta pero que nadie declaró como clave foránea no aparece, y el diagrama parecerá tener tablas sueltas.

## Entidades débiles, jerarquías y atributos multivaluados

Tres situaciones que el modelo básico no cubre sin ayuda.

**Entidad débil.** Una **entidad débil** (*weak entity*) no se puede identificar sola: depende de otra, su **entidad propietaria** (*owner entity*). La línea de un pedido es el ejemplo clásico: «la línea 2 del pedido 1002» solo significa algo dentro de ese pedido, y si se borra el pedido, desaparece con él. Su clave se forma con la del propietario más un **discriminador** (*partial key*): `(pedido_id, número de línea)`. En Chen se dibuja con doble rectángulo y doble rombo. La base de la cafetería la resolvió de otra forma, igual de válida: la línea es la relación «pedido incluye producto», con clave `(pedido_id, producto_id)`, sin número de línea, y por eso un mismo producto aparece una sola vez por pedido y la cantidad dice cuántos. Si el negocio necesitara dos líneas del mismo producto (una con descuento y otra sin), habría que pasar a la entidad débil con su número de línea.

**Jerarquías.** Una **especialización** (*specialization*, o **generalización** en sentido contrario) separa una entidad general en subtipos: un empleado puede ser barista, cajero o gerente. Se dibuja con un triángulo «es un» (*ISA*, de *is a*). Dos preguntas la describen: ¿es **disjunta** (*disjoint*) o se **traslapa** (*overlapping*)? (un empleado, ¿puede ser barista y cajero a la vez?) y ¿es **total** o **parcial**? (¿todo empleado es de alguno de los tres subtipos, o hay oficinistas sin subtipo?). En la base de la cafetería, los subtipos no tienen atributos propios, así que se resolvió con una columna `cargo`. Si los baristas tuvieran una certificación y los gerentes una comisión, harían falta decisiones de traducción (sección 6).

**Atributos multivaluados.** La base guarda un solo teléfono por cliente (y 14 de los 60 clientes no tienen). Si el negocio necesita varios, no cabe en una columna: un campo con «555-9385, 555-9042» rompe la primera forma normal que se verá en el capítulo 8, y buscar por número ya no funciona. El teléfono pasa a ser un **atributo multivaluado** y se convierte en una entidad débil de `clientes`.

*Diagrama: **Tres extensiones del modelo.** Arriba a la izquierda, una entidad débil: «Línea de pedido» con doble contorno, unida a «Pedido» por un doble rombo «tiene», con su número de línea como discriminador subrayado con línea punteada. Arriba a la derecha, una jerarquía: «Empleado» con un triángulo «es un» hacia Barista, Cajero y Gerente, con la leyenda «disjunta, parcial» (hay empleados de oficina que no son barista, cajero ni gerente). Abajo, un atributo multivaluado: «Cliente» con doble óvalo «teléfono» y, al lado, su resolución como una entidad débil «Teléfono de cliente» con clave `(cliente_id, teléfono)`.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html#07-diagrama-4))

## Del diagrama a las tablas: reglas de traducción y la tabla intermedia

El paso mecánico: de un diagrama bien hecho a un esquema relacional hay siete reglas. La figura siguiente muestra el modelo completo de Café Ejemplo en pata de gallo. Es el diagrama de la base del curso, y las reglas lo convierten en las ocho tablas que ya conoces.

*Diagrama: **El modelo de Café Ejemplo en pata de gallo.** Ocho entidades con sus claves y atributos principales: sucursales, empleados, categorías, productos, clientes, pedidos, detalle de pedido e inventario. Las líneas llevan la cardinalidad en cada extremo: sucursales a empleados (uno a muchos), empleados a empleados (recursiva, «responde a»), categorías a categorías (recursiva), categorías a productos, clientes a pedidos (cero o muchos), sucursales a pedidos, empleados a pedidos, pedidos a detalle de pedido (uno a muchos), productos a detalle de pedido (uno a muchos) y, en forma análoga, sucursales y productos a inventario. Las dos entidades en el centro, detalle e inventario, son las intermedias de dos relaciones muchos a muchos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html#07-diagrama-5))

1. **Entidad fuerte → una tabla.** Cada atributo simple se vuelve una columna y el atributo clave, la clave primaria. Los atributos compuestos se aplanan en columnas; los derivados normalmente no se guardan (o se guardan sabiendo el riesgo).
2. **Relación uno a muchos → una clave foránea en el lado «muchos».** Un pedido es de una sola sucursal: `pedidos.sucursal_id REFERENCES sucursales (id)`. Si la participación del lado «muchos» es total, la columna lleva `NOT NULL`: `pedidos.sucursal_id` la tiene; `pedidos.cliente_id`, que es parcial, admite `NULL`.
3. **Relación uno a uno → una clave foránea con `UNIQUE`,** en el lado que participa de forma total (o en cualquiera si ambos lo son), o una sola tabla si siempre van juntos.
4. **Relación muchos a muchos → una tabla intermedia.** Una **tabla intermedia** (*junction table*, también *associative table* o tabla de enlace) tiene una clave foránea hacia cada entidad, y su clave primaria es la **pareja** de las dos. Los atributos de la relación son sus columnas. Es la regla más importante del capítulo y se explica abajo.
5. **Relación recursiva → una clave foránea a la misma tabla.** `empleados.jefe_id REFERENCES empleados (id)` y `categorias.padre_id REFERENCES categorias (id)`. Quien no tiene jefe (la directora general) o padre (las categorías raíz) tiene `NULL`.
6. **Entidad débil → una tabla cuya clave incluye la del propietario,** con `ON DELETE CASCADE` si la dependencia es de existencia.
7. **Atributo multivaluado → una tabla aparte,** con la clave del propietario y el valor: `telefonos_cliente (cliente_id, telefono)`, con clave primaria sobre las dos columnas.

Para una **jerarquía** hay tres traducciones, con costos distintos. **Una sola tabla** con una columna `cargo` y los atributos de todos los subtipos (los que no aplican quedan en `NULL`): simple y rápida de consultar, pero con muchas columnas vacías si los subtipos difieren. **Una tabla por subtipo,** cada una con todos los atributos: sin `NULL`, pero consultar «todos los empleados» exige una unión (`UNION`) y la identidad se reparte. **Una tabla para el supertipo y una por subtipo,** unidas por clave primaria que es a la vez clave foránea: refleja el diagrama, pero toda consulta necesita una reunión (*join*). La base eligió la primera porque los subtipos no tienen atributos propios; PostgreSQL ofrece incluso herencia de tablas, que casi nadie usa por sus límites con las claves foráneas ([documentación](https://www.postgresql.org/docs/current/ddl-inherit.html)).

La tabla intermedia es el truco central del modelo relacional. Una celda de una tabla solo puede guardar *un* valor, así que «el pedido 1002 incluye cuatro productos» no cabe en una columna del pedido ni en una del producto. La solución es una tabla donde cada fila es **un hecho de la relación**: «el pedido 1002 incluye el producto 3, una vez, a 2,50».

*Diagrama: **De una relación muchos a muchos a una tabla intermedia.** A la izquierda, las entidades Pedido y Producto unidas por «incluye» con patas en ambos extremos. A la derecha, el resultado con filas reales de la base: la tabla `pedidos` con las filas 1002 y 1004, la tabla `productos` con los productos 3, 13, 14 y 19, y la tabla `detalle_pedido` con cuatro filas del pedido 1002 y una del 1004, cada una con su pedido, su producto, la cantidad y el precio de ese día. Flechas desde `detalle_pedido.pedido_id` hacia `pedidos` y desde `producto_id` hacia `productos`.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html#07-diagrama-6))

Así quedó en la base de Café Ejemplo (el código es el de `cafeteria.sql`):

```
CREATE TABLE detalle_pedido (
  pedido_id        INTEGER NOT NULL REFERENCES pedidos (id),
  producto_id      INTEGER NOT NULL REFERENCES productos (id),
  cantidad         INTEGER NOT NULL CHECK (cantidad > 0),
  precio_unitario  NUMERIC(8,2) NOT NULL CHECK (precio_unitario > 0),
  PRIMARY KEY (pedido_id, producto_id)
);
```

Tres propiedades salen solas del diseño: la clave primaria compuesta impide repetir un producto en el mismo pedido (hay que sumar la cantidad); las dos claves foráneas impiden una línea de un pedido o un producto que no existe; y el `precio_unitario` guarda el precio *de ese momento*, de modo que el Capuchino, que costaba 2,50 hasta el 28 de febrero de 2026 y 2,75 desde el 1 de marzo, aparece a ambos precios en las 344 líneas donde se vendió (205 a 2,50 y 139 a 2,75) y los pedidos viejos no cambian de total cuando el precio sube.

Si el producto fuera una sola columna dentro del pedido, la analista tendría que decidir cuántas columnas poner: `producto1`, `producto2`, `producto3`, `producto4`. Es el error del «esquema en horizontal», y falla justo cuando llega el pedido de cinco productos.

Para completar el modelo conviene escribir las restricciones que el diagrama no dibuja: los `NOT NULL`, los `UNIQUE` y los `CHECK` (ya se vieron en el capítulo 6), y la acción de borrado de cada clave foránea (`ON DELETE`). Un diagrama dice qué se conecta con qué; las restricciones dicen qué *no puede* pasar.

> **Laboratorio interactivo: Editor de diagramas: dibuja entidades y relaciones y mira el `CREATE TABLE` que se genera**
>
> Parte de un modelo con tres entidades. Agrega una entidad (nombre y atributos, uno por línea; el primero es la clave) y une dos con una relación: elige la cardinalidad y, si quieres, un nombre y atributos de la relación. A la derecha se genera el `CREATE TABLE` de cada tabla, con las claves foráneas y las tablas intermedias que correspondan. Pulsa «Probar en SQLite» para que el motor del navegador ejecute el SQL generado y diga si es válido.
>
> Primera línea de los atributos = clave primaria. Tipos por defecto: `fecha…` es fecha, `precio…`, `salario…` y `total…` son decimales, `cantidad`, `puntos` y `existencias` son enteros, el resto es texto; escribe `nombre:TIPO` para fijarlo. Las claves foráneas se nombran con el singular de la tabla (`cliente_id`).
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html#07-lab-1

### Práctica (en la terminal): Lee el modelo de una base real a partir de sus claves foráneas

Vas a usar la base de Café Ejemplo y a pedirle a SQLite que liste sus relaciones y señale las tablas intermedias, es decir, la ingeniería inversa (*reverse engineering*) de un diagrama. Necesitas Python (3.8 o más). La carpeta de práctica `bd` ya existe desde el capítulo 1; si no la tienes, créala con `mkdir bd` y entra con `cd bd`. Guarda esta pequeña secuencia como `relaciones.py` dentro de ella.

```
import sqlite3

db = sqlite3.connect("cafeteria.db")
tablas = [f[0] for f in db.execute(
    "SELECT name FROM sqlite_master WHERE type = 'table' ORDER BY name")]
for t in tablas:
    clave = {c[1] for c in db.execute(f"PRAGMA table_info({t})") if c[5] > 0}
    foraneas = list(db.execute(f"PRAGMA foreign_key_list({t})"))
    for f in foraneas:
        print(f"{t}.{f[3]} -> {f[2]}.{f[4]}")
    en_clave = [f[3] for f in foraneas if f[3] in clave]
    if len(clave) == 2 and len(en_clave) == 2:
        print(f"   {t} es una tabla intermedia: su clave es {sorted(clave)}")
```

Solo si todavía no tienes `cafeteria.db` (cargarla dos veces falla), descarga y carga la base desde `bd`:

```
# Windows (PowerShell)
curl.exe -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
python -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"

# macOS y Linux
curl -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
python3 -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"
```

Luego ejecuta el programa:

```
# Windows (PowerShell)
python relaciones.py

# macOS y Linux
python3 relaciones.py
```

Si ya tienes la línea de órdenes de SQLite, `sqlite3 cafeteria.db ".read cafeteria.sql"` carga la base (solo si aún no la cargaste) en lugar del comando de Python, y `sqlite3 cafeteria.db ".schema detalle_pedido"` muestra el `CREATE TABLE` de la tabla intermedia.

**Qué observar:** once relaciones en total; las dos autorrelaciones (`empleados.jefe_id -> empleados.id` y `categorias.padre_id -> categorias.id`) apuntan a su propia tabla; y el programa marca `detalle_pedido` e `inventario` como tablas intermedias, las dos relaciones muchos a muchos del diagrama. Una relación que el negocio respeta pero que no está declarada como clave foránea no saldría en la lista: eso también es información sobre el diseño.

## Claves naturales frente a claves sustitutas

Una **clave natural** (*natural key*) es un dato del mundo real que identifica a la entidad sin ambigüedad: el correo de un cliente, el nombre de una sucursal, el código de un país. Una **clave sustituta** (*surrogate key*) es un identificador que inventa la base y que no significa nada: el `id` entero de cada tabla del curso. La pregunta es cuál usar como clave primaria.

La clave natural parece atractiva: ya está ahí y se entiende al leer la tabla. En la base, el `correo` de los clientes es único (60 clientes, 60 correos distintos), igual que el nombre de cada producto y de cada sucursal. Pero tiene cuatro problemas:

- **Cambia.** Si un cliente cambia de correo y el correo es la clave, hay que cambiarlo también en cada fila de `pedidos` que lo mencione (con `ON UPDATE CASCADE` la base lo hace, pero esa operación toca muchas filas y muchos índices). Con un `id`, se cambia una celda.
- **Pesa.** Cada clave foránea copia la clave. Un correo promedio ocupa unos 30 caracteres (en la base, 29,6 en promedio y 34 como máximo); un `id` entero ocupa de 1 a 8 bytes. Y cada tabla que apunta a la clave la copia en cada fila: con el correo como clave, `pedidos` repetiría un texto de 30 caracteres en sus 1.800 filas.
- **A veces no existe.** El teléfono no sirve: 14 clientes no tienen. Dos clientes pueden compartir un nombre. Una clave primaria no admite `NULL`.
- **Se filtra.** Un correo en una dirección web o en un registro de errores es un dato personal expuesto; un `id` no dice nada.

La clave sustituta resuelve todo eso, y a cambio se paga una cosa: la base ya no impide por sí misma que se registre dos veces al mismo cliente con otro `id`. Por eso la regla que usa la base de la cafetería, y la que usa casi todo diseño profesional, tiene dos partes: **clave primaria sustituta y, sobre la clave natural, una restricción `UNIQUE`.** Así, `clientes.id` identifica y `clientes.correo UNIQUE` evita duplicados.

La clave sustituta se genera de varias formas, cada una con sus compromisos. Un **entero autoincremental** es compacto y ordenado: en SQLite, una columna `INTEGER PRIMARY KEY` ya es el número de fila interno; en PostgreSQL se declara `GENERATED ALWAYS AS IDENTITY` ([documentación](https://www.postgresql.org/docs/current/ddl-identity-columns.html)). Un **UUID** (*Universally Unique Identifier*, identificador universalmente único) se puede generar en cualquier lugar sin consultar a la base, lo que sirve cuando varias bases o aplicaciones crean filas por separado, a costa de 16 bytes y de un orden aleatorio que castiga a los índices (el [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html) explica por qué las llaves aleatorias reparten las inserciones por todo el árbol).

Hay excepciones razonables. En una tabla intermedia, la clave natural compuesta `(pedido_id, producto_id)` es mejor que un `id` extra: ya identifica la fila y además impide duplicados. Y los catálogos estables y estandarizados (códigos de país, monedas) sirven como clave natural. La regla de partida es sustituta más `UNIQUE`, y desviarse cuando hay un motivo que se pueda explicar.

> **Un caso real.** **El correo que se volvió clave.** Un equipo de producto de una tienda en línea usó el correo como clave primaria de los usuarios, porque «es único y ya lo tenemos». Meses después, la tienda permitió cambiar el correo: cada cambio actualizaba el usuario y, en cascada, todas sus compras, direcciones y reseñas; y un usuario que se dio de baja y cuyo correo se reasignó a otra persona heredó, sin querer, el historial de la anterior. Migrar a una clave sustituta con `UNIQUE` sobre el correo exigió una ventana de mantenimiento y reescribir todas las tablas relacionadas. Es un patrón que se ve una y otra vez; por eso la clave sustituta se decide el primer día.

## La idea clave

El **diagrama entidad-relación** es la conversación con el negocio: los **sustantivos** de lo que cuenta el gerente son entidades y atributos, y los **verbos**, relaciones. La **cardinalidad** (1:1, 1:N o N:M) y la **participación** (total o parcial) dicen cuántos y cuántos como mínimo, y se leen en cada extremo de una línea de **pata de gallo** o en las etiquetas de **Chen**. De ahí salen las tablas con siete reglas: una tabla por entidad, una **clave foránea** en el lado «muchos», una **tabla intermedia** para cada N:M (con los atributos de la relación), una clave foránea a la misma tabla para las relaciones recursivas, la clave del propietario dentro de la clave de una entidad débil y una tabla aparte por cada atributo multivaluado. Como clave primaria se usa una clave **sustituta**, con `UNIQUE` sobre la natural. El diagrama es la conversación con el negocio; las tablas son su traducción.

## Pruébate

### Pruébate

- **¿Cómo se identifican las entidades y las relaciones en lo que cuenta el negocio?**
  Respuesta: Los sustantivos suelen ser entidades (o atributos, si solo hace falta guardar su valor) y los verbos, relaciones. Los números y adjetivos («varios», «cada uno») dicen la cardinalidad.
- **¿Por qué «un pedido incluye productos» necesita una tabla intermedia?**
  Respuesta: Porque es una relación muchos a muchos: un pedido lleva varios productos y un producto está en varios pedidos. Una celda guarda un solo valor, así que no cabe como columna de ninguna de las dos tablas; cada fila de `detalle_pedido` es un hecho (pedido, producto, cantidad, precio).
- **En la base, 982 pedidos no tienen cliente. ¿Qué dice eso de la participación y de la columna `cliente_id`?**
  Respuesta: Que la participación del pedido en «el cliente hace pedido» es parcial, y por eso `pedidos.cliente_id` admite `NULL`. En cambio `sucursal_id` tiene `NOT NULL` porque todo pedido es de una sucursal.
- **¿Cuándo conviene una entidad débil en lugar de una relación con atributos?**
  Respuesta: Cuando el elemento depende de otro para existir y puede haber varios iguales dentro de él, como dos líneas del mismo producto en un pedido (una con descuento y otra sin). Con la clave del propietario más un número de línea se identifican; con la clave compuesta `(pedido_id, producto_id)` no se podría.
- **¿Por qué usar una clave sustituta y dejar el correo con `UNIQUE`?**
  Respuesta: La sustituta no cambia, es compacta y no expone datos; el `UNIQUE` sobre el correo mantiene la regla del negocio (un cliente, un correo) que la sustituta, por sí sola, no impone.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la notación IDEF1X (*Integration Definition for Information Modeling*) y en qué se diferencia de la pata de gallo?
   Pista: busca «IDEF1X identifying relationship non-identifying».
2. ¿Qué son las relaciones ternarias (de grado tres) y cuándo no se pueden reemplazar por tres relaciones binarias?
   Pista: busca «ternary relationship vs three binary relationships entity relationship».
3. ¿Qué son la agregación y la composición en UML, y en qué se parecen a la entidad débil de Chen?
   Pista: busca «UML aggregation composition weak entity».
4. ¿Qué es un UUID versión 7 y por qué se propuso frente al versión 4 como clave primaria?
   Pista: busca «UUIDv7 time-ordered primary key index locality».
5. ¿Cuándo conviene `ON DELETE SET NULL` o `RESTRICT` en lugar de `CASCADE`, y qué pasa si la columna es `NOT NULL`?
   Pista: busca «foreign key referential actions set null restrict».

## Para saber más

### Para saber más

- [Entity–relationship model, Wikipedia](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) · el modelo de Chen, sus notaciones y las reglas de traducción, en inglés
- [Silberschatz, Korth y Sudarshan, Database System Concepts](https://db-book.com/) · el capítulo de diseño con el modelo entidad-relación, en inglés
- [SQLite: claves foráneas](https://www.sqlite.org/foreignkeys.html) · cómo SQLite entiende y hace cumplir las claves foráneas que salen del diagrama, en inglés
- [PostgreSQL: restricciones](https://www.postgresql.org/docs/current/ddl-constraints.html) · claves primarias, foráneas y únicas, con las acciones de borrado, en inglés
- [Ramakrishnan y Gehrke, Database Management Systems](https://pages.cs.wisc.edu/~dbbook/) · sitio del libro, con un capítulo dedicado al diseño con entidades y relaciones, en inglés

---

# Dependencias funcionales y normalización

*Una planilla de pedidos con una fila por línea de detalle parece cómoda: todo está a la vista. Hasta que hay que cambiar el barrio de una sucursal y ese dato está repetido en 705 filas, o registrar una sucursal que todavía no vende. La normalización es el método para que eso no pase: se detectan las dependencias entre los datos, se calculan con unas pocas reglas formales y se parte la tabla en piezas donde cada hecho vive en un solo lugar. Este capítulo da las reglas y las deja en práctica sobre los datos de la cafetería, y termina con la pregunta honesta de cuándo conviene romperlas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/08-normalizacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Las anomalías de inserción, actualización y borrado en una tabla mal diseñada

En el capítulo 1 la hoja de cálculo mostraba el problema a ojo: el mismo dato copiado muchas veces. Aquí se le pone nombre y medida. Toma la planilla de pedidos de Café Ejemplo en su forma más cómoda: una sola tabla, `pedidos_planilla`, con una fila por cada línea de cada pedido.

```
pedidos_planilla (pedido_id, fecha, sucursal_id, sucursal_barrio,
                  cliente_id, cliente_nombre, cliente_correo,
                  producto_id, producto_nombre, categoria,
                  precio_unitario, cantidad)
```

Se construye con una consulta SQL (*Structured Query Language*, lenguaje de consulta estructurado) sobre la base y tiene 3.237 filas, una por cada línea de detalle. A simple vista no tiene nada de malo: todo lo que el gerente quiere ver está en una fila. Pero cada hecho aparece tantas veces como filas lo mencionan. La sucursal Puerto, con su barrio, está en 705 filas. El cliente 15 y su correo, en 82. El Capuchino, con su nombre y su categoría, en 344.

> **Imagínalo así.** Imagina que la dirección de un cliente estuviera escrita a mano en cada recibo que le entregaron durante un año. Cuando se muda, hay dos opciones: buscar y corregir los cincuenta recibos, o dejar algunos con la dirección vieja, y entonces nadie sabe cuál es la verdadera. Ninguna opción es buena. La solución no es ser más cuidadoso: es escribir la dirección una sola vez, en una ficha del cliente, y que los recibos solo digan «cliente 15».

Esa duplicación produce tres fallas, las **anomalías** (*anomalies*) de Codd:

- **Anomalía de actualización** (*update anomaly*): cambiar un hecho exige tocar todas las filas que lo repiten. Si el cambio del barrio de Puerto se aplica a 704 filas y falla en una, la tabla se contradice: el mismo `sucursal_id` aparece con dos barrios distintos, y no hay manera de saber cuál es el verdadero.
- **Anomalía de inserción** (*insertion anomaly*): no se puede registrar un hecho sin otro. La sucursal 6, Los Cedros, abrió en abril y aún no tiene pedidos: no hay una fila donde ponerla, porque cada fila necesita un `pedido_id`. Lo mismo pasa con los clientes 51 y 60, registrados y sin compras, y con un producto nuevo que todavía no se vendió.
- **Anomalía de borrado** (*deletion anomaly*): borrar un hecho se lleva a otro por accidente. El cliente 38 tiene un solo pedido: si se borra (por una devolución, por una depuración), el cliente desaparece de la planilla. Y si se borran las 26 líneas en que se vendió la Quiche de espinaca, que está descontinuada, el producto deja de existir como dato.

*Diagrama: **Las tres anomalías en la tabla gigante.** Un fragmento de seis filas de `pedidos_planilla`. En la primera, con el barrio de Puerto resaltado, tres filas repiten «Puerto»; una de ellas dice «Muelle»: la contradicción de una actualización incompleta. En la segunda, una fila vacía con la etiqueta «Los Cedros (sucursal 6)» y una cruz sobre `pedido_id`: no se puede insertar sin pedido. En la tercera, la única fila de un cliente tachada: al borrar el pedido, el cliente se pierde. Debajo de cada caso, el número de filas reales: 705, 0 pedidos de Los Cedros, y 1 pedido del cliente 38.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-diagrama-1))

Las tres vienen de la misma raíz: la tabla mezcla hechos de cosas distintas (sucursales, clientes, productos, pedidos) en una sola fila. El resto del capítulo da las herramientas para ver esa raíz con precisión y quitarla.

> **Laboratorio interactivo: Detector de anomalías: edita la tabla gigante de pedidos y mira los datos contradecirse**
>
> El laboratorio construye la planilla de 3.237 filas en SQLite. Elige una acción (cambiar el barrio de Puerto en una sola fila, renombrar el Capuchino en una fila, cambiar el correo de un cliente, registrar la sucursal Los Cedros, borrar el único pedido del cliente 38 o borrar las líneas de la Quiche) o escribe tu propio SQL. Debajo, un detector cuenta las contradicciones y cuántos clientes, sucursales y productos quedan en la tabla. Después prueba la corrección «completa» (las 705 filas de Puerto) y mira cuántas filas hubo que tocar.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-lab-1

## Dependencias funcionales y los axiomas de Armstrong

Hay una forma de decir exactamente qué se repite y por qué: las **dependencias funcionales** (*functional dependencies*, DF). En lenguaje común, es la frase «dado esto, queda determinado aquello»: dado el `sucursal_id`, queda determinado el barrio; dado el `cliente_id`, su nombre y su correo.

**Definición 8.1** (dependencia funcional). Sea $R(U)$ un esquema con conjunto de atributos $U$ y sean $X, Y \subseteq U$. Una relación $r$ de $R$ **satisface** la dependencia funcional $X \to Y$ (se lee «$X$ determina a $Y$») si para todo par de tuplas (*tuples*, filas) $t_1, t_2 \in r$:

$$
t_1[X] = t_2[X] \;\Longrightarrow\; t_1[Y] = t_2[Y].
$$

Una DF es **trivial** si $Y \subseteq X$. Un conjunto $X$ es una **superclave** (*superkey*) de $R$ si $X \to U$, y una **clave candidata** (*candidate key*) si además ningún subconjunto propio suyo lo es. Un atributo es **primo** (*prime*) si pertenece a alguna clave candidata.

Una DF no es un hecho de los datos, es una **regla del negocio** que los datos tienen que respetar. «Un `producto_id` tiene un solo nombre» es una DF porque el negocio no admite dos nombres para el mismo producto. Los datos pueden **refutar** una DF (basta un par de filas que la contradigan) pero nunca demostrarla: que hoy no haya dos clientes con el mismo nombre no quiere decir que `cliente_nombre → cliente_id` sea una regla, y mañana puede llegar un segundo cliente con el mismo nombre.

Las DF de la planilla, las que dicta el negocio, son estas cinco:

```
pedido_id   → fecha, sucursal_id, cliente_id
sucursal_id → sucursal_barrio
cliente_id  → cliente_nombre, cliente_correo
producto_id → producto_nombre, categoria
{pedido_id, producto_id} → cantidad, precio_unitario
```

Dos aclaraciones. La primera: `producto_id → precio_unitario` **no** vale. El Capuchino se vendió a 2,50 y a 2,75: el precio depende del producto *y* del pedido (de su fecha), y por eso la última DF lleva las dos columnas. La base misma corrige a quien lo supone: la práctica de abajo lo comprueba. La segunda: cuando `cliente_id` es `NULL` (venta de mostrador, 982 pedidos), el nombre y el correo también lo son; la DF se lee «si hay cliente, determina su nombre y su correo».

### Práctica (en la terminal): Pon a prueba las dependencias con los datos de la base

Vas a construir la planilla de 3.237 filas a partir de las tablas de la base y a verificar cada dependencia con una consulta `GROUP BY ... HAVING COUNT(DISTINCT ...) > 1`: si algún grupo tiene dos valores distintos, la DF se viola. Necesitas la carpeta `bd` con `cafeteria.db` (el capítulo 1 explica cómo cargarla; si todavía no la tienes, hazlo allí primero: cargarla dos veces falla). Guarda el programa como `dependencias.py` y córrelo dentro de `bd`. La tabla `pedidos_planilla` se crea como temporal: no modifica `cafeteria.db`.

```
import sqlite3

db = sqlite3.connect("cafeteria.db")
db.executescript("""
DROP TABLE IF EXISTS temp.pedidos_planilla;
CREATE TEMP TABLE pedidos_planilla AS
SELECT p.id AS pedido_id, p.fecha, p.sucursal_id, s.barrio AS sucursal_barrio,
       p.cliente_id, c.nombre AS cliente_nombre, c.correo AS cliente_correo,
       d.producto_id, pr.nombre AS producto_nombre, ca.nombre AS categoria,
       d.precio_unitario, d.cantidad
FROM pedidos p
JOIN sucursales s ON s.id = p.sucursal_id
LEFT JOIN clientes c ON c.id = p.cliente_id
JOIN detalle_pedido d ON d.pedido_id = p.id
JOIN productos pr ON pr.id = d.producto_id
JOIN categorias ca ON ca.id = pr.categoria_id;
""")
total = db.execute("SELECT COUNT(*) FROM pedidos_planilla").fetchone()[0]
print("filas de la tabla gigante:", total)

dependencias = [
    ("pedido_id", "fecha"),
    ("pedido_id", "cliente_id"),
    ("sucursal_id", "sucursal_barrio"),
    ("cliente_id", "cliente_correo"),
    ("producto_id", "producto_nombre"),
    ("producto_id", "categoria"),
    ("producto_id", "precio_unitario"),
    ("cliente_nombre", "cliente_id"),
    ("sucursal_barrio", "sucursal_id"),
]
for izq, der in dependencias:
    malos = db.execute(
        f"SELECT COUNT(*) FROM (SELECT {izq} FROM pedidos_planilla "
        f"GROUP BY {izq} HAVING COUNT(DISTINCT {der}) > 1)").fetchone()[0]
    veredicto = "se cumple en los datos" if malos == 0 else f"SE VIOLA en {malos} grupo(s)"
    print(f"{izq} -> {der}: {veredicto}")
```

```
# Windows (PowerShell)
cd bd
python dependencias.py

# macOS y Linux
cd bd
python3 dependencias.py
```

**Qué observar:** que la tabla tiene 3.237 filas y que todas las dependencias del negocio «se cumplen en los datos», excepto `producto_id -> precio_unitario`, que se viola en un grupo: el del Capuchino, que tiene dos precios. Fíjate también en las dos últimas líneas: `cliente_nombre -> cliente_id` y `sucursal_barrio -> sucursal_id` «se cumplen» hoy, pero no son reglas del negocio (dos clientes pueden llamarse igual; dos sucursales pueden estar en el mismo barrio). Los datos solo pueden refutar una dependencia, nunca demostrarla.

Dadas unas DF, otras se deducen sin mirar los datos: si `pedido_id` determina `cliente_id` y `cliente_id` determina `cliente_correo`, entonces `pedido_id` determina `cliente_correo`. El conjunto de todas las DF que se deducen de un conjunto $F$ se llama su **cierre** (*closure*), $F^+$. En 1974, William Armstrong mostró que tres reglas bastan para deducirlas todas.

**Definición 8.2** (los axiomas de Armstrong). Sean $X, Y, Z \subseteq U$, y escribamos $XZ$ por $X \cup Z$. 1. **Reflexividad** (*reflexivity*): si $Y \subseteq X$, entonces $X \to Y$. 2. **Aumento** (*augmentation*): si $X \to Y$, entonces $XZ \to YZ$. 3. **Transitividad** (*transitivity*): si $X \to Y$ y $Y \to Z$, entonces $X \to Z$.

De ellos se derivan reglas útiles: la **unión** ($X \to Y$ y $X \to Z$ dan $X \to YZ$), la **descomposición** ($X \to YZ$ da $X \to Y$ y $X \to Z$) y la **pseudotransitividad** ($X \to Y$ y $YW \to Z$ dan $XW \to Z$). Una derivación es una cadena de pasos, cada uno justificado por un axioma. La de la unión tiene tres:

1. $X \to Y$ (dada); por aumento con $X$: $X \to XY$.
2. $X \to Z$ (dada); por aumento con $Y$: $XY \to YZ$.
3. De $X \to XY$ y $XY \to YZ$, por transitividad: $X \to YZ$.

**Teorema 8.3** (solidez y completitud de los axiomas de Armstrong). Una DF $X \to Y$ pertenece a $F^+$ (se deduce de $F$ en toda relación que satisface $F$) si y solo si se puede derivar de $F$ con los tres axiomas.

«Solidez» (*soundness*) quiere decir que los axiomas nunca deducen algo falso, y «completitud» (*completeness*), que no se les escapa nada verdadero. La demostración está en los libros de la bibliografía.

*Diagrama: **Una derivación con los axiomas de Armstrong.** Un árbol de abajo hacia arriba que demuestra que `pedido_id → cliente_correo`. En las hojas, las dos DF dadas: `pedido_id → cliente_id` y `cliente_id → cliente_correo`. Una caja «transitividad» las une y produce la conclusión. A la derecha, un segundo árbol para `{pedido_id, producto_id} → cliente_correo` que agrega un paso de «aumento» con `producto_id` antes de la transitividad, y al final una descomposición que descarta `producto_id` y deja `pedido_id, producto_id → cliente_correo`. Cada caja lleva el nombre del axioma que usa.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-diagrama-2))

## El cierre de un conjunto de atributos y cómo encontrar las claves

Derivar a mano con los axiomas es un acertijo; hay un camino mecánico. El **cierre de un conjunto de atributos** $X^+$ (*attribute closure*) es el conjunto de todos los atributos que $X$ determina, dado $F$. Se calcula agregando atributos hasta que no entre ninguno nuevo.

```
def cierre(X, F):
    resultado = set(X)
    cambio = True
    while cambio:
        cambio = False
        for (izq, der) in F:
            if izq <= resultado and not der <= resultado:
                resultado |= der          # la regla se dispara: sumamos su lado derecho
                cambio = True
    return resultado
```

**Teorema 8.4** (el cierre decide la implicación). Una DF $X \to Y$ se deduce de $F$ si y solo si $Y \subseteq X^+$. El algoritmo termina en a lo sumo $|U|$ vueltas del ciclo exterior, porque cada una agrega al menos un atributo.

Esto lo vuelve una pregunta de sí o no que cualquier programa responde: para saber si $X \to Y$ se deduce, se calcula $X^+$ y se mira si contiene a $Y$. Y para saber si $X$ es una superclave, si $X^+ = U$. Sigue el cálculo con la planilla, desde la pareja `{pedido_id, producto_id}`, por «vueltas»: en cada una entra lo que se deduce con lo que ya se tiene (el código de arriba actualiza el resultado en el sitio, así que una de sus vueltas puede juntar dos de estas; el cierre final es el mismo).

- **Arranque:** `{pedido_id, producto_id}`.
- **Primera vuelta:** `pedido_id` determina fecha, `sucursal_id` y `cliente_id`; `producto_id`, el nombre y la categoría; y la pareja, `cantidad` y `precio_unitario`. Entran siete atributos.
- **Segunda vuelta:** como ya está `sucursal_id`, entra `sucursal_barrio`; como ya está `cliente_id`, entran `cliente_nombre` y `cliente_correo`.
- **Tercera vuelta:** no entra nada. El cierre es los 12 atributos: la pareja es una superclave.

*Diagrama: **El cierre de `{pedido_id, producto_id}`, vuelta por vuelta.** Tres bandas horizontales. En la primera, el conjunto inicial de dos atributos. En la segunda, el conjunto tras la primera vuelta, con los siete atributos nuevos en color y el nombre de la DF que los trajo (`pedido_id →`, `producto_id →`, la pareja `→`). En la tercera, el conjunto tras la segunda vuelta con `sucursal_barrio`, `cliente_nombre` y `cliente_correo` agregados por `sucursal_id →` y `cliente_id →`. Al final, los doce atributos de la planilla.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-diagrama-3))

Para **encontrar las claves candidatas** se usa una observación: un atributo que **nunca aparece a la derecha** de ninguna DF no se puede deducir de nada y, por lo tanto, **tiene que estar en toda clave**. En la planilla, esos atributos son `pedido_id` y `producto_id`; como la pareja ya es superclave, es la **única clave candidata**. En general se empieza por esos atributos y, si su cierre no cubre todo, se les agregan atributos de uno en uno (luego de dos en dos) hasta que cubran, quedándose con los conjuntos mínimos. Es costoso en el peor caso (puede haber una cantidad exponencial de claves), pero con los esquemas reales es inmediato.

> **Laboratorio interactivo: Calculadora de cierres: escribe dependencias funcionales y mira el cierre, las claves candidatas y la forma normal de la tabla**
>
> Elige un ejemplo precargado (la tabla gigante, un caso de segunda forma normal y el caso de las capacitaciones, que veremos en la sección 6) o escribe los atributos y las dependencias con la forma `A, B -> C, D`. Pide el cierre de cualquier conjunto de atributos y míralo crecer vuelta por vuelta. La calculadora lista todas las claves candidatas, los atributos primos, las dependencias que violan la segunda y la tercera forma normal y la de Boyce-Codd, y dice la forma normal más alta que cumple. Quítale la dependencia `sucursal_id -> sucursal_barrio` a la tabla gigante y mira qué cambia.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-lab-2

## Primera, segunda y tercera forma normal

Las **formas normales** (*normal forms*) son una escalera de condiciones cada vez más estrictas sobre las dependencias de una tabla. Cada una elimina un tipo de redundancia, y subir un escalón lleva a un diseño con menos anomalías. Codd definió la primera en 1970 y la segunda y la tercera en 1971; la de Boyce-Codd llegó en 1974.

**Primera forma normal** (*first normal form*, 1NF): todos los valores son **atómicos**: cada celda tiene un solo valor, y no hay grupos repetidos (`producto1`, `producto2`...) ni listas dentro de una celda. En el modelo relacional de Codd esto ya viene dado por la definición de dominio (capítulo 2), y es lo que la tabla intermedia del capítulo 7 resuelve. Hoy los motores admiten arreglos y `jsonb` en una columna, y usarlos con una lista de cosas que se consultan por separado rompe la 1NF en sentido estricto: es una decisión que se toma sabiendo que se paga en consultas y en restricciones. La tabla gigante está en 1NF.

**Definición 8.5** (segunda forma normal). Una relación $R$ está en **segunda forma normal** (*second normal form*, 2NF) si está en 1NF y ningún atributo no primo depende de **una parte** de una clave candidata: no hay $X \to A$ con $X$ subconjunto propio de una clave y $A$ no primo.

La tabla gigante **no** está en 2NF. Su única clave es `{pedido_id, producto_id}`, y `pedido_id → fecha` es una **dependencia parcial** (*partial dependency*): el atributo `fecha` depende solo de la mitad de la clave. Lo mismo pasa con `producto_id → producto_nombre, categoria`. Esa mitad repetida es la que produce las anomalías: la fecha se copia en cada línea del pedido, y el nombre del Capuchino en 344 filas. Se arregla separando lo que depende de cada parte:

- `pedidos (pedido_id, fecha, sucursal_id, sucursal_barrio, cliente_id, cliente_nombre, cliente_correo)`
- `productos (producto_id, producto_nombre, categoria)`
- `detalle (pedido_id, producto_id, cantidad, precio_unitario)`

**Definición 8.6** (tercera forma normal). Una relación $R$ está en **tercera forma normal** (*third normal form*, 3NF) si para toda dependencia no trivial $X \to A$, o bien $X$ es una superclave, o bien $A$ es un atributo primo.

Las tres tablas están en 2NF, pero `pedidos` no está en 3NF: `sucursal_id → sucursal_barrio` tiene un lado izquierdo que no es superclave de `pedidos` (la clave es `pedido_id`) y un lado derecho que no es primo. Es una **dependencia transitiva** (*transitive dependency*): `pedido_id → sucursal_id → sucursal_barrio`. Lo mismo ocurre con `cliente_id → cliente_nombre, cliente_correo`. Se corrige igual: cada hecho a su tabla.

*Diagrama: **De la tabla gigante a cinco tablas.** A la izquierda, `pedidos_planilla` con sus 12 columnas y sus 3.237 filas. Primera flecha, «2FN: separar lo que depende de media clave», hacia tres tablas: `pedidos` (7 columnas), `productos` (3) y `detalle` (4). Segunda flecha, «3FN: separar las dependencias transitivas», que parte `pedidos` en `pedidos` (`pedido_id, fecha, sucursal_id, cliente_id`), `sucursales` (`sucursal_id, barrio`) y `clientes` (`cliente_id, nombre, correo`). Abajo, una escalera de formas normales (1FN, 2FN, 3FN, la forma normal de Boyce-Codd (*Boyce-Codd normal form*, BCNF) y 4FN) con la altura alcanzada en cada paso.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-diagrama-4))

El resultado son cinco tablas: `sucursales (sucursal_id, barrio)`, `clientes (cliente_id, nombre, correo)`, `productos (producto_id, nombre, categoria)`, `pedidos (pedido_id, fecha, sucursal_id, cliente_id)` y `detalle (pedido_id, producto_id, cantidad, precio_unitario)`. Es, columna por columna, el núcleo de la base de Café Ejemplo (la base separó además la categoría en su propia tabla, para poder anidarlas, y guarda más atributos). Cada hecho está en un solo lugar, y las anomalías del principio desaparecen: el barrio de Puerto se cambia en una fila; Los Cedros existe sin pedidos; borrar el único pedido del cliente 38 no borra al cliente. Con las 5 sucursales, 58 clientes, 21 productos, 1.800 pedidos y 3.237 líneas que aparecen en la planilla, las cinco tablas suman 20.395 celdas contra las 38.844 de la tabla gigante: casi la mitad.

Una frase que se repite en las aulas resume 1NF, 2NF y 3NF: **cada atributo depende de la clave, de toda la clave y de nada más que la clave** (*the key, the whole key, and nothing but the key*), a lo que algunos libros agregan «que Codd me ayude».

## La forma normal de Boyce-Codd y la descomposición sin pérdida

La 3NF deja pasar una rendija: permite que un atributo primo dependa de algo que no es clave. La **forma normal de Boyce-Codd** (*Boyce-Codd normal form*, BCNF, de Raymond Boyce y Edgar Codd, 1974) la cierra.

**Definición 8.7** (forma normal de Boyce-Codd). Una relación $R$ está en **BCNF** si para toda dependencia no trivial $X \to A$ que se cumple en $R$, $X$ es una superclave de $R$.

La diferencia con la 3NF es una sola cláusula: desaparece la salida «o $A$ es primo». Toda relación en BCNF está en 3NF, pero no al revés. Las cinco tablas del final de la sección anterior están en BCNF: en cada una, todo lo que se determina lo determina la clave.

Para llegar a BCNF se **descompone** la relación en dos, pero hay una condición no negociable: partir la tabla **no puede perder ni inventar filas** al volver a reunirla (hacerle un *join*, una reunión). Una **descomposición sin pérdida** (*lossless-join decomposition*) cumple que $R = R_1 \bowtie R_2$.

**Teorema 8.8** (descomposición sin pérdida). Sea $R$ con dependencias $F$ y sea $\{R_1, R_2\}$ una descomposición de $R$. Es sin pérdida si y solo si $(R_1 \cap R_2) \to R_1$ o $(R_1 \cap R_2) \to R_2$ pertenece a $F^+$: los atributos que comparten forman una clave de uno de los dos lados.

La razón es intuitiva. La reunión empareja filas por los atributos comunes: si esos atributos son una clave de $R_1$, cada fila de $R_2$ encuentra exactamente **una** pareja en $R_1$, y no se inventa nada. Si no lo son, cada fila encuentra varias parejas, y salen **tuplas espurias** (*spurious tuples*).

Un ejemplo con la tabla de empleados: separar `(nombre, cargo)` de `(cargo, sucursal_id)` parece natural, pero el atributo común, `cargo`, no es clave de ninguna: hay varios baristas. La base tiene 21 empleados; la reunión de las dos mitades devuelve **98** filas. Las 77 que sobran son combinaciones inventadas: cada barista aparece en cada sucursal que tiene barista. Todo programa que reconstruyera los empleados así daría información falsa sin avisar.

El **algoritmo de descomposición en BCNF** es el que el laboratorio ejecuta paso a paso:

```
mientras exista una relación R_i con una DF X → Y, no trivial, donde X no es superclave de R_i:
    reemplazar R_i por   R_1 = X ∪ Y   y   R_2 = R_i − Y
```

Con el cierre, conviene usar $Y = (X^+ \cap R_i) \setminus X$ para partir de una vez todo lo que $X$ determina. Cada partición es sin pérdida porque $R_1 \cap R_2 = X$ y $X \to R_1$. El algoritmo termina, porque cada paso reemplaza una relación por dos más pequeñas, y siempre devuelve una descomposición en BCNF sin pérdida.

> **Laboratorio interactivo: Descompón paso a paso hasta BCNF y comprueba con una reunión que no se perdió ni se inventó ninguna fila**
>
> Parte de la tabla gigante. En cada paso, elige una dependencia que viole la BCNF y mira cómo la relación se parte en dos. Cuando todo esté en BCNF, pulsa «Reunir y comparar»: el laboratorio crea cada pieza en SQLite con `SELECT DISTINCT`, las reúne de nuevo y cuenta cuántas filas sobran y cuántas faltan respecto de la planilla original (cero y cero). Después prueba «Una partición equivocada», que separa la planilla por un atributo que no es clave, y mira cuántas filas inventadas aparecen.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-lab-3

Una advertencia práctica del laboratorio: los 982 pedidos sin cliente tienen `cliente_id` en `NULL`, y `NULL = NULL` no es verdadero (capítulo 3), así que una reunión interna (`JOIN`) los perdería. El laboratorio reúne con `LEFT JOIN` (capítulo 4), que conserva las filas sin pareja, y no guarda en `clientes` una fila vacía: «sin cliente» es la ausencia de la fila, no un cliente llamado `NULL`.

## Preservar las dependencias: cuándo la BCNF obliga a elegir

La descomposición sin pérdida es obligatoria; hay otra propiedad deseable pero no siempre alcanzable. Una descomposición **preserva las dependencias** (*dependency preserving*) si toda DF de $F$ se puede verificar mirando **una sola** tabla de las resultantes, sin reunirlas. Es lo que permite que la base haga cumplir las reglas con simples `PRIMARY KEY` y `UNIQUE`, tabla por tabla.

Con las cinco tablas de la sección 4 se preservan todas. Pero a veces la BCNF obliga a perder una. Un ejemplo hipotético de la cafetería, que no está en `cafeteria.sql`: el gerente organiza **capacitaciones**. Cada barista recibe, para cada tema, un instructor; y cada instructor da un solo tema (aunque un tema puede tener varios instructores).

```
capacitaciones (empleado_id, tema, instructor_id)

{empleado_id, tema} → instructor_id      (para cada tema, un solo instructor por barista)
instructor_id → tema                      (cada instructor da un solo tema)
```

Hay dos claves candidatas, `{empleado_id, tema}` y `{empleado_id, instructor_id}`: todos los atributos son primos. Por la definición, la tabla está en 3NF (el atributo `tema` es primo) y, sin embargo, `instructor_id → tema` viola la BCNF: `instructor_id` no es superclave. Y hay redundancia real: cada vez que un instructor aparece en una fila, su tema se repite.

Aplicar el algoritmo da `instructores (instructor_id, tema)` y `capacitaciones (empleado_id, instructor_id)`, una descomposición sin pérdida. Pero ya no hay ninguna tabla que contenga `empleado_id` y `tema` juntos: la DF `{empleado_id, tema} → instructor_id` quedó repartida, y la base ya no puede hacerla cumplir con una restricción simple. Se puede registrar al empleado 10 con dos instructores del mismo tema (4 y 5, ambos de «Latte art») y cada tabla, mirada sola, estaría bien.

*Diagrama: **BCNF o conservar las dependencias.** A la izquierda, la tabla `capacitaciones` en tres columnas con tres filas de ejemplo, y debajo las dos dependencias con el atributo redundante resaltado (el tema de cada instructor, repetido). Al centro, la descomposición en BCNF: `instructores (instructor_id, tema)` y `capacitaciones (empleado_id, instructor_id)`, con una línea punteada que une `empleado_id` y `tema` a través de dos tablas y la etiqueta «DF perdida». A la derecha, la tercera salida: conservar el `tema` en `capacitaciones` con una clave foránea (*foreign key*, una columna que apunta a la clave de otra tabla) compuesta `(instructor_id, tema)` hacia `instructores` y `UNIQUE (empleado_id, tema)`.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-diagrama-5))

Hay tres salidas honestas:

1. **Quedarse en 3NF** con la tabla original: conserva la DF y acepta la redundancia del tema.
2. **Ir a BCNF** y hacer cumplir la DF perdida con un disparador (*trigger*, código que la base ejecuta sola ante un cambio) o con una verificación en la aplicación: sin redundancia, pero con una regla que ya no vive en el esquema.
3. **Descomponer y volver a agregar `tema`** en la tabla de capacitaciones, con una clave foránea compuesta hacia `instructores (instructor_id, tema)` y `UNIQUE (empleado_id, tema)`. Se repite una columna, pero la base impide el estado malo.

```
CREATE TABLE instructores (
  instructor_id INTEGER PRIMARY KEY,
  tema          TEXT NOT NULL,
  UNIQUE (instructor_id, tema)
);
CREATE TABLE capacitaciones (
  empleado_id   INTEGER NOT NULL REFERENCES empleados (id),
  instructor_id INTEGER NOT NULL,
  tema          TEXT NOT NULL,
  PRIMARY KEY (empleado_id, instructor_id),
  UNIQUE (empleado_id, tema),
  FOREIGN KEY (instructor_id, tema) REFERENCES instructores (instructor_id, tema)
);
```

Con esta versión, intentar dar al empleado 10 un segundo instructor de «Latte art» falla con `UNIQUE constraint failed: capacitaciones.empleado_id, capacitaciones.tema`. La teoría da el marco de la decisión:

**Teorema 8.9** (3NF siempre se puede, BCNF no siempre). Toda relación tiene una descomposición en 3NF **sin pérdida y que preserva las dependencias**, y se calcula con el algoritmo de síntesis de Bernstein (1976). Toda relación tiene una descomposición en BCNF **sin pérdida**, pero puede no existir una que además preserve las dependencias.

El **algoritmo de síntesis** parte de una **cobertura mínima** de $F$ (*minimal cover*: el conjunto más pequeño de DF equivalente, con lados derechos de un solo atributo y sin atributos sobrantes en los izquierdos), crea una relación por cada lado izquierdo con sus lados derechos y agrega una con una clave candidata si ninguna la contiene. En la práctica la mayoría de los esquemas bien modelados con entidad-relación (capítulo 7) quedan en BCNF y preservan todo, y los casos como el de las capacitaciones aparecen cuando hay dos claves candidatas que se solapan.

## Dependencias multivaluadas y la cuarta forma normal

Hay redundancia que ninguna DF captura. Imagina que se guarda de cada barista las certificaciones que tiene y los turnos que cubre, y que ambas cosas son independientes: la certificación no depende del turno. Es otro ejemplo hipotético.

```
habilidades (empleado_id, certificacion, turno)
```

El barista 10 tiene dos certificaciones (Latte art e Higiene) y cubre dos turnos (mañana y tarde). Como las dos listas son independientes, la tabla debe tener **todas las combinaciones**:

| empleado_id | certificacion | turno |
|---|---|---|
| 10 | Latte art | mañana |
| 10 | Latte art | tarde |
| 10 | Higiene | mañana |
| 10 | Higiene | tarde |
| 12 | Higiene | mañana |
| 12 | Higiene | tarde |
| 12 | Higiene | noche |

No hay ninguna dependencia funcional (la clave es la tabla entera) y, por lo tanto, **está en BCNF**. Sin embargo, el diseño es malo: agregar una certificación al barista 10 obliga a insertar una fila por cada turno que cubre (dos), y quitar un turno obliga a borrar una por cada certificación. Si se olvida una, la tabla afirma algo que no es cierto: que la certificación depende del turno.

**Definición 8.10** (dependencia multivaluada y cuarta forma normal). Sea $R(U)$ y $X, Y \subseteq U$, con $Z = U - X - Y$. $R$ satisface la **dependencia multivaluada** (*multivalued dependency*, DMV) $X \twoheadrightarrow Y$ si para todo par de tuplas $t_1, t_2$ con $t_1[X] = t_2[X]$ existe una tupla $t_3$ con $t_3[X] = t_1[X]$, $t_3[Y] = t_1[Y]$ y $t_3[Z] = t_2[Z]$. Una DMV es **trivial** si $Y \subseteq X$ o $X \cup Y = U$. $R$ está en **cuarta forma normal** (*4NF*) si para toda DMV no trivial $X \twoheadrightarrow Y$, $X$ es una superclave.

En palabras: dado un empleado, el conjunto de sus certificaciones es independiente del conjunto de sus turnos. Aquí, `empleado_id ↠ certificacion` (y por simetría `empleado_id ↠ turno`), y `empleado_id` no es superclave, así que la tabla no está en 4NF. Toda DF es una DMV, y toda relación en 4NF está en BCNF.

**Teorema 8.11** (de Fagin, descomposición y DMV). Sea $R(X, Y, Z)$. Entonces $R = R_1(X, Y) \bowtie R_2(X, Z)$ si y solo si $X \twoheadrightarrow Y$ en $R$ (Fagin, 1977).

La cura es la descomposición que el teorema autoriza: `habilidades_cert (empleado_id, certificacion)` y `habilidades_turno (empleado_id, turno)`. Con los datos del ejemplo, las siete filas de tres columnas pasan a tres filas de dos columnas (las certificaciones) y cinco de dos columnas (los turnos), y agregar una certificación es insertar **una** fila.

*Diagrama: **La cuarta forma normal.** A la izquierda, la tabla `habilidades` con las siete filas del ejemplo y una malla que muestra el producto cruzado: para el barista 10, dos certificaciones por dos turnos son cuatro filas. A la derecha, las dos tablas tras la descomposición: `habilidades_cert` con tres filas y `habilidades_turno` con cinco, y una flecha de reunión que las vuelve a unir en las siete originales. Debajo, un caso de inserción en cada diseño: una certificación nueva cuesta dos filas a la izquierda y una a la derecha.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html#08-diagrama-6))

Las DMV aparecen siempre que una entidad tiene **dos listas independientes**: los teléfonos y los correos de un cliente, las habilidades y los idiomas de un empleado. La señal es una tabla cuya clave es todo, con una columna que se repite en combinación con otra. La solución casi siempre es la que el capítulo 7 ya daba por el camino del modelo entidad-relación: dos atributos multivaluados son dos tablas, no una.

## Desnormalizar a propósito, y por qué el *data warehouse* lo hace (el modelado dimensional está en Ingeniería de datos)

La normalización es el punto de partida, no un dogma. **Desnormalizar** (*denormalize*) es guardar a propósito un dato repetido o calculado, a cambio de leer más rápido, y es legítimo cuando se hace con los ojos abiertos. Conviene distinguir cuatro casos que a veces se confunden:

- **Un hecho distinto, no una copia.** El `precio_unitario` de `detalle_pedido` parece un duplicado de `productos.precio`, pero no lo es: es el precio *de aquel día*. El Capuchino, que costaba 2,50 y pasó a 2,75, aparece a los dos precios en las líneas de detalle, y por eso los totales de enero no cambian en marzo. Ya lo vimos en la dependencia: depende de la pareja, no del producto solo. No es desnormalización: es modelar bien una historia.
- **Una columna derivada.** `clientes.puntos` es la suma de lo gastado en pedidos pagados, en dólares enteros: se puede calcular con una consulta de agregación sobre `pedidos` y `detalle_pedido`. Guardarla evita esa suma cada vez que se muestra el saldo. A cambio, hay que **mantenerla**: cada pedido pagado, anulado o corregido debe actualizarla, o se descuadra. En la base los 60 clientes cuadran hoy; la práctica de abajo muestra cómo se descuadra con una sola venta.
- **Una copia para leer.** Un total del pedido guardado en `pedidos`, o la columna `categoria` copiada en cada línea para no reunir. Es la desnormalización clásica. Funciona si hay un mecanismo que la mantenga: un disparador, una columna generada (`GENERATED`, cuando depende de la misma fila), una vista materializada (*materialized view*, capítulo 5) o un proceso periódico.
- **Un almacén de datos.** El *data warehouse* se diseña desnormalizado a propósito: las tablas de dimensiones guardan el nombre de la categoría, el barrio y el mes dentro de la misma fila, para que los reportes lean sin tantas reuniones. Se puede porque casi no se escribe en él: se carga por lotes desde las bases normalizadas de las que viene, así que la contradicción no puede entrar por una actualización suelta. Cómo se modela está en [Ingeniería de datos, el *data warehouse*](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html).

La regla es **normalizar para escribir y desnormalizar para leer, solo donde se midió que hace falta**. Antes de desnormalizar, hay que haber visto en `EXPLAIN` (capítulo 10) que la reunión es el cuello de botella y que un índice (capítulo 9) no basta. Después, mantener la versión normalizada como la fuente de verdad, mantener la copia con un mecanismo automático, y vigilar el descuadre con una consulta que lo busque, como la de la práctica.

### Práctica (en la terminal): Descuadra a propósito un dato derivado y detéctalo

Vas a comprobar que `clientes.puntos` coincide con lo gastado, simular una venta que no actualiza los puntos y buscar con una consulta el descuadre que produce. La venta se deshace al final: no cambia tu base. Guarda el programa como `puntos.py` dentro de `bd`.

```
import sqlite3

db = sqlite3.connect("cafeteria.db")
DESCUADRE = """
SELECT c.id, c.puntos,
       CAST(COALESCE(SUM(d.cantidad * d.precio_unitario), 0) AS INTEGER) AS gastado
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id AND p.estado = 'pagado'
LEFT JOIN detalle_pedido d ON d.pedido_id = p.id
GROUP BY c.id
HAVING c.puntos <> gastado
"""
print("clientes con puntos descuadrados:", db.execute(DESCUADRE).fetchall())

# Una venta pagada de 3 Capuchinos al cliente 51, que nunca había comprado
db.execute("INSERT INTO pedidos VALUES (9001, 1, 51, 11, '2026-04-01 10:00:00', 'pagado')")
db.execute("INSERT INTO detalle_pedido VALUES (9001, 3, 3, 2.75)")
print("después de la venta:", db.execute(DESCUADRE).fetchall())
db.rollback()
print("después de deshacer:", db.execute(DESCUADRE).fetchall())
```

```
# Windows (PowerShell)
cd bd
python puntos.py

# macOS y Linux
cd bd
python3 puntos.py
```

**Qué observar:** la primera línea sale vacía: los 60 clientes tienen los puntos que les corresponden. Tras la venta aparece una fila, `(51, 0, 8)`: el cliente 51 tiene 0 puntos guardados y 8 dólares gastados (3 × 2,75 = 8,25). La columna derivada se desactualizó sin que ninguna restricción protestara. Tras `rollback` todo vuelve a cuadrar. En producción, el mismo descuadre aparece cuando un proceso olvida actualizar la copia, y la consulta de la práctica es la que se deja programada para encontrarlo. (La consulta usa el alias `gastado` en el `HAVING`, que SQLite admite; PostgreSQL pide repetir la expresión.)

> **Un caso real.** **El total que no cuadraba.** Un equipo de una tienda en línea guardó el total de cada pedido en la tabla de pedidos «para no sumar las líneas cada vez». Funcionó dos años. Después, un cambio de precio con descuentos actualizó las líneas desde un proceso nuevo y no el total; el soporte empezó a recibir reclamos de facturas distintas de lo que mostraba la pantalla. Corregir las facturas fue un trabajo manual, y la solución final fue doble: el total se volvió una vista materializada que se recalcula, y una consulta nocturna compara el total guardado con la suma de las líneas y avisa si no coinciden. La lección no es «no desnormalices», sino «cada copia necesita un dueño y un vigilante».

## La idea clave

Una tabla que mezcla hechos de cosas distintas los repite, y esa repetición produce las **anomalías** de inserción, actualización y borrado. Las **dependencias funcionales** ($X \to Y$) dicen qué determina qué: son reglas del negocio que los datos solo pueden refutar. Los **axiomas de Armstrong** (reflexividad, aumento y transitividad) son sólidos y completos, y el **cierre** $X^+$ los vuelve un algoritmo que decide si una DF se deduce y encuentra las **claves**. Las formas normales son una escalera: **1NF** (valores atómicos), **2NF** (sin dependencias de media clave), **3NF** (sin dependencias transitivas) y **BCNF** (todo lo que se determina lo determina una superclave). Se llega a ellas con descomposiciones **sin pérdida**, cuyo criterio es que los atributos comunes sean clave de un lado; la 3NF siempre se alcanza preservando las dependencias, y la BCNF a veces obliga a elegir. La **4NF** trata las **dependencias multivaluadas**, dos listas independientes en una tabla. Desnormalizar es válido solo con un mecanismo que mantenga la copia y una consulta que vigile el descuadre. Cada hecho se guarda en un solo lugar: así un cambio no puede dejar la base contradiciéndose.

## Pruébate

### Pruébate

- **¿Qué anomalías produce la tabla gigante de pedidos y por qué?**
  Respuesta: Actualización (cambiar el barrio de Puerto exige tocar 705 filas y una omisión deja datos contradictorios), inserción (no se puede registrar la sucursal Los Cedros sin un pedido) y borrado (borrar el único pedido de un cliente borra al cliente). Vienen de mezclar en una fila hechos de sucursales, clientes, productos y pedidos.
- **¿Qué significa $X \to Y$ y por qué los datos no pueden demostrarla?**
  Respuesta: Que dos filas con el mismo valor de $X$ tienen el mismo de $Y$, siempre. Es una regla del negocio sobre todas las instancias posibles; los datos de hoy solo pueden refutarla con un contraejemplo, y que hoy no haya uno no garantiza que mañana no llegue.
- **Calcula $\{\text{pedido\_id}\}^+$ con las dependencias del capítulo. ¿Es superclave?**
  Respuesta: Contiene la fecha, `sucursal_id`, `cliente_id`, y de ahí `sucursal_barrio`, `cliente_nombre` y `cliente_correo`: siete atributos de doce. No es superclave, porque le faltan los del producto y las cantidades.
- **¿Por qué `capacitaciones (empleado_id, tema, instructor_id)` está en 3NF pero no en BCNF, y qué se pierde al descomponerla?**
  Respuesta: Porque `instructor_id → tema` tiene un lado izquierdo que no es superclave, pero `tema` es primo (está en una clave), y la 3NF lo admite. La descomposición sin pérdida en dos tablas deja `empleado_id` y `tema` en tablas distintas, y la dependencia `{empleado_id, tema} → instructor_id` ya no se puede verificar en una sola.
- **¿En qué se diferencia una dependencia multivaluada de una funcional, y cuándo se usa la 4NF?**
  Respuesta: Una DF fija un valor; una DMV fija un conjunto de valores independiente del resto de las columnas. Se usa la 4NF cuando una entidad tiene dos listas independientes (certificaciones y turnos) en una misma tabla, y se parte en una tabla por lista.
- **¿Cuándo es razonable desnormalizar, y qué se necesita para hacerlo bien?**
  Respuesta: Cuando la lectura es crítica y se midió que las reuniones son el cuello de botella. Se necesita un mecanismo que mantenga la copia (disparador, columna generada, vista materializada o proceso) y una consulta que detecte el descuadre.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula una cobertura mínima paso a paso (reducir lados derechos, quitar atributos sobrantes, quitar DF redundantes)?
   Pista: busca «minimal cover canonical cover functional dependencies algorithm».
2. ¿Qué es la quinta forma normal (5NF, también llamada *project-join normal form*, PJNF) y qué es una dependencia de reunión?
   Pista: busca «fifth normal form project-join normal form join dependency».
3. ¿Qué es la sexta forma normal y para qué se usa en bases con historial («temporales»)?
   Pista: busca «sixth normal form anchor modeling temporal».
4. ¿Por qué se dice que `NULL` complica las dependencias funcionales y las formas normales?
   Pista: busca «null values functional dependencies SQL semantics».
5. ¿Qué son las columnas generadas (`GENERATED ALWAYS AS`) en PostgreSQL y SQLite y qué límites tienen frente a una vista materializada?
   Pista: busca «PostgreSQL generated columns stored vs materialized view».

## Para saber más

### Para saber más

- [Codd, «A Relational Model of Data for Large Shared Data Banks» (1970)](https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf) · el artículo original, con la idea de atomicidad de los dominios y de la normalización, en inglés
- [Armstrong's axioms, Wikipedia](https://en.wikipedia.org/wiki/Armstrong%27s_axioms) · los axiomas, las reglas derivadas y el cierre, en inglés
- [Boyce–Codd normal form, Wikipedia](https://en.wikipedia.org/wiki/Boyce%E2%80%93Codd_normal_form) · la definición, el ejemplo de los instructores y la descomposición, en inglés
- [Fourth normal form, Wikipedia](https://en.wikipedia.org/wiki/Fourth_normal_form) · las dependencias multivaluadas y el ejemplo de la cuarta forma normal, en inglés
- [Silberschatz, Korth y Sudarshan, Database System Concepts](https://db-book.com/) · los capítulos de diseño relacional, con dependencias funcionales, descomposición y formas normales, en inglés

---

# Almacenamiento e índices

*Una consulta por el número de pedido tarda casi lo mismo en una tabla de mil filas que en una de mil millones, si hay un índice. Sin él, hace millones de veces más trabajo. Este capítulo abre la caja: cómo se guarda una tabla en páginas de 8 KiB, por qué un árbol B+ de tres o cuatro niveles basta para millones de filas, cuándo conviene un índice hash, compuesto, de cobertura o parcial, y cuánto cuesta mantenerlos cuando se escribe.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html.

El material de Computación está en proceso de curado: puede tener errores.

## El índice de un libro como analogía: no leer todo para encontrar una página

Hasta aquí el curso trató la base de datos como una caja que responde. Este capítulo la abre. Empecemos por una pregunta del gerente de Café Ejemplo: «¿qué pedidos ha hecho la clienta 15?». La tabla `pedidos` tiene 1.800 filas, y encontrar las de la clienta 15 es instantáneo. ¿Y si fueran mil millones? El motor tendría que mirar las mil millones de filas, una por una, para quedarse con las pocas que cumplen.

> **Imagínalo así.** Piensa en un libro de 800 páginas y en la pregunta «¿en qué páginas se habla de la inflación?». Sin ayuda, hojeas el libro entero, página por página: eso es un **recorrido completo** (*full scan*). Con el **índice analítico** del final, vas a la letra I, encuentras «inflación: 112, 340, 517» y abres esas tres páginas. El índice no contiene el libro: contiene **las palabras ordenadas y, junto a cada una, dónde encontrarla**. Es pequeño, está ordenado, y por eso se busca rápido. A cambio, alguien tuvo que construirlo, y si el autor agrega un capítulo hay que actualizarlo.

Un **índice** (*index*) de una base de datos es exactamente eso: una estructura aparte, ordenada por una o varias columnas, que guarda cada valor junto con la dirección de la fila donde está. La tabla no cambia; el índice es una copia ordenada y compacta de una parte de ella. Se crea con la orden `CREATE INDEX` (*create index*, «crear índice»), que se presenta aquí por primera vez; el [capítulo 6](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html) trató las demás órdenes que definen una base:

```
CREATE INDEX pedidos_cliente_idx ON pedidos (cliente_id);
```

El resultado de la consulta es el mismo con índice y sin él: lo único que cambia es **cuánto trabajo** hace el motor. Ese trabajo se mide en **páginas leídas** (a continuación se explica qué es una página), porque leer del disco, o aun de la memoria, es lo caro. Un índice es una apuesta: pagas espacio y tiempo de escritura para que ciertas lecturas cuesten unas pocas páginas en vez de miles. El capítulo termina con el precio de esa apuesta; antes hace falta entender cómo se guarda una tabla.

## Cómo se guarda una tabla: páginas, filas y el archivo de montículo

El motor no lee ni escribe fila por fila. Divide el almacenamiento en bloques de tamaño fijo llamados **páginas** (*pages*): 8 KiB en PostgreSQL, 4 KiB por omisión en SQLite, 16 KiB en MySQL con InnoDB. La **página es la unidad de entrada y salida**: para leer una fila, el motor trae la página entera a la memoria, y para cambiarla, escribe la página entera. Es el mismo principio de la [memoria virtual y la paginación](https://aaramirez.github.io/sistemas-operativos/09-memoria-virtual.html), una capa más arriba.

Una tabla es entonces un archivo de páginas. En PostgreSQL se llama **archivo de montículo** (*heap file*): las filas están en el orden en que cupieron, sin ordenar. La tabla `pedidos` de Café Ejemplo ocupa **14 páginas**, unas 129 filas por página; `detalle_pedido`, 21; `clientes` y `productos`, una cada una.

*Diagrama: **Una tabla es un archivo de páginas.** Arriba, el archivo de `pedidos` como una fila de 14 páginas numeradas de 0 a 13. Abajo, la página 0 ampliada: un encabezado de 24 bytes, un arreglo de ranuras que crece desde el inicio hacia la derecha, el espacio libre en medio y las filas (los pedidos 1001, 1002 y 1003) apiladas desde el final hacia atrás. Cada ranura apunta a una fila, y la dirección de una fila es el par «página, ranura».* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-diagrama-1))

Dentro de cada página, el diseño más común se llama de **páginas con ranuras** (*slotted pages*). Un encabezado guarda datos de control. Después viene un arreglo de **ranuras** (*line pointers* en PostgreSQL): cada una dice en qué posición de la página empieza una fila y cuánto mide. Las filas se escriben desde el final de la página hacia el inicio, y el arreglo de ranuras crece desde el inicio hacia el final; el espacio libre queda en el centro. La página está llena cuando los dos se encuentran.

La razón de las ranuras es una indirección útil. La **dirección de una fila** es el par (número de página, número de ranura), llamado **TID** (*tuple identifier*) en PostgreSQL. Si hay que mover una fila dentro de su página (para compactar el espacio de las borradas), solo cambia el contenido de la ranura: el TID sigue valiendo, y los índices que lo guardan no se enteran. El primer pedido de la base, el 1001, está en la página 0, ranura 1: su TID es (0, 1).

¿Qué pasa al borrar o modificar? En PostgreSQL, un `DELETE` solo **marca** la fila como muerta, y un `UPDATE` escribe una versión nueva y marca la vieja (el motivo está en el [capítulo 12](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html), sobre el control de concurrencia multiversión, MVCC, *multiversion concurrency control*). El espacio se recupera después con `VACUUM` (*vacuum*, «aspirar»: la limpieza que devuelve el espacio de las filas muertas). Una fila muy larga (un texto de varios KiB) no cabe en una página, así que PostgreSQL la guarda aparte, en un mecanismo llamado TOAST (*The Oversized-Attribute Storage Technique*). Para este capítulo basta con saber que la unidad es la página.

Esto responde la pregunta de dónde se pierde el tiempo. Cuando la clienta 15 pide sus pedidos, el motor, sin índice, hace un **recorrido secuencial** (*sequential scan*): lee las 14 páginas de `pedidos`, mira las 1.800 filas y se queda con 44. En una tabla de un millón de filas hipotética, serían 12.500 páginas.

## El árbol B+: nodos anchos, hojas enlazadas y altura de tres o cuatro niveles para millones de filas

Un índice ordenado se puede guardar de muchas maneras. Un arreglo ordenado se busca con búsqueda binaria, pero insertar una llave obliga a correr todo lo que viene después. Un [árbol binario de búsqueda](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html) inserta bien, pero es **alto**: un millón de llaves son unos 20 niveles, y si cada nivel es una lectura de disco, son 20 lecturas. Un disco, y también la memoria, premia lo contrario: pocas lecturas, cada una grande.

La respuesta que usan casi todos los motores desde los años setenta es el **árbol B** (*B-tree*, de Bayer y McCreight, 1972) y su variante, el **árbol B+** (*B+ tree*; la descripción canónica es el artículo de Comer, 1979, «The Ubiquitous B-Tree»). La idea es hacer cada nodo **tan ancho como una página**. En lugar de dos hijos, un nodo tiene cientos. El árbol resultante es ancho y bajo.

*Diagrama: **Un árbol B+ sobre el id de los pedidos.** La raíz tiene la llave 2000 y apunta a dos nodos internos, con las llaves 1500 y 2400. Abajo hay cuatro hojas enlazadas de izquierda a derecha, con los ids de 1001 a 1499, de 1500 a 1999, de 2000 a 2399 y de 2400 a 2800. Cada llave de una hoja guarda el TID de su fila, que apunta a la página de la tabla. En azul, la ruta de la búsqueda del pedido 2000. Los nodos dibujan pocas llaves para caber; en PostgreSQL guardan cientos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-diagrama-2))

Las reglas del árbol B+ son pocas:

- **Las llaves están ordenadas** dentro de cada nodo, y cada llave de un nodo interno es una **señal de tráfico**: «a la izquierda, lo menor que 2000; a la derecha, lo igual o mayor».
- **Todas las hojas están a la misma profundidad.** El árbol crece por la raíz, no por las hojas; por eso se dice que está **balanceado** (*balanced*) y que ninguna búsqueda es mucho más larga que otra.
- **Solo las hojas guardan los datos del índice**, es decir, cada llave con el TID de su fila. Los nodos internos solo guardan llaves que dirigen la búsqueda. Esa es la diferencia con el árbol B original, que guardaba datos también en los internos, y es lo que permite meter más llaves por nodo interno: de ahí el abanico.
- **Las hojas están enlazadas** entre sí, en orden. Una búsqueda de rango (`BETWEEN`, `>=`) baja una sola vez hasta la primera hoja y luego **camina por los enlaces** sin volver a subir. También por eso un índice B+ sirve para `ORDER BY`.
- **Cada nodo está lleno al menos a la mitad** (salvo la raíz). Esa condición mantiene el árbol ancho y evita que se llene de nodos casi vacíos.

### Buscar y crecer

**Buscar** el pedido 2000 es descender: en la raíz se compara con la llave (2000 ≥ 2000: a la derecha), en el nodo interno con 2400 (2000 < 2400: a la izquierda), y se llega a la hoja que contiene el 2000 junto con su TID. Con ese TID se lee **una** página de la tabla. El total es la altura del árbol más uno.

**Insertar** una llave nueva se hace así: se desciende hasta la hoja que le toca y se acomoda en su lugar. Si cabe, listo. Si la hoja está llena, **se divide** (*split*) en dos hojas con la mitad de llaves cada una, y la llave que separa las dos mitades se **copia** al nodo padre como nueva señal; en la hoja se queda, porque las hojas guardan todos los datos. Solo cuando se divide un nodo interno la llave del medio **sube** de verdad y deja de estar abajo. Si el padre también estaba lleno, se divide él, y así hacia arriba. Si se divide la raíz, nace una raíz nueva y el árbol **crece un nivel**. El árbol no se desbalancea: siempre crece desde arriba. Es lo que muestra el laboratorio.

> **Laboratorio interactivo: Árbol B+ en vivo: inserta llaves, mira dividirse los nodos y sigue una búsqueda de la raíz a la hoja**
>
> Cada nodo guarda hasta 3 llaves (en PostgreSQL, cientos). Inserta 1045, 1046, 1047 y 1048, una por una, y mira lo que pasa: el 1046 divide una hoja (su llave de corte se copia al padre y se queda en la hoja); el 1048 divide otra hoja, luego el nodo de arriba (ahí la llave sí sube) y el árbol crece un nivel. Busca después una llave que exista y una que no: el camino lee una página por nivel. Cambia a 4 o 5 llaves por nodo y repite las mismas cuatro inserciones: las divisiones llegan en otros momentos y la altura no cambia.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-lab-1

La altura crece muy despacio. Con **abanico** (*fan-out*) $f$, es decir, con $f$ llaves por nodo, un árbol de altura $h$ tiene hasta $f^h$ llaves. A la inversa, para $N$ llaves bastan

$$
h = \lceil \log_f N \rceil
$$

niveles. Con las cifras de una **tabla hipotética de un millón de pedidos**, a 80 filas por página de 8 KiB, la tabla ocupa 12.500 páginas. Si el índice tiene unas 300 llaves por nodo, $300^2 = 90.000 < 1.000.000 \le 300^3$, así que el árbol tiene **tres niveles**: la raíz, unas doce páginas intermedias y unas 3.334 hojas. Buscar un pedido lee 3 páginas de índice y 1 de la tabla: **4 lecturas contra 12.500** del recorrido completo. Con mil millones de filas (mil veces más) el árbol pasa a **cuatro niveles** ($300^3 = 27.000.000 < 10^9 \le 300^4$): 5 lecturas, mientras el recorrido completo ya serían 12,5 millones de páginas.

*Diagrama: **Por qué el árbol es tan bajo (cifras hipotéticas).** Una tabla imaginaria de un millón de pedidos ocupa 12.500 páginas. Su índice, con unas 300 llaves por nodo, tiene la raíz (1 página), un nivel intermedio de unas 12 páginas y las hojas, de unas 3.334 páginas. Los cuatro pasos de una búsqueda aparecen a la derecha: raíz, nivel intermedio, hoja con el TID y página de la fila. Abajo, dos barras comparan las 4 páginas leídas con el índice y las 12.500 del recorrido completo. Al pie, la cuenta de la altura: con mil millones de filas el árbol pasa a 4 niveles y 5 lecturas.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-diagrama-3))

> **Laboratorio interactivo: Con y sin índice: busca un pedido entre un millón y cuenta las páginas leídas en cada caso**
>
> La tabla es hipotética: 80 filas por página y una altura que depende del abanico del índice. Elige «un pedido por su id» y compara 4 páginas contra 12.500. Sube las filas que devuelve la consulta hasta una cuarta parte de la tabla y mira en qué punto el índice deja de ganar: devolver muchas filas por un índice, una visita a la tabla por cada una, cuesta más que leerla entera en orden. Cambia las filas de la tabla a mil millones y mira cuántos niveles más necesita el árbol.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-lab-2

Con la base real de Café Ejemplo, en PostgreSQL, la clave primaria de `pedidos` ocupa 7 páginas (la metapágina, *metapage*, la página 0 con los datos de control del índice; la raíz y cinco hojas) y una búsqueda por `id` hace un `Index Scan using pedidos_pkey` que lee 3 páginas: la raíz, la hoja y la página de la fila. El índice de `detalle_pedido` ocupa 11. Dos hechos más que importan en la práctica: las **claves primarias** y las columnas `UNIQUE` ya tienen su índice B+, creado por el motor para poder comprobar que no se repiten; y en PostgreSQL y SQLite una **clave foránea no crea índice** en el lado que la declara: si buscas muchas veces las filas de `pedidos` por `cliente_id`, tendrás que crearlo tú.

### Práctica (en la terminal): Crea un índice sobre la base de Café Ejemplo y mira cuánto pesa

Vas a pedirle a SQLite el plan de una consulta antes y después de crear un índice, y a medir el tamaño del archivo de la base de Café Ejemplo (`cafeteria.db`). Necesitas Python 3, que ya trae SQLite (también puedes usar la línea de órdenes de `sqlite3`). Trabaja en la carpeta `bd` de tu carpeta personal.

**Solo si todavía no tienes `cafeteria.db`** (la práctica del capítulo 1 la deja lista), descarga la base y cárgala con estos comandos; si ya la tienes, salta al bloque siguiente, desde la carpeta `bd`.

```
# Windows (PowerShell)
mkdir bd
cd bd
curl.exe -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
python -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"

# macOS y Linux
mkdir -p bd
cd bd
curl -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
python3 -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"
```

Con `cafeteria.db` lista, estando en la carpeta `bd`, ejecuta estos dos comandos: el primero muestra el tamaño y el plan antes del índice; el segundo crea el índice y muestra el plan después.

```
# Windows (PowerShell)
python -c "import sqlite3; db=sqlite3.connect('cafeteria.db'); print(db.execute('PRAGMA page_size').fetchone(), db.execute('PRAGMA page_count').fetchone()); print(db.execute('EXPLAIN QUERY PLAN SELECT * FROM pedidos WHERE cliente_id = 15').fetchall())"
python -c "import sqlite3; db=sqlite3.connect('cafeteria.db'); db.execute('CREATE INDEX IF NOT EXISTS idx_pedidos_cliente ON pedidos(cliente_id)'); db.commit(); print(db.execute('PRAGMA page_count').fetchone()); print(db.execute('EXPLAIN QUERY PLAN SELECT * FROM pedidos WHERE cliente_id = 15').fetchall())"

# macOS y Linux
python3 -c "import sqlite3; db=sqlite3.connect('cafeteria.db'); print(db.execute('PRAGMA page_size').fetchone(), db.execute('PRAGMA page_count').fetchone()); print(db.execute('EXPLAIN QUERY PLAN SELECT * FROM pedidos WHERE cliente_id = 15').fetchall())"
python3 -c "import sqlite3; db=sqlite3.connect('cafeteria.db'); db.execute('CREATE INDEX IF NOT EXISTS idx_pedidos_cliente ON pedidos(cliente_id)'); db.commit(); print(db.execute('PRAGMA page_count').fetchone()); print(db.execute('EXPLAIN QUERY PLAN SELECT * FROM pedidos WHERE cliente_id = 15').fetchall())"
```

**Qué observar:** en una base recién cargada, la primera salida trae `(4096,)`, el tamaño de página de SQLite, y `(62,)`, el número de páginas de toda la base (si ya tenías `cafeteria.db` con otros índices u otros cambios, tus cifras serán distintas); el plan dice `SCAN pedidos` (recorre toda la tabla). Tras crear el índice, el archivo pasa a `(67,)` en una base recién cargada: **cinco páginas más**, el espacio del índice, y el plan cambia a `SEARCH pedidos USING INDEX idx_pedidos_cliente (cliente_id=?)`. Con 1.800 filas la diferencia de tiempo no se nota; lo que se ve es el cambio de camino, que en un millón de filas es la diferencia entre segundos y milisegundos.

## Índices hash y cuándo sirven

El árbol no es la única forma de buscar rápido. Una **tabla hash** (*hash table*, el tema del capítulo de [tablas hash](https://aaramirez.github.io/algoritmos/05-tablas-hash.html) de Algoritmos) convierte la llave en un número con una **función hash** (*hash function*) y lo usa para elegir un **cubo** (*bucket*) donde guardar el valor. Buscar una llave es calcular el cubo y mirar solo ahí: una operación, sin importar el tamaño. Un **índice hash** (*hash index*) hace lo mismo con el TID de las filas.

*Diagrama: **Un índice hash sobre el correo.** La función hash convierte `simon.rios@correo.example` en un número, y ese número elige uno de cuatro cubos. Cada cubo guarda pares de valor y TID, y para buscar un correo exacto basta mirar su cubo. Una búsqueda por rango o por prefijo no se puede hacer, porque los correos vecinos en el alfabeto quedan en cubos que no tienen relación entre sí.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-diagrama-4))

La ventaja del hash es la velocidad en el mejor caso: una búsqueda por igualdad, sin bajar niveles. Las desventajas son concretas, y por eso el B+ gana la mayoría de los casos:

- **Solo sirve para igualdad** (`=`). No ordena, así que no sirve para `<`, `>`, `BETWEEN`, `ORDER BY` ni `LIKE 'sim%'`. Un árbol B+ sirve para todo eso con casi la misma velocidad en igualdad.
- **Una columna a la vez.** No hay un índice hash útil para prefijos de varias columnas, como se verá en la sección siguiente.
- **Crecer cuesta.** Cuando los cubos se llenan hay que redistribuirlos, y el costo se paga en el momento menos oportuno.

PostgreSQL ofrece `CREATE INDEX … USING hash`, que desde la versión 10 sí es seguro ante caídas, aunque rara vez gana al B+. Lo que sí es corriente es el hash **dentro** del motor: la reunión por hash del [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html) usa una tabla hash temporal, en memoria, para cada consulta. En los sistemas de memoria y de clave-valor (como Redis, en el [capítulo de cachés](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html) de Backend) el hash es el índice principal. En una base relacional, el B+ es el índice por omisión de casi todos los motores.

## Índices compuestos y el orden de las columnas

Un índice puede cubrir **varias columnas** a la vez: un **índice compuesto** (*composite index*, *multicolumn index*). Se ordena por la primera columna, y dentro de cada valor igual, por la segunda, y así. Es como una guía telefónica, que ordena por apellido y, dentro de cada apellido, por nombre.

```
CREATE INDEX pedidos_sucursal_fecha ON pedidos (sucursal_id, fecha);
```

Y aquí está lo más importante del capítulo para quien escribe consultas: **el orden de las columnas decide qué consultas puede usar el índice.** En la guía telefónica, buscar a todos los «Salazar» es instantáneo, y buscar a todos los «Carlos» sin saber el apellido obliga a leerla entera. Para un índice $(a, b)$ vale la **regla del prefijo izquierdo** (*leftmost prefix rule*): el índice sirve para posicionarse cuando la consulta fija las columnas **empezando por la izquierda**, con igualdades, y a lo sumo una columna con un rango, al final.

| Consulta sobre `pedidos` | Índice `(sucursal_id, fecha)` | Índice `(fecha, sucursal_id)` |
|---|---|---|
| `WHERE sucursal_id = 3` | sí: un tramo contiguo | no hay tramo contiguo: las sucursales están repartidas entre todas las fechas |
| `WHERE fecha >= '2026-03-31'` | no hay tramo contiguo: las fechas están repartidas entre todas las sucursales | sí: un tramo contiguo |
| las dos condiciones juntas | sí: un tramo exacto | sí, pero lee las filas de todas las sucursales de ese rango y descarta las que no son de la 3 |
| `WHERE sucursal_id = 3 ORDER BY fecha` | sí, y además ya sale en orden | recorre el índice y filtra |

Una **regla práctica** para el orden de las columnas: primero las que se comparan por **igualdad**, y al final la que se comparan por **rango**. Las igualdades acotan el índice a un tramo, y el rango recorre dentro de él.

*Diagrama: **El orden de las columnas decide qué filas quedan juntas.** Ocho pedidos reales de los días 30 y 31 de marzo, guardados en dos índices con el mismo contenido y distinto orden. La consulta pide la sucursal 3 con fecha desde el 31 de marzo (`sucursal_id = 3 AND fecha >= …`). En el índice `(sucursal_id, fecha)`, las dos filas que cumplen quedan juntas, al final: se leen 2 para devolver 2. En el `(fecha, sucursal_id)`, el rango de fecha cubre cuatro entradas seguidas y solo dos son de la sucursal 3: se leen 4 para devolver 2.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-diagrama-5))

> **Laboratorio interactivo: Índice compuesto: cambia el orden de las columnas y mira qué consultas lo pueden usar**
>
> Elige uno de cuatro índices y una de cinco consultas. Las 44 entradas son pedidos reales de los días 30 y 31 de marzo, en el orden en que quedan guardadas. Mira cuántas entradas recorre el índice y cuántas cumplen. Con `(sucursal_id, fecha)` y la consulta de las dos condiciones, el tramo es exacto; con `(fecha, sucursal_id)`, sobran filas. Elige `WHERE fecha >= …` con el índice `(sucursal_id, fecha)` y mira por qué no hay un tramo.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-lab-3

La regla del prefijo izquierdo tiene un matiz. Sin saltos no hay un tramo contiguo, pero un **recorrido de saltos** (*skip scan*) puede ir de un valor de la primera columna al siguiente y buscar en cada uno la condición de la segunda. Lo hace PostgreSQL desde la versión 18, y SQLite cuando tiene estadísticas (`ANALYZE`). Con la base de Café Ejemplo en PostgreSQL 19, `WHERE fecha >= '2026-03-31'` sobre un índice `(sucursal_id, fecha)` hace 6 búsquedas en el índice, una por sucursal (`Index Searches: 6`). Solo compensa si la primera columna tiene pocos valores distintos; con muchos, los saltos no ayudan. Por eso la regla sigue valiendo como guía: la primera columna es la que abre la puerta. Una consecuencia: un índice `(a, b)` ya cubre las búsquedas solo por `a`, así que casi nunca hace falta además un índice solo por `a`.

## Índices de cobertura, parciales y sobre expresiones

Tres variantes que resuelven problemas específicos.

### Cobertura: no tocar la tabla

Un índice de **cobertura** (*covering index*) contiene **todas las columnas que la consulta necesita**, de modo que el motor responde sin leer la tabla. En PostgreSQL se llama **recorrido solo por índice** (*index-only scan*). La consulta que trae `cliente_id` y `fecha` de los pedidos de la clienta 15 necesita solo esas dos columnas. Con un índice normal sobre `cliente_id`, el motor encuentra los TID y luego visita la tabla por cada fila, a leer `fecha`. Con un índice que **incluye** la columna `fecha`, el dato ya está en la hoja:

```
CREATE INDEX pedidos_cliente_cobertura ON pedidos (cliente_id) INCLUDE (fecha);
```

La cláusula `INCLUDE` (de PostgreSQL desde la versión 11, y de SQL Server) agrega columnas a la hoja sin usarlas para ordenar. En la prueba con la base de Café Ejemplo el plan pasó a `Index Only Scan using pedidos_cliente_cobertura`, con `Heap Fetches: 0`: ninguna visita a la tabla. Hay una condición: PostgreSQL necesita saber que las filas de una página son visibles para todos (lo anota `VACUUM` en el **mapa de visibilidad**, *visibility map*); si no, tiene que visitar la tabla de todos modos. En SQLite, el mismo efecto aparece como `USING COVERING INDEX` cuando el índice incluye todas las columnas pedidas, por ejemplo uno sobre `(cliente_id, fecha)`.

### Parciales: indexar solo lo que importa

Un índice **parcial** (*partial index*) indexa solo las filas que cumplen una condición. Si lo que se busca casi siempre son los pedidos anulados, que son 35 de 1.800, ¿para qué indexar los otros 1.765?

```
CREATE INDEX pedidos_anulados ON pedidos (fecha) WHERE estado = 'anulado';
```

En PostgreSQL este índice ocupó **2 páginas**, contra 9 de uno completo sobre `(fecha, sucursal_id)`. El motor lo usa cuando la consulta repite la condición (`WHERE estado = 'anulado' AND fecha >= …`). Es un truco muy usado para «las filas pendientes» de una cola, o para hacer **única** una columna solo entre las filas activas.

### Sobre expresiones: indexar el resultado de una función

Un índice sobre una **expresión** (*expression index*, *functional index*) guarda el resultado de aplicar una función a la columna. Si se busca a los clientes por correo sin distinguir mayúsculas, la consulta `WHERE lower(correo) = '…'` no puede usar el índice de `correo`, porque el índice ordena los correos tal cual y no sus versiones en minúscula. La solución es indexar la expresión misma:

```
CREATE INDEX clientes_correo_minusculas ON clientes (lower(correo));
```

Con él, SQLite pasa de recorrer la tabla (`SCAN`) a buscar por el índice (`SEARCH … USING INDEX`). PostgreSQL también lo admite, pero con la tabla chica de Café Ejemplo (`clientes` cabe en 1 página) el optimizador sigue con `Seq Scan` tras `ANALYZE`: leer una página cuesta menos que bajar por el índice. El índice vale en tablas grandes. La consulta debe escribir la **misma expresión**, `lower(correo)`, no `correo`. El [capítulo 10](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html) vuelve sobre este tema: una función aplicada a una columna es la causa más común de que un índice no se use.

## Índices agrupados y no agrupados

Hasta ahora todos los índices han sido **no agrupados** (*non-clustered*, *secondary*): una estructura aparte, con las llaves y los TID, mientras la tabla queda en el orden de llegada. Cada fila encontrada por el índice cuesta una visita a la tabla, y si las filas están desperdigadas, cada visita es a una página distinta.

Un **índice agrupado** (*clustered index*) cambia esto: **la tabla misma se guarda ordenada** por la llave, y las hojas del árbol son las propias filas, no punteros a ellas. Así, las filas con llaves vecinas están en páginas vecinas: una búsqueda por rango lee páginas seguidas, y no hace falta el salto del TID. Cada tabla solo puede tener **un** orden físico, así que solo puede tener un índice agrupado.

Cada motor lo resuelve a su manera:

- **MySQL con InnoDB** y **SQL Server** agrupan la tabla por la clave primaria (en SQL Server se puede elegir otro índice). Los índices secundarios guardan, en lugar de un TID, la **clave primaria** de la fila: buscar por un índice secundario es hacer dos recorridos de árbol.
- **PostgreSQL** solo tiene el montículo, sin orden. La orden `CLUSTER` ordena la tabla una vez según un índice, pero el orden **no se mantiene**: las filas nuevas van donde haya espacio. Por eso se dice que PostgreSQL «no tiene índice agrupado».
- **SQLite** guarda cada tabla como un árbol B ordenado por un número interno, el `rowid`; con `WITHOUT ROWID`, el árbol se ordena por la clave primaria.

La diferencia se ve cuando se buscan varias filas con llaves vecinas. En el ejemplo del cliente 15 (una igualdad, no un rango), las 44 filas están dispersas por 13 de las 14 páginas de `pedidos`: el índice por `cliente_id` apunta bien, pero leer esas filas toca casi toda la tabla. PostgreSQL usó un recorrido de mapa de bits (*bitmap scan*) que primero junta todos los TID, los ordena por página y visita cada página una sola vez, y aun así leyó 13 páginas de la tabla más 2 del índice, 15 en total, contra 14 del recorrido completo. **En una tabla de 14 páginas un índice no gana nada;** gana cuando las filas buscadas son pocas respecto del total de páginas, como las 4 lecturas (3 del índice y 1 de la tabla) contra 12.500 del ejemplo del millón. Si `pedidos` estuviera agrupada por `cliente_id`, esas 44 filas quedarían juntas en una o dos páginas, y lo mismo vale para un rango (`BETWEEN`) sobre la llave de agrupamiento. El efecto de devolver muchas filas es lo que muestra el laboratorio de «con y sin índice», que está más arriba: pruébalo con muchas filas devueltas.

## El precio de un índice: escrituras más lentas y espacio en disco; árboles LSM en una sección

Un índice no es gratis, y por eso no se crean «por si acaso». Cada índice trae dos costos:

- **Espacio.** El índice de `cliente_id` en la base de Café Ejemplo ocupó 4 páginas de PostgreSQL, y los dos índices compuestos de arriba, 9 cada uno, contra 14 páginas de la tabla: casi tanto como los datos. En SQLite, el índice del ejemplo sumó cinco páginas a las 62 de toda la base.
- **Tiempo de escritura.** Cada `INSERT` debe agregar una entrada en **cada** índice de la tabla; cada `DELETE`, quitarla; y cada `UPDATE` de una columna indexada, cambiarla de lugar. Si hay que dividir una hoja, es más trabajo todavía. Una tabla con diez índices hace once escrituras por cada fila nueva: la de la tabla y diez de los índices.
- **El orden de las llaves nuevas.** Si cada fila nueva trae una llave creciente (un número de secuencia, una fecha), las inserciones caen siempre en la hoja del extremo derecho, que se mantiene en memoria. Si la llave es de orden aleatorio, como un **UUID** (*universally unique identifier*, identificador único universal) de la versión 4, las inserciones se reparten por **todo** el árbol: cada una toca una hoja distinta, que hay que traer a memoria; se provocan más divisiones y quedan hojas medio vacías. Una llave que crece con el tiempo, como un UUID de la versión 7 o una secuencia, evita casi todo eso.

La regla es crear índices **para las consultas que de verdad se hacen**: los de las claves foráneas que se recorren, los de las columnas que filtran o ordenan con frecuencia, los de los `JOIN` lentos. Y revisar de vez en cuando cuáles no se usan (PostgreSQL lo cuenta en `pg_stat_user_indexes`). Un índice sobre una columna con pocos valores distintos, como `estado` (dos valores), no ayuda cuando se busca el valor común (los 1.765 pedidos pagados son casi toda la tabla), y solo ayuda para el raro (los 35 anulados): para eso existe el índice parcial. Es la **selectividad** (*selectivity*), la fracción de filas que cumple, la que decide si vale la pena.

### Práctica (en la terminal): Un millón de filas: mide el índice y el precio que pagas al escribir

Vas a generar en tu máquina una tabla de un millón de pedidos de juguete en SQLite, y a medir una búsqueda por cliente sin índice, la misma con índice, y la velocidad de inserción con y sin índice. Guarda esto como `crecer.py` en la carpeta `bd`. Crea un archivo `grande.db` de unos 30 MB que puedes borrar después.

```
import random
import sqlite3
import time

db = sqlite3.connect('grande.db')
db.execute('DROP TABLE IF EXISTS pedidos_m')
db.execute('CREATE TABLE pedidos_m (id INTEGER PRIMARY KEY, cliente_id INTEGER, sucursal_id INTEGER, total REAL)')
random.seed(1)
filas = ((i, random.randint(1, 50000), random.randint(1, 6), round(random.uniform(1, 30), 2)) for i in range(1, 1_000_001))
db.executemany('INSERT INTO pedidos_m VALUES (?,?,?,?)', filas)
db.commit()

def medir(sql):
    t = time.perf_counter()
    n = len(db.execute(sql).fetchall())
    return n, (time.perf_counter() - t) * 1000

q = 'SELECT * FROM pedidos_m WHERE cliente_id = 15'
print('plan sin índice:', db.execute('EXPLAIN QUERY PLAN ' + q).fetchall()[0][3])
print('sin índice: %d filas en %.1f ms' % medir(q))
paginas = db.execute('PRAGMA page_count').fetchone()[0]
t = time.perf_counter()
db.execute('CREATE INDEX idx_cliente ON pedidos_m(cliente_id)')
print('crear el índice: %.0f ms; la base pasó de %d a %d páginas' % ((time.perf_counter() - t) * 1000, paginas, db.execute('PRAGMA page_count').fetchone()[0]))
print('plan con índice:', db.execute('EXPLAIN QUERY PLAN ' + q).fetchall()[0][3])
print('con índice: %d filas en %.2f ms' % medir(q))

def insertar(desde):
    t = time.perf_counter()
    db.executemany('INSERT INTO pedidos_m VALUES (?,?,?,?)', ((i, random.randint(1, 50000), 1, 1.0) for i in range(desde, desde + 50000)))
    db.commit()
    return (time.perf_counter() - t) * 1000

print('50.000 inserciones con índice: %.0f ms' % insertar(1_000_001))
db.execute('DROP INDEX idx_cliente')
print('50.000 inserciones sin índice: %.0f ms' % insertar(1_050_001))
db.close()
```

```
# Windows (PowerShell)
python crecer.py

# macOS y Linux
python3 crecer.py
```

**Qué observar:** el plan sin índice dice `SCAN pedidos_m` y la búsqueda tarda cientos de milisegundos (en una prueba, unos 130 ms); con el índice dice `SEARCH … USING INDEX` y baja a una fracción de milisegundo (0,4 ms en la misma prueba), unas 300 veces menos. El costo: crear el índice llevó casi un segundo y la base creció de unas 5.400 a unas 8.200 páginas, la mitad más. Y las inserciones **con** índice tardaron más de diez veces lo que sin él en esa prueba (1,6 s contra 0,12 s). Tus números cambiarán con tu máquina, pero las proporciones deben parecerse.

### Árboles LSM: cuando lo que predomina es escribir

El árbol B+ actualiza las páginas en su sitio: cada inserción puede tocar una hoja al azar, y las escrituras aleatorias son lo más caro en un disco. Para cargas dominadas por escrituras (registros, métricas, mensajes) existe otra estructura: el **árbol LSM** (*log-structured merge-tree*, «árbol de mezcla con estructura de registro», de O'Neil y colegas, 1996). La idea es **no actualizar nada en su sitio**.

*Diagrama: **Un árbol LSM.** Una escritura entra al registro en disco (para no perder nada) y a la **memtable**, una tabla ordenada en memoria. Cuando la memtable se llena, se vuelca a disco como un archivo ordenado e inmutable (una *SSTable*, *sorted string table*) en el nivel 0. En segundo plano, la **compactación** mezcla varios archivos de un nivel en uno más grande del siguiente, descartando valores viejos y borrados. Una lectura mira la memtable y luego cada nivel, y un filtro de Bloom evita abrir los archivos que no tienen la llave.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html#09-diagrama-6))

Escribir es agregar al final de un registro y a una tabla en memoria: solo escrituras secuenciales. Cuando se llena, se vuelca ordenada a un archivo nuevo, que nunca se modifica. Con el tiempo se acumulan archivos, y un proceso de fondo, la **compactación** (*compaction*), los mezcla en archivos mayores, como el ordenamiento por mezcla del capítulo de [ordenamiento](https://aaramirez.github.io/algoritmos/03-ordenamiento.html) de Algoritmos. Leer es más caro: hay que mirar la memtable y los archivos de cada nivel, y para no abrirlos todos se usa un **filtro de Bloom** (*Bloom filter*), una estructura pequeña que responde «esta llave seguro no está» o «tal vez esté». El precio es la **amplificación de escritura** (*write amplification*): un dato se reescribe varias veces durante las compactaciones.

El LSM es el corazón de RocksDB, LevelDB, Cassandra, HBase y de muchas bases de series de tiempo; el B+ domina en las relacionales, como PostgreSQL, MySQL y SQL Server. Ninguno es mejor: el B+ prefiere leer, el LSM prefiere escribir. Cassandra y las demás bases distribuidas aparecen en el [capítulo 13](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html).

> **En la práctica.** Dónde vive esto hoy. PostgreSQL guarda sus tablas como montículos de páginas de 8 KiB e indexa con árboles B+ por omisión (y ofrece hash, GiST (*Generalized Search Tree*, árbol de búsqueda generalizado), GIN (*generalized inverted index*, índice invertido generalizado), BRIN (*block range index*, índice de rangos de bloques) y otros para casos especiales). MySQL con InnoDB agrupa la tabla por la clave primaria. SQLite guarda cada tabla y cada índice como un árbol B dentro de un solo archivo, y su formato está publicado. Cassandra, HBase y RocksDB usan árboles LSM. Pregunta a tu equipo qué motor usan y cuántos índices tiene su tabla de pedidos más grande: casi siempre hay alguno que nadie usa.

## La idea clave

Una base de datos guarda las tablas en **páginas** de tamaño fijo y lee y escribe páginas enteras; contar páginas es contar el trabajo. Un **índice** es una estructura ordenada aparte que lleva de un valor a la dirección (TID) de la fila. El **árbol B+** es el más usado: nodos del ancho de una página, hojas enlazadas y altura de $\lceil \log_f N \rceil$, tres o cuatro niveles para millones de filas, de modo que buscar cuesta unas 4 lecturas y no 12.500. El hash sirve solo para igualdad; el **compuesto** se usa de izquierda a derecha, igualdades primero y rango al final; el de **cobertura** evita la tabla; el **parcial** indexa solo lo que se consulta y el de **expresión** indexa el resultado de una función. Cada índice cuesta espacio y retrasa cada escritura, y no sirve si devuelve gran parte de la tabla; el LSM cambia lecturas por escrituras. **Un índice cambia escrituras más caras por lecturas mucho más baratas; se crea para las consultas que de verdad se hacen.**

## Pruébate

### Pruébate

- **¿Por qué el motor lee páginas y no filas?**
  Respuesta: Porque la unidad de entrada y salida es la página (8 KiB en PostgreSQL): traer una fila implica traer su página entera, así que el costo de una consulta se mide en páginas leídas, no en filas.
- **¿Cuántas lecturas cuesta buscar un pedido por su id en un índice B+ de tres niveles, y cuántas serían con mil millones de filas?**
  Respuesta: Cuatro: tres páginas del índice (raíz, nivel intermedio y hoja) y una de la tabla. El árbol crece con el logaritmo del número de filas en base el abanico (cientos): con mil millones de filas pasa a cuatro niveles, así que son cinco lecturas, no millones.
- **Tienes un índice `(sucursal_id, fecha)`. ¿Sirve para `WHERE fecha >= '2026-03-31'`? ¿Y para `WHERE sucursal_id = 3`?**
  Respuesta: Para la primera, no como posicionamiento: las fechas están repartidas entre todas las sucursales, no hay un tramo contiguo; solo un recorrido de saltos (PostgreSQL 18 o más, SQLite con estadísticas) podría aprovecharlo, buscando dentro de cada sucursal. Para la segunda, sí, porque `sucursal_id` es el prefijo izquierdo y fija un tramo.
- **¿Cuándo un índice no ayuda aunque exista?**
  Respuesta: Cuando la consulta devuelve una fracción grande de la tabla (visitar la tabla fila por fila cuesta más que leerla entera), cuando aplica una función a la columna indexada, o cuando la tabla es tan pequeña que cabe en pocas páginas.
- **Una tabla de pedidos con diez índices, ¿es más rápida o más lenta de escribir que una con uno solo?**
  Respuesta: Más lenta: cada `INSERT` agrega una entrada en cada índice, y cada `UPDATE` de una columna indexada la cambia de lugar. Es el precio de las lecturas rápidas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un índice BRIN en PostgreSQL y por qué ocupa tan poco en tablas enormes y ordenadas por fecha?
   Pista: busca «PostgreSQL BRIN block range index».
2. ¿Qué hacen los índices GIN y GiST, y para qué tipos de búsqueda sirven (texto completo, arreglos, JSON (*JavaScript Object Notation*), geometría)?
   Pista: busca «PostgreSQL GIN GiST index types».
3. ¿Cómo hace un árbol B+ para borrar una llave cuando el nodo queda a menos de la mitad (fusión y redistribución)?
   Pista: busca «B+ tree deletion merge redistribute».
4. ¿Qué es el factor de relleno (*fillfactor*) de un índice y de una tabla, y por qué conviene dejar páginas a medio llenar?
   Pista: busca «PostgreSQL fillfactor index».
5. ¿Qué es la amplificación de lectura, de escritura y de espacio, y cómo compara el B+ con el LSM en las tres?
   Pista: busca «RUM conjecture read update memory overhead» (RUM son las iniciales en inglés de lectura, actualización y memoria).

## Para saber más

### Para saber más

- [Use The Index, Luke](https://use-the-index-luke.com/) · una guía completa y gratuita de cómo piensan los índices, con SQL real, en inglés
- [PostgreSQL: tipos de índices](https://www.postgresql.org/docs/current/indexes-types.html) · el manual oficial: B-tree, hash, GiST, GIN y BRIN, en inglés
- [PostgreSQL: disposición de la página](https://www.postgresql.org/docs/current/storage-page-layout.html) · el formato exacto de una página con sus ranuras, en inglés
- [Bayer y McCreight, «Organization and maintenance of large ordered indexes» (1972)](https://doi.org/10.1007/BF00288683) · el artículo que presentó el árbol B, en inglés
- [O'Neil y colegas, «The Log-Structured Merge-Tree (LSM-Tree)» (1996)](https://www.cs.umb.edu/~poneil/lsmtree.pdf) · el artículo original del LSM, en inglés
- [El formato de archivo de SQLite](https://www.sqlite.org/fileformat.html) · cómo guarda SQLite sus tablas y sus índices como árboles B dentro de un archivo, en inglés

---

# Cómo se ejecuta una consulta

*SQL dice qué datos quieres, no cómo traerlos. Entre la consulta y las filas hay un traductor que prueba caminos y elige el más barato: el optimizador. A veces acierta con una diferencia de miles de veces en tiempo, y a veces se equivoca, casi siempre porque sus estadísticas están viejas o porque una función le tapó el índice. Este capítulo sigue el viaje de una consulta, enseña los tres algoritmos para reunir tablas y a leer `EXPLAIN`, la lupa con la que se ve el camino elegido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html.

El material de Computación está en proceso de curado: puede tener errores.

## El viaje de una consulta: análisis, reescritura, optimización y ejecución

SQL (*Structured Query Language*, lenguaje de consulta estructurado) es un lenguaje **declarativo** (*declarative*): describes **qué** resultado quieres y el motor decide **cómo** obtenerlo. Cuando escribes `SELECT … FROM pedidos JOIN clientes …`, no dices si se debe recorrer primero una tabla o la otra, ni si usar un índice. Es el reparto de siempre entre un cliente y un taxista: tú das la dirección y él elige la ruta, mirando el tráfico.

> **Imagínalo así.** Pides a un asistente: «tráeme los pedidos de la clienta 15 con el nombre de su sucursal». El asistente tiene varias maneras: ir al archivo de pedidos y leerlo todo, o consultar primero el fichero por cliente; buscar la sucursal una vez o por cada pedido. Un asistente torpe elige la primera que se le ocurre. Uno bueno **estima el esfuerzo de cada camino** con lo que sabe de los archivos (cuántas fichas tienen, qué está ordenado) y elige el más corto. Eso es el **optimizador de consultas** (*query optimizer*), y esa estimación se escribe con números llamados **costos**.

Cada consulta pasa por cuatro etapas dentro del motor:

1. **Análisis** (*parsing*). El texto se convierte en un **árbol de sintaxis** (*parse tree*), y el motor comprueba contra el **catálogo** (la tabla de tablas del motor) que las tablas y las columnas existan y que los tipos encajen. Es el mismo oficio que el de un compilador: lo tienes en [Compiladores, capítulos 2 y 3](https://aaramirez.github.io/compiladores/02-analisis-lexico.html). Un error de nombre se detecta aquí, antes de leer un solo dato.
2. **Reescritura** (*rewriting*). El árbol se transforma en otro equivalente y más simple: se expanden las vistas (una vista no es más que una consulta guardada), se eliminan condiciones redundantes y algunas subconsultas (*subqueries*, consultas escritas dentro de otra) se convierten en reuniones.
3. **Optimización** (*optimization*). El motor genera **planes candidatos**, estima el costo de cada uno con las **estadísticas** que guarda de las tablas, y elige el más barato. Es la etapa más compleja, y la que más importa para la velocidad.
4. **Ejecución** (*execution*). El **ejecutor** (*executor*) corre el plan elegido y va entregando filas.

*Diagrama: **El viaje de una consulta.** De izquierda a derecha: el texto SQL entra al análisis (árbol de sintaxis y comprobación contra el catálogo), pasa a la reescritura (vistas expandidas), luego al optimizador (muchos planes, un costo estimado para cada uno), que produce el plan, un árbol de operadores, y el ejecutor lo corre y devuelve filas. Abajo, el catálogo y las estadísticas alimentan al análisis y al optimizador. La frase de la izquierda lo resume: el texto dice qué se quiere, el plan dice cómo obtenerlo.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-diagrama-1))

El **plan de ejecución** (*execution plan* o *query plan*) es el producto de la tercera etapa y la entrada de la cuarta. Es un árbol de **operadores**, y el comando `EXPLAIN` lo muestra sin ejecutar la consulta; `EXPLAIN ANALYZE` la ejecuta de verdad y agrega lo que ocurrió. Esos dos comandos son la herramienta principal de quien afina consultas, y ocupan las últimas secciones del capítulo.

La materia prima del plan es el **álgebra relacional** (*relational algebra*, las operaciones sobre tablas) del [capítulo 2](https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html): selección $\sigma$, proyección $\pi$ y reunión $\bowtie$. Cada operador de álgebra se puede ejecutar con varios **algoritmos**, y el trabajo del optimizador es doble: elegir el orden de los operadores (¿filtrar antes de reunir?) y el algoritmo de cada uno (¿recorrer o usar el índice?).

## El plan como árbol de operadores y el modelo de iteradores

Un plan es un **árbol de operadores** (*operator tree*): las hojas leen tablas, y cada nodo de arriba toma filas de sus hijos y entrega filas a su padre. La raíz entrega el resultado al cliente. Consideremos la pregunta del gerente de cuánto vendió cada sucursal:

```
SELECT s.nombre, SUM(d.cantidad * d.precio_unitario) AS ventas
FROM pedidos p
JOIN detalle_pedido d ON d.pedido_id = p.id
JOIN sucursales s ON s.id = p.sucursal_id
WHERE p.estado = 'pagado'
GROUP BY s.nombre
ORDER BY ventas DESC;
```

Su plan es, de abajo hacia arriba: recorrer `pedidos` quedándose con los pagados, recorrer `detalle_pedido`, reunirlos por `pedido_id`, agrupar por sucursal sumando, y ordenar por ventas.

*Diagrama: **El plan como árbol de operadores (versión simplificada).** Arriba, Ordenar por ventas, de la que sale el resultado; debajo, Agrupar y sumar por sucursal (5 grupos); debajo, una reunión por hash entre `pedidos` y `detalle_pedido`. Sus dos hijos son recorrer `detalle_pedido` (3.237 filas) y construir la tabla hash a partir de `pedidos` filtrando los pagados (1.765 filas). Cada operador pide a su hijo la fila siguiente con `next()`; las peticiones bajan y las filas suben.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-diagrama-2))

¿Cómo se ejecuta un árbol así? El modelo clásico, descrito por Goetz Graefe en el sistema Volcano (años noventa), es el **modelo de iteradores** (*iterator model*, o «de extracción», *pull*). Todo operador ofrece la misma interfaz de tres llamadas:

- `open()`: se prepara (abre la tabla, reserva memoria);
- `next()`: devuelve **la siguiente fila**, o avisa de que ya no hay;
- `close()`: libera lo que reservó.

El operador de la raíz llama a `next()` de su hijo, ese al de su hijo, hasta las hojas; las filas suben una a una. Es como una cadena de montaje que trabaja **a demanda**: nadie fabrica una pieza hasta que el eslabón siguiente la pide. Tres consecuencias prácticas:

- **Tubería** (*pipelining*). Un filtro no espera a que el recorrido termine: cada fila que sale del recorrido pasa por el filtro y sigue. Las primeras filas del resultado pueden llegar antes de que se haya leído la tabla entera, lo que importa con `LIMIT`.
- **Operadores bloqueantes** (*blocking operators*). Algunos necesitan **ver todas** las filas antes de entregar la primera: `ORDER BY` (la primera del orden puede ser la última que llegue), la agrupación con hash y la construcción de la tabla hash de una reunión. Ahí se detiene la tubería y se gasta memoria.
- **Piezas intercambiables.** Como todos hablan igual, el optimizador arma los planes combinando operadores como bloques, y un operador nuevo no obliga a cambiar los demás.

Los motores modernos analíticos a veces cambian el «una fila a la vez» por lotes de miles (**ejecución vectorizada**, *vectorized execution*) o compilan el plan a código de máquina, para dejar de pagar una llamada por fila. La estructura de árbol es la misma.

## Recorrido secuencial frente a recorrido por índice

Las hojas del plan son **métodos de acceso** (*access methods*): la manera de leer una tabla. Los dos básicos ya se vieron en el [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html):

- **Recorrido secuencial** (*sequential scan*, `Seq Scan` en PostgreSQL, `SCAN` en SQLite): lee todas las páginas de la tabla, en orden, y aplica el filtro a cada fila.
- **Recorrido por índice** (*index scan*): baja por el árbol B+ hasta las llaves que cumplen, y por cada TID (*tuple identifier*, la dirección de la fila: página y ranura) visita la página de la fila.

El segundo no siempre gana, y eso sorprende. Leer en orden páginas seguidas es barato; saltar a una página distinta por cada fila es caro (en discos magnéticos, muy caro; en memoria y en discos de estado sólido (SSD, *solid-state drive*), menos, pero sigue costando). Hay un **punto de cruce** que depende de la **selectividad** (*selectivity*), la fracción de filas que cumple la condición:

- Pocas filas (una fracción pequeña de las páginas): conviene el **índice**.
- Muchas filas: conviene el **recorrido secuencial**, y el optimizador lo elige aunque exista el índice.
- En medio, PostgreSQL ofrece un **recorrido por mapa de bits** (*bitmap scan*): el índice junta los TID, se ordenan por página y se visita cada página una vez.

Con la base de Café Ejemplo se ve claro. Si se crea un índice sobre `estado` y se ejecuta `ANALYZE`, en PostgreSQL `SELECT * FROM pedidos WHERE estado = 'pagado'` devuelve 1.765 de 1.800 filas y el plan sigue siendo un `Seq Scan` (costo 36,50): el índice existe, pero el optimizador lo ignora. En cambio `WHERE estado = 'anulado'` devuelve 35 y el plan pasa a `Index Scan using pedidos_estado` (costo 13,11). La misma columna, el mismo índice, dos caminos distintos, según cuántas filas cumplan. Y un `WHERE id = 2000` usa `Index Scan using pedidos_pkey`: una fila entre 1.800 es muy selectiva. Cuando la selectividad lo permite y el índice contiene todas las columnas pedidas, queda el **recorrido solo por índice** (*index-only scan*), que no visita la tabla.

El primer laboratorio permite experimentarlo con PostgreSQL de verdad.

> **Laboratorio interactivo: Visor de planes: escribe una consulta y mira el árbol de operadores con las filas estimadas y reales de cada nodo**
>
> Elige «los pedidos de un cliente» y mira el plan: sin índice, un `Seq Scan`. Crea el índice en `pedidos(cliente_id)` y vuelve a verlo: cambia el operador (y verás por qué, en una tabla tan chica, el costo baja pero no tanto). Prueba «pedidos con su cliente» y «ventas por sucursal» para ver reuniones y agrupaciones. Compara «est.» (lo que esperaba el optimizador) con «real»: la base recién cargada no tiene estadísticas, así que algunas estimaciones fallan; pulsa «ANALYZE» y vuelve a mirar.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-lab-1

## Algoritmos de reunión: ciclos anidados, reunión por hash y reunión por mezcla

La reunión es el operador más caro y el más estudiado: relaciona dos tablas por una condición (`pedidos.id = detalle_pedido.pedido_id`). Para reunir $R$ y $S$ existen tres algoritmos clásicos, cada uno ganador en su terreno.

*Diagrama: **Tres maneras de reunir dos tablas.** En tres columnas. Ciclos anidados: para cada fila de `pedidos` se buscan sus filas en `detalle_pedido`, con un índice si lo hay. Reunión por hash: se construye una tabla hash con la tabla más chica y se recorre la otra sondeando en ella. Reunión por mezcla: las dos entradas se ordenan por la clave y se recorren a la vez con dos punteros. Cada columna dice cuándo gana, y abajo están las fórmulas de costo en páginas.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-diagrama-3))

### Ciclos anidados

El **ciclo anidado** (*nested-loop join*) es el algoritmo más simple: para cada fila de la tabla de fuera ($R$), busca en la de dentro ($S$) las filas que le corresponden.

```
para cada fila r de R:
    para cada fila s de S:
        si r.clave = s.clave: emitir (r, s)
```

Si $S$ no tiene índice, cada fila de $R$ obliga a recorrer $S$ entera: el costo crece como el **producto** de los tamaños. Mejor es la versión **por bloques**, que trae a memoria muchas páginas de $R$ y recorre $S$ una vez por bloque: en páginas, $p_R + \lceil p_R / (M - 2) \rceil \cdot p_S$, con $M$ páginas de memoria. Pero lo que lo vuelve excelente es un **índice sobre la clave de $S$**: entonces, por cada fila de $R$, la búsqueda cuesta unas pocas páginas (la altura del árbol más una). Es lo que pasa en `SELECT … FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id WHERE p.id = 2000`: una fila de `pedidos` y una búsqueda en el índice de `detalle_pedido`; PostgreSQL elige un `Nested Loop`. **Gana cuando $R$ es chica y $S$ tiene índice.** Además es el único de los tres que admite cualquier condición, también `<` y `>`.

### Reunión por hash

La **reunión por hash** (*hash join*) tiene dos fases. En la **construcción** (*build*) lee la tabla más chica y arma con ella una tabla hash en memoria, usando la clave de la reunión. En el **sondeo** (*probe*) lee la otra tabla y, por cada fila, calcula el cubo de su clave y busca ahí. Cada tabla se lee **una sola vez**: el costo es $p_R + p_S$ páginas si la tabla hash cabe en memoria. Si no cabe, se parten las dos tablas en cubos que se guardan en disco y se reúnen de a pares (*Grace hash join*), con unas $3(p_R + p_S)$ páginas. **Gana en reuniones por igualdad entre tablas grandes sin índice útil**, y es lo que el motor elige para `pedidos` con `detalle_pedido` al reunirlas enteras. No sirve para `<` ni `>`, y la fase de construcción es un operador bloqueante.

### Reunión por mezcla

La **reunión por mezcla** (*sort-merge join*) ordena las dos entradas por la clave y las recorre en paralelo con dos punteros, como al mezclar dos barajas ya ordenadas: avanza el que va atrás y emite cuando los dos coinciden. Es el paso de mezcla del [ordenamiento por mezcla](https://aaramirez.github.io/algoritmos/03-ordenamiento.html). Cuesta ordenar cada entrada (más de una pasada si no cabe en memoria) y luego $p_R + p_S$ para mezclar. **Gana si las entradas ya vienen ordenadas** (por un índice, o porque un `ORDER BY` posterior pide ese orden). Solo sirve para condiciones de igualdad: para `<` o `>` entre tablas, el recurso son los ciclos anidados.

| Algoritmo | Costo aproximado (páginas) | Gana cuando… | Limitaciones |
|---|---|---|---|
| Ciclos anidados con índice | $p_R + n_R \cdot (h_S + 1)$ | $R$ tiene pocas filas y $S$ tiene índice | si $R$ es grande, se multiplica |
| Reunión por hash | $p_R + p_S$ si cabe; $3(p_R + p_S)$ si no | tablas grandes, sin índice, igualdad | solo `=`; usa memoria |
| Reunión por mezcla | ordenar + $p_R + p_S$ | entradas ya ordenadas | solo `=`; ordenar es caro si no lo están |

Los $p$ son páginas, los $n$ filas y $h_S$ la altura del índice de $S$. El segundo laboratorio ofrece estas fórmulas con los deslizadores a la mano.

> **Laboratorio interactivo: Tres reuniones: cambia el tamaño de las tablas y mira cuándo el optimizador prefiere ciclos anidados, *hash* o mezcla**
>
> Parte de «un pedido con su detalle»: con una sola fila de fuera y un índice, ganan los ciclos anidados. Pasa a «todos los pedidos con su detalle, sin índice»: con tablas de unas decenas de páginas los tres cuestan casi lo mismo. Elige «un millón con un millón, poca memoria»: gana el hash, y los ciclos anidados se disparan. Baja la memoria hasta que la tabla hash ya no quepa y mira cómo se encarece. Marca «ya vienen ordenadas» y mira cómo la mezcla pasa a ser la más barata. Las fórmulas son una versión simplificada de las de los libros de texto, no las de un motor concreto.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-lab-2

## El optimizador por costos de System R: estadísticas, cardinalidades y orden de las reuniones

¿Cómo decide el optimizador entre tantos caminos? La respuesta clásica viene de **System R**, el prototipo de IBM de los años setenta (el que dio origen a SQL), y de su optimizador, descrito por Selinger y colegas en 1979, «Access Path Selection in a Relational Database Management System». Casi todos los optimizadores relacionales actuales siguen sus tres ideas.

**Primera: un modelo de costo.** Cada plan tiene un costo estimado: el trabajo de leer páginas (E/S) más el de procesar filas (CPU, *Central Processing Unit*, la unidad central de procesamiento). Es una cifra sin unidad, pensada para comparar planes, no para predecir milisegundos.

**Segunda: estadísticas para estimar cardinalidades.** Para costear un plan hay que saber **cuántas filas** saldrán de cada paso: la **cardinalidad** (*cardinality*). El motor no puede ejecutar para saber, así que usa **estadísticas** que guarda de cada tabla: el número de filas y de páginas, y por columna, la fracción de nulos, el número de valores distintos, los valores más comunes y un **histograma** (*histogram*, la distribución de los valores repartida en tramos con igual número de filas). PostgreSQL las llama así en la vista `pg_stats`. Con la base de Café Ejemplo, por ejemplo, `cliente_id` tiene una fracción de nulos de 0,546 (los 982 pedidos de mostrador, de 1.800) y 58 valores distintos (los 60 clientes menos los dos que nunca compraron). Con ellas, la **selectividad** de una condición se estima. La hipótesis de System R era de **uniformidad**: los valores se reparten parejo, así que `cliente_id = 15` valdría 1/58 de las filas no nulas, unas 14. PostgreSQL mejora eso: si el valor está entre los **valores más comunes** (*most common values*) de la columna, usa su frecuencia medida (para el cliente 15 estima 44, que es lo real) y solo recurre a la fracción 1/58 para los demás. System R multiplicaba las selectividades de varias condiciones, suponiendo que las columnas son **independientes**, una suposición cómoda que falla cuando no lo son.

**Tercera: programación dinámica sobre el orden de las reuniones.** Con tres tablas hay 6 órdenes posibles de reunirlas; con diez, más de tres millones de órdenes. Probarlos todos no es posible. Selinger y colegas lo resolvieron con **programación dinámica** (*dynamic programming*, resolver un problema grande guardando las soluciones de sus partes para no repetirlas): se construye el mejor plan para cada **subconjunto** de tablas, de menor a mayor, y se reutiliza. Primero la mejor forma de leer cada tabla sola; luego la mejor forma de reunir cada pareja; luego las ternas a partir de las parejas. Del subconjunto más grande queda un solo plan. Además restringieron la búsqueda a árboles «que crecen por un solo lado» (*left-deep*, una tabla nueva por reunión) y evitaron los **productos cartesianos** (*Cartesian products*, combinar cada fila de una tabla con todas las de otra, sin condición) mientras hubiera una condición que reuniera algo. También guardaron planes que producen un orden útil (*interesting orders*), aunque no fueran los más baratos, por si evitan un ordenamiento después.

*Diagrama: **El optimizador de System R con tres tablas (cifras de Café Ejemplo).** Nivel 1: cada tabla sola (`pedidos`, 1.800 filas; `detalle_pedido`, 3.237; `sucursales`, 6). Nivel 2: cada pareja con su mejor algoritmo; `pedidos` con `detalle_pedido` produce 3.237 filas, `pedidos` con `sucursales` produce 1.800, y `detalle_pedido` con `sucursales` no tiene una condición que las una: sería un producto cartesiano de 19.422 filas y se descarta. Nivel 3: de los dos órdenes, el que reúne primero `pedidos` con `sucursales` deja 1.800 filas intermedias y gana contra el que deja 3.237. Se simplifica el costo a «filas intermedias».* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-diagrama-4))

Los optimizadores actuales agregan mucho (árboles que no son *left-deep*, estadísticas multicolumna, reescrituras, algoritmos genéticos para decenas de tablas, como el GEQO, *Genetic Query Optimizer*, de PostgreSQL) pero conservan el esqueleto. Y mantienen el mismo punto débil: **todo depende de las estimaciones**. Un error pequeño de cardinalidad en el nivel de abajo se multiplica al subir, y puede cambiar un plan de milisegundos por uno de minutos.

## Leer `EXPLAIN` y `EXPLAIN ANALYZE` en PostgreSQL

`EXPLAIN` muestra el plan **sin ejecutar** la consulta, con las estimaciones del optimizador. `EXPLAIN ANALYZE` **la ejecuta de verdad** y agrega lo medido: filas reales, número de vueltas, tiempos. Como ejecuta, **también ejecuta los cambios** si la consulta es un `UPDATE` o un `DELETE`: envuélvela en una transacción que termines con `ROLLBACK` si no quieres que quede el cambio. Este es un plan real de PostgreSQL sobre la base de Café Ejemplo:

```
Hash Join  (cost=2.35..38.97 rows=45 width=19) (actual rows=20.00 loops=1)
  Hash Cond: (p.cliente_id = c.id)
  ->  Seq Scan on pedidos p  (cost=0.00..36.50 rows=45 width=8) (actual rows=44.00 loops=1)
        Filter: (fecha >= '2026-03-30 00:00:00'::timestamp without time zone)
        Rows Removed by Filter: 1756
  ->  Hash  (cost=1.60..1.60 rows=60 width=19) (actual rows=60.00 loops=1)
        ->  Seq Scan on clientes c  (cost=0.00..1.60 rows=60 width=19) (actual rows=60.00 loops=1)
```

Se lee así, de adentro hacia afuera, siguiendo la sangría:

*Diagrama: **Anatomía de un `EXPLAIN ANALYZE`.** El plan anterior con sus partes señaladas: `cost` son dos números, el de arranque y el total, en unidades arbitrarias; `rows` contra `actual rows` compara las filas que el optimizador esperaba con las que hubo, 45 contra 44 en `pedidos`; `Rows Removed by Filter` cuenta las filas leídas y descartadas, 1.756; la sangría y las flechas `->` muestran quién es hijo de quién; `loops` cuenta cuántas veces corrió el nodo.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-diagrama-5))

- **El nombre del nodo** dice el algoritmo: `Seq Scan`, `Index Scan`, `Bitmap Heap Scan`, `Index Only Scan`, `Hash Join`, `Nested Loop`, `Merge Join`, `Sort`, `HashAggregate`.
- **`cost=2.35..38.97`** son dos números: el costo de **arrancar** (hasta entregar la primera fila) y el **total**. Un nodo bloqueante tiene un arranque alto. Las unidades son arbitrarias: sirven para comparar, no son milisegundos.
- **`rows=45` contra `actual rows=44`** es lo más valioso: lo que el optimizador **esperaba** contra lo que **pasó**. Aquí casi coinciden. Cuando difieren por un factor de 10 o más, el plan se eligió con datos falsos y hay que desconfiar de él.
- **`loops`** es cuántas veces se ejecutó el nodo. En un ciclo anidado, el nodo de adentro corre una vez por fila de fuera, y sus `rows` son **por vuelta**: hay que multiplicar.
- **`Rows Removed by Filter: 1756`** muestra que el recorrido leyó 1.800 filas para quedarse con 44: señal de que un índice sobre `fecha` ayudaría. Con el índice, el plan pasa a un `Index Scan using pedidos_fecha` que casi no lee filas de más.
- **`Buffers`** (con `EXPLAIN (ANALYZE, BUFFERS)`) cuenta las páginas leídas de la memoria y del disco, la medida que sí se compara con el [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html).

Con una pequeña receta se lee casi cualquier plan: busca primero el nodo con el **costo total más alto**, mira si sus **filas estimadas y reales** difieren mucho, mira si hay un `Seq Scan` sobre una tabla grande con un `Filter` que descarta casi todo, y comprueba que el orden y el algoritmo de las reuniones tengan sentido para los tamaños.

### Práctica (en la terminal): Mira cambiar el plan de SQLite al crear un índice

Vas a pedirle a SQLite el plan de una consulta antes y después de crear un índice, y a comparar dos maneras de escribir una misma condición. Guarda primero esta pequeña herramienta como `plan.py` en la carpeta `bd`: imprime el plan de la consulta que le pases. Necesitas la base de Café Ejemplo cargada en `cafeteria.db`, en la carpeta `bd` (la práctica del capítulo 9 la deja lista; si empezaste aquí, descarga `cafeteria.sql` y cárgala como ahí se explica).

```
import sqlite3
import sys

db = sqlite3.connect('cafeteria.db')
for fila in db.execute('EXPLAIN QUERY PLAN ' + sys.argv[1]):
    print(fila[3])
```

```
# Windows (PowerShell)
python plan.py "SELECT p.id, c.nombre FROM pedidos p JOIN clientes c ON c.id = p.cliente_id WHERE p.fecha >= '2026-03-30'"
python -c "import sqlite3; db = sqlite3.connect('cafeteria.db'); db.execute('CREATE INDEX IF NOT EXISTS idx_pedidos_fecha ON pedidos(fecha)'); db.commit()"
python plan.py "SELECT p.id, c.nombre FROM pedidos p JOIN clientes c ON c.id = p.cliente_id WHERE p.fecha >= '2026-03-30'"
python plan.py "SELECT * FROM pedidos WHERE date(fecha) = '2026-03-31'"
python plan.py "SELECT * FROM pedidos WHERE fecha >= '2026-03-31' AND fecha < '2026-04-01'"

# macOS y Linux
python3 plan.py "SELECT p.id, c.nombre FROM pedidos p JOIN clientes c ON c.id = p.cliente_id WHERE p.fecha >= '2026-03-30'"
python3 -c "import sqlite3; db = sqlite3.connect('cafeteria.db'); db.execute('CREATE INDEX IF NOT EXISTS idx_pedidos_fecha ON pedidos(fecha)'); db.commit()"
python3 plan.py "SELECT p.id, c.nombre FROM pedidos p JOIN clientes c ON c.id = p.cliente_id WHERE p.fecha >= '2026-03-30'"
python3 plan.py "SELECT * FROM pedidos WHERE date(fecha) = '2026-03-31'"
python3 plan.py "SELECT * FROM pedidos WHERE fecha >= '2026-03-31' AND fecha < '2026-04-01'"
```

**Qué observar:** el primer plan imprime `SCAN p` y `SEARCH c USING INTEGER PRIMARY KEY (rowid=?)`: recorre `pedidos` entera y, por cada fila, busca al cliente por su clave (un ciclo anidado con índice). Tras crear el índice, la primera línea pasa a `SEARCH p USING INDEX idx_pedidos_fecha (fecha>?)`: ya no recorre todo. En el tercer plan, aunque el índice existe, `date(fecha) = '2026-03-31'` vuelve a `SCAN pedidos`, porque envuelve la columna en una función; el cuarto, que pide lo mismo como rango, vuelve a `SEARCH … USING INDEX`. Es el tema de la siguiente sección.

## Por qué una consulta se vuelve lenta: estadísticas viejas, funciones sobre columnas y el problema N+1

Casi todas las consultas lentas de una aplicación caen en unas pocas causas. Cuatro merecen nombre.

### Estadísticas viejas

El optimizador solo es tan bueno como su información. Las estadísticas se **recalculan** con `ANALYZE` (PostgreSQL lo hace solo en segundo plano, con el proceso *autovacuum*, cuando cambió cierta fracción de la tabla; SQLite lo hace cuando se le pide). Si se carga una tabla de golpe y no se recalculan, el optimizador **cree que la tabla está como antes**. En el laboratorio del visor de planes se ve: la base recién cargada no tiene estadísticas, y para `fecha >= '2026-03-30'` PostgreSQL **estima 453 filas cuando en realidad son 44**. Tras `ANALYZE`, estima 45. Con una tabla de 1.800 filas da igual; con una de cien millones, esa estimación decide entre un índice y un recorrido completo, o entre ciclos anidados y un hash.

La **independencia** también engaña. Los pedidos sin cliente que están anulados: PostgreSQL multiplica la fracción de nulos (0,546) por la de anulados (35 de 1.800) y **estima 19 filas, pero hay 24**, porque los anulados son más a menudo de mostrador. Para columnas que se mueven juntas, PostgreSQL permite crear **estadísticas multicolumna** (`CREATE STATISTICS`).

### Funciones sobre la columna

Un índice ordena los valores de la columna **tal como están**. Si la consulta aplica una función a la columna, el motor ya no puede buscar en el índice: tendría que aplicar la función a cada fila para saber si cumple. Es la razón más común de índices que «no se usan».

```
-- No usa el índice sobre fecha: aplica date() a cada fila
SELECT * FROM pedidos WHERE date(fecha) = '2026-03-31';

-- Usa el índice: la columna queda sola de un lado
SELECT * FROM pedidos WHERE fecha >= '2026-03-31' AND fecha < '2026-04-01';
```

Con la base de Café Ejemplo en PostgreSQL, la primera forma hizo un `Seq Scan` con costo 41,00 y estimó 9 filas (eran 15); la segunda, un `Index Scan` con costo 8,57 y estimó 14 filas. El mismo resultado, un camino cinco veces más barato. Otras formas de lo mismo: `substr(fecha, 1, 10) = …`, `LIKE '%…'` con comodín al principio, `cliente_id + 0 = …`, comparar columnas de tipos distintos que obligan a convertir. Hay dos arreglos: **reescribir** la condición para dejar la columna sola, o crear un **índice sobre la expresión** (como `lower(correo)` en el capítulo 9).

> **Laboratorio interactivo: Rompe un índice a propósito con una función sobre la columna y mira cambiar el plan**
>
> La tabla `pedidos` tiene índices sobre `fecha` y sobre `cliente_id`. Pide los pedidos del 31 de marzo de cuatro maneras y mira el plan de cada una: la del rango usa el índice (`SEARCH`), las que envuelven la columna en una función hacen `SCAN`, aunque den el mismo resultado. Prueba `cliente_id + 0 = 15`. Luego usa `lower(correo)`, mira que recorra la tabla, crea el índice sobre esa expresión y vuelve a mirar.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-lab-3

### Pedir más de lo necesario

`SELECT *` trae todas las columnas aunque solo se usen dos: impide el recorrido solo por índice y mueve más datos. Una consulta sin `LIMIT` que devuelve cien mil filas a una aplicación que mostrará veinte desperdicia red y memoria. Y un `ORDER BY` sobre una columna sin índice obliga a un ordenamiento completo antes de entregar la primera fila.

### El problema N+1

Se produce cuando una aplicación hace **una consulta para la lista y luego una por cada elemento** de la lista. Para mostrar 100 pedidos con el nombre de su cliente, la aplicación ejecuta una consulta que trae los pedidos (la «1») y después, en un ciclo, una consulta por cada pedido para buscar su cliente (las «N»): 101 consultas. Cada una es rápida, pero cada una paga el viaje a la base, el análisis y la planificación, y el total se multiplica.

```
-- N+1: una consulta por pedido (se repite 100 veces)
SELECT nombre FROM clientes WHERE id = 15;

-- Una sola, con reunión
SELECT p.id, c.nombre FROM pedidos p JOIN clientes c ON c.id = p.cliente_id LIMIT 100;
```

*Diagrama: **El problema N+1.** Dos participantes, la aplicación y la base de datos, y el tiempo corriendo hacia abajo. ① La aplicación pide la lista de 100 pedidos y ② recibe las 100 filas: es la consulta «1». Después, en un ciclo que se repite 100 veces, ③ pide el nombre del cliente de un pedido y ④ recibe una fila: son las «N». En total son 101 viajes, cada uno con su análisis y su plan. Abajo, la alternativa: ⑤ una sola consulta con la reunión y ⑥ una sola respuesta con el pedido y el nombre juntos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html#10-diagrama-6))

El plan de cada consulta pequeña es perfecto: el problema no aparece en `EXPLAIN` sino en el **conteo de consultas**. Lo suelen producir las bibliotecas que traducen objetos a tablas (los ORM, *object-relational mapping*), y se detecta contando las consultas por solicitud o con la vista `pg_stat_statements` de PostgreSQL. Su arreglo desde el código (carga anticipada, *eager loading*) está en el [capítulo de persistencia de Backend](https://aaramirez.github.io/backend/09-persistencia.html); aquí basta con reconocerlo como un problema de **ejecución**, no de índices.

> **Un caso real.** Un equipo de finanzas de una cadena de tiendas tenía un cierre mensual que corría en segundos. Un mes, tras cargar de golpe el movimiento de varias sucursales nuevas, el mismo cierre pasó a tardar horas. Nadie había tocado la consulta ni los índices. La causa: la carga masiva dejó las estadísticas como estaban, y el optimizador seguía creyendo que la tabla de movimientos era diez veces más pequeña. Eligió ciclos anidados, que son excelentes para pocas filas, y los ejecutó sobre millones. La solución fue una sola orden, `ANALYZE`, y desde entonces la carga masiva la incluye al terminar. El plan anterior al arreglo mostraba la pista desde el principio: filas estimadas en miles, reales en millones.

## La idea clave

Entre el SQL y las filas hay cuatro etapas: **análisis**, **reescritura**, **optimización** y **ejecución**. El optimizador, siguiendo a System R (Selinger, 1979), **estima el costo de cada plan con estadísticas** y elige el más barato, con programación dinámica sobre el orden de las reuniones. El plan es un árbol de operadores que el ejecutor corre con el modelo de **iteradores** (`open`, `next`, `close`). Las hojas son recorridos (secuencial, por índice, por mapa de bits); las reuniones se hacen con **ciclos anidados** (pocas filas e índice), **hash** (tablas grandes sin índice) o **mezcla** (entradas ordenadas). `EXPLAIN` muestra el plan; `EXPLAIN ANALYZE` agrega las filas reales, y comparar **estimadas con reales** es la manera de saber si el optimizador sabía lo que hacía. Las consultas lentas suelen venir de estadísticas viejas, de funciones sobre la columna o de pedir demasiado. **El mismo SQL puede ejecutarse de muchas maneras; el optimizador elige con estadísticas, y `EXPLAIN` muestra lo que eligió.**

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `EXPLAIN` y `EXPLAIN ANALYZE`?**
  Respuesta: `EXPLAIN` muestra el plan con las estimaciones, sin ejecutar la consulta. `EXPLAIN ANALYZE` la ejecuta de verdad y agrega las filas reales, las vueltas y los tiempos; por eso también ejecuta los cambios de un `UPDATE` o `DELETE`.
- **¿Por qué el optimizador puede preferir un `Seq Scan` aunque exista un índice sobre la columna del filtro?**
  Respuesta: Porque si la condición devuelve una fracción grande de la tabla, leer todas las páginas en orden cuesta menos que saltar a una página distinta por cada fila que apunta el índice. Depende de la selectividad.
- **¿Cuándo conviene cada algoritmo de reunión?**
  Respuesta: Ciclos anidados con índice cuando hay pocas filas de fuera; hash para tablas grandes sin índice útil y condición de igualdad; mezcla cuando las entradas ya vienen ordenadas (y la condición es de igualdad). Para `<` o `>` entre tablas, solo sirven los ciclos anidados.
- **La consulta `WHERE date(fecha) = '2026-03-31'` no usa el índice sobre `fecha`. ¿Por qué, y cómo se arregla?**
  Respuesta: Porque el índice ordena la columna tal cual y la función obliga a calcularla fila por fila. Se arregla dejando la columna sola (`fecha >= '2026-03-31' AND fecha < '2026-04-01'`) o creando un índice sobre la expresión.
- **En un `EXPLAIN ANALYZE` ves `rows=19` y `actual rows=24`. ¿Es grave? ¿Y si fuera `rows=10` y `actual rows=1000000`?**
  Respuesta: El primero es una buena estimación. El segundo es un error de cien mil veces: el plan se eligió con datos falsos, y habría que ver si las estadísticas están viejas (`ANALYZE`) o si hay columnas correlacionadas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las sugerencias (*hints*) al optimizador y por qué PostgreSQL no las trae, mientras que Oracle y SQL Server sí?
   Pista: busca «PostgreSQL no hints optimizer pg_hint_plan».
2. ¿Qué es un plan genérico y un plan personalizado en las consultas preparadas de PostgreSQL, y por qué un mismo texto SQL puede tener planes distintos?
   Pista: busca «PostgreSQL prepared statement generic plan custom plan».
3. ¿Cómo estima el optimizador cuántas filas devuelve una reunión de dos tablas, a partir de los histogramas y los valores distintos de las columnas de ambos lados, y cuándo falla esa estimación?
   Pista: busca «PostgreSQL eqjoinsel join selectivity estimation».
4. ¿Qué son los algoritmos de reunión «de peor caso óptimo» (*worst-case optimal joins*) y para qué consultas superan a los clásicos?
   Pista: busca «worst-case optimal join algorithm leapfrog triejoin».
5. ¿Qué es la ejecución paralela de una consulta (*parallel query*) y cómo aparece en un EXPLAIN (`Gather`, `Workers Planned`)?
   Pista: busca «PostgreSQL parallel query Gather workers».

## Para saber más

### Para saber más

- [PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · el manual oficial para leer un plan, con ejemplos, en inglés
- [Selinger y colegas, «Access Path Selection in a Relational Database Management System» (1979)](https://people.eecs.berkeley.edu/~brewer/cs262/3-selinger79.pdf) · el artículo del optimizador de System R, en inglés
- [Hellerstein, Stonebraker y Hamilton, «Architecture of a Database System»](https://dsf.berkeley.edu/papers/fntdb07-architecture.pdf) · el procesamiento de consultas dentro de un motor real, en inglés
- [explain.dalibo.com](https://explain.dalibo.com/) · una herramienta pública para pegar un plan de PostgreSQL y verlo dibujado, en inglés
- [SQLite: EXPLAIN QUERY PLAN](https://www.sqlite.org/eqp.html) · cómo leer el plan de SQLite, en inglés

---

# Transacciones y recuperación ante fallas

*Simón Ríos le regala 100 puntos de fidelidad a Cecilia Salazar. Son dos UPDATE, y la luz se puede ir entre uno y otro. Este capítulo explica la promesa que hace una base de datos (todo o nada, y lo confirmado no se pierde), el truco que la sostiene (escribir primero en un diario y después en los datos), cómo el motor se levanta solo tras una caída y cómo se protege la información de lo que ningún diario arregla, como un DELETE equivocado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una transferencia de puntos de fidelidad: todo o nada

En Café Ejemplo, cada dólar que gasta un cliente suma un punto en su tarjeta de fidelidad. Simón Ríos (cliente 2) lleva 354 puntos, y Cecilia Salazar (cliente 15), 259. Un día Simón decide regalarle 100 a Cecilia. En la base eso son dos cambios:

```
UPDATE clientes SET puntos = puntos - 100 WHERE id = 2;    -- Simón: 354 pasa a 254
UPDATE clientes SET puntos = puntos + 100 WHERE id = 15;   -- Cecilia: 259 pasa a 359
```

> **Imagínalo así.** Imagina que los puntos se llevaran en dos libretas de papel, una por cliente, y que el cajero hiciera la transferencia a mano: tacha 100 en la libreta de Simón y, antes de escribirlos en la de Cecilia, suena el teléfono, se va la luz o lo llaman a otra caja. Cuando vuelve, la libreta de Simón dice 254 y la de Cecilia sigue en 259. Esos 100 puntos no los tiene nadie. Nadie robó nada y nadie lo nota; simplemente la suma de la fidelidad ya no cuadra. Una transferencia correcta debe ser **todo o nada**: o se anotan los dos cambios, o no se anota ninguno.

Eso es lo que ofrece una **transacción** (*transaction*): un grupo de operaciones que el motor trata como una unidad indivisible. Se abre, se ejecutan las sentencias, y se cierra de una de dos formas: confirmándola (*commit*), y entonces todos los cambios valen, o deshaciéndola (*rollback*), y entonces ninguno vale. Ninguna otra persona ve nunca la mitad de la transferencia, y si el servidor se cae a mitad de camino, al reiniciar no queda rastro de la mitad hecha.

*Diagrama: **La misma transferencia, con y sin transacción.** Arriba, sin transacción: se resta a Simón (354 pasa a 254), se va la luz y nunca se suma a Cecilia; quedan 254 y 259, 513 puntos en total, y los 100 que faltan no aparecen en ningún sitio. Abajo, con `BEGIN` y `COMMIT`: si la luz se va antes del `COMMIT`, el motor deshace lo provisional y quedan 354 y 259 (613 en total); si el `COMMIT` ya llegó, quedan 254 y 359 (613 en total). En ningún caso queda una mitad.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-1))

Las fallas no son todas cortes de luz: la aplicación puede romperse entre las dos sentencias, la red cortarse, el disco llenarse o la propia base rechazar un cambio. Eso último prueba el laboratorio: la tabla `clientes` declara `CHECK (puntos >= 0)`, así que si Simón intenta regalar 400 puntos, la resta fallará porque dejaría a Simón en −46. Si la aplicación ya había sumado 400 a Cecilia, la base queda con puntos que salieron de la nada.

> **Laboratorio interactivo: Atomicidad: provoca un error a mitad de una transferencia y mira que no quede ninguna mitad aplicada**
>
> Empieza con 100 puntos y la opción por omisión: sale bien. Luego pasa a 400 puntos: la resta de Simón falla por el `CHECK`. Con «BEGIN … COMMIT, con ROLLBACK si hay error» todo se deshace. Cambia el orden de los dos UPDATE a «primero suma a Cecilia» y elige «Sin transacción»: Cecilia se queda con 400 puntos que nadie pagó. Prueba también «sin mirar los errores» y lee por qué la transacción sola no basta: la aplicación debe cerrarla bien.
>
> Las dos filas son Simón Ríos (cliente 2, 354 puntos) y Cecilia Salazar (cliente 15, 259). Juntas suman 613 puntos y ese total no debe cambiar al transferir. En SQLite, una sentencia que falla se deshace sola, pero la transacción sigue abierta: quien la abrió debe cerrarla con `ROLLBACK`. En PostgreSQL, tras el error la transacción queda abortada y un `COMMIT` equivale a `ROLLBACK`.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-lab-2

La atomicidad no depende del orden de los UPDATE ni de la suerte: depende de que el motor sepa deshacer. Cómo lo logra, incluso cuando la luz se va, ocupa el resto del capítulo. El UPDATE en sí y el resto de las sentencias que modifican datos se vieron en el [capítulo 6](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html).

## Las propiedades ACID, una por una

Las cuatro promesas de una transacción tienen un acrónimo, **ACID**, que se hizo famoso con un artículo de Theo Haerder y Andreas Reuter de 1983. La idea de transacción es anterior y se le atribuye sobre todo a Jim Gray, que la formalizó en los años setenta mientras trabajaba en System R (el sistema de IBM que vimos en el [capítulo 1](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html)). Veamos cada letra con la transferencia de puntos.

**Atomicidad** (*atomicity*): todo o nada. Los dos UPDATE de la transferencia se aplican juntos o no se aplica ninguno. «Atómico» viene del griego *átomos*, indivisible: desde fuera, la transacción no tiene partes. El motor lo cumple con el diario y la capacidad de deshacer, que son el tema de las secciones siguientes.

**Consistencia** (*consistency*): la transacción lleva la base de un estado válido a otro estado válido. En el ejemplo, «válido» significa que se cumplan las reglas declaradas (`CHECK (puntos >= 0)`, claves foráneas, `UNIQUE`) y también las que solo conoce el negocio: la suma de puntos de Simón y Cecilia debe seguir siendo 613. La base vigila las primeras sin que se lo pidan; las segundas dependen de que la transacción esté bien escrita. Por eso Martin Kleppmann, en *Designing Data-Intensive Applications*, dice que la «C» es en realidad una propiedad de la aplicación y no de la base, y que la letra se puso para que el acrónimo sonara bien.

**Aislamiento** (*isolation*): cada transacción se comporta como si estuviera sola, aunque otras corran al mismo tiempo. Mientras Simón regala sus puntos, una analista que suma los puntos de todos los clientes no debe ver el estado intermedio, con 100 puntos de menos. Es lo más sutil de las cuatro y lleva todo el [capítulo 12](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html).

**Durabilidad** (*durability*): lo confirmado no se pierde. Si el cliente recibió «COMMIT» y un segundo después se va la luz, al volver los 100 puntos siguen en su lugar. Para cumplirlo, el motor no responde el COMMIT hasta que la información necesaria esté en un medio que sobrevive al apagado.

*Diagrama: **ACID: cuatro promesas y con qué se cumplen.** Cuatro tarjetas con la inicial en grande. Atomicidad: todo o nada, con diario (WAL) y deshacer. Consistencia: de un estado válido a otro, con restricciones y la propia aplicación. Aislamiento: como si cada transacción estuviera sola, con bloqueos o versiones múltiples. Durabilidad: lo confirmado no se pierde, con el diario en disco antes de responder el OK.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-2))

| Propiedad | Pregunta que responde | Ejemplo en Café Ejemplo | Con qué se cumple |
|---|---|---|---|
| Atomicidad | ¿Puede quedar a medias? | Los dos UPDATE de la transferencia, juntos o ninguno | Diario y deshacer |
| Consistencia | ¿Respeta las reglas? | `puntos >= 0`, y la suma de Simón y Cecilia se conserva | Restricciones y lógica de la aplicación |
| Aislamiento | ¿Se estorban dos transacciones? | La analista no ve la transferencia a medias | Bloqueos o MVCC (capítulo 12) |
| Durabilidad | ¿Sobrevive a una caída? | Tras el COMMIT, los 100 puntos siguen ahí | Diario en disco antes del OK |

Una aclaración para no confundirse en el [capítulo 13](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html): muchas bases NoSQL (*not only SQL*, «no solo SQL»: las que no usan el modelo relacional) relajan algunas de estas promesas a cambio de escala o disponibilidad, por ejemplo ofrecen atomicidad solo dentro de un documento. No es un defecto, es una decisión de diseño, y por eso conviene saber qué se pierde.

## `BEGIN`, `COMMIT`, `ROLLBACK` y puntos de guardado

Hasta aquí cada sentencia del curso se ejecutaba sola. Eso funciona porque casi todos los motores trabajan por omisión en modo de **confirmación automática** (*autocommit*): cada sentencia es su propia transacción, que se confirma al terminar. Para agrupar varias, se la abre explícitamente:

```
BEGIN;                                                    -- el estándar dice START TRANSACTION
UPDATE clientes SET puntos = puntos - 100 WHERE id = 2;
UPDATE clientes SET puntos = puntos + 100 WHERE id = 15;
COMMIT;                                                   -- confirma: los dos cambios valen
```

`COMMIT` confirma y `ROLLBACK` deshace todo lo hecho desde el `BEGIN`. Una transacción pasa por unos pocos estados, que el diagrama resume: está **activa** mientras ejecuta; si todo sale bien llega a **confirmada**; si hay un error o un `ROLLBACK` pasa a **fallida** y luego **abortada**, cuando el motor ya deshizo sus cambios.

*Diagrama: **Los estados de una transacción y los puntos de guardado.** Arriba, de izquierda a derecha: activa (tras `BEGIN`), parcialmente confirmada, confirmada (el `COMMIT` quedó en el diario), fallida (por un error o un `ROLLBACK`) y abortada (todo deshecho), desde donde la aplicación puede reintentar. Abajo, una transacción con un punto de guardado: `BEGIN`, restar a Simón, `SAVEPOINT regalo`, sumar a Cecilia, `ROLLBACK TO regalo` y `COMMIT`.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-3))

Lo que pasa tras un error depende del motor, y conviene conocer las dos formas porque se las encuentra uno en cualquier aplicación:

- **SQLite** (y MySQL): la sentencia que falla se deshace, pero la transacción **sigue abierta**. Si la aplicación ignora el error y manda `COMMIT`, se confirma lo que sí había salido bien. Es la «mitad» del laboratorio.
- **PostgreSQL**: tras el error, la transacción queda **abortada**. Toda sentencia posterior responde `current transaction is aborted, commands ignored until end of transaction block`, y hasta un `COMMIT` actúa como `ROLLBACK`.

Un **punto de guardado** (*savepoint*) es una marca dentro de una transacción a la que se puede volver sin deshacerla entera. `SAVEPOINT regalo` crea la marca, `ROLLBACK TO regalo` deshace lo hecho después de ella y deja la transacción abierta, y `RELEASE regalo` la olvida. Sirve para intentar algo opcional (por ejemplo, un descuento) y seguir si falla. Del lado de la aplicación, los controladores (como `psycopg` o el módulo `sqlite3` de Python) y los ORM (*object-relational mapping*, mapeo objeto-relacional) abren y cierran transacciones por su cuenta, y cómo se manejan desde el código está en [Backend y APIs](https://aaramirez.github.io/backend/09-persistencia.html).

Dos detalles prácticos. Primero, en PostgreSQL y en SQLite hasta `CREATE TABLE` y `ALTER TABLE` se pueden deshacer; en MySQL y en Oracle confirman la transacción en curso. Segundo, una transacción abierta retiene recursos (bloqueos, versiones viejas que no se pueden limpiar), así que debe ser **corta**: nunca se deja abierta mientras se espera que una persona conteste una pantalla.

### Práctica (en la terminal): Haz una transferencia con transacción, deja que falle y vuelve a un punto de guardado

Vas a repetir en tu computador lo que hizo el laboratorio, con SQLite y el módulo `sqlite3` de Python (viene con Python, no se instala nada). Necesitas `cafeteria.db` en tu carpeta `bd`. **Solo si todavía no la tienes**, créala con estos comandos (si ya existe, salta este bloque y solo entra con `cd bd`):

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force bd | Out-Null
Set-Location bd
curl.exe -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
python -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"

# macOS y Linux
mkdir -p bd
cd bd
curl -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
python3 -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"
```

Las tres prácticas de este capítulo cambian datos, así que **nunca tocan `cafeteria.db`**: cada programa empieza copiándola a `copia.db` (desechable) y trabaja ahí. Así puedes repetirlas cuantas veces quieras y siempre parten de los mismos números.

Guarda este programa como `transferir.py`. Abre las transacciones a mano (`isolation_level=None`) para que se vea cada paso, y al empezar crea `copia.db` desde `cafeteria.db`.

```
import os
import shutil
import sqlite3

# copia desechable: cada corrida parte de cafeteria.db
for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
    if os.path.exists(f):
        os.remove(f)
shutil.copyfile('cafeteria.db', 'copia.db')

con = sqlite3.connect('copia.db', isolation_level=None)

def puntos():
    return con.execute('SELECT id, puntos FROM clientes WHERE id IN (2, 15) ORDER BY id').fetchall()

def transferir(n):
    con.execute('BEGIN')
    try:
        con.execute('UPDATE clientes SET puntos = puntos + ? WHERE id = 15', (n,))
        con.execute('UPDATE clientes SET puntos = puntos - ? WHERE id = 2', (n,))
        con.execute('COMMIT')
        print('transferidos', n, 'puntos')
    except sqlite3.Error as e:
        print('dentro de la transacción, Cecilia:', puntos()[1])
        con.execute('ROLLBACK')
        print('se deshizo todo:', e)

print('antes:           ', puntos())
transferir(100)
print('tras 100:        ', puntos())
transferir(400)
print('tras 400:        ', puntos())

con.execute('BEGIN')
con.execute('UPDATE clientes SET puntos = puntos - 50 WHERE id = 2')
con.execute('SAVEPOINT regalo')
con.execute('UPDATE clientes SET puntos = puntos + 50 WHERE id = 15')
print('con savepoint:   ', puntos())
con.execute('ROLLBACK TO regalo')
print('tras ROLLBACK TO:', puntos())
con.execute('ROLLBACK')
print('tras ROLLBACK:   ', puntos())
```

```
# Windows (PowerShell)
python transferir.py

# macOS y Linux
python3 transferir.py
```

**Qué observar:** que antes de empezar están Simón en 354 y Cecilia en 259, y que tras la transferencia de 100 quedan en 254 y 359 (la suma sigue siendo 613). La de 400 suma primero a Cecilia (dentro de la transacción ella llega a 759, y el programa lo imprime) y falla al restar a Simón con `CHECK constraint failed: puntos >= 0`; el `ROLLBACK` del programa deja los dos en 254 y 359, con ese 759 provisional deshecho. Luego, con el punto de guardado, ves a Simón en 204 y a Cecilia en 409; `ROLLBACK TO regalo` devuelve a Cecilia a 359 pero conserva la resta hecha antes de la marca (Simón sigue en 204), y el `ROLLBACK` final deshace también esa (254 y 359). Para repetir, corre el programa otra vez: siempre empieza con una `copia.db` nueva.

## El registro de escritura anticipada (WAL): escribir primero en el diario

Para cumplir atomicidad y durabilidad, el motor tiene que resolver un problema físico. Los datos viven en **páginas** (*pages*), bloques de 8 KiB en PostgreSQL, que el [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html) describe. Cuando se hace un UPDATE, el motor no escribe en el disco: modifica la página en memoria, en su **búfer de páginas** (*buffer pool*), y la marca como sucia. Bajar cada página sucia al disco en cada COMMIT sería lentísimo (son escrituras en lugares dispersos del disco) y además no sería seguro: una página de 8 KiB puede quedar a medio escribir si la luz se va justo entonces, y una transferencia toca dos páginas distintas, así que ninguna escritura sola es atómica.

> **Imagínalo así.** Piensa en el cuaderno de caja de una cafetería. Antes de actualizar el libro mayor de cada cliente, que está en un archivador al fondo, el cajero anota cada operación al final de un cuaderno, una línea tras otra, sin saltar páginas: «regala 100 de Simón a Cecilia». El cuaderno es rápido de llenar y ordenado; el archivador se actualiza después, con calma. Si hay un apagón, el cajero revisa el cuaderno y rehace o tacha lo que corresponda.

El **registro de escritura anticipada** (*write-ahead log*, WAL) hace eso mismo. Es un archivo, el **diario** (*log*), al que el motor solo **agrega** registros, siempre al final. Cada registro dice qué cambió: el número de transacción, la página y el valor nuevo; en los motores de tipo ARIES (InnoDB, SQL Server, Db2) también el valor anterior, mientras que PostgreSQL solo guarda cómo rehacer (y, tras un punto de control, la imagen completa de la página). Cada uno recibe un **número de secuencia del diario** (*log sequence number*, LSN), que crece sin parar y ordena la historia. Escribir al final de un archivo es una operación secuencial, mucho más barata que las escrituras dispersas de las páginas.

La regla que le da nombre tiene dos partes:

1. **Antes de que una página sucia baje al disco, el registro de su cambio debe estar ya en el diario del disco.** Así, si la luz se va con la página a medio escribir, el diario deja saber qué hubo en ella (en los motores de tipo ARIES, con el valor anterior para deshacerlo; en PostgreSQL, la versión sin confirmar simplemente no se verá, como se explica más abajo).
2. **Antes de responder a un COMMIT, todos los registros de la transacción, incluido el de commit, deben estar en el diario del disco.** Así, aunque las páginas no hayan bajado, el diario tiene todo lo necesario para rehacer los cambios.

Esta pareja es lo que los textos llaman política *steal / no-force*: el motor puede bajar páginas de transacciones sin confirmar (*steal*, «robarse» el marco de memoria), y no obliga a bajar las páginas de una transacción al confirmar (*no-force*). Es la más rápida y flexible, y la que usan PostgreSQL, MySQL (con su motor de almacenamiento InnoDB) y casi todos los motores grandes. Los de tipo ARIES (InnoDB, SQL Server, Db2) pagan rehacer y también deshacer en la recuperación; PostgreSQL evita deshacer con sus versiones de fila, como se verá enseguida.

*Diagrama: **El camino de un `COMMIT`: primero el diario, después los datos.** Cuatro participantes: la aplicación, la memoria del servidor, el diario en disco y los archivos de datos. ① `UPDATE` cambia la página solo en memoria y anota el cambio en el búfer del diario. ② `COMMIT` agrega el registro de commit. ③ El motor fuerza el diario al disco con `fsync`, una escritura secuencial y rápida. ④ Responde «confirmado» a la aplicación; desde aquí el cambio es durable. ⑤ Más tarde, el escritor de fondo o el punto de control baja la página sucia a los archivos de datos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-4))

Cuando una aplicación recibe «COMMIT» en PostgreSQL, significa que el motor llamó a `fsync`, la llamada del sistema operativo que obliga a bajar los datos al medio físico, sobre el segmento del diario (en `pg_wal`, en archivos de 16 MiB por omisión). El motor no confía en que `write` baste: lo escrito con `write` puede quedarse en la caché de páginas del sistema, como se vio en el [capítulo de sistemas de archivos](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html), que explica también el diario (*journaling*) de los propios sistemas de archivos: la misma idea, aplicada a los metadatos del disco. Un `fsync` tarda del orden de milisegundos en un disco giratorio y de decenas a cientos de microsegundos en una unidad de estado sólido (SSD, *solid-state drive*), y por eso los motores agrupan: si varias transacciones confirman casi a la vez, un solo `fsync` sirve para todas (confirmación en grupo, *group commit*).

La durabilidad se puede relajar a conciencia. El parámetro `synchronous_commit = off` de PostgreSQL responde el COMMIT sin esperar el `fsync`: el diario baja unos instantes después. Si el servidor se cae en ese margen, se pierden las últimas confirmaciones, pero la base **no se corrompe**: la atomicidad se conserva. Es razonable para un contador de visitas y mal trato para una transferencia de dinero. Distinto es apagar `fsync` por completo, que sí puede corromper la base y solo se hace para cargas desechables.

SQLite tiene dos formas. Su modo clásico (*rollback journal*) hace lo contrario de PostgreSQL: antes de cambiar una página, copia su contenido original en un archivo de diario, y si algo falla, restaura las copias. Con `PRAGMA journal_mode = WAL` pasa a un diario de escritura anticipada (el archivo `-wal` junto a la base), en el que se agregan las páginas nuevas, y los lectores ya no bloquean al escritor.

## Recuperación tras una caída: rehacer y deshacer, y la idea de ARIES

Cuando el servidor se cae, la memoria desaparece, y con ella todas las páginas sucias y la cola de registros del diario que no se había bajado. Al volver a arrancar, el disco puede estar en un estado confuso en dos sentidos:

- Hay transacciones **confirmadas** cuyos cambios **no llegaron** a las páginas del disco. Eso exige **rehacer** (*redo*): volver a aplicar lo que dice el diario.
- Hay transacciones **sin confirmar** cuyos cambios **sí llegaron** a las páginas del disco, porque el motor las bajó para liberar memoria. Eso exige **deshacer** (*undo*): quitarlas.

El algoritmo más influyente para resolver ambas cosas se llama **ARIES** (*Algorithms for Recovery and Isolation Exploiting Semantics*) y lo publicaron en 1992 C. Mohan, Don Haderle, Bruce Lindsay, Hamid Pirahesh y Peter Schwarz, de IBM. Lo implementó DB2 y sus ideas están, con variantes, en SQL Server, InnoDB y en casi todos los libros de texto. Se apoya en tres principios: usar el WAL; **repetir la historia** durante el rehacer (volver a aplicar todo lo que está en el diario, incluso lo de las transacciones que luego se van a deshacer, para llegar exactamente al estado del momento de la caída); y **anotar en el diario también lo que se deshace**.

Para eso mantiene unas pocas estructuras. Cada página guarda el LSN del último registro que la modificó (`pageLSN`); cada registro guarda el LSN anterior de su misma transacción (`prevLSN`), de modo que las operaciones de una transacción forman una lista enlazada hacia atrás. En memoria hay una **tabla de transacciones** (las que están activas y su último LSN) y una **tabla de páginas sucias** (qué páginas pueden no estar al día en disco, y desde qué LSN: `recLSN`). Tras la caída, la recuperación tiene tres fases.

1. **Análisis** (*analysis*): lee el diario hacia adelante desde el último punto de control y reconstruye las dos tablas. Al terminar sabe qué transacciones **no** alcanzaron a confirmar (las perdedoras) y desde qué LSN podría haber páginas por rehacer.
2. **Rehacer** (*redo*): recorre el diario hacia adelante desde el LSN más antiguo de la tabla de páginas sucias. Por cada registro de cambio, mira la página en disco: si su `pageLSN` es menor que el LSN del registro, el cambio no está y lo aplica; si no, lo omite. Esa comparación hace que rehacer sea **idempotente** (*idempotent*: aplicarlo una vez o varias da lo mismo): repetirlo, aunque la máquina se caiga otra vez en medio de la recuperación, da el mismo resultado.
3. **Deshacer** (*undo*): recorre el diario hacia atrás siguiendo los `prevLSN` de las perdedoras. Por cada cambio, aplica el valor anterior y escribe en el diario un **registro de compensación** (*compensation log record*, CLR). Así, si el servidor se cae durante el deshacer, la recuperación siguiente no deshace dos veces lo mismo.

> **Laboratorio interactivo: Desenchufa el servidor: corta la corriente en medio de una transacción y mira la recuperación leer el WAL, rehacer y deshacer**
>
> Avanza el guion paso a paso y corta la corriente donde quieras. Prueba cortar justo después de que la página de Simón baja al disco (paso 3): sobra un cambio sin confirmar y la recuperación lo deshace. Corta después del COMMIT de T2 (paso 6): su cambio no había bajado a la página, y la recuperación lo rehace. Luego cambia la regla del WAL a «Se ignora» y corta tras el paso 3: la página de Simón bajó sin su registro y nadie sabe deshacerla. Cambia el COMMIT a «No espera» y corta justo después de confirmar T2.
>
> Simulador en JavaScript de un algoritmo de tipo ARIES (con rehacer y deshacer), no el de PostgreSQL, que no tiene fase de deshacer: cambia en memoria, anota en el diario, y baja las páginas después. Las tres filas son clientes reales de la base de Café Ejemplo: Simón Ríos (2, 354 puntos), Cecilia Salazar (15, 259) y Mauricio Tapia (10, 247). El punto de control de este simulador baja todas las páginas sucias antes de anotarse, como el de PostgreSQL.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-lab-1

Una variante importante. **PostgreSQL no hace fase de deshacer.** Su diario guarda cómo rehacer, pero no los valores anteriores: las versiones nuevas de las filas que escribió una transacción no confirmada simplemente quedan en las páginas, marcadas con el número de esa transacción, y como esa transacción no figura entre las confirmadas, ninguna consulta las ve (es el control de concurrencia multiversión, *multi-version concurrency control*, MVCC, del [capítulo 12](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html)); el proceso de limpieza (*vacuum*) las recoge después. Al arrancar tras una caída, PostgreSQL solo rehace el diario desde el último punto de control. InnoDB, en cambio, sí tiene un diario de deshacer (*undo log*) y una recuperación del estilo ARIES.

## Puntos de control

Si la recuperación empezara siempre desde el primer registro del diario, tardaría cada vez más, y el diario no se podría borrar nunca. El **punto de control** (*checkpoint*) resuelve ambas cosas: el motor baja al disco las páginas sucias que lleva acumuladas, anota en el diario un registro que dice «hasta aquí, todo lo anterior ya está en los datos» (junto con las transacciones activas en ese momento) y, desde entonces, la recuperación no necesita rehacer nada anterior. Los segmentos del diario más viejos se pueden reciclar.

Qué hay que hacer con cada transacción depende de dónde cayó respecto del punto de control y de la caída:

*Diagrama: **Después de la caída: qué se hace con cada transacción y en qué orden.** Una línea de tiempo con el punto de control y la caída, y cinco transacciones. T1 terminó antes del punto de control: no hay nada que hacer. T2 empezó antes y confirmó antes de la caída, y T3 empezó y confirmó después del punto de control: se rehacen. T4 empezó antes del punto de control y T5 después, y ninguna confirmó: se deshacen, y T4 obliga a leer el diario más atrás que el punto de control. Debajo, las tres fases de ARIES: análisis hacia adelante, rehacer hacia adelante y deshacer hacia atrás.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-5))

El punto de control tiene un costo y un ajuste. Bajar muchas páginas de golpe satura el disco y las consultas se frenan, así que PostgreSQL reparte la escritura a lo largo de un intervalo, y lo dispara cada cinco minutos (`checkpoint_timeout = 5min`) o cuando el diario crece hasta cierto tamaño (`max_wal_size`, 1 GB por omisión), lo que ocurra primero. **Puntos de control frecuentes acortan la recuperación pero cuestan más escrituras; los espaciados la alargan.** Hay además un efecto sutil: tras cada punto de control, el primer cambio a una página escribe la **página completa** en el diario (`full_page_writes`), para poder reconstruirla si el disco la dejó a medio escribir (una *página rota*, *torn page*), y por eso justo después de un punto de control el diario crece más rápido. El algoritmo ARIES original usa **puntos de control difusos** (*fuzzy checkpoints*), que no detienen el trabajo ni bajan las páginas: solo anotan el estado de las dos tablas. El del laboratorio es de los que bajan las páginas, como el de PostgreSQL.

En SQLite con diario WAL, el equivalente es el *checkpoint*: copia las páginas del archivo `-wal` al archivo de la base y lo reinicia; ocurre solo cada 1.000 páginas por omisión, o a pedido con `PRAGMA wal_checkpoint`.

### Práctica (en la terminal): Mata un programa en medio de una transacción y mira el diario de SQLite

Vas a lanzar un programa que cambia puntos y se «cae» a propósito con `os._exit`, sin cerrar nada, de dos maneras: antes del COMMIT y después. Luego lo abrirás otra vez. Trabaja sobre `copia.db`, que el primer comando (`nueva`) crea desde `cafeteria.db`; así parte siempre de Simón en 354 y Cecilia en 259 y puedes repetir la práctica entera.

Guarda este programa como `caida.py`.

```
import os
import shutil
import sqlite3
import sys

accion = sys.argv[1]

if accion == 'nueva':
    # copia desechable: cada vez se parte de cafeteria.db
    for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
        if os.path.exists(f):
            os.remove(f)
    shutil.copyfile('cafeteria.db', 'copia.db')
    print('copia.db nueva, a partir de cafeteria.db')
    sys.exit()

if accion == 'ver':
    # primero los archivos, antes de abrir la base; después los puntos
    print(sorted((f, os.path.getsize(f)) for f in os.listdir('.') if f.startswith('copia.db')))
    con = sqlite3.connect('copia.db', isolation_level=None)
    print(con.execute('SELECT id, puntos FROM clientes WHERE id IN (2, 15) ORDER BY id').fetchall())
else:
    con = sqlite3.connect('copia.db', isolation_level=None)
    con.execute('PRAGMA journal_mode = WAL')
    con.execute('PRAGMA wal_autocheckpoint = 0')
    con.execute('BEGIN')
    con.execute('UPDATE clientes SET puntos = puntos - 100 WHERE id = 2')
    con.execute('UPDATE clientes SET puntos = puntos + 100 WHERE id = 15')
    if accion == 'confirmar':
        con.execute('COMMIT')
    print('me mato', 'después del COMMIT' if accion == 'confirmar' else 'antes del COMMIT', flush=True)
    os._exit(1)
```

```
# Windows (PowerShell)
python caida.py nueva
python caida.py ver
python caida.py cortar
python caida.py ver
python caida.py confirmar
python caida.py ver
python caida.py ver

# macOS y Linux
python3 caida.py nueva
python3 caida.py ver
python3 caida.py cortar
python3 caida.py ver
python3 caida.py confirmar
python3 caida.py ver
python3 caida.py ver
```

**Qué observar:** el primer `ver` (tras `nueva`) muestra a Simón en 354 y a Cecilia en 259, y solo el archivo `copia.db`. Tras `cortar` (muerte antes del COMMIT), `ver` muestra los puntos igual: los cambios de una transacción sin confirmar no sobreviven; verás además `copia.db-shm` y un `copia.db-wal` de 0 bytes, porque la caída dejó esos archivos auxiliares pero la transacción no llegó al diario. Tras `confirmar` (muerte después del COMMIT), el primer `ver` lista un `copia.db-wal` con unos 4 KiB, que es donde estaba la transacción confirmada (el programa lista los archivos antes de abrir la base), y enseguida muestra 254 y 359: SQLite recuperó la base leyendo ese diario. En el último `ver` ya solo queda `copia.db`, porque el último en cerrar la base hizo el *checkpoint* y borró el diario. Los tamaños pueden variar un poco.

## Copias de seguridad, réplicas y recuperación a un punto en el tiempo

El diario protege contra una caída, no contra un error humano. Si alguien ejecuta `DELETE FROM detalle_pedido;` sin `WHERE` y confirma, el diario registrará con toda fidelidad ese borrado y la recuperación lo rehará sin quejarse: una transacción confirmada es, para el motor, una orden cumplida. Contra eso, contra un disco que muere, un incendio o un virus, hacen falta **copias de seguridad** (*backups*).

Hay dos familias. La **copia lógica** (*logical backup*) exporta el contenido como sentencias SQL o filas: `pg_dump` en PostgreSQL, `mysqldump` en MySQL, `.dump` en SQLite. Es portable y se puede hacer por tabla, pero es lenta de restaurar en bases grandes porque hay que reconstruir los índices. La **copia física** (*physical backup*) copia los archivos de datos tal cual, con `pg_basebackup` en PostgreSQL o la API de respaldo de SQLite: restaurar es copiar de vuelta, pero solo sirve para la misma versión y arquitectura. Una copia física tomada con el servidor en marcha no es consistente por sí sola (los archivos cambian mientras se copian), y lo arregla el diario: junto con ella se guarda el WAL generado durante la copia, que sirve para corregirla al restaurar.

Con esa pieza aparece la mejor aplicación del diario: el **archivado continuo** (*continuous archiving*). El motor guarda cada segmento del diario en un lugar seguro apenas se llena. Con una copia base más todos los segmentos posteriores se puede restaurar la base **hasta cualquier instante** (*point-in-time recovery*, PITR): se restaura la copia, se rehace el diario archivado y se le indica dónde detenerse, por ejemplo `recovery_target_time = '2026-03-17 14:31:00'`, un minuto antes del DELETE.

*Diagrama: **Copia base y diario archivado: recuperación a un punto en el tiempo.** Una línea de tiempo con una copia base tomada el lunes a las 02:00 y, debajo, los segmentos del diario archivados sin parar. El martes a las 14:32 alguien ejecuta un `DELETE` sin `WHERE`. La recuperación restaura la copia base, rehace el diario hasta las 14:31 y abre la base como estaba un minuto antes del error. Abajo, dos avisos: una réplica no es un respaldo, y las definiciones de RPO y RTO.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-6))

Dos siglas organizan la conversación con el negocio. El **objetivo de punto de recuperación** (*recovery point objective*, RPO) es cuántos datos se pueden perder: con una copia nocturna, hasta un día; con archivado continuo, unos segundos. El **objetivo de tiempo de recuperación** (*recovery time objective*, RTO) es cuánto tiempo puede estar la base fuera de servicio mientras se restaura. Cuanto menores son los dos, más cuestan.

Las **réplicas** (*replicas*) mantienen una segunda copia de la base, casi al día, en otro servidor. En PostgreSQL, la réplica física (*physical replica*, que copia los bloques de los archivos de datos, no las filas) recibe el flujo del WAL y lo rehace continuamente: es, literalmente, una recuperación que nunca termina. Sirve para la **alta disponibilidad** (*high availability*: si el servidor principal muere, la réplica ocupa su lugar) y para repartir lecturas. Pero **una réplica no es un respaldo**: replica también los errores. El DELETE sin WHERE se aplicó en la réplica a los pocos milisegundos y ahora los dos servidores están vacíos. Cómo se copian los datos entre servidores y qué se promete cuando hay retraso, particiones o varias réplicas es un problema de sistemas distribuidos que se trata en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html); por cuánto tiempo conservar las copias y cómo borrar con garantías está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html).

Las reglas que sobreviven a cualquier motor son pocas. Guardar copias en **más de un lugar** (la regla 3-2-1: tres copias, en dos tipos de medio, una fuera de sitio). Protegerlas con permisos distintos de los de la base. Y, sobre todo, **restaurarlas de verdad**, de forma periódica y en otro servidor: una copia que nunca se probó es una esperanza, no un respaldo. En PostgreSQL, herramientas como pgBackRest, Barman o WAL-G automatizan el archivado, la retención y la restauración.

### Práctica (en la terminal): Haz un respaldo, estropea la base y recupérala

Vas a copiar la base con la API de respaldo de SQLite, a «romper» la copia con un DELETE sin WHERE y a restaurarla. Como en las otras prácticas, el programa crea primero `copia.db` desde `cafeteria.db`, que no se toca. Guarda este programa como `respaldar.py`.

```
import os
import shutil
import sqlite3

# copia desechable: cada corrida parte de cafeteria.db
for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
    if os.path.exists(f):
        os.remove(f)
shutil.copyfile('cafeteria.db', 'copia.db')

origen = sqlite3.connect('copia.db')
respaldo = sqlite3.connect('respaldo.db')
origen.backup(respaldo)
respaldo.close()
origen.close()
print('respaldo listo')
```

Y este otro como `contar.py`:

```
import sqlite3

for archivo in ('copia.db', 'respaldo.db'):
    con = sqlite3.connect(archivo)
    print(archivo, con.execute('SELECT COUNT(*) FROM detalle_pedido').fetchone()[0], 'líneas de detalle')
    con.close()
```

```
# Windows (PowerShell)
python respaldar.py
python -c "import sqlite3; c = sqlite3.connect('copia.db'); c.execute('DELETE FROM detalle_pedido'); c.commit()"
python contar.py
Copy-Item respaldo.db copia.db -Force
python contar.py

# macOS y Linux
python3 respaldar.py
python3 -c "import sqlite3; c = sqlite3.connect('copia.db'); c.execute('DELETE FROM detalle_pedido'); c.commit()"
python3 contar.py
cp respaldo.db copia.db
python3 contar.py
```

**Qué observar:** que tras el DELETE, `copia.db` muestra 0 líneas de detalle mientras `respaldo.db` conserva las 3.237, y que al copiar el respaldo encima, la copia vuelve a tener las 3.237 (y `cafeteria.db` nunca se movió). Los pedidos registrados **después** del respaldo se habrían perdido: ese hueco es el RPO de este método. Para cerrarlo hace falta el diario archivado y la recuperación a un punto en el tiempo, que SQLite no ofrece sin herramientas externas y PostgreSQL trae de fábrica.

> **Un caso real.** En enero de 2017, un servicio público de alojamiento de repositorios sufrió una de las pérdidas de datos más comentadas de la industria. Intentando resincronizar una réplica de su base PostgreSQL, un ingeniero cansado borró por error el directorio de datos del **servidor principal** en vez del de la réplica. Cuando fueron a restaurar, los mecanismos de respaldo no servían como se esperaba (la copia lógica diaria fallaba en silencio por un desajuste de versiones, las instantáneas de disco no estaban activadas para las bases y el archivado del diario no estaba en uso), y tuvieron que volver a una instantánea manual tomada seis horas antes. El servicio estuvo caído unas dieciocho horas y se perdieron seis horas de datos. La empresa publicó una autopsia detallada: **las copias valen lo que valga la última restauración que se probó**.

## La idea clave

Una **transacción** agrupa varias operaciones en una unidad que se aplica entera o no se aplica (**ACID**: atomicidad, consistencia, aislamiento y durabilidad). Se abre con `BEGIN`, se confirma con `COMMIT` y se deshace con `ROLLBACK`, y los puntos de guardado permiten deshacer solo una parte. Para cumplirlo sin bajar cada página al disco, el motor aplica el **registro de escritura anticipada (WAL)**: antes de que una página cambiada llegue al disco, y antes de responder el `COMMIT`, el registro del cambio ya está en un diario que solo crece. Tras una caída, la recuperación (la idea de **ARIES**: análisis, rehacer y deshacer) lee el diario, rehace lo confirmado que no llegó a las páginas y deshace lo que no se confirmó. Los **puntos de control** acortan ese trabajo, y las **copias de seguridad** más el diario archivado permiten volver a cualquier instante, cosa que ninguna réplica hace. Escribir primero en el registro y después en los datos es lo que permite prometer durabilidad y atomicidad.

## Pruébate

### Pruébate

- **¿Qué ocurre con la transferencia de 100 puntos si se va la luz después del primer UPDATE, sin transacción? ¿Y con transacción, antes del COMMIT?**
  Respuesta: Sin transacción, el primer UPDATE ya se confirmó solo: Simón queda con 254 y Cecilia con 259, y 100 puntos desaparecen. Con transacción, al reiniciar el motor deshace lo provisional y quedan 354 y 259, como al principio.
- **¿Por qué se dice que la «C» de ACID depende de la aplicación?**
  Respuesta: Porque la base solo vigila las reglas que se le declararon (`CHECK`, claves, `UNIQUE`). Reglas como «la suma de Simón y Cecilia se conserva» solo se cumplen si la transacción está bien escrita.
- **¿Qué dos cosas exige la regla del WAL?**
  Respuesta: Que el registro de un cambio esté en el diario del disco antes de que baje la página que cambió, y que todos los registros de una transacción, con el de commit, estén en el disco antes de responder el COMMIT.
- **Un servidor se cae con T1 confirmada (su cambio no llegó a la página) y T2 sin confirmar (su cambio sí llegó). ¿Qué hace la recuperación con cada una?**
  Respuesta: Rehace T1, aplicando su cambio desde el diario porque la página tiene un LSN menor; y deshace T2, restaurando el valor anterior y anotando un registro de compensación.
- **¿Qué guarda un punto de control difuso de ARIES y por qué no necesita detener el trabajo?**
  Respuesta: Solo anota en el diario el estado de la tabla de transacciones y de la tabla de páginas sucias, sin bajar las páginas; la recuperación empieza a leer desde ahí.
- **¿Por qué una réplica no sustituye a una copia de seguridad?**
  Respuesta: Porque replica también los errores: un DELETE sin WHERE se aplica en la réplica a los pocos milisegundos. Una copia base con el diario archivado sí permite volver al minuto anterior.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *doublewrite buffer* de InnoDB y en qué se parece y se diferencia de `full_page_writes` en PostgreSQL?
   Pista: busca «InnoDB doublewrite buffer torn page».
2. ¿Por qué un disco con caché de escritura volátil puede responder «listo» a un `fsync` sin haber escrito, y cómo se comprueba?
   Pista: busca «pg_test_fsync write cache barrier».
3. ¿Qué diferencia hay entre la replicación física y la lógica de PostgreSQL, y qué permite hacer la lógica que la física no?
   Pista: busca «PostgreSQL logical replication publication subscription».
4. ¿Qué cuidado hace falta para respaldar una base con una instantánea del sistema de archivos (LVM, ZFS) y que quede consistente?
   Pista: busca «database backup filesystem snapshot crash consistent».
5. ¿Qué pasa si el servidor se cae justo en medio de un punto de control de ARIES, entre sus registros de inicio y de fin?
   Pista: busca «ARIES fuzzy checkpoint begin_checkpoint end_checkpoint master record».

## Para saber más

### Para saber más

- [PostgreSQL: Write-Ahead Logging (WAL)](https://www.postgresql.org/docs/current/wal-intro.html) · la explicación oficial de por qué y cómo, en inglés
- [PostgreSQL: Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html) · copia base, archivado y PITR paso a paso, en inglés
- [SQLite: Atomic Commit In SQLite](https://www.sqlite.org/atomiccommit.html) · cómo un motor de un solo archivo logra atomicidad y durabilidad, con todos los casos de falla, en inglés
- [Mohan et al., «ARIES» (1992)](https://web.stanford.edu/class/cs345d-01/rl/aries.pdf) · el artículo original de la recuperación, en inglés
- [Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) · la autopsia pública del caso real, en inglés

---

# Concurrencia y niveles de aislamiento

*En la cafetería de Mirador queda un solo Pastel de zanahoria y dos cajeros lo venden a la vez. Cada uno mira el inventario, ve uno y lo vende; la base queda con 0 y se entregaron dos. Este capítulo explica por qué ocurre, qué otras anomalías existen, qué significa que un horario sea serializable, cómo lo logran los bloqueos y las versiones múltiples, qué hace de verdad cada nivel de aislamiento en cada motor y cuál es la herramienta correcta para evitar el problema del último pastel.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html.

El material de Computación está en proceso de curado: puede tener errores.

## Dos cajeros venden el último pastel: el problema de la concurrencia

En Café Ejemplo Mirador (sucursal 3) el inventario dice que quedan `existencias = 1` del Pastel de zanahoria. Ignacio Peña, el cajero, y Alicia Bravo, la barista, atienden a dos clientes distintos casi al mismo tiempo. Cada uno ejecuta la misma lógica, que se ve razonable:

```
SELECT existencias FROM inventario WHERE sucursal_id = 3 AND producto_id = 14;   -- ve 1: hay pastel
-- la aplicación calcula 1 - 1 = 0 y entrega el pastel
UPDATE inventario SET existencias = 0 WHERE sucursal_id = 3 AND producto_id = 14;
```

Si las dos lecturas ocurren antes de que alguna de las dos escrituras se confirme, las dos ven un pastel, las dos lo venden y las dos escriben 0. El resultado: dos pasteles entregados, uno solo descontado y ningún error en ninguna parte. Ninguna de las dos transacciones, mirada por separado, tiene fallas; el problema está en cómo se **intercalan**.

> **Imagínalo así.** Es el mismo problema de dos cajeros que depositan en una misma cuenta del [capítulo de sincronización de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html), pero con un archivo de datos en lugar de una variable en memoria: **leer, decidir, escribir** son tres pasos, y si otro entra en medio, la decisión se tomó con un dato que ya no era cierto. La diferencia es que aquí quien arbitra no es un programador con cerrojos, sino el motor, y se le pide solo con elegir un nivel de aislamiento o con escribir la sentencia correcta.

La **concurrencia** (*concurrency*) es que varias transacciones se ejecuten a la vez sobre los mismos datos. No se puede evitar: una cadena de cafeterías tiene docenas de cajas conectadas, y una base que atendiera de a una transacción por vez se volvería el cuello de botella de toda la empresa. El **aislamiento** (*isolation*), la «I» de ACID del [capítulo anterior](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html), es la promesa de que, aunque se ejecuten a la vez, cada transacción se comportará como si estuviera sola. Pero cumplir esa promesa del todo cuesta rendimiento, y por eso casi todos los motores ofrecen varios **niveles** (*isolation levels*) con garantías distintas y precios distintos. De ahí sale la pregunta central del capítulo: *¿qué le deja pasar cada nivel, y cómo lo logra?*

*Diagrama: **La actualización perdida: dos cajeros y un solo pastel.** Tres participantes: Ignacio, la fila de inventario con `existencias = 1` y Alicia. ① Ignacio lee y ve 1. ② Alicia lee y también ve 1. ③ Ignacio escribe 0 y confirma. ④ Alicia escribe 0, un valor calculado con su lectura ya vieja, y confirma. Resultado: dos pasteles vendidos y un solo descuento, porque el segundo `UPDATE` pisó el primero.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-1))

## Anomalías: lectura sucia, lectura no repetible, fantasmas, actualización perdida y sesgo de escritura

Una **anomalía** (*anomaly*) es un resultado que no podría ocurrir si las transacciones se ejecutaran de una en una. El estándar de SQL define las tres primeras, y la investigación posterior (sobre todo el artículo de Hal Berenson y colegas, de 1995) agregó las otras. Cada una tiene su ejemplo en Café Ejemplo.

**Lectura sucia** (*dirty read*): una transacción lee un cambio que otra todavía no confirmó y que quizá nunca se confirme. La transferencia de Simón resta 100 puntos y, antes de confirmar, la analista lee los puntos de Simón y ve 254; luego la transferencia se cancela con `ROLLBACK` y los puntos vuelven a 354. La analista trabajó con un valor que nunca existió.

**Lectura no repetible** (*non-repeatable read*): una transacción lee la misma fila dos veces y obtiene valores distintos porque otra confirmó un cambio entre las dos lecturas. La analista consulta el precio del Capuchino (2,75), y mientras prepara su informe alguien lo sube a 3,00 y confirma; la segunda lectura da 3,00 en la misma transacción.

**Fantasma** (*phantom read*): una transacción repite una consulta con un criterio y obtiene **filas nuevas** que antes no estaban. Cuenta los clientes del barrio Mirador (7), alguien da de alta uno nuevo, y la segunda cuenta da 8. Las filas que ya estaban no cambiaron; apareció una que cumple el mismo criterio.

**Actualización perdida** (*lost update*): dos transacciones leen el mismo valor, cada una calcula uno nuevo a partir de él y la segunda escritura pisa a la primera. Es el pastel.

**Sesgo de escritura** (*write skew*): dos transacciones leen un mismo conjunto de filas, deciden con lo que leyeron y escriben **filas distintas**, de modo que ninguna pisa a la otra, pero entre las dos violan una regla. En Mirador debe haber siempre al menos una persona en turno. Ignacio y Alicia piden salir a la vez; cada uno cuenta cuántos hay en turno, ve 2 y se da de baja. Quedan 0. No hubo escritura sobre la misma fila, así que ningún mecanismo basado en choques de escritura lo detecta.

> **Laboratorio interactivo: Dos sesiones lado a lado: ejecuta paso a paso dos transacciones en cada nivel de aislamiento y mira qué anomalía aparece**
>
> Elige un escenario y deja el nivel en READ COMMITTED; pulsa «Siguiente del orden sugerido» y mira cómo B lee un valor y luego otro. Cambia el nivel a REPEATABLE READ y repite: la lectura no repetible y el fantasma desaparecen, y la actualización perdida se convierte en un error. El sesgo de escritura solo desaparece en SERIALIZABLE. Para ver una lectura sucia, elige «Con lectura sucia real» y READ UNCOMMITTED. Vuelve aquí cuando llegues a las secciones 7 y 8: los escenarios «Arreglo» muestran cómo se evita el pastel perdido.
>
> Simulador en JavaScript con versiones múltiples (MVCC) que sigue el comportamiento de PostgreSQL: cada sesión tiene su instantánea (en READ COMMITTED, una por sentencia; en los otros dos niveles, una desde su primera sentencia), un UPDATE sobre una fila que otra transacción está cambiando espera, y SERIALIZABLE detecta dependencias de lectura y escritura como el SSI de PostgreSQL, de forma simplificada. Tras un error, la aplicación hace ROLLBACK y la sesión termina; reintentar sería una transacción nueva. Los nombres de las dos sesiones son los empleados de Mirador en `cafeteria.sql`.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-lab-1

Conviene retener la forma común de las cinco: son siempre **una lectura que se usa después de que dejó de ser cierta**, o una escritura calculada con ella. Los niveles de aislamiento son, en el fondo, una lista de cuáles de estas lecturas viejas permite el motor.

## Serializabilidad y el grafo de precedencia

Para decir con precisión qué es «portarse como si estuvieran solas», se usa la idea de **horario** (*schedule*): el orden en que se intercalan las operaciones de varias transacciones. Escribimos $R_i(X)$ para «la transacción $T_i$ lee el dato $X$» y $W_i(X)$ para «escribe $X$». El horario de los dos cajeros es $R_1(X)\, R_2(X)\, W_1(X)\, W_2(X)$, con $X$ las existencias del pastel. Un horario es **serial** si ejecuta cada transacción entera antes de la siguiente, como $R_1(X)\, W_1(X)\, R_2(X)\, W_2(X)$. Los horarios seriales son correctos por construcción, y en este caso el segundo cajero leería 0 y diría «no hay pastel». La meta es dejar que las operaciones se intercalen (por rendimiento) pero con un resultado **equivalente a algún orden serial**.

**Definición 12.1** (operaciones en conflicto y serializabilidad por conflictos). Un **horario** es un orden total de las operaciones de varias transacciones que respeta el orden interno de cada una. Dos operaciones están **en conflicto** (*conflict*) si pertenecen a transacciones distintas, tocan el mismo dato y al menos una es una escritura: lectura-escritura, escritura-lectura o escritura-escritura. Dos horarios son **equivalentes en conflictos** si ordenan igual todos los pares de operaciones en conflicto. Un horario es **serializable por conflictos** (*conflict serializable*) si es equivalente en conflictos a algún horario serial.

La razón de fondo es que dos lecturas del mismo dato conmutan (da igual cuál va primero), y dos operaciones sobre datos distintos también; solo el orden de las que están en conflicto puede cambiar el resultado. Se pueden reordenar las demás sin cambiar nada. Hay una definición más amplia, la **serializabilidad de vista** (*view serializability*), pero decidirla es un problema NP-completo (*NP-complete*: sin algoritmo rápido conocido; Papadimitriou, 1979), y por eso los motores usan la de conflictos.

La herramienta para decidirlo es el **grafo de precedencia** (*precedence graph*, o *serialization graph*): un nodo por transacción y una flecha $T_i \to T_j$ cuando una operación de $T_i$ está en conflicto con una posterior de $T_j$, es decir, cuando $T_i$ tiene que ir antes que $T_j$ para dar el mismo resultado.

**Teorema 12.2** (criterio del grafo de precedencia). Un horario es serializable por conflictos si y solo si su grafo de precedencia no tiene ciclos. En ese caso, cualquier orden topológico del grafo es un orden serial equivalente.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#c12-precedencia).** Si hay un orden serial equivalente, en él cada flecha $T_i \to T_j$ obliga a que $T_i$ vaya antes que $T_j$, y un ciclo exigiría que alguna transacción fuera antes que ella misma: no hay ciclos. Recíprocamente, si no hay ciclos, existe un orden topológico $T_{k_1}, T_{k_2}, \dots$; el horario serial que ejecuta las transacciones en ese orden pone cada par en conflicto en el mismo orden que el horario original, porque toda flecha va de una transacción anterior a una posterior. $\blacksquare$

∎

Con el pastel: $R_1(X)$ antes de $W_2(X)$ da $T_1 \to T_2$, y $R_2(X)$ antes de $W_1(X)$ da $T_2 \to T_1$. Hay un ciclo, el horario no es serializable, y eso es exactamente lo que se siente como «la venta se perdió». En el horario serial de cada uno por su cuenta, solo hay $T_1 \to T_2$.

*Diagrama: **El grafo de precedencia: un ciclo es un horario no serializable.** A la izquierda, el horario intercalado $R_1(X)\,R_2(X)\,W_1(X)\,W_2(X)$ de los dos cajeros: $R_1(X)$ antes de $W_2(X)$ da la flecha $T_1 \to T_2$, y $R_2(X)$ antes de $W_1(X)$ da $T_2 \to T_1$. Las dos forman un ciclo y no existe un orden serial equivalente. A la derecha, el mismo conjunto de operaciones ejecutado entero un cajero tras otro: una sola flecha $T_1 \to T_2$, sin ciclo, equivalente al orden serial $T_1, T_2$.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-3))

> **Laboratorio interactivo: Grafo de precedencia: arma un horario de operaciones y mira si tiene ciclo, es decir, si no es serializable**
>
> Carga el horario «Actualización perdida» y mira cómo cada par en conflicto traza una flecha y cómo dos flechas opuestas forman un ciclo. Carga «Intercalado pero serializable» (sin conflictos) y «Uno entero y luego el otro». Después elige «En blanco» y agrega operaciones una a una: intenta construir un horario con tres transacciones que se intercalan y siguen siendo serializables, y otro donde la tercera transacción cierra un ciclo.
>
> Dos operaciones de transacciones distintas están en conflicto si tocan el mismo dato y al menos una es una escritura (lectura-escritura, escritura-lectura o escritura-escritura). Cada conflicto traza una flecha de la transacción que operó primero a la que operó después. Si el grafo no tiene ciclos, el horario es equivalente a uno serial, y se muestra uno de esos órdenes. Si tiene un ciclo, ninguna ordenación en serie da el mismo resultado.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-lab-2

Probar la serializabilidad de un horario ya ocurrido es fácil con el grafo. Lo difícil es **garantizarla** con horarios que todavía no ocurrieron, sin conocer qué harán las transacciones, y para eso hay dos grandes familias de técnicas: bloquear (siguiente sección) y versionar (la que sigue).

## Bloqueo en dos fases (2PL), bloqueos compartidos y exclusivos, e interbloqueos

La idea más directa es que, antes de tocar un dato, la transacción pida permiso y retenga el dato hasta terminar. Un **bloqueo** (*lock*) es ese permiso. Hay dos clases principales: el **compartido** (*shared*, S), que se pide para leer y permite que otros también lean, y el **exclusivo** (*exclusive*, X), que se pide para escribir y no admite a nadie más. Dos transacciones pueden leer a la vez; si una escribe, las demás esperan.

El **bloqueo en dos fases** (*two-phase locking*, 2PL) agrega una única regla de orden: **una vez que una transacción suelta un bloqueo, no puede tomar ningún otro**. Su vida tiene así dos fases: una **de crecimiento** (*growing*), en la que solo toma bloqueos, y una **de liberación** (*shrinking*), en la que solo los suelta. Casi todos los motores que bloquean usan la variante **estricta** (*strict 2PL*), que retiene los bloqueos exclusivos hasta el `COMMIT` o el `ROLLBACK`: así nadie lee un valor sin confirmar, que es la lectura sucia.

**Teorema 12.3** (el bloqueo en dos fases garantiza serializabilidad (Eswaran, Gray, Lorie y Traiger, 1976)). Si todas las transacciones de un horario obedecen el bloqueo en dos fases, el horario es serializable por conflictos.

**Demostración · [Teorema 12.3](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#c12-2pl).** Sea $L_i$ el instante en que $T_i$ toma su último bloqueo (su punto de bloqueo máximo). Si hay una flecha $T_i \to T_j$, existe un dato en el que $T_i$ operó primero y $T_j$ después, con una de las dos operaciones al menos de escritura: sus bloqueos son incompatibles, así que $T_i$ lo soltó antes de que $T_j$ lo tomara. Por la regla de las dos fases, $T_i$ ya había tomado todos sus bloqueos al soltarlo, de modo que $L_i$ es anterior a la toma de $T_j$, que es anterior a $L_j$. Luego $L_i < L_j$ en cada flecha, no hay ciclos, y se aplica el criterio del grafo. $\blacksquare$

∎

*Diagrama: **El bloqueo en dos fases, la compatibilidad y un interbloqueo.** Arriba a la izquierda, los bloqueos que tiene una transacción a lo largo del tiempo: crecen hasta un punto máximo y después solo se sueltan (en el 2PL estricto, todos de golpe en el `COMMIT`). Arriba a la derecha, la matriz de compatibilidad: solo compartido con compartido es compatible. Abajo, dos transferencias en sentido contrario: $T_1$ pasa de Simón a Cecilia y $T_2$ de Cecilia a Simón; cada una tiene la fila de uno y espera la del otro, y el grafo de espera tiene un ciclo.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-4))

| La que ya lo tiene \ La que lo pide | Compartido (S) | Exclusivo (X) |
|---|---|---|
| **Compartido (S)** | se concede | espera |
| **Exclusivo (X)** | espera | espera |

El costo del 2PL es doble. Primero, **los lectores bloquean a los escritores y viceversa**: la analista que recorre todas las ventas del trimestre mantiene bloqueos compartidos que dejan esperando a las cajas que quieren escribir. Segundo, aparecen los **interbloqueos** (*deadlocks*). La transferencia de Simón a Cecilia bloquea primero la fila de Simón y luego la de Cecilia; la transferencia inversa bloquea primero la de Cecilia y luego la de Simón. Si ocurren a la vez, cada una tiene la fila que la otra necesita y ninguna avanza. Los interbloqueos en general están en el [capítulo de interbloqueos de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html); aquí, lo propio de las bases de datos.

Un motor de bases de datos casi nunca los previene: los **detecta**. Mantiene un **grafo de espera** (*wait-for graph*) con una flecha $T_i \to T_j$ cuando $T_i$ espera un bloqueo que tiene $T_j$, y busca ciclos. PostgreSQL lo revisa solo cuando una espera dura más de `deadlock_timeout` (1 segundo por omisión) y, si encuentra un ciclo, **aborta a una de las transacciones** con `ERROR: deadlock detected` (código `40P01`); la otra continúa. La aplicación debe estar preparada para reintentar la abortada. Y se previenen casi siempre con una convención: **tomar los bloqueos en el mismo orden**, por ejemplo siempre actualizar primero el cliente de menor `id`, con lo cual las dos transferencias del ejemplo bloquearían primero la fila de Simón (id 2) y no podrían formar el ciclo.

Los bloqueos tienen además **granularidad** (*granularity*, el tamaño de lo que se bloquea): de fila, de página, de tabla. Más fino significa más concurrencia y más memoria de gestión; los motores toman bloqueos de fila para lo habitual y de tabla para operaciones como `ALTER TABLE`. Y quedan los fantasmas: un bloqueo sobre filas existentes no protege contra filas que todavía no existen, y por eso los motores con bloqueos usan **bloqueos de rango sobre el índice** (*next-key locks* en InnoDB, que los toma ya en su nivel por omisión, REPEATABLE READ, y no solo en SERIALIZABLE; bloqueos de rango en el SERIALIZABLE de SQL Server), con el índice del [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html).

## MVCC: cada transacción ve su propia versión

Los bloqueos sacrifican la lectura. El **control de concurrencia multiversión** (*multi-version concurrency control*, MVCC) hace lo contrario: **en lugar de pisar el dato, guarda una versión nueva, y deja que cada transacción lea la versión que le corresponde**. La idea la formuló David Reed en su tesis de 1978 y hoy la usan PostgreSQL, Oracle, MySQL con InnoDB, y SQL Server en sus modos de instantánea. La regla que resume su atractivo: **los lectores no bloquean a los escritores, y los escritores no bloquean a los lectores.**

> **Imagínalo así.** Piensa en un archivo de planos en lugar de un pizarrón. Con un pizarrón, quien escribe borra lo anterior y quien estaba mirando ve cómo cambia en medio de su lectura; para evitarlo hay que impedir que lean mientras alguien escribe. Con planos, cada cambio es una hoja nueva con su sello de fecha y el autor; las hojas viejas no se tiran, y cada lector recibe, al empezar, el juego de hojas que estaba vigente en ese instante. Lo que se publique después no le llega a su mesa.

En PostgreSQL esto se ve a simple vista. Cada versión de una fila (*tuple*) lleva dos campos ocultos: `xmin`, el número de la transacción que la creó, y `xmax`, el de la que la reemplazó o borró (0 si sigue vigente). Un `UPDATE` no modifica la versión: **crea una nueva** con su propio `xmin` y marca en la vieja su `xmax`. Un `DELETE` solo pone el `xmax`. Cada versión tiene también su posición física, `ctid`.

Cada transacción trabaja con una **instantánea** (*snapshot*): la lista de las transacciones que estaban en curso cuando se tomó, más el límite de las que ya existían. Una versión es **visible** para una transacción si la transacción que la creó (`xmin`) **había confirmado antes de su instantánea**, y la que la reemplazó (`xmax`), si existe, no. Ese es todo el mecanismo: las versiones de transacciones activas, abortadas o posteriores a la instantánea no se ven. El registro de cuáles transacciones confirmaron lo lleva PostgreSQL aparte, en `pg_xact`.

*Diagrama: **MVCC con el precio del Capuchino.** La fila tiene dos versiones: la versión 1 (`xmin` = 148, `xmax` = 150, precio 2,75) y la versión 2 (`xmin` = 150, `xmax` = 0, precio 3,00); la transacción 150 hizo el `UPDATE` y confirmó. El lector $T_1$ tomó su instantánea cuando 150 aún estaba activa, así que ve la versión 1; el lector $T_2$ la tomó después y ve la versión 2. Abajo, las consecuencias: nadie bloquea a nadie por leer, la versión 1 es basura pero $T_1$ todavía puede verla, y `VACUUM` la elimina cuando ya ninguna transacción abierta puede verla.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-5))

Hay un precio: las versiones viejas se acumulan. El proceso de limpieza, `VACUUM` (que PostgreSQL lanza solo, como *autovacuum*), elimina las que **ninguna transacción abierta puede ver**. Por eso una transacción que se deja abierta durante horas retiene todas las versiones que pudo haber visto y la tabla crece sin remedio: es la razón por la que las transacciones deben ser cortas. Oracle y MySQL (InnoDB) dejan en la tabla solo la versión nueva y guardan los valores viejos en un **registro de deshacer** (*undo log*), que se consulta para reconstruir lo que ve una lectura antigua.

La instantánea se toma en momentos distintos según el nivel. En **READ COMMITTED**, **cada sentencia** toma la suya: dentro de una transacción, dos SELECT pueden ver mundos distintos. En **REPEATABLE READ** y **SERIALIZABLE**, la instantánea se toma **una vez**, con la primera sentencia de la transacción (no con el `BEGIN`), y todas las lecturas la usan.

> **Laboratorio interactivo: MVCC por dentro: mira las versiones de una fila y cuál ve cada transacción según su instantánea**
>
> Empieza T1 y T2 con READ COMMITTED; en T2 haz un UPDATE y confirma, y luego un SELECT en T1: la columna «la ve T1» pasa de la versión 1 a la 2. Repite todo con REPEATABLE READ (haz un SELECT en T1 antes del UPDATE): T1 sigue viendo la versión vieja. Pulsa VACUUM con T1 todavía abierta y mira que no puede limpiar nada. Prueba también que dos UPDATE a la vez hacen esperar a uno, y en REPEATABLE READ le dan un error. Más abajo, la misma idea en PostgreSQL de verdad.
>
> La fila es el precio del Capuchino (2,75 USD). Cada `UPDATE precio = precio + 0,25` no cambia la fila: crea una versión nueva y marca la vieja. Empieza dos transacciones, cambia el precio en una y lee desde la otra, en cada nivel.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-lab-3

### Práctica (en la terminal): Dos conexiones a la misma base: una lee con su instantánea mientras la otra cambia el precio

Vas a abrir **dos conexiones** a `cafeteria.db` desde un mismo programa de Python, con SQLite en modo WAL (*write-ahead log*, el diario de escritura anticipada de la sección de recuperación del capítulo anterior), en el que un lector ve una instantánea estable aunque otra conexión escriba y confirme. Usa la carpeta `bd` con tu `cafeteria.db`. El programa empieza copiándola a `copia.db` (desechable) y trabaja ahí: `cafeteria.db` no se toca y puedes repetirla. Guarda este programa como `dos_conexiones.py`.

```
import os
import shutil
import sqlite3

# copia desechable: cada corrida parte de cafeteria.db
for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
    if os.path.exists(f):
        os.remove(f)
shutil.copyfile('cafeteria.db', 'copia.db')

a = sqlite3.connect('copia.db', isolation_level=None)
b = sqlite3.connect('copia.db', isolation_level=None, timeout=0.2)
a.execute('PRAGMA journal_mode = WAL')

def precio(con):
    return float(con.execute('SELECT precio FROM productos WHERE id = 3').fetchone()[0])

a.execute('BEGIN')
print('A lee el precio:', precio(a))
b.execute('UPDATE productos SET precio = 3.00 WHERE id = 3')
print('B cambia el precio a 3.00 y confirma')
print('A lee otra vez, en la misma transacción:', precio(a))
try:
    a.execute('UPDATE productos SET precio = 3.25 WHERE id = 3')
except sqlite3.OperationalError as e:
    print('A intenta escribir y recibe:', e)
a.execute('ROLLBACK')
print('A, ya sin transacción:', precio(a))
```

```
# Windows (PowerShell)
python dos_conexiones.py

# macOS y Linux
python3 dos_conexiones.py
```

**Qué observar:** que A lee 2.75 las dos veces aunque B ya confirmó 3.00: la transacción de A trabaja con su instantánea. Que cuando A, con una instantánea vieja, intenta escribir sobre la fila que B cambió, SQLite la rechaza con `database is locked` (en este caso es un error de serialización, parecido al `40001` de PostgreSQL): A no puede pisar un cambio que no vio. Y que al terminar la transacción, A ve 3.0. SQLite admite un solo escritor a la vez; PostgreSQL admite muchos escritores y los hace esperar fila por fila.

## Aislamiento de instantánea y el aislamiento serializable de instantánea (SSI)

Si cada transacción lee de su instantánea y escribe versiones nuevas, queda un caso por resolver: dos transacciones que **escriben la misma fila**. El **aislamiento de instantánea** (*snapshot isolation*, SI), formalizado por Berenson y colegas en 1995, lo resuelve con la regla de **«el primero que actualiza gana»**: la segunda transacción espera a que la primera termine; si confirmó, la segunda aborta con un error de serialización (el `40001` de PostgreSQL), y si la primera abortó, la segunda continúa. Así se evitan las actualizaciones perdidas: es el error que vio el segundo cajero en el laboratorio con REPEATABLE READ. PostgreSQL ofrece SI como su nivel REPEATABLE READ.

El SI es muy atractivo: lecturas que nunca esperan, sin lecturas sucias, no repetibles ni fantasmas. Pero **no es serializable**: deja pasar el sesgo de escritura. En el ejemplo de las dos personas que piden salir del turno, ninguna escribe la fila de la otra, así que no hay choque: cada una vio una instantánea donde la otra seguía en turno. Es la anomalía que Berenson y colegas identificaron, y que Oracle, con un SERIALIZABLE que en realidad es SI, dejó abierta durante décadas.

La solución se publicó en 2008: el **aislamiento serializable de instantánea** (*serializable snapshot isolation*, SSI), de Michael Cahill, Uwe Röhm y Alan Fekete, que PostgreSQL implementó desde la versión 9.1 (2011) y describieron Dan Ports y Kevin Grittner en 2012. Se queda con el SI y le agrega **vigilancia**. Observa que el sesgo de escritura es un ciclo del grafo de precedencia con un tipo especial de flecha: la **dependencia de lectura-escritura** (*rw-antidependency*), que dice «yo leí algo que tú después escribiste». En el sesgo, $T_1$ leyó las filas de turno que $T_2$ escribió, y $T_2$ leyó las que $T_1$ escribió: dos flechas rw en sentidos opuestos. Cahill y colegas demostraron que en todo ciclo producido por SI hay una **estructura peligrosa** (*dangerous structure*): dos flechas rw consecutivas entre transacciones concurrentes. El motor anota qué lee cada transacción serializable (sin bloquear a nadie) y, cuando una está por confirmar y completaría esa estructura, **la aborta** con el mismo `40001`.

*Diagrama: **SSI: el motor vigila las dependencias de lectura-escritura.** $T_1$ (Ignacio) y $T_2$ (Alicia) leen cuántas personas hay en turno (2) y cada una escribe su propia fila. Dos flechas rw opuestas las unen: $T_1$ leyó lo que $T_2$ escribió, y $T_2$ leyó lo que $T_1$ escribió. Con aislamiento de instantánea ambas confirman y no queda nadie en turno; con SERIALIZABLE (SSI) el motor detecta el ciclo de dos flechas y aborta a la segunda que intenta confirmar, que reintenta y ve ya una sola persona en turno.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-6))

El precio de SSI es que **a veces aborta de más** (falsos positivos: la estructura peligrosa es una condición necesaria, no suficiente) y que **la aplicación debe reintentar**. Toda aplicación que use SERIALIZABLE, y en general las que usan REPEATABLE READ, necesita un ciclo de reintentos alrededor de cada transacción:

```
import psycopg

def con_reintentos(conn, trabajo, intentos=5):
    for n in range(intentos):
        try:
            with conn.transaction():
                return trabajo(conn)
        except psycopg.errors.SerializationFailure:   # SQLSTATE 40001
            if n == intentos - 1:
                raise                                  # tras varios fracasos, avisar
```

En el sesgo de escritura, al reintentar, la transacción abortada leerá ya una sola persona en turno y no se dará de baja: la regla se conserva. Para las bases con un solo servidor, esta es la receta más simple: **elige SERIALIZABLE y reintenta**; la corrección queda en el motor y no en la disciplina de cada programador.

## Los niveles de SQL y lo que hace de verdad cada motor

El estándar SQL define cuatro niveles por las anomalías que prohíbe, solo con las tres primeras de la lista:

| Nivel (estándar) | Lectura sucia | No repetible | Fantasma |
|---|---|---|---|
| READ UNCOMMITTED | posible | posible | posible |
| READ COMMITTED | no | posible | posible |
| REPEATABLE READ | no | no | posible |
| SERIALIZABLE | no | no | no |

Se elige con `BEGIN ISOLATION LEVEL REPEATABLE READ;` (o `SET TRANSACTION ISOLATION LEVEL …`). El problema, que Berenson y colegas dejaron por escrito en su crítica de 1995, es que **el estándar es ambiguo y está incompleto**: no menciona la actualización perdida ni el sesgo de escritura, y no cuenta el aislamiento de instantánea, que no encaja en ninguna fila. Por eso el nombre de un nivel dice poco de lo que un motor garantiza; hay que mirar el motor.

*Diagrama: **Qué deja pasar cada nivel en PostgreSQL.** Una matriz de cinco anomalías por cuatro niveles. La lectura sucia no ocurre en ninguno. La lectura no repetible y el fantasma pueden ocurrir en READ UNCOMMITTED y READ COMMITTED y no en REPEATABLE READ ni SERIALIZABLE. La actualización perdida (con el valor calculado en la aplicación) puede ocurrir en los dos primeros y da error `40001` en los dos últimos. El sesgo de escritura puede ocurrir hasta REPEATABLE READ y solo SERIALIZABLE lo impide, con `40001`. En PostgreSQL, READ UNCOMMITTED se comporta como READ COMMITTED.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-2))

| Motor | Nivel por omisión | Cómo lo hace | Lo que conviene saber |
|---|---|---|---|
| **PostgreSQL** | READ COMMITTED | MVCC; REPEATABLE READ es aislamiento de instantánea; SERIALIZABLE es SSI | READ UNCOMMITTED equivale a READ COMMITTED. Los errores `40001` y `40P01` se reintentan |
| **MySQL (InnoDB)** | REPEATABLE READ | MVCC con bloqueos de siguiente llave | Un `UPDATE` lee la última versión confirmada, no la de la instantánea: no avisa de la actualización perdida si el valor se calculó en la aplicación. En SERIALIZABLE, los SELECT toman bloqueos compartidos |
| **SQL Server** | READ COMMITTED, con bloqueos | Bloqueos; con `READ_COMMITTED_SNAPSHOT` o el nivel `SNAPSHOT`, versiones | Su SERIALIZABLE usa bloqueos de rango: más seguro, con más esperas e interbloqueos |
| **Oracle** | READ COMMITTED | Versiones con registro de deshacer | Su SERIALIZABLE es aislamiento de instantánea: admite el sesgo de escritura. No tiene READ UNCOMMITTED ni REPEATABLE READ |
| **SQLite** | SERIALIZABLE | Un solo escritor a la vez; en modo WAL, los lectores no bloquean al escritor | No admite escrituras concurrentes: espera o falla con `database is locked` |

Tres lecciones prácticas de la tabla. Primero, **el mismo nombre no garantiza lo mismo**: «REPEATABLE READ» en PostgreSQL no admite fantasmas, y en MySQL admite la actualización perdida de la aplicación. Segundo, el nivel por omisión casi siempre es **más débil** de lo que parece: con READ COMMITTED el pastel se pierde si el valor lo calcula la aplicación. Tercero, cuando el negocio depende de una regla entre varias filas, la única opción segura es un SERIALIZABLE de verdad o una restricción en la base.

## `SELECT ... FOR UPDATE`, bloqueo optimista y la columna de versión

No siempre hace falta subir el nivel de aislamiento. Para el pastel hay cuatro arreglos concretos, de menor a mayor esfuerzo, y el laboratorio del principio los trae como escenarios.

**1. El `UPDATE` con guarda.** La resta se hace en la base, no en la aplicación, con una condición que impide dejar existencias negativas:

```
UPDATE inventario SET existencias = existencias - 1
 WHERE sucursal_id = 3 AND producto_id = 14 AND existencias > 0;
```

La aplicación mira cuántas filas cambió: 1 significa que vendió; 0, que ya no había. Es la más barata y recomendable cuando alcanza. En READ COMMITTED funciona porque el segundo `UPDATE` espera a que el primero termine y **vuelve a evaluar la condición** sobre la fila ya actualizada: existencias es 0 y la guarda no se cumple. Dentro de un solo `UPDATE`, la lectura y la escritura son una operación atómica.

**2. El bloqueo pesimista con `SELECT … FOR UPDATE`.** Cuando la lógica necesita leer, pensar y luego escribir, el `SELECT` pide un bloqueo exclusivo sobre las filas que devuelve: quien llegue después **espera** hasta que la primera transacción termine, y entonces lee el valor ya actualizado.

```
BEGIN;
SELECT existencias FROM inventario WHERE sucursal_id = 3 AND producto_id = 14 FOR UPDATE;
-- la aplicación decide con un valor que nadie más puede cambiar mientras tanto
UPDATE inventario SET existencias = existencias - 1 WHERE sucursal_id = 3 AND producto_id = 14;
COMMIT;
```

Se llama **pesimista** porque supone que habrá choque y lo previene por adelantado. Cuesta esperas. Existen variantes: `FOR SHARE` (bloqueo compartido), `NOWAIT` (falla de inmediato en lugar de esperar) y `SKIP LOCKED` (salta las filas bloqueadas por otras; es la base de las colas de trabajos en una tabla, en PostgreSQL y en MySQL 8).

**3. El bloqueo optimista con una columna de versión.** Se agrega una columna `version` a la tabla (`ALTER TABLE inventario ADD COLUMN version INTEGER NOT NULL DEFAULT 0`). Quien lee guarda la versión que vio, y al escribir dice «cámbiala solo si sigue siendo esa» y la sube:

```
UPDATE inventario SET existencias = 0, version = version + 1
 WHERE sucursal_id = 3 AND producto_id = 14 AND version = 0;   -- 0 es la que leyó
```

Se llama **optimista** porque no bloquea al leer: supone que casi nunca habrá choque y, si lo hay, lo descubre al escribir, cuando el `UPDATE` cambia 0 filas. Entonces la aplicación vuelve a leer y decide de nuevo, o avisa al usuario. Es el patrón de los formularios web que guardan una versión, un sello de tiempo o un `ETag` (*entity tag*, la etiqueta que el servidor pone a cada respuesta HTTP) que el cliente devuelve en la cabecera `If-Match` («solo si sigue igual»), y de los ORM (*object-relational mapping*, bibliotecas que traducen objetos del programa a filas: `@Version` en JPA, la *Java Persistence API*, y `lock_version` en Rails); su manejo desde el código está en [Backend y APIs](https://aaramirez.github.io/backend/09-persistencia.html). Funciona bien cuando los choques son raros o hay una pausa humana, inaceptable bajo un bloqueo.

**4. Las restricciones.** Un `CHECK (existencias >= 0)` no evita la carrera, pero impide que sus consecuencias lleguen a los datos: con un decremento relativo (`existencias = existencias - 1`), el segundo cajero recibe un error en lugar de dejar existencias en −1. Es la red de seguridad, y se combina con cualquiera de los otros tres.

| Técnica | Cómo evita el choque | Qué paga | Cuándo |
|---|---|---|---|
| `UPDATE` con guarda | La base decide en una sola sentencia | Casi nada | Siempre que la regla cabe en el `UPDATE` |
| `SELECT … FOR UPDATE` | Las demás esperan | Esperas y riesgo de interbloqueo | Lógica compleja entre la lectura y la escritura |
| Columna de versión | Detecta el choque al escribir | Reintentos | Pocos choques, o pausas humanas |
| `SERIALIZABLE` | El motor aborta lo que no es serializable | Reintentos | Reglas entre varias filas (sesgo de escritura) |

### Práctica (en la terminal): Vende el último pastel dos veces con un UPDATE con guarda

Vas a abrir dos conexiones a `cafeteria.db` y a vender dos veces el único Pastel de zanahoria de Mirador con la sentencia con guarda, mirando cuántas filas cambia cada venta. Guarda este programa como `ultimo_pastel.py`. Como la anterior, parte de una `copia.db` nueva: el pastel siempre está al empezar.

```
import os
import shutil
import sqlite3

# copia desechable: cada corrida parte de cafeteria.db
for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
    if os.path.exists(f):
        os.remove(f)
shutil.copyfile('cafeteria.db', 'copia.db')

a = sqlite3.connect('copia.db', isolation_level=None)
b = sqlite3.connect('copia.db', isolation_level=None)

def existencias(con):
    return con.execute('SELECT existencias FROM inventario WHERE sucursal_id = 3 AND producto_id = 14').fetchone()[0]

def vender(con, nombre):
    try:
        cur = con.execute('UPDATE inventario SET existencias = existencias - 1 WHERE sucursal_id = 3 AND producto_id = 14 AND existencias > 0')
        print(nombre, 'vendió' if cur.rowcount == 1 else 'no pudo vender: ya no hay pastel', '| filas cambiadas:', cur.rowcount)
    except sqlite3.IntegrityError as e:
        print(nombre, 'recibió un error y no cambió nada:', e)

print('existencias del Pastel de zanahoria en Mirador:', existencias(a))
vender(a, 'Ignacio')
vender(b, 'Alicia')
print('existencias al final:', existencias(a))
```

```
# Windows (PowerShell)
python ultimo_pastel.py

# macOS y Linux
python3 ultimo_pastel.py
```

**Qué observar:** que el primero cambia 1 fila y el segundo 0, y que las existencias terminan en 0, nunca en −1. Después edita la sentencia y quita `AND existencias > 0`: el primer `UPDATE` cambia 1 fila; el segundo es rechazado por `CHECK (existencias >= 0)` con `CHECK constraint failed: existencias >= 0` y no cambia nada, así que las existencias terminan en 0. Y si en lugar de restar escribieras el valor leído (`SET existencias = 0`), ninguna de las dos protecciones actuaría. Los cuatro arreglos, con las dos sesiones intercaladas, están en el laboratorio de la sección 2.

> **En la práctica.** Cuando una aplicación «se cuelga» sin error, casi siempre hay una transacción esperando a otra. En PostgreSQL se ve así: `SELECT pid, state, wait_event_type, pg_blocking_pids(pid) AS bloqueada_por, query FROM pg_stat_activity WHERE wait_event_type = 'Lock';` muestra quién espera y a quién espera. Las defensas: transacciones cortas, `lock_timeout` para que una espera falle en lugar de colgarse, bloqueos siempre en el mismo orden, y reintentos para los errores `40001` y `40P01`.

## La idea clave

**Concurrencia** es que varias transacciones usen los mismos datos a la vez, y el **aislamiento** es la promesa de que parezca que no lo hacen. Las **anomalías** (lectura sucia, lectura no repetible, fantasma, actualización perdida y sesgo de escritura) son lecturas que se usan cuando ya no son ciertas. Un horario es **serializable** si equivale a algún orden serial, y eso se comprueba con el **grafo de precedencia**: sin ciclos, sí. Hay dos grandes maneras de lograrlo: **bloquear** (2PL: los bloqueos solo se toman y luego solo se sueltan, con el riesgo de interbloqueo) y **versionar** (MVCC: cada transacción lee su instantánea, y los lectores no bloquean a los escritores). El **aislamiento de instantánea** evita la actualización perdida pero no el sesgo de escritura; **SSI** lo agrega con vigilancia, a cambio de reintentos. Los niveles del estándar no dicen lo que cada motor hace: hay que conocerlo. Y para el último pastel basta casi siempre un `UPDATE` con guarda, con `FOR UPDATE`, con una columna de versión, o con un `CHECK` como red.

## Pruébate

### Pruébate

- **Dos cajeros leen existencias = 1, y cada uno escribe «existencias = 0». ¿Qué anomalía es y por qué no la evita READ COMMITTED?**
  Respuesta: Es una actualización perdida. En READ COMMITTED el segundo UPDATE espera al primero y luego escribe su valor, que la aplicación calculó con una lectura ya vieja: nada del motor sabe que ese valor dependía de la lectura.
- **¿Cuál es la diferencia entre un fantasma y una lectura no repetible?**
  Respuesta: En la lectura no repetible cambia el valor de una fila que ya habías leído; en el fantasma aparecen (o desaparecen) filas que cumplen el criterio de la consulta, sin que las ya leídas cambien.
- **Un horario tiene las flechas T1 → T2, T2 → T3 y T3 → T1. ¿Es serializable?**
  Respuesta: No: las tres flechas forman un ciclo, así que no existe ningún orden serial que ponga cada par en conflicto en el mismo orden. Un grafo sin ciclos sí lo sería, y cualquier orden topológico daría un horario serial equivalente.
- **¿Por qué el aislamiento de instantánea no evita el sesgo de escritura si sí evita la actualización perdida?**
  Respuesta: Porque solo detecta que dos transacciones escriban la misma fila. En el sesgo, cada una escribe una fila distinta (no hay choque), pero cada una decidió con lo que leyó de la otra. SSI agrega el seguimiento de las dependencias de lectura-escritura.
- **Tu aplicación usa SERIALIZABLE y de vez en cuando recibe el error 40001. ¿Es un fallo? ¿Qué debe hacer?**
  Respuesta: No es un fallo: es el motor protegiendo la serializabilidad. La aplicación debe volver a ejecutar la transacción completa, y por eso toda transacción serializable va dentro de un ciclo de reintentos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un bloqueo de intención (`IS`, `IX`) en la jerarquía de bloqueos de tabla y de fila, y para qué sirve?
   Pista: busca «intention locks multiple granularity locking Gray».
2. ¿Por qué en InnoDB un `INSERT` puede esperar a otro `INSERT` y qué son los bloqueos de intención de inserción (*insert intention locks*) sobre un hueco del índice?
   Pista: busca «InnoDB gap locks insert intention locks deadlock».
3. ¿Qué es el agotamiento de los números de transacción de 32 bits en PostgreSQL (*transaction ID wraparound*) y qué hace `VACUUM` para evitarlo?
   Pista: busca «PostgreSQL transaction id wraparound vacuum freeze».
4. ¿Qué es la anomalía de lectura sesgada (*read skew*, A5A en la crítica de Berenson), qué se ve en una lectura con ella y cuál de los niveles de PostgreSQL la impide?
   Pista: busca «read skew A5A critique ANSI SQL isolation levels».
5. ¿Cómo se garantiza la serializabilidad cuando los datos están en varias máquinas, y qué es el commit en dos fases?
   Pista: busca «two-phase commit 2PC distributed transaction» (se trata en Sistemas distribuidos).

## Para saber más

### Para saber más

- [PostgreSQL: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · los cuatro niveles tal como los implementa PostgreSQL, con ejemplos de cada anomalía y de SERIALIZABLE, en inglés
- [PostgreSQL: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) · los bloqueos de tabla y de fila, FOR UPDATE, SKIP LOCKED e interbloqueos, en inglés
- [Berenson et al., «A Critique of ANSI SQL Isolation Levels» (1995)](https://arxiv.org/pdf/cs/0701157) · el artículo que mostró los huecos del estándar y definió el aislamiento de instantánea, en inglés
- [Ports y Grittner, «Serializable Snapshot Isolation in PostgreSQL» (2012)](https://vldb.org/pvldb/vol5/p1850_dansrkports_vldb2012.pdf) · cómo se implementó SSI en un motor real, en inglés
- [SQLite: Isolation In SQLite](https://www.sqlite.org/isolation.html) · el modelo de un solo escritor, en inglés
- [Jepsen: Consistency Models](https://jepsen.io/consistency) · el mapa de los modelos de consistencia y aislamiento, con sus relaciones, en inglés

---

# Bases NoSQL y cómo modelar para ellas

*Hasta aquí todo se diseñó desde las entidades: primero qué cosas existen (clientes, productos, pedidos), después cómo se relacionan, y las consultas salían solas con un JOIN. Las bases NoSQL dan la vuelta a ese orden. Primero se escribe la lista de preguntas que la aplicación va a hacer, y el esquema se dibuja para que cada pregunta se conteste leyendo un solo lugar. Este capítulo recorre las cuatro familias que se usan todos los días (documentos, clave-valor, columnas anchas y grafos), menciona las vectoriales, explica qué se cede a cambio de escalar y termina con la regla que más ahorra dolores: relacional por defecto, y otra familia solo cuando el patrón de acceso lo pide.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué nació NoSQL: escala horizontal, esquemas flexibles y datos que no son tablas

Café Ejemplo tiene seis sucursales y 1.800 pedidos en un trimestre: cabe en un archivo de 176 KB y cualquier base relacional lo mueve sin esfuerzo. Imagina ahora que la cadena lanza una aplicación y pasa a tener millones de clientes, cada uno con un carrito que cambia cada pocos segundos, y que la aplicación debe responder en milisegundos aunque se caiga un servidor.

> **Imagínalo así.** Una cocina que se queda chica se puede resolver de dos maneras. La primera es **comprar una cocina más grande**, con más hornos y un jefe de cocina mejor pagado: es **escalar en vertical** (*scale up*), y tiene un techo y un precio que sube más rápido que la capacidad. La segunda es **abrir más cocinas iguales** y repartir los pedidos entre ellas: es **escalar en horizontal** (*scale out*), casi sin techo y con hardware común. Pero ahora hay que decidir a qué cocina va cada pedido, y un plato que necesite ingredientes de dos cocinas se vuelve complicado. Las bases NoSQL nacieron para la segunda opción.

Una base relacional corriente vive en un solo servidor, donde un `JOIN` o una transacción ocurren en la misma máquina. Repartirla entre varias es posible, pero cada `JOIN` entre máquinas distintas cruza la red y cada transacción exige que varias se pongan de acuerdo. A principios de los 2000, las empresas con más tráfico de Internet toparon con ese límite y escribieron sus propias bases, con menos garantías y más escala. Dos artículos marcaron el rumbo: **Bigtable**, de Google (Chang y colegas, 2006), y **Dynamo**, de Amazon (DeCandia y colegas, 2007). El término **NoSQL** se difundió en 2009, cuando un grupo de desarrolladores organizó en San Francisco una reunión sobre «bases de datos distribuidas, no relacionales» y necesitaba una etiqueta corta para el evento. Hoy se lee como «*not only SQL*» (no solo SQL): varias de estas bases terminaron ofreciendo lenguajes parecidos a **SQL** (*Structured Query Language*).

Las razones para salirse del modelo relacional fueron tres, y conviene separarlas porque no siempre van juntas:

- **Escala horizontal** (*horizontal scaling*): repartir los datos entre muchas máquinas y poder agregar más cuando haga falta.
- **Esquema flexible** (*flexible schema*): guardar datos cuya forma cambia de un registro a otro, sin migrar una tabla entera cada vez.
- **Datos que no son tablas**: un documento anidado, un grafo de amistades, un carrito que vive minutos.

A cambio, cada familia cedió algo: casi siempre los `JOIN` generales, muchas veces las transacciones que tocan varios registros y, en algunas, la garantía de leer siempre el dato más reciente. Por eso el modelado es distinto: si no puedes reunir datos al leer, tienes que guardarlos ya reunidos. Este capítulo recorre cuatro familias: documentos, clave-valor, columnas anchas y grafos.

*Diagrama: **Cuatro familias NoSQL con un mismo dato de la cafetería.** Cuatro columnas, cada una con la forma del dato y una consulta típica: un documento anidado (la categoría Café con sus productos), una clave con su valor (`carrito:15` y su hash), una partición ordenada (los pedidos de un cliente, del más reciente al más antiguo) y un grafo (clientes que apuntan a los productos que compraron). Una quinta caja nombra las bases vectoriales.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-1))

«NoSQL» no significa «sin esquema»: el esquema vive más en la aplicación que en la base. Tampoco significa «sin transacciones»: MongoDB ofrece transacciones de varios documentos desde la versión 4.0 (2018), con un costo en velocidad. Las ideas de la parte 3 (índices, planes, aislamiento) siguen valiendo; cambia qué se ofrece y a qué precio.

## Bases de documentos: incrustar o referenciar, con el menú de la cafetería en MongoDB

Una **base de documentos** (*document database*) guarda cada registro como un **documento** (*document*): una estructura **JSON** (*JavaScript Object Notation*) con campos, listas y documentos dentro de documentos. Los documentos se agrupan en **colecciones** (*collections*), que hacen el papel de las tablas, pero dos documentos de la misma colección no tienen que tener los mismos campos. **MongoDB** (2009) es el representante más usado; por dentro guarda los documentos en **BSON** (*Binary JSON*) y limita cada documento a 16 MiB.

Tomemos el menú. En la base relacional son tres tablas que se reúnen con `JOIN`: `categorias`, `productos` y la relación entre ellas. Para dibujar la pantalla del menú en la aplicación, hay que leer una categoría y todos sus productos. Un documento por categoría, con los productos **incrustados** (*embedded*), lo resuelve en una lectura:

```
{
  "_id": 5,
  "nombre": "Café",
  "ruta": "Bebidas > Bebidas calientes > Café",
  "productos": [
    {"id": 1, "nombre": "Espresso",  "precio": 1.75, "activo": true},
    {"id": 3, "nombre": "Capuchino", "precio": 2.75, "activo": true}
  ]
}
```

(Se abrevia: la categoría Café tiene cinco productos.) Cada documento lleva la **ruta** completa de su categoría, porque en este modelo el árbol de categorías que en SQL recorría una consulta recursiva (capítulo 5) se copia dentro de cada documento. Eso es **desnormalizar** a propósito, como se vio en el [capítulo 8](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html): la lectura se abarata y a cambio el mismo dato (el nombre de «Bebidas calientes») vive en varios lugares.

La decisión central del modelado en documentos es siempre la misma: para cada relación entre dos cosas, **incrustar** una dentro de la otra o **referenciarla** (*reference*) por su identificador, como una clave foránea. Los pedidos la muestran bien. Un pedido con sus líneas incrustadas es un documento natural, porque las líneas nunca se leen sin su pedido y no pasan de unas pocas por pedido (en la base, entre 1 y 4):

```
{
  "_id": 1002, "sucursal_id": 1, "cliente_id": 42, "empleado_id": 10,
  "fecha": "2026-01-01T16:29:44", "estado": "pagado",
  "lineas": [
    {"producto_id": 3,  "nombre": "Capuchino",           "cantidad": 1, "precio_unitario": 2.50},
    {"producto_id": 13, "nombre": "Croissant",           "cantidad": 1, "precio_unitario": 1.75},
    {"producto_id": 14, "nombre": "Pastel de zanahoria", "cantidad": 1, "precio_unitario": 3.50},
    {"producto_id": 19, "nombre": "Sándwich de pavo",    "cantidad": 1, "precio_unitario": 4.50}
  ]
}
```

Fíjate en que cada línea guarda el `precio_unitario` del momento, igual que `detalle_pedido` en la base relacional: el Capuchino costaba 2,50 hasta febrero y 2,75 desde marzo, y el pedido no debe cambiar cuando cambia el menú. Queda el `nombre`: ¿se copia dentro de la línea (incrustar el producto) o la línea guarda solo `producto_id` y el nombre se busca en el menú (referenciar)?

*Diagrama: **Incrustar o referenciar el producto dentro del pedido.** Dos columnas. A la izquierda, el pedido 1002 con el nombre de cada producto copiado en sus líneas: una lectura devuelve todo, pero renombrar el Capuchino obliga a reescribir los 344 pedidos que lo contienen. A la derecha, el pedido con solo `producto_id` y el menú aparte: renombrar es una escritura, pero mostrar el pedido exige una lectura del pedido y otra de las categorías de sus productos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-2))

Las reglas prácticas de las guías de modelado de MongoDB:

- **Incrusta** cuando los datos se leen juntos, la relación es de uno a pocos y lo incrustado no crece sin límite ni se consulta por separado.
- **Referencia** cuando el dato cambia por su cuenta y lo comparten muchos documentos (el producto), cuando la lista puede crecer sin tope (todos los pedidos de un cliente dentro del cliente rompería el límite de 16 MiB) o cuando se consulta suelto con frecuencia.
- Lo que cambia poco se copia sin culpa; lo que cambia a menudo y debe verse igual en todas partes se referencia.

El laboratorio mide exactamente esa disyuntiva con los datos de la cafetería: elige una operación y cuenta cuántos documentos se leen o se escriben en cada modelo.

> **Laboratorio interactivo: Incrustar o referenciar: modela los pedidos como documentos de las dos maneras y compara las consultas y las actualizaciones**
>
> Elige una operación y mira, en cada modelo, qué documentos toca y cuántos son. El modelo A copia el nombre del producto dentro de cada línea; el B guarda solo el identificador y lo busca en el menú. Empieza con «Mostrar el pedido 1002» (gana A) y sigue con «Renombrar el Capuchino» (gana B). Después mueve el deslizador de la mezcla de trabajo, que dice cuántas veces se muestra un pedido por cada renombrado, y busca el punto en que el ganador cambia: ninguno gana en todo, y por eso se modela a partir de las consultas que más se hacen.
>
> Los datos son los de la cafetería: el Capuchino está en 344 de los 1.800 pedidos. «Documentos leídos o escritos» es el trabajo de la base; no incluye el tiempo de red ni los índices.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-lab-1

Dos advertencias. MongoDB tiene un operador de reunión, `$lookup`, al estilo de un `JOIN`, pero cuesta más que leer un documento y no conviene en el camino más frecuente. Y «sin esquema» es una trampa si nadie lo vigila: MongoDB permite declarar una **validación de esquema** (*schema validation*) con JSON Schema para exigir campos y tipos, y en producción conviene usarla.

### Práctica (en la terminal): El menú como documentos: construye la colección con MongoDB simulado y hazle consultas

Vas a leer las categorías y los productos de tu base `cafeteria.db`, armar con ellos un documento por categoría y preguntar con el lenguaje de consulta de MongoDB. Usas `mongomock`, un paquete de Python que imita MongoDB en memoria, así que no instalas ningún servidor. Necesitas la carpeta `bd` con `cafeteria.db` del capítulo 1. Primero crea el entorno virtual e instala los paquetes (las tres prácticas de este capítulo lo reutilizan). En Windows no se «activa» el entorno: la política de ejecución de PowerShell suele bloquear el script de activación, así que se llama directamente al `python` del entorno, `.venv\Scripts\python`:

```
# Windows (PowerShell)
cd $HOME\bd
python -m venv .venv
.venv\Scripts\python -m pip install mongomock fakeredis networkx

# macOS y Linux
cd ~/bd
python3 -m venv .venv
source .venv/bin/activate
pip install mongomock fakeredis networkx
```

Guarda el siguiente programa como `menu_mongo.py` en la carpeta `bd`:

```
import json
import sqlite3

import mongomock

origen = sqlite3.connect("cafeteria.db")
cafe = mongomock.MongoClient().cafe

def ruta(cat_id):
    nombres = []
    while cat_id is not None:
        nombre, padre = origen.execute(
            "SELECT nombre, padre_id FROM categorias WHERE id = ?", (cat_id,)).fetchone()
        nombres.insert(0, nombre)
        cat_id = padre
    return " > ".join(nombres)

# Un documento por categoría con sus productos incrustados
for cat_id, nombre in origen.execute(
        "SELECT id, nombre FROM categorias WHERE id IN (SELECT categoria_id FROM productos)").fetchall():
    productos = [{"id": i, "nombre": n, "precio": p, "activo": bool(a)}
                 for i, n, p, a in origen.execute(
                     "SELECT id, nombre, precio, activo FROM productos WHERE categoria_id = ? ORDER BY id",
                     (cat_id,))]
    cafe.menu.insert_one({"_id": cat_id, "nombre": nombre, "ruta": ruta(cat_id), "productos": productos})

print("documentos en el menú:", cafe.menu.count_documents({}))
print(json.dumps(cafe.menu.find_one({"nombre": "Café"}), ensure_ascii=False, indent=2))

# Una sola lectura trae la categoría con todo lo que hay que mostrar
doc = cafe.menu.find_one({"productos.nombre": "Capuchino"})
print("Capuchino está en:", doc["ruta"])

# Cambiar un precio: se toca un elemento dentro de un solo documento
cafe.menu.update_one({"productos.nombre": "Capuchino"}, {"$set": {"productos.$.precio": 3.00}})
doc = cafe.menu.find_one({"nombre": "Café"})
print("precio del Capuchino ahora:", [p["precio"] for p in doc["productos"] if p["nombre"] == "Capuchino"][0])

# Agregación: el precio promedio de los productos activos de cada categoría
for fila in cafe.menu.aggregate([
        {"$unwind": "$productos"},
        {"$match": {"productos.activo": True}},
        {"$group": {"_id": "$ruta", "promedio": {"$avg": "$productos.precio"}, "productos": {"$sum": 1}}},
        {"$sort": {"_id": 1}}]):
    print(f'{fila["_id"]:<48} {fila["productos"]} productos, promedio {fila["promedio"]:.2f}')
```

```
# Windows (PowerShell)
.venv\Scripts\python menu_mongo.py

# macOS y Linux
python3 menu_mongo.py
```

1. Mira el documento de la categoría Café: ¿cuántos productos incrusta y qué campo trae de más respecto de la tabla `categorias`?
2. Cambia en el programa el producto del `update_one` por otro y vuelve a correrlo.
3. Cuenta los documentos de la colección y compáralos con las filas de `categorias`.

**Qué observar:** que la colección tiene 6 documentos y no 8, porque «Bebidas» y «Comida» no tienen productos propios; que el documento de Café trae la `ruta` completa, un dato que en SQL habría salido de una consulta recursiva; que cambiar el precio es una sola operación sobre un documento; y que la agregación hace lo que un `GROUP BY` con `AVG`, con otra sintaxis (el Quiche descontinuado no entra en el promedio de «Salados»: el filtro `activo` hace de `WHERE`). `mongomock` imita las operaciones de MongoDB, no su rendimiento ni sus índices.

## Clave-valor: Redis y el carrito de compras (el uso como caché está en Backend y APIs)

La familia más simple guarda un valor por cada **clave** (*key*), como un diccionario gigante: dame lo que está en `carrito:15`. No hay consultas por contenido: solo se puede preguntar por la clave exacta, y eso es lo que permite responder en microsegundos, porque no hay nada que buscar. **Redis** (2009) es el ejemplo más conocido. Guarda todo en memoria (con copias periódicas en disco para no perderlo todo si el servidor se reinicia) y sus valores no son solo texto: pueden ser **hashes** (un mapa de campos a valores), listas, conjuntos, conjuntos ordenados y flujos. Desde 2024 existe también **Valkey**, una bifurcación abierta mantenida por la Linux Foundation y compatible con los mismos comandos.

El caso de uso que la cafetería necesita es el **carrito de la aplicación**: un cliente agrega productos, los quita y, a la hora de pagar, el carrito se convierte en un pedido. Es un dato que cambia muy seguido, que solo se lee por el dueño y que, si se abandona, debe desaparecer solo. Ninguna de esas tres cosas pide una tabla. Se modela como un hash: la clave es `carrito:15` (el carrito del cliente 15), cada campo es un `producto_id` y el valor es la cantidad.

```
HSET carrito:15 3 1          # un Capuchino (producto 3)
HINCRBY carrito:15 3 1       # otro más: ahora son 2
HSET carrito:15 13 1         # un Croissant (producto 13)
EXPIRE carrito:15 86400      # se borra solo en 24 horas
HGETALL carrito:15           # {3: 2, 13: 1}
HDEL carrito:15 13           # quitó el Croissant
DEL carrito:15               # pagó: el carrito ya no existe
```

*Diagrama: **El carrito como un hash de Redis.** A la izquierda, la clave `carrito:15`. En el centro, el hash con dos campos: el producto 3 con cantidad 2 y el producto 13 con cantidad 1. A la derecha, los comandos que cambian el hash (`HSET`, `HINCRBY`, `HDEL`) y el reloj de `EXPIRE`, que cuenta hacia atrás desde 86.400 segundos y borra la clave al llegar a cero. Abajo, la tabla relacional equivalente, con una fila por producto y una tarea que borra los carritos viejos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-3))

Tres propiedades lo hacen mejor que una tabla para este caso. Cada comando es **atómico** (*atomic*): `HINCRBY` suma sin que otro cliente pueda intercalarse entre la lectura y la escritura (el mismo problema que el `contador++` del [curso de sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html), resuelto dentro del servidor, que ejecuta los comandos de uno en uno). El **tiempo de vida** (*time to live*, TTL) borra los carritos abandonados sin una tarea de limpieza. La lectura es una sola operación en memoria.

El precio también se paga. No hay `WHERE`: si mañana quieres «todos los carritos que contienen un Capuchino», tienes que haber guardado además un índice a mano (un conjunto `con_producto:3` con los clientes), o recorrer todas las claves. Una transacción de Redis (`MULTI` y `EXEC`) agrupa comandos para ejecutarlos juntos, pero no se deshace sola si uno falla: no es el `ROLLBACK` que conoces. Y como todo vive en memoria (*RAM*, memoria de acceso aleatorio), el volumen que cabe lo fija su tamaño. Redis también se usa mucho como **caché** delante de una base relacional: eso está en [Backend y APIs](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html).

### Práctica (en la terminal): El carrito de la cafetería en un hash de Redis simulado

Vas a repetir los comandos del carrito con `fakeredis`, un paquete de Python que se comporta como un servidor Redis en memoria. Usa el mismo entorno virtual de la práctica anterior (si abriste otra terminal, actívalo de nuevo). Guarda el programa como `carrito_redis.py` en la carpeta `bd`:

```
import fakeredis

r = fakeredis.FakeRedis(decode_responses=True)
clave = "carrito:15"                      # el carrito de la cliente 15

r.hset(clave, "3", 1)                     # un Capuchino (producto 3)
r.hincrby(clave, "3", 1)                  # otro más: ahora son 2
r.hset(clave, "13", 1)                    # un Croissant (producto 13)
r.expire(clave, 86400)                    # el carrito se borra solo en 24 horas

print("carrito:", r.hgetall(clave))
print("unidades de Capuchino:", r.hget(clave, "3"))
print("segundos de vida (aprox.):", r.ttl(clave))

r.hdel(clave, "13")                       # quitó el Croissant
print("después de quitar el croissant:", r.hgetall(clave))

r.delete(clave)                           # pagó: el carrito ya no existe
print("¿existe todavía?", r.exists(clave))
print("claves que empiezan con carrito:", r.keys("carrito:*"))
```

```
# Windows (PowerShell)
.venv\Scripts\python carrito_redis.py

# macOS y Linux
python3 carrito_redis.py
```

1. Lee la primera línea que imprime y compárala con los comandos de arriba.
2. Cambia `86400` por `5`, agrega `import time` y `time.sleep(6)` antes del primer `print`, y mira qué devuelve `hgetall`.

**Qué observar:** que el carrito es `{'3': '2', '13': '1'}` (Redis guarda los números como texto), que `HINCRBY` sumó sin leer antes el valor, que el TTL arranca en 86.400 y baja con el tiempo, y que al esperar más que el TTL el carrito aparece vacío sin que nadie lo borre. Nota lo que **no** hay: ninguna consulta del tipo «dame los carritos con Capuchino».

## Columnas anchas: Cassandra y las tablas diseñadas para una consulta

**Apache Cassandra** nació en Facebook (Avinash Lakshman y Prashant Malik), se publicó como código abierto en 2008 y es proyecto de Apache desde 2010. Mezcla las ideas de los dos artículos de la sección 1: el modelo de datos de Bigtable y la arquitectura sin jefe de Dynamo. Sus máquinas forman un **anillo** (*ring*) en el que todas valen lo mismo, no hay un servidor principal que pueda caerse, y cada dato se guarda en varias máquinas (el **factor de replicación**, *replication factor*, típicamente 3). Su lenguaje, **CQL** (*Cassandra Query Language*), se parece a SQL a propósito, pero es mucho más restrictivo, y esa restricción es la lección del modelado.

Una tabla de Cassandra tiene una **clave primaria** formada por dos partes:

- La **clave de partición** (*partition key*) decide en qué máquinas vive la fila: Cassandra calcula una función *hash* de ella y el resultado señala un lugar del anillo. Todas las filas con la misma clave de partición viven juntas, en la misma **partición**.
- Las **columnas de agrupamiento** (*clustering columns*) ordenan las filas dentro de la partición, en disco, en el orden elegido.

La consecuencia es una regla dura: **toda consulta debe dar la clave de partición completa con igualdad**, porque es lo único que le dice al sistema a qué máquinas ir. Sin ella, Cassandra tendría que preguntar a todas, y por eso rechaza la consulta (o te deja forzarla con `ALLOW FILTERING`, que es lo mismo que decir «sé que será lenta»). No hay `JOIN`, no hay subconsultas y las agregaciones solo son razonables dentro de una partición. A cambio, leer una partición es leer un tramo contiguo ya ordenado, y escribir es muy barato: las escrituras se acumulan en memoria y en un registro de confirmación, y se vuelcan en archivos ordenados, el árbol **LSM** (*Log-Structured Merge*) del [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html).

La pregunta «los últimos pedidos de un cliente» muestra el método. En SQL se hace con un índice sobre `cliente_id`; en Cassandra se diseña **la tabla para la consulta**:

```
CREATE TABLE pedidos_por_cliente (
  cliente_id  int,
  fecha       timestamp,
  pedido_id   int,
  sucursal_id int,
  estado      text,
  total       decimal,
  PRIMARY KEY ((cliente_id), fecha, pedido_id)
) WITH CLUSTERING ORDER BY (fecha DESC, pedido_id DESC);

SELECT fecha, pedido_id, total FROM pedidos_por_cliente
WHERE cliente_id = 15 LIMIT 5;
```

La clave de partición es `cliente_id` (los dobles paréntesis la delimitan), la columna de agrupamiento es `fecha` en orden **descendente** y `pedido_id` desempata dos pedidos del mismo instante. La partición de la cliente 15 contiene sus 44 pedidos, el más reciente primero, de modo que `LIMIT 5` lee las cinco primeras filas del tramo, sin ordenar nada: ya están ordenadas.

*Diagrama: **Una partición de Cassandra.** A la izquierda, un anillo con cuatro máquinas; la clave de partición `cliente_id = 15` pasa por una función hash y apunta a una posición del anillo, atendida por tres máquinas (el factor de replicación). A la derecha, la partición de esa clave: una lista de filas ordenadas por `fecha` descendente (pedido 2800 del 31 de marzo, 2770 del 30 de marzo, y así hasta el pedido 1025 del 2 de enero), con la consulta `LIMIT 5` marcando las cinco primeras.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-4))

El precio es que **cada consulta nueva pide su propia tabla**. «Las ventas de una sucursal en un día» necesita otra, con `(sucursal_id, dia)` como clave de partición; «los productos de una categoría en orden alfabético», otra más. Los mismos datos se guardan varias veces, cada una ordenada para una pregunta. Es lo contrario de la normalización del capítulo 8, a propósito: el espacio en disco es barato y las lecturas rápidas son lo que se paga. Y la clave de partición no se puede elegir al azar: una partición que crece sin límite (todas las ventas de una sucursal desde que abrió) se vuelve enorme y desigual, y por eso se acostumbra incluir un cubo de tiempo (*time bucket*), como el día o el mes, en la clave. El laboratorio hace ese ejercicio.

> **Laboratorio interactivo: Diseño por consulta: escribe las tres consultas de la app y mira la tabla de Cassandra que necesita cada una**
>
> Para cada una de las tres consultas, elige las columnas de la clave de partición y las de agrupamiento, con su orden. El laboratorio revisa si Cassandra podría contestar la consulta con esa tabla y, si sí, dibuja cómo quedaría la partición con datos reales de la cafetería. Prueba una clave de partición que no coincide con la igualdad de la consulta y lee el motivo del rechazo.
>
> Cada consulta tiene su tabla: al terminar las tres, los mismos pedidos y productos quedan guardados tres veces, cada vez ordenados para una pregunta distinta. El simulador aplica las reglas de CQL de Cassandra 4: toda la clave de partición con igualdad, las columnas de agrupamiento en orden y sin saltarse ninguna, y el orden solo según el de la tabla (o su inverso).
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-lab-2

> **Un caso real.** Un servicio de mensajería de una red social guarda los mensajes de cada conversación en una tabla de Cassandra, con el identificador de la conversación como clave de partición y el instante, descendente, como agrupamiento: abrir una conversación es leer el comienzo de una partición. Cuando una conversación muy activa acumuló años de mensajes, su partición se volvió enorme y la latencia empeoró, así que el equipo agregó un cubo de tiempo a la clave. La clave de partición se elige al diseñar y es difícil de cambiar después.

## Grafos: nodos, aristas y consultas de caminos con Cypher

Algunos datos son, ante todo, **relaciones**: quién conoce a quién, qué cliente compró qué, por qué avenidas se llega de un barrio a otro. Una **base de grafos** (*graph database*) guarda el dato como lo dibujarías en una servilleta. En el modelo de **grafo de propiedades** (*property graph*), que es el más usado, hay **nodos** (*nodes*) con etiquetas y propiedades (`:Cliente {id: 30}`) y **relaciones** (*relationships*, o aristas) dirigidas, con tipo y propiedades (`:COMPRO`). Las ideas de grafos como objeto matemático (vértices, aristas, caminos) están en el curso de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/temario.html); aquí interesa guardarlos y recorrerlos.

El grafo de la cafetería que sirve de ejemplo une clientes con productos: `(:Cliente)-[:COMPRO]->(:Producto)`. Hay un nodo por cada cliente y por cada producto y una arista por cada pareja que compró (en un pedido pagado). Con los datos de la base son 81 nodos (60 clientes y 21 productos) y 650 aristas. El lenguaje de consulta más difundido es **Cypher**, el lenguaje de Neo4j (2007; Cypher apareció hacia 2011), y su idea es dibujar el patrón en texto, con paréntesis para los nodos y flechas para las relaciones:

```
MATCH (yo:Cliente {id: 30})-[:COMPRO]->(:Producto)<-[:COMPRO]-(otro:Cliente)-[:COMPRO]->(nuevo:Producto)
WHERE otro <> yo AND NOT (yo)-[:COMPRO]->(nuevo)
RETURN nuevo.nombre AS producto, count(DISTINCT otro) AS clientes
ORDER BY clientes DESC, producto
LIMIT 5
```

Se lee de izquierda a derecha como una frase: «yo compré un producto; otro cliente compró el mismo producto; ese otro cliente compró algo nuevo para mí». Es un camino de tres saltos, y la respuesta son los productos que más compran los clientes que se parecen a mí, que es la base de un «también te puede gustar».

*Diagrama: **El camino de tres saltos de la consulta.** Cuatro nodos de producto a la derecha y a la izquierda, y clientes en el medio. El cliente 30 (a la izquierda) está unido a Americano, Brownie, Café frío y Latte. Un segundo cliente, que compró Americano, está unido también al Capuchino. La flecha resaltada recorre cliente 30, Americano, el otro cliente y Capuchino: el Capuchino es una recomendación.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-5))

El equivalente en SQL se escribe con tres `JOIN` de la misma tabla de compras consigo misma, y vale la pena verlo completo porque pone en evidencia el costo:

```
WITH compras AS (
  SELECT DISTINCT p.cliente_id, d.producto_id
  FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
  WHERE p.estado = 'pagado' AND p.cliente_id IS NOT NULL)
SELECT pr.nombre, COUNT(DISTINCT otro.cliente_id) AS clientes
FROM compras yo
JOIN compras otro ON otro.producto_id = yo.producto_id AND otro.cliente_id <> yo.cliente_id
JOIN compras nuevo ON nuevo.cliente_id = otro.cliente_id
JOIN productos pr ON pr.id = nuevo.producto_id
WHERE yo.cliente_id = 30
  AND nuevo.producto_id NOT IN (SELECT producto_id FROM compras WHERE cliente_id = 30)
GROUP BY pr.id
ORDER BY clientes DESC, pr.nombre
LIMIT 5;
```

Con esta base, las dos consultas devuelven lo mismo: el Capuchino (44 clientes parecidos), el Croissant (40), el Espresso (38), el Sándwich de pavo (33) y la Empanada de queso (32). Si quitas el `DISTINCT` del `COUNT`, los números se inflan: es el «agregado que se multiplica» del capítulo 4, porque cada cliente parecido aparece una vez por cada producto que compartes con él. Compruébalo en el laboratorio, donde el mismo resultado sale de una búsqueda de caminos en JavaScript y de SQL real ejecutado en SQLite.

> **Laboratorio interactivo: Grafo de clientes: busca quién compró lo mismo que tú con una consulta de caminos y con el SQL equivalente**
>
> Elige un cliente. A la izquierda, el laboratorio recorre el grafo `(:Cliente)-[:COMPRO]->(:Producto)` en JavaScript, como lo haría Cypher, y a la derecha ejecuta en SQLite el SQL equivalente sobre la base de las cafeterías. Comprueba que los dos resultados coinciden, mira cuántos clientes y caminos toca el recorrido y desmarca el `DISTINCT` para ver cómo se inflan los conteos. El cliente 15 compró los 21 productos: no hay nada que recomendarle.
>
> La consulta Cypher del recuadro no se ejecuta en un motor de grafos: el laboratorio recorre el mismo patrón en JavaScript sobre las compras de pedidos pagados (650 aristas). El SQL sí se ejecuta de verdad sobre la base de la cafetería, y puedes editarlo. Con 58 clientes que compran, gana lo más vendido; un recomendador real pesaría más a los clientes más parecidos.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-lab-3

¿Cuándo gana el grafo? Con tres saltos fijos, SQL funciona bien. La ventaja aparece cuando el **número de saltos no se conoce** («los clientes a distancia de hasta seis relaciones», «el camino más corto entre dos nodos») y la red es densa: una base de grafos guarda en cada nodo apuntadores directos a sus vecinos, así que seguir una relación no depende del tamaño total de la base, mientras que un `JOIN` busca en un índice en cada paso. Los usos típicos son las redes sociales, el fraude (anillos de cuentas conectadas) y las rutas. El organigrama de la cafetería es un grafo, y un `WITH RECURSIVE` lo recorre sin problemas ([capítulo 5](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html)): para un árbol de pocos niveles no hace falta una base nueva. El SQL también se movió hacia aquí: el estándar de 2023 incorporó consultas sobre grafos de propiedades (SQL/PGQ, *SQL Property Graph Queries*) y en 2024 se publicó **GQL** (*Graph Query Language*, ISO/IEC 39075), un lenguaje de grafos estándar inspirado en Cypher.

### Práctica (en la terminal): El grafo de compras con NetworkX: la misma recomendación sin escribir un JOIN

Vas a construir el grafo de clientes y productos a partir de tu base y a recorrerlo en tres saltos con `networkx`, una biblioteca de Python para grafos. Es el mismo recorrido de la consulta Cypher, escrito con bucles. Usa el entorno de la primera práctica del capítulo. Guarda el programa como `grafo_compras.py` en la carpeta `bd`:

```
import sqlite3
from collections import Counter

import networkx as nx

db = sqlite3.connect("cafeteria.db")
G = nx.Graph()
for cliente_id, nombre in db.execute("SELECT id, nombre FROM clientes"):
    G.add_node(("cliente", cliente_id), nombre=nombre)
for producto_id, nombre in db.execute("SELECT id, nombre FROM productos"):
    G.add_node(("producto", producto_id), nombre=nombre)
# Una arista (:Cliente)-[:COMPRO]->(:Producto) por cada pareja que compró en un pedido pagado
for cliente_id, producto_id in db.execute("""
        SELECT DISTINCT p.cliente_id, d.producto_id
        FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
        WHERE p.estado = 'pagado' AND p.cliente_id IS NOT NULL"""):
    G.add_edge(("cliente", cliente_id), ("producto", producto_id))

print("nodos:", G.number_of_nodes(), "aristas:", G.number_of_edges())

yo = ("cliente", 30)
mios = set(G[yo])
print(f"el cliente {yo[1]} compró:", sorted(G.nodes[p]["nombre"] for p in mios))

# Caminos de longitud 3: yo -> producto -> otro cliente -> producto nuevo
recomendados = Counter()
otros = {o for p in mios for o in G[p]} - {yo}     # clientes que compraron algo de lo mismo
for o in otros:
    for nuevo in set(G[o]) - mios:
        recomendados[nuevo] += 1

print(len(otros), "clientes compraron algo de lo mismo")
for nodo, n in sorted(recomendados.items(), key=lambda x: (-x[1], G.nodes[x[0]]["nombre"]))[:5]:
    print(f'{G.nodes[nodo]["nombre"]:<20} {n} clientes parecidos lo compraron')
```

```
# Windows (PowerShell)
.venv\Scripts\python grafo_compras.py

# macOS y Linux
python3 grafo_compras.py
```

1. Cambia el cliente 30 por el 28 y por el 15 y vuelve a correr.
2. Pega el SQL de esta sección en un editor de SQL (el laboratorio anterior o `sqlite3 cafeteria.db`) y compara los cinco productos.

**Qué observar:** que el grafo tiene 81 nodos y 650 aristas; que el cliente 30 compró cuatro productos (Americano, Brownie, Café frío y Latte) y que 53 clientes compraron algo de lo mismo; y que el resultado (Capuchino con 44, Croissant con 40, Espresso con 38) es idéntico al del SQL. Con el cliente 15, que compró los 21 productos, no sale ninguna recomendación. También se nota la limitación del ejemplo: con solo 58 clientes que compran, gana siempre lo más vendido; un recomendador real pondría más peso a los clientes más parecidos, no solo contaría.

## Bases vectoriales, en una sección (cómo se usan en RAG está en Aplicaciones con IA)

Una **base vectorial** (*vector database*) guarda **vectores** (*embeddings*): listas de cientos o miles de números que un modelo de aprendizaje automático calcula para representar el significado de un texto, una imagen o un producto, de modo que dos cosas parecidas dan vectores cercanos. La consulta no es «dame la fila con `id = 3`», sino «dame los diez vectores más cercanos a este»: una **búsqueda de vecinos más cercanos** (*nearest neighbor search*). En la cafetería serviría para encontrar productos parecidos al Capuchino a partir de su descripción.

Comparar un vector contra millones es caro, así que se usan índices **aproximados** que renuncian a la exactitud a cambio de velocidad; el más común es **HNSW** (*Hierarchical Navigable Small World*, Malkov y Yashunin), un grafo por capas por el que se navega de lo grueso a lo fino. Hay bases dedicadas (Milvus, Qdrant, Weaviate, Pinecone) y extensiones de las relacionales: **pgvector** agrega a PostgreSQL un tipo `vector` y un índice HNSW, y con pocos millones de vectores suele ser la opción más simple, porque el vector vive junto al resto de los datos. Lo que cuenta para elegir: una base vectorial responde a «lo parecido», no a «lo exacto», y su resultado es aproximado. Su uso estrella es recuperar documentos para que un modelo de lenguaje conteste con información propia (RAG, *Retrieval-Augmented Generation*, generación aumentada por recuperación), que está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html).

## Consistencia eventual y el teorema CAP en una sección (a fondo en Sistemas distribuidos)

Cuando una base reparte los datos en varias máquinas y guarda copias, surge una pregunta que en una sola máquina no existe: si escribes en una copia y lees de otra un instante después, ¿ves tu cambio? Algunas bases responden «siempre»: cada lectura trae el dato más reciente (**consistencia fuerte**, *strong consistency*). Otras responden «tarde o temprano»: las copias **convergen** si dejan de llegar cambios, pero durante un rato una lectura puede traer el valor viejo (**consistencia eventual**, *eventual consistency*). Werner Vogels, de Amazon, popularizó el término en 2008.

*Diagrama: **Consistencia eventual con tres copias.** Cuatro participantes: la aplicación y las réplicas A, B y C de un carrito. ① La aplicación escribe «Capuchino: 2» en la réplica A. ② A confirma enseguida. ③ A avisa a B y a C, pero el mensaje a C tarda. ④ Una lectura que cae en C devuelve el carrito viejo. ⑤ El aviso llega a C. ⑥ Una nueva lectura en C devuelve «Capuchino: 2». Debajo, la regla del quórum (*quorum*: el mínimo de copias que deben participar en una operación): con N = 3 copias, escribir en W = 2 y leer de R = 2 garantiza que la lectura toca al menos una copia con la escritura, porque R + W > N.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-6))

Cassandra y DynamoDB (el servicio de base clave-valor de Amazon, descendiente de Dynamo) dejan elegir. En Cassandra, cada operación indica cuántas copias deben responder: una (`ONE`), la mayoría (`QUORUM`) o todas (`ALL`). Con tres copias, escribir y leer con `QUORUM` obliga a que se solapen en al menos una copia, y la lectura ve la última escritura; con `ONE` y `ONE` es más rápido y puede devolver un dato viejo. Es una perilla entre rapidez y frescura, y cada operación la gira según lo que le importe: un carrito tolera un dato levemente viejo; el saldo de una cuenta, no.

El **teorema CAP** (de *Consistency, Availability, Partition tolerance*) pone nombre a un límite. Eric Brewer lo planteó como conjetura en 2000 y Seth Gilbert y Nancy Lynch lo demostraron en 2002. Dice que, ante una **partición de red** (*network partition*: máquinas que están vivas pero no se pueden hablar), un sistema debe elegir entre ser **consistente** (*consistent*: rechaza o espera para no devolver un dato viejo) o **disponible** (*available*: contesta siempre, aunque sea con un dato que puede estar desactualizado). La «P» de partición no se elige: las redes fallan. Se suele leer mal como «de tres propiedades, elige dos»: la elección solo existe mientras hay una partición, y el resto del tiempo se puede tener ambas. Una extensión posterior, PACELC (Abadi, 2012), agrega la parte cotidiana: aun sin partición, hay que escoger entre menor latencia y mayor consistencia. El caso célebre de Dynamo es el carrito de compras de Amazon: «agregar al carrito» nunca debe rechazarse, y si dos copias divergen se reúnen con la unión de sus productos (con el defecto de que un producto quitado puede reaparecer). El tratamiento a fondo, con relojes, quórums y consenso, está en el curso de [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html).

## Cómo elegir: relacional por defecto, otra familia cuando el patrón de acceso lo pide

Con las cuatro familias a la vista, la regla práctica es la que anuncia el título. **Empieza por una base relacional**, y PostgreSQL es una elección excelente, por tres razones: el modelo relacional aguanta bien las preguntas que todavía no sabes que te harán (por eso se diseña desde las entidades), las transacciones y las restricciones del capítulo 6 y los siguientes te protegen de errores, y hoy una base relacional bien indexada, con su `jsonb`, sus vistas y sus extensiones, cubre la mayoría de los casos: un solo servidor potente atiende millones de filas y miles de consultas por segundo. Y el costo oculto de agregar otra base es real: dos sistemas que operar, respaldar, asegurar y mantener sincronizados.

Otra familia se justifica cuando **el patrón de acceso** lo pide con claridad:

| Si lo que necesitas es… | Considera | Porque |
|---|---|---|
| Leer y escribir por una clave, en microsegundos, con vencimiento | Clave-valor (Redis, Valkey) | No hay consulta que resolver: solo la clave |
| Un documento que se lee y escribe entero, con forma que cambia | Documentos (MongoDB) | Una lectura trae todo; el esquema se adapta |
| Escribir muchísimo, con disponibilidad en varias regiones | Columnas anchas (Cassandra) | Sin jefe, escalan escribiendo; el diseño por consulta lo permite |
| Recorrer relaciones de profundidad variable | Grafos (Neo4j) | Seguir una relación no depende del tamaño total |
| Buscar «lo parecido» | Vectorial (pgvector, Qdrant) | Búsqueda por cercanía |
| Ventas por sucursal, reuniones, informes, integridad | Relacional | Para eso nació |

Todas las razones hablan de **cómo se lee o se escribe**, ninguna de «qué moda es»: en NoSQL se **empieza por la lista de consultas** y de ella sale el esquema. Muchos sistemas reales usan una **persistencia políglota** (*polyglot persistence*): la base relacional es la fuente de verdad, Redis guarda los carritos y las sesiones, un índice de búsqueda atiende el buscador. Eso funciona mientras cada pieza tenga una razón clara.

> **En la práctica.** Antes de proponer una base nueva, escribe en una página las diez consultas más frecuentes de la aplicación, con su frecuencia, su latencia deseada y si leen o escriben. Si las diez se contestan bien con PostgreSQL y un índice, no hace falta otra base. Si hay una que no (el carrito, los mensajes, las recomendaciones), se prueba la familia que la resuelve con datos de verdad y se decide con la medición, no con la presentación del producto.

## La idea clave

En NoSQL el esquema se diseña **a partir de las consultas**, no de las entidades: primero cómo se lee, después cómo se guarda. Una **base de documentos** reúne en un solo documento lo que se lee junto y decide, relación por relación, entre incrustar y referenciar. **Clave-valor** (Redis) responde por clave exacta en microsegundos, con comandos atómicos y vencimiento, y no sabe buscar por contenido. **Cassandra** reparte las filas por la clave de partición y las ordena por las columnas de agrupamiento: cada consulta exige la clave de partición completa, y por eso cada consulta nueva tiene su propia tabla. **Los grafos** guardan relaciones y ganan cuando la profundidad del camino es variable. Las **vectoriales** buscan lo parecido. Todas cuestan algo: menos `JOIN`, menos transacciones o consistencia eventual, que el teorema CAP formula ante una partición de red. Salvo que el patrón de acceso lo pida con claridad, el punto de partida es una base relacional.

## Pruébate

### Pruébate

- **¿Qué tres motivos llevaron a crear las bases NoSQL?**
  Respuesta: La escala horizontal (repartir los datos entre muchas máquinas), el esquema flexible (registros de forma variable) y los datos que no son tablas (documentos anidados, grafos, carritos). A cambio cada familia cedió algo, casi siempre los JOIN generales o las transacciones de varios registros.
- **Si el nombre del producto está copiado en cada línea de pedido, ¿cuántos documentos hay que reescribir para renombrar el Capuchino?**
  Respuesta: 345: los 344 pedidos que lo contienen más el documento del menú. Con solo el `producto_id` en las líneas, basta una escritura en el menú.
- **¿Por qué Cassandra rechaza `SELECT * FROM pedidos_por_cliente WHERE sucursal_id = 3`?**
  Respuesta: Porque la clave de partición es `cliente_id` y toda consulta debe darla completa con igualdad: sin ella, el sistema tendría que preguntar a todas las máquinas. Se resuelve con otra tabla cuya clave de partición sea `sucursal_id`, o con `ALLOW FILTERING` si se acepta una consulta lenta.
- **¿Qué dice el teorema CAP, y por qué no es «elige dos de tres»?**
  Respuesta: Que ante una partición de red hay que elegir entre consistencia (no devolver datos viejos) y disponibilidad (contestar siempre). La partición no se elige, y fuera de ella se pueden tener ambas; por eso la elección solo existe durante la partición.
- **¿Cuándo es mejor un grafo que SQL para «quién compró lo mismo que yo»?**
  Respuesta: Cuando el número de saltos es variable o grande y la red es densa: la base de grafos sigue apuntadores directos y su costo no depende del tamaño total. Con tres saltos fijos y pocos datos, SQL con tres JOIN rinde bien.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **hashing consistente** (*consistent hashing*) y cómo reparte Cassandra las claves de partición entre las máquinas del anillo cuando se agrega o se quita una?
   Pista: busca «consistent hashing Karger 1997 virtual nodes Cassandra».
2. ¿Qué son las *tombstones* (marcas de borrado) de Cassandra, por qué un borrado masivo puede volver lentas las lecturas y qué hace la compactación de SSTables?
   Pista: busca «Cassandra tombstones compaction SSTable delete».
3. ¿Qué diferencia hay entre las copias de Redis (*RDB* y *AOF*) para no perder datos, y qué se pierde con cada una si el servidor se cae?
   Pista: busca «Redis persistence RDB AOF».
4. ¿Cómo logra Spanner transacciones serializables entre regiones, y qué papel juega TrueTime?
   Pista: busca «Spanner TrueTime external consistency commit wait».
5. ¿Cómo funciona el índice HNSW de una base vectorial y qué parámetros (`m`, `ef_construction`, `ef_search`) cambian su velocidad y su precisión?
   Pista: busca «HNSW Malkov Yashunin pgvector parameters».

## Para saber más

### Para saber más

- [Documentación de MongoDB: modelado de datos](https://www.mongodb.com/docs/manual/data-modeling/) · incrustar o referenciar, con patrones de diseño, en inglés
- [Documentación de Redis: tipos de datos](https://redis.io/docs/latest/develop/data-types/) · hashes, listas, conjuntos y su costo, en inglés
- [Documentación de Cassandra: modelado de datos](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html) · del diagrama de consultas a las tablas, en inglés
- [Dynamo: el almacén clave-valor de alta disponibilidad de Amazon](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) · el artículo de DeCandia y colegas (2007), en inglés
- [Manual de Cypher de Neo4j](https://neo4j.com/docs/cypher-manual/current/) · el lenguaje de consultas de grafos, en inglés
- [Werner Vogels, «Eventually Consistent»](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html) · la consistencia eventual explicada por quien la popularizó, en inglés

---

# Prompts para diseñar y operar una base de datos de producción

*Pídele a un asistente de IA «una tabla de reservas para la cafetería» y en diez segundos tendrás un CREATE TABLE que funciona en la demo: guarda una reserva y la devuelve. También aceptará una reserva para cero personas, para una sucursal que no existe y para «mañana por la tarde» como fecha, y no tendrá un solo índice. Este capítulo convierte lo que enseñó el curso (restricciones, tipos, normalización, índices, planes y aislamiento) en instrucciones por escrito: el archivo de reglas de la base, un prompt para el esquema, otro para las consultas y los índices, otro para las migraciones que no bloquean, y una lista de criterios que se comprueba con pruebas, porque el asistente no los supone.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Lo que el asistente omite si no se pide: restricciones, índices, tipos para dinero y fechas, y el plan de reversa

Una analista de Café Ejemplo quiere que los clientes reserven mesa desde la aplicación y le pide a un asistente de inteligencia artificial (IA) lo más natural, una instrucción escrita (en inglés, *prompt*):

```
Crea la tabla reservas para la base de la cafetería (SQLite): id, cliente_id,
sucursal_id, fecha_hora, personas y estado.
```

En segundos recibe un esquema en **SQL** (*Structured Query Language*), con las columnas que pidió. El que sigue lo escribió a mano el autor del curso, imitando lo que suele devolver un asistente con un pedido así (los asistentes cambian y no siempre responden igual: lo importante es el patrón):

```
CREATE TABLE reservas (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  cliente_id  INTEGER,
  sucursal_id INTEGER,
  fecha_hora  TEXT,
  personas    INTEGER,
  estado      TEXT DEFAULT 'pendiente'
);
```

Prueba un par de reservas y todo va bien. Leído con lo que enseñó el curso, tiene un problema casi en cada línea: ninguna columna exige un valor (`NOT NULL`, [capítulo 6](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html)); nada impide una reserva para cero personas o para una sucursal que no existe (`CHECK` y claves foráneas, capítulos 2 y 6); `estado` acepta cualquier texto; `fecha_hora` es un texto, así que «mañana por la tarde» entra y no se puede ordenar ni comparar; dos reservas idénticas conviven sin protesta; y no hay un índice, de modo que «las reservas del sábado en Mirador» recorrerá la tabla entera cuando tenga cien mil filas ([capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html)). Y ni una palabra sobre cómo se cambia esta tabla cuando ya tenga datos, ni sobre su **reversa** (*rollback*: el camino para deshacer un cambio si sale mal).

> **Imagínalo así.** Es como pedirle a un arquitecto que dibuje la nueva sucursal. Entrega, rápido, un plano precioso: la barra, las mesas, la cocina. No dibuja la salida de emergencia, el extintor ni el desagüe de la cocina, porque nadie se los pidió. El día de la inauguración todo se ve perfecto; los problemas esperan al día del incendio o al del desagüe tapado. El arquitecto no es descuidado: respondió a lo que le pediste, y lo que no pediste lo dejó fuera.

El asistente no se equivocó: hizo lo más probable con lo que recibió, y lo más probable es el esquema de un tutorial, que resuelve el camino feliz. En una base de datos esto pesa más que en el código, por una razón: **los datos son la parte que no se puede deshacer**. Un error de código se corrige y se vuelve a desplegar; una reserva con fecha «mañana por la tarde» ya está guardada, y arreglar cien mil filas mal formadas es un proyecto. Las restricciones que faltan se notan meses después, cuando hay que limpiar lo que entró.

Algunos asistentes agregan parte de estas protecciones por su cuenta, pero no conviene contar con ello: lo tuyo es **pedirlas por escrito y comprobar que se cumplieron**, la misma idea con la que [Backend y APIs](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html) trata el código, aplicada al esquema, las consultas y las migraciones.

*Diagrama: **Lo que se ve y lo que falta: la demo frente al esquema de producción.** Un iceberg. Sobre la línea del agua, la parte pequeña que el prompt corto sí produce: la tabla con sus seis columnas y su clave primaria. Bajo el agua, en franjas, lo que no se pidió y falta: `NOT NULL`, `CHECK` de personas y de estado, claves foráneas a clientes y sucursales, `UNIQUE`, una fecha de verdad (`TIMESTAMP`), el índice para la consulta del día, la reversa de la migración y las pruebas con datos realistas.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-1))

El laboratorio recorre esa distancia con una base de verdad: elige qué le pides al asistente (el prompt corto, el completo o un punto intermedio), mira el esquema que sale y ponlo a prueba con ocho filas que no deberían entrar.

> **Laboratorio interactivo: Demo o producción: el esquema de reservas generado con un prompt corto y con uno completo, con la lista de criterios que cumple cada uno**
>
> Marca qué líneas incluye tu prompt. El asistente simulado aplica una regla simple: pone en el esquema lo que le pides y nada más (uno real a veces agrega algo por su cuenta, pero no se puede contar con ello). Con «Prompt corto» no hay ninguna línea marcada; con «Prompt completo», todas. Pulsa «Probar el esquema»: se crea la tabla en SQLite con la base de las cafeterías y se intentan ocho inserciones y consultas que un esquema de producción debe resistir. Mira cuántos criterios pasa cada prompt y prueba qué línea corrige cada fallo.
>
> El esquema lo arma una regla simple (pone lo que pides y nada más), no un modelo de lenguaje: así se ve qué línea del prompt produce qué protección. Un asistente real a veces agrega algo por su cuenta y a veces omite algo que sí pediste; por eso las pruebas importan más que el texto del SQL. Las pruebas corren en SQLite, con las claves foráneas activadas, sobre la base de las cafeterías.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-lab-1

## El archivo de instrucciones de la base: convenciones de nombres, tipos permitidos y reglas que no se negocian (el método general está en Ingeniería de software)

Repetir en cada prompt que el dinero va en `NUMERIC` y que las claves foráneas llevan índice es tedioso y frágil: el día que se olvida, el asistente vuelve al esquema del tutorial. Lo que vale para toda la base se escribe una sola vez en el **archivo de instrucciones** (*instructions file*) del repositorio, que los asistentes y agentes leen al empezar cada sesión: `AGENTS.md`, `CLAUDE.md` o el que use tu herramienta. El método general de trabajo con asistentes (pedir con contexto, objetivo, restricciones y criterio de terminado, pedir un plan antes del código y revisar lo generado con más desconfianza, no con menos) está en [Ingeniería de software, cap. 11 «Programar con IA»](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html). Aquí interesa qué contiene el archivo cuando la base es la protagonista:

```
# Base de datos de Café Ejemplo: reglas que no se negocian

Motor: PostgreSQL en producción; SQLite solo para pruebas locales.

## Nombres
- Tablas en español y snake_case: plural si guardan cosas del negocio (pedidos, clientes) y el
  nombre de la relación si no (detalle_pedido, inventario). Clave primaria: id.
- Clave foránea: nombre de la tabla en singular + _id (cliente_id).
- Índices: <tabla>_<columnas>_idx.

## Tipos
- Dinero: NUMERIC(8,2), nunca FLOAT ni REAL. Moneda: USD.
- Instantes: TIMESTAMP (hora local de la cadena); días: DATE. Nunca texto.
- Estados: TEXT con CHECK de valores fijos.

## Reglas del esquema
- Toda tabla tiene clave primaria. Toda relación es una clave foránea declarada,
  con ON DELETE decidido a propósito.
- NOT NULL por defecto: NULL solo si «no aplica» tiene sentido para el negocio.
- Los dominios (rangos, estados, UNIQUE) se protegen con restricciones en la base,
  además de en la aplicación.
- Normalizado a tercera forma normal: un dato no se copia de otra tabla,
  salvo el precio_unitario del momento, que es historia.
- Cada clave foránea y cada consulta frecuente tiene su índice. Muestra el EXPLAIN.

## Migraciones
- Cada migración trae su reversa y se prueba en una copia con datos realistas.
- Prohibido: un UPDATE masivo o un ALTER con valor calculado en una sola transacción.
  Se expande y se contrae, por lotes.
- Todo DDL con lock_timeout. CREATE INDEX CONCURRENTLY en tablas con tráfico.

## Terminado significa
- El SQL, la reversa, las pruebas de restricciones y el EXPLAIN de cada consulta nueva.
```

Dos advertencias del método general valen doble en una base de datos. El archivo es **contexto, no un candado**: el modelo lo lee y casi siempre lo sigue, y por eso las reglas que no pueden fallar (la clave foránea, el `CHECK`) tienen además una prueba que las vigila, como la del laboratorio anterior. Y el archivo es **corto y concreto**: «dinero en `NUMERIC(8,2)`, nunca `FLOAT`» rinde mucho más que «cuida la integridad de los datos». Cada línea de arriba viene de un capítulo del curso: las convenciones de nombres hacen que el esquema se lea igual de una tabla a otra, el tipo del dinero es el del capítulo 6 (los precios de Café Ejemplo son múltiplos de 0,25 y por eso las sumas en coma flotante de SQLite salen exactas; con otros precios no lo serían), y la tercera forma normal con su excepción del `precio_unitario` es el capítulo 8. Dos términos del bloque «Migraciones»: **DDL** (*Data Definition Language*) son las órdenes que cambian el esquema (`CREATE`, `ALTER`, `DROP`, capítulo 6), y **`lock_timeout`** (*lock timeout*, «tiempo límite de bloqueo») es el máximo que una orden espera por un bloqueo antes de rendirse.

*Diagrama: **Tres capas de instrucciones y una de comprobación.** De arriba abajo, cuatro franjas. Arriba, el archivo de instrucciones de la base (`AGENTS.md`): lo que vale siempre, con sus cuatro partes como etiquetas (nombres, tipos, reglas del esquema y migraciones). En el medio, los prompts por pieza, lado a lado: el esquema, las consultas con su índice y la migración. Debajo, lo que entrega el asistente: SQL, reversa, `EXPLAIN` y pruebas. Abajo, la comprobación, que no es del asistente sino tuya: la lista de criterios y las pruebas contra una copia con datos realistas.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-2))

## Prompt para el esquema: entidades, normalización hasta la forma acordada y restricciones en la base, no solo en la aplicación

Con el archivo en su lugar, el primer prompt pide el esquema. Se parece al corto en el pedido y se diferencia en todo lo que dice después: decide las preguntas de diseño que el asistente decidiría solo (y casi siempre en silencio), y pide los supuestos por escrito.

### Prompt para la IA: Prompt para el esquema de reservas

```
Contexto: base de Café Ejemplo (tablas clientes y sucursales ya existentes). Sigue AGENTS.md.
Motor de la prueba: SQLite. El esquema debe poder pasarse a PostgreSQL sin cambiar su lógica.

Objetivo: la tabla reservas, con una reserva de mesa de un cliente en una sucursal.
Columnas, con estos nombres: id, cliente_id, sucursal_id, fecha_hora, personas, estado, creada_en.
- cliente_id y sucursal_id son claves foráneas, ON DELETE RESTRICT: una reserva no desaparece
  porque alguien borre un cliente. No copies el nombre del cliente ni de la sucursal.
- fecha_hora es un TIMESTAMP, nunca texto; creada_en tiene por defecto la hora actual.
- personas es un entero entre 1 y 12. estado es uno de: pendiente, confirmada, cancelada, cumplida,
  con valor inicial pendiente.
- Todas las columnas NOT NULL.
- Un cliente no puede tener dos reservas en la misma sucursal a la misma hora: UNIQUE.
- Un índice para la consulta «las reservas de una sucursal en un día».
Antes del SQL, dime los supuestos que hiciste y las preguntas que tengas, y espera mi respuesta.

Restricciones: sin triggers; nada de columnas calculadas; los CHECK y las claves foráneas en la
base, no solo en la aplicación.
Terminado: el CREATE TABLE y el CREATE INDEX, y un script de pruebas que intente insertar:
personas = 0, un estado inventado, una sucursal inexistente, un cliente inexistente, fecha_hora
nula, una reserva duplicada y una fecha que no es fecha. Cada intento debe fallar.
```

Cada línea del objetivo viene de un capítulo del curso. El `ON DELETE RESTRICT` es una **decisión que el asistente toma solo si no la pides**: con `CASCADE` borrar un cliente borraría su historial de reservas; con `SET NULL` dejaría reservas huérfanas; `RESTRICT` obliga a resolver primero lo que depende del cliente (capítulo 6). «No copies el nombre» evita que el nombre del cliente se repita en cada reserva y se contradiga (capítulo 8). El `UNIQUE` y los rangos del `CHECK` son **reglas del negocio** que viven en el esquema; el 12 es la decisión de la analista, y por eso va escrito.

La línea «dime los supuestos y espera» es la que más rinde. Un esquema esconde decisiones que parecen detalles: ¿cuánto dura una reserva?, ¿qué pasa con una reserva `cancelada`, se borra o se conserva? Pedirlas por escrito las convierte en una conversación de dos minutos en vez de en un error de producción. Para este prompt el esquema que debería salir, en PostgreSQL, es:

```
CREATE TABLE reservas (
  id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  cliente_id  INTEGER NOT NULL REFERENCES clientes (id) ON DELETE RESTRICT,
  sucursal_id INTEGER NOT NULL REFERENCES sucursales (id) ON DELETE RESTRICT,
  fecha_hora  TIMESTAMP NOT NULL,
  personas    INTEGER NOT NULL CHECK (personas BETWEEN 1 AND 12),
  estado      TEXT NOT NULL DEFAULT 'pendiente'
              CHECK (estado IN ('pendiente', 'confirmada', 'cancelada', 'cumplida')),
  creada_en   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE (cliente_id, sucursal_id, fecha_hora)
);
CREATE INDEX reservas_sucursal_id_fecha_hora_idx ON reservas (sucursal_id, fecha_hora);
```

(La probamos en PostgreSQL con la base de las cafeterías: la reserva duplicada, la fecha «mañana», la sucursal 99 y las cero personas fallan, cada una con su mensaje.) En SQLite hay dos diferencias que el asistente debe conocer: la clave generada se escribe `INTEGER PRIMARY KEY`, y como SQLite no valida el tipo de una columna, la fecha necesita una restricción propia, `CHECK (fecha_hora IS NULL OR datetime(fecha_hora) IS NOT NULL)`. Y otra, que se olvida: **SQLite no aplica las claves foráneas a menos que se active** con `PRAGMA foreign_keys = ON` en cada conexión, así que la mejor restricción del mundo no sirve si la conexión no la enciende.

El criterio de terminado pide un detalle fácil de pasar por alto: **un script que intenta violar cada regla**. Una restricción que nadie probó es una suposición.

## Prompt para consultas e índices: pedir la consulta con su `EXPLAIN` y el índice que la justifica

Tras el esquema vienen las consultas, y aquí el error típico del asistente es doble: escribe consultas correctas pero lentas, o agrega un índice sobre cada columna «por si acaso». Un índice sin consulta que lo use solo encarece las escrituras (capítulo 9). El prompt cierra las dos puertas: pide la consulta, el plan antes y después, y la justificación de cada índice.

### Prompt para la IA: Prompt para consultas e índices de reservas

```
Contexto: tabla reservas del paso anterior; sigue AGENTS.md. Motor de la prueba: SQLite.

Objetivo: las dos consultas que usa la aplicación.
1. Las reservas confirmadas de una sucursal en un día, ordenadas por hora: sucursal_id, fecha_hora,
   personas y cliente_id.
2. Las próximas reservas de un cliente, desde ahora, ordenadas por fecha.

Para cada una:
- La consulta con parámetros (?), nunca con valores pegados en el texto, y sin SELECT *.
- El filtro por día como un rango (fecha_hora >= inicio AND fecha_hora < inicio del día siguiente),
  nunca con una función sobre la columna.
- El EXPLAIN QUERY PLAN sin el índice nuevo y con él, y una frase que diga qué cambió.
- Si hace falta un índice, cuál, y qué consulta lo usa. Si ya lo cubre un índice existente
  (por ejemplo el del UNIQUE), dilo y no crees otro.
Restricciones: ningún índice sin una consulta que lo use. Dime cuánto cuesta cada índice en
escrituras, en una frase.
Terminado: las dos consultas, el plan antes y después de cada una, y una prueba que verifique que
el resultado no cambia al crear el índice.
```

«Con parámetros» evita el texto concatenado: la inyección SQL como ataque está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html), pero la defensa se pide aquí, en el prompt. «El filtro por día como un rango» evita una trampa que el capítulo 10 mostró: `WHERE date(fecha_hora) = '2026-04-10'` es una función sobre la columna y no puede usar el índice como rango. La prueba lo muestra con la base de práctica en SQLite (el plan de `SELECT id FROM reservas WHERE sucursal_id = 3 AND …`, antes y después de crear el índice de `sucursal_id` y `fecha_hora`):

```
sin el índice:                    SCAN reservas USING COVERING INDEX sqlite_autoindex_reservas_1
con el índice, como rango:        SEARCH reservas USING COVERING INDEX reservas_sucursal_id_fecha_hora_idx
                                  (sucursal_id=? AND fecha_hora>? AND fecha_hora<?)
con date(fecha_hora) = día:       SEARCH reservas USING COVERING INDEX reservas_sucursal_id_fecha_hora_idx
                                  (sucursal_id=?)
```

Sin el índice nuevo, SQLite igual recorre entera la estructura del `UNIQUE` (un `SCAN`, no una búsqueda: el índice del `UNIQUE` es más angosto que la tabla, pero se lee completo). En el tercer caso el índice sigue sirviendo, pero solo para la sucursal: recorre todas las reservas de esa sucursal y evalúa la función en cada una. Con pocas filas no se nota; con millones, sí. La segunda consulta (las reservas de un cliente) no necesita un índice nuevo: la restricción `UNIQUE (cliente_id, sucursal_id, fecha_hora)` ya creó un índice que empieza por `cliente_id`, y SQLite lo usa (`SEARCH … USING COVERING INDEX sqlite_autoindex_reservas_1 (cliente_id=?)`); solo agrega un paso para ordenar por fecha, porque `sucursal_id` queda en medio, y con unas pocas reservas por cliente ordenar es barato. La frase «si ya lo cubre otro índice, dilo» evita que el asistente duplique un costo sin ganar nada.

Un aviso sobre `EXPLAIN`: en PostgreSQL, el plan de una tabla casi vacía engaña, porque con diez filas el optimizador prefiere recorrerla aunque exista el índice. Un plan solo cuenta sobre una copia con volumen y distribución parecidos a los de producción: es la idea de la última sección.

## Prompt para migraciones seguras: expandir y contraer, sin bloquear tablas grandes y con reversa probada (las migraciones desde el código están en Backend y APIs)

Cambiar el esquema de una tabla con datos y con tráfico es la operación más peligrosa de este capítulo, y la que un asistente hace peor si no se le dice cómo. Piensa en la mudanza de un restaurante: la manera ingenua es cerrar el local viejo, trasladar todo en una noche y abrir el nuevo; si algo sale mal, no hay a dónde volver. La manera segura es **abrir el local nuevo mientras el viejo sigue atendiendo**, pasar las mesas de a poco y cerrar el viejo solo cuando el nuevo ha demostrado que funciona. En bases de datos se llama **expandir y contraer** (*expand and contract*, o *parallel change*).

El ejemplo es el de la cadena: la aplicación va a distinguir el **canal** de cada pedido (`'mostrador'`, `'app'` o `'delivery'`) y la tabla `pedidos` debe ganar una columna `canal` `NOT NULL`. Con los 1.800 pedidos de la base es un instante. Imagina la tabla **hipotética** de un millón de pedidos con la cafetería funcionando. Esto es lo que suele escribir un asistente con «agrega a pedidos la columna canal obligatoria»:

```
BEGIN;
ALTER TABLE pedidos ADD COLUMN canal text;
UPDATE pedidos SET canal = 'mostrador';
ALTER TABLE pedidos ALTER COLUMN canal SET NOT NULL;
COMMIT;
```

Es correcto y es peligroso, por tres motivos. El `ALTER TABLE` toma un bloqueo de acceso exclusivo (`ACCESS EXCLUSIVE`) sobre `pedidos` y **lo conserva hasta el `COMMIT`**: durante todo el `UPDATE`, que reescribe un millón de filas, nadie puede leer ni escribir en la tabla, y los cajeros ven la aplicación congelada. El `UPDATE` genera una versión nueva de cada fila (MVCC, *Multi-Version Concurrency Control*, capítulo 12), y la tabla casi se duplica hasta que el *vacuum* (el proceso de PostgreSQL que limpia las versiones viejas de las filas) la limpia. Y en cuanto el `SET NOT NULL` termina, la versión anterior de la aplicación, que todavía no envía `canal`, empieza a fallar en cada pedido nuevo.

(Una aclaración de honestidad: para un valor por defecto **constante**, PostgreSQL desde la versión 11 agrega `NOT NULL DEFAULT 'mostrador'` sin reescribir la tabla. Expandir y contraer sigue siendo imprescindible cuando el valor se calcula fila por fila, cuando se agrega una restricción a datos existentes o en otros motores. Se usa este ejemplo porque muestra todas las piezas.)

La versión segura reparte el cambio en pasos pequeños, cada uno reversible:

*Diagrama: **Expandir y contraer, en seis pasos.** Una línea de tiempo de izquierda a derecha con la columna `canal` y la versión de la aplicación en cada paso. Expandir: ① agregar `canal` nullable (un cambio instantáneo); ② desplegar la aplicación v2, que escribe `canal` en cada pedido nuevo y lee con `COALESCE`; ③ agregar la restricción de valores `NOT VALID`. Migrar: ④ rellenar los pedidos viejos por lotes. Contraer: ⑤ agregar la regla «no nulo», validar ambas restricciones y poner `NOT NULL`; ⑥ desplegar la aplicación v3, que ya no usa `COALESCE`. Bajo cada paso, el bloqueo que toma y su reversa.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-3))

Los pasos, con su SQL en PostgreSQL (lo probamos con la base de las cafeterías, 1.800 pedidos; las instrucciones son las mismas con un millón):

```
-- Paso 1 · expandir: la columna nueva admite NULL, así que no reescribe nada
SET lock_timeout = '2s';
ALTER TABLE pedidos ADD COLUMN canal text;

-- Paso 2 · se despliega la aplicación v2: escribe canal en cada pedido nuevo
--          y lee COALESCE(canal, 'mostrador'). Ya no hay pedidos nuevos sin canal.

-- Paso 3 · la regla de los valores, sin recorrer la tabla. NOT VALID: se
--          comprueba en cada INSERT y UPDATE nuevo, no en las filas viejas.
--          (Un NULL no rompe un CHECK ... IN: los pedidos viejos siguen editables.)
ALTER TABLE pedidos ADD CONSTRAINT pedidos_canal_valido
  CHECK (canal IN ('mostrador', 'app', 'delivery')) NOT VALID;

-- Paso 4 · migrar: rellenar lo viejo por lotes, cada uno en su propia transacción
UPDATE pedidos SET canal = 'mostrador'
WHERE id IN (SELECT id FROM pedidos WHERE canal IS NULL ORDER BY id LIMIT 10000);
-- ...se repite hasta que no cambie ninguna fila (con una pausa corta entre lotes)

-- Paso 5 · contraer: ya no queda ningún NULL, ahora sí se exige «no nulo»
--          (antes, un UPDATE de v2 sobre un pedido viejo habría fallado)
ALTER TABLE pedidos ADD CONSTRAINT pedidos_canal_no_nulo
  CHECK (canal IS NOT NULL) NOT VALID;
ALTER TABLE pedidos VALIDATE CONSTRAINT pedidos_canal_valido;   -- deja pasar lecturas y escrituras
ALTER TABLE pedidos VALIDATE CONSTRAINT pedidos_canal_no_nulo;
ALTER TABLE pedidos ALTER COLUMN canal SET NOT NULL;   -- usa la restricción ya validada
ALTER TABLE pedidos DROP CONSTRAINT pedidos_canal_no_nulo;

-- Paso 6 · se despliega la aplicación v3, sin COALESCE
```

Cada decisión tiene un porqué. **`lock_timeout`** evita una trampa poco conocida: aunque el `ALTER` sea instantáneo, necesita el bloqueo exclusivo un momento, y si una transacción larga tiene la tabla en uso, el `ALTER` espera, y **todas las consultas que lleguen después hacen cola detrás de él**: un cambio inocente congela la tabla. Con un tiempo límite, el `ALTER` se rinde a los dos segundos y se reintenta. **`NOT VALID`** agrega la restricción con un bloqueo breve y sin recorrer la tabla: desde ese momento se comprueba en todo `INSERT` y `UPDATE`, y lo único que no revisa son las filas viejas que ya estaban. Por eso la regla de «no nulo» se agrega después del relleno: si existiera antes, un `UPDATE` de la v2 sobre un pedido viejo con `canal` vacío fallaría. **`VALIDATE CONSTRAINT`** revisa después las filas viejas con un bloqueo `SHARE UPDATE EXCLUSIVE`, que deja pasar lecturas y escrituras y solo choca con otros cambios de esquema. **Los lotes** acotan el trabajo de cada transacción: cada uno retiene bloqueos de fila solo unos instantes y el vacuum puede ir limpiando. Y **`SET NOT NULL`**, desde PostgreSQL 12, no recorre la tabla si encuentra una restricción `CHECK (… IS NOT NULL)` ya validada: por eso existe la restricción auxiliar del paso 5, que se borra al final. Ese `SET NOT NULL` y el `DROP CONSTRAINT` sí toman `ACCESS EXCLUSIVE`, pero solo un instante, y llevan el mismo `lock_timeout`.

*Diagrama: **Cuando un `ALTER` instantáneo congela la tabla.** Cuatro participantes: una transacción larga, el `ALTER TABLE`, la cola de espera de `pedidos` y los pedidos de los cajeros. ① La transacción larga tiene un bloqueo de lectura sobre `pedidos`. ② El `ALTER` pide el bloqueo exclusivo y espera. ③ Los pedidos de los cajeros llegan y hacen cola detrás del `ALTER`, aunque solo quieran leer. ④ La transacción larga termina. ⑤ El `ALTER` entra, cambia el catálogo y sale. ⑥ La cola se vacía. Con `lock_timeout` de 2 segundos, el `ALTER` abandona tras esperar dos segundos y la cola se libera.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-4))

Y la **reversa**. En cada paso hay un camino de vuelta que se escribe antes y se prueba: antes del paso 5, volver atrás es, en este orden, regresar a la aplicación v1 y después `ALTER TABLE pedidos DROP COLUMN canal` (en PostgreSQL es instantáneo; al revés, la v2 escribiría en una columna que ya no existe y fallaría); después del 5, se vuelve a la v2 y se quita el `NOT NULL`. Lo que no tiene reversa limpia es el paso 6, y por eso se hace de último, cuando ya se vio que todo funciona. Con esa idea se escribe el prompt:

### Prompt para la IA: Prompt para la migración de la columna canal

```
Contexto: PostgreSQL; tabla pedidos de unas 1.000.000 de filas, con escrituras continuas de las
cajas. Sigue AGENTS.md.

Objetivo: agregar a pedidos la columna canal, NOT NULL, con los valores mostrador, app y delivery.
Los pedidos existentes se rellenan con mostrador.
Método: expandir y contraer. Nada de un UPDATE masivo ni de un ALTER largo en una sola transacción.
Entrega, en pasos numerados:
1. Los pasos de la migración, cada uno con su SQL y qué bloqueo toma la tabla (ACCESS EXCLUSIVE,
   SHARE UPDATE EXCLUSIVE, o ninguno) y por cuánto tiempo.
2. La reversa de cada paso, y en qué paso deja de ser posible.
3. El rellenado por lotes de 10.000 filas, con una pausa entre lotes y la forma de reanudarlo
   si se corta.
4. Qué cambia en la aplicación en cada versión, y en qué orden se despliega.
Restricciones: lock_timeout de 2 segundos en cada ALTER; CHECK con NOT VALID y VALIDATE después;
si hace falta un índice, CREATE INDEX CONCURRENTLY (fuera de una transacción).
Terminado: los pasos probados en una copia con datos realistas, con el tiempo de cada uno, y la
reversa probada también.
Antes de escribir SQL, dame el plan en una lista y espera mi visto bueno.
```

El **índice concurrente** (`CREATE INDEX CONCURRENTLY`) no bloquea las escrituras mientras se construye, tarda más y no puede ir dentro de una transacción; si falla a la mitad, deja un índice inválido que hay que borrar a mano, y el asistente no suele decirlo.

> **Laboratorio interactivo: Migración bajo carga: aplica la misma migración ingenua y la de expandir y contraer mientras corren pedidos y mira cuál bloquea**
>
> Elige el tamaño de la tabla, cuántos pedidos por segundo llegan y el tamaño del lote. Mueve el instante de la línea de tiempo y mira, en cada migración, cuántas peticiones están esperando. Los tiempos usan velocidades de ejemplo (20.000 filas por segundo para actualizar, 200.000 para recorrer): no son una medición, y en tu servidor serán otras; por eso se prueba en una copia. Abajo, el botón corre los pasos seguros en un PostgreSQL de verdad con los 1.800 pedidos de la base.
>
> Modelo: actualizar corre a 20.000 filas por segundo y recorrer, a 200.000 (valores de ejemplo, no una medición: en tu servidor serán otros, y por eso la migración se prueba en una copia). La migración ingenua es la del capítulo: un solo `BEGIN … COMMIT` con `ADD COLUMN`, `UPDATE` y `SET NOT NULL`. La segura usa los seis pasos, con una pausa de 0,5 s entre lotes. «Esperando» cuenta las peticiones que ya llegaron y no pueden avanzar; las aplicaciones suelen cortar una petición a los 30 s.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-lab-2

### Práctica (en la terminal): Pide a un asistente una tabla de reservas, cárgala y compruébala con ocho pruebas

Vas a conseguir la tabla `reservas`, guardarla en `reservas.sql` y pasarla por un script que intenta ocho cosas que un esquema de producción debe resistir. Hay dos caminos: la respuesta de referencia que está más abajo (no necesitas ningún asistente ni cuenta) o, si quieres, pedírsela con el prompt del capítulo a un asistente de IA (algunos chats piden registrarse: es opcional). El script trabaja sobre una copia en memoria de tu `cafeteria.db`, así que no cambia tu base. Necesitas la carpeta `bd` con `cafeteria.db` del capítulo 1.

Guarda este programa como `revisar_reservas.py` en la carpeta `bd`:

```
import sqlite3
import sys

archivo = sys.argv[1] if len(sys.argv) > 1 else "reservas.sql"
origen = sqlite3.connect("cafeteria.db")
db = sqlite3.connect(":memory:")
origen.backup(db)                      # copia en memoria: tu base no cambia
db.execute("PRAGMA foreign_keys = ON")
try:
    db.executescript(open(archivo, encoding="utf-8").read())
except sqlite3.Error as e:
    sys.exit(f"El SQL no se pudo cargar: {e}")

INS = "INSERT INTO reservas (cliente_id, sucursal_id, fecha_hora, personas, estado) VALUES (?, ?, ?, ?, ?)"
pruebas = [
    ("personas = 0", (15, 3, "2026-04-10 13:01", 0, "pendiente")),
    ("estado inventado", (15, 3, "2026-04-10 13:02", 4, "quizás")),
    ("sucursal que no existe", (15, 99, "2026-04-10 13:03", 4, "pendiente")),
    ("cliente que no existe", (999, 3, "2026-04-10 13:04", 4, "pendiente")),
    ("fecha_hora nula", (15, 3, None, 4, "pendiente")),
    ("fecha que no es fecha", (15, 3, "mañana por la tarde", 4, "pendiente")),
]
try:
    db.execute(INS, (15, 3, "2026-04-10 13:00", 4, "pendiente"))   # esta sí es válida
    valida = "aceptada"
except sqlite3.Error as e:
    valida = f"RECHAZADA ({e})"
print(f"reserva válida: {valida}\n")

pasan = 0
for nombre, datos in pruebas + [("reserva duplicada", (15, 3, "2026-04-10 13:00", 4, "pendiente"))]:
    try:
        db.execute(INS, datos)
        print(f"  FALLA   {nombre}: la base la aceptó")
    except sqlite3.Error:
        print(f"  pasa    {nombre}: la base la rechazó")
        pasan += 1

plan = db.execute("EXPLAIN QUERY PLAN SELECT id FROM reservas WHERE sucursal_id = 3 AND "
                  "fecha_hora >= '2026-04-10' AND fecha_hora < '2026-04-11'").fetchall()[0][3]
usa_indice = plan.startswith("SEARCH")
print(f"  {'pasa   ' if usa_indice else 'FALLA  '} la consulta del día usa un índice: {plan}")
pasan += usa_indice
print(f"\n{pasan} de 8 criterios")
```

Ahora el SQL. **Camino sin asistente:** guarda esta respuesta de referencia como `reservas.sql` en la carpeta `bd` (es el esquema de este capítulo, adaptado a SQLite: la clave es `INTEGER PRIMARY KEY` y la fecha lleva su propio `CHECK`):

```
CREATE TABLE reservas (
  id          INTEGER PRIMARY KEY,
  cliente_id  INTEGER NOT NULL REFERENCES clientes (id) ON DELETE RESTRICT,
  sucursal_id INTEGER NOT NULL REFERENCES sucursales (id) ON DELETE RESTRICT,
  fecha_hora  TIMESTAMP NOT NULL CHECK (datetime(fecha_hora) IS NOT NULL),
  personas    INTEGER NOT NULL CHECK (personas BETWEEN 1 AND 12),
  estado      TEXT NOT NULL DEFAULT 'pendiente'
              CHECK (estado IN ('pendiente', 'confirmada', 'cancelada', 'cumplida')),
  creada_en   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE (cliente_id, sucursal_id, fecha_hora)
);
CREATE INDEX reservas_sucursal_id_fecha_hora_idx ON reservas (sucursal_id, fecha_hora);
```

**Camino con asistente (opcional):** pega el «Prompt para el esquema de reservas» de este capítulo y guarda el SQL que devuelva en `reservas.sql` (sin el texto de alrededor). En los dos casos, ejecuta:

```
# Windows (PowerShell)
python revisar_reservas.py reservas.sql

# macOS y Linux
python3 revisar_reservas.py reservas.sql
```

1. Mira qué criterios fallan, si alguno (con la referencia deben pasar los ocho). Para cada uno, busca en tu `reservas.sql` la línea que lo habría evitado.
2. Provoca un fallo a propósito: borra de `reservas.sql` la línea `UNIQUE (…)` (y la coma de la línea anterior) y corre el script otra vez: la reserva duplicada pasa a «FALLA». Con un asistente, pide la corrección con una frase («falta que una reserva no pueda repetirse: agrega un UNIQUE»).
3. Compara con el esquema de la demo de la primera sección: guárdalo como `reservas_demo.sql` y corre `python revisar_reservas.py reservas_demo.sql` (en macOS y Linux, `python3`). Con un asistente, repite con el prompt corto.
4. Cuando pasen las ocho, cárgala de verdad en una copia de tu base, `reservas.db` (así `cafeteria.db` queda intacta; si repites el comando, la copia se rehace desde cero), y cuenta sus filas: debe dar 0, porque todavía no hay reservas.

```
# Windows (PowerShell)
python -c "import shutil, sqlite3; shutil.copy('cafeteria.db', 'reservas.db'); sqlite3.connect('reservas.db').executescript(open('reservas.sql', encoding='utf-8').read())"
python -c "import sqlite3; print(sqlite3.connect('reservas.db').execute('SELECT COUNT(*) FROM reservas').fetchone()[0])"

# macOS y Linux
python3 -c "import shutil, sqlite3; shutil.copy('cafeteria.db', 'reservas.db'); sqlite3.connect('reservas.db').executescript(open('reservas.sql', encoding='utf-8').read())"
python3 -c "import sqlite3; print(sqlite3.connect('reservas.db').execute('SELECT COUNT(*) FROM reservas').fetchone()[0])"
```

**Qué observar:** con el prompt completo, lo esperable es que pasen las ocho pruebas, y si alguna falla, esa línea es la que tienes que volver a pedir: la respuesta de un asistente varía de una vez a otra, y por eso el script comprueba el comportamiento y no el texto. Con el prompt corto, lo habitual es que la base acepte casi todo lo que debería rechazar, en particular la sucursal inexistente (SQLite no aplica las claves foráneas sin `PRAGMA foreign_keys = ON`, y el script lo enciende), y que la consulta del día recorra toda la tabla. Fíjate también en lo que el script no mide: si eligió bien el `ON DELETE`, si los nombres siguen la convención o si el `CHECK` del rango de personas es el que querías. Eso lo revisa una persona.

## Revisar lo generado: la lista de criterios y las pruebas contra una copia con datos realistas

Lo que el asistente genera es un **borrador de un colega rápido que no conoce tu negocio**: se lee con más desconfianza que el código propio, no con menos. La revisión tiene dos partes: una lista de criterios, para no olvidar nada, y una prueba contra datos parecidos a los de producción. Cada criterio tiene su capítulo y su forma de comprobarlo:

| # | Criterio | Cómo se comprueba | Capítulo |
|---|---|---|---|
| 1 | Toda tabla tiene clave primaria | Mirar el `CREATE TABLE` | 2 |
| 2 | Toda relación es una clave foránea con `ON DELETE` decidido | Prueba: insertar un hijo huérfano y borrar un padre | 6 |
| 3 | `NOT NULL` salvo donde `NULL` significa algo | Prueba: insertar con una columna vacía | 2 |
| 4 | Los dominios están en `CHECK` y `UNIQUE`, no solo en la aplicación | Prueba: insertar un valor fuera de rango y un duplicado | 6 |
| 5 | Dinero en `NUMERIC`, instantes en `TIMESTAMP`, nunca texto | Mirar los tipos; probar una fecha inválida | 6 |
| 6 | Sin datos copiados de otra tabla (tercera forma normal) | Preguntar por cada columna: ¿depende solo de la clave? | 8 |
| 7 | Cada clave foránea y cada consulta frecuente tiene índice, y ninguno sobra | `EXPLAIN` antes y después | 9 y 10 |
| 8 | Las consultas usan parámetros y no funciones sobre columnas indexadas | Leer la consulta y su plan | 3 y 10 |
| 9 | La migración es por pasos, con `lock_timeout` y sin `UPDATE` masivo | Leer el orden de los pasos y qué bloqueo toma cada uno | 11 y 12 |
| 10 | Cada paso de la migración tiene reversa probada | Ejecutar la reversa en una copia | 11 |
| 11 | El archivo de instrucciones se siguió (nombres, tipos) | Comparar con `AGENTS.md` | 14 |
| 12 | Las pruebas con datos realistas pasan | La sección siguiente | 14 |

Una buena parte de esta lista se vuelve **automática**: las ocho pruebas del script de la práctica cubren los criterios 2, 3, 4, 5 y 7 (el 1, el 6 y los demás los revisa una persona), y se pueden pedir como parte del «terminado» del prompt. Para las migraciones existen herramientas que leen el SQL y avisan de las operaciones peligrosas (un `UPDATE` masivo, un índice sin `CONCURRENTLY`, un `ALTER` sin `lock_timeout`): `squawk` para PostgreSQL y `strong_migrations` para Rails son dos ejemplos del mercado. Lo que no se automatiza es el criterio 6 y la intención: solo una persona sabe que el 12 es el límite de personas por reserva.

*Diagrama: **El circuito de la revisión.** Un ciclo con cinco cajas: el prompt (con el archivo de instrucciones), el plan y los supuestos que devuelve el asistente, el SQL generado, las pruebas y la lista de criterios sobre una copia con datos realistas y, a la derecha, la decisión de aprobar o volver a pedir. Una flecha de «falló un criterio» vuelve del paso de pruebas al prompt, con la frase de corrección. Solo lo que pasa por todas las cajas llega a producción.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-5))

La segunda parte es la **copia con datos realistas**. Una migración que funciona con diez filas dice poco: el optimizador elige otros planes con más datos (capítulo 10), un `UPDATE` de un millón de filas se comporta distinto, y una restricción nueva puede chocar con datos viejos que nadie recordaba. La copia se hace así: se **restaura una copia de seguridad reciente** en un servidor de pruebas (el mismo motor y la misma versión que producción; las copias y su recuperación son el [capítulo 11](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html)); se **enmascaran los datos personales** (los correos y teléfonos se reemplazan por valores falsos con la misma forma, porque una copia con datos reales de clientes es un riesgo: la protección de datos personales está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html), y el borrado y la retención, en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html)); y se comprueba que la copia tenga **volumen y forma parecidos**: el mismo orden de magnitud de filas y distribuciones parecidas (que no todos los pedidos sean de una misma sucursal, por ejemplo), porque el plan depende de las estadísticas. Sobre esa copia se ejecuta la migración **con su cronómetro**, se corre `EXPLAIN ANALYZE` de las consultas nuevas y, si se puede, se aplica una carga parecida a la real mientras corre la migración (PostgreSQL trae `pgbench`, una herramienta pública de carga). Lo que se aprende es cuánto tarda cada paso y qué bloquea.

> **Un caso real.** Herramientas públicas de migración segura, como `strong_migrations` para Rails, coinciden en las mismas prohibiciones: no crear un índice sin `CONCURRENTLY`, no cambiar el tipo de una columna con un `ALTER` directo, no renombrar una columna que el código viejo todavía usa. Cada regla nació de una migración que congeló una tabla en horas de máxima venta. Un archivo de instrucciones que las repita le ahorra al asistente aprenderlas del modo difícil.

> **En la práctica.** Tres hábitos al usar un asistente en una base de producción. **Uno**: el archivo de instrucciones vive en el repositorio y se mejora cada vez que una revisión encuentra algo que faltaba; cada «se me olvidó pedirlo» es una línea nueva. **Dos**: ninguna migración se aprueba sin su reversa probada y su tiempo medido en una copia. **Tres**: el asistente propone y tú decides; los supuestos, el `ON DELETE`, el límite de personas y el orden de los pasos son decisiones del negocio.

## La idea clave

Las restricciones, los índices y la reversa de una migración **se piden por escrito y se comprueban**; el asistente no los supone. Lo que no se pide se queda en el camino feliz: un esquema que acepta cero personas, una consulta que recorre la tabla y una migración que congela las cajas. El archivo de instrucciones de la base fija una vez las convenciones (nombres, tipos, `NOT NULL`, claves foráneas, índices); un prompt por pieza pide el esquema con sus supuestos, las consultas con su `EXPLAIN` y las migraciones con **expandir y contraer**: columna nullable, aplicación que escribe, restricción de valores `NOT VALID`, relleno por lotes, validación y recién entonces `NOT NULL`, cada paso con su reversa. Y una lista de criterios, más las pruebas contra una copia con datos realistas, decide si lo generado llega a producción. Mientras más difícil es deshacer un error, más se pide y más se comprueba.

## Pruébate

### Pruébate

- **¿Por qué el esquema generado con un prompt corto acepta «mañana por la tarde» como fecha?**
  Respuesta: Porque nadie pidió el tipo: sin esa instrucción el asistente lo declara como texto, y SQLite, que no valida el tipo de la columna, acepta cualquier valor. Hay que pedir `TIMESTAMP` y, en SQLite, un `CHECK` que compruebe que `datetime(fecha_hora)` no es nulo.
- **¿Por qué un `UPDATE` de un millón de filas dentro de la misma transacción que un `ALTER TABLE` congela la tabla?**
  Respuesta: Porque el `ALTER` toma un bloqueo exclusivo sobre la tabla y lo conserva hasta el `COMMIT`; mientras el `UPDATE` corre, nadie puede leer ni escribir en ella.
- **¿Qué hacen `NOT VALID` y `VALIDATE CONSTRAINT`, y por qué se usan juntos?**
  Respuesta: `NOT VALID` agrega la restricción con un bloqueo breve, la aplica a todo `INSERT` y `UPDATE` desde ese momento y no revisa las filas viejas. `VALIDATE` las revisa después con un bloqueo que permite lecturas y escrituras. Juntos permiten agregar una restricción a una tabla grande sin congelarla.
- **¿Para qué sirve `lock_timeout` en una migración, aunque el `ALTER` sea instantáneo?**
  Respuesta: Porque el `ALTER` necesita el bloqueo exclusivo un momento, y si una transacción larga tiene la tabla, espera; las consultas nuevas hacen cola detrás de él. Con `lock_timeout` el `ALTER` se rinde y la cola se libera; se reintenta más tarde.
- **Un asistente crea un segundo índice sobre `cliente_id` en `reservas`, que ya tiene `UNIQUE (cliente_id, sucursal_id, fecha_hora)`. ¿Qué problema hay?**
  Respuesta: El índice del `UNIQUE` ya empieza por `cliente_id` y sirve para buscar por cliente, así que el segundo no aporta nada y encarece cada inserción. Hay que pedirle que justifique cada índice con la consulta que lo usa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué niveles de bloqueo tiene PostgreSQL (`ACCESS SHARE`, `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `ACCESS EXCLUSIVE`…) y cuáles son incompatibles entre sí?
   Pista: busca «PostgreSQL explicit locking table-level lock modes conflict».
2. ¿Qué es `pg_repack` y cuándo se usa en lugar de un `VACUUM FULL` para recuperar el espacio que deja un `UPDATE` masivo?
   Pista: busca «pg_repack bloat VACUUM FULL lock».
3. ¿Cómo hacen herramientas como `gh-ost` o `pt-online-schema-change` un cambio de esquema en MySQL sin bloquear la tabla?
   Pista: busca «gh-ost online schema change triggers binlog».
4. ¿Qué diferencia hay entre un `CHECK` y un tipo `ENUM` o un dominio (`CREATE DOMAIN`) para restringir los estados de una reserva, y qué cuesta cambiar cada uno después?
   Pista: busca «PostgreSQL enum vs check constraint migration».
5. ¿Qué es una prueba de contrato de esquema, y cómo se comprueba en un pipeline de integración continua que una migración nueva no rompe a la versión anterior de la aplicación?
   Pista: busca «schema migration CI backward compatible expand contract».

## Para saber más

### Para saber más

- [PostgreSQL: bloqueos explícitos](https://www.postgresql.org/docs/current/explicit-locking.html) · qué bloqueo toma cada comando y con cuáles choca, en inglés
- [PostgreSQL: ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html) · NOT VALID, VALIDATE CONSTRAINT y el detalle de qué reescribe cada cambio, en inglés
- [strong_migrations](https://github.com/ankane/strong_migrations) · el catálogo de migraciones peligrosas y su alternativa segura, con ejemplos, en inglés
- [squawk](https://squawkhq.com/) · un linter (programa que lee el SQL y avisa de malas prácticas sin ejecutarlo) para migraciones de PostgreSQL, en inglés
- [Martin Fowler: ParallelChange](https://martinfowler.com/bliki/ParallelChange.html) · el patrón «expandir, migrar, contraer» explicado por quien lo nombró, en inglés
