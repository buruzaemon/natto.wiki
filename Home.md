# What is natto? #

natto combines the [Ruby programming language](http://www.ruby-lang.org/) with 
[MeCab](http://taku910.github.io/mecab/), the part-of-speech and morphological analyzer for the Japanese language.

* natto is a gem bridging Ruby and MeCab using FFI (foreign function interface)
* No compiler is necessary, as natto is _not_ a C extension
* It will run on CRuby (mri/yarv) and JRuby (jvm) equally well
* It will work with MeCab installations on Windows, Unix/Linux or Mac OS
* natto provides a naturally Ruby-esque interface to MeCab.

## Wiki Pages ##

1. [Requirements](Requirements)
2. [Installation and Configuration](Installation-and-Configuration)
3. [Usage](Usage)
    1. [とりあえず使ってみよう！](Quick-Start)
    2. [わかち書き Parsing](わかち書き-Parsing)
    3. [N-Best 読み](N-Best-読み)
    4. [振り仮名変換](振り仮名変換)
    5. [出力フォーマットの指定](出力フォーマットの指定)
    6. [制約付き解析(部分解析)](制約付き解析)
4. [Why Even Bother?](Why-Even-Bother)

## Appendices ##

[Appendix A: API-Documentation](API-Documentation)

[Appendix B: Supported MeCab Options](Supported-MeCab-Options)

[Appendix C: Node Parsing and stat](Node-Parsing-stat)

[Appendix D: Node Parsing and char_type](Node-Parsing-char_type)

[Appendix E: Node Parsing and IPADIC Part-of-Speech ID](Node-Parsing-posid)

[Appendix F: Output Formatting](Output-Formatting)

[Appendix G: Building libmecab.dll on 64-bit Windows](64-Bit-Windows)