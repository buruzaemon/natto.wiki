# Appendix B: Supported MeCab Options #

The MeCab parsing and output from natto can be customized by using the following options:

* [rcfile](rcfile) -- resource file
* [dicdir](dicdir) -- system dicdir
* [userdic](userdic) -- user dictionary
* [lattice-level](lattice-level) -- lattice information level (DEPRECATED)
* [output-format-type](output-format-type) -- output format type (wakati, chasen, yomi, etc.)
* [all-morphs](all-morphs) -- output all morphs (default false)
* [nbest](nbest) -- output N best results (integer, default 1), requires lattice level >= 1
* [partial](partial) -- partial parsing mode (default false)
* [marginal](marginal) -- output marginal probability (default false)
* [max-grouping-size](max-grouping-size) -- maximum grouping size for unknown words (integer, default 24)
* [node-format](node-format) -- user-defined node format
* [unk-format](unk-format) -- user-defined unknown node format
* [bos-format](bos-format) -- user-defined beginning-of-sentence format
* [eos-format](eos-format) -- user-defined end-of-sentence format
* [eon-format](eon-format) -- user-defined end-of-NBest format
* [unk-feature](unk-feature)  -- feature for unknown morpheme
* [input-buffer-size](input-buffer-size) -- set input buffer size (default 8192)
* [allocate-sentence](allocate-sentence) -- allocate new memory for input sentence
* [theta](theta) -- temperature parameter theta (float, default 0.75)
* [cost-factor](cost-factor) -- cost factor (integer, default 700)


----
[Previous](Why-Even-Bother) |
[Home](../wiki) |
[Next](Node-Parsing-stat)