# Assets Directory

This directory is designated for source, build-time assets (such as images, icons, logos, and stylesheets) that are imported directly into JavaScript or JSX components.

## Table of Contents

- [About the Directory](#about-the-directory)
- [How Assets are Processed](#how-assets-are-processed)
- [Asset Schema](#asset-schema)
- [Import and Usage Syntax](#import-and-usage-syntax)

## About the Directory

Unlike files in the root `public/` directory, assets in `src/assets/` are included in the build compilation graph. They are processed by Vite during bundling, allowing for optimization, caching, hash appending, and file inlining.

## How Assets are Processed

During the compilation process (`npm run build`):
- **Cache Busting**: Vite appends a unique content hash to the generated filenames (e.g., `react-CH8_76s.svg`). This prevents browser caching issues when files are updated.
- **Inlining**: Small assets (under a default size threshold of 4 KiB) can be automatically inlined as Base64 data URLs to reduce the number of HTTP requests.
- **Asset Optimization**: Compression or formatting tools are applied dynamically based on the configuration of the compiler.

## Asset Schema

The directory contains the following assets:

| Asset | Type | Description | Resolution / Dimensions |
| :--- | :--- | :--- | :--- |
| `react.svg` | SVG | Official React logo used for UI illustration. | Scalable Vector Graphic |

## Import and Usage Syntax

Assets should be imported using standard ECMAScript modules syntax.

### JavaScript Import

To import an image and use its resolved URL:
```jsx
import reactLogo from './assets/react.svg';

function LogoComponent() {
  return <img src={reactLogo} className="logo react" alt="React logo" />;
}
```

### CSS Import

To reference an asset within a stylesheet:
```css
.react-background {
  background-image: url('./assets/react.svg');
}
```
