[![Build Status](https://github.com/pqrs-org/cpp-osx-system_preferences/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-system_preferences/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-system_preferences/blob/main/LICENSE.md)

# cpp-osx-system_preferences

A utility for `CFPreferences`.

## Requirements

cpp-osx-system_preferences depends the following classes.

- [pqrs::cf::array](https://github.com/pqrs-org/cpp-cf-array)
- [pqrs::cf::number](https://github.com/pqrs-org/cpp-cf-number)
- [pqrs::cf::string](https://github.com/pqrs-org/cpp-cf-string)
- [pqrs::hash](https://github.com/pqrs-org/cpp-hash)
- [pqrs::hid](https://github.com/pqrs-org/cpp-hid)
- [pqrs::osx::iokit_types](https://github.com/pqrs-org/cpp-osx-iokit_types)
- [pqrs::osx::kern_return](https://github.com/pqrs-org/cpp-osx-kern_return)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
