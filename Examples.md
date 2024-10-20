## Creating a Page and Handling Existing Files

1. **Create a Page with Script Files**

   ```bash
   sv-atrisan create:page products -c
   ```

   **Output:**

   ```
   Page "products" created at /path/to/project/src/routes/products/+page.svelte
   Script file created at /path/to/project/src/routes/products/+page.ts
   ```

2. **Create the Server Script File for the Same Page**

   ```bash
   sv-atrisan create:page products -s
   ```

   **Output:**

   ```
   Page "products" already exists at /path/to/project/src/routes/products/+page.svelte. Skipping.
   Server script file created at /path/to/project/src/routes/products/+page.server.ts
   ```

3. **Attempting to Create an Existing Server Script**

   ```bash
   sv-atrisan create:page products -s
   ```

   **Output:**

   ```
   Page "products" already exists at /path/to/project/src/routes/products/+page.svelte. Skipping.
   Server script file already exists at /path/to/project/src/routes/products/+page.server.ts. Skipping.
   ```

> [!TIP]
> **Tip:** Running the same command multiple times won't overwrite existing files, ensuring your previous work remains safe.

## Creating a Layout

1. **Create a Layout with Script Files**

   ```bash
   sv-atrisan create:layout admin -c -s
   ```

   **Output:**

   ```
   Layout "admin" created at /path/to/project/src/routes/admin/+layout.svelte
   Script file created at /path/to/project/src/routes/admin/+layout.ts
   Server script file created at /path/to/project/src/routes/admin/+layout.server.ts
   ```

2. **Attempt to Recreate an Existing Layout**

   ```bash
   sv-atrisan create:layout admin -c -s
   ```

   **Output:**

   ```
   Layout "admin" already exists at /path/to/project/src/routes/admin/+layout.svelte. Skipping.
   Script file already exists at /path/to/project/src/routes/admin/+layout.ts. Skipping.
   Server script file already exists at /path/to/project/src/routes/admin/+layout.server.ts. Skipping.
   ```

> [!WARNING]
> **Warning:** Attempting to overwrite existing files without proper flags can lead to data loss. Always check the output messages to ensure your files are safe.

## Creating a Nested Component

```bash
sv-atrisan create:component ui/buttons/PrimaryButton
```

**Output:**

```
Component "ui/buttons/PrimaryButton" created at /path/to/project/src/lib/components/ui/buttons/PrimaryButton.svelte
```

> [!IMPORTANT]
> **Important:** Use `/` or `.` to create nested directories, enhancing your project's organization and maintainability.

## Creating a Nested Page with Scripts

```bash
sv-atrisan create:page dashboard/analytics --script --server
```

**Output:**

```
Page "dashboard/analytics" created at /path/to/project/src/routes/dashboard/analytics/+page.svelte
Script file created at /path/to/project/src/routes/dashboard/analytics/+page.ts
Server script file created at /path/to/project/src/routes/dashboard/analytics/+page.server.ts
```
