# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.1] - 2026-12-01

### Changed

- Relax the `money` dependency to `>= 6.13.1, < 8` so downstream applications can
  upgrade `money` without a coordinated release. OmniExchange only uses
  `Money::Currency.wrap`, `subunit_to_unit`, and `Money::Currency::UnknownCurrency`,
  all of which are unchanged from 6.13 through 7.x.

## [3.0.0] - 2025-01-31

### Changed

- Updated XE endpoint_url to use an alternative one as per their recommendation.
- Added dependencies and updated requires that were using ruby's standard library no longer supported since Ruby 3.0.0
- Supports Ruby versions 3.1, 3.2, 3.3, and 3.4.