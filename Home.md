# Welcome to my playground of the AusweisApp2!

**This is an unofficial fork** of the original source code as made and provided by _Governikus GmbH & Co. KG_ on its own major Git repository [[Governikus/AusweisApp2|https://github.com/Governikus/AusweisApp2]]. This (my) repository will be used to validate the source code for my own purposes and made changes and improvements on demand. If I feel it is necessary to send merge requests to the original authors I will do this only in conjunction with a new issue report at the original project.

# Experiences under Ubuntu 14.04.5 LTS (trusty)

## Install Qt 5.9

* https://askubuntu.com/a/657293
* https://launchpad.net/~beineri
  * https://launchpad.net/~beineri/+archive/ubuntu/opt-qt596-trusty

```
sudo add-apt-repository ppa:beineri/opt-qt596-trusty
sudo apt-get update
```
```
sudo apt-get install qt59-meta-minimal
sudo apt-get install qt59connectivity
sudo apt-get install qt59websockets
sudo apt-get install qt59svg
sudo apt-get install qt59doc
sudo apt-get install qt59creator
```

## Install OpenSSL 1.1.0

* https://talk.plesk.com/threads/upgrade-openssl-by-vendor.345412/#post-836523
* https://launchpad.net/~ondrej
  * https://launchpad.net/~ondrej/+archive/ubuntu/nginx

```
sudo add-apt-repository ppa:ondrej/nginx
sudo apt-get update
sudo apt-get upgrade
```
```
sudo apt-get install libssl-dev
sudo apt-get install libssl-doc
```

## Try-out

### Clone

```
git clone git@github.com:rexut/AusweisApp2.git
```

### Configure and Build

```
rm -rf AusweisApp2-build && \
mkdir AusweisApp2-build && \
cd AusweisApp2-build && \
cmake ../AusweisApp2 ; \
cd -
```
<details><summary>Example output (Click to expand)</summary>
Compiler:
<pre>
<b>-- The CXX compiler identification is GNU 4.8.4</b>
</pre><pre>
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- VENDOR: AusweisApp2_CE
-- VERSION: 1.14.3
</pre>Optional tools:<pre>
<b>-- Found Doxygen: /usr/bin/doxygen (found version "1.8.6") </b>
<b>-- Found Java: /usr/lib/jvm/java-8-oracle/bin/java (found version "1.8.0.181") found components:  Runtime </b>
<b>-- Found Git: /usr/bin/git (found version "2.18.0") </b>
</pre><pre>
-- DVCS tag: 
-- DVCS distance: 16
-- DVCS branch: fixes
-- DVCS revision: 3d08ce3
-- Generate (singlehtml) notes: de
-- Generate (html) notes: de
-- Generate (latex) notes: de
-- Generate (changes) sdk: en
-- Generate (html) sdk: en
-- Generate (latex) sdk: en
-- CMAKE_INSTALL_PREFIX: /home/slz/Devel/REXUT/AusweisApp2-build/dist
-- CMAKE_BUILD_TYPE: DEBUG
-- CMAKE_PREFIX_PATH: 
-- CMAKE_INCLUDE_PATH: 
-- CMAKE_LIBRARY_PATH: 
-- CMAKE_SYSTEM_PREFIX_PATH: /usr/local;/usr;/;/usr;/usr/local
-- CMAKE_SYSTEM_INCLUDE_PATH: /usr/include/w32api;/usr/X11R6/include;/usr/include/X11;/usr/pkg/include;/opt/csw/include;/opt/include;/usr/openwin/include
</pre>CMake:<pre>
<b>-- CMAKE_VERSION: 3.5.2</b>
</pre><pre>
-- CMAKE_SYSROOT: 
-- CMAKE_SYSROOT_LINK: 
-- CMAKE_SYSROOT_COMPILE: 
-- CMAKE_SYSTEM_PROCESSOR: x86_64
-- BUILD_SHARED_LIBS: OFF
-- QT_HOST_PREFIX: /opt/qt59
-- QT_TRANSLATIONS_DIR: /opt/qt59//translations
</pre>OpenSSL:<pre>
<b>-- Found OpenSSL: /usr/lib/x86_64-linux-gnu/libssl.so;/usr/lib/x86_64-linux-gnu/libcrypto.so (found suitable version "1.1.0h", minimum required is "1.1") </b>
</pre><pre>
-- Found PkgConfig: /usr/bin/pkg-config (found version "0.26") 
</pre>PCSCLite:<pre>
-- Checking for module 'libpcsclite'
<b>--   Found libpcsclite, version 1.8.10</b>
</pre><pre>
-- Performing Test _flto
-- Performing Test _flto - Success
-- Performing Test _fno_exceptions
-- Performing Test _fno_exceptions - Success
-- Performing Test _fstack_protector_strong
-- Performing Test _fstack_protector_strong - Failed
-- Performing Test _fstack_protector
-- Performing Test _fstack_protector - Success
-- Performing Test _fuse_ld=gold
-- Performing Test _fuse_ld=gold - Success
-- Performing Test _Wold_style_cast
-- Performing Test _Wold_style_cast - Success
-- Performing Test _Wmost
-- Performing Test _Wmost - Failed
-- Performing Test _Wpedantic
-- Performing Test _Wpedantic - Success
-- Performing Test _Wvla
-- Performing Test _Wvla - Success
-- Performing Test _Wconversion
-- Performing Test _Wconversion - Success
-- Performing Test _Wloop_analysis
-- Performing Test _Wloop_analysis - Failed
-- Performing Test _Wlogical_op
-- Performing Test _Wlogical_op - Success
-- Performing Test _Wmisleading_indentation
-- Performing Test _Wmisleading_indentation - Failed
-- Performing Test _Wduplicated_cond
-- Performing Test _Wduplicated_cond - Failed
-- Performing Test _Wweak_vtables
-- Performing Test _Wweak_vtables - Failed
-- Performing Test _Wcovered_switch_default
-- Performing Test _Wcovered_switch_default - Failed
-- Performing Test _Wduplicated_branches
-- Performing Test _Wduplicated_branches - Failed
-- Performing Test _Wdocumentation
-- Performing Test _Wdocumentation - Failed
-- Performing Test _Wsuggest_override
-- Performing Test _Wsuggest_override - Failed
-- Performing Test _Winconsistent_missing_override
-- Performing Test _Winconsistent_missing_override - Failed
-- Performing Test _Winconsistent_missing_destructor_override
-- Performing Test _Winconsistent_missing_destructor_override - Failed
-- Performing Test _Wnon_virtual_dtor
-- Performing Test _Wnon_virtual_dtor - Success
-- Performing Test _Winitializer_overrides
-- Performing Test _Winitializer_overrides - Failed
-- Performing Test _Wunreachable_code_aggressive
-- Performing Test _Wunreachable_code_aggressive - Failed
-- Performing Test _Wnewline_eof
-- Performing Test _Wnewline_eof - Failed
-- Performing Test _Wno_gnu_zero_variadic_macro_arguments
-- Performing Test _Wno_gnu_zero_variadic_macro_arguments - Success
-- PersoSim based tests disabled
-- Performing Test _Wno_gnu_statement_expression_HttpParser
-- Performing Test _Wno_gnu_statement_expression_HttpParser - Success
-- HttpParser: INTERNAL (2.7.1)
-- 
-- The following OPTIONAL packages have been found:
</pre><pre>
 * Doxygen
 * Java
 * Git
 * Qt5UiPlugin (required version >= 5.9)
</pre><pre>
-- The following REQUIRED packages have been found:
</pre><pre>
 * Qt5Core (required version >= 5.9)
 * Qt5Network (required version >= 5.9)
 * Qt5Xml (required version >= 5.9)
 * Qt5Gui (required version >= 5.9.6)
 * Qt5Svg (required version >= 5.9)
 * Qt5LinguistTools (required version >= 5.9)
 * Qt5WebSockets (required version >= 5.9)
 * Qt5Widgets (required version >= 5.9)
 * Qt5Bluetooth (required version >= 5.9)
 * Qt5Nfc (required version >= 5.9)
 * Qt5Qml (required version >= 5.9)
 * Qt5Quick (required version >= 5.9)
 * Qt5QuickControls2 (required version >= 5.9)
 * OpenSSL (required version >= 1.1)
 * PkgConfig
 * Qt5Test (required version >= 5.9)
 * Qt5QuickTest (required version >= 5.9)
</pre><pre>
-- Configuring done
-- Generating done
-- Build files have been written to: .../AusweisApp2-build
</pre>
</details>
