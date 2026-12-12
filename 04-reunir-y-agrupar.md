---
titulo: "Reunir tablas y agrupar"
curso: "Bases de datos"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/bases-de-datos/04-reunir-y-agrupar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
