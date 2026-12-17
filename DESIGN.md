# sogig-bbox-sort design notes

These design notes explain why sogig-bbox-sort keeps its bbox sort report sorted, small and free of runtime dependencies.

Covers bbox sort for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Ring winding order matters in GeoJSON RFC 7946, so this case is handled explicitly.
