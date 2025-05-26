## ⚙️ General description:
El índice R-Tree se utiliza para gestionar datos espaciales bidimensionales (2D) dentro del sistema de base de datos. Su implementación en este proyecto está basada en la librería `rtree`, , con integración personalizada a:

- Archivos físicos usando `RecordFile`
- Parser SQL y DBManager
- Clases auxiliares como `Point`, `MBR`, `Circle`

Cada entrada en el índice se representa como una bounding box (MBR), incluso para puntos individuales, lo que permite búsquedas espaciales eficientes, como:
- Búsquedas puntuales (`search`)

- Rangos definidos por rectángulos (`rangeSearch(MBR)`)

- Búsqueda circular (`rangeSearch(Circle)`)

- Búsqueda de vecinos más cercanos (`knnSearch`)

Además se maneja persistencia para esta implementación. 

## 🔍 search(key):
Devuelve una lista con la posición del registro cuyo punto coincida exactamente con `key`.
### Funcionamiento:
* Se convierte la clave a una tupla `(x, y)` usando `_parse_key.`

* Se accede al diccionario interno `_key_to_pos` para obtener la posición asociada. 

```python
def search(self, key) -> list[int]:
   pos = self._key_to_pos.get(key)
   return [] if pos is None else [pos]
```


## ❌ remove(key):
Elimina la entrada asociada al `key` si existe, tanto del índice R-Tree como del mapeo interno.

### Pasos:
1. Se busca la posición del registro asociado.

2. Se elimina del R-Tree usando `self.idx.delete`.

3. Se remueve del diccionario `_key_to_pos`.

```python
def delete(self, key) -> bool:
    pos = self._key_to_pos.get(key)
    ...
    self.idx.delete(pos, bbox)
    del self._key_to_pos[key]
```

⚠️ No elimina físicamente el registro en el archivo de datos, solo desvincula su entrada del índice.

## ➕ add(key, pos):
Inserta un nuevo punto 2D en el índice espacial, donde `key` es un `Point`, `tuple` o `str `y `pos `es la posición física del registro.
### Funcionamiento:

* El punto se convierte en su bounding box `(x, y, x, y)`.

* Se indexa en el R-Tree bajo la posición.

* Se actualiza `_key_to_pos` para permitir búsquedas exactas posteriores.

```python
def insert(self, key, pos):
    x, y = self._parse_key(key)
    bbox = (x, y, x, y)
    self.idx.insert(pos, bbox)
    self._key_to_pos[key] = pos
```

## 🔎 rangeSearch (region):
Realiza una búsqueda espacial. La región puede ser:
* Un MBR rectangular

* Un Circle definido por radio y centro 

### Caso MBR:
 Se usa `self.idx.intersection(region.bounds())` para obtener candidatos.
### Caso Circle:
Se obtiene el MBR que contiene el círculo. Luego se filtran manualmente los puntos que realmente están dentro del círculo.
```python
if isinstance(region, MBR):
    return list(self.idx.intersection(region.bounds()))
elif isinstance(region, Circle):
    cand = list(self.idx.intersection(region.mbr()))
    ...
    if region.contains(x, y):
        res.append(pos)
```
## 📍 knnSearch(x, y, k):

Devuelve los `k` registros más cercanos al punto `(x, y)` usando búsqueda espacial por proximidad.

### Funcionamiento:
* Se define el punto objetivo como un bounding box degenerado `(x, y, x, y)`.

* La función `nearest()` de la librería `rtree` busca los `k` elementos más cercanos a ese punto.

* Internamente, la librería realiza una búsqueda eficiente basada en el árbol R* y heurísticas de proximidad geométrica.

```python
def knnSearch(self, x0: float, y0: float, k: int) -> list[int]:
    return list(self.idx.nearest((x0, y0, x0, y0), num_results=k))
```
🎯 Esta función mejora la capacidad del sistema para trabajar con consultas tipo "¿cuáles son los más cercanos a este punto?" de forma rápida y precisa.

## ⚠️ Limitaciones y observaciones de rendimiento
 ### 📈 Variabilidad en tiempo de inserción:
Durante las pruebas de rendimiento con 1000 inserciones, se observó un comportamiento inestable en los tiempos de inserción
Este fenómeno se explica por:
* Estrategias internas del R-Tree*: La estructura reorganiza nodos al detectar solapamientos o sobrecargas, realizando splits o reinserciones que aumentan el tiempo de inserción en ciertos puntos.
* Persistencia en disco: A diferencia de estructuras en memoria, el R-Tree en esta implementación genera archivos `.idx y .dat` en disco. Cada inserción implica una escritura física, lo que agrega latencia variable dependiendo del sistema operativo y del estado del buffer de disco.
* Llamadas a `insert()` en libspatialindex: Aunque usamos `self.idx.insert(...)`, esta llamada realiza varias operaciones internas (inserción lógica, escritura en el índice, actualización del árbol), cada una con su propio costo.
🧠 Las inserciones son rápidas en promedio, pero ciertos registros causan reorganización y afectan el tiempo puntual.

### 💾 Persistencia y reconstrucción
El índice R-Tree se almacena automáticamente en disco, lo que permite su reutilización entre ejecuciones del sistema:
```python
# Si existen archivos .idx y .dat, se reutiliza el índice
if os.path.exists(path + '.idx') and os.path.exists(path + '.dat'):
    self.idx = index.Index(path)
else:
    self.idx = index.Index(path, properties=props)
```
Esto implica que:
* El índice no necesita reconstruirse desde cero al reiniciar el sistema.
* Sin embargo, si el archivo se corrompe o se borra, se pierde el mapeo a las posiciones (`_key_to_pos`).
* Para manejar esto, se usa `_rebuild_mapping()` que reescanea el R-Tree leyendo cada posición indexada y reconstruyendo el mapeo clave → posición en memoria.

### Consideraciones finales
* No es apto para claves con alta frecuencia de actualización o eliminación. Libspatialindex no realiza vacuum automático, y los nodos no se compactan fácilmente.
* No es adecuado para datos altamente dinámicos con muchas inserciones/borrados aleatorios a gran escala sin mantenimiento.
* La carga inicial (bulk insert) es mucho más eficiente que la inserción una a una.


***

Operación | Tiempo esperado | ¿Soporta duplicados? | Observación
-- | -- | -- | --
🔍 search(key) | O(1) (por diccionario interno) | ❌ No | Accede directamente al registro si fue insertado antes. No explora el árbol.
❌ remove(key) | O(log n) | ❌ No | Elimina del R-Tree y del mapeo interno _key_to_pos, no del archivo físico.
➕ add(key, pos) | O(log n) promedio, picos por reorganización | ❌ No | Insertar puede provocar splits o reinserciones internas. Se persiste en .idx/.dat.
🔎 rangeSearch(region) | O(log n + m) | ✅ Sí | Soporta búsqueda por MBR o Circle. Para Circle se aplica filtrado post-procesamiento.
📍 knnSearch(x, y, k) | O(log n) | ✅ Sí | Búsqueda de k vecinos más cercanos al punto (x, y). Muy eficiente para consultas por proximidad.


