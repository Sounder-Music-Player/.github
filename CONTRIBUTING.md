# Contributing to Sounder

Thank you for your interest in contributing to **Sounder** (`Sounder-Music-Player`)!

## Ways to Contribute

### Reporting Bugs & Crashes
Please open a report using the **Bug / Crash Report** template in the [Issues](https://github.com/Sounder-Music-Player/Sounder/issues) tab.
Before filing:
- Search existing issues to avoid duplicates.
- Verify the issue reproduces on the [latest release](https://github.com/Sounder-Music-Player/Sounder/releases/latest).
- Include your Sounder version, Android version, device model, reproduction steps, and (when possible) a logcat excerpt or stack trace.

### Proposing Features & Ideas
- Use [GitHub Discussions](https://github.com/Sounder-Music-Player/Sounder/discussions) for open-ended brainstorming, questions, and UI ideas.
- Use the **Feature Request** issue template once a proposal is concrete and scoped.
- For larger changes, opening an issue or discussion before coding helps ensure alignment with the project roadmap.

### Translations
Sounder ships with **61 language bundles** under `app/src/main/res/values-*/strings.xml`.
When adding or updating user-facing text:
1. Never hardcode strings in layouts, dialogs, or Kotlin code.
2. Add the default English key in `app/src/main/res/values/strings.xml`.
3. Propagate and translate the key across all `values-*/strings.xml` bundles.
4. Preserve audio metadata (song titles, artist names, album titles) and brand names (`Sounder`, `Ko-fi`, `PayPal`).
5. Escape apostrophes (`\'`) and ampersands (`&amp;`), and keep format placeholders (`%1$s`, `%1$d`, etc.) identical across locales.

## Building Locally

### Requirements
- **JDK 21** (`jdk21-openjdk`)
- **Android SDK** with NDK `28.2.13676358`
- **`cmake`** and **`ninja-build`**

### Commands
```bash
git clone --recurse-submodules https://github.com/Sounder-Music-Player/Sounder.git
cd Sounder
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## Pull Request Guidelines
- Keep changes focused, atomic, and well-tested.
- Follow existing Kotlin formatting, architecture, and naming conventions.
- Do **not** introduce proprietary binaries, ads, analytics SDKs, or trackers.
- Preserve existing GPLv3 license headers and third-party copyright notices.
- Fill out the pull request template clearly, noting how you tested your changes.

## Questions & Security
- **Community questions**: [GitHub Discussions](https://github.com/Sounder-Music-Player/Sounder/discussions)
- **Security issues**: See [SECURITY.md](SECURITY.md) — never post vulnerabilities in public issues.
- **Code of Conduct**: By participating, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).
