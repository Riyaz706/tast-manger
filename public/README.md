# Public Directory

This directory contains static, uncompiled assets that are copied directly to the root of the build output (`dist/`) without passing through the Vite asset compiler.

## Table of Contents

- [About the Directory](#about-the-directory)
- [How Static Files are Served](#how-static-files-are-served)
- [Asset Schema](#asset-schema)
- [Usage Guidelines](#usage-guidelines)

## About the Directory

In Vite-based React applications, the `public` directory is reserved for assets that must maintain their original filenames and directory structure upon compilation. These assets are not bundled, processed, or minified by Rollup, and are served at the root URL of the project.

## How Static Files are Served

When the application is running in either development mode (`npm run dev`) or production mode (`npm run preview`), files placed in this directory are served directly from the root path.

For example:
- `public/vite.svg` is accessible in the browser at `/vite.svg`.
- The HTML document references this file directly via a relative path:
  ```html
  <link rel="icon" type="image/svg+xml" href="/vite.svg" />
  ```

## Asset Schema

The directory contains the following assets:

| Asset | Type | Description | Resolution / Dimensions |
| :--- | :--- | :--- | :--- |
| `vite.svg` | SVG | Official Vite logo used as the browser tab favicon. | Scalable Vector Graphic |

## Usage Guidelines

- **Use cases**: favicon files, robots.txt, web manifests, third-party libraries that cannot be bundled, and large media files that should not be processed.
- **Reference**: Always reference files inside this directory using absolute root-relative paths starting with `/`. Do not use relative paths like `../public/filename` in your code.
- **Vite compilation**: Files in this directory are copied directly as-is to the root of the build output folder. Keep file sizes optimized.
