# Exhibit.js Refactoring Analysis Report

## Executive Summary

Exhibit 3.1.2 is a data-rich interactive web publishing framework currently built on jQuery and using an Ant-based build system. The codebase contains **299 JavaScript files** totaling **2.8MB** of source code, organized in a modular but dated architecture.

**Refactoring Strategy**: Modernize the build system and module architecture while **retaining jQuery as a core dependency**. jQuery is deeply integrated and serves the library well for browser compatibility and DOM manipulation.

---

## 📁 Directory Structure Overview

```
/home/user/exhibit/
├── scripted/                    # Main "Scripted" mode codebase
│   ├── src/                     # Source code (2.8MB)
│   │   ├── exhibit-api.js       # Main entry point (618 lines)
│   │   ├── scripts/             # Core JavaScript modules
│   │   │   ├── exhibit.js       # Bootstrap & initialization
│   │   │   ├── registry.js      # Component registry system
│   │   │   ├── final.js         # Event binding & startup
│   │   │   ├── bc/              # Backwards compatibility (2 files)
│   │   │   ├── data/            # Data layer (33 files)
│   │   │   ├── ui/              # UI layer (52 files)
│   │   │   └── util/            # Utilities (13 files)
│   │   ├── lib/                 # Third-party libraries (14 files)
│   │   ├── extensions/          # Extensions (22 files)
│   │   │   ├── map/             # Google Maps integration
│   │   │   ├── time/            # Timeline visualization
│   │   │   └── invalid-json/    # JSON validation
│   │   ├── locales/             # Internationalization (11 files)
│   │   ├── styles/              # CSS stylesheets (23 files)
│   │   └── images/              # Graphics assets
│   ├── demos/                   # 20+ demonstration examples
│   ├── tests/                   # QUnit test suite
│   ├── lib/                     # Build-time testing libraries
│   ├── tools/                   # Build tools (YUI, JSDoc, JSLint)
│   ├── build.xml                # Ant build configuration
│   └── dist/ -> api/            # Distribution output
├── LICENSE.txt
└── README.markdown
```

---

## 📊 File Count and Organization

### JavaScript Files by Category

| Category | File Count | Purpose |
|----------|------------|---------|
| **Core System** | 5 | Bootstrap, registry, backwards compatibility |
| **Data Layer** | 33 | Database, collections, expressions, importers/exporters |
| **UI Layer** | 52 | Views, facets, coders, widgets, lenses |
| **Utilities** | 13 | DOM helpers, history, localization, persistence |
| **Extensions** | 22 | Map, time, JSON validation |
| **Locales** | 11 | i18n translations (de, el, en, es, fi, fr, nl, no, pt-BR, sv) |
| **Third-party** | 14 | jQuery, JSON2, LAB.js, ES5-shim, etc. |
| **Tests** | ~150 | QUnit test files |
| **TOTAL** | **299** | |

### CSS Files
- **23 stylesheets** covering UI components, themes, and layouts

---

## 🏗️ Module Categories & Architecture

### 1. **Core System** (`scripts/`)
- `exhibit.js` - Main Exhibit namespace, create(), autoCreate()
- `registry.js` - Component registration and ID generation
- `final.js` - Document ready handlers, event coordination
- `bc/` - Backwards compatibility for old ex:role attributes

### 2. **Data Layer** (`scripts/data/`)
```
data/
├── database.js              # Database interface
├── database/
│   ├── local.js            # Local implementation
│   ├── property.js         # Property management
│   ├── type.js             # Type system
│   └── range-index.js      # Range indexing
├── collection.js           # Data collections
├── expression.js           # Expression evaluation
├── expression/             # Expression operators & functions
├── expression-parser.js    # Parser
├── importer.js             # Data import abstraction
├── importers/              # JSON, JSONP, CSV, HTML table, Google Sheets
├── exporter.js             # Data export abstraction
└── exporters/              # JSON, BibTeX, TSV, RDF-XML, etc.
```

### 3. **UI Layer** (`scripts/ui/`)
```
ui/
├── ui.js                   # UI initialization
├── ui-context.js           # UI context management
├── lens.js                 # Data templating
├── lens-registry.js        # Template registry
├── coordinator.js          # UI coordination
├── formatter.js            # Data formatting
├── format-parser.js        # Format parsing
├── control-panel.js        # Main control panel
├── facets/                 # 18 facet types (list, cloud, range, slider, etc.)
├── views/                  # 6 view types (tile, tabular, thumbnail, etc.)
├── coders/                 # 8 visual encoders (color, size, icon)
└── widgets/                # 10 UI widgets (legend, bookmark, summary, etc.)
```

### 4. **Utilities** (`scripts/util/`)
- `util.js` - Core utilities
- `debug.js` - Debugging helpers
- `html.js` - DOM manipulation
- `set.js` - Set operations
- `date-time.js` - Date/time utilities
- `history.js` - Browser history management
- `bookmark.js` - Bookmarking
- `persistence.js` - State persistence
- `localization.js` - i18n support

### 5. **Extensions** (`extensions/`)
- **Map** - Google Maps v2 integration (5 scripts)
- **Time** - SIMILE Timeline integration (1 script)
- **Invalid-JSON** - JSON validator (1 script)

---

## 🔗 Dependency Graph

### External Dependencies
```
exhibit-api.js (Entry Point)
├── LAB.js (v2.0.3)              # Script loader [TO BE REPLACED]
├── ES5-shim.js (4.5.9)          # IE compatibility [TO BE REMOVED]
├── jQuery (1.12.4)              # DOM manipulation [RETAIN & UPDATE]
├── json2.js                     # JSON polyfill [TO BE REMOVED]
├── base64.js                    # Base64 encoding [RETAIN]
├── sprintf.js                   # String formatting [RETAIN]
├── jquery.history.js            # History API [EVALUATE]
├── jquery.simile.dom.js         # DOM utilities [RETAIN]
└── jquery.simile.bubble.js      # Bubble popups [RETAIN]
```

### Internal Module Dependencies

```
exhibit-api.js
 └─> scripts/exhibit.js (Bootstrap)
     ├─> scripts/bc/ (Backwards Compatibility)
     ├─> scripts/registry.js (Component Registry)
     ├─> scripts/util/ (Utilities)
     │   └─> All utility modules loaded first
     ├─> scripts/data/ (Data Layer)
     │   ├─> database.js
     │   │   └─> database/*.js (local, type, property, range-index)
     │   ├─> collection.js
     │   ├─> expression.js
     │   │   └─> expression/*.js (path, constant, operator, functions)
     │   ├─> expression-parser.js
     │   ├─> importer.js
     │   │   └─> importers/*.js (json, jsonp, csv, html-table, etc.)
     │   ├─> exporter.js
     │   │   └─> exporters/*.js (json, bibtex, tsv, rdf-xml, etc.)
     │   └─> [Database depends on Utils]
     ├─> scripts/ui/ (UI Layer)
     │   ├─> ui.js, ui-context.js
     │   ├─> lens.js, lens-registry.js
     │   ├─> coordinator.js
     │   ├─> formatter.js, format-parser.js
     │   ├─> facets/facet.js (base)
     │   │   └─> facets/*.js (18 specific facet types)
     │   ├─> views/view.js (base)
     │   │   └─> views/*.js (6 view implementations)
     │   ├─> coders/coder.js (base)
     │   │   └─> coders/*.js (8 coder types)
     │   ├─> widgets/*.js (10 widgets)
     │   └─> control-panel.js
     │   [UI depends on Data + Utils]
     └─> scripts/final.js (Event initialization)
         └─> locales/manifest.js (i18n loading)
```

### jQuery Usage Pattern
- **jQuery is a core dependency**: ~200+ jQuery references across codebase
- Used via `Exhibit.jQuery` namespace to avoid conflicts
- Implements `jQuery.noConflict()` mode
- Well-integrated for DOM manipulation, events, and AJAX
- **Should be retained but updated to jQuery 3.x**

---

## 🚀 Entry Points and Build Process

### Entry Point
**`/scripted/src/exhibit-api.js`** (618 lines)
- Defines `Exhibit` global namespace
- Version: 3.1.2-rc3
- Uses **LAB.js** for asynchronous script loading
- Implements module dependency resolution
- Can be loaded with URL parameters:
  - `?bundle=true` - Load bundled version
  - `?autoCreate=true` - Auto-initialize (default)
  - `?locale=XX` - Set locale
  - `?dev=true` - Development mode

### Current Build Process (Apache Ant)

**Build file**: `build.xml` (429 lines)

#### Build Targets:

1. **`bundle`** - Concatenates files in dependency order
   - Input: `src/**/*.js`
   - Output: `build/bundle/exhibit-scripted-bundle.js`
   - Also bundles CSS files

2. **`compress`** - Minifies with YUI Compressor
   - Input: `build/bundle/`
   - Output: `build/compress/`
   - JavaScript: munge=false mode
   - CSS: munge=true mode

3. **`extension-bundle`** - Bundles extensions separately
   - Processes `map`, `time` extensions
   - Creates separate bundles for modularity

4. **`dist`** - Assembles distribution
   - Combines source + compressed files
   - Output: `dist/` directory
   - Ready for web deployment

5. **`test`** - Runs test suite
   - JSLint validation
   - QUnit tests via Rhino

6. **`docs`** - Generates JSDoc documentation

#### Build Tools:
- **Apache Ant** - Build orchestration [TO BE REPLACED]
- **YUI Compressor** - JS/CSS minification [TO BE REPLACED]
- **JSLint** - Code quality checking [TO BE REPLACED]
- **JSDoc Toolkit** - Documentation generation [TO BE UPDATED]
- **Rhino** - JavaScript engine for tests [TO BE REPLACED]
- **QUnit** - Unit testing framework [RETAIN & UPDATE]

---

## ⚠️ Current State Assessment

### Issues Requiring Attention

1. **Obsolete Build System**
   - Apache Ant requires Java runtime
   - YUI Compressor deprecated since 2013
   - No npm/package.json for dependency management
   - Difficult to integrate with modern workflows
   - No dev server or hot reload

2. **Outdated Script Loading**
   - LAB.js for async loading (last updated 2011)
   - Manual dependency ordering in build.xml
   - No module system (CommonJS, AMD, or ES6)
   - Complex bootstrap process

3. **Legacy Browser Polyfills**
   - ES5-shim for IE8/9 (outdated)
   - json2.js polyfill (unnecessary in modern browsers)
   - jQuery 1.12.4 (should update to 3.x)

4. **Monolithic Bundle**
   - Single concatenated bundle
   - No code splitting or tree-shaking
   - All features loaded regardless of usage
   - Large initial payload

5. **Testing Infrastructure**
   - QUnit tests run via Rhino (outdated)
   - No modern test runner
   - No code coverage tooling
   - No CI/CD integration

6. **Global Namespace Pattern**
   - Everything under `Exhibit` global
   - No proper module encapsulation
   - Risk of naming conflicts
   - Harder to tree-shake

### Strengths to Preserve

1. **Well-Organized Structure**
   - Clear separation: data, ui, util
   - Modular file organization
   - Logical component hierarchy
   - Easy to navigate

2. **Extension System**
   - Plugin architecture exists
   - Extensions load independently
   - Good separation of concerns

3. **Registry Pattern**
   - Centralized component registration
   - Good for dependency injection
   - Flexible and maintainable

4. **Internationalization**
   - Built-in i18n support
   - 10 locales supported
   - Event-driven locale loading

5. **Event System**
   - Custom event architecture
   - Decoupled components
   - Signal-based coordination

6. **jQuery Integration**
   - Well-abstracted via `Exhibit.jQuery`
   - Uses noConflict() for safety
   - Consistent usage patterns

---

## 📝 Pragmatic Refactoring Recommendations

### Phase 1: Modern Build Infrastructure (HIGH PRIORITY)

**Goal**: Replace Ant/YUI with modern Node.js tooling

- [ ] Create `package.json` with dependencies
- [ ] Replace Apache Ant with **npm scripts** or **Rollup**
- [ ] Replace YUI Compressor with **Terser**
- [ ] Replace JSLint with **ESLint**
- [ ] Set up modern dev server with live reload
- [ ] Implement source maps for debugging
- [ ] Add npm scripts for common tasks (build, test, lint, dev)

**Why**: Modern tooling is faster, more maintainable, and integrates with existing ecosystems.

**Risk**: Low - can be done without changing source code

---

### Phase 2: Dependency Updates (MEDIUM PRIORITY)

**Goal**: Update jQuery and remove obsolete polyfills

- [ ] Update jQuery from 1.12.4 to **3.7.1** (latest)
- [ ] Test for breaking changes (minimal expected)
- [ ] Remove ES5-shim (target ES5+ browsers)
- [ ] Remove json2.js (native JSON support in all modern browsers)
- [ ] Update or replace LAB.js with modern script loading
- [ ] Consider updating/replacing jquery.history.js with History API

**Why**: Security updates, performance improvements, smaller bundle size

**Risk**: Low-Medium - jQuery 3.x is mostly backwards compatible, test thoroughly

---

### Phase 3: Module System Adoption (MEDIUM PRIORITY)

**Goal**: Convert to proper module system while keeping global namespace for compatibility

- [ ] Choose module format (UMD for browser + Node.js compatibility)
- [ ] Wrap existing files in module wrappers
- [ ] Replace manual script loading with bundler (Rollup/Webpack)
- [ ] Maintain global `Exhibit` namespace for backwards compatibility
- [ ] Allow both `import` and `<script>` tag usage
- [ ] Enable tree-shaking for unused code elimination

**Why**: Better dependency management, smaller bundles, modern development practices

**Risk**: Medium - requires careful migration, but can maintain backwards compatibility

---

### Phase 4: Testing Modernization (LOW-MEDIUM PRIORITY)

**Goal**: Update testing infrastructure

- [ ] Keep QUnit but update to latest version
- [ ] Replace Rhino with modern test runner (Karma, Jest, or Playwright)
- [ ] Add code coverage reporting (Istanbul/NYC)
- [ ] Set up CI/CD pipeline (GitHub Actions)
- [ ] Add automated testing on PRs
- [ ] Browser compatibility testing

**Why**: Faster feedback, better coverage reporting, automated testing

**Risk**: Low - can be done in parallel with other work

---

### Phase 5: Code Splitting & Optimization (LOW PRIORITY)

**Goal**: Reduce initial bundle size

- [ ] Create separate entry points for core vs. extensions
- [ ] Implement lazy loading for extensions
- [ ] Split locales into separate chunks
- [ ] Optimize for production (minification, compression)
- [ ] Generate bundle size reports
- [ ] Consider CDN distribution strategy

**Why**: Faster page loads, better user experience

**Risk**: Low - optimization layer on top of existing code

---

### Phase 6: Documentation & Developer Experience (ONGOING)

**Goal**: Improve maintainability

- [ ] Update JSDoc to modern version
- [ ] Add TypeScript type definitions (`.d.ts` files)
- [ ] Create developer documentation
- [ ] Add contribution guidelines
- [ ] Document build process
- [ ] Create example projects with modern tooling

**Why**: Easier onboarding, better IDE support, fewer bugs

**Risk**: Low - documentation doesn't affect runtime

---

## 🎯 Recommended Approach: Incremental Modernization

### Phase 1 First Steps (Week 1-2)

1. **Create package.json**
   ```json
   {
     "name": "exhibit",
     "version": "3.1.2",
     "description": "Publishing Framework for Large Scale Data-Rich Interactive Web Pages",
     "main": "dist/exhibit-api.js",
     "scripts": {
       "build": "rollup -c",
       "dev": "rollup -c -w",
       "test": "qunit",
       "lint": "eslint src/"
     },
     "dependencies": {
       "jquery": "^3.7.1"
     },
     "devDependencies": {
       "rollup": "^4.0.0",
       "rollup-plugin-terser": "^7.0.2",
       "eslint": "^8.0.0",
       "qunit": "^2.19.0"
     }
   }
   ```

2. **Create basic Rollup config** that mirrors current Ant build
3. **Set up ESLint** with permissive rules for existing code
4. **Verify output matches Ant build** byte-for-byte (or functionally equivalent)

### Success Criteria

- ✅ Can build with `npm run build` instead of Ant
- ✅ Output is functionally identical to Ant build
- ✅ Development workflow is faster
- ✅ No changes to source code required initially
- ✅ Can run tests with `npm test`

---

## 📈 Metrics Summary

| Metric | Value |
|--------|-------|
| Total JavaScript Files | 299 |
| Source Code Size | 2.8 MB |
| CSS Files | 23 |
| Entry Point LOC | 618 lines |
| jQuery References | 200+ (will retain) |
| Extensions | 3 (map, time, invalid-json) |
| Supported Locales | 10 |
| Demo Examples | 20+ |
| Build Targets | 15+ |
| External Dependencies | 9 |

---

## 🚫 What We're NOT Doing

To keep this refactoring realistic and achievable:

1. ❌ **Not removing jQuery** - It's well-integrated and serves the library's needs
2. ❌ **Not rewriting components** - Preserve existing functionality
3. ❌ **Not changing the API** - Maintain backwards compatibility
4. ❌ **Not requiring source code changes initially** - Build system changes only
5. ❌ **Not converting to TypeScript** - (Optional later, via .d.ts files)
6. ❌ **Not changing the event system** - jQuery events work well
7. ❌ **Not breaking existing demos** - All examples must continue working

---

## ✅ Success Metrics

A successful refactoring will achieve:

1. **Modern build process** - npm-based, no Java required
2. **Updated dependencies** - jQuery 3.x, modern tooling
3. **Faster builds** - At least 2x faster than Ant
4. **Better DX** - Hot reload, source maps, faster feedback
5. **Smaller bundles** - Through tree-shaking and code splitting
6. **Maintained compatibility** - All existing code continues working
7. **CI/CD ready** - Automated testing and deployment
8. **Documentation** - Clear setup and contribution guidelines

---

## 📞 Next Steps

Please review this analysis and propose specific refinements. Areas where you might want more detail:

1. Specific Rollup/Webpack configuration strategy
2. jQuery 3.x migration testing plan
3. Module format selection (UMD vs. ESM vs. both)
4. Browser compatibility targets (ES5 vs. ES6+)
5. Extension system modernization approach
6. Testing strategy and CI/CD setup

This approach focuses on achievable, incremental improvements while preserving the library's strengths and jQuery-based architecture.
