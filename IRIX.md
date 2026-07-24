### Abaddon
---
Alternative Discord client made in C++ with GTK
---

This branch contains modifications for IRIX.
Voice call support intentionally removed.

Tested on IRIX 6.5.30, compiled with SGUG-RSE GCC 7.2.0.


# Required submodules

keychain
miniaudio
qrcodegen
ixwebsocket, needs the following changes:

IXNetSystem.h:

```
66 #ifndef __sgi
67 #include <netinet/ip.h>
68 #endif
```

IXUserAgent.cpp:

```
26 #elif defined(__sgi)
27 #define PLATFORM_NAME "irix" // SGI IRIX
```

# Required libraries

* libsigc++	2.10.x download.gnome.org/sources/libsigc++/2.10/
* glibmm	2.66.x download.gnome.org/sources/glibmm/2.66/
* cairomm	1.14.x download.gnome.org/sources/cairomm/1.14/
* pangomm	2.42.x download.gnome.org/sources/pangomm/2.42/
* atkmm	2.28.x download.gnome.org/sources/atkmm/2.28/
* gtkmm	3.24.x download.gnome.org/sources/gtkmm/3.24/

All other dependencies can be found in SGUG-RSE.
