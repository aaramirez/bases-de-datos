---
titulo: "Concurrencia y niveles de aislamiento"
curso: "Bases de datos"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Concurrencia y niveles de aislamiento

*En la cafetería de Mirador queda un solo Pastel de zanahoria y dos cajeros lo venden a la vez. Cada uno mira el inventario, ve uno y lo vende; la base queda con 0 y se entregaron dos. Este capítulo explica por qué ocurre, qué otras anomalías existen, qué significa que un horario sea serializable, cómo lo logran los bloqueos y las versiones múltiples, qué hace de verdad cada nivel de aislamiento en cada motor y cuál es la herramienta correcta para evitar el problema del último pastel.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html.

El material de Computación está en proceso de curado: puede tener errores.

## Dos cajeros venden el último pastel: el problema de la concurrencia

En Café Ejemplo Mirador (sucursal 3) el inventario dice que quedan `existencias = 1` del Pastel de zanahoria. Ignacio Peña, el cajero, y Alicia Bravo, la barista, atienden a dos clientes distintos casi al mismo tiempo. Cada uno ejecuta la misma lógica, que se ve razonable:

```
SELECT existencias FROM inventario WHERE sucursal_id = 3 AND producto_id = 14;   -- ve 1: hay pastel
-- la aplicación calcula 1 - 1 = 0 y entrega el pastel
UPDATE inventario SET existencias = 0 WHERE sucursal_id = 3 AND producto_id = 14;
```

Si las dos lecturas ocurren antes de que alguna de las dos escrituras se confirme, las dos ven un pastel, las dos lo venden y las dos escriben 0. El resultado: dos pasteles entregados, uno solo descontado y ningún error en ninguna parte. Ninguna de las dos transacciones, mirada por separado, tiene fallas; el problema está en cómo se **intercalan**.

> **Imagínalo así.** Es el mismo problema de dos cajeros que depositan en una misma cuenta del [capítulo de sincronización de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html), pero con un archivo de datos en lugar de una variable en memoria: **leer, decidir, escribir** son tres pasos, y si otro entra en medio, la decisión se tomó con un dato que ya no era cierto. La diferencia es que aquí quien arbitra no es un programador con cerrojos, sino el motor, y se le pide solo con elegir un nivel de aislamiento o con escribir la sentencia correcta.

La **concurrencia** (*concurrency*) es que varias transacciones se ejecuten a la vez sobre los mismos datos. No se puede evitar: una cadena de cafeterías tiene docenas de cajas conectadas, y una base que atendiera de a una transacción por vez se volvería el cuello de botella de toda la empresa. El **aislamiento** (*isolation*), la «I» de ACID del [capítulo anterior](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html), es la promesa de que, aunque se ejecuten a la vez, cada transacción se comportará como si estuviera sola. Pero cumplir esa promesa del todo cuesta rendimiento, y por eso casi todos los motores ofrecen varios **niveles** (*isolation levels*) con garantías distintas y precios distintos. De ahí sale la pregunta central del capítulo: *¿qué le deja pasar cada nivel, y cómo lo logra?*

*Diagrama: **La actualización perdida: dos cajeros y un solo pastel.** Tres participantes: Ignacio, la fila de inventario con `existencias = 1` y Alicia. ① Ignacio lee y ve 1. ② Alicia lee y también ve 1. ③ Ignacio escribe 0 y confirma. ④ Alicia escribe 0, un valor calculado con su lectura ya vieja, y confirma. Resultado: dos pasteles vendidos y un solo descuento, porque el segundo `UPDATE` pisó el primero.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-1))

## Anomalías: lectura sucia, lectura no repetible, fantasmas, actualización perdida y sesgo de escritura

Una **anomalía** (*anomaly*) es un resultado que no podría ocurrir si las transacciones se ejecutaran de una en una. El estándar de SQL define las tres primeras, y la investigación posterior (sobre todo el artículo de Hal Berenson y colegas, de 1995) agregó las otras. Cada una tiene su ejemplo en Café Ejemplo.

**Lectura sucia** (*dirty read*): una transacción lee un cambio que otra todavía no confirmó y que quizá nunca se confirme. La transferencia de Simón resta 100 puntos y, antes de confirmar, la analista lee los puntos de Simón y ve 254; luego la transferencia se cancela con `ROLLBACK` y los puntos vuelven a 354. La analista trabajó con un valor que nunca existió.

**Lectura no repetible** (*non-repeatable read*): una transacción lee la misma fila dos veces y obtiene valores distintos porque otra confirmó un cambio entre las dos lecturas. La analista consulta el precio del Capuchino (2,75), y mientras prepara su informe alguien lo sube a 3,00 y confirma; la segunda lectura da 3,00 en la misma transacción.

**Fantasma** (*phantom read*): una transacción repite una consulta con un criterio y obtiene **filas nuevas** que antes no estaban. Cuenta los clientes del barrio Mirador (7), alguien da de alta uno nuevo, y la segunda cuenta da 8. Las filas que ya estaban no cambiaron; apareció una que cumple el mismo criterio.

**Actualización perdida** (*lost update*): dos transacciones leen el mismo valor, cada una calcula uno nuevo a partir de él y la segunda escritura pisa a la primera. Es el pastel.

**Sesgo de escritura** (*write skew*): dos transacciones leen un mismo conjunto de filas, deciden con lo que leyeron y escriben **filas distintas**, de modo que ninguna pisa a la otra, pero entre las dos violan una regla. En Mirador debe haber siempre al menos una persona en turno. Ignacio y Alicia piden salir a la vez; cada uno cuenta cuántos hay en turno, ve 2 y se da de baja. Quedan 0. No hubo escritura sobre la misma fila, así que ningún mecanismo basado en choques de escritura lo detecta.

> **Laboratorio interactivo: Dos sesiones lado a lado: ejecuta paso a paso dos transacciones en cada nivel de aislamiento y mira qué anomalía aparece**
>
> Elige un escenario y deja el nivel en READ COMMITTED; pulsa «Siguiente del orden sugerido» y mira cómo B lee un valor y luego otro. Cambia el nivel a REPEATABLE READ y repite: la lectura no repetible y el fantasma desaparecen, y la actualización perdida se convierte en un error. El sesgo de escritura solo desaparece en SERIALIZABLE. Para ver una lectura sucia, elige «Con lectura sucia real» y READ UNCOMMITTED. Vuelve aquí cuando llegues a las secciones 7 y 8: los escenarios «Arreglo» muestran cómo se evita el pastel perdido.
>
> Simulador en JavaScript con versiones múltiples (MVCC) que sigue el comportamiento de PostgreSQL: cada sesión tiene su instantánea (en READ COMMITTED, una por sentencia; en los otros dos niveles, una desde su primera sentencia), un UPDATE sobre una fila que otra transacción está cambiando espera, y SERIALIZABLE detecta dependencias de lectura y escritura como el SSI de PostgreSQL, de forma simplificada. Tras un error, la aplicación hace ROLLBACK y la sesión termina; reintentar sería una transacción nueva. Los nombres de las dos sesiones son los empleados de Mirador en `cafeteria.sql`.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-lab-1

Conviene retener la forma común de las cinco: son siempre **una lectura que se usa después de que dejó de ser cierta**, o una escritura calculada con ella. Los niveles de aislamiento son, en el fondo, una lista de cuáles de estas lecturas viejas permite el motor.

## Serializabilidad y el grafo de precedencia

Para decir con precisión qué es «portarse como si estuvieran solas», se usa la idea de **horario** (*schedule*): el orden en que se intercalan las operaciones de varias transacciones. Escribimos $R_i(X)$ para «la transacción $T_i$ lee el dato $X$» y $W_i(X)$ para «escribe $X$». El horario de los dos cajeros es $R_1(X)\, R_2(X)\, W_1(X)\, W_2(X)$, con $X$ las existencias del pastel. Un horario es **serial** si ejecuta cada transacción entera antes de la siguiente, como $R_1(X)\, W_1(X)\, R_2(X)\, W_2(X)$. Los horarios seriales son correctos por construcción, y en este caso el segundo cajero leería 0 y diría «no hay pastel». La meta es dejar que las operaciones se intercalen (por rendimiento) pero con un resultado **equivalente a algún orden serial**.

**Definición 12.1** (operaciones en conflicto y serializabilidad por conflictos). Un **horario** es un orden total de las operaciones de varias transacciones que respeta el orden interno de cada una. Dos operaciones están **en conflicto** (*conflict*) si pertenecen a transacciones distintas, tocan el mismo dato y al menos una es una escritura: lectura-escritura, escritura-lectura o escritura-escritura. Dos horarios son **equivalentes en conflictos** si ordenan igual todos los pares de operaciones en conflicto. Un horario es **serializable por conflictos** (*conflict serializable*) si es equivalente en conflictos a algún horario serial.

La razón de fondo es que dos lecturas del mismo dato conmutan (da igual cuál va primero), y dos operaciones sobre datos distintos también; solo el orden de las que están en conflicto puede cambiar el resultado. Se pueden reordenar las demás sin cambiar nada. Hay una definición más amplia, la **serializabilidad de vista** (*view serializability*), pero decidirla es un problema NP-completo (*NP-complete*: sin algoritmo rápido conocido; Papadimitriou, 1979), y por eso los motores usan la de conflictos.

La herramienta para decidirlo es el **grafo de precedencia** (*precedence graph*, o *serialization graph*): un nodo por transacción y una flecha $T_i \to T_j$ cuando una operación de $T_i$ está en conflicto con una posterior de $T_j$, es decir, cuando $T_i$ tiene que ir antes que $T_j$ para dar el mismo resultado.

**Teorema 12.2** (criterio del grafo de precedencia). Un horario es serializable por conflictos si y solo si su grafo de precedencia no tiene ciclos. En ese caso, cualquier orden topológico del grafo es un orden serial equivalente.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#c12-precedencia).** Si hay un orden serial equivalente, en él cada flecha $T_i \to T_j$ obliga a que $T_i$ vaya antes que $T_j$, y un ciclo exigiría que alguna transacción fuera antes que ella misma: no hay ciclos. Recíprocamente, si no hay ciclos, existe un orden topológico $T_{k_1}, T_{k_2}, \dots$; el horario serial que ejecuta las transacciones en ese orden pone cada par en conflicto en el mismo orden que el horario original, porque toda flecha va de una transacción anterior a una posterior. $\blacksquare$

∎

Con el pastel: $R_1(X)$ antes de $W_2(X)$ da $T_1 \to T_2$, y $R_2(X)$ antes de $W_1(X)$ da $T_2 \to T_1$. Hay un ciclo, el horario no es serializable, y eso es exactamente lo que se siente como «la venta se perdió». En el horario serial de cada uno por su cuenta, solo hay $T_1 \to T_2$.

*Diagrama: **El grafo de precedencia: un ciclo es un horario no serializable.** A la izquierda, el horario intercalado $R_1(X)\,R_2(X)\,W_1(X)\,W_2(X)$ de los dos cajeros: $R_1(X)$ antes de $W_2(X)$ da la flecha $T_1 \to T_2$, y $R_2(X)$ antes de $W_1(X)$ da $T_2 \to T_1$. Las dos forman un ciclo y no existe un orden serial equivalente. A la derecha, el mismo conjunto de operaciones ejecutado entero un cajero tras otro: una sola flecha $T_1 \to T_2$, sin ciclo, equivalente al orden serial $T_1, T_2$.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-3))

> **Laboratorio interactivo: Grafo de precedencia: arma un horario de operaciones y mira si tiene ciclo, es decir, si no es serializable**
>
> Carga el horario «Actualización perdida» y mira cómo cada par en conflicto traza una flecha y cómo dos flechas opuestas forman un ciclo. Carga «Intercalado pero serializable» (sin conflictos) y «Uno entero y luego el otro». Después elige «En blanco» y agrega operaciones una a una: intenta construir un horario con tres transacciones que se intercalan y siguen siendo serializables, y otro donde la tercera transacción cierra un ciclo.
>
> Dos operaciones de transacciones distintas están en conflicto si tocan el mismo dato y al menos una es una escritura (lectura-escritura, escritura-lectura o escritura-escritura). Cada conflicto traza una flecha de la transacción que operó primero a la que operó después. Si el grafo no tiene ciclos, el horario es equivalente a uno serial, y se muestra uno de esos órdenes. Si tiene un ciclo, ninguna ordenación en serie da el mismo resultado.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-lab-2

Probar la serializabilidad de un horario ya ocurrido es fácil con el grafo. Lo difícil es **garantizarla** con horarios que todavía no ocurrieron, sin conocer qué harán las transacciones, y para eso hay dos grandes familias de técnicas: bloquear (siguiente sección) y versionar (la que sigue).

## Bloqueo en dos fases (2PL), bloqueos compartidos y exclusivos, e interbloqueos

La idea más directa es que, antes de tocar un dato, la transacción pida permiso y retenga el dato hasta terminar. Un **bloqueo** (*lock*) es ese permiso. Hay dos clases principales: el **compartido** (*shared*, S), que se pide para leer y permite que otros también lean, y el **exclusivo** (*exclusive*, X), que se pide para escribir y no admite a nadie más. Dos transacciones pueden leer a la vez; si una escribe, las demás esperan.

El **bloqueo en dos fases** (*two-phase locking*, 2PL) agrega una única regla de orden: **una vez que una transacción suelta un bloqueo, no puede tomar ningún otro**. Su vida tiene así dos fases: una **de crecimiento** (*growing*), en la que solo toma bloqueos, y una **de liberación** (*shrinking*), en la que solo los suelta. Casi todos los motores que bloquean usan la variante **estricta** (*strict 2PL*), que retiene los bloqueos exclusivos hasta el `COMMIT` o el `ROLLBACK`: así nadie lee un valor sin confirmar, que es la lectura sucia.

**Teorema 12.3** (el bloqueo en dos fases garantiza serializabilidad (Eswaran, Gray, Lorie y Traiger, 1976)). Si todas las transacciones de un horario obedecen el bloqueo en dos fases, el horario es serializable por conflictos.

**Demostración · [Teorema 12.3](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#c12-2pl).** Sea $L_i$ el instante en que $T_i$ toma su último bloqueo (su punto de bloqueo máximo). Si hay una flecha $T_i \to T_j$, existe un dato en el que $T_i$ operó primero y $T_j$ después, con una de las dos operaciones al menos de escritura: sus bloqueos son incompatibles, así que $T_i$ lo soltó antes de que $T_j$ lo tomara. Por la regla de las dos fases, $T_i$ ya había tomado todos sus bloqueos al soltarlo, de modo que $L_i$ es anterior a la toma de $T_j$, que es anterior a $L_j$. Luego $L_i < L_j$ en cada flecha, no hay ciclos, y se aplica el criterio del grafo. $\blacksquare$

∎

*Diagrama: **El bloqueo en dos fases, la compatibilidad y un interbloqueo.** Arriba a la izquierda, los bloqueos que tiene una transacción a lo largo del tiempo: crecen hasta un punto máximo y después solo se sueltan (en el 2PL estricto, todos de golpe en el `COMMIT`). Arriba a la derecha, la matriz de compatibilidad: solo compartido con compartido es compatible. Abajo, dos transferencias en sentido contrario: $T_1$ pasa de Simón a Cecilia y $T_2$ de Cecilia a Simón; cada una tiene la fila de uno y espera la del otro, y el grafo de espera tiene un ciclo.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-4))

| La que ya lo tiene \ La que lo pide | Compartido (S) | Exclusivo (X) |
|---|---|---|
| **Compartido (S)** | se concede | espera |
| **Exclusivo (X)** | espera | espera |

El costo del 2PL es doble. Primero, **los lectores bloquean a los escritores y viceversa**: la analista que recorre todas las ventas del trimestre mantiene bloqueos compartidos que dejan esperando a las cajas que quieren escribir. Segundo, aparecen los **interbloqueos** (*deadlocks*). La transferencia de Simón a Cecilia bloquea primero la fila de Simón y luego la de Cecilia; la transferencia inversa bloquea primero la de Cecilia y luego la de Simón. Si ocurren a la vez, cada una tiene la fila que la otra necesita y ninguna avanza. Los interbloqueos en general están en el [capítulo de interbloqueos de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html); aquí, lo propio de las bases de datos.

Un motor de bases de datos casi nunca los previene: los **detecta**. Mantiene un **grafo de espera** (*wait-for graph*) con una flecha $T_i \to T_j$ cuando $T_i$ espera un bloqueo que tiene $T_j$, y busca ciclos. PostgreSQL lo revisa solo cuando una espera dura más de `deadlock_timeout` (1 segundo por omisión) y, si encuentra un ciclo, **aborta a una de las transacciones** con `ERROR: deadlock detected` (código `40P01`); la otra continúa. La aplicación debe estar preparada para reintentar la abortada. Y se previenen casi siempre con una convención: **tomar los bloqueos en el mismo orden**, por ejemplo siempre actualizar primero el cliente de menor `id`, con lo cual las dos transferencias del ejemplo bloquearían primero la fila de Simón (id 2) y no podrían formar el ciclo.

Los bloqueos tienen además **granularidad** (*granularity*, el tamaño de lo que se bloquea): de fila, de página, de tabla. Más fino significa más concurrencia y más memoria de gestión; los motores toman bloqueos de fila para lo habitual y de tabla para operaciones como `ALTER TABLE`. Y quedan los fantasmas: un bloqueo sobre filas existentes no protege contra filas que todavía no existen, y por eso los motores con bloqueos usan **bloqueos de rango sobre el índice** (*next-key locks* en InnoDB, que los toma ya en su nivel por omisión, REPEATABLE READ, y no solo en SERIALIZABLE; bloqueos de rango en el SERIALIZABLE de SQL Server), con el índice del [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html).

## MVCC: cada transacción ve su propia versión

Los bloqueos sacrifican la lectura. El **control de concurrencia multiversión** (*multi-version concurrency control*, MVCC) hace lo contrario: **en lugar de pisar el dato, guarda una versión nueva, y deja que cada transacción lea la versión que le corresponde**. La idea la formuló David Reed en su tesis de 1978 y hoy la usan PostgreSQL, Oracle, MySQL con InnoDB, y SQL Server en sus modos de instantánea. La regla que resume su atractivo: **los lectores no bloquean a los escritores, y los escritores no bloquean a los lectores.**

> **Imagínalo así.** Piensa en un archivo de planos en lugar de un pizarrón. Con un pizarrón, quien escribe borra lo anterior y quien estaba mirando ve cómo cambia en medio de su lectura; para evitarlo hay que impedir que lean mientras alguien escribe. Con planos, cada cambio es una hoja nueva con su sello de fecha y el autor; las hojas viejas no se tiran, y cada lector recibe, al empezar, el juego de hojas que estaba vigente en ese instante. Lo que se publique después no le llega a su mesa.

En PostgreSQL esto se ve a simple vista. Cada versión de una fila (*tuple*) lleva dos campos ocultos: `xmin`, el número de la transacción que la creó, y `xmax`, el de la que la reemplazó o borró (0 si sigue vigente). Un `UPDATE` no modifica la versión: **crea una nueva** con su propio `xmin` y marca en la vieja su `xmax`. Un `DELETE` solo pone el `xmax`. Cada versión tiene también su posición física, `ctid`.

Cada transacción trabaja con una **instantánea** (*snapshot*): la lista de las transacciones que estaban en curso cuando se tomó, más el límite de las que ya existían. Una versión es **visible** para una transacción si la transacción que la creó (`xmin`) **había confirmado antes de su instantánea**, y la que la reemplazó (`xmax`), si existe, no. Ese es todo el mecanismo: las versiones de transacciones activas, abortadas o posteriores a la instantánea no se ven. El registro de cuáles transacciones confirmaron lo lleva PostgreSQL aparte, en `pg_xact`.

*Diagrama: **MVCC con el precio del Capuchino.** La fila tiene dos versiones: la versión 1 (`xmin` = 148, `xmax` = 150, precio 2,75) y la versión 2 (`xmin` = 150, `xmax` = 0, precio 3,00); la transacción 150 hizo el `UPDATE` y confirmó. El lector $T_1$ tomó su instantánea cuando 150 aún estaba activa, así que ve la versión 1; el lector $T_2$ la tomó después y ve la versión 2. Abajo, las consecuencias: nadie bloquea a nadie por leer, la versión 1 es basura pero $T_1$ todavía puede verla, y `VACUUM` la elimina cuando ya ninguna transacción abierta puede verla.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-5))

Hay un precio: las versiones viejas se acumulan. El proceso de limpieza, `VACUUM` (que PostgreSQL lanza solo, como *autovacuum*), elimina las que **ninguna transacción abierta puede ver**. Por eso una transacción que se deja abierta durante horas retiene todas las versiones que pudo haber visto y la tabla crece sin remedio: es la razón por la que las transacciones deben ser cortas. Oracle y MySQL (InnoDB) dejan en la tabla solo la versión nueva y guardan los valores viejos en un **registro de deshacer** (*undo log*), que se consulta para reconstruir lo que ve una lectura antigua.

La instantánea se toma en momentos distintos según el nivel. En **READ COMMITTED**, **cada sentencia** toma la suya: dentro de una transacción, dos SELECT pueden ver mundos distintos. En **REPEATABLE READ** y **SERIALIZABLE**, la instantánea se toma **una vez**, con la primera sentencia de la transacción (no con el `BEGIN`), y todas las lecturas la usan.

> **Laboratorio interactivo: MVCC por dentro: mira las versiones de una fila y cuál ve cada transacción según su instantánea**
>
> Empieza T1 y T2 con READ COMMITTED; en T2 haz un UPDATE y confirma, y luego un SELECT en T1: la columna «la ve T1» pasa de la versión 1 a la 2. Repite todo con REPEATABLE READ (haz un SELECT en T1 antes del UPDATE): T1 sigue viendo la versión vieja. Pulsa VACUUM con T1 todavía abierta y mira que no puede limpiar nada. Prueba también que dos UPDATE a la vez hacen esperar a uno, y en REPEATABLE READ le dan un error. Más abajo, la misma idea en PostgreSQL de verdad.
>
> La fila es el precio del Capuchino (2,75 USD). Cada `UPDATE precio = precio + 0,25` no cambia la fila: crea una versión nueva y marca la vieja. Empieza dos transacciones, cambia el precio en una y lee desde la otra, en cada nivel.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-lab-3

### Práctica (en la terminal): Dos conexiones a la misma base: una lee con su instantánea mientras la otra cambia el precio

Vas a abrir **dos conexiones** a `cafeteria.db` desde un mismo programa de Python, con SQLite en modo WAL (*write-ahead log*, el diario de escritura anticipada de la sección de recuperación del capítulo anterior), en el que un lector ve una instantánea estable aunque otra conexión escriba y confirme. Usa la carpeta `bd` con tu `cafeteria.db`. El programa empieza copiándola a `copia.db` (desechable) y trabaja ahí: `cafeteria.db` no se toca y puedes repetirla. Guarda este programa como `dos_conexiones.py`.

```
import os
import shutil
import sqlite3

# copia desechable: cada corrida parte de cafeteria.db
for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
    if os.path.exists(f):
        os.remove(f)
shutil.copyfile('cafeteria.db', 'copia.db')

a = sqlite3.connect('copia.db', isolation_level=None)
b = sqlite3.connect('copia.db', isolation_level=None, timeout=0.2)
a.execute('PRAGMA journal_mode = WAL')

def precio(con):
    return float(con.execute('SELECT precio FROM productos WHERE id = 3').fetchone()[0])

a.execute('BEGIN')
print('A lee el precio:', precio(a))
b.execute('UPDATE productos SET precio = 3.00 WHERE id = 3')
print('B cambia el precio a 3.00 y confirma')
print('A lee otra vez, en la misma transacción:', precio(a))
try:
    a.execute('UPDATE productos SET precio = 3.25 WHERE id = 3')
except sqlite3.OperationalError as e:
    print('A intenta escribir y recibe:', e)
a.execute('ROLLBACK')
print('A, ya sin transacción:', precio(a))
```

```
# Windows (PowerShell)
python dos_conexiones.py

# macOS y Linux
python3 dos_conexiones.py
```

**Qué observar:** que A lee 2.75 las dos veces aunque B ya confirmó 3.00: la transacción de A trabaja con su instantánea. Que cuando A, con una instantánea vieja, intenta escribir sobre la fila que B cambió, SQLite la rechaza con `database is locked` (en este caso es un error de serialización, parecido al `40001` de PostgreSQL): A no puede pisar un cambio que no vio. Y que al terminar la transacción, A ve 3.0. SQLite admite un solo escritor a la vez; PostgreSQL admite muchos escritores y los hace esperar fila por fila.

## Aislamiento de instantánea y el aislamiento serializable de instantánea (SSI)

Si cada transacción lee de su instantánea y escribe versiones nuevas, queda un caso por resolver: dos transacciones que **escriben la misma fila**. El **aislamiento de instantánea** (*snapshot isolation*, SI), formalizado por Berenson y colegas en 1995, lo resuelve con la regla de **«el primero que actualiza gana»**: la segunda transacción espera a que la primera termine; si confirmó, la segunda aborta con un error de serialización (el `40001` de PostgreSQL), y si la primera abortó, la segunda continúa. Así se evitan las actualizaciones perdidas: es el error que vio el segundo cajero en el laboratorio con REPEATABLE READ. PostgreSQL ofrece SI como su nivel REPEATABLE READ.

El SI es muy atractivo: lecturas que nunca esperan, sin lecturas sucias, no repetibles ni fantasmas. Pero **no es serializable**: deja pasar el sesgo de escritura. En el ejemplo de las dos personas que piden salir del turno, ninguna escribe la fila de la otra, así que no hay choque: cada una vio una instantánea donde la otra seguía en turno. Es la anomalía que Berenson y colegas identificaron, y que Oracle, con un SERIALIZABLE que en realidad es SI, dejó abierta durante décadas.

La solución se publicó en 2008: el **aislamiento serializable de instantánea** (*serializable snapshot isolation*, SSI), de Michael Cahill, Uwe Röhm y Alan Fekete, que PostgreSQL implementó desde la versión 9.1 (2011) y describieron Dan Ports y Kevin Grittner en 2012. Se queda con el SI y le agrega **vigilancia**. Observa que el sesgo de escritura es un ciclo del grafo de precedencia con un tipo especial de flecha: la **dependencia de lectura-escritura** (*rw-antidependency*), que dice «yo leí algo que tú después escribiste». En el sesgo, $T_1$ leyó las filas de turno que $T_2$ escribió, y $T_2$ leyó las que $T_1$ escribió: dos flechas rw en sentidos opuestos. Cahill y colegas demostraron que en todo ciclo producido por SI hay una **estructura peligrosa** (*dangerous structure*): dos flechas rw consecutivas entre transacciones concurrentes. El motor anota qué lee cada transacción serializable (sin bloquear a nadie) y, cuando una está por confirmar y completaría esa estructura, **la aborta** con el mismo `40001`.

*Diagrama: **SSI: el motor vigila las dependencias de lectura-escritura.** $T_1$ (Ignacio) y $T_2$ (Alicia) leen cuántas personas hay en turno (2) y cada una escribe su propia fila. Dos flechas rw opuestas las unen: $T_1$ leyó lo que $T_2$ escribió, y $T_2$ leyó lo que $T_1$ escribió. Con aislamiento de instantánea ambas confirman y no queda nadie en turno; con SERIALIZABLE (SSI) el motor detecta el ciclo de dos flechas y aborta a la segunda que intenta confirmar, que reintenta y ve ya una sola persona en turno.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-6))

El precio de SSI es que **a veces aborta de más** (falsos positivos: la estructura peligrosa es una condición necesaria, no suficiente) y que **la aplicación debe reintentar**. Toda aplicación que use SERIALIZABLE, y en general las que usan REPEATABLE READ, necesita un ciclo de reintentos alrededor de cada transacción:

```
import psycopg

def con_reintentos(conn, trabajo, intentos=5):
    for n in range(intentos):
        try:
            with conn.transaction():
                return trabajo(conn)
        except psycopg.errors.SerializationFailure:   # SQLSTATE 40001
            if n == intentos - 1:
                raise                                  # tras varios fracasos, avisar
```

En el sesgo de escritura, al reintentar, la transacción abortada leerá ya una sola persona en turno y no se dará de baja: la regla se conserva. Para las bases con un solo servidor, esta es la receta más simple: **elige SERIALIZABLE y reintenta**; la corrección queda en el motor y no en la disciplina de cada programador.

## Los niveles de SQL y lo que hace de verdad cada motor

El estándar SQL define cuatro niveles por las anomalías que prohíbe, solo con las tres primeras de la lista:

| Nivel (estándar) | Lectura sucia | No repetible | Fantasma |
|---|---|---|---|
| READ UNCOMMITTED | posible | posible | posible |
| READ COMMITTED | no | posible | posible |
| REPEATABLE READ | no | no | posible |
| SERIALIZABLE | no | no | no |

Se elige con `BEGIN ISOLATION LEVEL REPEATABLE READ;` (o `SET TRANSACTION ISOLATION LEVEL …`). El problema, que Berenson y colegas dejaron por escrito en su crítica de 1995, es que **el estándar es ambiguo y está incompleto**: no menciona la actualización perdida ni el sesgo de escritura, y no cuenta el aislamiento de instantánea, que no encaja en ninguna fila. Por eso el nombre de un nivel dice poco de lo que un motor garantiza; hay que mirar el motor.

*Diagrama: **Qué deja pasar cada nivel en PostgreSQL.** Una matriz de cinco anomalías por cuatro niveles. La lectura sucia no ocurre en ninguno. La lectura no repetible y el fantasma pueden ocurrir en READ UNCOMMITTED y READ COMMITTED y no en REPEATABLE READ ni SERIALIZABLE. La actualización perdida (con el valor calculado en la aplicación) puede ocurrir en los dos primeros y da error `40001` en los dos últimos. El sesgo de escritura puede ocurrir hasta REPEATABLE READ y solo SERIALIZABLE lo impide, con `40001`. En PostgreSQL, READ UNCOMMITTED se comporta como READ COMMITTED.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html#12-diagrama-2))

| Motor | Nivel por omisión | Cómo lo hace | Lo que conviene saber |
|---|---|---|---|
| **PostgreSQL** | READ COMMITTED | MVCC; REPEATABLE READ es aislamiento de instantánea; SERIALIZABLE es SSI | READ UNCOMMITTED equivale a READ COMMITTED. Los errores `40001` y `40P01` se reintentan |
| **MySQL (InnoDB)** | REPEATABLE READ | MVCC con bloqueos de siguiente llave | Un `UPDATE` lee la última versión confirmada, no la de la instantánea: no avisa de la actualización perdida si el valor se calculó en la aplicación. En SERIALIZABLE, los SELECT toman bloqueos compartidos |
| **SQL Server** | READ COMMITTED, con bloqueos | Bloqueos; con `READ_COMMITTED_SNAPSHOT` o el nivel `SNAPSHOT`, versiones | Su SERIALIZABLE usa bloqueos de rango: más seguro, con más esperas e interbloqueos |
| **Oracle** | READ COMMITTED | Versiones con registro de deshacer | Su SERIALIZABLE es aislamiento de instantánea: admite el sesgo de escritura. No tiene READ UNCOMMITTED ni REPEATABLE READ |
| **SQLite** | SERIALIZABLE | Un solo escritor a la vez; en modo WAL, los lectores no bloquean al escritor | No admite escrituras concurrentes: espera o falla con `database is locked` |

Tres lecciones prácticas de la tabla. Primero, **el mismo nombre no garantiza lo mismo**: «REPEATABLE READ» en PostgreSQL no admite fantasmas, y en MySQL admite la actualización perdida de la aplicación. Segundo, el nivel por omisión casi siempre es **más débil** de lo que parece: con READ COMMITTED el pastel se pierde si el valor lo calcula la aplicación. Tercero, cuando el negocio depende de una regla entre varias filas, la única opción segura es un SERIALIZABLE de verdad o una restricción en la base.

## `SELECT ... FOR UPDATE`, bloqueo optimista y la columna de versión

No siempre hace falta subir el nivel de aislamiento. Para el pastel hay cuatro arreglos concretos, de menor a mayor esfuerzo, y el laboratorio del principio los trae como escenarios.

**1. El `UPDATE` con guarda.** La resta se hace en la base, no en la aplicación, con una condición que impide dejar existencias negativas:

```
UPDATE inventario SET existencias = existencias - 1
 WHERE sucursal_id = 3 AND producto_id = 14 AND existencias > 0;
```

La aplicación mira cuántas filas cambió: 1 significa que vendió; 0, que ya no había. Es la más barata y recomendable cuando alcanza. En READ COMMITTED funciona porque el segundo `UPDATE` espera a que el primero termine y **vuelve a evaluar la condición** sobre la fila ya actualizada: existencias es 0 y la guarda no se cumple. Dentro de un solo `UPDATE`, la lectura y la escritura son una operación atómica.

**2. El bloqueo pesimista con `SELECT … FOR UPDATE`.** Cuando la lógica necesita leer, pensar y luego escribir, el `SELECT` pide un bloqueo exclusivo sobre las filas que devuelve: quien llegue después **espera** hasta que la primera transacción termine, y entonces lee el valor ya actualizado.

```
BEGIN;
SELECT existencias FROM inventario WHERE sucursal_id = 3 AND producto_id = 14 FOR UPDATE;
-- la aplicación decide con un valor que nadie más puede cambiar mientras tanto
UPDATE inventario SET existencias = existencias - 1 WHERE sucursal_id = 3 AND producto_id = 14;
COMMIT;
```

Se llama **pesimista** porque supone que habrá choque y lo previene por adelantado. Cuesta esperas. Existen variantes: `FOR SHARE` (bloqueo compartido), `NOWAIT` (falla de inmediato en lugar de esperar) y `SKIP LOCKED` (salta las filas bloqueadas por otras; es la base de las colas de trabajos en una tabla, en PostgreSQL y en MySQL 8).

**3. El bloqueo optimista con una columna de versión.** Se agrega una columna `version` a la tabla (`ALTER TABLE inventario ADD COLUMN version INTEGER NOT NULL DEFAULT 0`). Quien lee guarda la versión que vio, y al escribir dice «cámbiala solo si sigue siendo esa» y la sube:

```
UPDATE inventario SET existencias = 0, version = version + 1
 WHERE sucursal_id = 3 AND producto_id = 14 AND version = 0;   -- 0 es la que leyó
```

Se llama **optimista** porque no bloquea al leer: supone que casi nunca habrá choque y, si lo hay, lo descubre al escribir, cuando el `UPDATE` cambia 0 filas. Entonces la aplicación vuelve a leer y decide de nuevo, o avisa al usuario. Es el patrón de los formularios web que guardan una versión, un sello de tiempo o un `ETag` (*entity tag*, la etiqueta que el servidor pone a cada respuesta HTTP) que el cliente devuelve en la cabecera `If-Match` («solo si sigue igual»), y de los ORM (*object-relational mapping*, bibliotecas que traducen objetos del programa a filas: `@Version` en JPA, la *Java Persistence API*, y `lock_version` en Rails); su manejo desde el código está en [Backend y APIs](https://aaramirez.github.io/backend/09-persistencia.html). Funciona bien cuando los choques son raros o hay una pausa humana, inaceptable bajo un bloqueo.

**4. Las restricciones.** Un `CHECK (existencias >= 0)` no evita la carrera, pero impide que sus consecuencias lleguen a los datos: con un decremento relativo (`existencias = existencias - 1`), el segundo cajero recibe un error en lugar de dejar existencias en −1. Es la red de seguridad, y se combina con cualquiera de los otros tres.

| Técnica | Cómo evita el choque | Qué paga | Cuándo |
|---|---|---|---|
| `UPDATE` con guarda | La base decide en una sola sentencia | Casi nada | Siempre que la regla cabe en el `UPDATE` |
| `SELECT … FOR UPDATE` | Las demás esperan | Esperas y riesgo de interbloqueo | Lógica compleja entre la lectura y la escritura |
| Columna de versión | Detecta el choque al escribir | Reintentos | Pocos choques, o pausas humanas |
| `SERIALIZABLE` | El motor aborta lo que no es serializable | Reintentos | Reglas entre varias filas (sesgo de escritura) |

### Práctica (en la terminal): Vende el último pastel dos veces con un UPDATE con guarda

Vas a abrir dos conexiones a `cafeteria.db` y a vender dos veces el único Pastel de zanahoria de Mirador con la sentencia con guarda, mirando cuántas filas cambia cada venta. Guarda este programa como `ultimo_pastel.py`. Como la anterior, parte de una `copia.db` nueva: el pastel siempre está al empezar.

```
import os
import shutil
import sqlite3

# copia desechable: cada corrida parte de cafeteria.db
for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
    if os.path.exists(f):
        os.remove(f)
shutil.copyfile('cafeteria.db', 'copia.db')

a = sqlite3.connect('copia.db', isolation_level=None)
b = sqlite3.connect('copia.db', isolation_level=None)

def existencias(con):
    return con.execute('SELECT existencias FROM inventario WHERE sucursal_id = 3 AND producto_id = 14').fetchone()[0]

def vender(con, nombre):
    try:
        cur = con.execute('UPDATE inventario SET existencias = existencias - 1 WHERE sucursal_id = 3 AND producto_id = 14 AND existencias > 0')
        print(nombre, 'vendió' if cur.rowcount == 1 else 'no pudo vender: ya no hay pastel', '| filas cambiadas:', cur.rowcount)
    except sqlite3.IntegrityError as e:
        print(nombre, 'recibió un error y no cambió nada:', e)

print('existencias del Pastel de zanahoria en Mirador:', existencias(a))
vender(a, 'Ignacio')
vender(b, 'Alicia')
print('existencias al final:', existencias(a))
```

```
# Windows (PowerShell)
python ultimo_pastel.py

# macOS y Linux
python3 ultimo_pastel.py
```

**Qué observar:** que el primero cambia 1 fila y el segundo 0, y que las existencias terminan en 0, nunca en −1. Después edita la sentencia y quita `AND existencias > 0`: el primer `UPDATE` cambia 1 fila; el segundo es rechazado por `CHECK (existencias >= 0)` con `CHECK constraint failed: existencias >= 0` y no cambia nada, así que las existencias terminan en 0. Y si en lugar de restar escribieras el valor leído (`SET existencias = 0`), ninguna de las dos protecciones actuaría. Los cuatro arreglos, con las dos sesiones intercaladas, están en el laboratorio de la sección 2.

> **En la práctica.** Cuando una aplicación «se cuelga» sin error, casi siempre hay una transacción esperando a otra. En PostgreSQL se ve así: `SELECT pid, state, wait_event_type, pg_blocking_pids(pid) AS bloqueada_por, query FROM pg_stat_activity WHERE wait_event_type = 'Lock';` muestra quién espera y a quién espera. Las defensas: transacciones cortas, `lock_timeout` para que una espera falle en lugar de colgarse, bloqueos siempre en el mismo orden, y reintentos para los errores `40001` y `40P01`.

## La idea clave

**Concurrencia** es que varias transacciones usen los mismos datos a la vez, y el **aislamiento** es la promesa de que parezca que no lo hacen. Las **anomalías** (lectura sucia, lectura no repetible, fantasma, actualización perdida y sesgo de escritura) son lecturas que se usan cuando ya no son ciertas. Un horario es **serializable** si equivale a algún orden serial, y eso se comprueba con el **grafo de precedencia**: sin ciclos, sí. Hay dos grandes maneras de lograrlo: **bloquear** (2PL: los bloqueos solo se toman y luego solo se sueltan, con el riesgo de interbloqueo) y **versionar** (MVCC: cada transacción lee su instantánea, y los lectores no bloquean a los escritores). El **aislamiento de instantánea** evita la actualización perdida pero no el sesgo de escritura; **SSI** lo agrega con vigilancia, a cambio de reintentos. Los niveles del estándar no dicen lo que cada motor hace: hay que conocerlo. Y para el último pastel basta casi siempre un `UPDATE` con guarda, con `FOR UPDATE`, con una columna de versión, o con un `CHECK` como red.

## Pruébate

### Pruébate

- **Dos cajeros leen existencias = 1, y cada uno escribe «existencias = 0». ¿Qué anomalía es y por qué no la evita READ COMMITTED?**
  Respuesta: Es una actualización perdida. En READ COMMITTED el segundo UPDATE espera al primero y luego escribe su valor, que la aplicación calculó con una lectura ya vieja: nada del motor sabe que ese valor dependía de la lectura.
- **¿Cuál es la diferencia entre un fantasma y una lectura no repetible?**
  Respuesta: En la lectura no repetible cambia el valor de una fila que ya habías leído; en el fantasma aparecen (o desaparecen) filas que cumplen el criterio de la consulta, sin que las ya leídas cambien.
- **Un horario tiene las flechas T1 → T2, T2 → T3 y T3 → T1. ¿Es serializable?**
  Respuesta: No: las tres flechas forman un ciclo, así que no existe ningún orden serial que ponga cada par en conflicto en el mismo orden. Un grafo sin ciclos sí lo sería, y cualquier orden topológico daría un horario serial equivalente.
- **¿Por qué el aislamiento de instantánea no evita el sesgo de escritura si sí evita la actualización perdida?**
  Respuesta: Porque solo detecta que dos transacciones escriban la misma fila. En el sesgo, cada una escribe una fila distinta (no hay choque), pero cada una decidió con lo que leyó de la otra. SSI agrega el seguimiento de las dependencias de lectura-escritura.
- **Tu aplicación usa SERIALIZABLE y de vez en cuando recibe el error 40001. ¿Es un fallo? ¿Qué debe hacer?**
  Respuesta: No es un fallo: es el motor protegiendo la serializabilidad. La aplicación debe volver a ejecutar la transacción completa, y por eso toda transacción serializable va dentro de un ciclo de reintentos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un bloqueo de intención (`IS`, `IX`) en la jerarquía de bloqueos de tabla y de fila, y para qué sirve?
   Pista: busca «intention locks multiple granularity locking Gray».
2. ¿Por qué en InnoDB un `INSERT` puede esperar a otro `INSERT` y qué son los bloqueos de intención de inserción (*insert intention locks*) sobre un hueco del índice?
   Pista: busca «InnoDB gap locks insert intention locks deadlock».
3. ¿Qué es el agotamiento de los números de transacción de 32 bits en PostgreSQL (*transaction ID wraparound*) y qué hace `VACUUM` para evitarlo?
   Pista: busca «PostgreSQL transaction id wraparound vacuum freeze».
4. ¿Qué es la anomalía de lectura sesgada (*read skew*, A5A en la crítica de Berenson), qué se ve en una lectura con ella y cuál de los niveles de PostgreSQL la impide?
   Pista: busca «read skew A5A critique ANSI SQL isolation levels».
5. ¿Cómo se garantiza la serializabilidad cuando los datos están en varias máquinas, y qué es el commit en dos fases?
   Pista: busca «two-phase commit 2PC distributed transaction» (se trata en Sistemas distribuidos).

## Para saber más

### Para saber más

- [PostgreSQL: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · los cuatro niveles tal como los implementa PostgreSQL, con ejemplos de cada anomalía y de SERIALIZABLE, en inglés
- [PostgreSQL: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) · los bloqueos de tabla y de fila, FOR UPDATE, SKIP LOCKED e interbloqueos, en inglés
- [Berenson et al., «A Critique of ANSI SQL Isolation Levels» (1995)](https://arxiv.org/pdf/cs/0701157) · el artículo que mostró los huecos del estándar y definió el aislamiento de instantánea, en inglés
- [Ports y Grittner, «Serializable Snapshot Isolation in PostgreSQL» (2012)](https://vldb.org/pvldb/vol5/p1850_dansrkports_vldb2012.pdf) · cómo se implementó SSI en un motor real, en inglés
- [SQLite: Isolation In SQLite](https://www.sqlite.org/isolation.html) · el modelo de un solo escritor, en inglés
- [Jepsen: Consistency Models](https://jepsen.io/consistency) · el mapa de los modelos de consistencia y aislamiento, con sus relaciones, en inglés
