## Inverted Index Construction

<div style="text-align: justify">
The Inverted Index is a database index that maps document's terms to a list of documents that contain them. The index is built using the Single Pass In-Memory Indexing technique. 
</div>

<div style="background-color: white; display: inline-block; padding: 10px;">
    <img src="https://slideplayer.com/slide/7351989/24/images/4/Merging+of+blocks+is+analogous+to+BSBI..jpg" width="400px" height="300px" style="display: inline-block;"/>
</div>

<div style="text-align: justify">
The Spimi algorithm is used to build local inverted indexes where each block contains a dictionary with a key term and dictionary of document ids and term frequency.
</div>

```python
block = {
    "term1": {doc_id1: tf1, doc_id2: tf2, ...},
    "term2": {doc_id3: tf3, doc_id4: tf4, ...},
    ...
}
```

<div style="text-align: justify">
The blocks are then merged by using a divide and conquer approach similar to Merge Sort. 
</div>

![merge-sort](https://miro.medium.com/v2/resize:fit:661/1*7Kox4Bll0Ddvb0td1tiXsg.png)

<div style="text-align: justify">
In the merging step, two blocks from each partition are loaded into memory and pushed to a priority queue. The priority queue is sorted by the term's alphabetical order. The terms and the loaded to an output block until it reaches the maximum block size and gets written to disk. In case one block has written all its terms, another block from the emptied block partition is loaded into memory. The process is repeated until all blocks from each partition are merged.

</div>

## Secondary Memory Management

<div style="text-align: justify">

The creation of the Inverted Index is done in secondary memory. New files are created for each block. The index is stored as a binary file using the pickle library. Furthermore, "layer" files are created to store the norms of each document to be applied in the normalization step of the tf-idf weighting scheme. Another file is created to map the document ids to its real raw position in the data source file to retrieve the document information.

</div>

```
index/
    blocks/
        0.block
        1.block
        2.block
        3.block
    CSV/
        source_file.csv
        source_file.csv.position
        source_file_norms.bin
```

## Query Execution and Optimization

<div style="text-align: justify">
The query is processed in three steps: tokenization, retrieval and ranking. Each term from the query is tokenized and binary searched in the index. The score for the retrieved documents is calculated using the cosine similarity with the already normalized tf-idf weights. The norm of the query is not calculated since it is constant and does not affect the ranking. The id mapping is processed using a positions file to retrieve the raw in the original csv. Finally, the documents are then ranked by their score and the top k documents are returned. 
</div>
In ranking sort, this is the compare. If

```math
\frac{\vec{Doc1}.\vec{query}}{|\vec{Doc1}|*|\vec{query}|} \ge \frac{\vec{Doc2}.\vec{query}}{|\vec{Doc2}|*|\vec{query}|}
```
Then
```math
\frac{\vec{Doc1}.\vec{query}}{|\vec{Doc1}|} \ge \frac{\vec{Doc2}.\vec{query}}{|\vec{Doc2}|}
```

## PostgreSQL Inverted Index Implementation

<div style="text-align: justify">

The PostgreSQL Inverted Index is implemented using the GIN index. The GIN index is a generalized inverted index that allows indexing of complex data types. The index is created using the following command:

</div>

```sql
CREATE INDEX inverted_index ON songs USING GIN (to_tsvector('english', lyrics));
```

<div style="text-align: justify">

The query is processed using the following command:

</div>

```sql
SELECT * FROM songs WHERE to_tsvector('english', lyrics) @@ to_tsquery('english', 'query');
```

<div style="text-align: justify">

The query is tokenized and the documents are retrieved using the GIN index. The documents are then ranked by their score and the top k documents are returned.

</div>

## Inverted Index Retrieval Performance Evaluation


| Number of documents | Inverted Index\*                | PostgreSQL Index       |
| ------------------- | ----------------------------- | ----------------         |
| 1000                |       4.736 ms                         |       0.040 ms           |
| 2000                |       12.377 ms                        |       0.042 ms           |
| 4000                |       9.271 ms                         |       0.047 ms           |
| 8000                |       11.466 ms                        |       0.049 ms           |
| 16000               |       12.175 ms                        |       0.062 ms           |

\* Self implementation of Inverted Index

## References

* Single-pass in-memory indexing. (n.d.-b). https://nlp.stanford.edu/IR-book/html/htmledition/single-pass-in-memory-indexing-1.html