---
titulo: "De la hoja de cálculo a la base de datos"
curso: "Bases de datos"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
