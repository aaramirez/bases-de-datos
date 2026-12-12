---
titulo: "El modelo relacional y el álgebra relacional"
curso: "Bases de datos"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/bases-de-datos/02-modelo-relacional.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
