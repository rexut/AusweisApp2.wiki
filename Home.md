# Welcome to my playground of the AusweisApp2!

**This is an unofficial fork** of the original source code as made and provided by _Governikus GmbH & Co. KG_ on its own major Git repository [[Governikus/AusweisApp2|https://github.com/Governikus/AusweisApp2]]. This (my) repository will be used to validate the source code for my own purposes and made changes and improvements on demand. If I feel it is necessary to send merge requests to the original authors I will do this only in conjunction with a new issue report at the original project.

# Review under Ubuntu 14.04.5 LTS (trusty)

## Issues

- ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `critical and harmfull`
- ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `dirty but hramless`
- ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `solved`

### ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Travis-CI is broken

[#1](../issues/1)


There is a Python package dependency mismatch in Alpine Linux v3.8, see Alpine bug report [[9238|https://bugs.alpinelinux.org/issues/9238]]. To solve this issue the Travis-CI setup script `resources/travis/setup.sh` should install `py2-requests` from edge in version 2.19.1-r0.

### ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Implicit casts of `QPointer<T>&` in signal/slot connection

There are many compile errors on implicit casts of `QPointer<T>&` in signal/slot connection when building with GCC < 5.x. The following error happens when building with GCC 4.8.4:
```
... no matching function for call to ‘QObject::connect(QPointer<T>&, ...)’
... no matching function for call to ‘QObject::disconnect(QPointer<T>&, ...)’
```
It's apparently a compiler bug that fixed in GCC 5.x and later. However, working around it is not very costly, and GCC 4.8 is supposed to should be supported. Similar report in Qt Bug Database [[QTBUG-69512|https://bugreports.qt.io/browse/QTBUG-69512]].

<details><summary><code>src/card/base/CardConnectionWorker.cpp</code> (Click to expand)</summary>
<pre>
/tmp/AusweisApp2/src/card/base/CardConnectionWorker.cpp: In constructor ‘governikus::CardConnectionWorker::CardConnectionWorker(governikus::Reader*)’:
/tmp/AusweisApp2/src/card/base/CardConnectionWorker.cpp:21:94: error: no matching function for call to ‘governikus::CardConnectionWorker::connect(QPointer<governikus::Reader>&, void (governikus::Reader::*)(const QString&), governikus::CardConnectionWorker* const, void (governikus::CardConnectionWorker::*)(const QString&))’
  connect(mReader, &Reader::fireCardInserted, this, &CardConnectionWorker::onReaderInfoChanged);
                                                                                              ^
/tmp/AusweisApp2/src/card/base/CardConnectionWorker.cpp:21:94: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::Reader>’
  connect(mReader, &Reader::fireCardInserted, this, &CardConnectionWorker::onReaderInfoChanged);
                                                                                              ^
</pre>...<pre>
/tmp/AusweisApp2/src/card/base/CardConnectionWorker.cpp:22:93: error: no matching function for call to ‘governikus::CardConnectionWorker::connect(QPointer<governikus::Reader>&, void (governikus::Reader::*)(const QString&), governikus::CardConnectionWorker* const, void (governikus::CardConnectionWorker::*)(const QString&))’
  connect(mReader, &Reader::fireCardRemoved, this, &CardConnectionWorker::onReaderInfoChanged);
                                                                                             ^
/tmp/AusweisApp2/src/card/base/CardConnectionWorker.cpp:22:93: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::Reader>’
  connect(mReader, &Reader::fireCardRemoved, this, &CardConnectionWorker::onReaderInfoChanged);
                                                                                             ^
</pre>...<pre>
/tmp/AusweisApp2/src/card/base/CardConnectionWorker.cpp:23:105: error: no matching function for call to ‘governikus::CardConnectionWorker::connect(QPointer<governikus::Reader>&, void (governikus::Reader::*)(const QString&), governikus::CardConnectionWorker* const, void (governikus::CardConnectionWorker::*)(const QString&))’
  connect(mReader, &Reader::fireCardRetryCounterChanged, this, &CardConnectionWorker::onReaderInfoChanged);
                                                                                                         ^
/tmp/AusweisApp2/src/card/base/CardConnectionWorker.cpp:23:105: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::Reader>’
  connect(mReader, &Reader::fireCardRetryCounterChanged, this, &CardConnectionWorker::onReaderInfoChanged);
                                                                                                         ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>
</details>
<details><summary><code>src/qml/HistoryModel.cpp</code> (Click to expand)</summary>
<pre>
/tmp/AusweisApp2/src/qml/HistoryModel.cpp: In constructor ‘governikus::HistoryModel::HistoryModel(governikus::HistorySettings*, QObject*)’:
/tmp/AusweisApp2/src/qml/HistoryModel.cpp:122:115: error: no matching function for call to ‘governikus::HistoryModel::connect(QPointer<governikus::HistorySettings>&, void (governikus::HistorySettings::*)(), governikus::HistoryModel* const, void (governikus::HistoryModel::*)())’
  connect(mHistorySettings, &HistorySettings::fireHistoryInfosChanged, this, &HistoryModel::onHistoryEntriesChanged);
                                                                                                                   ^
/tmp/AusweisApp2/src/qml/HistoryModel.cpp:122:115: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::HistorySettings>’
  connect(mHistorySettings, &HistorySettings::fireHistoryInfosChanged, this, &HistoryModel::onHistoryEntriesChanged);
                                                                                                                   ^
</pre>...<pre>
/tmp/AusweisApp2/src/qml/HistoryModel.cpp:123:105: error: no matching function for call to ‘governikus::HistoryModel::connect(QPointer<governikus::HistorySettings>&, void (governikus::HistorySettings::*)(bool), governikus::HistoryModel* const, void (governikus::HistoryModel::*)(bool))’
  connect(mHistorySettings, &HistorySettings::fireEnabledChanged, this, &HistoryModel::fireEnabledChanged);
                                                                                                         ^
/tmp/AusweisApp2/src/qml/HistoryModel.cpp:123:105: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::HistorySettings>’
  connect(mHistorySettings, &HistorySettings::fireEnabledChanged, this, &HistoryModel::fireEnabledChanged);
                                                                                                         ^
</pre>...<pre>
/tmp/AusweisApp2/src/qml/HistoryModel.cpp: In member function ‘virtual bool governikus::HistoryModel::removeRows(int, int, const QModelIndex&)’:
/tmp/AusweisApp2/src/qml/HistoryModel.cpp:369:118: error: no matching function for call to ‘governikus::HistoryModel::disconnect(QPointer<governikus::HistorySettings>&, void (governikus::HistorySettings::*)(), governikus::HistoryModel* const, void (governikus::HistoryModel::*)())’
  disconnect(mHistorySettings, &HistorySettings::fireHistoryInfosChanged, this, &HistoryModel::onHistoryEntriesChanged);
                                                                                                                      ^
/tmp/AusweisApp2/src/qml/HistoryModel.cpp:369:118: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::HistorySettings>’
  disconnect(mHistorySettings, &HistorySettings::fireHistoryInfosChanged, this, &HistoryModel::onHistoryEntriesChanged);
                                                                                                                      ^
</pre>...<pre>
/tmp/AusweisApp2/src/qml/HistoryModel.cpp:371:115: error: no matching function for call to ‘governikus::HistoryModel::connect(QPointer<governikus::HistorySettings>&, void (governikus::HistorySettings::*)(), governikus::HistoryModel* const, void (governikus::HistoryModel::*)())’
  connect(mHistorySettings, &HistorySettings::fireHistoryInfosChanged, this, &HistoryModel::onHistoryEntriesChanged);
                                                                                                                   ^
/tmp/AusweisApp2/src/qml/HistoryModel.cpp:371:115: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::HistorySettings>’
  connect(mHistorySettings, &HistorySettings::fireHistoryInfosChanged, this, &HistoryModel::onHistoryEntriesChanged);
                                                                                                                   ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>
</details>
<details><summary><code>src/widget/DiagnosisGui.cpp</code> (Click to expand)</summary>
<pre>
/tmp/AusweisApp2/src/widget/DiagnosisGui.cpp: In member function ‘void governikus::DiagnosisGui::activate()’:
/tmp/AusweisApp2/src/widget/DiagnosisGui.cpp:50:72: error: no matching function for call to ‘governikus::DiagnosisGui::connect(QPointer<governikus::DiagnosisDialog>&, void (QDialog::*)(int), governikus::DiagnosisGui* const, void (governikus::DiagnosisGui::*)())’
  connect(mDialog, &QDialog::finished, this, &DiagnosisGui::fireFinished);
                                                                        ^
/tmp/AusweisApp2/src/widget/DiagnosisGui.cpp:50:72: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::DiagnosisDialog>’
  connect(mDialog, &QDialog::finished, this, &DiagnosisGui::fireFinished);
                                                                        ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>
</details>
<details><summary><code>src/widget/SetupAssistantGui.cpp</code> (Click to expand)</summary>
<pre>
/tmp/AusweisApp2/src/widget/SetupAssistantGui.cpp: In member function ‘void governikus::SetupAssistantGui::activate()’:
/tmp/AusweisApp2/src/widget/SetupAssistantGui.cpp:39:123: error: no matching function for call to ‘governikus::SetupAssistantGui::connect(QPointer<governikus::SetupAssistantWizard>&, void (governikus::SetupAssistantWizard::*)(), governikus::SetupAssistantGui* const, void (governikus::SetupAssistantGui::*)())’
   connect(mWizard, &SetupAssistantWizard::fireChangePinButtonClicked, this, &SetupAssistantGui::fireChangePinButtonClicked);
                                                                                                                           ^
/tmp/AusweisApp2/src/widget/SetupAssistantGui.cpp:39:123: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::SetupAssistantWizard>’
   connect(mWizard, &SetupAssistantWizard::fireChangePinButtonClicked, this, &SetupAssistantGui::fireChangePinButtonClicked);
                                                                                                                           ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>
</details>
<details><summary><code>src/widget/step/StepChooseCardGui.cpp</code> (Click to expand)</summary>
<pre>
/tmp/AusweisApp2/src/widget/step/StepChooseCardGui.cpp: In constructor ‘governikus::StepChooseCardGui::StepChooseCardGui(const QSharedPointer<governikus::AuthContext>&, governikus::AuthenticateStepsWidget*)’:
/tmp/AusweisApp2/src/widget/step/StepChooseCardGui.cpp:42:105: error: no matching function for call to ‘governikus::StepChooseCardGui::connect(QPointer<governikus::ReaderDeviceGui>&, void (governikus::ReaderDeviceGui::*)(), governikus::StepChooseCardGui* const, void (governikus::StepChooseCardGui::*)())’
  connect(mReaderDeviceGui, &ReaderDeviceGui::fireFinished, this, &StepChooseCardGui::onSubDialogFinished);
                                                                                                         ^
/tmp/AusweisApp2/src/widget/step/StepChooseCardGui.cpp:42:105: note:   mismatched types ‘const typename QtPrivate::FunctionPointer<Func>::Object*’ and ‘QPointer<governikus::ReaderDeviceGui>’
  connect(mReaderDeviceGui, &ReaderDeviceGui::fireFinished, this, &StepChooseCardGui::onSubDialogFinished);
                                                                                                         ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>
</details>

### ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Failed test cases

There are some tests that will not run properly without unexpected errors or exceptions.

<details><summary><code>135/167 Test #135: Test_network_NetworkManager ...............................***Failed               0.21 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>136/167 Test #136: Test_network_TlsChecker ...................................***Exception: SegFault  0.40 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>144/167 Test #144: Test_remote_device_RemoteConnector ........................***Exception: Other     0.37 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>148/167 Test #148: Test_remote_device_RemoteHelper ...........................***Exception: Other     0.42 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>153/167 Test #153: Test_remote_device_RemoteTlsServer ........................***Exception: SegFault  0.31 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>154/167 Test #154: Test_remote_device_RemoteWebSocketServer ..................***Exception: Other     0.63 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>156/167 Test #156: Test_securestorage_SecureStorage ..........................***Failed               0.05 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>157/167 Test #157: Test_securestorage_TlsConfiguration .......................***Failed               0.04 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>162/167 Test #162: Test_settings_KeyPair .....................................***Exception: Other     0.47 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>164/167 Test #164: Test_settings_RemoteServiceSettings .......................***Exception: Other     0.67 sec</code> (Click to expand)</summary>
<pre>
</pre>
</details>

### ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Build artifacts were created inside sources

There are some interim artifacts that will not create inside the build directory. Instead, they are created in the source directory. This indicates a problem in CMake configuration files.

<details><summary><code>resources/qml_stationary/AusweisApp2/Global/Category.jsc</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>resources/qml_stationary/AusweisApp2/Global/Constants.qmlc</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>resources/qml_stationary/AusweisApp2/Global/PlatformConstants.qmlc</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>resources/qml_stationary/AusweisApp2/Global/Utils.jsc</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>test/qml/test_Utils.qmlc</code> (Click to expand)</summary>
<pre>
</pre>
</details>
<details><summary><code>test/qml_stationary/AusweisApp2/Global/test_Utils.qmlc</code> (Click to expand)</summary>
<pre>
</pre>
</details>

### ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Local declaration shadows another object member

There are some few compile warnings about local declaration shadows another object member `[-Wshadow]`.

<details><summary><code>src/widget/AboutDialog.cpp</code> (Click to expand)</summary>
<pre>
/tmp/AusweisApp2/AusweisApp2/src/widget/AboutDialog.cpp: In constructor ‘governikus::AboutDialog::AboutDialog(QWidget*)’:
/tmp/AusweisApp2/src/widget/AboutDialog.cpp:49:14: warning: declaration of ‘size’ shadows a member of 'this' [-Wshadow]
  const QSize size = icon.actualSize(QSize(64, 64));
              ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>
</details>
<details><summary><code>src/widget/AppQtMainWidget.cpp</code> (Click to expand)</summary>
<pre>
/tmp/AusweisApp2/src/widget/AppQtMainWidget.cpp: In member function ‘void governikus::AppQtMainWidget::refreshLanguageButton()’:
/tmp/AusweisApp2/src/widget/AppQtMainWidget.cpp:588:14: warning: declaration of ‘locale’ shadows a member of 'this' [-Wshadow]
  const auto& locale = LanguageLoader::getInstance().getUsedLocale();
              ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>
</details>
<details><summary><code>src/widget/SetupAssistantWizard.cpp</code> (Click to expand)</summary>
<pre>
/tmp/AusweisApp2/src/widget/SetupAssistantWizard.cpp: In member function ‘QString governikus::SetupAssistantWizard::createAccessibleName(const QString&, const QString&) const’:
/tmp/AusweisApp2/src/widget/SetupAssistantWizard.cpp:74:7: warning: declaration of ‘result’ shadows a member of 'this' [-Wshadow]
  auto result = pName + QStringLiteral(". ") + tr("Step %1 of %2").arg(stepIndex, pageCount) + QStringLiteral(". ") + pText;
       ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>
</details>

## Dependencies

### Ubuntu standard packages

```
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install doxygen
sudo apt-get install doxygen-latex
sudo apt-get install graphviz
```
<details><summary>Version details (Click to expand)</summary>
<pre>
user@host:~$ g++ --version
g++ (Ubuntu 4.8.4-2ubuntu1~14.04.4) 4.8.4
Copyright (C) 2013 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
</pre><pre>
user@host:~$ doxygen --version
1.8.6
</pre><pre>
user@host:~$ dot -V
dot - graphviz version 2.36.0 (20140111.2315)
</pre><pre>
user@host:~$ latex --version
pdfTeX 3.1415926-2.5-1.40.14 (TeX Live 2013/Debian)
kpathsea version 6.1.1
Copyright 2013 Peter Breitenlohner (eTeX)/Han The Thanh (pdfTeX).
There is NO warranty.  Redistribution of this software is
covered by the terms of both the pdfTeX copyright and
the Lesser GNU General Public License.
For more information about these matters, see the file
named COPYING and the pdfTeX source.
Primary author of pdfTeX: Peter Breitenlohner (eTeX)/Han The Thanh (pdfTeX).
Compiled with libpng 1.2.49; using libpng 1.2.50
Compiled with zlib 1.2.8; using zlib 1.2.8
Compiled with poppler version 0.24.5
</pre>
</details>

### CMake 3.5.2

* https://launchpad.net/~rexut
  * https://launchpad.net/~rexut/+archive/ubuntu/recoil

```
sudo add-apt-repository ppa:rexut/recoil
sudo apt-get update
sudo apt-get upgrade
```
```
sudo apt-get install cmake
```
<details><summary>Version details (Click to expand)</summary>
<pre>
user@host:~$ cmake --version
cmake version 3.5.2
CMake suite maintained and supported by Kitware (kitware.com/cmake).
</pre>
</details>

### Install Qt 5.9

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
<details><summary>Version details (Click to expand)</summary>
<pre>
user@host:~$ /opt/qt59/bin/qtpaths --qt-version
5.9.6
</pre>
</details>

### Install OpenSSL 1.1.0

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
<details><summary>Version details (Click to expand)</summary>
<pre>
user@host:~$ openssl version
OpenSSL 1.1.0h  27 Mar 2018
</pre>
</details>

### Install Oracle Java 8 JDK

* http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html
* https://wiki.ubuntuusers.de/Java/Installation/Oracle_Java/Java_8/#PPA
* https://launchpad.net/~webupd8team
  * https://launchpad.net/~webupd8team/+archive/ubuntu/java

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
```
```
sudo apt-get install oracle-java8-installer
sudo apt-get install oracle-java8-set-default
```
<details><summary>Version details (Click to expand)</summary>
<pre>
user@host:~$ java -version
java version "1.8.0_181"
Java(TM) SE Runtime Environment (build 1.8.0_181-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.181-b13, mixed mode)
</pre><pre>
user@host:~$ javac -version
javac 1.8.0_181
</pre>
</details>

### Install Git 2.18.0

* http://www.li-pro.de/administration/ubuntu/cue/git_aktuell_halten#loesung
* https://launchpad.net/~pdoes
  * https://launchpad.net/~pdoes/+archive/ubuntu/ppa

```
sudo add-apt-repository ppa:pdoes/ppa
sudo apt-get update
sudo apt-get upgrade
```
```
sudo apt-get install git
```
<details><summary>Version details (Click to expand)</summary>
<pre>
user@host:~$ git --version
git version 2.18.0
</pre>
</details>

### Install Sphinx 1.4 in a special Python 2 virtual environment

* https://wiki.ubuntuusers.de/virtualenv/
* https://packagecontrol.io/packages/Virtualenv
* http://www.sphinx-doc.org/en/1.4/
  * http://www.sphinx-doc.org/en/1.4/tutorial.html#install-sphinx

#### Python 2 virtual environment

```
sudo apt-get install python-virtualenv
mkdir -p $HOME/bin
python2 -m virtualenv --python=python2 --clear --always-copy $HOME/bin/Sphinx14
source $HOME/bin/Sphinx14/bin/activate
python -m pip list --outdated | cut -d' ' -f1 | xargs python -m pip install --upgrade
deactivate 
```

#### Sphinx 1.4 into the virtual environment

```
source $HOME/bin/Sphinx14/bin/activate
python -m pip install 'sphinx<1.5'
python -m pip install sphinx_rtd_theme
deactivate 
```

## Try-out

### Clone

```
git clone git@github.com:rexut/AusweisApp2.git
```

### Buildenvironment

#### Use Qt 5.9

```
source /opt/qt59/bin/qt59-env.sh 
```

#### Use Sphinx 1.4

```
source $HOME/bin/Sphinx14/bin/activate
```

### Configure

```
rm -rf "$PWD/AusweisApp2-build" && \
mkdir "$PWD/AusweisApp2-build" && \
cmake -E chdir "$PWD/AusweisApp2-build" \
cmake -DCMAKE_INSTALL_PREFIX:STRING="$PWD/AusweisApp2-dist" "$PWD/AusweisApp2"
```
<details><summary>Example output (Click to expand)</summary>
<u>Compiler:</u>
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
</pre><u>Optional tools:</u><pre>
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
-- CMAKE_INSTALL_PREFIX: .../AusweisApp2-dist
-- CMAKE_BUILD_TYPE: DEBUG
-- CMAKE_PREFIX_PATH: 
-- CMAKE_INCLUDE_PATH: 
-- CMAKE_LIBRARY_PATH: 
-- CMAKE_SYSTEM_PREFIX_PATH: /usr/local;/usr;/;/usr;.../AusweisApp2-dist
-- CMAKE_SYSTEM_INCLUDE_PATH: /usr/include/w32api;/usr/X11R6/include;/usr/include/X11;/usr/pkg/include;/opt/csw/include;/opt/include;/usr/openwin/include
</pre><u>CMake:</u><pre>
<b>-- CMAKE_VERSION: 3.5.2</b>
</pre><pre>
-- CMAKE_SYSROOT: 
-- CMAKE_SYSROOT_LINK: 
-- CMAKE_SYSROOT_COMPILE: 
-- CMAKE_SYSTEM_PROCESSOR: x86_64
-- BUILD_SHARED_LIBS: OFF
-- QT_HOST_PREFIX: /opt/qt59
-- QT_TRANSLATIONS_DIR: /opt/qt59//translations
</pre><u>OpenSSL:</u><pre>
<b>-- Found OpenSSL: /usr/lib/x86_64-linux-gnu/libssl.so;/usr/lib/x86_64-linux-gnu/libcrypto.so (found suitable version "1.1.0h", minimum required is "1.1") </b>
</pre><pre>
-- Found PkgConfig: /usr/bin/pkg-config (found version "0.26") 
</pre><u>PCSCLite:</u><pre>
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

### Build

```
cmake --build "$PWD/AusweisApp2-build" --target cppcheck.report && \
cmake --build "$PWD/AusweisApp2-build" --target all && \
cmake --build "$PWD/AusweisApp2-build" --target test || echo 'IGNORE TEST FAILURES' && \
cmake --build "$PWD/AusweisApp2-build" --target notes && \
cmake -E chdir "$PWD/AusweisApp2-build/docs/notes/latex/de" make all && \
cmake --build "$PWD/AusweisApp2-build" --target sdk && \
cmake -E chdir "$PWD/AusweisApp2-build/docs/sdk/latex/en" make all && \
cmake --build "$PWD/AusweisApp2-build" --target doxy && \
cmake -E chdir "$PWD/AusweisApp2-build/doc/latex" make all
```
<details><summary>Example output (Click to expand)</summary>
<u>Static C/C++ code analysis (cppcheck):</u><pre>
Scanning dependencies of target cppcheck.report
Generating cppcheck.xml
Built target cppcheck.report
</pre><u>AusweisApp (all):</u><pre>
Scanning dependencies of target AusweisAppRcc
[  0%] Built target AusweisAppRcc
</pre>...<pre>
Scanning dependencies of target AusweisAppWidget
[ 36%] Building CXX object src/widget/CMakeFiles/AusweisAppWidget.dir/AboutDialog.cpp.o
.../AusweisApp2/src/widget/AboutDialog.cpp: <b>In constructor ‘governikus::AboutDialog::AboutDialog(QWidget*)’:</b>
.../AusweisApp2/src/widget/AboutDialog.cpp:49:14: <b>warning: declaration of ‘size’ shadows a member of 'this' [-Wshadow]</b>
  const QSize size = icon.actualSize(QSize(64, 64));
              ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>...<pre>
[ 37%] Building CXX object src/widget/CMakeFiles/AusweisAppWidget.dir/AppQtMainWidget.cpp.o
.../AusweisApp2/src/widget/AppQtMainWidget.cpp: <b>In member function ‘void governikus::AppQtMainWidget::refreshLanguageButton()’:</b>
.../AusweisApp2/src/widget/AppQtMainWidget.cpp:588:14: <b>warning: declaration of ‘locale’ shadows a member of 'this' [-Wshadow]</b>
  const auto& locale = LanguageLoader::getInstance().getUsedLocale();
              ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>...<pre>
[ 39%] Building CXX object src/widget/CMakeFiles/AusweisAppWidget.dir/SetupAssistantWizard.cpp.o
.../AusweisApp2/src/widget/SetupAssistantWizard.cpp: <b>In member function ‘QString governikus::SetupAssistantWizard::createAccessibleName(const QString&, const QString&) const’:</b>
.../AusweisApp2/src/widget/SetupAssistantWizard.cpp:74:7: <b>warning: declaration of ‘result’ shadows a member of 'this' [-Wshadow]</b>
  auto result = pName + QStringLiteral(". ") + tr("Step %1 of %2").arg(stepIndex, pageCount) + QStringLiteral(". ") + pText;
       ^
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-gnu-zero-variadic-macro-arguments" [enabled by default]
</pre>...<pre>
Scanning dependencies of target Test_core_states_TermsOfUsage
[100%] Building CXX object test/qt/CMakeFiles/Test_core_states_TermsOfUsage.dir/core/states/test_TermsOfUsage.cpp.o
[100%] Building CXX object test/qt/CMakeFiles/Test_core_states_TermsOfUsage.dir/Test_core_states_TermsOfUsage_automoc.cpp.o
[100%] Linking CXX executable Test_core_states_TermsOfUsage
[100%] Built target Test_core_states_TermsOfUsage
</pre><u>Unit tests (test):</u><pre>
Running tests...
Test project .../AusweisApp2-build
        Start   1: Test_test_Utils.qml
  1/167 Test   #1: Test_test_Utils.qml .......................................   Passed    0.06 sec
        Start   2: Test_AusweisApp2_Global_Utils.qml
  2/167 Test   #2: Test_AusweisApp2_Global_Utils.qml .........................   Passed    0.06 sec
        Start   3: Test_activation_webservice_Template
  3/167 Test   #3: Test_activation_webservice_Template .......................   Passed    0.01 sec
        Start   4: Test_activation_webservice_WebserviceActivationHandler
  4/167 Test   #4: Test_activation_webservice_WebserviceActivationHandler ....   Passed    0.02 sec
        Start   5: Test_aidl_PskManager
  5/167 Test   #5: Test_aidl_PskManager ......................................   Passed    0.02 sec
        Start   6: Test_card_asn1_AccessRoleAndRight
  6/167 Test   #6: Test_card_asn1_AccessRoleAndRight .........................   Passed    0.02 sec
        Start   7: Test_card_asn1_Asn1BCDDateUtil
  7/167 Test   #7: Test_card_asn1_Asn1BCDDateUtil ............................   Passed    0.01 sec
        Start   8: Test_card_asn1_Asn1IntegerUtil
  8/167 Test   #8: Test_card_asn1_Asn1IntegerUtil ............................   Passed    0.01 sec
        Start   9: Test_card_asn1_Asn1ObjectUtil
  9/167 Test   #9: Test_card_asn1_Asn1ObjectUtil .............................   Passed    0.01 sec
        Start  10: Test_card_asn1_Asn1OctetStringUtil
 10/167 Test  #10: Test_card_asn1_Asn1OctetStringUtil ........................   Passed    0.02 sec
        Start  11: Test_card_asn1_Asn1StringUtil
 11/167 Test  #11: Test_card_asn1_Asn1StringUtil .............................   Passed    0.01 sec
        Start  12: Test_card_asn1_Asn1TypeUtil
 12/167 Test  #12: Test_card_asn1_Asn1TypeUtil ...............................   Passed    0.01 sec
        Start  13: Test_card_asn1_Asn1Util
 13/167 Test  #13: Test_card_asn1_Asn1Util ...................................   Passed    0.01 sec
        Start  14: Test_card_asn1_AuxiliaryAuthenticatedData
 14/167 Test  #14: Test_card_asn1_AuxiliaryAuthenticatedData .................   Passed    0.02 sec
        Start  15: Test_card_asn1_CVCertificate
 15/167 Test  #15: Test_card_asn1_CVCertificate ..............................   Passed    0.02 sec
        Start  16: Test_card_asn1_CVCertificateBody
 16/167 Test  #16: Test_card_asn1_CVCertificateBody ..........................   Passed    0.01 sec
        Start  17: Test_card_asn1_CVCertificateChainBuilder
 17/167 Test  #17: Test_card_asn1_CVCertificateChainBuilder ..................   Passed    0.02 sec
        Start  18: Test_card_asn1_CertificateDescription
 18/167 Test  #18: Test_card_asn1_CertificateDescription .....................   Passed    0.01 sec
        Start  19: Test_card_asn1_ChainBuilder
 19/167 Test  #19: Test_card_asn1_ChainBuilder ...............................   Passed    0.89 sec
        Start  20: Test_card_asn1_Chat
 20/167 Test  #20: Test_card_asn1_Chat .......................................   Passed    0.02 sec
        Start  21: Test_card_asn1_ChipAuthenticationInfo
 21/167 Test  #21: Test_card_asn1_ChipAuthenticationInfo .....................   Passed    0.02 sec
        Start  22: Test_card_asn1_EcdsaPublicKey
 22/167 Test  #22: Test_card_asn1_EcdsaPublicKey .............................   Passed    0.02 sec
        Start  23: Test_card_asn1_KnownOIDs
 23/167 Test  #23: Test_card_asn1_KnownOIDs ..................................   Passed    0.02 sec
        Start  24: Test_card_asn1_PACEInfo
 24/167 Test  #24: Test_card_asn1_PACEInfo ...................................   Passed    0.02 sec
        Start  25: Test_card_asn1_SecurityInfo
 25/167 Test  #25: Test_card_asn1_SecurityInfo ...............................   Passed    0.02 sec
        Start  26: Test_card_asn1_SecurityInfos
 26/167 Test  #26: Test_card_asn1_SecurityInfos ..............................   Passed    0.02 sec
        Start  27: Test_card_asn1_SignatureChecker
 27/167 Test  #27: Test_card_asn1_SignatureChecker ...........................   Passed    0.02 sec
        Start  28: Test_card_asn1_efCardAccess
 28/167 Test  #28: Test_card_asn1_efCardAccess ...............................   Passed    0.02 sec
        Start  29: Test_card_asn1_efCardSecurity
 29/167 Test  #29: Test_card_asn1_efCardSecurity .............................   Passed    0.02 sec
        Start  30: Test_card_base_command_BaseCardCommand
 30/167 Test  #30: Test_card_base_command_BaseCardCommand ....................   Passed    0.03 sec
        Start  31: Test_card_base_command_TransmitCommand
 31/167 Test  #31: Test_card_base_command_TransmitCommand ....................   Passed    0.01 sec
        Start  32: Test_card_base_Apdu
 32/167 Test  #32: Test_card_base_Apdu .......................................   Passed    0.01 sec
        Start  33: Test_card_base_PinModify
 33/167 Test  #33: Test_card_base_PinModify ..................................   Passed    0.01 sec
        Start  34: Test_card_base_PinModifyOutput
 34/167 Test  #34: Test_card_base_PinModifyOutput ............................   Passed    0.01 sec
        Start  35: Test_card_bluetooth_BluetoothMessage
 35/167 Test  #35: Test_card_bluetooth_BluetoothMessage ......................   Passed    0.01 sec
        Start  36: Test_card_bluetooth_BluetoothMessageParameterMaxMsgSize
 36/167 Test  #36: Test_card_bluetooth_BluetoothMessageParameterMaxMsgSize ...   Passed    0.01 sec
        Start  37: Test_card_bluetooth_BluetoothMessageParser
 37/167 Test  #37: Test_card_bluetooth_BluetoothMessageParser ................   Passed    0.01 sec
        Start  38: Test_card_pace_CipherMAC
 38/167 Test  #38: Test_card_pace_CipherMAC ..................................   Passed    0.01 sec
        Start  39: Test_card_pace_EcUtil
 39/167 Test  #39: Test_card_pace_EcUtil .....................................   Passed    0.01 sec
        Start  40: Test_card_pace_EcdhKeyAgreement
 40/167 Test  #40: Test_card_pace_EcdhKeyAgreement ...........................   Passed    0.03 sec
        Start  41: Test_card_pace_EllipticCurveFactory
 41/167 Test  #41: Test_card_pace_EllipticCurveFactory .......................   Passed    0.01 sec
        Start  42: Test_card_pace_KeyDerivationFunction
 42/167 Test  #42: Test_card_pace_KeyDerivationFunction ......................   Passed    0.01 sec
        Start  43: Test_card_pace_PaceHandler
 43/167 Test  #43: Test_card_pace_PaceHandler ................................   Passed    0.05 sec
        Start  44: Test_card_pace_SymmetricCipher
 44/167 Test  #44: Test_card_pace_SymmetricCipher ............................   Passed    0.01 sec
        Start  45: Test_card_pcsc_PcscUtils
 45/167 Test  #45: Test_card_pcsc_PcscUtils ..................................   Passed    0.01 sec
        Start  46: Test_card_pcsc_pcscReaderFeature
 46/167 Test  #46: Test_card_pcsc_pcscReaderFeature ..........................   Passed    0.01 sec
        Start  47: Test_card_pcsc_pcscReaderPaceCapability
 47/167 Test  #47: Test_card_pcsc_pcscReaderPaceCapability ...................   Passed    0.01 sec
        Start  48: Test_card_remote_RemoteReaderManagerPlugin
 48/167 Test  #48: Test_card_remote_RemoteReaderManagerPlugin ................   Passed    0.07 sec
        Start  49: Test_card_CommandApdu
 49/167 Test  #49: Test_card_CommandApdu .....................................   Passed    0.01 sec
        Start  50: Test_card_EstablishPACEChannelBuilder
 50/167 Test  #50: Test_card_EstablishPACEChannelBuilder .....................   Passed    0.01 sec
        Start  51: Test_card_EstablishPACEChannelOutput
 51/167 Test  #51: Test_card_EstablishPACEChannelOutput ......................   Passed    0.01 sec
        Start  52: Test_card_EstablishPACEChannelParser
 52/167 Test  #52: Test_card_EstablishPACEChannelParser ......................   Passed    0.01 sec
        Start  53: Test_card_GeneralAuthenticateResponse
 53/167 Test  #53: Test_card_GeneralAuthenticateResponse .....................   Passed    0.01 sec
        Start  54: Test_card_MSEBuilder
 54/167 Test  #54: Test_card_MSEBuilder ......................................   Passed    0.01 sec
        Start  55: Test_card_ReaderManager
 55/167 Test  #55: Test_card_ReaderManager ...................................   Passed    0.05 sec
        Start  56: Test_card_SecureMessaging
 56/167 Test  #56: Test_card_SecureMessaging .................................   Passed    0.02 sec
        Start  57: Test_card_SecureMessagingResponse
 57/167 Test  #57: Test_card_SecureMessagingResponse .........................   Passed    0.02 sec
        Start  58: Test_cli_UIPlugInCli
 58/167 Test  #58: Test_cli_UIPlugInCli ......................................   Passed    0.02 sec
        Start  59: Test_configuration_ProviderConfiguration
 59/167 Test  #59: Test_configuration_ProviderConfiguration ..................   Passed    0.04 sec
        Start  60: Test_configuration_ProviderConfigurationParser
 60/167 Test  #60: Test_configuration_ProviderConfigurationParser ............   Passed    0.04 sec
        Start  61: Test_configuration_ReaderConfiguration
 61/167 Test  #61: Test_configuration_ReaderConfiguration ....................   Passed    0.07 sec
        Start  62: Test_configuration_ReaderConfigurationEntryParser
 62/167 Test  #62: Test_configuration_ReaderConfigurationEntryParser .........   Passed    0.02 sec
        Start  63: Test_configuration_ReaderConfigurationParser
 63/167 Test  #63: Test_configuration_ReaderConfigurationParser ..............   Passed    0.02 sec
        Start  64: Test_core_context_AuthContext
 64/167 Test  #64: Test_core_context_AuthContext .............................   Passed    0.02 sec
        Start  65: Test_core_controller_ChangePinController
 65/167 Test  #65: Test_core_controller_ChangePinController ..................   Passed    0.02 sec
        Start  66: Test_core_paos_invoke_DidAuthenticateResponseEAC1
 66/167 Test  #66: Test_core_paos_invoke_DidAuthenticateResponseEAC1 .........   Passed    0.01 sec
        Start  67: Test_core_paos_invoke_DidAuthenticateResponseEAC2
 67/167 Test  #67: Test_core_paos_invoke_DidAuthenticateResponseEAC2 .........   Passed    0.01 sec
        Start  68: Test_core_paos_invoke_DisconnectResponse
 68/167 Test  #68: Test_core_paos_invoke_DisconnectResponse ..................   Passed    0.01 sec
        Start  69: Test_core_paos_invoke_PaosCreator
 69/167 Test  #69: Test_core_paos_invoke_PaosCreator .........................   Passed    0.01 sec
        Start  70: Test_core_paos_invoke_StartPaos
 70/167 Test  #70: Test_core_paos_invoke_StartPaos ...........................   Passed    0.01 sec
        Start  71: Test_core_paos_invoke_TransmitResponse
 71/167 Test  #71: Test_core_paos_invoke_TransmitResponse ....................   Passed    0.01 sec
        Start  72: Test_core_paos_retrieve_DidAuthenticateEac1
 72/167 Test  #72: Test_core_paos_retrieve_DidAuthenticateEac1 ...............   Passed    0.02 sec
        Start  73: Test_core_paos_retrieve_DidAuthenticateEac2
 73/167 Test  #73: Test_core_paos_retrieve_DidAuthenticateEac2 ...............   Passed    0.01 sec
        Start  74: Test_core_paos_retrieve_DidAuthenticateEacAdditional
 74/167 Test  #74: Test_core_paos_retrieve_DidAuthenticateEacAdditional ......   Passed    0.01 sec
        Start  75: Test_core_paos_retrieve_InitializeFramework
 75/167 Test  #75: Test_core_paos_retrieve_InitializeFramework ...............   Passed    0.01 sec
        Start  76: Test_core_paos_retrieve_StartPAOSResponse
 76/167 Test  #76: Test_core_paos_retrieve_StartPAOSResponse .................   Passed    0.01 sec
        Start  77: Test_core_paos_retrieve_transmit
 77/167 Test  #77: Test_core_paos_retrieve_transmit ..........................   Passed    0.01 sec
        Start  78: Test_core_paos_MessageIdHandler
 78/167 Test  #78: Test_core_paos_MessageIdHandler ...........................   Passed    0.01 sec
        Start  79: Test_core_paos_PaosMessage
 79/167 Test  #79: Test_core_paos_PaosMessage ................................   Passed    0.01 sec
        Start  80: Test_core_paos_RequestType
 80/167 Test  #80: Test_core_paos_RequestType ................................   Passed    0.01 sec
        Start  81: Test_core_paos_UserAgent
 81/167 Test  #81: Test_core_paos_UserAgent ..................................   Passed    0.01 sec
        Start  82: Test_core_paos_paoshandler
 82/167 Test  #82: Test_core_paos_paoshandler ................................   Passed    0.01 sec
        Start  83: Test_core_states_StateCertificateDescriptionCheck
 83/167 Test  #83: Test_core_states_StateCertificateDescriptionCheck .........   Passed    0.10 sec
        Start  84: Test_core_states_StateCheckRefreshAddress
 84/167 Test  #84: Test_core_states_StateCheckRefreshAddress .................   Passed    0.14 sec
        Start  85: Test_core_states_StateExtractCvcsFromEac1InputType
 85/167 Test  #85: Test_core_states_StateExtractCvcsFromEac1InputType ........   Passed    0.08 sec
        Start  86: Test_core_states_StateGenericSendReceive
 86/167 Test  #86: Test_core_states_StateGenericSendReceive ..................   Passed    0.11 sec
        Start  87: Test_core_states_StateInitializeFramework
 87/167 Test  #87: Test_core_states_StateInitializeFramework .................   Passed    0.02 sec
        Start  88: Test_core_states_StatePreVerification
 88/167 Test  #88: Test_core_states_StatePreVerification .....................   Passed    0.17 sec
        Start  89: Test_core_states_StateProcessCertificatesFromEac2
 89/167 Test  #89: Test_core_states_StateProcessCertificatesFromEac2 .........   Passed    0.10 sec
        Start  90: Test_core_states_StateRedirectBrowser
 90/167 Test  #90: Test_core_states_StateRedirectBrowser .....................   Passed    0.03 sec
        Start  91: Test_core_states_StateStartPaosResponse
 91/167 Test  #91: Test_core_states_StateStartPaosResponse ...................   Passed    0.02 sec
        Start  92: Test_core_states_TermsOfUsage
 92/167 Test  #92: Test_core_states_TermsOfUsage .............................   Passed    0.02 sec
        Start  93: Test_core_CertificateChecker
 93/167 Test  #93: Test_core_CertificateChecker ..............................   Passed    0.03 sec
        Start  94: Test_core_SelfAuthenticationData
 94/167 Test  #94: Test_core_SelfAuthenticationData ..........................   Passed    0.02 sec
        Start  95: Test_core_TcToken
 95/167 Test  #95: Test_core_TcToken .........................................   Passed    0.02 sec
        Start  96: Test_drivers_ReaderDetector
 96/167 Test  #96: Test_drivers_ReaderDetector ...............................   Passed    0.03 sec
        Start  97: Test_export_PdfExporter
 97/167 Test  #97: Test_export_PdfExporter ...................................   Passed    0.48 sec
        Start  98: Test_file_provider_Downloader
 98/167 Test  #98: Test_file_provider_Downloader .............................   Passed    0.10 sec
        Start  99: Test_file_provider_FileProvider
 99/167 Test  #99: Test_file_provider_FileProvider ...........................   Passed    0.03 sec
        Start 100: Test_file_provider_UpdatableFile
100/167 Test #100: Test_file_provider_UpdatableFile ..........................   Passed    0.04 sec
        Start 101: Test_global_BuildHelper
101/167 Test #101: Test_global_BuildHelper ...................................   Passed    0.01 sec
        Start 102: Test_global_CardReturnCode
102/167 Test #102: Test_global_CardReturnCode ................................   Passed    0.01 sec
        Start 103: Test_global_DeviceInfo
103/167 Test #103: Test_global_DeviceInfo ....................................   Passed    0.01 sec
        Start 104: Test_global_EnumHelper
104/167 Test #104: Test_global_EnumHelper ....................................   Passed    0.01 sec
        Start 105: Test_global_Env
105/167 Test #105: Test_global_Env ...........................................   Passed    0.01 sec
        Start 106: Test_global_FileDestination
106/167 Test #106: Test_global_FileDestination ...............................   Passed    0.01 sec
        Start 107: Test_global_FuncUtils
107/167 Test #107: Test_global_FuncUtils .....................................   Passed    0.01 sec
        Start 108: Test_global_Initializer
108/167 Test #108: Test_global_Initializer ...................................   Passed    0.01 sec
        Start 109: Test_global_LanguageLoader
109/167 Test #109: Test_global_LanguageLoader ................................   Passed    0.28 sec
        Start 110: Test_global_LogHandler
110/167 Test #110: Test_global_LogHandler ....................................   Passed    0.26 sec
        Start 111: Test_global_Randomizer
111/167 Test #111: Test_global_Randomizer ....................................   Passed    0.01 sec
        Start 112: Test_global_ResourceLoader
112/167 Test #112: Test_global_ResourceLoader ................................   Passed    0.01 sec
        Start 113: Test_global_ScopeGuard
113/167 Test #113: Test_global_ScopeGuard ....................................   Passed    0.01 sec
        Start 114: Test_global_VersionInfo
114/167 Test #114: Test_global_VersionInfo ...................................   Passed    0.01 sec
        Start 115: Test_global_VersionNumber
115/167 Test #115: Test_global_VersionNumber .................................   Passed    0.01 sec
        Start 116: Test_global_result
116/167 Test #116: Test_global_result ........................................   Passed    0.01 sec
        Start 117: Test_jsonapi_Message
117/167 Test #117: Test_jsonapi_Message ......................................   Passed    0.02 sec
        Start 118: Test_jsonapi_MsgContext
118/167 Test #118: Test_jsonapi_MsgContext ...................................   Passed    0.01 sec
        Start 119: Test_jsonapi_MsgHandler
119/167 Test #119: Test_jsonapi_MsgHandler ...................................   Passed    0.01 sec
        Start 120: Test_jsonapi_MsgHandlerAccessRights
120/167 Test #120: Test_jsonapi_MsgHandlerAccessRights .......................   Passed    0.03 sec
        Start 121: Test_jsonapi_MsgHandlerApiLevel
121/167 Test #121: Test_jsonapi_MsgHandlerApiLevel ...........................   Passed    0.01 sec
        Start 122: Test_jsonapi_MsgHandlerAuth
122/167 Test #122: Test_jsonapi_MsgHandlerAuth ...............................   Passed    0.01 sec
        Start 123: Test_jsonapi_MsgHandlerCertificate
123/167 Test #123: Test_jsonapi_MsgHandlerCertificate ........................   Passed    0.01 sec
        Start 124: Test_jsonapi_MsgHandlerEnterCan
124/167 Test #124: Test_jsonapi_MsgHandlerEnterCan ...........................   Passed    0.03 sec
        Start 125: Test_jsonapi_MsgHandlerEnterPin
125/167 Test #125: Test_jsonapi_MsgHandlerEnterPin ...........................   Passed    0.03 sec
        Start 126: Test_jsonapi_MsgHandlerEnterPuk
126/167 Test #126: Test_jsonapi_MsgHandlerEnterPuk ...........................   Passed    0.06 sec
        Start 127: Test_jsonapi_MsgHandlerInsertCard
127/167 Test #127: Test_jsonapi_MsgHandlerInsertCard .........................   Passed    0.05 sec
        Start 128: Test_jsonapi_MsgHandlerInternalError
128/167 Test #128: Test_jsonapi_MsgHandlerInternalError ......................   Passed    0.02 sec
        Start 129: Test_jsonapi_MsgHandlerReader
129/167 Test #129: Test_jsonapi_MsgHandlerReader .............................   Passed    0.06 sec
        Start 130: Test_jsonapi_MsgHandlerReaderList
130/167 Test #130: Test_jsonapi_MsgHandlerReaderList .........................   Passed    0.04 sec
        Start 131: Test_network_DatagramHandlerImpl
131/167 Test #131: Test_network_DatagramHandlerImpl ..........................   Passed    0.01 sec
        Start 132: Test_network_HttpRequest
132/167 Test #132: Test_network_HttpRequest ..................................   Passed    0.01 sec
        Start 133: Test_network_HttpResponse
133/167 Test #133: Test_network_HttpResponse .................................   Passed    0.01 sec
        Start 134: Test_network_HttpServer
134/167 Test #134: Test_network_HttpServer ...................................   Passed    0.08 sec
        Start 135: Test_network_NetworkManager
135/167 Test #135: Test_network_NetworkManager ...............................***Failed    0.21 sec
        Start 136: Test_network_TlsChecker
136/167 Test #136: Test_network_TlsChecker ...................................***Exception: SegFault  0.40 sec
        Start 137: Test_network_UrlUtil
137/167 Test #137: Test_network_UrlUtil ......................................   Passed    0.01 sec
        Start 138: Test_network_WifiInfo
138/167 Test #138: Test_network_WifiInfo .....................................   Passed    0.01 sec
        Start 139: Test_qml_ProviderModel
139/167 Test #139: Test_qml_ProviderModel ....................................   Passed    0.02 sec
        Start 140: Test_remote_device_messages_IfdModifyPin
140/167 Test #140: Test_remote_device_messages_IfdModifyPin ..................   Passed    0.02 sec
        Start 141: Test_remote_device_messages_IfdModifyPinResponse
141/167 Test #141: Test_remote_device_messages_IfdModifyPinResponse ..........   Passed    0.01 sec
        Start 142: Test_remote_device_messages_IfdVersion
142/167 Test #142: Test_remote_device_messages_IfdVersion ....................   Passed    0.01 sec
        Start 143: Test_remote_device_RemoteClientImpl
143/167 Test #143: Test_remote_device_RemoteClientImpl .......................   Passed    0.02 sec
        Start 144: Test_remote_device_RemoteConnector
144/167 Test #144: Test_remote_device_RemoteConnector ........................***Exception: Other  0.37 sec
        Start 145: Test_remote_device_RemoteDeviceDescriptor
145/167 Test #145: Test_remote_device_RemoteDeviceDescriptor .................   Passed    0.01 sec
        Start 146: Test_remote_device_RemoteDeviceListImpl
146/167 Test #146: Test_remote_device_RemoteDeviceListImpl ...................   Passed    0.02 sec
        Start 147: Test_remote_device_RemoteDispImpl
147/167 Test #147: Test_remote_device_RemoteDispImpl .........................   Passed    0.06 sec
        Start 148: Test_remote_device_RemoteHelper
148/167 Test #148: Test_remote_device_RemoteHelper ...........................***Exception: Other  0.42 sec
        Start 149: Test_remote_device_RemoteMessageParser
149/167 Test #149: Test_remote_device_RemoteMessageParser ....................   Passed    0.01 sec
        Start 150: Test_remote_device_RemoteMessages
150/167 Test #150: Test_remote_device_RemoteMessages .........................   Passed    0.01 sec
        Start 151: Test_remote_device_RemoteReaderAdvertiser
151/167 Test #151: Test_remote_device_RemoteReaderAdvertiser .................   Passed    0.59 sec
        Start 152: Test_remote_device_RemoteServer
152/167 Test #152: Test_remote_device_RemoteServer ...........................   Passed    0.07 sec
        Start 153: Test_remote_device_RemoteTlsServer
153/167 Test #153: Test_remote_device_RemoteTlsServer ........................***Exception: SegFault  0.31 sec
        Start 154: Test_remote_device_RemoteWebSocketServer
154/167 Test #154: Test_remote_device_RemoteWebSocketServer ..................***Exception: Other  0.63 sec
        Start 155: Test_remote_device_ServerMessageHandler
155/167 Test #155: Test_remote_device_ServerMessageHandler ...................   Passed    0.05 sec
        Start 156: Test_securestorage_SecureStorage
156/167 Test #156: Test_securestorage_SecureStorage ..........................***Failed    0.05 sec
        Start 157: Test_securestorage_TlsConfiguration
157/167 Test #157: Test_securestorage_TlsConfiguration .......................***Failed    0.04 sec
        Start 158: Test_services_AppUpdatr
158/167 Test #158: Test_services_AppUpdatr ...................................   Passed    0.09 sec
        Start 159: Test_settings_AppSettings
159/167 Test #159: Test_settings_AppSettings .................................   Passed    0.01 sec
        Start 160: Test_settings_GeneralSettings
160/167 Test #160: Test_settings_GeneralSettings .............................   Passed    0.57 sec
        Start 161: Test_settings_HistorySettings
161/167 Test #161: Test_settings_HistorySettings .............................   Passed    0.14 sec
        Start 162: Test_settings_KeyPair
162/167 Test #162: Test_settings_KeyPair .....................................***Exception: Other  0.47 sec
        Start 163: Test_settings_PreVerificationSettings
163/167 Test #163: Test_settings_PreVerificationSettings .....................   Passed    0.22 sec
        Start 164: Test_settings_RemoteServiceSettings
164/167 Test #164: Test_settings_RemoteServiceSettings .......................***Exception: Other  0.67 sec
        Start 165: Test_websocket_UIPlugInWebSocket
165/167 Test #165: Test_websocket_UIPlugInWebSocket ..........................   Passed    0.94 sec
        Start 166: Test_widget_HelpAction
166/167 Test #166: Test_widget_HelpAction ....................................   Passed    0.03 sec
        Start 167: Test_widget_ReaderDriverModel
167/167 Test #167: Test_widget_ReaderDriverModel .............................   Passed    0.10 sec

94% tests passed, 10 tests failed out of 167

Label Time Summary:
ausweisapp    =  11.59 sec (165 tests)
qml           =   0.13 sec (2 tests)

Total Test time (real) =  11.88 sec

The following tests FAILED:
	135 - Test_network_NetworkManager (Failed)
	136 - Test_network_TlsChecker (SEGFAULT)
	144 - Test_remote_device_RemoteConnector (OTHER_FAULT)
	148 - Test_remote_device_RemoteHelper (OTHER_FAULT)
	153 - Test_remote_device_RemoteTlsServer (SEGFAULT)
	154 - Test_remote_device_RemoteWebSocketServer (OTHER_FAULT)
	156 - Test_securestorage_SecureStorage (Failed)
	157 - Test_securestorage_TlsConfiguration (Failed)
	162 - Test_settings_KeyPair (OTHER_FAULT)
	164 - Test_settings_RemoteServiceSettings (OTHER_FAULT)
Errors while running CTest
make: *** [test] Fehler 8
</pre><u>Internal API documentation (doxy):</u><pre>
Scanning dependencies of target doxy
Generating doxygen
</pre>...<pre>
finished...
Built target doxy
</pre>
</details>

### Install

```
cmake --build "$PWD/AusweisApp2-build" --target install && \
mkdir -p "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/notes" && \
cp -av "$PWD/AusweisApp2-build/docs/notes/html/de" \
       "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/notes/html" && \
cp -av "$PWD/AusweisApp2-build/docs/notes/singlehtml/de" \
       "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/notes/singlehtml" && \
cp -av "$PWD/AusweisApp2-build/docs/notes/latex/de/AusweisApp2"*.pdf \
       "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/notes" && \
mkdir -p "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/sdk" && \
cp -av "$PWD/AusweisApp2-build/docs/sdk/html/en" \
       "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/sdk/html" && \
cp -av "$PWD/AusweisApp2-build/docs/sdk/latex/en/AusweisApp2"*.pdf \
       "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/sdk" && \
mkdir -p "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/internal" && \
cp -av "$PWD/AusweisApp2-build/doc/html" \
       "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/internal/html" && \
cp -av "$PWD/AusweisApp2-build/doc/latex/refman"*.pdf \
       "$PWD/AusweisApp2-dist/share/doc/AusweisApp2/internal"
```
<details><summary>Example output (Click to expand)</summary>
<u>Application install:</u><pre>
[  0%] Built target AusweisAppRcc
[  0%] Automatic moc and uic for target AusweisApp
</pre>...<pre>
Install the project...
-- Install configuration: "DEBUG"
-- Installing: .../AusweisApp2-dist/bin/AusweisApp2
-- Set runtime path of ".../AusweisApp2-dist/bin/AusweisApp2" to ""
-- fixup_bundle
--   app='.../AusweisApp2-dist/bin/AusweisApp2'
--   libs=''
--   dirs=''
-- fixup_bundle: preparing...
-- fixup_bundle: copying...
-- 1/22: *NOT* copying '.../AusweisApp2-dist/bin/AusweisApp2'
-- 2/22: copying '/opt/qt59/lib/libQt5Bluetooth.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5Bluetooth.so.5"
-- 3/22: copying '/opt/qt59/lib/libQt5Core.so.5'
-- 4/22: copying '/opt/qt59/lib/libQt5DBus.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5DBus.so.5"
-- 5/22: copying '/opt/qt59/lib/libQt5Gui.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5Gui.so.5"
-- 6/22: copying '/opt/qt59/lib/libQt5Network.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5Network.so.5"
-- 7/22: copying '/opt/qt59/lib/libQt5Qml.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5Qml.so.5"
-- 8/22: copying '/opt/qt59/lib/libQt5Svg.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5Svg.so.5"
-- 9/22: copying '/opt/qt59/lib/libQt5WebSockets.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5WebSockets.so.5"
-- 10/22: copying '/opt/qt59/lib/libQt5Widgets.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5Widgets.so.5"
-- 11/22: copying '/opt/qt59/lib/libQt5Xml.so.5'
-- Removed runtime path from ".../AusweisApp2-dist/bin/libQt5Xml.so.5"
-- fixup_bundle: fixing...
-- 12/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/AusweisApp2'
-- 13/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5Bluetooth.so.5'
-- 14/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5Core.so.5'
-- 15/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5DBus.so.5'
-- 16/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5Gui.so.5'
-- 17/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5Network.so.5'
-- 18/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5Qml.so.5'
-- 19/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5Svg.so.5'
-- 20/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5WebSockets.so.5'
-- 21/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5Widgets.so.5'
-- 22/22: fix-up not required on this platform '.../AusweisApp2-dist/bin/libQt5Xml.so.5'
-- fixup_bundle: cleaning up...
-- fixup_bundle: verifying...
-- ===========================================================================
-- Analyzing app='.../AusweisApp2-dist/bin/AusweisApp2'
-- bundle='.../AusweisApp2-build/dist/bin'
-- executable='.../AusweisApp2-dist/bin/AusweisApp2'
-- valid='1'
-- executable file 1: .../AusweisApp2-dist/bin/AusweisApp2
-- verified='1'
-- info='Verified 1 executable files in '.../AusweisApp2-dist/bin''
-- 
-- verified='1'
-- info=''
-- 
-- fixup_bundle: done
-- Installing: .../AusweisApp2-dist/share/applications/AusweisApp2.desktop
-- Installing: .../AusweisApp2-dist/translations/ausweisapp2_de.qm
-- Installing: .../AusweisApp2-dist/bin/AusweisApp2.rcc
-- Installing: .../AusweisApp2-dist/bin/config.json
-- Installing: .../AusweisApp2-dist/bin/qtlogging.ini
</pre><u>Documentation install:</u>
...
</details>
