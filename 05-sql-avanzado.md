---
titulo: "SQL avanzado: CTE, ventanas y recursión"
curso: "Bases de datos"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
