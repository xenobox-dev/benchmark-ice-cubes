# Ice Cubes, six builds in a row

A fork of [Dimillian/IceCubesApp](https://github.com/Dimillian/IceCubesApp) with one workflow added, for the [iOS build benchmark](https://github.com/xenobox-dev/ios-build-benchmark).

It answers one question: how long does a build take when the one before it has already run? It builds the last six commits that changed Swift code one after the other, as if they had been pushed one by one. The first build finds nothing. Each later one finds what the service kept of the build before it.

| Build | Commit |
|---|---|
| 1 | [a70645289](https://github.com/Dimillian/IceCubesApp/commit/a7064528964729dc66b658e5bfe55f9a134cd26b) [#2430] Add missing french translations for at least toot toast publications (#2465) |
| 2 | [0624f2d0f](https://github.com/Dimillian/IceCubesApp/commit/0624f2d0fa5c5f8d14479b8acc91db7425c002b3) feat: add read-only Mastodon collections support (#2479) |
| 3 | [91d58dd49](https://github.com/Dimillian/IceCubesApp/commit/91d58dd49b0ce797febc7e4717bea66ae098f060) fix: prevent composer rotation crash (#2473) |
| 4 | [5a017d847](https://github.com/Dimillian/IceCubesApp/commit/5a017d847d8d384f7612799e550e026ce7638a99) fix: refine profile collection pills |
| 5 | [3881728b0](https://github.com/Dimillian/IceCubesApp/commit/3881728b0824d20c3bb4cb3dbfa7b837ffdef87c) chore: update Swift package dependencies |
| 6 | [b2db3033f](https://github.com/Dimillian/IceCubesApp/commit/b2db3033fbf67a97b54d25d6dac2df8a029b26b1) fix: gate WishKit on Mac Catalyst |

On GitHub a [cache step made for Xcode](https://github.com/irgaly/xcode-cache) keeps the build files between jobs. XenoBox keeps them by itself, so its workflow, xenobox.yml, has the same steps without that one. The commits, the Xcode version (26.6) and the build commands are the same.

The app belongs to its authors. Its code is on the [main](https://github.com/xenobox-dev/benchmark-ice-cubes/tree/main) branch, unchanged.
