## Installation

### Prerequisites

- **Bun**: Ensure you have [Bun](https://bun.sh/) installed as your JavaScript runtime.
- **Git**: For cloning the repository (if applicable).

### Steps

#### 1. Clone the Repository

Clone the CLI tool repository to your local machine:

```bash
git clone https://github.com/yourusername/sveltekit-cli.git
cd sveltekit-cli
```

#### 2. Install Dependencies

The CLI tool uses [Commander](https://github.com/tj/commander.js) for command parsing and [Chalk](https://github.com/chalk/chalk) for terminal coloring.

Install dependencies using Bun:

```bash
bun install
```

#### 3. Compile the Script to an Executable

To use the CLI tool as a system-wide executable, you need to compile it into a native executable using Bun's compiler. Follow these steps:

##### a. Run the Compile Command

The project includes a `compile` script in `package.json` that uses Bun to compile the CLI tool into an executable.

```bash
bun run compile
```

This command will generate an executable named `sv-atrisan` in the `./build` directory.

> [!IMPORTANT]
> **Important:** Ensure that the `compile` script is correctly defined in your `package.json`. If not, add the following script:
>
> ```json
> "scripts": {
>   "compile": "bun build ./index.ts --compile --minify --sourcemap --outfile ./build/sv-artisan"
> }
> ```

##### b. Move the Executable to a Directory in Your PATH or Create a New Directory

To make the `sv-atrisan` command accessible from anywhere in your terminal, you can either move it to a directory that's already included in your system's `PATH` or create a new directory and add it to the `PATH`.

> [!TIP]
> **Tip:** Choose a directory that's already in your `PATH` to avoid modifying environment variables.

- **For macOS/Linux:**

  1. **Move to an Existing Directory in PATH:**

     ```bash
     mv ./build/sv-atrisan /usr/local/bin/
     ```

  2. **Or Create a New Directory and Add to PATH:**

     ```bash
     mkdir -p $HOME/bin
     mv ./build/sv-atrisan $HOME/bin/
     echo 'export PATH=$HOME/bin:$PATH' >> $HOME/.bashrc
     source $HOME/.bashrc
     ```

- **For Windows:**

  1. **Locate the Executable:**

     The compiled executable `sv-atrisan.exe` will be located in the `./build` directory.

  2. **Move to an Existing Directory in PATH:**

     Move `sv-atrisan.exe` to a directory like `C:\Windows\System32\`.

  3. **Or Create a New Directory and Add to PATH:**

     - Create a new directory, for example, `C:\Program Files\sv-atrisan\`.
     - Move `sv-atrisan.exe` to the new directory.

     ```powershell
     New-Item -ItemType Directory -Path "C:\Program Files\sv-atrisan"
     Move-Item -Path ".\build\sv-atrisan.exe" -Destination "C:\Program Files\sv-atrisan\"
     ```

  4. **Add the Directory to PATH:**

     > [!IMPORTANT]
     > **Important:** Adding directories to your system's `PATH` allows you to run executables from any location in the terminal.

     - Press `Win + X` and select **System**.
     - Click on **Advanced system settings**.
     - Click on **Environment Variables**.
     - Under **System variables**, find and select `Path`, then click **Edit**.
     - Click **New** and add the path to the directory containing `sv-atrisan.exe` (e.g., `C:\Program Files\sv-atrisan\`).
     - Click **OK** to save changes.

##### c. Verify the Installation

After moving the executable or updating your `PATH`, verify that the CLI tool is accessible by running:

```bash
sv-atrisan --help
```

**Expected Output:**

```
Usage: sv-atrisan [options] [command]

Options:
  -h, --help         display help for command

Commands:
  create:component <name>  Create a new Svelte component, using `/` or `.` notation for nested folders
  create:page [name]       Create a new SvelteKit page, using `/` or `.` notation for nested folders, or directly in `src/routes` if no name is provided
  create:layout [name]     Create a new SvelteKit layout, using `/` or `.` notation for nested folders, or directly in `src/routes` if no name is provided
  help                     Display help information
```

> [!WARNING]
> **Warning:** If you encounter a "command not found" error after moving the executable, ensure that the directory is correctly added to your `PATH` and that you've restarted your terminal session.
