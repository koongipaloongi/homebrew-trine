# Homebrew tap for Trine

[Trine](https://trine-lang.org) is a programming language with Python-like syntax, native speed
and the safety checks left on. This tap installs the prebuilt Trine for macOS (Apple silicon
and Intel) and Linux (x86-64 and arm64).

```sh
brew install koongipaloongi/trine/trine
trine version
```

Updating: `brew upgrade trine`. Uninstalling: `brew uninstall trine`, then
`brew untap koongipaloongi/trine`.

Native builds (`trine build`) need a C compiler: on macOS, `xcode-select --install`.

## Maintaining

`Formula/trine.rb` is generated for each release by the Trine repository's release workflow
(`tools/package_manifests.py`) and attached to the release as `trine.rb`. To publish a release
here, replace `Formula/trine.rb` with that file. The workflow in this repository then installs
and tests the formula on macOS and Linux.

Installation docs: [trine-lang.org/install.html](https://trine-lang.org/install.html).
Issues with Trine itself: [koongipaloongi/trine](https://github.com/koongipaloongi/trine/issues).
