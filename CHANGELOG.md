# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased
### Added
- Add deps-override target to sync overrides of vulnerable sub-dependencies using pkjutil
- Add deps-lock target for updating package-lock.json

## 1.16.0 - 2026-12-20
### Added
- Add x-pre-deps run hook

## 1.15.0 - 2026-12-13
### Changed
- Upgrade Bob to 5.5.1

## 1.14.1 - 2026-12-12
### Fixed
- Fix ERMARGS error on uninstall target on node 26

## 1.14.0 - 2026-12-11
### Changed
- Install dependencies via npm ci in deps target, requiring a committed package-lock.json
- Run Bob from the package's local devDependencies via npm exec instead of a global installation
- Require Bob 5.4.0 or later as a devDependency in package.json
- Remove .bob/ in clean target and node_modules/ in rmdeps target directly, so they work before dependencies are installed

### Fixed
- Fix PATH to include node_modules/.bin instead of node_modules/bin

## 1.13.0 - 2026-12-05
### Changed
- Change publish target to create the package via npm pack before publishing

## 1.12.0 - 2026-11-21

## 1.11.0 - 2026-11-21
### Added
- Add CodeQL code scanning workflow and Code Scanning Status badge

### Changed
- Restrict GitHub Actions workflows token permissions to contents read
- Switch release workflows runner to ubuntu-slim

## 1.10.0 - 2026-10-11
### Changed
- Upgrade Ubuntu to 26.04
- Upgrade cliffano/studio to 4.0.0

### Fixed
- Fix uninstall target failing to remove global package in node 26

## 1.9.0 - 2026-09-14

## 1.8.0 - 2026-09-14
### Added
- Add update-examples capability.

### Changed
- Parameterise UPDATE_GH_ID

## 1.7.0 - 2026-08-20
### Changed
- Move deps_extra prior to the deps steps since they're mostly pre-requisites

## 1.6.0 - 2026-07-26
### Changed
- Replace Copilot Instructions with AGENTS.md
- Shift reports to stage/gh-pages/
- Restructure Makefile-suntory following MAKEITSO standard

## 1.5.0 - 2026-07-11
### Added
- Add x-post-lint and x-post-style run hooks

### Changed
- Extract utility functions

## 1.4.1 - 2026-07-03
### Changed
- Upgrade Bob to 5.3.0

## 1.4.0 - 2026-07-03
### Added
- Add x-post-deps-extra-apt run hook

### Changed
- Decouple deps from CI run

## 1.3.0 - 2026-06-28
### Added
- Add deps_extra hook to automatically provision extra packages

### Changed
- Extract common generator vars init to set_generator_vars

## 1.2.0 - 2026-06-25
### Added
- Add pre and post hook targets support

## 1.1.0 - 2026-06-19
### Changed
- Re-add coverage checking and publishing
- Upgrade Bob to 5.2.1

## 1.0.0 - 2026-06-13
### Added
- Add update-partials target
- Add mdl to lint target

### Fixed
- Fix intermittent timeouts on coverage and test-integration runs

## 0.12.0 - 2026-05-22
### Added
- Add Github token prefix input handling for update-dotfiles

## 0.11.2 - 2026-05-13
### Fixed
- Fix copilot instructions being missed out on update-dotfiles target

## 0.11.1 - 2026-05-10
### Fixed
- Fix missing author_url in example Suntory config

## 0.11.0 - 2026-05-09
### Added
- Add update-dotfiles implementation

### Fixed
- Fix dotfiles source config name
- Fix generator used for project updates

## 0.10.0 - 2026-05-09
### Added
- Initial version
