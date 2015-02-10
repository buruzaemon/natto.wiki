## lattice-level ##

DEPRECATED. Sets lattice information level for `alpha`, `beta`, and `prob` output. Use 0 for the most optimized lattice level, and with the fastest parsing (default). Specify 1 or use in [N-Best](nbest) parsing (medium speed). Specify 2 for use in soft わかち書き parsing (slowest).

  * long format: `--lattice-level=INT` (String)
  * short format: `-l INT` (String)
  * key-value format: `lattice_level: INT` or `:lattice_level => INT`

Deprecated as of mecab 0.99; use [`marginal`](marginal) or [`nbest`](nbest).

----
[Previous](userdic) |
[Supported MeCab Options Top](Supported-MeCab-Options) |
[Next](output-format-type)
