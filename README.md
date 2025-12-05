# OOP Project: Conway's Game of Life

## General Description

This project is a C++ implementation of Conway's Game of Life in the form of a cellular automaton.
It is part of an Object-Oriented Programming (OOP) project and aims to:

- model a simple system (a population of cells) using coherent objects;
- implement the main principles of OOP (encapsulation, interfaces, polymorphism, etc.);
- adhere as much as possible to the SOLID principles;
- clearly separate the business logic (game rules) from the interface part (console and graphical);
- use the SFML library for the graphical interface.

The application allows simulating the evolution of a cell grid, either in console mode or in graphical mode.

---

## Features

### Grid Model

- Rectangular 2D grid with dimensions `width × height`.
- Each cell is in one of the following states:
  - dead (`0`);
  - alive (`1`);
  - obstacle (`2`): a special cell whose state never changes.
- **Toroidal** neighborhood:
  - the left/right and top/bottom edges are adjacent;
  - a cell on the edge "sees" its neighbors by wrapping around to the other side of the grid.

### Game of Life Rules

At each iteration, the state of the grid is updated according to the classic rules:

- A dead cell with **exactly three** live neighbors becomes alive.
- A live cell with **two or three** live neighbors remains alive.
- In all other cases, the cell dies or remains dead.
- A cell marked **obstacle** never changes state.

#### 1. Console Mode (CLI)

- The grid is displayed in the terminal at each iteration.

Textual representation:

- `#`: live cell;
- `.`: dead cell;
- `X`: obstacle cell.

Iterations proceed with a **configurable delay** between generations.

#### 2. Graphical Mode (SFML)

- An SFML window displays the cell grid.
- Each cell is drawn as a square:
  - different color for alive, dead, and obstacle;
  - drawing a grid (lines) to better visualize the squares.
- The simulation runs automatically, with a **configurable delay** between iterations.
- The window can be closed using the window's close button.

### Initial Population

Two strategies for filling the grid are available:

- **FilePopulator**:
  - initializes the grid from a text file;
  - the file describes the size and initial state of each cell.
- **RandomPopulator**:
  - initializes the grid randomly (live/dead cells are chosen at random).

If no file is provided, the initial population is generated **randomly**.

### Evolution Management

At each iteration:

- the grid calculates the new state of all cells;
- the view (CLI or SFML) is updated;
- a delay (`deltaMs`) is applied.

A **maximum number of iterations** can be provided as a parameter.

The simulation stops when:

- the maximum number of iterations is reached, **or**
- the grid no longer evolves (stable state).

### Example Files

Pre-configured pattern files are provided, for example:

- `glider.txt`: glider pattern;
- `gun.txt`: glider gun pattern.

They are compatible with the file format described below.

---

## Software Architecture (OOP & SOLID)

The project is structured into several classes and interfaces, with a clear separation of responsibilities.

### Data Model

#### `Cell`

Represents an individual cell.

**Attributes:**

- `alive`: boolean indicating if the cell is alive;
- `obstacle`: boolean indicating if the cell is an obstacle.

**Main Methods:**

- `setState(bool)`: modifies the alive/dead state (no effect if it is an obstacle);
- `setObstacle(bool)`: marks the cell as an obstacle;
- `isAlive() const`: indicates if the cell is alive;
- `isObstacle() const`: indicates if the cell is an obstacle.

#### `Grid`

Represents the entire cell grid.

- Contains a structure of type `std::vector<std::vector<Cell>>`.

**Responsibilities:**

- grid initialization (all cells dead);
- access and modification of a cell's state (`setCellState`, `setCellObstacle`);
- state query (`isCellAlive`, `isCellObstacle`);
- calculation of the number of live neighbors with toroidal wrap-around;
- application of the Game of Life rules to the entire grid:
  - construction of a new state;
  - change indicator (`bool update()` returns `true` if at least one cell has changed).

### Simulation Logic

#### `Game`

Coordinates the main simulation loop.

**Dependencies:**

- a `Grid` (model);
- an `IRenderer` (view).

**Responsibilities:**

- execute the simulation loop:
  - event retrieval via the renderer;
  - grid update;
  - grid rendering;
  - timing between iterations;
- stop the loop if:
  - the renderer is no longer open (window closed);
  - the maximum number of iterations is reached;
  - the grid has not changed between two iterations.

### Rendering Interfaces

#### `IRenderer`

Interface defining the contract for all rendering engines.

**Typical Methods:**

- `bool isOpen() const`;
- `void pollEvents()`;
- `void render(const Grid&)`;
- `void sleep(int ms)`.

#### `CLIRenderer`

Console implementation of `IRenderer`.

- Displays the grid in the terminal in ASCII (`#`, `.`, `X`).
- Does not handle complex events (the simulation runs until the stop condition).

#### `SFMLRenderer`

Graphical implementation of `IRenderer` using SFML.

- Opens a window, draws:
  - the cells (different colors for each type);
  - a grid to visualize the structure of the grid.
- Handles the window closing event.

### Population Interfaces

#### `IPopulator`

Interface describing a grid initialization strategy.

**Main Method:**

- `int populate(Grid&)`.

#### `FilePopulator`

Implements `IPopulator`.

- Reads a text file;
- interprets the first line as dimensions;
- interprets each value as a cell state (`0`/`1`/`2`).

#### `RandomPopulator`

Implements `IPopulator`.

- Fills the grid with randomly chosen live or dead cells.

---

## Unit Tests

### `Unit::tests()`

Groups several unit tests executed automatically when the program starts.

- Creates a small grid, applies different neighbor configurations, and verifies that:
  - a cell dies from **underpopulation**;
  - a cell survives with **2–3** neighbors;
  - a cell is born with **exactly 3** neighbors;
  - a cell dies from **overpopulation**.
- Displays a score of type `Tests : X / 4` in the console before starting the simulation.
- In case of a test failure, the score reflects the number of rules correctly verified.
- The tests constitute a first basis and can be supplemented with other scenarios (more complex patterns, obstacles, etc.).

This organization illustrates an object-oriented approach, with a clear separation between model, control logic, and view, and the use of interfaces (`IRenderer`, `IPopulator`) to promote extension and adherence to the Open/Closed Principle (OCP).

---

## Prerequisites and Installation

### Environment

- Operating System: **Linux** (e.g., Ubuntu).
- C++ Compiler: **C++11** compatible or higher (e.g., `clang++` or `g++`).
- Libraries:
  - **SFML** (`graphics`, `window`, `system`, `audio`, `network` modules if necessary).

### SFML Installation (Ubuntu/Debian example)

```bash
sudo apt-get update
sudo apt-get install libsfml-dev
```

---

## Project Retrieval

Clone or copy the repository containing the `*.cpp`, `*.hpp` files, the `Makefile.txt`, as well as the example files (`glider.txt`, `gun.txt`, etc.).

### Compilation and Execution

#### Compilation

From the project root:

```bash
make
```

This generates an executable named:

```bash
./main
```

For a debug version (optimizations disabled):

```bash
make main-debug
```

To clean up executables:

```bash
make clean
```

#### Running the Simulation

The general program signature is:

```bash
./main <renderer: cli|sfml> [grid_file] [maxIterations] [deltaMs]
```

* `<renderer>`:
    * `cli`: console mode;
    * `sfml`: SFML graphical mode.
* `[grid_file]` (optional):
    * path to a text file describing the initial state of the grid;
    * if omitted, the grid is initialized randomly.
* `[maxIterations]` (optional):
    * maximum number of iterations;
    * negative value or absence of parameter → unlimited number (until stable state).
* `[deltaMs]` (optional):
    * delay in milliseconds between two iterations (default: 100 ms).

#### Examples

Run in console mode with a random grid:

```bash
./main cli
```

Run in console mode with a pre-configured pattern (e.g., glider) for 200 iterations, 100 ms between each:

```bash
./main cli glider.txt 200 100
```

Run in graphical mode with a glider gun:

```bash
./main sfml gun.txt
```

The Makefile also offers a quick run target (example):

```bash
make run
```

which typically executes:

```bash
./main sfml gun.txt
```

---

## Input File Format

Grid configuration files are text files structured as follows:

* First line: two integers `W H` (width, height);
* Next: `H` lines, each containing `W` integers separated by spaces.

By convention:

* `0`: dead cell;
* `1`: live cell;
* `2`: obstacle cell.

### Simple Example

```
5 10
0 0 1 0 0 0 0 0 0 0
0 0 0 1 0 0 0 0 0 0
0 1 1 1 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
```

### Provided Examples

* `glider.txt`: glider configuration;
* `gun.txt`: glider gun configuration.

These files follow the format above and can be passed directly to the program as arguments.

---

## Unit Tests

Unit tests are defined in the `Tests` module and executed automatically when the program starts:

* They verify the correct functioning of the Game of Life transition rules on simple cases.
* A score of type `Tests : X / 4` is displayed in the console.
* In case of a test failure, the score reflects the number of rules correctly verified.
* The tests constitute a first basis and can be supplemented with other scenarios (more complex patterns, obstacles, etc.).

---

## Authors

* Turker CALISKAN
* Benjamin MULLER
* Priam ARMAGNAC
