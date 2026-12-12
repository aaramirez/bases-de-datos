---
titulo: "Transacciones y recuperación ante fallas"
curso: "Bases de datos"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transacciones y recuperación ante fallas

*Simón Ríos le regala 100 puntos de fidelidad a Cecilia Salazar. Son dos UPDATE, y la luz se puede ir entre uno y otro. Este capítulo explica la promesa que hace una base de datos (todo o nada, y lo confirmado no se pierde), el truco que la sostiene (escribir primero en un diario y después en los datos), cómo el motor se levanta solo tras una caída y cómo se protege la información de lo que ningún diario arregla, como un DELETE equivocado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una transferencia de puntos de fidelidad: todo o nada

En Café Ejemplo, cada dólar que gasta un cliente suma un punto en su tarjeta de fidelidad. Simón Ríos (cliente 2) lleva 354 puntos, y Cecilia Salazar (cliente 15), 259. Un día Simón decide regalarle 100 a Cecilia. En la base eso son dos cambios:

```
UPDATE clientes SET puntos = puntos - 100 WHERE id = 2;    -- Simón: 354 pasa a 254
UPDATE clientes SET puntos = puntos + 100 WHERE id = 15;   -- Cecilia: 259 pasa a 359
```

> **Imagínalo así.** Imagina que los puntos se llevaran en dos libretas de papel, una por cliente, y que el cajero hiciera la transferencia a mano: tacha 100 en la libreta de Simón y, antes de escribirlos en la de Cecilia, suena el teléfono, se va la luz o lo llaman a otra caja. Cuando vuelve, la libreta de Simón dice 254 y la de Cecilia sigue en 259. Esos 100 puntos no los tiene nadie. Nadie robó nada y nadie lo nota; simplemente la suma de la fidelidad ya no cuadra. Una transferencia correcta debe ser **todo o nada**: o se anotan los dos cambios, o no se anota ninguno.

Eso es lo que ofrece una **transacción** (*transaction*): un grupo de operaciones que el motor trata como una unidad indivisible. Se abre, se ejecutan las sentencias, y se cierra de una de dos formas: confirmándola (*commit*), y entonces todos los cambios valen, o deshaciéndola (*rollback*), y entonces ninguno vale. Ninguna otra persona ve nunca la mitad de la transferencia, y si el servidor se cae a mitad de camino, al reiniciar no queda rastro de la mitad hecha.

*Diagrama: **La misma transferencia, con y sin transacción.** Arriba, sin transacción: se resta a Simón (354 pasa a 254), se va la luz y nunca se suma a Cecilia; quedan 254 y 259, 513 puntos en total, y los 100 que faltan no aparecen en ningún sitio. Abajo, con `BEGIN` y `COMMIT`: si la luz se va antes del `COMMIT`, el motor deshace lo provisional y quedan 354 y 259 (613 en total); si el `COMMIT` ya llegó, quedan 254 y 359 (613 en total). En ningún caso queda una mitad.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-1))

Las fallas no son todas cortes de luz: la aplicación puede romperse entre las dos sentencias, la red cortarse, el disco llenarse o la propia base rechazar un cambio. Eso último prueba el laboratorio: la tabla `clientes` declara `CHECK (puntos >= 0)`, así que si Simón intenta regalar 400 puntos, la resta fallará porque dejaría a Simón en −46. Si la aplicación ya había sumado 400 a Cecilia, la base queda con puntos que salieron de la nada.

> **Laboratorio interactivo: Atomicidad: provoca un error a mitad de una transferencia y mira que no quede ninguna mitad aplicada**
>
> Empieza con 100 puntos y la opción por omisión: sale bien. Luego pasa a 400 puntos: la resta de Simón falla por el `CHECK`. Con «BEGIN … COMMIT, con ROLLBACK si hay error» todo se deshace. Cambia el orden de los dos UPDATE a «primero suma a Cecilia» y elige «Sin transacción»: Cecilia se queda con 400 puntos que nadie pagó. Prueba también «sin mirar los errores» y lee por qué la transacción sola no basta: la aplicación debe cerrarla bien.
>
> Las dos filas son Simón Ríos (cliente 2, 354 puntos) y Cecilia Salazar (cliente 15, 259). Juntas suman 613 puntos y ese total no debe cambiar al transferir. En SQLite, una sentencia que falla se deshace sola, pero la transacción sigue abierta: quien la abrió debe cerrarla con `ROLLBACK`. En PostgreSQL, tras el error la transacción queda abortada y un `COMMIT` equivale a `ROLLBACK`.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-lab-2

La atomicidad no depende del orden de los UPDATE ni de la suerte: depende de que el motor sepa deshacer. Cómo lo logra, incluso cuando la luz se va, ocupa el resto del capítulo. El UPDATE en sí y el resto de las sentencias que modifican datos se vieron en el [capítulo 6](https://aaramirez.github.io/bases-de-datos/06-definir-y-modificar.html).

## Las propiedades ACID, una por una

Las cuatro promesas de una transacción tienen un acrónimo, **ACID**, que se hizo famoso con un artículo de Theo Haerder y Andreas Reuter de 1983. La idea de transacción es anterior y se le atribuye sobre todo a Jim Gray, que la formalizó en los años setenta mientras trabajaba en System R (el sistema de IBM que vimos en el [capítulo 1](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html)). Veamos cada letra con la transferencia de puntos.

**Atomicidad** (*atomicity*): todo o nada. Los dos UPDATE de la transferencia se aplican juntos o no se aplica ninguno. «Atómico» viene del griego *átomos*, indivisible: desde fuera, la transacción no tiene partes. El motor lo cumple con el diario y la capacidad de deshacer, que son el tema de las secciones siguientes.

**Consistencia** (*consistency*): la transacción lleva la base de un estado válido a otro estado válido. En el ejemplo, «válido» significa que se cumplan las reglas declaradas (`CHECK (puntos >= 0)`, claves foráneas, `UNIQUE`) y también las que solo conoce el negocio: la suma de puntos de Simón y Cecilia debe seguir siendo 613. La base vigila las primeras sin que se lo pidan; las segundas dependen de que la transacción esté bien escrita. Por eso Martin Kleppmann, en *Designing Data-Intensive Applications*, dice que la «C» es en realidad una propiedad de la aplicación y no de la base, y que la letra se puso para que el acrónimo sonara bien.

**Aislamiento** (*isolation*): cada transacción se comporta como si estuviera sola, aunque otras corran al mismo tiempo. Mientras Simón regala sus puntos, una analista que suma los puntos de todos los clientes no debe ver el estado intermedio, con 100 puntos de menos. Es lo más sutil de las cuatro y lleva todo el [capítulo 12](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html).

**Durabilidad** (*durability*): lo confirmado no se pierde. Si el cliente recibió «COMMIT» y un segundo después se va la luz, al volver los 100 puntos siguen en su lugar. Para cumplirlo, el motor no responde el COMMIT hasta que la información necesaria esté en un medio que sobrevive al apagado.

*Diagrama: **ACID: cuatro promesas y con qué se cumplen.** Cuatro tarjetas con la inicial en grande. Atomicidad: todo o nada, con diario (WAL) y deshacer. Consistencia: de un estado válido a otro, con restricciones y la propia aplicación. Aislamiento: como si cada transacción estuviera sola, con bloqueos o versiones múltiples. Durabilidad: lo confirmado no se pierde, con el diario en disco antes de responder el OK.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-2))

| Propiedad | Pregunta que responde | Ejemplo en Café Ejemplo | Con qué se cumple |
|---|---|---|---|
| Atomicidad | ¿Puede quedar a medias? | Los dos UPDATE de la transferencia, juntos o ninguno | Diario y deshacer |
| Consistencia | ¿Respeta las reglas? | `puntos >= 0`, y la suma de Simón y Cecilia se conserva | Restricciones y lógica de la aplicación |
| Aislamiento | ¿Se estorban dos transacciones? | La analista no ve la transferencia a medias | Bloqueos o MVCC (capítulo 12) |
| Durabilidad | ¿Sobrevive a una caída? | Tras el COMMIT, los 100 puntos siguen ahí | Diario en disco antes del OK |

Una aclaración para no confundirse en el [capítulo 13](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html): muchas bases NoSQL (*not only SQL*, «no solo SQL»: las que no usan el modelo relacional) relajan algunas de estas promesas a cambio de escala o disponibilidad, por ejemplo ofrecen atomicidad solo dentro de un documento. No es un defecto, es una decisión de diseño, y por eso conviene saber qué se pierde.

## `BEGIN`, `COMMIT`, `ROLLBACK` y puntos de guardado

Hasta aquí cada sentencia del curso se ejecutaba sola. Eso funciona porque casi todos los motores trabajan por omisión en modo de **confirmación automática** (*autocommit*): cada sentencia es su propia transacción, que se confirma al terminar. Para agrupar varias, se la abre explícitamente:

```
BEGIN;                                                    -- el estándar dice START TRANSACTION
UPDATE clientes SET puntos = puntos - 100 WHERE id = 2;
UPDATE clientes SET puntos = puntos + 100 WHERE id = 15;
COMMIT;                                                   -- confirma: los dos cambios valen
```

`COMMIT` confirma y `ROLLBACK` deshace todo lo hecho desde el `BEGIN`. Una transacción pasa por unos pocos estados, que el diagrama resume: está **activa** mientras ejecuta; si todo sale bien llega a **confirmada**; si hay un error o un `ROLLBACK` pasa a **fallida** y luego **abortada**, cuando el motor ya deshizo sus cambios.

*Diagrama: **Los estados de una transacción y los puntos de guardado.** Arriba, de izquierda a derecha: activa (tras `BEGIN`), parcialmente confirmada, confirmada (el `COMMIT` quedó en el diario), fallida (por un error o un `ROLLBACK`) y abortada (todo deshecho), desde donde la aplicación puede reintentar. Abajo, una transacción con un punto de guardado: `BEGIN`, restar a Simón, `SAVEPOINT regalo`, sumar a Cecilia, `ROLLBACK TO regalo` y `COMMIT`.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-3))

Lo que pasa tras un error depende del motor, y conviene conocer las dos formas porque se las encuentra uno en cualquier aplicación:

- **SQLite** (y MySQL): la sentencia que falla se deshace, pero la transacción **sigue abierta**. Si la aplicación ignora el error y manda `COMMIT`, se confirma lo que sí había salido bien. Es la «mitad» del laboratorio.
- **PostgreSQL**: tras el error, la transacción queda **abortada**. Toda sentencia posterior responde `current transaction is aborted, commands ignored until end of transaction block`, y hasta un `COMMIT` actúa como `ROLLBACK`.

Un **punto de guardado** (*savepoint*) es una marca dentro de una transacción a la que se puede volver sin deshacerla entera. `SAVEPOINT regalo` crea la marca, `ROLLBACK TO regalo` deshace lo hecho después de ella y deja la transacción abierta, y `RELEASE regalo` la olvida. Sirve para intentar algo opcional (por ejemplo, un descuento) y seguir si falla. Del lado de la aplicación, los controladores (como `psycopg` o el módulo `sqlite3` de Python) y los ORM (*object-relational mapping*, mapeo objeto-relacional) abren y cierran transacciones por su cuenta, y cómo se manejan desde el código está en [Backend y APIs](https://aaramirez.github.io/backend/09-persistencia.html).

Dos detalles prácticos. Primero, en PostgreSQL y en SQLite hasta `CREATE TABLE` y `ALTER TABLE` se pueden deshacer; en MySQL y en Oracle confirman la transacción en curso. Segundo, una transacción abierta retiene recursos (bloqueos, versiones viejas que no se pueden limpiar), así que debe ser **corta**: nunca se deja abierta mientras se espera que una persona conteste una pantalla.

### Práctica (en la terminal): Haz una transferencia con transacción, deja que falle y vuelve a un punto de guardado

Vas a repetir en tu computador lo que hizo el laboratorio, con SQLite y el módulo `sqlite3` de Python (viene con Python, no se instala nada). Necesitas `cafeteria.db` en tu carpeta `bd`. **Solo si todavía no la tienes**, créala con estos comandos (si ya existe, salta este bloque y solo entra con `cd bd`):

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force bd | Out-Null
Set-Location bd
curl.exe -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
python -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"

# macOS y Linux
mkdir -p bd
cd bd
curl -O https://aaramirez.github.io/bases-de-datos/datos/cafeteria.sql
python3 -c "import sqlite3; sqlite3.connect('cafeteria.db').executescript(open('cafeteria.sql', encoding='utf-8').read())"
```

Las tres prácticas de este capítulo cambian datos, así que **nunca tocan `cafeteria.db`**: cada programa empieza copiándola a `copia.db` (desechable) y trabaja ahí. Así puedes repetirlas cuantas veces quieras y siempre parten de los mismos números.

Guarda este programa como `transferir.py`. Abre las transacciones a mano (`isolation_level=None`) para que se vea cada paso, y al empezar crea `copia.db` desde `cafeteria.db`.

```
import os
import shutil
import sqlite3

# copia desechable: cada corrida parte de cafeteria.db
for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
    if os.path.exists(f):
        os.remove(f)
shutil.copyfile('cafeteria.db', 'copia.db')

con = sqlite3.connect('copia.db', isolation_level=None)

def puntos():
    return con.execute('SELECT id, puntos FROM clientes WHERE id IN (2, 15) ORDER BY id').fetchall()

def transferir(n):
    con.execute('BEGIN')
    try:
        con.execute('UPDATE clientes SET puntos = puntos + ? WHERE id = 15', (n,))
        con.execute('UPDATE clientes SET puntos = puntos - ? WHERE id = 2', (n,))
        con.execute('COMMIT')
        print('transferidos', n, 'puntos')
    except sqlite3.Error as e:
        print('dentro de la transacción, Cecilia:', puntos()[1])
        con.execute('ROLLBACK')
        print('se deshizo todo:', e)

print('antes:           ', puntos())
transferir(100)
print('tras 100:        ', puntos())
transferir(400)
print('tras 400:        ', puntos())

con.execute('BEGIN')
con.execute('UPDATE clientes SET puntos = puntos - 50 WHERE id = 2')
con.execute('SAVEPOINT regalo')
con.execute('UPDATE clientes SET puntos = puntos + 50 WHERE id = 15')
print('con savepoint:   ', puntos())
con.execute('ROLLBACK TO regalo')
print('tras ROLLBACK TO:', puntos())
con.execute('ROLLBACK')
print('tras ROLLBACK:   ', puntos())
```

```
# Windows (PowerShell)
python transferir.py

# macOS y Linux
python3 transferir.py
```

**Qué observar:** que antes de empezar están Simón en 354 y Cecilia en 259, y que tras la transferencia de 100 quedan en 254 y 359 (la suma sigue siendo 613). La de 400 suma primero a Cecilia (dentro de la transacción ella llega a 759, y el programa lo imprime) y falla al restar a Simón con `CHECK constraint failed: puntos >= 0`; el `ROLLBACK` del programa deja los dos en 254 y 359, con ese 759 provisional deshecho. Luego, con el punto de guardado, ves a Simón en 204 y a Cecilia en 409; `ROLLBACK TO regalo` devuelve a Cecilia a 359 pero conserva la resta hecha antes de la marca (Simón sigue en 204), y el `ROLLBACK` final deshace también esa (254 y 359). Para repetir, corre el programa otra vez: siempre empieza con una `copia.db` nueva.

## El registro de escritura anticipada (WAL): escribir primero en el diario

Para cumplir atomicidad y durabilidad, el motor tiene que resolver un problema físico. Los datos viven en **páginas** (*pages*), bloques de 8 KiB en PostgreSQL, que el [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html) describe. Cuando se hace un UPDATE, el motor no escribe en el disco: modifica la página en memoria, en su **búfer de páginas** (*buffer pool*), y la marca como sucia. Bajar cada página sucia al disco en cada COMMIT sería lentísimo (son escrituras en lugares dispersos del disco) y además no sería seguro: una página de 8 KiB puede quedar a medio escribir si la luz se va justo entonces, y una transferencia toca dos páginas distintas, así que ninguna escritura sola es atómica.

> **Imagínalo así.** Piensa en el cuaderno de caja de una cafetería. Antes de actualizar el libro mayor de cada cliente, que está en un archivador al fondo, el cajero anota cada operación al final de un cuaderno, una línea tras otra, sin saltar páginas: «regala 100 de Simón a Cecilia». El cuaderno es rápido de llenar y ordenado; el archivador se actualiza después, con calma. Si hay un apagón, el cajero revisa el cuaderno y rehace o tacha lo que corresponda.

El **registro de escritura anticipada** (*write-ahead log*, WAL) hace eso mismo. Es un archivo, el **diario** (*log*), al que el motor solo **agrega** registros, siempre al final. Cada registro dice qué cambió: el número de transacción, la página y el valor nuevo; en los motores de tipo ARIES (InnoDB, SQL Server, Db2) también el valor anterior, mientras que PostgreSQL solo guarda cómo rehacer (y, tras un punto de control, la imagen completa de la página). Cada uno recibe un **número de secuencia del diario** (*log sequence number*, LSN), que crece sin parar y ordena la historia. Escribir al final de un archivo es una operación secuencial, mucho más barata que las escrituras dispersas de las páginas.

La regla que le da nombre tiene dos partes:

1. **Antes de que una página sucia baje al disco, el registro de su cambio debe estar ya en el diario del disco.** Así, si la luz se va con la página a medio escribir, el diario deja saber qué hubo en ella (en los motores de tipo ARIES, con el valor anterior para deshacerlo; en PostgreSQL, la versión sin confirmar simplemente no se verá, como se explica más abajo).
2. **Antes de responder a un COMMIT, todos los registros de la transacción, incluido el de commit, deben estar en el diario del disco.** Así, aunque las páginas no hayan bajado, el diario tiene todo lo necesario para rehacer los cambios.

Esta pareja es lo que los textos llaman política *steal / no-force*: el motor puede bajar páginas de transacciones sin confirmar (*steal*, «robarse» el marco de memoria), y no obliga a bajar las páginas de una transacción al confirmar (*no-force*). Es la más rápida y flexible, y la que usan PostgreSQL, MySQL (con su motor de almacenamiento InnoDB) y casi todos los motores grandes. Los de tipo ARIES (InnoDB, SQL Server, Db2) pagan rehacer y también deshacer en la recuperación; PostgreSQL evita deshacer con sus versiones de fila, como se verá enseguida.

*Diagrama: **El camino de un `COMMIT`: primero el diario, después los datos.** Cuatro participantes: la aplicación, la memoria del servidor, el diario en disco y los archivos de datos. ① `UPDATE` cambia la página solo en memoria y anota el cambio en el búfer del diario. ② `COMMIT` agrega el registro de commit. ③ El motor fuerza el diario al disco con `fsync`, una escritura secuencial y rápida. ④ Responde «confirmado» a la aplicación; desde aquí el cambio es durable. ⑤ Más tarde, el escritor de fondo o el punto de control baja la página sucia a los archivos de datos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-4))

Cuando una aplicación recibe «COMMIT» en PostgreSQL, significa que el motor llamó a `fsync`, la llamada del sistema operativo que obliga a bajar los datos al medio físico, sobre el segmento del diario (en `pg_wal`, en archivos de 16 MiB por omisión). El motor no confía en que `write` baste: lo escrito con `write` puede quedarse en la caché de páginas del sistema, como se vio en el [capítulo de sistemas de archivos](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html), que explica también el diario (*journaling*) de los propios sistemas de archivos: la misma idea, aplicada a los metadatos del disco. Un `fsync` tarda del orden de milisegundos en un disco giratorio y de decenas a cientos de microsegundos en una unidad de estado sólido (SSD, *solid-state drive*), y por eso los motores agrupan: si varias transacciones confirman casi a la vez, un solo `fsync` sirve para todas (confirmación en grupo, *group commit*).

La durabilidad se puede relajar a conciencia. El parámetro `synchronous_commit = off` de PostgreSQL responde el COMMIT sin esperar el `fsync`: el diario baja unos instantes después. Si el servidor se cae en ese margen, se pierden las últimas confirmaciones, pero la base **no se corrompe**: la atomicidad se conserva. Es razonable para un contador de visitas y mal trato para una transferencia de dinero. Distinto es apagar `fsync` por completo, que sí puede corromper la base y solo se hace para cargas desechables.

SQLite tiene dos formas. Su modo clásico (*rollback journal*) hace lo contrario de PostgreSQL: antes de cambiar una página, copia su contenido original en un archivo de diario, y si algo falla, restaura las copias. Con `PRAGMA journal_mode = WAL` pasa a un diario de escritura anticipada (el archivo `-wal` junto a la base), en el que se agregan las páginas nuevas, y los lectores ya no bloquean al escritor.

## Recuperación tras una caída: rehacer y deshacer, y la idea de ARIES

Cuando el servidor se cae, la memoria desaparece, y con ella todas las páginas sucias y la cola de registros del diario que no se había bajado. Al volver a arrancar, el disco puede estar en un estado confuso en dos sentidos:

- Hay transacciones **confirmadas** cuyos cambios **no llegaron** a las páginas del disco. Eso exige **rehacer** (*redo*): volver a aplicar lo que dice el diario.
- Hay transacciones **sin confirmar** cuyos cambios **sí llegaron** a las páginas del disco, porque el motor las bajó para liberar memoria. Eso exige **deshacer** (*undo*): quitarlas.

El algoritmo más influyente para resolver ambas cosas se llama **ARIES** (*Algorithms for Recovery and Isolation Exploiting Semantics*) y lo publicaron en 1992 C. Mohan, Don Haderle, Bruce Lindsay, Hamid Pirahesh y Peter Schwarz, de IBM. Lo implementó DB2 y sus ideas están, con variantes, en SQL Server, InnoDB y en casi todos los libros de texto. Se apoya en tres principios: usar el WAL; **repetir la historia** durante el rehacer (volver a aplicar todo lo que está en el diario, incluso lo de las transacciones que luego se van a deshacer, para llegar exactamente al estado del momento de la caída); y **anotar en el diario también lo que se deshace**.

Para eso mantiene unas pocas estructuras. Cada página guarda el LSN del último registro que la modificó (`pageLSN`); cada registro guarda el LSN anterior de su misma transacción (`prevLSN`), de modo que las operaciones de una transacción forman una lista enlazada hacia atrás. En memoria hay una **tabla de transacciones** (las que están activas y su último LSN) y una **tabla de páginas sucias** (qué páginas pueden no estar al día en disco, y desde qué LSN: `recLSN`). Tras la caída, la recuperación tiene tres fases.

1. **Análisis** (*analysis*): lee el diario hacia adelante desde el último punto de control y reconstruye las dos tablas. Al terminar sabe qué transacciones **no** alcanzaron a confirmar (las perdedoras) y desde qué LSN podría haber páginas por rehacer.
2. **Rehacer** (*redo*): recorre el diario hacia adelante desde el LSN más antiguo de la tabla de páginas sucias. Por cada registro de cambio, mira la página en disco: si su `pageLSN` es menor que el LSN del registro, el cambio no está y lo aplica; si no, lo omite. Esa comparación hace que rehacer sea **idempotente** (*idempotent*: aplicarlo una vez o varias da lo mismo): repetirlo, aunque la máquina se caiga otra vez en medio de la recuperación, da el mismo resultado.
3. **Deshacer** (*undo*): recorre el diario hacia atrás siguiendo los `prevLSN` de las perdedoras. Por cada cambio, aplica el valor anterior y escribe en el diario un **registro de compensación** (*compensation log record*, CLR). Así, si el servidor se cae durante el deshacer, la recuperación siguiente no deshace dos veces lo mismo.

> **Laboratorio interactivo: Desenchufa el servidor: corta la corriente en medio de una transacción y mira la recuperación leer el WAL, rehacer y deshacer**
>
> Avanza el guion paso a paso y corta la corriente donde quieras. Prueba cortar justo después de que la página de Simón baja al disco (paso 3): sobra un cambio sin confirmar y la recuperación lo deshace. Corta después del COMMIT de T2 (paso 6): su cambio no había bajado a la página, y la recuperación lo rehace. Luego cambia la regla del WAL a «Se ignora» y corta tras el paso 3: la página de Simón bajó sin su registro y nadie sabe deshacerla. Cambia el COMMIT a «No espera» y corta justo después de confirmar T2.
>
> Simulador en JavaScript de un algoritmo de tipo ARIES (con rehacer y deshacer), no el de PostgreSQL, que no tiene fase de deshacer: cambia en memoria, anota en el diario, y baja las páginas después. Las tres filas son clientes reales de la base de Café Ejemplo: Simón Ríos (2, 354 puntos), Cecilia Salazar (15, 259) y Mauricio Tapia (10, 247). El punto de control de este simulador baja todas las páginas sucias antes de anotarse, como el de PostgreSQL.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-lab-1

Una variante importante. **PostgreSQL no hace fase de deshacer.** Su diario guarda cómo rehacer, pero no los valores anteriores: las versiones nuevas de las filas que escribió una transacción no confirmada simplemente quedan en las páginas, marcadas con el número de esa transacción, y como esa transacción no figura entre las confirmadas, ninguna consulta las ve (es el control de concurrencia multiversión, *multi-version concurrency control*, MVCC, del [capítulo 12](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html)); el proceso de limpieza (*vacuum*) las recoge después. Al arrancar tras una caída, PostgreSQL solo rehace el diario desde el último punto de control. InnoDB, en cambio, sí tiene un diario de deshacer (*undo log*) y una recuperación del estilo ARIES.

## Puntos de control

Si la recuperación empezara siempre desde el primer registro del diario, tardaría cada vez más, y el diario no se podría borrar nunca. El **punto de control** (*checkpoint*) resuelve ambas cosas: el motor baja al disco las páginas sucias que lleva acumuladas, anota en el diario un registro que dice «hasta aquí, todo lo anterior ya está en los datos» (junto con las transacciones activas en ese momento) y, desde entonces, la recuperación no necesita rehacer nada anterior. Los segmentos del diario más viejos se pueden reciclar.

Qué hay que hacer con cada transacción depende de dónde cayó respecto del punto de control y de la caída:

*Diagrama: **Después de la caída: qué se hace con cada transacción y en qué orden.** Una línea de tiempo con el punto de control y la caída, y cinco transacciones. T1 terminó antes del punto de control: no hay nada que hacer. T2 empezó antes y confirmó antes de la caída, y T3 empezó y confirmó después del punto de control: se rehacen. T4 empezó antes del punto de control y T5 después, y ninguna confirmó: se deshacen, y T4 obliga a leer el diario más atrás que el punto de control. Debajo, las tres fases de ARIES: análisis hacia adelante, rehacer hacia adelante y deshacer hacia atrás.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-5))

El punto de control tiene un costo y un ajuste. Bajar muchas páginas de golpe satura el disco y las consultas se frenan, así que PostgreSQL reparte la escritura a lo largo de un intervalo, y lo dispara cada cinco minutos (`checkpoint_timeout = 5min`) o cuando el diario crece hasta cierto tamaño (`max_wal_size`, 1 GB por omisión), lo que ocurra primero. **Puntos de control frecuentes acortan la recuperación pero cuestan más escrituras; los espaciados la alargan.** Hay además un efecto sutil: tras cada punto de control, el primer cambio a una página escribe la **página completa** en el diario (`full_page_writes`), para poder reconstruirla si el disco la dejó a medio escribir (una *página rota*, *torn page*), y por eso justo después de un punto de control el diario crece más rápido. El algoritmo ARIES original usa **puntos de control difusos** (*fuzzy checkpoints*), que no detienen el trabajo ni bajan las páginas: solo anotan el estado de las dos tablas. El del laboratorio es de los que bajan las páginas, como el de PostgreSQL.

En SQLite con diario WAL, el equivalente es el *checkpoint*: copia las páginas del archivo `-wal` al archivo de la base y lo reinicia; ocurre solo cada 1.000 páginas por omisión, o a pedido con `PRAGMA wal_checkpoint`.

### Práctica (en la terminal): Mata un programa en medio de una transacción y mira el diario de SQLite

Vas a lanzar un programa que cambia puntos y se «cae» a propósito con `os._exit`, sin cerrar nada, de dos maneras: antes del COMMIT y después. Luego lo abrirás otra vez. Trabaja sobre `copia.db`, que el primer comando (`nueva`) crea desde `cafeteria.db`; así parte siempre de Simón en 354 y Cecilia en 259 y puedes repetir la práctica entera.

Guarda este programa como `caida.py`.

```
import os
import shutil
import sqlite3
import sys

accion = sys.argv[1]

if accion == 'nueva':
    # copia desechable: cada vez se parte de cafeteria.db
    for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
        if os.path.exists(f):
            os.remove(f)
    shutil.copyfile('cafeteria.db', 'copia.db')
    print('copia.db nueva, a partir de cafeteria.db')
    sys.exit()

if accion == 'ver':
    # primero los archivos, antes de abrir la base; después los puntos
    print(sorted((f, os.path.getsize(f)) for f in os.listdir('.') if f.startswith('copia.db')))
    con = sqlite3.connect('copia.db', isolation_level=None)
    print(con.execute('SELECT id, puntos FROM clientes WHERE id IN (2, 15) ORDER BY id').fetchall())
else:
    con = sqlite3.connect('copia.db', isolation_level=None)
    con.execute('PRAGMA journal_mode = WAL')
    con.execute('PRAGMA wal_autocheckpoint = 0')
    con.execute('BEGIN')
    con.execute('UPDATE clientes SET puntos = puntos - 100 WHERE id = 2')
    con.execute('UPDATE clientes SET puntos = puntos + 100 WHERE id = 15')
    if accion == 'confirmar':
        con.execute('COMMIT')
    print('me mato', 'después del COMMIT' if accion == 'confirmar' else 'antes del COMMIT', flush=True)
    os._exit(1)
```

```
# Windows (PowerShell)
python caida.py nueva
python caida.py ver
python caida.py cortar
python caida.py ver
python caida.py confirmar
python caida.py ver
python caida.py ver

# macOS y Linux
python3 caida.py nueva
python3 caida.py ver
python3 caida.py cortar
python3 caida.py ver
python3 caida.py confirmar
python3 caida.py ver
python3 caida.py ver
```

**Qué observar:** el primer `ver` (tras `nueva`) muestra a Simón en 354 y a Cecilia en 259, y solo el archivo `copia.db`. Tras `cortar` (muerte antes del COMMIT), `ver` muestra los puntos igual: los cambios de una transacción sin confirmar no sobreviven; verás además `copia.db-shm` y un `copia.db-wal` de 0 bytes, porque la caída dejó esos archivos auxiliares pero la transacción no llegó al diario. Tras `confirmar` (muerte después del COMMIT), el primer `ver` lista un `copia.db-wal` con unos 4 KiB, que es donde estaba la transacción confirmada (el programa lista los archivos antes de abrir la base), y enseguida muestra 254 y 359: SQLite recuperó la base leyendo ese diario. En el último `ver` ya solo queda `copia.db`, porque el último en cerrar la base hizo el *checkpoint* y borró el diario. Los tamaños pueden variar un poco.

## Copias de seguridad, réplicas y recuperación a un punto en el tiempo

El diario protege contra una caída, no contra un error humano. Si alguien ejecuta `DELETE FROM detalle_pedido;` sin `WHERE` y confirma, el diario registrará con toda fidelidad ese borrado y la recuperación lo rehará sin quejarse: una transacción confirmada es, para el motor, una orden cumplida. Contra eso, contra un disco que muere, un incendio o un virus, hacen falta **copias de seguridad** (*backups*).

Hay dos familias. La **copia lógica** (*logical backup*) exporta el contenido como sentencias SQL o filas: `pg_dump` en PostgreSQL, `mysqldump` en MySQL, `.dump` en SQLite. Es portable y se puede hacer por tabla, pero es lenta de restaurar en bases grandes porque hay que reconstruir los índices. La **copia física** (*physical backup*) copia los archivos de datos tal cual, con `pg_basebackup` en PostgreSQL o la API de respaldo de SQLite: restaurar es copiar de vuelta, pero solo sirve para la misma versión y arquitectura. Una copia física tomada con el servidor en marcha no es consistente por sí sola (los archivos cambian mientras se copian), y lo arregla el diario: junto con ella se guarda el WAL generado durante la copia, que sirve para corregirla al restaurar.

Con esa pieza aparece la mejor aplicación del diario: el **archivado continuo** (*continuous archiving*). El motor guarda cada segmento del diario en un lugar seguro apenas se llena. Con una copia base más todos los segmentos posteriores se puede restaurar la base **hasta cualquier instante** (*point-in-time recovery*, PITR): se restaura la copia, se rehace el diario archivado y se le indica dónde detenerse, por ejemplo `recovery_target_time = '2026-03-17 14:31:00'`, un minuto antes del DELETE.

*Diagrama: **Copia base y diario archivado: recuperación a un punto en el tiempo.** Una línea de tiempo con una copia base tomada el lunes a las 02:00 y, debajo, los segmentos del diario archivados sin parar. El martes a las 14:32 alguien ejecuta un `DELETE` sin `WHERE`. La recuperación restaura la copia base, rehace el diario hasta las 14:31 y abre la base como estaba un minuto antes del error. Abajo, dos avisos: una réplica no es un respaldo, y las definiciones de RPO y RTO.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html#11-diagrama-6))

Dos siglas organizan la conversación con el negocio. El **objetivo de punto de recuperación** (*recovery point objective*, RPO) es cuántos datos se pueden perder: con una copia nocturna, hasta un día; con archivado continuo, unos segundos. El **objetivo de tiempo de recuperación** (*recovery time objective*, RTO) es cuánto tiempo puede estar la base fuera de servicio mientras se restaura. Cuanto menores son los dos, más cuestan.

Las **réplicas** (*replicas*) mantienen una segunda copia de la base, casi al día, en otro servidor. En PostgreSQL, la réplica física (*physical replica*, que copia los bloques de los archivos de datos, no las filas) recibe el flujo del WAL y lo rehace continuamente: es, literalmente, una recuperación que nunca termina. Sirve para la **alta disponibilidad** (*high availability*: si el servidor principal muere, la réplica ocupa su lugar) y para repartir lecturas. Pero **una réplica no es un respaldo**: replica también los errores. El DELETE sin WHERE se aplicó en la réplica a los pocos milisegundos y ahora los dos servidores están vacíos. Cómo se copian los datos entre servidores y qué se promete cuando hay retraso, particiones o varias réplicas es un problema de sistemas distribuidos que se trata en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html); por cuánto tiempo conservar las copias y cómo borrar con garantías está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html).

Las reglas que sobreviven a cualquier motor son pocas. Guardar copias en **más de un lugar** (la regla 3-2-1: tres copias, en dos tipos de medio, una fuera de sitio). Protegerlas con permisos distintos de los de la base. Y, sobre todo, **restaurarlas de verdad**, de forma periódica y en otro servidor: una copia que nunca se probó es una esperanza, no un respaldo. En PostgreSQL, herramientas como pgBackRest, Barman o WAL-G automatizan el archivado, la retención y la restauración.

### Práctica (en la terminal): Haz un respaldo, estropea la base y recupérala

Vas a copiar la base con la API de respaldo de SQLite, a «romper» la copia con un DELETE sin WHERE y a restaurarla. Como en las otras prácticas, el programa crea primero `copia.db` desde `cafeteria.db`, que no se toca. Guarda este programa como `respaldar.py`.

```
import os
import shutil
import sqlite3

# copia desechable: cada corrida parte de cafeteria.db
for f in ('copia.db', 'copia.db-wal', 'copia.db-shm'):
    if os.path.exists(f):
        os.remove(f)
shutil.copyfile('cafeteria.db', 'copia.db')

origen = sqlite3.connect('copia.db')
respaldo = sqlite3.connect('respaldo.db')
origen.backup(respaldo)
respaldo.close()
origen.close()
print('respaldo listo')
```

Y este otro como `contar.py`:

```
import sqlite3

for archivo in ('copia.db', 'respaldo.db'):
    con = sqlite3.connect(archivo)
    print(archivo, con.execute('SELECT COUNT(*) FROM detalle_pedido').fetchone()[0], 'líneas de detalle')
    con.close()
```

```
# Windows (PowerShell)
python respaldar.py
python -c "import sqlite3; c = sqlite3.connect('copia.db'); c.execute('DELETE FROM detalle_pedido'); c.commit()"
python contar.py
Copy-Item respaldo.db copia.db -Force
python contar.py

# macOS y Linux
python3 respaldar.py
python3 -c "import sqlite3; c = sqlite3.connect('copia.db'); c.execute('DELETE FROM detalle_pedido'); c.commit()"
python3 contar.py
cp respaldo.db copia.db
python3 contar.py
```

**Qué observar:** que tras el DELETE, `copia.db` muestra 0 líneas de detalle mientras `respaldo.db` conserva las 3.237, y que al copiar el respaldo encima, la copia vuelve a tener las 3.237 (y `cafeteria.db` nunca se movió). Los pedidos registrados **después** del respaldo se habrían perdido: ese hueco es el RPO de este método. Para cerrarlo hace falta el diario archivado y la recuperación a un punto en el tiempo, que SQLite no ofrece sin herramientas externas y PostgreSQL trae de fábrica.

> **Un caso real.** En enero de 2017, un servicio público de alojamiento de repositorios sufrió una de las pérdidas de datos más comentadas de la industria. Intentando resincronizar una réplica de su base PostgreSQL, un ingeniero cansado borró por error el directorio de datos del **servidor principal** en vez del de la réplica. Cuando fueron a restaurar, los mecanismos de respaldo no servían como se esperaba (la copia lógica diaria fallaba en silencio por un desajuste de versiones, las instantáneas de disco no estaban activadas para las bases y el archivado del diario no estaba en uso), y tuvieron que volver a una instantánea manual tomada seis horas antes. El servicio estuvo caído unas dieciocho horas y se perdieron seis horas de datos. La empresa publicó una autopsia detallada: **las copias valen lo que valga la última restauración que se probó**.

## La idea clave

Una **transacción** agrupa varias operaciones en una unidad que se aplica entera o no se aplica (**ACID**: atomicidad, consistencia, aislamiento y durabilidad). Se abre con `BEGIN`, se confirma con `COMMIT` y se deshace con `ROLLBACK`, y los puntos de guardado permiten deshacer solo una parte. Para cumplirlo sin bajar cada página al disco, el motor aplica el **registro de escritura anticipada (WAL)**: antes de que una página cambiada llegue al disco, y antes de responder el `COMMIT`, el registro del cambio ya está en un diario que solo crece. Tras una caída, la recuperación (la idea de **ARIES**: análisis, rehacer y deshacer) lee el diario, rehace lo confirmado que no llegó a las páginas y deshace lo que no se confirmó. Los **puntos de control** acortan ese trabajo, y las **copias de seguridad** más el diario archivado permiten volver a cualquier instante, cosa que ninguna réplica hace. Escribir primero en el registro y después en los datos es lo que permite prometer durabilidad y atomicidad.

## Pruébate

### Pruébate

- **¿Qué ocurre con la transferencia de 100 puntos si se va la luz después del primer UPDATE, sin transacción? ¿Y con transacción, antes del COMMIT?**
  Respuesta: Sin transacción, el primer UPDATE ya se confirmó solo: Simón queda con 254 y Cecilia con 259, y 100 puntos desaparecen. Con transacción, al reiniciar el motor deshace lo provisional y quedan 354 y 259, como al principio.
- **¿Por qué se dice que la «C» de ACID depende de la aplicación?**
  Respuesta: Porque la base solo vigila las reglas que se le declararon (`CHECK`, claves, `UNIQUE`). Reglas como «la suma de Simón y Cecilia se conserva» solo se cumplen si la transacción está bien escrita.
- **¿Qué dos cosas exige la regla del WAL?**
  Respuesta: Que el registro de un cambio esté en el diario del disco antes de que baje la página que cambió, y que todos los registros de una transacción, con el de commit, estén en el disco antes de responder el COMMIT.
- **Un servidor se cae con T1 confirmada (su cambio no llegó a la página) y T2 sin confirmar (su cambio sí llegó). ¿Qué hace la recuperación con cada una?**
  Respuesta: Rehace T1, aplicando su cambio desde el diario porque la página tiene un LSN menor; y deshace T2, restaurando el valor anterior y anotando un registro de compensación.
- **¿Qué guarda un punto de control difuso de ARIES y por qué no necesita detener el trabajo?**
  Respuesta: Solo anota en el diario el estado de la tabla de transacciones y de la tabla de páginas sucias, sin bajar las páginas; la recuperación empieza a leer desde ahí.
- **¿Por qué una réplica no sustituye a una copia de seguridad?**
  Respuesta: Porque replica también los errores: un DELETE sin WHERE se aplica en la réplica a los pocos milisegundos. Una copia base con el diario archivado sí permite volver al minuto anterior.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *doublewrite buffer* de InnoDB y en qué se parece y se diferencia de `full_page_writes` en PostgreSQL?
   Pista: busca «InnoDB doublewrite buffer torn page».
2. ¿Por qué un disco con caché de escritura volátil puede responder «listo» a un `fsync` sin haber escrito, y cómo se comprueba?
   Pista: busca «pg_test_fsync write cache barrier».
3. ¿Qué diferencia hay entre la replicación física y la lógica de PostgreSQL, y qué permite hacer la lógica que la física no?
   Pista: busca «PostgreSQL logical replication publication subscription».
4. ¿Qué cuidado hace falta para respaldar una base con una instantánea del sistema de archivos (LVM, ZFS) y que quede consistente?
   Pista: busca «database backup filesystem snapshot crash consistent».
5. ¿Qué pasa si el servidor se cae justo en medio de un punto de control de ARIES, entre sus registros de inicio y de fin?
   Pista: busca «ARIES fuzzy checkpoint begin_checkpoint end_checkpoint master record».

## Para saber más

### Para saber más

- [PostgreSQL: Write-Ahead Logging (WAL)](https://www.postgresql.org/docs/current/wal-intro.html) · la explicación oficial de por qué y cómo, en inglés
- [PostgreSQL: Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html) · copia base, archivado y PITR paso a paso, en inglés
- [SQLite: Atomic Commit In SQLite](https://www.sqlite.org/atomiccommit.html) · cómo un motor de un solo archivo logra atomicidad y durabilidad, con todos los casos de falla, en inglés
- [Mohan et al., «ARIES» (1992)](https://web.stanford.edu/class/cs345d-01/rl/aries.pdf) · el artículo original de la recuperación, en inglés
- [Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) · la autopsia pública del caso real, en inglés
