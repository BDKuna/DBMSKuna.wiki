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

```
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

```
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

```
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
```
if isinstance(region, MBR):
    return list(self.idx.intersection(region.bounds()))
elif isinstance(region, Circle):
    cand = list(self.idx.intersection(region.mbr()))
    ...
    if region.contains(x, y):
        res.append(pos)
```

