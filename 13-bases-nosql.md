---
titulo: "Bases NoSQL y cómo modelar para ellas"
curso: "Bases de datos"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Bases NoSQL y cómo modelar para ellas

*Hasta aquí todo se diseñó desde las entidades: primero qué cosas existen (clientes, productos, pedidos), después cómo se relacionan, y las consultas salían solas con un JOIN. Las bases NoSQL dan la vuelta a ese orden. Primero se escribe la lista de preguntas que la aplicación va a hacer, y el esquema se dibuja para que cada pregunta se conteste leyendo un solo lugar. Este capítulo recorre las cuatro familias que se usan todos los días (documentos, clave-valor, columnas anchas y grafos), menciona las vectoriales, explica qué se cede a cambio de escalar y termina con la regla que más ahorra dolores: relacional por defecto, y otra familia solo cuando el patrón de acceso lo pide.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué nació NoSQL: escala horizontal, esquemas flexibles y datos que no son tablas

Café Ejemplo tiene seis sucursales y 1.800 pedidos en un trimestre: cabe en un archivo de 176 KB y cualquier base relacional lo mueve sin esfuerzo. Imagina ahora que la cadena lanza una aplicación y pasa a tener millones de clientes, cada uno con un carrito que cambia cada pocos segundos, y que la aplicación debe responder en milisegundos aunque se caiga un servidor.

> **Imagínalo así.** Una cocina que se queda chica se puede resolver de dos maneras. La primera es **comprar una cocina más grande**, con más hornos y un jefe de cocina mejor pagado: es **escalar en vertical** (*scale up*), y tiene un techo y un precio que sube más rápido que la capacidad. La segunda es **abrir más cocinas iguales** y repartir los pedidos entre ellas: es **escalar en horizontal** (*scale out*), casi sin techo y con hardware común. Pero ahora hay que decidir a qué cocina va cada pedido, y un plato que necesite ingredientes de dos cocinas se vuelve complicado. Las bases NoSQL nacieron para la segunda opción.

Una base relacional corriente vive en un solo servidor, donde un `JOIN` o una transacción ocurren en la misma máquina. Repartirla entre varias es posible, pero cada `JOIN` entre máquinas distintas cruza la red y cada transacción exige que varias se pongan de acuerdo. A principios de los 2000, las empresas con más tráfico de Internet toparon con ese límite y escribieron sus propias bases, con menos garantías y más escala. Dos artículos marcaron el rumbo: **Bigtable**, de Google (Chang y colegas, 2006), y **Dynamo**, de Amazon (DeCandia y colegas, 2007). El término **NoSQL** se difundió en 2009, cuando un grupo de desarrolladores organizó en San Francisco una reunión sobre «bases de datos distribuidas, no relacionales» y necesitaba una etiqueta corta para el evento. Hoy se lee como «*not only SQL*» (no solo SQL): varias de estas bases terminaron ofreciendo lenguajes parecidos a **SQL** (*Structured Query Language*).

Las razones para salirse del modelo relacional fueron tres, y conviene separarlas porque no siempre van juntas:

- **Escala horizontal** (*horizontal scaling*): repartir los datos entre muchas máquinas y poder agregar más cuando haga falta.
- **Esquema flexible** (*flexible schema*): guardar datos cuya forma cambia de un registro a otro, sin migrar una tabla entera cada vez.
- **Datos que no son tablas**: un documento anidado, un grafo de amistades, un carrito que vive minutos.

A cambio, cada familia cedió algo: casi siempre los `JOIN` generales, muchas veces las transacciones que tocan varios registros y, en algunas, la garantía de leer siempre el dato más reciente. Por eso el modelado es distinto: si no puedes reunir datos al leer, tienes que guardarlos ya reunidos. Este capítulo recorre cuatro familias: documentos, clave-valor, columnas anchas y grafos.

*Diagrama: **Cuatro familias NoSQL con un mismo dato de la cafetería.** Cuatro columnas, cada una con la forma del dato y una consulta típica: un documento anidado (la categoría Café con sus productos), una clave con su valor (`carrito:15` y su hash), una partición ordenada (los pedidos de un cliente, del más reciente al más antiguo) y un grafo (clientes que apuntan a los productos que compraron). Una quinta caja nombra las bases vectoriales.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-1))

«NoSQL» no significa «sin esquema»: el esquema vive más en la aplicación que en la base. Tampoco significa «sin transacciones»: MongoDB ofrece transacciones de varios documentos desde la versión 4.0 (2018), con un costo en velocidad. Las ideas de la parte 3 (índices, planes, aislamiento) siguen valiendo; cambia qué se ofrece y a qué precio.

## Bases de documentos: incrustar o referenciar, con el menú de la cafetería en MongoDB

Una **base de documentos** (*document database*) guarda cada registro como un **documento** (*document*): una estructura **JSON** (*JavaScript Object Notation*) con campos, listas y documentos dentro de documentos. Los documentos se agrupan en **colecciones** (*collections*), que hacen el papel de las tablas, pero dos documentos de la misma colección no tienen que tener los mismos campos. **MongoDB** (2009) es el representante más usado; por dentro guarda los documentos en **BSON** (*Binary JSON*) y limita cada documento a 16 MiB.

Tomemos el menú. En la base relacional son tres tablas que se reúnen con `JOIN`: `categorias`, `productos` y la relación entre ellas. Para dibujar la pantalla del menú en la aplicación, hay que leer una categoría y todos sus productos. Un documento por categoría, con los productos **incrustados** (*embedded*), lo resuelve en una lectura:

```
{
  "_id": 5,
  "nombre": "Café",
  "ruta": "Bebidas > Bebidas calientes > Café",
  "productos": [
    {"id": 1, "nombre": "Espresso",  "precio": 1.75, "activo": true},
    {"id": 3, "nombre": "Capuchino", "precio": 2.75, "activo": true}
  ]
}
```

(Se abrevia: la categoría Café tiene cinco productos.) Cada documento lleva la **ruta** completa de su categoría, porque en este modelo el árbol de categorías que en SQL recorría una consulta recursiva (capítulo 5) se copia dentro de cada documento. Eso es **desnormalizar** a propósito, como se vio en el [capítulo 8](https://aaramirez.github.io/bases-de-datos/08-normalizacion.html): la lectura se abarata y a cambio el mismo dato (el nombre de «Bebidas calientes») vive en varios lugares.

La decisión central del modelado en documentos es siempre la misma: para cada relación entre dos cosas, **incrustar** una dentro de la otra o **referenciarla** (*reference*) por su identificador, como una clave foránea. Los pedidos la muestran bien. Un pedido con sus líneas incrustadas es un documento natural, porque las líneas nunca se leen sin su pedido y no pasan de unas pocas por pedido (en la base, entre 1 y 4):

```
{
  "_id": 1002, "sucursal_id": 1, "cliente_id": 42, "empleado_id": 10,
  "fecha": "2026-01-01T16:29:44", "estado": "pagado",
  "lineas": [
    {"producto_id": 3,  "nombre": "Capuchino",           "cantidad": 1, "precio_unitario": 2.50},
    {"producto_id": 13, "nombre": "Croissant",           "cantidad": 1, "precio_unitario": 1.75},
    {"producto_id": 14, "nombre": "Pastel de zanahoria", "cantidad": 1, "precio_unitario": 3.50},
    {"producto_id": 19, "nombre": "Sándwich de pavo",    "cantidad": 1, "precio_unitario": 4.50}
  ]
}
```

Fíjate en que cada línea guarda el `precio_unitario` del momento, igual que `detalle_pedido` en la base relacional: el Capuchino costaba 2,50 hasta febrero y 2,75 desde marzo, y el pedido no debe cambiar cuando cambia el menú. Queda el `nombre`: ¿se copia dentro de la línea (incrustar el producto) o la línea guarda solo `producto_id` y el nombre se busca en el menú (referenciar)?

*Diagrama: **Incrustar o referenciar el producto dentro del pedido.** Dos columnas. A la izquierda, el pedido 1002 con el nombre de cada producto copiado en sus líneas: una lectura devuelve todo, pero renombrar el Capuchino obliga a reescribir los 344 pedidos que lo contienen. A la derecha, el pedido con solo `producto_id` y el menú aparte: renombrar es una escritura, pero mostrar el pedido exige una lectura del pedido y otra de las categorías de sus productos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-2))

Las reglas prácticas de las guías de modelado de MongoDB:

- **Incrusta** cuando los datos se leen juntos, la relación es de uno a pocos y lo incrustado no crece sin límite ni se consulta por separado.
- **Referencia** cuando el dato cambia por su cuenta y lo comparten muchos documentos (el producto), cuando la lista puede crecer sin tope (todos los pedidos de un cliente dentro del cliente rompería el límite de 16 MiB) o cuando se consulta suelto con frecuencia.
- Lo que cambia poco se copia sin culpa; lo que cambia a menudo y debe verse igual en todas partes se referencia.

El laboratorio mide exactamente esa disyuntiva con los datos de la cafetería: elige una operación y cuenta cuántos documentos se leen o se escriben en cada modelo.

> **Laboratorio interactivo: Incrustar o referenciar: modela los pedidos como documentos de las dos maneras y compara las consultas y las actualizaciones**
>
> Elige una operación y mira, en cada modelo, qué documentos toca y cuántos son. El modelo A copia el nombre del producto dentro de cada línea; el B guarda solo el identificador y lo busca en el menú. Empieza con «Mostrar el pedido 1002» (gana A) y sigue con «Renombrar el Capuchino» (gana B). Después mueve el deslizador de la mezcla de trabajo, que dice cuántas veces se muestra un pedido por cada renombrado, y busca el punto en que el ganador cambia: ninguno gana en todo, y por eso se modela a partir de las consultas que más se hacen.
>
> Los datos son los de la cafetería: el Capuchino está en 344 de los 1.800 pedidos. «Documentos leídos o escritos» es el trabajo de la base; no incluye el tiempo de red ni los índices.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-lab-1

Dos advertencias. MongoDB tiene un operador de reunión, `$lookup`, al estilo de un `JOIN`, pero cuesta más que leer un documento y no conviene en el camino más frecuente. Y «sin esquema» es una trampa si nadie lo vigila: MongoDB permite declarar una **validación de esquema** (*schema validation*) con JSON Schema para exigir campos y tipos, y en producción conviene usarla.

### Práctica (en la terminal): El menú como documentos: construye la colección con MongoDB simulado y hazle consultas

Vas a leer las categorías y los productos de tu base `cafeteria.db`, armar con ellos un documento por categoría y preguntar con el lenguaje de consulta de MongoDB. Usas `mongomock`, un paquete de Python que imita MongoDB en memoria, así que no instalas ningún servidor. Necesitas la carpeta `bd` con `cafeteria.db` del capítulo 1. Primero crea el entorno virtual e instala los paquetes (las tres prácticas de este capítulo lo reutilizan). En Windows no se «activa» el entorno: la política de ejecución de PowerShell suele bloquear el script de activación, así que se llama directamente al `python` del entorno, `.venv\Scripts\python`:

```
# Windows (PowerShell)
cd $HOME\bd
python -m venv .venv
.venv\Scripts\python -m pip install mongomock fakeredis networkx

# macOS y Linux
cd ~/bd
python3 -m venv .venv
source .venv/bin/activate
pip install mongomock fakeredis networkx
```

Guarda el siguiente programa como `menu_mongo.py` en la carpeta `bd`:

```
import json
import sqlite3

import mongomock

origen = sqlite3.connect("cafeteria.db")
cafe = mongomock.MongoClient().cafe

def ruta(cat_id):
    nombres = []
    while cat_id is not None:
        nombre, padre = origen.execute(
            "SELECT nombre, padre_id FROM categorias WHERE id = ?", (cat_id,)).fetchone()
        nombres.insert(0, nombre)
        cat_id = padre
    return " > ".join(nombres)

# Un documento por categoría con sus productos incrustados
for cat_id, nombre in origen.execute(
        "SELECT id, nombre FROM categorias WHERE id IN (SELECT categoria_id FROM productos)").fetchall():
    productos = [{"id": i, "nombre": n, "precio": p, "activo": bool(a)}
                 for i, n, p, a in origen.execute(
                     "SELECT id, nombre, precio, activo FROM productos WHERE categoria_id = ? ORDER BY id",
                     (cat_id,))]
    cafe.menu.insert_one({"_id": cat_id, "nombre": nombre, "ruta": ruta(cat_id), "productos": productos})

print("documentos en el menú:", cafe.menu.count_documents({}))
print(json.dumps(cafe.menu.find_one({"nombre": "Café"}), ensure_ascii=False, indent=2))

# Una sola lectura trae la categoría con todo lo que hay que mostrar
doc = cafe.menu.find_one({"productos.nombre": "Capuchino"})
print("Capuchino está en:", doc["ruta"])

# Cambiar un precio: se toca un elemento dentro de un solo documento
cafe.menu.update_one({"productos.nombre": "Capuchino"}, {"$set": {"productos.$.precio": 3.00}})
doc = cafe.menu.find_one({"nombre": "Café"})
print("precio del Capuchino ahora:", [p["precio"] for p in doc["productos"] if p["nombre"] == "Capuchino"][0])

# Agregación: el precio promedio de los productos activos de cada categoría
for fila in cafe.menu.aggregate([
        {"$unwind": "$productos"},
        {"$match": {"productos.activo": True}},
        {"$group": {"_id": "$ruta", "promedio": {"$avg": "$productos.precio"}, "productos": {"$sum": 1}}},
        {"$sort": {"_id": 1}}]):
    print(f'{fila["_id"]:<48} {fila["productos"]} productos, promedio {fila["promedio"]:.2f}')
```

```
# Windows (PowerShell)
.venv\Scripts\python menu_mongo.py

# macOS y Linux
python3 menu_mongo.py
```

1. Mira el documento de la categoría Café: ¿cuántos productos incrusta y qué campo trae de más respecto de la tabla `categorias`?
2. Cambia en el programa el producto del `update_one` por otro y vuelve a correrlo.
3. Cuenta los documentos de la colección y compáralos con las filas de `categorias`.

**Qué observar:** que la colección tiene 6 documentos y no 8, porque «Bebidas» y «Comida» no tienen productos propios; que el documento de Café trae la `ruta` completa, un dato que en SQL habría salido de una consulta recursiva; que cambiar el precio es una sola operación sobre un documento; y que la agregación hace lo que un `GROUP BY` con `AVG`, con otra sintaxis (el Quiche descontinuado no entra en el promedio de «Salados»: el filtro `activo` hace de `WHERE`). `mongomock` imita las operaciones de MongoDB, no su rendimiento ni sus índices.

## Clave-valor: Redis y el carrito de compras (el uso como caché está en Backend y APIs)

La familia más simple guarda un valor por cada **clave** (*key*), como un diccionario gigante: dame lo que está en `carrito:15`. No hay consultas por contenido: solo se puede preguntar por la clave exacta, y eso es lo que permite responder en microsegundos, porque no hay nada que buscar. **Redis** (2009) es el ejemplo más conocido. Guarda todo en memoria (con copias periódicas en disco para no perderlo todo si el servidor se reinicia) y sus valores no son solo texto: pueden ser **hashes** (un mapa de campos a valores), listas, conjuntos, conjuntos ordenados y flujos. Desde 2024 existe también **Valkey**, una bifurcación abierta mantenida por la Linux Foundation y compatible con los mismos comandos.

El caso de uso que la cafetería necesita es el **carrito de la aplicación**: un cliente agrega productos, los quita y, a la hora de pagar, el carrito se convierte en un pedido. Es un dato que cambia muy seguido, que solo se lee por el dueño y que, si se abandona, debe desaparecer solo. Ninguna de esas tres cosas pide una tabla. Se modela como un hash: la clave es `carrito:15` (el carrito del cliente 15), cada campo es un `producto_id` y el valor es la cantidad.

```
HSET carrito:15 3 1          # un Capuchino (producto 3)
HINCRBY carrito:15 3 1       # otro más: ahora son 2
HSET carrito:15 13 1         # un Croissant (producto 13)
EXPIRE carrito:15 86400      # se borra solo en 24 horas
HGETALL carrito:15           # {3: 2, 13: 1}
HDEL carrito:15 13           # quitó el Croissant
DEL carrito:15               # pagó: el carrito ya no existe
```

*Diagrama: **El carrito como un hash de Redis.** A la izquierda, la clave `carrito:15`. En el centro, el hash con dos campos: el producto 3 con cantidad 2 y el producto 13 con cantidad 1. A la derecha, los comandos que cambian el hash (`HSET`, `HINCRBY`, `HDEL`) y el reloj de `EXPIRE`, que cuenta hacia atrás desde 86.400 segundos y borra la clave al llegar a cero. Abajo, la tabla relacional equivalente, con una fila por producto y una tarea que borra los carritos viejos.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-3))

Tres propiedades lo hacen mejor que una tabla para este caso. Cada comando es **atómico** (*atomic*): `HINCRBY` suma sin que otro cliente pueda intercalarse entre la lectura y la escritura (el mismo problema que el `contador++` del [curso de sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html), resuelto dentro del servidor, que ejecuta los comandos de uno en uno). El **tiempo de vida** (*time to live*, TTL) borra los carritos abandonados sin una tarea de limpieza. La lectura es una sola operación en memoria.

El precio también se paga. No hay `WHERE`: si mañana quieres «todos los carritos que contienen un Capuchino», tienes que haber guardado además un índice a mano (un conjunto `con_producto:3` con los clientes), o recorrer todas las claves. Una transacción de Redis (`MULTI` y `EXEC`) agrupa comandos para ejecutarlos juntos, pero no se deshace sola si uno falla: no es el `ROLLBACK` que conoces. Y como todo vive en memoria (*RAM*, memoria de acceso aleatorio), el volumen que cabe lo fija su tamaño. Redis también se usa mucho como **caché** delante de una base relacional: eso está en [Backend y APIs](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html).

### Práctica (en la terminal): El carrito de la cafetería en un hash de Redis simulado

Vas a repetir los comandos del carrito con `fakeredis`, un paquete de Python que se comporta como un servidor Redis en memoria. Usa el mismo entorno virtual de la práctica anterior (si abriste otra terminal, actívalo de nuevo). Guarda el programa como `carrito_redis.py` en la carpeta `bd`:

```
import fakeredis

r = fakeredis.FakeRedis(decode_responses=True)
clave = "carrito:15"                      # el carrito de la cliente 15

r.hset(clave, "3", 1)                     # un Capuchino (producto 3)
r.hincrby(clave, "3", 1)                  # otro más: ahora son 2
r.hset(clave, "13", 1)                    # un Croissant (producto 13)
r.expire(clave, 86400)                    # el carrito se borra solo en 24 horas

print("carrito:", r.hgetall(clave))
print("unidades de Capuchino:", r.hget(clave, "3"))
print("segundos de vida (aprox.):", r.ttl(clave))

r.hdel(clave, "13")                       # quitó el Croissant
print("después de quitar el croissant:", r.hgetall(clave))

r.delete(clave)                           # pagó: el carrito ya no existe
print("¿existe todavía?", r.exists(clave))
print("claves que empiezan con carrito:", r.keys("carrito:*"))
```

```
# Windows (PowerShell)
.venv\Scripts\python carrito_redis.py

# macOS y Linux
python3 carrito_redis.py
```

1. Lee la primera línea que imprime y compárala con los comandos de arriba.
2. Cambia `86400` por `5`, agrega `import time` y `time.sleep(6)` antes del primer `print`, y mira qué devuelve `hgetall`.

**Qué observar:** que el carrito es `{'3': '2', '13': '1'}` (Redis guarda los números como texto), que `HINCRBY` sumó sin leer antes el valor, que el TTL arranca en 86.400 y baja con el tiempo, y que al esperar más que el TTL el carrito aparece vacío sin que nadie lo borre. Nota lo que **no** hay: ninguna consulta del tipo «dame los carritos con Capuchino».

## Columnas anchas: Cassandra y las tablas diseñadas para una consulta

**Apache Cassandra** nació en Facebook (Avinash Lakshman y Prashant Malik), se publicó como código abierto en 2008 y es proyecto de Apache desde 2010. Mezcla las ideas de los dos artículos de la sección 1: el modelo de datos de Bigtable y la arquitectura sin jefe de Dynamo. Sus máquinas forman un **anillo** (*ring*) en el que todas valen lo mismo, no hay un servidor principal que pueda caerse, y cada dato se guarda en varias máquinas (el **factor de replicación**, *replication factor*, típicamente 3). Su lenguaje, **CQL** (*Cassandra Query Language*), se parece a SQL a propósito, pero es mucho más restrictivo, y esa restricción es la lección del modelado.

Una tabla de Cassandra tiene una **clave primaria** formada por dos partes:

- La **clave de partición** (*partition key*) decide en qué máquinas vive la fila: Cassandra calcula una función *hash* de ella y el resultado señala un lugar del anillo. Todas las filas con la misma clave de partición viven juntas, en la misma **partición**.
- Las **columnas de agrupamiento** (*clustering columns*) ordenan las filas dentro de la partición, en disco, en el orden elegido.

La consecuencia es una regla dura: **toda consulta debe dar la clave de partición completa con igualdad**, porque es lo único que le dice al sistema a qué máquinas ir. Sin ella, Cassandra tendría que preguntar a todas, y por eso rechaza la consulta (o te deja forzarla con `ALLOW FILTERING`, que es lo mismo que decir «sé que será lenta»). No hay `JOIN`, no hay subconsultas y las agregaciones solo son razonables dentro de una partición. A cambio, leer una partición es leer un tramo contiguo ya ordenado, y escribir es muy barato: las escrituras se acumulan en memoria y en un registro de confirmación, y se vuelcan en archivos ordenados, el árbol **LSM** (*Log-Structured Merge*) del [capítulo 9](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html).

La pregunta «los últimos pedidos de un cliente» muestra el método. En SQL se hace con un índice sobre `cliente_id`; en Cassandra se diseña **la tabla para la consulta**:

```
CREATE TABLE pedidos_por_cliente (
  cliente_id  int,
  fecha       timestamp,
  pedido_id   int,
  sucursal_id int,
  estado      text,
  total       decimal,
  PRIMARY KEY ((cliente_id), fecha, pedido_id)
) WITH CLUSTERING ORDER BY (fecha DESC, pedido_id DESC);

SELECT fecha, pedido_id, total FROM pedidos_por_cliente
WHERE cliente_id = 15 LIMIT 5;
```

La clave de partición es `cliente_id` (los dobles paréntesis la delimitan), la columna de agrupamiento es `fecha` en orden **descendente** y `pedido_id` desempata dos pedidos del mismo instante. La partición de la cliente 15 contiene sus 44 pedidos, el más reciente primero, de modo que `LIMIT 5` lee las cinco primeras filas del tramo, sin ordenar nada: ya están ordenadas.

*Diagrama: **Una partición de Cassandra.** A la izquierda, un anillo con cuatro máquinas; la clave de partición `cliente_id = 15` pasa por una función hash y apunta a una posición del anillo, atendida por tres máquinas (el factor de replicación). A la derecha, la partición de esa clave: una lista de filas ordenadas por `fecha` descendente (pedido 2800 del 31 de marzo, 2770 del 30 de marzo, y así hasta el pedido 1025 del 2 de enero), con la consulta `LIMIT 5` marcando las cinco primeras.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-4))

El precio es que **cada consulta nueva pide su propia tabla**. «Las ventas de una sucursal en un día» necesita otra, con `(sucursal_id, dia)` como clave de partición; «los productos de una categoría en orden alfabético», otra más. Los mismos datos se guardan varias veces, cada una ordenada para una pregunta. Es lo contrario de la normalización del capítulo 8, a propósito: el espacio en disco es barato y las lecturas rápidas son lo que se paga. Y la clave de partición no se puede elegir al azar: una partición que crece sin límite (todas las ventas de una sucursal desde que abrió) se vuelve enorme y desigual, y por eso se acostumbra incluir un cubo de tiempo (*time bucket*), como el día o el mes, en la clave. El laboratorio hace ese ejercicio.

> **Laboratorio interactivo: Diseño por consulta: escribe las tres consultas de la app y mira la tabla de Cassandra que necesita cada una**
>
> Para cada una de las tres consultas, elige las columnas de la clave de partición y las de agrupamiento, con su orden. El laboratorio revisa si Cassandra podría contestar la consulta con esa tabla y, si sí, dibuja cómo quedaría la partición con datos reales de la cafetería. Prueba una clave de partición que no coincide con la igualdad de la consulta y lee el motivo del rechazo.
>
> Cada consulta tiene su tabla: al terminar las tres, los mismos pedidos y productos quedan guardados tres veces, cada vez ordenados para una pregunta distinta. El simulador aplica las reglas de CQL de Cassandra 4: toda la clave de partición con igualdad, las columnas de agrupamiento en orden y sin saltarse ninguna, y el orden solo según el de la tabla (o su inverso).
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-lab-2

> **Un caso real.** Un servicio de mensajería de una red social guarda los mensajes de cada conversación en una tabla de Cassandra, con el identificador de la conversación como clave de partición y el instante, descendente, como agrupamiento: abrir una conversación es leer el comienzo de una partición. Cuando una conversación muy activa acumuló años de mensajes, su partición se volvió enorme y la latencia empeoró, así que el equipo agregó un cubo de tiempo a la clave. La clave de partición se elige al diseñar y es difícil de cambiar después.

## Grafos: nodos, aristas y consultas de caminos con Cypher

Algunos datos son, ante todo, **relaciones**: quién conoce a quién, qué cliente compró qué, por qué avenidas se llega de un barrio a otro. Una **base de grafos** (*graph database*) guarda el dato como lo dibujarías en una servilleta. En el modelo de **grafo de propiedades** (*property graph*), que es el más usado, hay **nodos** (*nodes*) con etiquetas y propiedades (`:Cliente {id: 30}`) y **relaciones** (*relationships*, o aristas) dirigidas, con tipo y propiedades (`:COMPRO`). Las ideas de grafos como objeto matemático (vértices, aristas, caminos) están en el curso de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/temario.html); aquí interesa guardarlos y recorrerlos.

El grafo de la cafetería que sirve de ejemplo une clientes con productos: `(:Cliente)-[:COMPRO]->(:Producto)`. Hay un nodo por cada cliente y por cada producto y una arista por cada pareja que compró (en un pedido pagado). Con los datos de la base son 81 nodos (60 clientes y 21 productos) y 650 aristas. El lenguaje de consulta más difundido es **Cypher**, el lenguaje de Neo4j (2007; Cypher apareció hacia 2011), y su idea es dibujar el patrón en texto, con paréntesis para los nodos y flechas para las relaciones:

```
MATCH (yo:Cliente {id: 30})-[:COMPRO]->(:Producto)<-[:COMPRO]-(otro:Cliente)-[:COMPRO]->(nuevo:Producto)
WHERE otro <> yo AND NOT (yo)-[:COMPRO]->(nuevo)
RETURN nuevo.nombre AS producto, count(DISTINCT otro) AS clientes
ORDER BY clientes DESC, producto
LIMIT 5
```

Se lee de izquierda a derecha como una frase: «yo compré un producto; otro cliente compró el mismo producto; ese otro cliente compró algo nuevo para mí». Es un camino de tres saltos, y la respuesta son los productos que más compran los clientes que se parecen a mí, que es la base de un «también te puede gustar».

*Diagrama: **El camino de tres saltos de la consulta.** Cuatro nodos de producto a la derecha y a la izquierda, y clientes en el medio. El cliente 30 (a la izquierda) está unido a Americano, Brownie, Café frío y Latte. Un segundo cliente, que compró Americano, está unido también al Capuchino. La flecha resaltada recorre cliente 30, Americano, el otro cliente y Capuchino: el Capuchino es una recomendación.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-5))

El equivalente en SQL se escribe con tres `JOIN` de la misma tabla de compras consigo misma, y vale la pena verlo completo porque pone en evidencia el costo:

```
WITH compras AS (
  SELECT DISTINCT p.cliente_id, d.producto_id
  FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
  WHERE p.estado = 'pagado' AND p.cliente_id IS NOT NULL)
SELECT pr.nombre, COUNT(DISTINCT otro.cliente_id) AS clientes
FROM compras yo
JOIN compras otro ON otro.producto_id = yo.producto_id AND otro.cliente_id <> yo.cliente_id
JOIN compras nuevo ON nuevo.cliente_id = otro.cliente_id
JOIN productos pr ON pr.id = nuevo.producto_id
WHERE yo.cliente_id = 30
  AND nuevo.producto_id NOT IN (SELECT producto_id FROM compras WHERE cliente_id = 30)
GROUP BY pr.id
ORDER BY clientes DESC, pr.nombre
LIMIT 5;
```

Con esta base, las dos consultas devuelven lo mismo: el Capuchino (44 clientes parecidos), el Croissant (40), el Espresso (38), el Sándwich de pavo (33) y la Empanada de queso (32). Si quitas el `DISTINCT` del `COUNT`, los números se inflan: es el «agregado que se multiplica» del capítulo 4, porque cada cliente parecido aparece una vez por cada producto que compartes con él. Compruébalo en el laboratorio, donde el mismo resultado sale de una búsqueda de caminos en JavaScript y de SQL real ejecutado en SQLite.

> **Laboratorio interactivo: Grafo de clientes: busca quién compró lo mismo que tú con una consulta de caminos y con el SQL equivalente**
>
> Elige un cliente. A la izquierda, el laboratorio recorre el grafo `(:Cliente)-[:COMPRO]->(:Producto)` en JavaScript, como lo haría Cypher, y a la derecha ejecuta en SQLite el SQL equivalente sobre la base de las cafeterías. Comprueba que los dos resultados coinciden, mira cuántos clientes y caminos toca el recorrido y desmarca el `DISTINCT` para ver cómo se inflan los conteos. El cliente 15 compró los 21 productos: no hay nada que recomendarle.
>
> La consulta Cypher del recuadro no se ejecuta en un motor de grafos: el laboratorio recorre el mismo patrón en JavaScript sobre las compras de pedidos pagados (650 aristas). El SQL sí se ejecuta de verdad sobre la base de la cafetería, y puedes editarlo. Con 58 clientes que compran, gana lo más vendido; un recomendador real pesaría más a los clientes más parecidos.
>
> Se usa en la página: https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-lab-3

¿Cuándo gana el grafo? Con tres saltos fijos, SQL funciona bien. La ventaja aparece cuando el **número de saltos no se conoce** («los clientes a distancia de hasta seis relaciones», «el camino más corto entre dos nodos») y la red es densa: una base de grafos guarda en cada nodo apuntadores directos a sus vecinos, así que seguir una relación no depende del tamaño total de la base, mientras que un `JOIN` busca en un índice en cada paso. Los usos típicos son las redes sociales, el fraude (anillos de cuentas conectadas) y las rutas. El organigrama de la cafetería es un grafo, y un `WITH RECURSIVE` lo recorre sin problemas ([capítulo 5](https://aaramirez.github.io/bases-de-datos/05-sql-avanzado.html)): para un árbol de pocos niveles no hace falta una base nueva. El SQL también se movió hacia aquí: el estándar de 2023 incorporó consultas sobre grafos de propiedades (SQL/PGQ, *SQL Property Graph Queries*) y en 2024 se publicó **GQL** (*Graph Query Language*, ISO/IEC 39075), un lenguaje de grafos estándar inspirado en Cypher.

### Práctica (en la terminal): El grafo de compras con NetworkX: la misma recomendación sin escribir un JOIN

Vas a construir el grafo de clientes y productos a partir de tu base y a recorrerlo en tres saltos con `networkx`, una biblioteca de Python para grafos. Es el mismo recorrido de la consulta Cypher, escrito con bucles. Usa el entorno de la primera práctica del capítulo. Guarda el programa como `grafo_compras.py` en la carpeta `bd`:

```
import sqlite3
from collections import Counter

import networkx as nx

db = sqlite3.connect("cafeteria.db")
G = nx.Graph()
for cliente_id, nombre in db.execute("SELECT id, nombre FROM clientes"):
    G.add_node(("cliente", cliente_id), nombre=nombre)
for producto_id, nombre in db.execute("SELECT id, nombre FROM productos"):
    G.add_node(("producto", producto_id), nombre=nombre)
# Una arista (:Cliente)-[:COMPRO]->(:Producto) por cada pareja que compró en un pedido pagado
for cliente_id, producto_id in db.execute("""
        SELECT DISTINCT p.cliente_id, d.producto_id
        FROM pedidos p JOIN detalle_pedido d ON d.pedido_id = p.id
        WHERE p.estado = 'pagado' AND p.cliente_id IS NOT NULL"""):
    G.add_edge(("cliente", cliente_id), ("producto", producto_id))

print("nodos:", G.number_of_nodes(), "aristas:", G.number_of_edges())

yo = ("cliente", 30)
mios = set(G[yo])
print(f"el cliente {yo[1]} compró:", sorted(G.nodes[p]["nombre"] for p in mios))

# Caminos de longitud 3: yo -> producto -> otro cliente -> producto nuevo
recomendados = Counter()
otros = {o for p in mios for o in G[p]} - {yo}     # clientes que compraron algo de lo mismo
for o in otros:
    for nuevo in set(G[o]) - mios:
        recomendados[nuevo] += 1

print(len(otros), "clientes compraron algo de lo mismo")
for nodo, n in sorted(recomendados.items(), key=lambda x: (-x[1], G.nodes[x[0]]["nombre"]))[:5]:
    print(f'{G.nodes[nodo]["nombre"]:<20} {n} clientes parecidos lo compraron')
```

```
# Windows (PowerShell)
.venv\Scripts\python grafo_compras.py

# macOS y Linux
python3 grafo_compras.py
```

1. Cambia el cliente 30 por el 28 y por el 15 y vuelve a correr.
2. Pega el SQL de esta sección en un editor de SQL (el laboratorio anterior o `sqlite3 cafeteria.db`) y compara los cinco productos.

**Qué observar:** que el grafo tiene 81 nodos y 650 aristas; que el cliente 30 compró cuatro productos (Americano, Brownie, Café frío y Latte) y que 53 clientes compraron algo de lo mismo; y que el resultado (Capuchino con 44, Croissant con 40, Espresso con 38) es idéntico al del SQL. Con el cliente 15, que compró los 21 productos, no sale ninguna recomendación. También se nota la limitación del ejemplo: con solo 58 clientes que compran, gana siempre lo más vendido; un recomendador real pondría más peso a los clientes más parecidos, no solo contaría.

## Bases vectoriales, en una sección (cómo se usan en RAG está en Aplicaciones con IA)

Una **base vectorial** (*vector database*) guarda **vectores** (*embeddings*): listas de cientos o miles de números que un modelo de aprendizaje automático calcula para representar el significado de un texto, una imagen o un producto, de modo que dos cosas parecidas dan vectores cercanos. La consulta no es «dame la fila con `id = 3`», sino «dame los diez vectores más cercanos a este»: una **búsqueda de vecinos más cercanos** (*nearest neighbor search*). En la cafetería serviría para encontrar productos parecidos al Capuchino a partir de su descripción.

Comparar un vector contra millones es caro, así que se usan índices **aproximados** que renuncian a la exactitud a cambio de velocidad; el más común es **HNSW** (*Hierarchical Navigable Small World*, Malkov y Yashunin), un grafo por capas por el que se navega de lo grueso a lo fino. Hay bases dedicadas (Milvus, Qdrant, Weaviate, Pinecone) y extensiones de las relacionales: **pgvector** agrega a PostgreSQL un tipo `vector` y un índice HNSW, y con pocos millones de vectores suele ser la opción más simple, porque el vector vive junto al resto de los datos. Lo que cuenta para elegir: una base vectorial responde a «lo parecido», no a «lo exacto», y su resultado es aproximado. Su uso estrella es recuperar documentos para que un modelo de lenguaje conteste con información propia (RAG, *Retrieval-Augmented Generation*, generación aumentada por recuperación), que está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html).

## Consistencia eventual y el teorema CAP en una sección (a fondo en Sistemas distribuidos)

Cuando una base reparte los datos en varias máquinas y guarda copias, surge una pregunta que en una sola máquina no existe: si escribes en una copia y lees de otra un instante después, ¿ves tu cambio? Algunas bases responden «siempre»: cada lectura trae el dato más reciente (**consistencia fuerte**, *strong consistency*). Otras responden «tarde o temprano»: las copias **convergen** si dejan de llegar cambios, pero durante un rato una lectura puede traer el valor viejo (**consistencia eventual**, *eventual consistency*). Werner Vogels, de Amazon, popularizó el término en 2008.

*Diagrama: **Consistencia eventual con tres copias.** Cuatro participantes: la aplicación y las réplicas A, B y C de un carrito. ① La aplicación escribe «Capuchino: 2» en la réplica A. ② A confirma enseguida. ③ A avisa a B y a C, pero el mensaje a C tarda. ④ Una lectura que cae en C devuelve el carrito viejo. ⑤ El aviso llega a C. ⑥ Una nueva lectura en C devuelve «Capuchino: 2». Debajo, la regla del quórum (*quorum*: el mínimo de copias que deben participar en una operación): con N = 3 copias, escribir en W = 2 y leer de R = 2 garantiza que la lectura toca al menos una copia con la escritura, porque R + W > N.* ([ver el diagrama](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html#13-diagrama-6))

Cassandra y DynamoDB (el servicio de base clave-valor de Amazon, descendiente de Dynamo) dejan elegir. En Cassandra, cada operación indica cuántas copias deben responder: una (`ONE`), la mayoría (`QUORUM`) o todas (`ALL`). Con tres copias, escribir y leer con `QUORUM` obliga a que se solapen en al menos una copia, y la lectura ve la última escritura; con `ONE` y `ONE` es más rápido y puede devolver un dato viejo. Es una perilla entre rapidez y frescura, y cada operación la gira según lo que le importe: un carrito tolera un dato levemente viejo; el saldo de una cuenta, no.

El **teorema CAP** (de *Consistency, Availability, Partition tolerance*) pone nombre a un límite. Eric Brewer lo planteó como conjetura en 2000 y Seth Gilbert y Nancy Lynch lo demostraron en 2002. Dice que, ante una **partición de red** (*network partition*: máquinas que están vivas pero no se pueden hablar), un sistema debe elegir entre ser **consistente** (*consistent*: rechaza o espera para no devolver un dato viejo) o **disponible** (*available*: contesta siempre, aunque sea con un dato que puede estar desactualizado). La «P» de partición no se elige: las redes fallan. Se suele leer mal como «de tres propiedades, elige dos»: la elección solo existe mientras hay una partición, y el resto del tiempo se puede tener ambas. Una extensión posterior, PACELC (Abadi, 2012), agrega la parte cotidiana: aun sin partición, hay que escoger entre menor latencia y mayor consistencia. El caso célebre de Dynamo es el carrito de compras de Amazon: «agregar al carrito» nunca debe rechazarse, y si dos copias divergen se reúnen con la unión de sus productos (con el defecto de que un producto quitado puede reaparecer). El tratamiento a fondo, con relojes, quórums y consenso, está en el curso de [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html).

## Cómo elegir: relacional por defecto, otra familia cuando el patrón de acceso lo pide

Con las cuatro familias a la vista, la regla práctica es la que anuncia el título. **Empieza por una base relacional**, y PostgreSQL es una elección excelente, por tres razones: el modelo relacional aguanta bien las preguntas que todavía no sabes que te harán (por eso se diseña desde las entidades), las transacciones y las restricciones del capítulo 6 y los siguientes te protegen de errores, y hoy una base relacional bien indexada, con su `jsonb`, sus vistas y sus extensiones, cubre la mayoría de los casos: un solo servidor potente atiende millones de filas y miles de consultas por segundo. Y el costo oculto de agregar otra base es real: dos sistemas que operar, respaldar, asegurar y mantener sincronizados.

Otra familia se justifica cuando **el patrón de acceso** lo pide con claridad:

| Si lo que necesitas es… | Considera | Porque |
|---|---|---|
| Leer y escribir por una clave, en microsegundos, con vencimiento | Clave-valor (Redis, Valkey) | No hay consulta que resolver: solo la clave |
| Un documento que se lee y escribe entero, con forma que cambia | Documentos (MongoDB) | Una lectura trae todo; el esquema se adapta |
| Escribir muchísimo, con disponibilidad en varias regiones | Columnas anchas (Cassandra) | Sin jefe, escalan escribiendo; el diseño por consulta lo permite |
| Recorrer relaciones de profundidad variable | Grafos (Neo4j) | Seguir una relación no depende del tamaño total |
| Buscar «lo parecido» | Vectorial (pgvector, Qdrant) | Búsqueda por cercanía |
| Ventas por sucursal, reuniones, informes, integridad | Relacional | Para eso nació |

Todas las razones hablan de **cómo se lee o se escribe**, ninguna de «qué moda es»: en NoSQL se **empieza por la lista de consultas** y de ella sale el esquema. Muchos sistemas reales usan una **persistencia políglota** (*polyglot persistence*): la base relacional es la fuente de verdad, Redis guarda los carritos y las sesiones, un índice de búsqueda atiende el buscador. Eso funciona mientras cada pieza tenga una razón clara.

> **En la práctica.** Antes de proponer una base nueva, escribe en una página las diez consultas más frecuentes de la aplicación, con su frecuencia, su latencia deseada y si leen o escriben. Si las diez se contestan bien con PostgreSQL y un índice, no hace falta otra base. Si hay una que no (el carrito, los mensajes, las recomendaciones), se prueba la familia que la resuelve con datos de verdad y se decide con la medición, no con la presentación del producto.

## La idea clave

En NoSQL el esquema se diseña **a partir de las consultas**, no de las entidades: primero cómo se lee, después cómo se guarda. Una **base de documentos** reúne en un solo documento lo que se lee junto y decide, relación por relación, entre incrustar y referenciar. **Clave-valor** (Redis) responde por clave exacta en microsegundos, con comandos atómicos y vencimiento, y no sabe buscar por contenido. **Cassandra** reparte las filas por la clave de partición y las ordena por las columnas de agrupamiento: cada consulta exige la clave de partición completa, y por eso cada consulta nueva tiene su propia tabla. **Los grafos** guardan relaciones y ganan cuando la profundidad del camino es variable. Las **vectoriales** buscan lo parecido. Todas cuestan algo: menos `JOIN`, menos transacciones o consistencia eventual, que el teorema CAP formula ante una partición de red. Salvo que el patrón de acceso lo pida con claridad, el punto de partida es una base relacional.

## Pruébate

### Pruébate

- **¿Qué tres motivos llevaron a crear las bases NoSQL?**
  Respuesta: La escala horizontal (repartir los datos entre muchas máquinas), el esquema flexible (registros de forma variable) y los datos que no son tablas (documentos anidados, grafos, carritos). A cambio cada familia cedió algo, casi siempre los JOIN generales o las transacciones de varios registros.
- **Si el nombre del producto está copiado en cada línea de pedido, ¿cuántos documentos hay que reescribir para renombrar el Capuchino?**
  Respuesta: 345: los 344 pedidos que lo contienen más el documento del menú. Con solo el `producto_id` en las líneas, basta una escritura en el menú.
- **¿Por qué Cassandra rechaza `SELECT * FROM pedidos_por_cliente WHERE sucursal_id = 3`?**
  Respuesta: Porque la clave de partición es `cliente_id` y toda consulta debe darla completa con igualdad: sin ella, el sistema tendría que preguntar a todas las máquinas. Se resuelve con otra tabla cuya clave de partición sea `sucursal_id`, o con `ALLOW FILTERING` si se acepta una consulta lenta.
- **¿Qué dice el teorema CAP, y por qué no es «elige dos de tres»?**
  Respuesta: Que ante una partición de red hay que elegir entre consistencia (no devolver datos viejos) y disponibilidad (contestar siempre). La partición no se elige, y fuera de ella se pueden tener ambas; por eso la elección solo existe durante la partición.
- **¿Cuándo es mejor un grafo que SQL para «quién compró lo mismo que yo»?**
  Respuesta: Cuando el número de saltos es variable o grande y la red es densa: la base de grafos sigue apuntadores directos y su costo no depende del tamaño total. Con tres saltos fijos y pocos datos, SQL con tres JOIN rinde bien.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **hashing consistente** (*consistent hashing*) y cómo reparte Cassandra las claves de partición entre las máquinas del anillo cuando se agrega o se quita una?
   Pista: busca «consistent hashing Karger 1997 virtual nodes Cassandra».
2. ¿Qué son las *tombstones* (marcas de borrado) de Cassandra, por qué un borrado masivo puede volver lentas las lecturas y qué hace la compactación de SSTables?
   Pista: busca «Cassandra tombstones compaction SSTable delete».
3. ¿Qué diferencia hay entre las copias de Redis (*RDB* y *AOF*) para no perder datos, y qué se pierde con cada una si el servidor se cae?
   Pista: busca «Redis persistence RDB AOF».
4. ¿Cómo logra Spanner transacciones serializables entre regiones, y qué papel juega TrueTime?
   Pista: busca «Spanner TrueTime external consistency commit wait».
5. ¿Cómo funciona el índice HNSW de una base vectorial y qué parámetros (`m`, `ef_construction`, `ef_search`) cambian su velocidad y su precisión?
   Pista: busca «HNSW Malkov Yashunin pgvector parameters».

## Para saber más

### Para saber más

- [Documentación de MongoDB: modelado de datos](https://www.mongodb.com/docs/manual/data-modeling/) · incrustar o referenciar, con patrones de diseño, en inglés
- [Documentación de Redis: tipos de datos](https://redis.io/docs/latest/develop/data-types/) · hashes, listas, conjuntos y su costo, en inglés
- [Documentación de Cassandra: modelado de datos](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html) · del diagrama de consultas a las tablas, en inglés
- [Dynamo: el almacén clave-valor de alta disponibilidad de Amazon](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) · el artículo de DeCandia y colegas (2007), en inglés
- [Manual de Cypher de Neo4j](https://neo4j.com/docs/cypher-manual/current/) · el lenguaje de consultas de grafos, en inglés
- [Werner Vogels, «Eventually Consistent»](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html) · la consistencia eventual explicada por quien la popularizó, en inglés
