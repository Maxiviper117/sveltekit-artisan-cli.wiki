You can use the CLI tool to create components, pages, and layouts in your SvelteKit project. The commands support nested folder structures using `/` or `.` notation. Additionally, the tool respects your project's TypeScript configuration and provides options to create main and server script files.

## General Syntax

```bash
sv-atrisan <command> [name] [options]
```

*Note: If you haven't moved the executable to your PATH, you can run the CLI tool using `bun index.ts <command> [name] [options]`.*

## Creating a Svelte Component

Generate a new Svelte component. Supports nested directories using `/` or `.`.

**Syntax:**

```bash
sv-atrisan create:component <name>
```

**Parameters:**

- `<name>`: Name of the component. Use `/` or `.` to denote nested folders.

**Example:**

```bash
sv-atrisan create:component Button
```

This creates `src/lib/components/Button.svelte`.

For nested components:

```bash
sv-atrisan create:component ui/Button
```

Creates `src/lib/components/ui/Button.svelte`.

**Sample Output:**

```
Component "Button" created at /path/to/project/src/lib/components/Button.svelte
```

## Creating a SvelteKit Page

Generate a new SvelteKit page with optional script files. The command can create `+page.svelte`, `+page.ts/js`, and `+page.server.ts/js` based on flags and project configuration.

**Syntax:**

```bash
sv-atrisan create:page [name] [options]
```

**Parameters:**

- `[name]` (optional): Name of the page. If omitted, the files are created directly in `src/routes`.

**Options:**

- `-c, --script`: Create the main script file (`+page.ts` or `+page.js`).
- `-s, --server`: Create the server script file (`+page.server.ts` or `+page.server.js`).

**Behavior:**

- If `tsconfig.json` exists in the project root, `.ts` files are created; otherwise, `.js` files are used.
- The `--script` and `--server` flags control the creation of respective script files independently.

**Examples:**

1. **Create a Page Without Any Script Files**

   ```bash
   sv-atrisan create:page
   ```

   **Result:**
   - Creates `src/routes/+page.svelte` if it doesn't already exist.

2. **Create a Page with Main Script File Only**

   ```bash
   sv-atrisan create:page about --script
   ```

   **Result:**
   - Creates `src/routes/about/+page.svelte` if it doesn't exist.
   - Creates `src/routes/about/+page.ts` or `+page.js` based on project configuration.

3. **Create a Page with Server Script File Only**

   ```bash
   sv-atrisan create:page contact --server
   ```

   **Result:**
   - Creates `src/routes/contact/+page.svelte` if it doesn't exist.
   - Creates `src/routes/contact/+page.server.ts` or `+page.server.js` based on project configuration.

4. **Create a Page with Both Main and Server Script Files**

   ```bash
   sv-atrisan create:page products --script --server
   ```

   **Result:**
   - Creates `src/routes/products/+page.svelte` if it doesn't exist.
   - Creates `src/routes/products/+page.ts` or `+page.js`.
   - Creates `src/routes/products/+page.server.ts` or `+page.server.js`.

**Sample Output:**

```bash
➜ sv-atrisan create:page products -c -s
Page "products" created at /path/to/project/src/routes/products/+page.svelte
Script file created at /path/to/project/src/routes/products/+page.ts
Server script file created at /path/to/project/src/routes/products/+page.server.ts
```

If files already exist:

```bash
➜ sv-atrisan create:page products -c -s
Page "products" already exists at /path/to/project/src/routes/products/+page.svelte. Skipping.
Script file already exists at /path/to/project/src/routes/products/+page.ts. Skipping.
Server script file already exists at /path/to/project/src/routes/products/+page.server.ts. Skipping.
```

> [!CAUTION]
> **Caution:** The CLI tool **does not** overwrite existing files. If a file already exists, it will be skipped to prevent accidental data loss.

## Creating a SvelteKit Layout

Generate a new SvelteKit layout with optional script files. The command can create `+layout.svelte`, `+layout.ts/js`, and `+layout.server.ts/js` based on flags and project configuration.

**Syntax:**

```bash
sv-atrisan create:layout [name] [options]
```

**Parameters:**

- `[name]` (optional): Name of the layout. If omitted, the files are created directly in `src/routes`.

**Options:**

- `-c, --script`: Create the main script file (`+layout.ts` or `+layout.js`).
- `-s, --server`: Create the server script file (`+layout.server.ts` or `+layout.server.js`).

**Behavior:**

- If `tsconfig.json` exists in the project root, `.ts` files are created; otherwise, `.js` files are used.
- The `--script` and `--server` flags control the creation of respective script files independently.

**Examples:**

1. **Create a Layout Without Any Script Files**

   ```bash
   sv-atrisan create:layout
   ```

   **Result:**
   - Creates `src/routes/+layout.svelte` if it doesn't already exist.

2. **Create a Layout with Main Script File Only**

   ```bash
   sv-atrisan create:layout admin --script
   ```

   **Result:**
   - Creates `src/routes/admin/+layout.svelte` if it doesn't exist.
   - Creates `src/routes/admin/+layout.ts` or `+layout.js` based on project configuration.

3. **Create a Layout with Server Script File Only**

   ```bash
   sv-atrisan create:layout admin --server
   ```

   **Result:**
   - Creates `src/routes/admin/+layout.svelte` if it doesn't exist.
   - Creates `src/routes/admin/+layout.server.ts` or `+layout.server.js` based on project configuration.

4. **Create a Layout with Both Main and Server Script Files**

   ```bash
   sv-atrisan create:layout dashboard --script --server
   ```

   **Result:**
   - Creates `src/routes/dashboard/+layout.svelte` if it doesn't exist.
   - Creates `src/routes/dashboard/+layout.ts` or `+layout.js`.
   - Creates `src/routes/dashboard/+layout.server.ts` or `+layout.server.js`.

**Sample Output:**

```bash
➜ sv-atrisan create:layout admin -c -s
Layout "admin" created at /path/to/project/src/routes/admin/+layout.svelte
Script file created at /path/to/project/src/routes/admin/+layout.ts
Server script file created at /path/to/project/src/routes/admin/+layout.server.ts
```

If files already exist:

```bash
➜ sv-atrisan create:layout admin -c -s
Layout "admin" already exists at /path/to/project/src/routes/admin/+layout.svelte. Skipping.
Script file already exists at /path/to/project/src/routes/admin/+layout.ts. Skipping.
Server script file already exists at /path/to/project/src/routes/admin/+layout.server.ts. Skipping.
```

> [!IMPORTANT]
> **Important:** Always ensure that the directory structure (`src/routes/`) aligns with your SvelteKit project setup to avoid unexpected behavior.

## Help Command

The CLI provides help information for users to understand available commands and options.

**Syntax:**

```bash
sv-atrisan help
```

**Description:**

Displays help information about available commands and options.

**Example Output:**

```bash
Usage: sv-atrisan [options] [command]

Options:
  -h, --help         display help for command

Commands:
  create:component <name>  Create a new Svelte component, using `/` or `.` notation for nested folders
  create:page [name]       Create a new SvelteKit page, using `/` or `.` notation for nested folders, or directly in `src/routes` if no name is provided
  create:layout [name]     Create a new SvelteKit layout, using `/` or `.` notation for nested folders, or directly in `src/routes` if no name is provided
  help                     Display help information
```
