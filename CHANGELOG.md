# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-16

### Added

- README section on the Linux and Windows ports (kanata, AutoHotkey v2, keyd, xremap, KMonad): how to install each one and what differs on a PC keyboard.

### Fixed

- The numpad ports were generated from an old version of `numpad.json` (right Option + M , . / K L ; I O P). They now match the current rule: right Command + Z X C V S D F W E R for 0-9, plus Q = *, T = -, A = /, G = +, B = Enter.
- Home and End in the `catboard_arrows` ports sent Win/Super + Left/Right, which snaps windows on Linux and Windows. They now send the Home and End keys.
- README no longer lists `delete.json` and `insert_custom_text_in_english_with_pbcopy.json`, which were removed.

## [0.1.0] - 2026-09-25

### Fixed

- Use Karabiner's valid output modifier format for Home and End in both Command variants.
