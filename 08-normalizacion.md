---
titulo: "Dependencias funcionales y normalización"
curso: "Bases de datos"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/bases-de-datos/08-normalizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
