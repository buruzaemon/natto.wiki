Building libmecab.dll on 64-bit Windows
===============================

The stock [32-bit build of mecab for Windows](http://code.google.com/p/mecab/downloads/detail?name=mecab-0.996.exe&can=2&q=) works fine when using a 32-bit build of Ruby for Windows.

But you may encounter problems as soon as you try using a 64-bit Windows Ruby with MeCab.

The Problem
----------------

When using a 64-bit Ruby for Windows (`x64-mingw32`) or JRuby Windows executable x64 (`Windows n-amd64`) with the 32-bit build of mecab on Windows,
the `ffi` binding will throw up mysterious and uninformative errors.

    irb(main):001:0> ENV['MECAB_PATH']='C:\\Program Files (x86)\\MeCab\\bin\\libmecab.dll'
    
    irb(main):002:0> require 'natto'
    LoadError: Could not open library 'C:\Program Files (x86)\MeCab\bin\libmecab.dll': iM
        from C:/Ruby/Ruby200-x64/lib/ruby/gems/2.0.0/gems/ffi-1.9.6-x64-mingw32/lib/ffi/
            library.rb:133:in `block in ffi_lib'
    

The solution is to build a **64-bit** libmecab.dll, which we will use instead of the 32-bit libmecab.dll
in your existing MeCab installation.

A Solution
-------------

This is a bit involved, but stick with me.

1. Install [Visual C++ 2008 Express Edition](http://go.microsoft.com/?linkid=7729279).

2. Install [Microsoft Windows SDK for Windows 7 and .NET Framework 3.5 SP1](http://www.microsoft.com/en-us/download/confirmation.aspx?id=3138).

3. Get the [MeCab 0.996 source code](http://code.google.com/p/mecab/downloads/detail?name=mecab-0.996.tar.gz&can=2&q=) (mecab-0.996.tar.gz).

4. Untar mecab-0.996.tar.gz, and cd into `mecab-0.996\src`.

5. Patch for `src\feature_index.cpp`:

        # line 356, change cast from size_t to unsigned int
        
        before:  case 't':  os_ << (size_t)path->rnode->char_type;     break;
        after:   case 't':  os_ << (unsigned int)path->rnode->char_type;     break;
                                    ^^^^^^^^^^^^

6. Patch for `src\writer.cpp`:

        # line 260, add cast to unsigned int
        
        before:  case 'L': *os << lattice->size(); break;
        after:   case 'L': *os << (unsigned int)lattice->size(); break;
                                   ^^^^^^^^^^^^

7. Patch for `src\utils.h`:

        # line 27, comment out unnecessary typedef for uint32_t
        
        before:  typedef unsigned long uint32_t;
        after:   /*typedef unsigned long uint32_t;*/

8. Patch for `Makefile.msvc.in`:

        # line 6, set machine flag to X64
        
        before:  LDFLAGS = /nologo /OPT:REF /OPT:ICF /LTCG /NXCOMPAT /DYNAMICBASE /MACHINE:X86 ADVAPI32.LIB 
        after:   LDFLAGS = /nologo /OPT:REF /OPT:ICF /LTCG /NXCOMPAT /DYNAMICBASE /MACHINE:X64 ADVAPI32.LIB
                                                                                           ^^^
        
        # line 8, explicitly set DIC_VERSION value
        
        before:  -DDLL_EXPORT -DHAVE_GETENV -DHAVE_WINDOWS_H -DDIC_VERSION=@DIC_VERSION@ \
        after:   -DDLL_EXPORT -DHAVE_GETENV -DHAVE_WINDOWS_H -DDIC_VERSION=102 \ 
                                                                           ^^^
        
        # next, at line 9, explicitly set VERSION value
        
        before:  -DVERSION="\"@VERSION@\"" -DPACKAGE="\"mecab\"" \ 
        after:   -DVERSION="\"0.996\"" -DPACKAGE="\"mecab\"" \
                              ^^^^^

        # finally, at line 11, change the default path to mecabrc
        
        before:  -DMECAB_DEFAULT_RC="\"c:\\Program Files\\mecab\\etc\\mecabrc\""
        after:   -DMECAB_DEFAULT_RC="\"C:\\Program Files (x86)\\mecab\\etc\\mecabrc\""
                                       ^^^^^^^^^^^^^^^^^^^^^^^

9. Visual C++ 2008 is not C99-compliant. [Get the `stdint.h` and `inttypes.h` for Microsoft Visual Studio, revision 26](https://code.google.com/p/msinttypes/downloads/detail?name=msinttypes-r26.zip) (msinttypes-r26.zip)

10. Unzip msinttypes-r26.zip, and save `stdint.h` and `inttypes.h` under the `mecab-0.996` folder. This is one level above the `mecab-0.996\src` folder where the source code lives.

11. Set environment variables for building 64-bit libmecab.dll. Open up a Windows `cmd` window in the `mecab-0.996\src` folder, and execute:

        call "C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\bin\vcvarsx86_amd64.bat"

12. Next, from the `cmd` window open to `mecab-0.996\src`, execute `nmake` and build `libmecab.dll`:

        nmake -f Makefile.msvc.in

13. Copy the resulting `mecab-0.996\src\libmecab.dll` and `.exe` files to your MeCab installation's `bin` dir (back up this folder beforehand, if you need to.  Alternately, you could save the newly-built 64-bit `libmecab.dll` elsewhere,  and use the `MECAB_PATH` environment variable to reference it.


----

References:

*  http://qiita.com/ykchat/items/97dd7be100bfa837b7c4
*  http://blog.yujigraffiti.com/2013/12/mecab-python-0999windows-64bit.html

----
[Previous](Output-Formatting) |
[Home](../wiki)