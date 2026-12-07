# MapConductor Vector Style

`android-vectorstyle` adjusts a MapLibre vector style with declarative rules -- colours, visibility,
whole layer roles such as roads or labels -- and applies the result the same way on every map.

```kotlin
MapLibreMapView(
    state = state,
    style = VectorStyle(
        rules = StyleRules.build {
            all { color = Color.Black }
            role(LayerRole.LABEL) { visible = false }
            role(LayerRole.ROAD) { color = Color.White }
        },
    ),
)
```

- **Maps that read vector styles** (MapLibre, Mapbox, MapTiler) are given the adjusted document and,
  when the rules change, only the per-layer differences: nothing is reloaded.
- **Maps that cannot** (Google Maps, HERE, ArcGIS, ...) are handed raster tiles drawn from the
  adjusted document, when a rasteriser from `android-vectortile` is passed.

`onDiagnostics` reports how many layers each rule matched, which rules matched none, and what the
backend or the rasteriser would not take, so a rule written for the wrong tile schema does not fail
silently.

The style compiler is native code built by
[MapConductor/vectortile](https://github.com/MapConductor/vectortile) (`crates/mvt-style-jni`) and
copied into `src/main/jniLibs` by its `scripts/sync-sdk.sh`. This module depends on
`android-sdk-core` only; it draws nothing itself.

## Install

```kotlin
dependencies {
    implementation(platform("com.mapconductor:mapconductor-bom:<version>"))
    implementation("com.mapconductor:vectorstyle")
}
```

## License

Apache-2.0
