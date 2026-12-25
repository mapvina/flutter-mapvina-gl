<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4">
    <source media="(prefers-color-scheme: light)" srcset="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4">
    <img alt="MapVina Logo" src="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4" width="200">
  </picture>
</p>

# Flutter MapVina GL

[![Pub Version](https://img.shields.io/pub/v/mapvina_gl)](https://pub.dev/packages/mapvina_gl)

Flutter MapVina GL lets you embed **interactive, vector-tile based, fully styleable maps** directly inside your Flutter app on Android, iOS and web. This project is a fork of [flutter-mapbox-gl](https://github.com/tobrun/flutter-mapbox-gl), replacing its usage of Mapbox GL libraries with the open source [MapVina Native](https://github.com/mapvina/mapvina-native) libraries.

## Verification: 04/10/2026

Public packages `mapvina_gl`, `mapvina_gl_platform_interface` and `mapvina_gl_web`
resolve to `1.0.1`. Android and iOS integration builds are **BLOCKED**; no runtime,
API-key or new-logo acceptance is claimed. Source versions are not public-release
proof. No SDK code, API, version, tag or release is changed in this PR.

## Quick Start

Add the dependency to your `pubspec.yaml`:

```yaml
dependencies:
  mapvina_gl: ^1.0.1
```

Then show a map:

```dart
import 'package:flutter/material.dart';
import 'package:mapvina_gl/mapvina_gl.dart';

class SimpleMapPage extends StatelessWidget {
  const SimpleMapPage({super.key});

  static const _initial = CameraPosition(
    target: LatLng(21.0278, 105.8342), // Hanoi
    zoom: 12.0,
  );

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: MapVinaMap(
        styleString:
            'https://maps.mapvina.com/styles/v2/streets.json?key=public_key',
        initialCameraPosition: _initial,
      ),
    );
  }
}
```

> [!WARNING]
> The quick start above reflects the public API surface. Per the verification
> notice, Android/iOS integration builds are currently **BLOCKED** — read the
> dated audit before using the package in production.

## Documentation

- [Package documentation](mapvina_gl/README.md) — full installation, platform setup, usage highlights and FAQ
- [Flutter integration guide](https://github.com/mapvina/mapvina-document-flutter) (Vietnamese)
- [Current verification, evidence and blockers](docs/verification/2026-10-04/README.md)
- [Verified public-package sample audit](https://github.com/mapvina/mapvina-document-flutter/blob/codex/docs-verification-20261004/docs/verification/2026-10-04/README.md)

This index replaces the broken `README.md -> maplibre_gl/README.md` symlink.
Read the dated audit before using the older package examples in production.

## Repository layout

| Package | pub.dev | Description |
|---|---|---|
| [`mapvina_gl`](mapvina_gl) | [![Pub Version](https://img.shields.io/pub/v/mapvina_gl)](https://pub.dev/packages/mapvina_gl) | Main plugin — map widget, camera, annotations, layers |
| [`mapvina_gl_platform_interface`](mapvina_gl_platform_interface) | [![Pub Version](https://img.shields.io/pub/v/mapvina_gl_platform_interface)](https://pub.dev/packages/mapvina_gl_platform_interface) | Shared platform interface |
| [`mapvina_gl_web`](mapvina_gl_web) | [![Pub Version](https://img.shields.io/pub/v/mapvina_gl_web)](https://pub.dev/packages/mapvina_gl_web) | Web implementation backed by `mapvina-gl` JS |

## License

**Flutter MapVina GL** is licensed under the [BSD 3-Clause License](LICENSE).
