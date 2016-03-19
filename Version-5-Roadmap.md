[![Status: Released](https://img.shields.io/badge/status-released-green.svg)](https://github.com/bvaughn/react-virtualized/blob/master/CHANGELOG.md#500)

This describes my tentative plans for the version 5 roadmap (currently in progress as PR [#79](/bvaughn/react-virtualized/pull/79)). I welcome input from the community so please feel free to comment if you think certain features should (or should not) be included in the next upcoming major release.

### Backwards-incompatible changes
- [x] Refactored FlexTable and VirtualScroll to be HOCs that wrap internal Grids.
 * **Pro**: Removes a lot of code duplication between Grid and VirtualScroll.
 * **Con**: Makes `width` a required attribute for both FlexTable and VirtualScroll. This can be mitigated somewhat using the `AutoScroll` HOC in width-only mode.
- [x] Change globally exported library name (for use with vanilla `<script>` tags) to `window.ReactVirtualized` instead of `window["react-virtualized"]` (see [issue #86](/bvaughn/react-virtualized/issues/86)).
- [x] Remove `horizontalPadding` and `verticalPadding` properties from `FlexTable`. These properties are redundant; they can be controlled via the injected `width` and `height`.
- [x] Refactor `InfiniteScroller` and `AutoSizer` to accept function children so as to be more easily composable with each other and new HOCs like `ScrollSync`.
- [x] `AutoSizer` no longer accepts a `className` property or uses the global 'AutoSizer' class.

### Backwards-compatible changes
- [x] Add ES6 module and `jsnext:main` target to enable tree-shaking support.
- [x] Update `onScroll` property to specific total scrollable area (so offsets can be converted into percentages).
- [x] Replace `top` / `left` positioning with `transform: translate()`.
- [x] Create `ScrollSync` HOC for synchronizing scrolling between two or more virtualized components.

### Upcoming minor features
- [ ] HOC to wrap a Grid and convert column width, flex-grow, and flex-shrink properties into concrete numbers.
 * This could be used to replace `FlexTable` headers/body.
- [ ] Create a HOC that adjusts available width based on whether scrollbars are present in another component (see #80)