# emscripten-ipe

This repository contains everything needed to compile the web assembly
dependencies needed for Ipe Web and Ipe Electron.

There is a Github workflow that builds a package with everything on
Github.

To build locally, one needs to setup the emscripten SDK - just follow
the instructions on https://emscripten.org/, up to activate and set up
of the environment:
```
./emsdk activate latest
source ./emsdk_env.sh
```

Clone this repository:
```
git clone https://github.com/otfried/emscripten-ipe.git
```

Then compile all libraries one by one:
```
make setup
make libpng
make freetype
make pixman
make cairo
make lua
make spiro
make gsl
#make qhull
```

Archive the libraries and store them safely.
```
tar czvf emscripten.tar.gz emscripten
```

## Notes

* https://mesonbuild.com/Cross-compilation.html
