# BlueSea iOS Adapter for TradPlus Mediation 

The BlueSea iOS Adapter for TradPlus Mediation, distributed via Swift Package Manager.

## Installation

### Xcode

1. In Xcode, choose **File > Add Package Dependencies…**
2. Enter the repository URL:
   ```
   https://github.com/blueseasx/BlueSeaSDK-TradPlus-Adapter-Swift-Package
   ```
3. Select **Exact Version** and enter the encoded version (e.g. `1100100.0.0` for adapter version `1.10.1.0`).
4. Add the `BlueSeaTradPlusAdapter` product to your app target.
5. Enable the `-ObjC` flag in Xcode: click on your project settings, go to **Build Settings**, search for **Other Linker Flags** and add `-ObjC`.

### Package.swift

```swift
dependencies: [
    .package(
        url: "https://github.com/blueseasx/BlueSeaSDK-TradPlus-Adapter-Swift-Package.git",
        exact: "1100100.0.0"
    )
]
```

## Included dependencies

- [`BlueSeaSDK`](https://github.com/blueseasx/BlueSeaSDK-Swift-Package) (pinned to the version certified for this adapter release)
- [`TradPlusAdSDK`](https://github.com/tradplus/TradPlusAdSDK-SPM) (>= 15.12.0)
