Here we will explain the algorithm to preprocess a big number of texts to make queries by similarity.

# Dataset

We choose the dataset [www.kaggle.com/datasets/cryptexcode/mpst-movie-plot-synopses-with-tags](MPST: Movie Plot Synopses with Tags). It has a big compendium of movies with sinopsis which would help us to verify easily if the algorithm is going well.

# Preprocessing

# InvertedFile

We got the BOW for a doc $D$, so we will save it in an inverted way. It means that for each word $w_i$ from BOW, we save the id of $D$ and frequency of $w_i$ in $D$. They are stored in a bucket, we have to be sure that the bucket doesn't pass a limit. Remember that it allows to search them easily (Fixed-length format files). 

# InvertedIndex

Now for make queries, we need to search over all documents that has a specific word. Since InvertedFile has words and docs, we need to sort them to improve time searching

For that we use that SPIMI algorithm. 

## Step 1: Sort each bucket

First, sort all words from bucket and sort doc_id from dict for each word.

```python
# Ordenar cada bucket individualmente
    for i in range(num_buckets):
        d = self.file.read(i)
        d_sorted = self._sort_dict(d)
        self.file.write(i, d_sorted)
```

## Step 2: Sort in ranges.

Second, let's choose a step $t$ (initially $t = 2$). Separate all buckets with a step of $t$. Each segment of buckets will be sorted using merge sort approach. The result will be saved on a temp file. After sort all ranges then remove current file, rename temp file and duplicate $t$ to start again. The above algorithm must stop when $t$ is greater than number of buckets (when we know that all InvertedFile is sorted).

```python
while len(active_ranges) > 1:
    self.logger.warning(f"--- Ronda #{round_num} ---")
    self.logger.warning(f"Number of buckets: {current_file._read_header()}")
    temp_name = current_name[:-4] + f"_tmp.dat"
    if os.path.exists(temp_name):
        os.remove(temp_name)

    output_file = InvertedFile(temp_name)
    new_ranges = []
    for idx in range(0, len(active_ranges), 2):
        if idx + 1 == len(active_ranges):
            # No hay pareja, copiar directo
            l, r = active_ranges[idx]
            for i in range(l, r + 1):
                output_file.append(current_file.read(i))
            # Añadir este rango tal como está al nuevo conjunto
            new_ranges.append((output_file._read_header() - (r - l + 1), output_file._read_header() - 1))
        else:
            # Mergear los dos rangos
            l1, r1 = active_ranges[idx]
            l2, r2 = active_ranges[idx + 1]
            start = output_file._read_header()
            self._merge_bucket_range(l1, r1, l2, r2, output_file)
            end = output_file._read_header() - 1
            new_ranges.append((start, end))

    # Actualizar archivo y rangos
    os.remove(current_name)
    os.rename(temp_name, current_name)
    current_file = InvertedFile(current_name)

```

### Step 2.1: Explaining merge sort buckets in range.

The function 

```
def _merge_bucket_range(self, l1: int, r1: int, l2: int, r2: int, output_file: InvertedFile):
```

Do that _magic_ sort. Here l1 and r1 are the begin and end for a range of buckets B1. l2 and r2 are defined similar for B2. We are sure that B1 and B2 are sorted by the recursion, so we want to merge them to continue the sorting. 

We iterate over buckets from B1 merging one by one with buckets from B2. Here when we are looking to fill a new bucket (until limit) we will have the _rests_ from B1 and B2, they should be used for the next bucket. Of course, we stop until the range of buckets B1 and B2 were processed at all.

```python
while b1 or b2:
    end_b1 = i == r1
    end_b2 = j == r2

    current, b1, b2, advance_b1, advance_b2 = self._merge_until_limit(current, b1, b2, end_b1, end_b2)
    output_file.append(current)
    generated += 1
    current = {}

    if advance_b1 and i < r1:
        i += 1
        b1 = self.file.read(i)

    if advance_b2 and j < r2:
        j += 1
        b2 = self.file.read(j)
```



