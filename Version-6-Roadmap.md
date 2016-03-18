This describes my tentative plans for the version 6 roadmap (currently in progress as PR [#159](/bvaughn/react-virtualized/pull/159)). I welcome input from the community so please feel free to comment if you think certain features should (or should not) be included in the next upcoming major release.

### Backwards-incompatible changes
- [x] Refactored `Grid` to remove arrow-key scroll-snapping. Instead this feature is implemented in a HOC, `ArrowKeyStepper`. (I'm not married to this name; please feel free to suggest a better one.)
- [ ] The following public methods will be removed; use the corresponding properties instead:
 * `FlexTable`: `scrollToRow` (use `scrollToIndex` prop instead), `setScrollTop` (use `scrollTop` prop instead)
 * `Grid`: `scrollToCell` (use `scrollToColumn` and `scrollToRow` props instead), `setScrollPosition` (use `scrollLeft` and `scrollTop` props instead)
 * `VirtualScroll`: `scrollToRow` (use `scrollToIndex` prop instead), `setScrollTop` (use `scrollTop` prop instead)
