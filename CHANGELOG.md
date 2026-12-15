# Changelog

All Notable changes to `spatie/html-element` will be documented in this file

## 1.1.5 - 2026-12-15

### What changed

- Fix PHP 8.1+ `trim(null)` deprecation when rendering attributes without values, such as `input[disabled]` and `input[required]`. HTML output remains unchanged.
- Add regression coverage for valueless attributes.

Thanks to @mokshupadhyay (Moksh Upadhyay) for the fix and regression test in #21.

**Full changelog**: https://github.com/spatie/html-element/compare/1.1.4...1.1.5

## 1.1.4 - 2022-01-09

- fix release

## 1.1.3 - 2022-01-09

- Allow PHP 8

## 1.1.1 - 2018-12-26

- Fixed: Escape attribute values

## 1.1.0 - 2018-11-21

- Added: Implicit `div` tags like Emmet (e.g. `.foo` -> `<div class="foo">`)

## 1.0.1 - 2017-03-13

- Fixed: Allow `0` as an attribute value

## 1.0.0 - 2016-03-11

- First release
