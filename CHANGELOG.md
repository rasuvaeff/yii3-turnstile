# Changelog

## 1.1.0 — 2026-12-19

- Enh #27: Add PHP 8.6 support.

## 1.0.6 — 2026-11-23

- Require `yiisoft/validator` ^2.6.2 for the fix to [GHSA-c4w6-v59v-38v5](https://github.com/yiisoft/validator/security/advisories/GHSA-c4w6-v59v-38v5).

- Mutation testing now counts code the tests execute without naming it in `#[Covers]`
  (`infection --with-uncovered`), with `PublicVisibility` off and signature defaults ignored
  as in the monorepo template; overall MSI 98% (minMsi 98). No `src/` or test changes.
- Tests build their doubles with `rasuvaeff/understudy-testo` instead of
  hand-written fake classes: `FakeHttpClient`, `FakeRequestProvider` and
  `FakeTranslator` are gone. Request capture reads a typed `Arg::captor()`,
  the priority tests claim their call counts with `verify(..., times: 1)` and
  `Understudy::unused()` instead of public counters, and the anonymous
  not-a-Turnstile rule is a double too. Rector catches up with two mechanical
  transforms in `src/` that its current rule set asks for. Dev-dependency
  only; the public contract is untouched.

## 1.0.5 — 2026-06-30

- Add `/benchmarks` and `/Makefile` to `.gitattributes` export-ignore.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.0.4 — 2026-06-27

- Migrate test suite from PHPUnit to Testo. Internal change, no public API impact.

## 1.0.3 — 2026-06-04

- Feature: add `invisible` size to Turnstile widget.

## 1.0.2 — 2026-06-04

- Fix: allow `yiisoft/html ^3.13 || ^4.0`.
- Documentation: add PHP version badge.

## 1.0.1 — 2026-06-03

- Mutation testing coverage raised to 100% MSI.

## 1.0.0 — 2026-06-01

- Initial release: Cloudflare Turnstile widget, validator, PSR-18 client, Russian translations.
