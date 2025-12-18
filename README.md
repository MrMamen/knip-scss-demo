# Knip SCSS Partial Bug - Minimal Reproduction

## The Bug

Knip cannot resolve Sass partials (files with `_` prefix) when using `@use` statements.

## Structure

```
├── index.html                  # Vite entry point
├── src/
│   ├── index.tsx               # React entry point
│   ├── App.tsx                 # Imports styles.scss
│   ├── styles.scss             # @use 'sass/utilities/functions' (no _)
│   ├── components/             # 2 component SCSS files
│   │   ├── Button.scss         # @use 'sass/utilities/functions', etc.
│   │   └── Card.scss
│   └── sass/utilities/
│       ├── _functions.scss     # ← Partial with _ prefix
│       ├── _mixins.scss        # ← Partial with _ prefix (1 mixin)
│       └── _variables.scss     # ← Partial with _ prefix (4 colors)
```

## Reproduction Steps

### Test with knip 5.74.0 (BROKEN - shows the bug)

```bash
yarn install
yarn add -D knip@5.74.0
rm -rf node_modules/.cache/knip  # Clear cache
yarn knip
```

**Result:** ❌ Bug appears
```
Unused files (3)
src/sass/utilities/_functions.scss
src/sass/utilities/_mixins.scss
src/sass/utilities/_variables.scss

Unresolved imports (6)
../sass/utilities/functions  src/components/Button.scss:1:17
../sass/utilities/mixins     src/components/Button.scss:2:17
../sass/utilities/functions  src/components/Card.scss:1:17
../sass/utilities/mixins     src/components/Card.scss:2:17
./sass/utilities/functions   src/styles.scss:1:17
./sass/utilities/mixins      src/styles.scss:2:17
```

### Test with knip 5.71.0 (WORKING - before SCSS support)

```bash
yarn add -D knip@5.71.0
rm -rf node_modules/.cache/knip  # Clear cache
yarn knip
```

**Result:** ✅ No errors (knip 5.71.0 has no SCSS support)

## Root Cause

**Sass convention:** `@use '../sass/utilities/functions'` should automatically find `_functions.scss`

**Knip behavior:** Only looks for `functions.scss`, never tries `_functions.scss`

In `node_modules/knip/dist/compilers/scss.js`, knip converts SCSS `@use` statements to JavaScript imports:
```scss
@use '../sass/utilities/functions'
```
↓
```js
import _$0 from '../sass/utilities/functions'
```

The JavaScript module resolver tries:
- `../sass/utilities/functions.js` ❌
- `../sass/utilities/functions.ts` ❌
- `../sass/utilities/functions/index.js` ❌

But **never** tries:
- `../sass/utilities/_functions.scss` ✅ (Sass partial convention)

## Fix Needed

When resolving SCSS `@use` imports, knip should try files with `_` prefix:

1. `path/to/file.scss`
2. **`path/to/_file.scss`** ✅ (Sass partial)
3. `path/to/file.sass`
4. `path/to/_file.sass` ✅ (Sass partial)

## Environment

- **Knip 5.71.0 and earlier:** No SCSS errors ✅
- **Knip 5.72.0+:** Unused files + unresolved imports ❌
