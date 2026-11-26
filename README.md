# dygraphs-synchronizer

Synchronizes zoom and pan across multiple Dygraphs charts.

`index.js` adds `Dygraph.synchronize`, which accepts one or more charts plus options and links their selection, zoom and range behaviour.

## Usage

```js
Dygraph.synchronize(chartA, chartB, { zoom: true, selection: true, range: false });
```

Load the script after Dygraphs; it attaches the helper to the global `Dygraph` object.

## License

MIT
