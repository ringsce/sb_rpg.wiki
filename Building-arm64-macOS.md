# Samurai Babel Wiki

Welcome to the official wiki for **Samurai Babel**, an open-source RPG that combines traditional samurai themes with futuristic elements. This guide provides detailed instructions on how to compile and build the game using different tools, including Qt Creator, qmake, GCC, and FreePascal for WebAssembly (WASM).

---

## About Samurai Babel

*Samurai Babel* immerses players in a dynamic world where the honor-bound traditions of the samurai coexist with cutting-edge technology. The game is designed to run on a variety of platforms, including macOS, Windows, Linux, iOS, Android, and WebAssembly.

Visit the official GitHub repository: [Samurai Babel GitHub](https://github.com/ringsce/sb_rpg.git).

---

## Compilation Instructions

### 1. Compiling with Qt Creator and qmake

#### Prerequisites
- **Qt Creator**: Download and install from [Qt Downloads](https://www.qt.io/download-qt-installer).
- **Qt Framework**: Ensure the required version is installed (check the `README` in the repository).

#### Steps
1. **Clone the Repository**
   ```bash
   git clone https://github.com/ringsce/sb_rpg.git
   cd sb_rpg
   ```
2. **Open Project in Qt Creator**
   - Launch Qt Creator.
   - Open the `untitled.pro` file located in the project root directory.

3. **Configure the Build**
   - Select your desired build kit (e.g., Desktop GCC, MSVC, etc.).
   - Ensure the correct Qt version is selected.

4. **Build the Project**
   - Click on the **Build** button or use `Ctrl+B` (or `Cmd+B` on macOS).
   - The compiled binary will be located in the `build` directory.

---

### 2. Compiling with GCC

#### Prerequisites
- **GCC Compiler**: Install via your package manager (e.g., `sudo apt install gcc` on Debian-based systems).
- **Make**: Ensure `make` is installed.

#### Steps
1. **Clone the Repository**
   ```bash
   git clone https://github.com/ringsce/sb_rpg.git
   cd sb_rpg
   ```
2. **Run qmake to Generate Makefiles**
   ```bash
   qmake
   ```
3. **Compile with Make**
   ```bash
   make
   ```
4. **Run the Game**
   The compiled executable will be in the `bin/` folder. Run it using:
   ```bash
   ./untitled&
   ```

---


For further questions, visit our [GitHub Discussions](https://github.com/ringsce/sb_rpg/discussions) or open an issue in the repository.
