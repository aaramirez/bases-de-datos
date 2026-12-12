---
titulo: "Prompts para diseñar y operar una base de datos de producción"
curso: "Bases de datos"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Prompts para diseñar y operar una base de datos de producción

*Pídele a un asistente de IA «una tabla de reservas para la cafetería» y en diez segundos tendrás un CREATE TABLE que funciona en la demo: guarda una reserva y la devuelve. También aceptará una reserva para cero personas, para una sucursal que no existe y para «mañana por la tarde» como fecha, y no tendrá un solo índice. Este capítulo convierte lo que enseñó el curso (restricciones, tipos, normalización, índices, planes y aislamiento) en instrucciones por escrito: el archivo de reglas de la base, un prompt para el esquema, otro para las consultas y los índices, otro para las migraciones que no bloquean, y una lista de criterios que se comprueba con pruebas, porque el asistente no los supone.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Lo que el asistente omite si no se pide: restricciones, índices, tipos para dinero y fechas, y el plan de reversa

Una analista de Café Ejemplo quiere que los clientes reserven mesa desde la aplicación y le pide a un asistente de inteligencia artificial (IA) lo más natural, una instrucción escrita (en inglés, *prompt*):

```
Crea la tabla reservas para la base de la cafetería (SQLite): id, cliente_id,
sucursal_id, fecha_hora, personas y estado.
```

En segundos recibe un esquema en **SQL** (*Structured Query Language*), con las columnas que pidió. El que sigue lo escribió a mano el autor del curso, imitando lo que suele devolver un asistente con un pedido así (los asistentes cambian y no siempre responden igual: lo importante es el patrón):

```
CREATE TABLE reservas (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  cliente_id  INTEGER,
  sucursal_id INTEGER,
  fecha_hora  TEXT,
  personas    INTEGER,
  estado      TEXT DEFAULT 'pendiente'
);
```

Prueba un par de reservas y todo va bien. Leído con lo que enseñó el curso, tiene un problema casi en cada línea: ninguna columna exige un valor (`NOT NULL`, [capítulo 6](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html)); nada impide una reserva para cero personas o para una sucursal que no existe (`CHECK` y claves foráneas, capítulos 2 y 6); `estado` acepta cualquier texto; `fecha_hora` es un texto, así que «mañana por la tarde» entra y no se puede ordenar ni comparar; dos reservas idénticas conviven sin protesta; y no hay un índice, de modo que «las reservas del sábado en Mirador» recorrerá la tabla entera cuando tenga cien mil filas ([capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html)). Y ni una palabra sobre cómo se cambia esta tabla cuando ya tenga datos, ni sobre su **reversa** (*rollback*: el camino para deshacer un cambio si sale mal).

> **Imagínalo así.** Es como pedirle a un arquitecto que dibuje la nueva sucursal. Entrega, rápido, un plano precioso: la barra, las mesas, la cocina. No dibuja la salida de emergencia, el extintor ni el desagüe de la cocina, porque nadie se los pidió. El día de la inauguración todo se ve perfecto; los problemas esperan al día del incendio o al del desagüe tapado. El arquitecto no es descuidado: respondió a lo que le pediste, y lo que no pediste lo dejó fuera.

El asistente no se equivocó: hizo lo más probable con lo que recibió, y lo más probable es el esquema de un tutorial, que resuelve el camino feliz. En una base de datos esto pesa más que en el código, por una razón: **los datos son la parte que no se puede deshacer**. Un error de código se corrige y se vuelve a desplegar; una reserva con fecha «mañana por la tarde» ya está guardada, y arreglar cien mil filas mal formadas es un proyecto. Las restricciones que faltan se notan meses después, cuando hay que limpiar lo que entró.

Algunos asistentes agregan parte de estas protecciones por su cuenta, pero no conviene contar con ello: lo tuyo es **pedirlas por escrito y comprobar que se cumplieron**, la misma idea con la que [Backend y APIs](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html) trata el código, aplicada al esquema, las consultas y las migraciones.

*Diagrama: **Lo que se ve y lo que falta: la demo frente al esquema de producción.** Un iceberg. Sobre la línea del agua, la parte pequeña que el prompt corto sí produce: la tabla con sus seis columnas y su clave primaria. Bajo el agua, en franjas, lo que no se pidió y falta: `NOT NULL`, `CHECK` de personas y de estado, claves foráneas a clientes y sucursales, `UNIQUE`, una fecha de verdad (`TIMESTAMP`), el índice para la consulta del día, la reversa de la migración y las pruebas con datos realistas.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-1))

El laboratorio recorre esa distancia con una base de verdad: elige qué le pides al asistente (el prompt corto, el completo o un punto intermedio), mira el esquema que sale y ponlo a prueba con ocho filas que no deberían entrar.

> **Laboratorio interactivo: Demo o producción: el esquema de reservas generado con un prompt corto y con uno completo, con la lista de criterios que cumple cada uno**
>
> Marca qué líneas incluye tu prompt. El asistente simulado aplica una regla simple: pone en el esquema lo que le pides y nada más (uno real a veces agrega algo por su cuenta, pero no se puede contar con ello). Con «Prompt corto» no hay ninguna línea marcada; con «Prompt completo», todas. Pulsa «Probar el esquema»: se crea la tabla en SQLite con la base de las cafeterías y se intentan ocho inserciones y consultas que un esquema de producción debe resistir. Mira cuántos criterios pasa cada prompt y prueba qué línea corrige cada fallo.
>
> El esquema lo arma una regla simple (pone lo que pides y nada más), no un modelo de lenguaje: así se ve qué línea del prompt produce qué protección. Un asistente real a veces agrega algo por su cuenta y a veces omite algo que sí pediste; por eso las pruebas importan más que el texto del SQL. Las pruebas corren en SQLite, con las claves foráneas activadas, sobre la base de las cafeterías.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-lab-1

## El archivo de instrucciones de la base: convenciones de nombres, tipos permitidos y reglas que no se negocian (el método general está en Ingeniería de software)

Repetir en cada prompt que el dinero va en `NUMERIC` y que las claves foráneas llevan índice es tedioso y frágil: el día que se olvida, el asistente vuelve al esquema del tutorial. Lo que vale para toda la base se escribe una sola vez en el **archivo de instrucciones** (*instructions file*) del repositorio, que los asistentes y agentes leen al empezar cada sesión: `AGENTS.md`, `CLAUDE.md` o el que use tu herramienta. El método general de trabajo con asistentes (pedir con contexto, objetivo, restricciones y criterio de terminado, pedir un plan antes del código y revisar lo generado con más desconfianza, no con menos) está en [Ingeniería de software, cap. 11 «Programar con IA»](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html). Aquí interesa qué contiene el archivo cuando la base es la protagonista:

```
# Base de datos de Café Ejemplo: reglas que no se negocian

Motor: PostgreSQL en producción; SQLite solo para pruebas locales.

## Nombres
- Tablas en español y snake_case: plural si guardan cosas del negocio (pedidos, clientes) y el
  nombre de la relación si no (detalle_pedido, inventario). Clave primaria: id.
- Clave foránea: nombre de la tabla en singular + _id (cliente_id).
- Índices: <tabla>_<columnas>_idx.

## Tipos
- Dinero: NUMERIC(8,2), nunca FLOAT ni REAL. Moneda: USD.
- Instantes: TIMESTAMP (hora local de la cadena); días: DATE. Nunca texto.
- Estados: TEXT con CHECK de valores fijos.

## Reglas del esquema
- Toda tabla tiene clave primaria. Toda relación es una clave foránea declarada,
  con ON DELETE decidido a propósito.
- NOT NULL por defecto: NULL solo si «no aplica» tiene sentido para el negocio.
- Los dominios (rangos, estados, UNIQUE) se protegen con restricciones en la base,
  además de en la aplicación.
- Normalizado a tercera forma normal: un dato no se copia de otra tabla,
  salvo el precio_unitario del momento, que es historia.
- Cada clave foránea y cada consulta frecuente tiene su índice. Muestra el EXPLAIN.

## Migraciones
- Cada migración trae su reversa y se prueba en una copia con datos realistas.
- Prohibido: un UPDATE masivo o un ALTER con valor calculado en una sola transacción.
  Se expande y se contrae, por lotes.
- Todo DDL con lock_timeout. CREATE INDEX CONCURRENTLY en tablas con tráfico.

## Terminado significa
- El SQL, la reversa, las pruebas de restricciones y el EXPLAIN de cada consulta nueva.
```

Dos advertencias del método general valen doble en una base de datos. El archivo es **contexto, no un candado**: el modelo lo lee y casi siempre lo sigue, y por eso las reglas que no pueden fallar (la clave foránea, el `CHECK`) tienen además una prueba que las vigila, como la del laboratorio anterior. Y el archivo es **corto y concreto**: «dinero en `NUMERIC(8,2)`, nunca `FLOAT`» rinde mucho más que «cuida la integridad de los datos». Cada línea de arriba viene de un capítulo del curso: las convenciones de nombres hacen que el esquema se lea igual de una tabla a otra, el tipo del dinero es el del capítulo 6 (los precios de Café Ejemplo son múltiplos de 0,25 y por eso las sumas en coma flotante de SQLite salen exactas; con otros precios no lo serían), y la tercera forma normal con su excepción del `precio_unitario` es el capítulo 8. Dos términos del bloque «Migraciones»: **DDL** (*Data Definition Language*) son las órdenes que cambian el esquema (`CREATE`, `ALTER`, `DROP`, capítulo 6), y **`lock_timeout`** (*lock timeout*, «tiempo límite de bloqueo») es el máximo que una orden espera por un bloqueo antes de rendirse.

*Diagrama: **Tres capas de instrucciones y una de comprobación.** De arriba abajo, cuatro franjas. Arriba, el archivo de instrucciones de la base (`AGENTS.md`): lo que vale siempre, con sus cuatro partes como etiquetas (nombres, tipos, reglas del esquema y migraciones). En el medio, los prompts por pieza, lado a lado: el esquema, las consultas con su índice y la migración. Debajo, lo que entrega el asistente: SQL, reversa, `EXPLAIN` y pruebas. Abajo, la comprobación, que no es del asistente sino tuya: la lista de criterios y las pruebas contra una copia con datos realistas.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-2))

## Prompt para el esquema: entidades, normalización hasta la forma acordada y restricciones en la base, no solo en la aplicación

Con el archivo en su lugar, el primer prompt pide el esquema. Se parece al corto en el pedido y se diferencia en todo lo que dice después: decide las preguntas de diseño que el asistente decidiría solo (y casi siempre en silencio), y pide los supuestos por escrito.

### Prompt para la IA: Prompt para el esquema de reservas

```
Contexto: base de Café Ejemplo (tablas clientes y sucursales ya existentes). Sigue AGENTS.md.
Motor de la prueba: SQLite. El esquema debe poder pasarse a PostgreSQL sin cambiar su lógica.

Objetivo: la tabla reservas, con una reserva de mesa de un cliente en una sucursal.
Columnas, con estos nombres: id, cliente_id, sucursal_id, fecha_hora, personas, estado, creada_en.
- cliente_id y sucursal_id son claves foráneas, ON DELETE RESTRICT: una reserva no desaparece
  porque alguien borre un cliente. No copies el nombre del cliente ni de la sucursal.
- fecha_hora es un TIMESTAMP, nunca texto; creada_en tiene por defecto la hora actual.
- personas es un entero entre 1 y 12. estado es uno de: pendiente, confirmada, cancelada, cumplida,
  con valor inicial pendiente.
- Todas las columnas NOT NULL.
- Un cliente no puede tener dos reservas en la misma sucursal a la misma hora: UNIQUE.
- Un índice para la consulta «las reservas de una sucursal en un día».
Antes del SQL, dime los supuestos que hiciste y las preguntas que tengas, y espera mi respuesta.

Restricciones: sin triggers; nada de columnas calculadas; los CHECK y las claves foráneas en la
base, no solo en la aplicación.
Terminado: el CREATE TABLE y el CREATE INDEX, y un script de pruebas que intente insertar:
personas = 0, un estado inventado, una sucursal inexistente, un cliente inexistente, fecha_hora
nula, una reserva duplicada y una fecha que no es fecha. Cada intento debe fallar.
```

Cada línea del objetivo viene de un capítulo del curso. El `ON DELETE RESTRICT` es una **decisión que el asistente toma solo si no la pides**: con `CASCADE` borrar un cliente borraría su historial de reservas; con `SET NULL` dejaría reservas huérfanas; `RESTRICT` obliga a resolver primero lo que depende del cliente (capítulo 6). «No copies el nombre» evita que el nombre del cliente se repita en cada reserva y se contradiga (capítulo 8). El `UNIQUE` y los rangos del `CHECK` son **reglas del negocio** que viven en el esquema; el 12 es la decisión de la analista, y por eso va escrito.

La línea «dime los supuestos y espera» es la que más rinde. Un esquema esconde decisiones que parecen detalles: ¿cuánto dura una reserva?, ¿qué pasa con una reserva `cancelada`, se borra o se conserva? Pedirlas por escrito las convierte en una conversación de dos minutos en vez de en un error de producción. Para este prompt el esquema que debería salir, en PostgreSQL, es:

```
CREATE TABLE reservas (
  id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  cliente_id  INTEGER NOT NULL REFERENCES clientes (id) ON DELETE RESTRICT,
  sucursal_id INTEGER NOT NULL REFERENCES sucursales (id) ON DELETE RESTRICT,
  fecha_hora  TIMESTAMP NOT NULL,
  personas    INTEGER NOT NULL CHECK (personas BETWEEN 1 AND 12),
  estado      TEXT NOT NULL DEFAULT 'pendiente'
              CHECK (estado IN ('pendiente', 'confirmada', 'cancelada', 'cumplida')),
  creada_en   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE (cliente_id, sucursal_id, fecha_hora)
);
CREATE INDEX reservas_sucursal_id_fecha_hora_idx ON reservas (sucursal_id, fecha_hora);
```

(La probamos en PostgreSQL con la base de las cafeterías: la reserva duplicada, la fecha «mañana», la sucursal 99 y las cero personas fallan, cada una con su mensaje.) En SQLite hay dos diferencias que el asistente debe conocer: la clave generada se escribe `INTEGER PRIMARY KEY`, y como SQLite no valida el tipo de una columna, la fecha necesita una restricción propia, `CHECK (fecha_hora IS NULL OR datetime(fecha_hora) IS NOT NULL)`. Y otra, que se olvida: **SQLite no aplica las claves foráneas a menos que se active** con `PRAGMA foreign_keys = ON` en cada conexión, así que la mejor restricción del mundo no sirve si la conexión no la enciende.

El criterio de terminado pide un detalle fácil de pasar por alto: **un script que intenta violar cada regla**. Una restricción que nadie probó es una suposición.

## Prompt para consultas e índices: pedir la consulta con su `EXPLAIN` y el índice que la justifica

Tras el esquema vienen las consultas, y aquí el error típico del asistente es doble: escribe consultas correctas pero lentas, o agrega un índice sobre cada columna «por si acaso». Un índice sin consulta que lo use solo encarece las escrituras (capítulo 9). El prompt cierra las dos puertas: pide la consulta, el plan antes y después, y la justificación de cada índice.

### Prompt para la IA: Prompt para consultas e índices de reservas

```
Contexto: tabla reservas del paso anterior; sigue AGENTS.md. Motor de la prueba: SQLite.

Objetivo: las dos consultas que usa la aplicación.
1. Las reservas confirmadas de una sucursal en un día, ordenadas por hora: sucursal_id, fecha_hora,
   personas y cliente_id.
2. Las próximas reservas de un cliente, desde ahora, ordenadas por fecha.

Para cada una:
- La consulta con parámetros (?), nunca con valores pegados en el texto, y sin SELECT *.
- El filtro por día como un rango (fecha_hora >= inicio AND fecha_hora < inicio del día siguiente),
  nunca con una función sobre la columna.
- El EXPLAIN QUERY PLAN sin el índice nuevo y con él, y una frase que diga qué cambió.
- Si hace falta un índice, cuál, y qué consulta lo usa. Si ya lo cubre un índice existente
  (por ejemplo el del UNIQUE), dilo y no crees otro.
Restricciones: ningún índice sin una consulta que lo use. Dime cuánto cuesta cada índice en
escrituras, en una frase.
Terminado: las dos consultas, el plan antes y después de cada una, y una prueba que verifique que
el resultado no cambia al crear el índice.
```

«Con parámetros» evita el texto concatenado: la inyección SQL como ataque está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html), pero la defensa se pide aquí, en el prompt. «El filtro por día como un rango» evita una trampa que el capítulo 10 mostró: `WHERE date(fecha_hora) = '2026-04-10'` es una función sobre la columna y no puede usar el índice como rango. La prueba lo muestra con la base de práctica en SQLite (el plan de `SELECT id FROM reservas WHERE sucursal_id = 3 AND …`, antes y después de crear el índice de `sucursal_id` y `fecha_hora`):

```
sin el índice:                    SCAN reservas USING COVERING INDEX sqlite_autoindex_reservas_1
con el índice, como rango:        SEARCH reservas USING COVERING INDEX reservas_sucursal_id_fecha_hora_idx
                                  (sucursal_id=? AND fecha_hora>? AND fecha_hora<?)
con date(fecha_hora) = día:       SEARCH reservas USING COVERING INDEX reservas_sucursal_id_fecha_hora_idx
                                  (sucursal_id=?)
```

Sin el índice nuevo, SQLite igual recorre entera la estructura del `UNIQUE` (un `SCAN`, no una búsqueda: el índice del `UNIQUE` es más angosto que la tabla, pero se lee completo). En el tercer caso el índice sigue sirviendo, pero solo para la sucursal: recorre todas las reservas de esa sucursal y evalúa la función en cada una. Con pocas filas no se nota; con millones, sí. La segunda consulta (las reservas de un cliente) no necesita un índice nuevo: la restricción `UNIQUE (cliente_id, sucursal_id, fecha_hora)` ya creó un índice que empieza por `cliente_id`, y SQLite lo usa (`SEARCH … USING COVERING INDEX sqlite_autoindex_reservas_1 (cliente_id=?)`); solo agrega un paso para ordenar por fecha, porque `sucursal_id` queda en medio, y con unas pocas reservas por cliente ordenar es barato. La frase «si ya lo cubre otro índice, dilo» evita que el asistente duplique un costo sin ganar nada.

Un aviso sobre `EXPLAIN`: en PostgreSQL, el plan de una tabla casi vacía engaña, porque con diez filas el optimizador prefiere recorrerla aunque exista el índice. Un plan solo cuenta sobre una copia con volumen y distribución parecidos a los de producción: es la idea de la última sección.

## Prompt para migraciones seguras: expandir y contraer, sin bloquear tablas grandes y con reversa probada (las migraciones desde el código están en Backend y APIs)

Cambiar el esquema de una tabla con datos y con tráfico es la operación más peligrosa de este capítulo, y la que un asistente hace peor si no se le dice cómo. Piensa en la mudanza de un restaurante: la manera ingenua es cerrar el local viejo, trasladar todo en una noche y abrir el nuevo; si algo sale mal, no hay a dónde volver. La manera segura es **abrir el local nuevo mientras el viejo sigue atendiendo**, pasar las mesas de a poco y cerrar el viejo solo cuando el nuevo ha demostrado que funciona. En bases de datos se llama **expandir y contraer** (*expand and contract*, o *parallel change*).

El ejemplo es el de la cadena: la aplicación va a distinguir el **canal** de cada pedido (`'mostrador'`, `'app'` o `'delivery'`) y la tabla `pedidos` debe ganar una columna `canal` `NOT NULL`. Con los 1.800 pedidos de la base es un instante. Imagina la tabla **hipotética** de un millón de pedidos con la cafetería funcionando. Esto es lo que suele escribir un asistente con «agrega a pedidos la columna canal obligatoria»:

```
BEGIN;
ALTER TABLE pedidos ADD COLUMN canal text;
UPDATE pedidos SET canal = 'mostrador';
ALTER TABLE pedidos ALTER COLUMN canal SET NOT NULL;
COMMIT;
```

Es correcto y es peligroso, por tres motivos. El `ALTER TABLE` toma un bloqueo de acceso exclusivo (`ACCESS EXCLUSIVE`) sobre `pedidos` y **lo conserva hasta el `COMMIT`**: durante todo el `UPDATE`, que reescribe un millón de filas, nadie puede leer ni escribir en la tabla, y los cajeros ven la aplicación congelada. El `UPDATE` genera una versión nueva de cada fila (MVCC, *Multi-Version Concurrency Control*, capítulo 12), y la tabla casi se duplica hasta que el *vacuum* (el proceso de PostgreSQL que limpia las versiones viejas de las filas) la limpia. Y en cuanto el `SET NOT NULL` termina, la versión anterior de la aplicación, que todavía no envía `canal`, empieza a fallar en cada pedido nuevo.

(Una aclaración de honestidad: para un valor por defecto **constante**, PostgreSQL desde la versión 11 agrega `NOT NULL DEFAULT 'mostrador'` sin reescribir la tabla. Expandir y contraer sigue siendo imprescindible cuando el valor se calcula fila por fila, cuando se agrega una restricción a datos existentes o en otros motores. Se usa este ejemplo porque muestra todas las piezas.)

La versión segura reparte el cambio en pasos pequeños, cada uno reversible:

*Diagrama: **Expandir y contraer, en seis pasos.** Una línea de tiempo de izquierda a derecha con la columna `canal` y la versión de la aplicación en cada paso. Expandir: ① agregar `canal` nullable (un cambio instantáneo); ② desplegar la aplicación v2, que escribe `canal` en cada pedido nuevo y lee con `COALESCE`; ③ agregar la restricción de valores `NOT VALID`. Migrar: ④ rellenar los pedidos viejos por lotes. Contraer: ⑤ agregar la regla «no nulo», validar ambas restricciones y poner `NOT NULL`; ⑥ desplegar la aplicación v3, que ya no usa `COALESCE`. Bajo cada paso, el bloqueo que toma y su reversa.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-3))

Los pasos, con su SQL en PostgreSQL (lo probamos con la base de las cafeterías, 1.800 pedidos; las instrucciones son las mismas con un millón):

```
-- Paso 1 · expandir: la columna nueva admite NULL, así que no reescribe nada
SET lock_timeout = '2s';
ALTER TABLE pedidos ADD COLUMN canal text;

-- Paso 2 · se despliega la aplicación v2: escribe canal en cada pedido nuevo
--          y lee COALESCE(canal, 'mostrador'). Ya no hay pedidos nuevos sin canal.

-- Paso 3 · la regla de los valores, sin recorrer la tabla. NOT VALID: se
--          comprueba en cada INSERT y UPDATE nuevo, no en las filas viejas.
--          (Un NULL no rompe un CHECK ... IN: los pedidos viejos siguen editables.)
ALTER TABLE pedidos ADD CONSTRAINT pedidos_canal_valido
  CHECK (canal IN ('mostrador', 'app', 'delivery')) NOT VALID;

-- Paso 4 · migrar: rellenar lo viejo por lotes, cada uno en su propia transacción
UPDATE pedidos SET canal = 'mostrador'
WHERE id IN (SELECT id FROM pedidos WHERE canal IS NULL ORDER BY id LIMIT 10000);
-- ...se repite hasta que no cambie ninguna fila (con una pausa corta entre lotes)

-- Paso 5 · contraer: ya no queda ningún NULL, ahora sí se exige «no nulo»
--          (antes, un UPDATE de v2 sobre un pedido viejo habría fallado)
ALTER TABLE pedidos ADD CONSTRAINT pedidos_canal_no_nulo
  CHECK (canal IS NOT NULL) NOT VALID;
ALTER TABLE pedidos VALIDATE CONSTRAINT pedidos_canal_valido;   -- deja pasar lecturas y escrituras
ALTER TABLE pedidos VALIDATE CONSTRAINT pedidos_canal_no_nulo;
ALTER TABLE pedidos ALTER COLUMN canal SET NOT NULL;   -- usa la restricción ya validada
ALTER TABLE pedidos DROP CONSTRAINT pedidos_canal_no_nulo;

-- Paso 6 · se despliega la aplicación v3, sin COALESCE
```

Cada decisión tiene un porqué. **`lock_timeout`** evita una trampa poco conocida: aunque el `ALTER` sea instantáneo, necesita el bloqueo exclusivo un momento, y si una transacción larga tiene la tabla en uso, el `ALTER` espera, y **todas las consultas que lleguen después hacen cola detrás de él**: un cambio inocente congela la tabla. Con un tiempo límite, el `ALTER` se rinde a los dos segundos y se reintenta. **`NOT VALID`** agrega la restricción con un bloqueo breve y sin recorrer la tabla: desde ese momento se comprueba en todo `INSERT` y `UPDATE`, y lo único que no revisa son las filas viejas que ya estaban. Por eso la regla de «no nulo» se agrega después del relleno: si existiera antes, un `UPDATE` de la v2 sobre un pedido viejo con `canal` vacío fallaría. **`VALIDATE CONSTRAINT`** revisa después las filas viejas con un bloqueo `SHARE UPDATE EXCLUSIVE`, que deja pasar lecturas y escrituras y solo choca con otros cambios de esquema. **Los lotes** acotan el trabajo de cada transacción: cada uno retiene bloqueos de fila solo unos instantes y el vacuum puede ir limpiando. Y **`SET NOT NULL`**, desde PostgreSQL 12, no recorre la tabla si encuentra una restricción `CHECK (… IS NOT NULL)` ya validada: por eso existe la restricción auxiliar del paso 5, que se borra al final. Ese `SET NOT NULL` y el `DROP CONSTRAINT` sí toman `ACCESS EXCLUSIVE`, pero solo un instante, y llevan el mismo `lock_timeout`.

*Diagrama: **Cuando un `ALTER` instantáneo congela la tabla.** Cuatro participantes: una transacción larga, el `ALTER TABLE`, la cola de espera de `pedidos` y los pedidos de los cajeros. ① La transacción larga tiene un bloqueo de lectura sobre `pedidos`. ② El `ALTER` pide el bloqueo exclusivo y espera. ③ Los pedidos de los cajeros llegan y hacen cola detrás del `ALTER`, aunque solo quieran leer. ④ La transacción larga termina. ⑤ El `ALTER` entra, cambia el catálogo y sale. ⑥ La cola se vacía. Con `lock_timeout` de 2 segundos, el `ALTER` abandona tras esperar dos segundos y la cola se libera.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-4))

Y la **reversa**. En cada paso hay un camino de vuelta que se escribe antes y se prueba: antes del paso 5, volver atrás es, en este orden, regresar a la aplicación v1 y después `ALTER TABLE pedidos DROP COLUMN canal` (en PostgreSQL es instantáneo; al revés, la v2 escribiría en una columna que ya no existe y fallaría); después del 5, se vuelve a la v2 y se quita el `NOT NULL`. Lo que no tiene reversa limpia es el paso 6, y por eso se hace de último, cuando ya se vio que todo funciona. Con esa idea se escribe el prompt:

### Prompt para la IA: Prompt para la migración de la columna canal

```
Contexto: PostgreSQL; tabla pedidos de unas 1.000.000 de filas, con escrituras continuas de las
cajas. Sigue AGENTS.md.

Objetivo: agregar a pedidos la columna canal, NOT NULL, con los valores mostrador, app y delivery.
Los pedidos existentes se rellenan con mostrador.
Método: expandir y contraer. Nada de un UPDATE masivo ni de un ALTER largo en una sola transacción.
Entrega, en pasos numerados:
1. Los pasos de la migración, cada uno con su SQL y qué bloqueo toma la tabla (ACCESS EXCLUSIVE,
   SHARE UPDATE EXCLUSIVE, o ninguno) y por cuánto tiempo.
2. La reversa de cada paso, y en qué paso deja de ser posible.
3. El rellenado por lotes de 10.000 filas, con una pausa entre lotes y la forma de reanudarlo
   si se corta.
4. Qué cambia en la aplicación en cada versión, y en qué orden se despliega.
Restricciones: lock_timeout de 2 segundos en cada ALTER; CHECK con NOT VALID y VALIDATE después;
si hace falta un índice, CREATE INDEX CONCURRENTLY (fuera de una transacción).
Terminado: los pasos probados en una copia con datos realistas, con el tiempo de cada uno, y la
reversa probada también.
Antes de escribir SQL, dame el plan en una lista y espera mi visto bueno.
```

El **índice concurrente** (`CREATE INDEX CONCURRENTLY`) no bloquea las escrituras mientras se construye, tarda más y no puede ir dentro de una transacción; si falla a la mitad, deja un índice inválido que hay que borrar a mano, y el asistente no suele decirlo.

> **Laboratorio interactivo: Migración bajo carga: aplica la misma migración ingenua y la de expandir y contraer mientras corren pedidos y mira cuál bloquea**
>
> Elige el tamaño de la tabla, cuántos pedidos por segundo llegan y el tamaño del lote. Mueve el instante de la línea de tiempo y mira, en cada migración, cuántas peticiones están esperando. Los tiempos usan velocidades de ejemplo (20.000 filas por segundo para actualizar, 200.000 para recorrer): no son una medición, y en tu servidor serán otras; por eso se prueba en una copia. Abajo, el botón corre los pasos seguros en un PostgreSQL de verdad con los 1.800 pedidos de la base.
>
> Modelo: actualizar corre a 20.000 filas por segundo y recorrer, a 200.000 (valores de ejemplo, no una medición: en tu servidor serán otros, y por eso la migración se prueba en una copia). La migración ingenua es la del capítulo: un solo `BEGIN … COMMIT` con `ADD COLUMN`, `UPDATE` y `SET NOT NULL`. La segura usa los seis pasos, con una pausa de 0,5 s entre lotes. «Esperando» cuenta las peticiones que ya llegaron y no pueden avanzar; las aplicaciones suelen cortar una petición a los 30 s.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-lab-2

### Práctica (en la terminal): Pide a un asistente una tabla de reservas, cárgala y compruébala con ocho pruebas

Vas a conseguir la tabla `reservas`, guardarla en `reservas.sql` y pasarla por un script que intenta ocho cosas que un esquema de producción debe resistir. Hay dos caminos: la respuesta de referencia que está más abajo (no necesitas ningún asistente ni cuenta) o, si quieres, pedírsela con el prompt del capítulo a un asistente de IA (algunos chats piden registrarse: es opcional). El script trabaja sobre una copia en memoria de tu `cafeteria.db`, así que no cambia tu base. Necesitas la carpeta `bd` con `cafeteria.db` del capítulo 1.

Guarda este programa como `revisar_reservas.py` en la carpeta `bd`:

```
import sqlite3
import sys

archivo = sys.argv[1] if len(sys.argv) > 1 else "reservas.sql"
origen = sqlite3.connect("cafeteria.db")
db = sqlite3.connect(":memory:")
origen.backup(db)                      # copia en memoria: tu base no cambia
db.execute("PRAGMA foreign_keys = ON")
try:
    db.executescript(open(archivo, encoding="utf-8").read())
except sqlite3.Error as e:
    sys.exit(f"El SQL no se pudo cargar: {e}")

INS = "INSERT INTO reservas (cliente_id, sucursal_id, fecha_hora, personas, estado) VALUES (?, ?, ?, ?, ?)"
pruebas = [
    ("personas = 0", (15, 3, "2026-04-10 13:01", 0, "pendiente")),
    ("estado inventado", (15, 3, "2026-04-10 13:02", 4, "quizás")),
    ("sucursal que no existe", (15, 99, "2026-04-10 13:03", 4, "pendiente")),
    ("cliente que no existe", (999, 3, "2026-04-10 13:04", 4, "pendiente")),
    ("fecha_hora nula", (15, 3, None, 4, "pendiente")),
    ("fecha que no es fecha", (15, 3, "mañana por la tarde", 4, "pendiente")),
]
try:
    db.execute(INS, (15, 3, "2026-04-10 13:00", 4, "pendiente"))   # esta sí es válida
    valida = "aceptada"
except sqlite3.Error as e:
    valida = f"RECHAZADA ({e})"
print(f"reserva válida: {valida}\n")

pasan = 0
for nombre, datos in pruebas + [("reserva duplicada", (15, 3, "2026-04-10 13:00", 4, "pendiente"))]:
    try:
        db.execute(INS, datos)
        print(f"  FALLA   {nombre}: la base la aceptó")
    except sqlite3.Error:
        print(f"  pasa    {nombre}: la base la rechazó")
        pasan += 1

plan = db.execute("EXPLAIN QUERY PLAN SELECT id FROM reservas WHERE sucursal_id = 3 AND "
                  "fecha_hora >= '2026-04-10' AND fecha_hora < '2026-04-11'").fetchall()[0][3]
usa_indice = plan.startswith("SEARCH")
print(f"  {'pasa   ' if usa_indice else 'FALLA  '} la consulta del día usa un índice: {plan}")
pasan += usa_indice
print(f"\n{pasan} de 8 criterios")
```

Ahora el SQL. **Camino sin asistente:** guarda esta respuesta de referencia como `reservas.sql` en la carpeta `bd` (es el esquema de este capítulo, adaptado a SQLite: la clave es `INTEGER PRIMARY KEY` y la fecha lleva su propio `CHECK`):

```
CREATE TABLE reservas (
  id          INTEGER PRIMARY KEY,
  cliente_id  INTEGER NOT NULL REFERENCES clientes (id) ON DELETE RESTRICT,
  sucursal_id INTEGER NOT NULL REFERENCES sucursales (id) ON DELETE RESTRICT,
  fecha_hora  TIMESTAMP NOT NULL CHECK (datetime(fecha_hora) IS NOT NULL),
  personas    INTEGER NOT NULL CHECK (personas BETWEEN 1 AND 12),
  estado      TEXT NOT NULL DEFAULT 'pendiente'
              CHECK (estado IN ('pendiente', 'confirmada', 'cancelada', 'cumplida')),
  creada_en   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE (cliente_id, sucursal_id, fecha_hora)
);
CREATE INDEX reservas_sucursal_id_fecha_hora_idx ON reservas (sucursal_id, fecha_hora);
```

**Camino con asistente (opcional):** pega el «Prompt para el esquema de reservas» de este capítulo y guarda el SQL que devuelva en `reservas.sql` (sin el texto de alrededor). En los dos casos, ejecuta:

```
# Windows (PowerShell)
python revisar_reservas.py reservas.sql

# macOS y Linux
python3 revisar_reservas.py reservas.sql
```

1. Mira qué criterios fallan, si alguno (con la referencia deben pasar los ocho). Para cada uno, busca en tu `reservas.sql` la línea que lo habría evitado.
2. Provoca un fallo a propósito: borra de `reservas.sql` la línea `UNIQUE (…)` (y la coma de la línea anterior) y corre el script otra vez: la reserva duplicada pasa a «FALLA». Con un asistente, pide la corrección con una frase («falta que una reserva no pueda repetirse: agrega un UNIQUE»).
3. Compara con el esquema de la demo de la primera sección: guárdalo como `reservas_demo.sql` y corre `python revisar_reservas.py reservas_demo.sql` (en macOS y Linux, `python3`). Con un asistente, repite con el prompt corto.
4. Cuando pasen las ocho, cárgala de verdad en una copia de tu base, `reservas.db` (así `cafeteria.db` queda intacta; si repites el comando, la copia se rehace desde cero), y cuenta sus filas: debe dar 0, porque todavía no hay reservas.

```
# Windows (PowerShell)
python -c "import shutil, sqlite3; shutil.copy('cafeteria.db', 'reservas.db'); sqlite3.connect('reservas.db').executescript(open('reservas.sql', encoding='utf-8').read())"
python -c "import sqlite3; print(sqlite3.connect('reservas.db').execute('SELECT COUNT(*) FROM reservas').fetchone()[0])"

# macOS y Linux
python3 -c "import shutil, sqlite3; shutil.copy('cafeteria.db', 'reservas.db'); sqlite3.connect('reservas.db').executescript(open('reservas.sql', encoding='utf-8').read())"
python3 -c "import sqlite3; print(sqlite3.connect('reservas.db').execute('SELECT COUNT(*) FROM reservas').fetchone()[0])"
```

**Qué observar:** con el prompt completo, lo esperable es que pasen las ocho pruebas, y si alguna falla, esa línea es la que tienes que volver a pedir: la respuesta de un asistente varía de una vez a otra, y por eso el script comprueba el comportamiento y no el texto. Con el prompt corto, lo habitual es que la base acepte casi todo lo que debería rechazar, en particular la sucursal inexistente (SQLite no aplica las claves foráneas sin `PRAGMA foreign_keys = ON`, y el script lo enciende), y que la consulta del día recorra toda la tabla. Fíjate también en lo que el script no mide: si eligió bien el `ON DELETE`, si los nombres siguen la convención o si el `CHECK` del rango de personas es el que querías. Eso lo revisa una persona.

## Revisar lo generado: la lista de criterios y las pruebas contra una copia con datos realistas

Lo que el asistente genera es un **borrador de un colega rápido que no conoce tu negocio**: se lee con más desconfianza que el código propio, no con menos. La revisión tiene dos partes: una lista de criterios, para no olvidar nada, y una prueba contra datos parecidos a los de producción. Cada criterio tiene su capítulo y su forma de comprobarlo:

| # | Criterio | Cómo se comprueba | Capítulo |
|---|---|---|---|
| 1 | Toda tabla tiene clave primaria | Mirar el `CREATE TABLE` | 2 |
| 2 | Toda relación es una clave foránea con `ON DELETE` decidido | Prueba: insertar un hijo huérfano y borrar un padre | 6 |
| 3 | `NOT NULL` salvo donde `NULL` significa algo | Prueba: insertar con una columna vacía | 2 |
| 4 | Los dominios están en `CHECK` y `UNIQUE`, no solo en la aplicación | Prueba: insertar un valor fuera de rango y un duplicado | 6 |
| 5 | Dinero en `NUMERIC`, instantes en `TIMESTAMP`, nunca texto | Mirar los tipos; probar una fecha inválida | 6 |
| 6 | Sin datos copiados de otra tabla (tercera forma normal) | Preguntar por cada columna: ¿depende solo de la clave? | 8 |
| 7 | Cada clave foránea y cada consulta frecuente tiene índice, y ninguno sobra | `EXPLAIN` antes y después | 9 y 10 |
| 8 | Las consultas usan parámetros y no funciones sobre columnas indexadas | Leer la consulta y su plan | 3 y 10 |
| 9 | La migración es por pasos, con `lock_timeout` y sin `UPDATE` masivo | Leer el orden de los pasos y qué bloqueo toma cada uno | 11 y 12 |
| 10 | Cada paso de la migración tiene reversa probada | Ejecutar la reversa en una copia | 11 |
| 11 | El archivo de instrucciones se siguió (nombres, tipos) | Comparar con `AGENTS.md` | 14 |
| 12 | Las pruebas con datos realistas pasan | La sección siguiente | 14 |

Una buena parte de esta lista se vuelve **automática**: las ocho pruebas del script de la práctica cubren los criterios 2, 3, 4, 5 y 7 (el 1, el 6 y los demás los revisa una persona), y se pueden pedir como parte del «terminado» del prompt. Para las migraciones existen herramientas que leen el SQL y avisan de las operaciones peligrosas (un `UPDATE` masivo, un índice sin `CONCURRENTLY`, un `ALTER` sin `lock_timeout`): `squawk` para PostgreSQL y `strong_migrations` para Rails son dos ejemplos del mercado. Lo que no se automatiza es el criterio 6 y la intención: solo una persona sabe que el 12 es el límite de personas por reserva.

*Diagrama: **El circuito de la revisión.** Un ciclo con cinco cajas: el prompt (con el archivo de instrucciones), el plan y los supuestos que devuelve el asistente, el SQL generado, las pruebas y la lista de criterios sobre una copia con datos realistas y, a la derecha, la decisión de aprobar o volver a pedir. Una flecha de «falló un criterio» vuelve del paso de pruebas al prompt, con la frase de corrección. Solo lo que pasa por todas las cajas llega a producción.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/14-prompts-bases-de-datos-produccion.html#14-diagrama-5))

La segunda parte es la **copia con datos realistas**. Una migración que funciona con diez filas dice poco: el optimizador elige otros planes con más datos (capítulo 10), un `UPDATE` de un millón de filas se comporta distinto, y una restricción nueva puede chocar con datos viejos que nadie recordaba. La copia se hace así: se **restaura una copia de seguridad reciente** en un servidor de pruebas (el mismo motor y la misma versión que producción; las copias y su recuperación son el [capítulo 11](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html)); se **enmascaran los datos personales** (los correos y teléfonos se reemplazan por valores falsos con la misma forma, porque una copia con datos reales de clientes es un riesgo: la protección de datos personales está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html), y el borrado y la retención, en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html)); y se comprueba que la copia tenga **volumen y forma parecidos**: el mismo orden de magnitud de filas y distribuciones parecidas (que no todos los pedidos sean de una misma sucursal, por ejemplo), porque el plan depende de las estadísticas. Sobre esa copia se ejecuta la migración **con su cronómetro**, se corre `EXPLAIN ANALYZE` de las consultas nuevas y, si se puede, se aplica una carga parecida a la real mientras corre la migración (PostgreSQL trae `pgbench`, una herramienta pública de carga). Lo que se aprende es cuánto tarda cada paso y qué bloquea.

> **Un caso real.** Herramientas públicas de migración segura, como `strong_migrations` para Rails, coinciden en las mismas prohibiciones: no crear un índice sin `CONCURRENTLY`, no cambiar el tipo de una columna con un `ALTER` directo, no renombrar una columna que el código viejo todavía usa. Cada regla nació de una migración que congeló una tabla en horas de máxima venta. Un archivo de instrucciones que las repita le ahorra al asistente aprenderlas del modo difícil.

> **En la práctica.** Tres hábitos al usar un asistente en una base de producción. **Uno**: el archivo de instrucciones vive en el repositorio y se mejora cada vez que una revisión encuentra algo que faltaba; cada «se me olvidó pedirlo» es una línea nueva. **Dos**: ninguna migración se aprueba sin su reversa probada y su tiempo medido en una copia. **Tres**: el asistente propone y tú decides; los supuestos, el `ON DELETE`, el límite de personas y el orden de los pasos son decisiones del negocio.

## La idea clave

Las restricciones, los índices y la reversa de una migración **se piden por escrito y se comprueban**; el asistente no los supone. Lo que no se pide se queda en el camino feliz: un esquema que acepta cero personas, una consulta que recorre la tabla y una migración que congela las cajas. El archivo de instrucciones de la base fija una vez las convenciones (nombres, tipos, `NOT NULL`, claves foráneas, índices); un prompt por pieza pide el esquema con sus supuestos, las consultas con su `EXPLAIN` y las migraciones con **expandir y contraer**: columna nullable, aplicación que escribe, restricción de valores `NOT VALID`, relleno por lotes, validación y recién entonces `NOT NULL`, cada paso con su reversa. Y una lista de criterios, más las pruebas contra una copia con datos realistas, decide si lo generado llega a producción. Mientras más difícil es deshacer un error, más se pide y más se comprueba.

## Pruébate

### Pruébate

- **¿Por qué el esquema generado con un prompt corto acepta «mañana por la tarde» como fecha?**
  Respuesta: Porque nadie pidió el tipo: sin esa instrucción el asistente lo declara como texto, y SQLite, que no valida el tipo de la columna, acepta cualquier valor. Hay que pedir `TIMESTAMP` y, en SQLite, un `CHECK` que compruebe que `datetime(fecha_hora)` no es nulo.
- **¿Por qué un `UPDATE` de un millón de filas dentro de la misma transacción que un `ALTER TABLE` congela la tabla?**
  Respuesta: Porque el `ALTER` toma un bloqueo exclusivo sobre la tabla y lo conserva hasta el `COMMIT`; mientras el `UPDATE` corre, nadie puede leer ni escribir en ella.
- **¿Qué hacen `NOT VALID` y `VALIDATE CONSTRAINT`, y por qué se usan juntos?**
  Respuesta: `NOT VALID` agrega la restricción con un bloqueo breve, la aplica a todo `INSERT` y `UPDATE` desde ese momento y no revisa las filas viejas. `VALIDATE` las revisa después con un bloqueo que permite lecturas y escrituras. Juntos permiten agregar una restricción a una tabla grande sin congelarla.
- **¿Para qué sirve `lock_timeout` en una migración, aunque el `ALTER` sea instantáneo?**
  Respuesta: Porque el `ALTER` necesita el bloqueo exclusivo un momento, y si una transacción larga tiene la tabla, espera; las consultas nuevas hacen cola detrás de él. Con `lock_timeout` el `ALTER` se rinde y la cola se libera; se reintenta más tarde.
- **Un asistente crea un segundo índice sobre `cliente_id` en `reservas`, que ya tiene `UNIQUE (cliente_id, sucursal_id, fecha_hora)`. ¿Qué problema hay?**
  Respuesta: El índice del `UNIQUE` ya empieza por `cliente_id` y sirve para buscar por cliente, así que el segundo no aporta nada y encarece cada inserción. Hay que pedirle que justifique cada índice con la consulta que lo usa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué niveles de bloqueo tiene PostgreSQL (`ACCESS SHARE`, `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `ACCESS EXCLUSIVE`…) y cuáles son incompatibles entre sí?
   Pista: busca «PostgreSQL explicit locking table-level lock modes conflict».
2. ¿Qué es `pg_repack` y cuándo se usa en lugar de un `VACUUM FULL` para recuperar el espacio que deja un `UPDATE` masivo?
   Pista: busca «pg_repack bloat VACUUM FULL lock».
3. ¿Cómo hacen herramientas como `gh-ost` o `pt-online-schema-change` un cambio de esquema en MySQL sin bloquear la tabla?
   Pista: busca «gh-ost online schema change triggers binlog».
4. ¿Qué diferencia hay entre un `CHECK` y un tipo `ENUM` o un dominio (`CREATE DOMAIN`) para restringir los estados de una reserva, y qué cuesta cambiar cada uno después?
   Pista: busca «PostgreSQL enum vs check constraint migration».
5. ¿Qué es una prueba de contrato de esquema, y cómo se comprueba en un pipeline de integración continua que una migración nueva no rompe a la versión anterior de la aplicación?
   Pista: busca «schema migration CI backward compatible expand contract».

## Para saber más

### Para saber más

- [PostgreSQL: bloqueos explícitos](https://www.postgresql.org/docs/current/explicit-locking.html) · qué bloqueo toma cada comando y con cuáles choca, en inglés
- [PostgreSQL: ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html) · NOT VALID, VALIDATE CONSTRAINT y el detalle de qué reescribe cada cambio, en inglés
- [strong_migrations](https://github.com/ankane/strong_migrations) · el catálogo de migraciones peligrosas y su alternativa segura, con ejemplos, en inglés
- [squawk](https://squawkhq.com/) · un linter (programa que lee el SQL y avisa de malas prácticas sin ejecutarlo) para migraciones de PostgreSQL, en inglés
- [Martin Fowler: ParallelChange](https://martinfowler.com/bliki/ParallelChange.html) · el patrón «expandir, migrar, contraer» explicado por quien lo nombró, en inglés
