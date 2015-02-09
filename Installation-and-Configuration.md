# Installation and Configuration #

### Installation on *nix/Mac OS ###

Install `natto` as you would any other Ruby gem:

    $ gem install natto

This will automatically install the `ffi` rubygem as a dependency, which is what natto uses to bind to the `mecab` library.

### Installation on Windows ###

However, if you are using a CRuby on Windows, then you will first need to install the [RubyInstaller Development Kit (DevKit)](https://github.com/oneclick/rubyinstaller/wiki/Development-Kit), which is a MSYS/MinGW based toolkit that enables your Windows Ruby installation to build many of the native C/C++ extensions available, including `ffi`.

1. Download the latest releases for RubyInstaller for Windows platforms and the corresponding DevKit from the [RubyInstaller for Windows downloads page](http://rubyinstaller.org/downloads/)
2. After installing RubyInstaller for Windows, double-click on the DevKit-tdm installer `.exe`, and expand the contents to an appropriate location, for example `C:\devkit`.
3. Open a command window under `C:\devkit`, and execute: `ruby dk.rb init`. This will locate all known ruby installations, and add them to `C:\devkit\config.yml`.
4. Next, execute: `ruby dk.rb install`, which will add the DevKit to all of the installed rubies listed in your `C:\devkit\config.yml`.
5. Now you should be able to install and build the `ffi` rubygem correctly on your Windows-installed ruby, so you can install `natto` with: `gem install natto`.

### Automatic Configuration ###

As long as the `mecab` (and `mecab-config` for \*nix and Mac OS) executables are on your `PATH`, `natto` should not require any explicit configuration. 

* On \*nix and Mac OS, it queries `mecab-config` to discover the path to the `libmecab.so` or `libmecab.dylib`, respectively.
* On Windows, it queries the Windows Registry to locate the MeCab installation folder.

### Explicit configuration via MECAB_PATH ###

If `natto` for some reason cannot locate the `mecab` library,
then you will need to set the `MECAB_PATH` environment variable. 

e.g., for Mac OS:

    export MECAB_PATH=/usr/local/Cellar/mecab/0.996/lib/libmecab.dylib

e.g., for bash on UNIX/Linux:

    export MECAB_PATH=/usr/local/lib/libmecab.so

e.g., on Windows:

    set MECAB_PATH=C:\Program Files\MeCab\bin\libmecab.dll

e.g., from within a Ruby program:

    ENV['MECAB_PATH']='/usr/local/lib/libmecab.so'


----
[Previous](Requirements) |
[Home](../wiki) |
[Next](Usage)