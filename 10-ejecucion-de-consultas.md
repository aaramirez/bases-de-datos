---
titulo: "Cómo se ejecuta una consulta"
curso: "Bases de datos"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/bases-de-datos/10-ejecucion-de-consultas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
