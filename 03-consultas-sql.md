---
titulo: "Primeras consultas en SQL"
curso: "Bases de datos"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/bases-de-datos/03-consultas-sql.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
