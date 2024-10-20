- **File Overwriting**: The CLI tool does **not** overwrite existing files. If a file already exists, it will be skipped, and a warning message will inform you. This ensures that your existing work remains intact.

  > [!CAUTION]
  > **Caution:** While the tool prevents overwriting, always ensure that critical files are backed up or version-controlled to avoid accidental data loss.

- **Terminal Coloring**: Success messages are displayed in green, warnings in yellow, and error messages in red for enhanced readability and user experience.

- **Nested Directories**: Use `/` or `.` in the component, page, or layout names to create nested folders.

  **Example:**

  ```bash
  sv-atrisan create:component ui/buttons/PrimaryButton
  ```

  This creates `src/lib/components/ui/buttons/PrimaryButton.svelte`.

- **TypeScript Detection**: The tool automatically detects if your project uses TypeScript by checking for a `tsconfig.json` file in the root directory. It creates `.ts` files accordingly. If no TypeScript configuration is found, `.js` files are created.

- **Default Creation**: If no name is provided to `create:page` or `create:layout`, the files are created in the `src/routes` directory with default names:
  - `create:page` creates `+page.svelte`.
  - `create:layout` creates `+layout.svelte`.

- **Custom Script and Server Script Flags**:
  - `--script` (`-c`): Creates the main script file (`+page.ts/js` or `+layout.ts/js`).
  - `--server` (`-s`): Creates the server script file (`+page.server.ts/js` or `+layout.server.ts/js`).
  - These flags can be used independently or together to create only the desired files.

- **Windows Path Handling**: The CLI tool is compatible with Windows. Ensure that you use the appropriate path separators (`/` or `.`) when specifying nested names.

> [!TIP]
> **Tip:** Always verify the output paths to ensure that files are being created in the intended directories, especially when working with nested structures.
