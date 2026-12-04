# Atom

Simulating atoms in C++, using raylib for graphics. The repository has two independent programs:

- **2D Bohr Atom**: place animated Bohr-model atoms (hydrogen to calcium) on a 2D canvas.
- **3D Quantum Atom**: real-time 3D point cloud of a hydrogen-like atomic orbital.

## Requirements

- A C++11 (or newer) compiler, such as g++
- [raylib](https://www.raylib.com/) 4.x or 5.x

On Debian/Ubuntu you can try `sudo apt install libraylib-dev`. If your distribution does not package it, build raylib from source.

## Project layout

```
Atom/
├── 2D_Atom/   Bohr model (main.cpp, Atom.h, Atom.cpp, Makefile)
└── 3D_Atom/   Quantum orbital point cloud (main.cpp, Makefile)
```

Run the build commands below from inside the matching folder.

## 2D Bohr Atom

### Features

- Hardcoded shell configurations for elements 1 to 20 (H to Ca), looked up by atomic number
- Electrons orbit the nucleus in evenly spaced shells
- Place as many atoms as you like and pan around the canvas

The program is split into three types:

- `Electron`: its angle, speed and orbit radius
- `OrbitalShell`: a shell radius and the electrons on it
- `Atom`: position, nucleus and a vector of shells, with `addshell`, `update` and `draw`

`Atom` contains shells, and each shell contains electrons, so the program builds atoms by composition, not inheritance. `createatom()` builds an `Atom` from the element table.

### Build and run

```sh
cd 2D_Atom
make          # compiles to ./atom and runs it
make clean    # removes the binary
```

Or compile it yourself:

```sh
g++ main.cpp Atom.cpp -o atom -lraylib -lm
./atom
```

### Controls

1. Type an atomic number (1 to 20) with the number keys.
2. Press **Enter** to select it.
3. **Left click** to place the atom at the mouse position.
4. Hold the **right mouse button** and drag to pan around the canvas.

All placed atoms are kept in a vector and animated every frame.

### Limitations

- Only elements 1 to 20 are supported. A number above 20 is not checked and will crash the program.
- The typed number is not shown on screen.

## 3D Quantum Atom

### Features

- Radial wavefunction built from associated Laguerre polynomials
- Real spherical harmonics built from associated Legendre polynomials
- Rejection sampling of 100,000 points from the probability density
- Orbit camera with zoom, plus colored x/y/z axes

### Build and run

```sh
cd 3D_Atom
make          # compiles to ./orbital and runs it
make clean    # removes the binary
```

Or compile it yourself (Linux):

```sh
g++ main.cpp -o orbital -lraylib -lm -lpthread -ldl -lGL -lrt -lX11
./orbital
```

On Windows, link against raylib, opengl32, gdi32 and winmm.

### Choosing an orbital

Edit these values at the top of `main()` in `3D_Atom/main.cpp` and rebuild:

```cpp
int n = 4;   // principal quantum number (n >= 1)
int l = 2;   // angular momentum quantum number (0 <= l < n)
int m = 1;   // magnetic quantum number (-l <= m <= l)
```

The values are not checked, so keep them within these ranges.

### Controls

- **Right mouse drag**: rotate the camera
- **Mouse wheel**: zoom

### How it works

1. Pick a random point: r in [0, 50], and two angles in [0, 2π].
2. Compute |R(n,l,r)|² · |Y(l,m)|² at that point.
3. Accept the point if a random number in [0, 1] is below that value times 10000. Otherwise, try again.
4. Convert accepted points to Cartesian coordinates and draw them each frame as pixels.

### Known issues

- Startup is slow because all 100,000 points are generated before the first frame.
- The sampling does not include the spherical volume element (r² · cos φ), so points crowd toward the nucleus more than they should.
- The acceptance scale (`p * 10000`) is tuned by hand. Other n, l, m values may look too sparse or too dense, or take much longer to generate.
- Zooming in too far can push the camera through the origin.
