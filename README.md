# Open Health

<p align="center">
  <a href="https://github.com/sleepywear/open-health/commits/main"><img src="https://img.shields.io/github/last-commit/sleepywear/open-health/main?label=open-health%20updated" alt="open-health last commit" /></a>
  <a href="https://github.com/sleepywear/open-health/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT license" /></a>
  <a href="https://github.com/sleepywear/ios"><img src="https://img.shields.io/badge/sleepywear-iOS-7356bf" alt="sleepywear iOS" /></a>
  <a href="https://sleepywear.vercel.app"><img src="https://img.shields.io/badge/docs-sleepywear.vercel.app-blue" alt="sleepywear guides" /></a>
</p>

This is the [sleepywear](https://github.com/sleepywear) fork of [Th0rgal/open_health](https://github.com/Th0rgal/open_health). The sleepywear iOS app uses its Rust core and summaries.

Your health data, on your own devices.

A native iOS app and local web dashboard for Oura: sleep, activity, heart rate,
HRV and long-term trends. Built with SwiftUI and Rust, with direct Bluetooth sync
and on-device analysis.

<p align="center">
  <img src="docs/screenshots/overview.png" width="32%" alt="Daily overview with sleep, activity and vital trends" />
  <img src="docs/screenshots/sleep.png" width="32%" alt="Sleep report with sleep stages and overnight signals" />
  <img src="docs/screenshots/activity.png" width="32%" alt="Activity report with movement, steps and workouts" />
</p>

<p align="center"><sub>iOS · Overview, sleep and activity · Real data from a Ring 5, July 2026</sub></p>

The web dashboard also brings together local blood reports and DNA analysis.
Ring communication and portable algorithms are powered by
[open_oura](https://github.com/Th0rgal/open_oura).

## Get started

**iOS** — [Build with Xcode](apps/ios/TESTFLIGHT.md) or [Xcode Cloud](apps/ios/XCODE_CLOUD.md).

**Web** — Run locally, then open [localhost:8090](http://127.0.0.1:8090):

```sh
cargo run --release -p oura-cli -- dashboard
```

[Dashboard guide](dashboard/README.md) · [Algorithms](docs/algorithms/README.md) · [Architecture](docs/clients-web-and-ios.md)

MIT licensed. See [LICENSE](LICENSE).
