---
titulo: "Almacenamiento e índices"
curso: "Bases de datos"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
