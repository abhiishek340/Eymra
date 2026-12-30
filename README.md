# Eymra

[![Platform](https://img.shields.io/badge/iOS-18%2B-black)](#getting-started)
[![Swift](https://img.shields.io/badge/Swift-6-F05138)](project.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)

Eymra is an iPhone app that turns a camera roll into a post. Give it a date range and it picks the photos worth sharing, removes the near duplicates, and puts the rest in an order that tells the story. The analysis runs on the phone.

[![Choosing dates and a platform, sorting 50 photos, and the ten picks](docs/media/demo.gif)](docs/media/demo.mp4)

<p align="center"><a href="docs/media/demo.mp4">Watch the full demo</a> (89 seconds, with sound)</p>

## Features

- **Picks a set.** Quality is balanced against variety, so ten picks don't turn into ten sunsets.
- **Explains every choice.** Each pick says why it's in, and each photo left out says why. Swap one in with a tap.
- **Knows which photos are yours.** On-device face recognition tells you apart from your friends, and asks when it isn't sure.
- **Fits the platform.** Photo counts, crops and ordering for Instagram, Reels and TikTok, Facebook and X.
- **Stays under your control.** Lock favourites and pick again, hide ones you never want picked, then save the set to an album or share it.

## How it works

```mermaid
flowchart LR
    A[Photo library] --> B[Analyse]
    B --> C[Group into scenes<br/>and moments]
    C --> D[Score and keep<br/>the best of each]
    D --> E[Select a<br/>varied set]
    E --> F[Order and<br/>explain]
    D -. optional .-> G[Claude review]
    G -.-> E
```

| Stage | Approach |
| --- | --- |
| Analyse | Vision feature prints, aesthetics, saliency and faces, plus sharpness and exposure. Results are cached. |
| Group | Scenes split on time gaps (PhotoTOC) and distance. Near-identical shots within a scene form a moment. |
| Score | Technical quality, aesthetics, framing and faces. The best shot of each moment goes through. |
| Select | Maximal Marginal Relevance, with limits per scene, category and background. |
| Order | A strong opener, the day in sequence, and a closer from late in the day. Some platforms use capture order or best first instead. |

Without the optional review, the pipeline is deterministic: the same photos and settings give the same set. Every threshold lives in [Tuning.swift](Sources/Eymra/Core/Tuning.swift), and the reasoning behind the main design choices is in [DECISIONS.md](DECISIONS.md).

## Privacy

- There is no Eymra server, and no analytics or ads.
- Face data stays on the phone and is excluded from backups.
- **Deeper picks**, the optional Claude review, is off by default. When it's on, reduced copies of shortlisted photos go to Anthropic under your own API key, with location and other metadata removed. The key is kept in the Keychain.

## Getting started

You need a Mac with Xcode 26 or newer and [XcodeGen](https://github.com/yonaskolb/XcodeGen). Development currently uses Xcode 27.1.

```sh
brew install xcodegen xcbeautify
git clone https://github.com/abhiishek340/Eymra.git
cd Eymra
scripts/run-sim.sh -uiTesting
```

`-uiTesting` starts the app with 40 bundled sample photos, so no photo library is needed. The scripts use the iPhone 18 Pro simulator by default; set `SIM_NAME` to use another. The Xcode project is generated from [project.yml](project.yml), so make project changes there.

<details>
<summary><b>Run on an iPhone</b></summary>

Face recognition needs a real device, because the simulator can't run Vision's face models.

1. Add your Apple ID in Xcode under Settings > Accounts. A free account works, but the app has to be reinstalled every 7 days.
2. Set `DEVELOPMENT_TEAM` in `Config/Secrets.xcconfig` to your 10-character team ID. `scripts/gen.sh` creates the file if it's missing.
3. Turn on Developer Mode on the phone, connect it, and tap Trust.
4. Run `scripts/build-device.sh && scripts/install-device.sh`.
5. On first launch, trust the developer under Settings > General > VPN & Device Management.

</details>

<details>
<summary><b>Optional configuration</b></summary>

- **Deeper picks:** turn it on in the You tab and paste an [Anthropic API key](https://console.anthropic.com).
- **Google sign-in:** create an iOS OAuth client for `app.eymra.Eymra` and set `GOOGLE_CLIENT_ID` in `Config/Secrets.xcconfig`. Without it, onboarding asks for a first name.

</details>

## Development

```sh
scripts/test.sh                                          # unit and UI tests
scripts/test.sh -only-testing:EymraTests                 # unit tests only
scripts/test.sh -only-testing:EymraTests/SelectionTests  # one suite
```

```
Sources/Eymra/
  Core/       Selection logic in pure Swift, with no UI or Photos dependency
  Pipeline/   The actor that runs each stage, and the protocols around it
  Services/   PhotoKit, Vision, Core ML, caching, export, Claude client
  App/        App state and settings
  UI/         SwiftUI views
Tests/        Unit tests (Swift Testing) and UI tests (XCTest)
Fixtures/     Generated sample photos and their feature data
scripts/      Build, test, install and demo recording
```

The photo source, feature extractor and review provider sit behind protocols, so the full pipeline is tested against fixtures without a photo library or network.

## Status

Eymra works end to end but isn't on the App Store. The face matching thresholds were set on a public benchmark (LFW) and still need checking against real camera rolls, which is why uncertain matches are put to the user.

## License

Licensed under the [Apache License 2.0](LICENSE). Third-party components and demo media credits are listed in [NOTICE](NOTICE).

Face recognition uses [SFace](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface) from OpenCV Zoo. Scene splitting follows PhotoTOC (Platt et al.), and selection uses Maximal Marginal Relevance (Carbonell and Goldstein, 1998).
