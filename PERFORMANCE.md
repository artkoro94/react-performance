# Performance Optimization Report

## Baseline Measurements

- Sort countries: 281.7ms
- Search countries: 120.5ms
- Change year: 18.5ms
- Toggle column: 16.7ms

## Optimization 1: Memoized event handlers

Used `useCallback` for:

- handleSearch
- handleYearChange
- handleSortFieldChange
- handleSortOrderToggle
- handleColumnToggle
- handleModalToggle

Result:

Reduced unnecessary function recreation on every render.

## Optimization 2: Memoized filtering and sorting

Used `useMemo` in `CountryList`.

Result:

Filtering and sorting are recalculated only when dependencies change.

## Optimization 3: Prevented unnecessary component rerenders

Wrapped `CountryCard` with `React.memo`.

Result:

Country cards rerender only when props change.

## Optimized Measurements

- Sort countries: 26.7ms (from 281.7ms)
- Search countries: 19.1ms (from 120.5ms)
- Change year: 19.6ms (from 18.5ms)
- Toggle column: 17.2ms (from 16.7ms)

## Screenshots

### Baseline

- screenshots/baseline/sort-countries.png
- screenshots/baseline/search-countries.png
- screenshots/baseline/change-year.png
- screenshots/baseline/toggle-column.png

### Optimized

- screenshots/optimized/sort-countries.png
- screenshots/optimized/search-countries.png
- screenshots/optimized/change-year.png
- screenshots/optimized/toggle-column.png