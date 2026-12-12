---
titulo: "Modelar con entidades y relaciones"
curso: "Bases de datos"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/bases-de-datos/07-modelo-entidad-relacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
