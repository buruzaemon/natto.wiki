# わかち書き Parsing #

The first task in natural language processing is to tokenize text and break it down into a set of morphemes. 

Using `Natto::MeCab`, there are a few ways to tokenize a sentence, such as using the `wakati` flag for [output-format-type](output-format-type). It is also possible to extract the `surface` attribute for an enumeration of `Natto::MeCabNode` instances.

----

1. Create a new `Natto::MeCab` instance using the [`-O output-format-type`](output-format-type) flag.

        text = '卓球に人生かけるなんて、気味悪いです。'

        nm = Natto::MeCab.new('-Owakati')
        => #<Natto::MeCab:0x288f6d08 
             @tagger=#<FFI::Pointer address=0x28d3ab80>,  
             @libpath="/usr/local/lib/libmecab.so",        
             @options={:output_format_type=>"wakati"},  
             @dicts=[#<Natto::DictionaryInfo:0x288f6ba0 
                      @filepath="/usr/local/lib/mecab/dic/ipadic/sys.dic", 
                      charset=utf-8,
                      type=0>],  
             @version=0.996>

        puts nm.parse(text)
        卓球 に 人生 かける なんて 、 気味悪い です 。 



2. Similar results without `-Owakati` can be obtained by using passing a block to `parse`:

        nm = Natto::MeCab.new

        morphemes = []

        nm.parse(text) do |n| 
          morphemes << n.surface if n.is_nor?
        end

        morphemes
        => ["卓球", "に", "人生", "かける", "なんて", "、", "気味悪い", "です", "。"]


3. Alternately, a one-liner with `enum_parse` will do the same thing:

        nm = Natto::MeCab.new

        morphemes = nm.enum_parse(text).select {|n| n.is_nor?} .map &:surface

        morphemes
        => ["卓球", "に", "人生", "かける", "なんて", "、", "気味悪い", "です", "。"]


----
[Previous](Quick-Start) |
[Usage Top](Usage) |
[Next](N-Best-読み)