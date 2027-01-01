# HoloCortex Demo 2.0.3 · Third-party notices

[English guide](README.md) · [Guida in italiano](README.it.md)

HoloCortex runs local GGUF models through llama.cpp. The installer fetches the selected engine and runtime components during setup. Model weights are optional and have separate licenses. For more information, open **Regolazioni → Crediti e licenze** in the app.

HoloCortex esegue i modelli GGUF sul PC tramite llama.cpp. L’installer scarica il motore selezionato e le librerie durante la configurazione. I modelli sono facoltativi e hanno licenze proprie. Per altre informazioni apri **Regolazioni → Crediti e licenze** nell’app.

## llama.cpp

[Release b13876](https://github.com/ggml-org/llama.cpp/releases/tag/b13876) · [License](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE)

```text
MIT License

Copyright (c) 2023-2026 The ggml authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Installer · NSIS 3.11

The Windows installer uses NSIS with LZMA compression. The NSIS source, including the LZMA module, is available in the links below. The package includes the Common Public License 1.0 and the special exception for this module in `frontend/licenze/NSIS.txt`.

Il programma di installazione per Windows usa NSIS con compressione LZMA. I collegamenti qui sotto permettono di ottenere i sorgenti di NSIS, compreso il modulo LZMA. La licenza CPL 1.0 e l’eccezione per il modulo sono incluse nel file `frontend/licenze/NSIS.txt`.

- [NSIS licenses and LZMA exception](https://nsis.sourceforge.io/Docs/AppendixI.html)
- [Source package 3.11-1](https://sources.debian.org/src/nsis/3.11-1/)
- [Upstream source archive](https://deb.debian.org/debian/pool/main/n/nsis/nsis_3.11.orig.tar.gz) · [Debian changes](https://deb.debian.org/debian/pool/main/n/nsis/nsis_3.11-1.debian.tar.xz)

## proxy-tools 0.1.0

[Upstream BSD license](https://github.com/jtushman/proxy_tools/blob/master/LICENSE.txt)

```text
The BSD License (BSD)

Copyright (c) 2013 Armin Ronacher
Copyright (c) 2014 Jonathan Tushman

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

* Redistributions of source code must retain the above copyright
  notice, this list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright
  notice, this list of conditions and the following disclaimer in the
  documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Microsoft WebView2 SDK

[Microsoft.Web.WebView2 1.0.2957.106](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.2957.106/License) · [pywebview 5.4](https://pypi.org/project/pywebview/5.4/)

```text
Copyright (C) Microsoft Corporation. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

* Redistributions of source code must retain the above copyright
  notice, this list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright
  notice, this list of conditions and the following disclaimer in the
  documentation and/or other materials provided with the distribution.

* The name of Microsoft Corporation, or the names of its contributors
  may not be used to endorse or promote products derived from this
  software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Other components · Altri componenti

- [Python 3.12](https://docs.python.org/3.12/license.html) · [uv](https://github.com/astral-sh/uv/blob/main/LICENSE-MIT) · [Cython](https://github.com/cython/cython/blob/master/LICENSE.txt) · [MinGW-w64](https://github.com/mingw-w64/mingw-w64/blob/master/COPYING)
- [LLVM OpenMP](https://llvm.org/LICENSE.txt) · [NVIDIA CUDA 12.4](https://docs.nvidia.com/cuda/archive/12.4.0/eula/index.html) · [NVIDIA CUDA 13.5](https://docs.nvidia.com/cuda/archive/13.5.0/eula/index.html)
- [Figtree](https://github.com/erikdkennedy/figtree/blob/master/OFL.txt) · [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)
- [certifi](https://pypi.org/project/certifi/#files) · [MPL 2.0](https://www.mozilla.org/en-US/MPL/2.0/)

For the certifi source, select the version listed in the app and open **Download files → Source Distribution** on PyPI. Per ottenere i sorgenti di certifi, seleziona la versione indicata nell’app e apri **Download files → Source Distribution** su PyPI.
