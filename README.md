[![Build Run](https://github.com/ntj125app/flutter-cli/actions/workflows/docker-build.yaml/badge.svg)](https://github.com/ntj125app/flutter-cli/actions/workflows/docker-build.yaml)

# What is this repository?

This is customized flutter repository for use with CLI or Build Process

This flutter CLI container only used for Android / iOS development toolchain

# Releases and tags

- No version tags for routine releases; do not create `v*` tags here. An image is published by dispatching `docker-build.yaml` on the default branch `latest` (`gh workflow run docker-build.yaml --ref latest`), only when the owner asks. Every workflow is manual-only because CI costs money.
- The image tag derives from the dispatched ref: `latest` comes from branch `latest`, any other branch publishes under its own branch name, so publish from `latest` only.

# LICENSE

License can be read in [LICENSE](https://github.com/ntj125app/flutter-cli/blob/latest/LICENSE)

# UPDATE

[2 December 2026] - Updated Repo Commit, now ships Flutter 3.50.1 / Dart 3.14.0 / JDK 21 / Android SDK 36 (build-tools 37.0.0, cmake 4.1.2) + NDK 28.2 on Ubuntu 26.04 (resolute)

[11 November 2026] - Updated Repo Commit, now ships Flutter 3.47.9 / Dart 3.13.7 / JDK 21 / Android SDK 36 (build-tools 37.0.0, cmake 4.1.2) + NDK 28.2

[25 October 2026] - Updated Repo Commit, now ships Flutter 3.47.8 / Dart 3.13.7 / JDK 21 / Android SDK 36 (build-tools 37.0.0, cmake 4.1.2) + NDK 28.2

[13 October 2026] - Updated Repo Commit, now ships Flutter 3.47.7 / Dart 3.13.5 / JDK 21 / Android SDK 36 (build-tools 37.0.0, cmake 4.1.2) + NDK 28.2

[3 October 2026] - Updated Repo Commit, now ships Flutter 3.47.6 / Dart 3.13.5 / JDK 21 / Android SDK 36 (build-tools 37.0.0, cmake 4.1.2) + NDK 28.2

[28 September 2026] - Updated Repo Commit, now ships Flutter 3.47.5 / Dart 3.13.4 / JDK 21 / Android SDK 36 (build-tools 37.0.0, cmake 4.1.2) + NDK 28.2

[18 September 2026] - Updated Repo Commit, now ships Flutter 3.47.4 / Dart 3.13.3 / JDK 21 / Android SDK 36 + NDK 28.2

[19 December 2023] - Updated Repo Commit
