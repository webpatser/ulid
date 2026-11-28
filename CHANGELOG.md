# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.2] - 2026-11-28

### Changed
- Allows `webpatser/uuid` `^3.0 || ^4.0`; ulid only uses `Uuid::import()` and `->bytes`, so it is unaffected by the UUID v6 change in uuid 4.0

## [3.0.1] - 2026-11-27

### Changed
- Timestamp encoding and decoding use `pack('J')`/`unpack('J')` instead of byte loops (byte-identical output, faster)
- `#[\Override]` on `__toString()`

## [3.0.0] - 2026-11-22

### Changed
- **Breaking:** requires PHP `^8.6`; PHP 8.5 is no longer supported
- Requires `webpatser/uuid` `^3.0`
- CI now runs on PHP 8.6
- Dev dependency `pestphp/pest` raised to `^5.0` (Pest 4 does not install on PHP 8.6)

## [2.0.1] - 2026-07-02

### Fixed
- Throw on monotonic counter overflow instead of silently wrapping, so a ULID is never emitted out of order within a millisecond.

## [2.0.0] - 2026-03-20

### Added
- Initial release of `webpatser/ulid`
- `Ulid::generate()`: monotonic ULID generation with 48-bit ms timestamp + 80-bit random
- `Ulid::fromString()`: parse 26-char Crockford Base32 strings
- `Ulid::fromBytes()`: create from 16-byte binary
- `Ulid::isValid()`: validate ULID format
- `Ulid::fromUuid()` / `$ulid->toUuid()`: bidirectional UUID conversion via `webpatser/uuid`
- `$ulid->getTimestamp()`: extract embedded timestamp as `DateTimeImmutable`
- `$ulid->getTimestampMs()`: raw millisecond timestamp
- `$ulid->toBytes()`: 16-byte binary representation
- Crockford Base32 encoding with static lookup tables
- Monotonic sub-millisecond ordering (increments random portion within same ms)
- `#[\NoDiscard]` attribute on all factory and query methods
- `Random\Randomizer` for cryptographic random bytes
- `readonly` property for immutability
- 17 Pest tests (37 assertions)

### Requirements
- PHP ^8.5
- `webpatser/uuid ^2.0`

[3.0.2]: https://github.com/webpatser/ulid/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/webpatser/ulid/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/webpatser/ulid/compare/v2.0.1...v3.0.0
[2.0.1]: https://github.com/webpatser/ulid/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/webpatser/ulid/releases/tag/v2.0.0
