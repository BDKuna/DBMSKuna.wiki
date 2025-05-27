<html><head></head><body>
<hr>
<h1>ISAM Index</h1>
<h2>⚙️ General Description:</h2>
<p>The ISAM (Indexed Sequential Access Method) index is a data structure designed to speed up point and range queries over an indexed column, keeping records ordered and organized in leaf pages and a level-1 (intermediate) index.</p>
<p>This implementation:</p>
<ul>
<li>
<p>Supports duplicates via chained overflow pages.</p>
</li>
<li>
<p>Maintains on-disk persistence with files managed by <code>ISAMFile</code> and <code>RecordFile</code>.</p>
</li>
<li>
<p>Allows search, insertion, and deletion operations.</p>
</li>
<li>
<p>Dynamically calculates the optimal size of leaf pages (<code>leaf_factor</code>) and level-1 index pages (<code>index_factor</code>) to optimize space and performance.</p>
</li>
</ul>
<hr>
<h2>🔍 <code>search(key)</code></h2>
<p>Finds records with the exact <code>key</code>.</p>
<h3>How it works:</h3>
<ul>
<li>
<p>Navigates from root → level 1 → base leaf page.</p>
</li>
<li>
<p>Traverses the linked chain of leaf pages searching for records matching <code>key</code>.</p>
</li>
<li>
<p>Returns a list of matching physical data positions (<code>datapos</code>).</p>
</li>
</ul>
<pre><code class="language-python">def search(self, key) -&gt; list[int]:
    return self.rangeSearch(key, key)
</code></pre>
<hr>
<h2>🔎 <code>rangeSearch(ini, end)</code></h2>
<p>Finds records with keys in the range <code>[ini, end]</code>.</p>
<h3>How it works:</h3>
<ul>
<li>
<p>Descends from root to the leaf page containing <code>ini</code>.</p>
</li>
<li>
<p>Traverses linked leaf pages until surpassing <code>end</code>.</p>
</li>
<li>
<p>Ignores null or empty records.</p>
</li>
</ul>
<pre><code class="language-python">def rangeSearch(self, ini, end) -&gt; list[int]:
    # traverses leaves from ini up to end
</code></pre>
<hr>
<h2>➕ <code>insert(pos, key)</code></h2>
<p>Inserts a new record already stored in <code>RecordFile</code> at position <code>pos</code> with key <code>key</code>.</p>
<h3>Process:</h3>
<ol>
<li>
<p>Locates the target leaf by navigating from the root.</p>
</li>
<li>
<p>If space is available, inserts in order.</p>
</li>
<li>
<p>If the leaf is full, attempts to merge with immediate overflow leaf.</p>
</li>
<li>
<p>If unable to merge, creates a new overflow leaf and updates links.</p>
</li>
</ol>
<pre><code class="language-python">def insert(self, pos: int, key: any):
    # handles insertion with possible overflow and merge
</code></pre>
<hr>
<h2>❌ <code>delete(key)</code></h2>
<p>Deletes all records with key <code>key</code> from the index.</p>
<h3>Process:</h3>
<ul>
<li>
<p>Locates all leaves containing <code>key</code>.</p>
</li>
<li>
<p>Deletes records and compacts leaves.</p>
</li>
<li>
<p>Disconnects empty overflow leaves if applicable.</p>
</li>
</ul>
<pre><code class="language-python">def delete(self, key: any):
    # deletes and restructures leaves if necessary
</code></pre>
<hr>
<h2>🏗️ Index Construction</h2>
<h3>Configuration factors:</h3>
<ul>
<li>
<p><code>leaf_factor</code>: number of records per leaf page.</p>
</li>
<li>
<p><code>index_factor</code>: number of records per level-1 index page.</p>
</li>
</ul>
<p>These are dynamically calculated in <code>_calculate_factors()</code> to:</p>
<ul>
<li>
<p>Balance space and efficiency.</p>
</li>
<li>
<p>Keep leaves partially filled (~50% by default).</p>
</li>
<li>
<p>Ensure the level-1 index can point to all leaves.</p>
</li>
</ul>
<h3>Construction:</h3>
<pre><code class="language-python">def build_index(self):
    self._calculate_factors(fill_factor=0.5)  # calculate leaf and index factor
    self.file.copy_to_leaf_records(self.rf)  # write leaf pages
    self.file.build_level1()                  # build level 1 index
    self.file.build_root()                    # build root page
</code></pre>
<hr>
<h2>📁 Persistence and format</h2>
<ul>
<li>
<p><code>.isam</code> file with header storing <code>leaf_factor</code> and <code>index_factor</code>.</p>
</li>
<li>
<p><code>LeafPage</code>, <code>IndexPage</code> structures and their records use binary serialization.</p>
</li>
<li>
<p>Leaf pages are linked by <code>next_page</code>.</p>
</li>
<li>
<p>Overflow pages are distinguished by a <code>not_overflow</code> flag.</p>
</li>
</ul>
<hr>
<h2>⚠️ Considerations and limitations</h2>
<ul>
<li>
<p>Insertions after initial construction may generate overflow pages and affect performance.</p>
</li>
<li>
<p>Deletions clean empty overflow leaves and reconnect chains.</p>
</li>
<li>
<p>The index is efficient for mostly static data or with few modifications.</p>
</li>
<li>
<p>Duplicates are handled via overflow pages.</p>
</li>
</ul>
<hr>
<h2>📊 Expected complexity (in terms of secondary memory accesses)</h2>

<table>
<thead><tr><th>Operation</th><th>Complexity (Big O)</th><th>Remarks</th></tr></thead>
<tbody>
<tr>
  <td>🔍 search(key)</td>
  <td>O(1 + k)</td>
  <td>
    1 root page + 1 level-1 page + 1 leaf page plus <code>k</code> overflow pages linked to the searched key.
  </td>
</tr>
<tr>
  <td>🔎 rangeSearch</td>
  <td>O(1 + m/l + k)</td>
  <td>
    <code>m</code> = number of matching records, <code>l</code> = leaf factor; includes overflow pages for duplicates.
  </td>
</tr>
<tr>
  <td>➕ insert</td>
  <td>O(1)</td>
  <td>
    Typically 1 root, 1 level-1, and 1 leaf page accessed; may write extra pages for overflow or merges.
  </td>
</tr>
<tr>
  <td>❌ delete</td>
  <td>O(1 + k)</td>
  <td>
    <code>k</code> leaf pages containing the key (including overflow); requires reading and rewriting them.
  </td>
</tr>
</tbody>
</table>
<hr>

</body></html>
