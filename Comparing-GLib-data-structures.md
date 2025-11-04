# Introduction

Glib is a C library developed as part of the GNOME project that provides a wide range of data structure implementations, utility functions, and portability abstractions. Among its generic containers are dynamic arrays (e.g., GArray, GPtrArray), byte arrays (GByteArray), singly linked lists (GSList), doubly linked lists (GList), double-ended queues (GQueue), hash tables (GHashTable), balanced binary trees (GTree), and others. This variety exists because no single container is optimal for all purposes: some favor fast insertion or deletion (especially at specific positions), others provide efficient random access, better memory locality, sorted traversal, or minimal overhead.

By offering multiple data structures, GLib allows programmers to select the container best suited to their performance, memory, and semantic requirements. This article explores how to use Benchgen to systematically evaluate the dynamic behavior of these data structures.

# Methodology

## L-System design

There are three essential dimensions we can vary when evaluating a data structure: the number of insertions ($i$), removals ($r$) and _contains_ queries ($c$). Although not impossible, trying to control the exact number of operations using L-Systems isn't very practical. Instead, we can design a grammar template to generate programs that favor some kind of operation:

```
B = LOOP(CALL(B) C);
C = B <ops> B;
```

Here, `<ops>` is a placeholder for an arbitrary sequence of operations. This is how we control the proportions for each kind of operation. For example:

- `insert contains contains insert contains remove` would generate a contains-heavy program
- `insert insert insert` generates a program that only performs insertions
- `insert contains removes` corresponds to a program that performs each operation the same number of times

For each data structure, we iterate all parameters ($i$, $r$ and $c$) through 6 values ($0$, $2$, $4$, $6$, $8$ and $10$) and generate a grammar by filling the `<ops>` placeholder with a sequence with that number of operations in random order. This corresponds to $6^3 = 216$ programs per container.

Another interesting idea is to add a gadget to quickly populate the data structure at the start of the program. This is to avoid programs where the container is mostly empty. We can do that easily with L-Systems by exploiting their exponential growth to generate a bunch of insertion operations quickly:

```
A0 = A1 A1 A1 A1 A1 A1 A1 A1;
A1 = A2 A2 A2 A2 A2 A2 A2 A2;
A2 = A3 A3 A3 A3 A3 A3 A3 A3;
A3 = insert insert;
```

This produces $8^3 \cdot 2 = 1024$ insertions. It's important to run benchgen with depth at least $4$ so that this gadget actually produces any operation.

All that's left is to provide a seed string for our L-System to create a new instance of a container, start our initialization gadget and the grammar template:

```
new A0 B
```

## Measuring

To measure the number of operations that was performed, the generated programs print a string for every operation performed. Importantly, this can be toggled using a compilation flag so that we can also measure the running time without this overhead. In short, we compile every program twice: once to count the number of times each operation was performed and then one more time to measure its time without printfs.

To actually measure the time, we use [hyperfine](https://github.com/rmlmcfadden/hyperfine) to benchmark the generated programs.

# Results and discussion

We can assess the impact of each kind of operation individually. Since there's still other two dimensions, each data point corresponds to the the average execution time of all programs with that number of operations.

![Average execution time vs number of operations for all data structures](https://github.com/user-attachments/assets/72d52893-cc95-4320-ad65-1ce1dc215dbe)

As the number of operations grow, hash tables and balanced trees clearly outperform lists, arrays, and queues. Out of these two latter, we can observe that `GList` outperforms `GQueue`. This is expected since `GQueue` is implemented on top of `GList`. At this scale of operations, `GTree` appears consistently faster than `GHashTable`. However, a second experiment with only these two data structures and considering $i$, $r$ and $c$ up to $100$ shows that `GHashTable` eventually overtakes the balanced search tree:

![Average execution time for GHashTable and GTree](https://github.com/user-attachments/assets/1cd120fb-c373-46e7-8b9d-478bb9968901)

This can be explained by the different properties of the two data structures. Balanced search trees guarantee $\mathcal{O}(\log n)$ time per operation, while hash tables typically achieve $\mathcal{O}(1)$ average time at the cost of higher constant factors due to hashing and possible collisions. For smaller workloads, the overhead of maintaining a hash table, such as computing hash values and managing bucket arrays, outweighs the logarithmic costs of tree operations, making GTree faster in practice. As the number of operations grows, however,
the logarithmic scaling of trees eventually becomes the dominant factor, allowing GHashTable to surpass GTree.
