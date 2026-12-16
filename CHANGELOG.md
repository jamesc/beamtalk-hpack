# Changelog

## 0.1.2

Patch release. The Huffman decode tables and the static-table index are built once per node and cached with `PersistentTerm` (BT-5147), under new keys (`#hpack_huffman_tables_v1`, `#hpack_huffman_fast_v1`, `#hpack_static_index_v1`). Decoding no longer walks trie nodes by hand: it destructures them with binary patterns (BT-5223), and new tests cover malformed and truncated input. Methods of sealed classes no longer repeat `sealed`, which the current Beamtalk lint rejects. No API change.
