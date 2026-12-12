---
titulo: "Definir el esquema y modificar los datos"
curso: "Bases de datos"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
