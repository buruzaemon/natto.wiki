# Requirements #

natto requires the following:

* [MeCab 0.996](http://code.google.com/p/mecab/downloads/list)
* A system dictionary, like [mecab-ipadic](https://mecab.googlecode.com/files/mecab-ipadic-2.7.0-20070801.tar.gz) or [mecab-jumandic](https://mecab.googlecode.com/files/mecab-jumandic-5.1-20070304.tar.gz)
* Ruby 1.9 or greater
* [ffi](http://rubygems.org/gems/ffi) rubygem


### Installing MeCab from source ###

If you have the luxury of compiling from scratch, then I recommend using the option of `--enable-utf8-only` to force MeCab to only use UTF-8:
    
    $ tar zxf mecab-0.996.tar.gz
    $ cd mecab-0.996
    $ ./configure --enable-utf8-only
    $ make && make install

    $ tar zxf mecab-ipadic-2.7.0-20070801.tar.gz
    $ cd mecab-ipadic-2.7.0-20070801
    $ ./configure --with-charset=utf8
    $ make && make install

However, natto will work no matter which character encoding you choose.


### Installing MeCab via a package manager ###

On Mac OS, you can use the [Homebrew](http://brew.sh/) package manager::

    $ brew install mecab
    $ brew install mecab-ipadic
 
On a Linux distribution like Ubuntu, you can use `apt-get`:

    $ sudo apt-get install mecab libmecab-dev
    $ sudo apt-get install mecab-ipadic-utf8

On FreeBSD, you can install as a package or compile from ports::

    # install the packages
    $ pkg install japanese/mecab
    $ pkg install japanese/mecab-ipadic

    # or use the ports
    $ cd /usr/ports/japanese/mecab/ && make install clean
    $ cd /usr/ports/japanese/mecab-ipadic/ && make install clean


### Installing MeCab on Windows ###

On Windows, you only need the [mecab-win installer](https://code.google.com/p/mecab/downloads/detail?name=mecab-0.996.exe). This includes the `mecab-ipadic` dictionary.

If you are on a 64-bit Windows and you use a 64-bit Ruby or JRuby, then you might want to [build a 64-bit version of libmecab.dll](64-Bit-Windows).

----
[Home](../wiki) |
[Next](Installation-and-Configuration)