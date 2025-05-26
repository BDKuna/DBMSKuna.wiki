## ⚙️ Descripción General
El Extendible Hash Tree (EHTree) implementa una variante de hashing dinámico donde la cantidad de buckets crece de forma controlada a medida que se presentan colisiones. El índice está estructurado como un árbol binario de prefijos de bits del hash de la clave. Cada hoja del árbol apunta a un bucket en disco, con capacidad limitada y soporte para overflow chaining cuando se alcanza la máxima profundidad.
### Componentes:
* `TreeNode`: Nodo interno o hoja con prefijos binarios que guían la inserción.

* `Bucket`: Almacena físicamente registros `Record(key, pointer)`, con soporte para encadenamiento.

* `FileManager`: Maneja acceso, creación y escritura de buckets físicos en archivo `.db`.

* `self.root`: Nodo raíz del árbol de prefijos, persistido en un archivo `.tree`.

### Flujo básico de operaciones:
* Hashing: Se calcula un hash SHA-256 (para strings) o `hash()` (otros) de la clave.

* Indexación: Se obtiene el prefijo binario del hash y se navega por el árbol hasta una hoja.

* Bucket: Se accede al bucket correspondiente y se realiza la operación solicitada.

## 🔍 search(key):
Busca una clave exacta en el índice y devuelve su posición en el archivo de datos si existe.
### Proceso:
1. Generar el hash binario de la clave (`_hash_bits`).

2. Navegar por el árbol usando los bits hasta llegar a una hoja (`_find_leaf_node`).

3. Cargar el bucket correspondiente.

4. Buscar la clave de forma secuencial en el bucket y sus posibles overflow buckets.

```
def search(self, key) -> list[int]:
    bits = self._hash_bits(key)
    leaf = self._find_leaf_node(bits)
    r = self.fm.load_bucket(leaf.bucket_id).search(key)
    return [] if r is None else [r.pointer]
```
⚡ Operación eficiente en promedio (O(1)), pero puede degradarse si hay muchos buckets encadenados por overflow.


## ❌ remove
Elimina un registro asociado a una clave si existe. La eliminación es lógica y actualiza el archivo.
### Pasos:
1. Se calcula el hash de la clave y se ubica el bucket correspondiente.

2. Se elimina el `Record` dentro del bucket y se guarda.

3. Si la clave se encuentra en un bucket de overflow que queda vacío, se recicla y se actualiza el enlace.

```
def delete(self, key):
    bits = self._hash_bits(key)
    leaf = self._find_leaf_node(bits)
    b = self.fm.load_bucket(leaf.bucket_id)
    if b.delete(key):
        self._save_tree()
```
♻️ Soporta reciclaje de buckets vacíos en overflow, pero no realiza merge ni reequilibrado del árbol.

## ➕ add(key, pos):
Inserta un nuevo registro en el índice, con clave `key` y posición física `pos`.
### Comportamiento:
* Si el bucket tiene espacio, se inserta directamente.

* Si está lleno:
> Si no alcanzó la profundidad máxima: se realiza split del nodo hoja (se crea un nuevo bit de profundidad y se redistribuyen los registros).
> Si está al límite (`max_depth`): se encadena un nuevo bucket de overflow.

```
def insert(self, pointer, key):
    ...
    if b.insert(rec): return
    if leaf.level >= self.max_depth:
        # encadenar overflow
    else:
        self._split_leaf(leaf, new_rec=rec)
```
📌 Esta inserción puede implicar una reestructuración parcial del árbol y la creación de nuevos buckets físicos.


## 🔎 rangeSearch(lo, hi)
Busca todos los registros cuyas claves estén dentro del rango `[lo, hi]`.

### Implementación:
* No utiliza el árbol ni los buckets de forma estructurada.
* Se realiza un recorrido completo del índice (`get_all`) y se filtra en memoria.

```
for rec in self.get_all():
    if lo <= rec.key <= hi:
        out.append(rec.pointer)
```
Esta implementación es costosa `O(n)`, ya que recorre todos los registros. Incluida solo por compatibilidad con el sistema general y pruebas.

## ⚠️ Limitaciones y Observaciones de Rendimiento

### 📊 Variabilidad en el rendimiento de inserciones
Los gráficos de rendimiento muestran que el Extendible Hash Tree (línea verde) presenta picos significativos de tiempo y lecturas de memoria durante las inserciones. Esto ocurre por varios factores inherentes al diseño dinámico y persistente del índice:

### 🔁 Costos por splits y rehashing
Cuando un bucket se llena, se realiza un split del nodo hoja en el árbol de prefijos, lo que implica
* Creación de nuevos nodos (`TreeNode`) en el árbol.
* Redistribución de todos los registros en buckets nuevos.
* Escritura de múltiples buckets en disco (lecturas/escrituras intensivas).

Estos eventos causan los picos observados en:
* Figura: Comparación de lecturas de memoria por inserción entre B+Tree, AVL y EHTree. Se observa mayor variabilidad en el hash extendible debido a splits y acceso a buckets encadenados.

### 💾 Persistencia y acceso a disco
Cada operación de inserción, búsqueda o eliminación implica:
* Lectura/escritura del bucket en disco mediante `FileManager`.
* Actualización del árbol (`.tree`) cuando hay cambios estructurales.
Esto introduce una sobrecarga por I/O que no está presente en estructuras puramente en memoria.

### ♻️ Encadenamiento en profundidad máxima
* Si un bucket se llena y el nodo hoja ha alcanzado `max_depth`, se aplica overflow chaining.
* Esta estrategia puede derivar en búsquedas lineales dentro de la cadena de buckets si hay muchas colisiones.
* Aunque no se ve inmediatamente en los tiempos, la segunda gráfica muestra picos aleatorios de lecturas, probablemente asociados a accesos a buckets encadenados.


## 📋 Resumen de operaciones – Extendible Hash Tree (EHTree)


Operación | Tiempo esperado | ¿Soporta duplicados? | Observación
-- | -- | -- | --
🔍 search(key) | O(1) promedio  O(d) en overflow | ❌ No | Se navega por el árbol usando bits del hash. Puede degradarse con buckets encadenados.
❌ remove(key) | O(1) promedio | ❌ No | Se borra del bucket correspondiente. Si el overflow queda vacío, se recicla.
➕ add(key, pos) | O(1) promedio  O(n) con split | ❌ No | Inserción eficiente salvo cuando hay desbordes que disparan splits o encadenamiento.
🔎 rangeSearch(lo, hi) | O(n) | ✅ Sí | No usa el índice. Se hace un recorrido completo y filtrado en memoria.

ℹ️ `d` representa la longitud de la cadena de overflow buckets en caso de colisiones.


