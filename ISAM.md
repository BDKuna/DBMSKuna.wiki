<html><head></head><body>
<hr>
<h1>Índice ISAM</h1>
<h2>⚙️ Descripción general:</h2>
<p>El índice ISAM (Indexed Sequential Access Method) es una estructura de datos para acelerar búsquedas puntuales y rangos sobre una columna indexada, manteniendo los registros ordenados y organizados en páginas hoja (leaf pages) y un índice de nivel 1 (nivel intermedio).</p>
<p>Esta implementación:</p>
<ul>
<li>
<p>Soporta duplicados mediante páginas overflow encadenadas.</p>
</li>
<li>
<p>Mantiene persistencia en disco con archivos <code>.isam</code> gestionados con <code>ISAMFile</code> y <code>RecordFile</code>.</p>
</li>
<li>
<p>Permite operaciones de búsqueda, inserción y eliminación.</p>
</li>
<li>
<p>Calcula dinámicamente el tamaño óptimo de páginas hoja (<code>leaf_factor</code>) y del índice nivel 1 (<code>index_factor</code>) para optimizar espacio y rendimiento.</p>
</li>
</ul>
<hr>
<h2>🔍 <code>search(key)</code></h2>
<p>Busca registros con clave exacta <code>key</code>.</p>
<h3>Funcionamiento:</h3>
<ul>
<li>
<p>Navega desde la raíz → nivel 1 → página hoja base.</p>
</li>
<li>
<p>Recorre la cadena de páginas hoja encadenadas, buscando registros con <code>key</code>.</p>
</li>
<li>
<p>Devuelve lista de posiciones físicas (<code>datapos</code>) coincidentes.</p>
</li>
</ul>
<pre><code class="language-python">def search(self, key) -&gt; list[int]:
    return self.rangeSearch(key, key)
</code></pre>
<hr>
<h2>🔎 <code>rangeSearch(ini, end)</code></h2>
<p>Busca registros con claves en el rango <code>[ini, end]</code>.</p>
<h3>Funcionamiento:</h3>
<ul>
<li>
<p>Desde la raíz desciende hasta la hoja con clave <code>ini</code>.</p>
</li>
<li>
<p>Recorre hojas encadenadas hasta sobrepasar <code>end</code>.</p>
</li>
<li>
<p>Ignora registros nulos y vacíos.</p>
</li>
</ul>
<pre><code class="language-python">def rangeSearch(self, ini, end) -&gt; list[int]:
    # recorre hojas desde ini hasta end
</code></pre>
<hr>
<h2>➕ <code>insert(pos, key)</code></h2>
<p>Inserta un nuevo registro ya almacenado en <code>RecordFile</code> en posición <code>pos</code> con clave <code>key</code>.</p>
<h3>Proceso:</h3>
<ol>
<li>
<p>Localiza la hoja destino navegando desde la raíz.</p>
</li>
<li>
<p>Si hay espacio, inserta ordenadamente.</p>
</li>
<li>
<p>Si la hoja está llena, intenta fusionar con hoja overflow inmediata.</p>
</li>
<li>
<p>Si no puede fusionar, crea una nueva hoja overflow y actualiza enlaces.</p>
</li>
</ol>
<pre><code class="language-python">def insert(self, pos: int, key: any):
    # maneja inserción con posible overflow y merge
</code></pre>
<hr>
<h2>❌ <code>delete(key)</code></h2>
<p>Elimina todos los registros con clave <code>key</code> del índice.</p>
<h3>Proceso:</h3>
<ul>
<li>
<p>Localiza todas las hojas que contienen <code>key</code>.</p>
</li>
<li>
<p>Elimina registros y compacta hojas.</p>
</li>
<li>
<p>Desconecta hojas overflow vacías si corresponde.</p>
</li>
</ul>
<pre><code class="language-python">def delete(self, key: any):
    # elimina y reestructura hojas si es necesario
</code></pre>
<hr>
<h2>🏗️ Construcción del índice</h2>
<h3>Factores de configuración:</h3>
<ul>
<li>
<p><code>leaf_factor</code>: cantidad de registros por página hoja.</p>
</li>
<li>
<p><code>index_factor</code>: cantidad de registros por página de nivel 1.</p>
</li>
</ul>
<p>Se calculan dinámicamente en <code>_calculate_factors()</code> para:</p>
<ul>
<li>
<p>Balancear espacio y eficiencia.</p>
</li>
<li>
<p>Mantener hojas parcialmente llenas (~50% por defecto).</p>
</li>
<li>
<p>Asegurar que el índice nivel 1 pueda apuntar a todas las hojas.</p>
</li>
</ul>
<h3>Construcción:</h3>
<pre><code class="language-python">def build_index(self):
    self._calculate_factors(fill_factor=0.5)  # calcula leaf e index factor
    self.file.copy_to_leaf_records(self.rf)  # escribe hojas
    self.file.build_level1()                  # construye índice nivel 1
    self.file.build_root()                    # construye raíz
</code></pre>
<hr>
<h2>📁 Persistencia y formato</h2>
<ul>
<li>
<p>Archivo <code>.isam</code> con cabecera que guarda <code>leaf_factor</code> e <code>index_factor</code>.</p>
</li>
<li>
<p>Estructuras <code>LeafPage</code>, <code>IndexPage</code> y sus registros con serialización binaria.</p>
</li>
<li>
<p>Encadenamiento de páginas hoja mediante <code>next_page</code>.</p>
</li>
<li>
<p>Páginas overflow diferenciadas por flag <code>not_overflow</code>.</p>
</li>
</ul>
<hr>
<h2>⚠️ Consideraciones y limitaciones</h2>
<ul>
<li>
<p>Las inserciones después de la construcción inicial pueden generar páginas overflow y afectar rendimiento.</p>
</li>
<li>
<p>Eliminaciones limpian hojas overflow vacías y reconectan la cadena.</p>
</li>
<li>
<p>El índice es eficiente para datos principalmente estáticos o con pocas modificaciones.</p>
</li>
<li>
<p>Duplicados se manejan en páginas overflow.</p>
</li>
</ul>
<hr>
<h2>📊 Complejidad esperada</h2>

Operación | Complejidad | Observaciones
-- | -- | --
🔍 search(key) | O(log n) | Navega niveles y hojas encadenadas.
🔎 rangeSearch | O(log n + m) | m registros en rango.
➕ insert | O(log n) promedio | Puede causar overflow o merge.
❌ delete | O(log n + k) | k hojas con la clave a eliminar.


<hr>
</html>