This page covers the command line semantics of the various warning options, as well as the details of each specific warning.

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Warning Options](#warning-options)
      - [`-Wsome-warning`](#-wsome-warning)
      - [`-Wno-some-warning`](#-wno-some-warning)
      - [`-Wall`](#-wall)
      - [`-Wnone`](#-wnone)
      - [`-Werror`](#-werror)
      - [`-Werror=some-warning`](#-werrorsome-warning)
      - [`-Wno-error=some-warning`](#-wno-errorsome-warning)
- [Warning Option Semantics](#warning-option-semantics)
  - [Warning Command Line Precedence](#warning-command-line-precedence)
- [Specific Warnings](#specific-warnings)

# Warning Options

#### `-Wsome-warning`
Enable the warning `some-warning` (see below for a full list of warnings).

#### `-Wno-some-warning`
Disable the warning `some-warning` (see below for a full list of warnings).

#### `-Wall`
Enable all warnings.

#### `-Wnone`
Disable all warnings.

#### `-Werror`
Set all enabled warnings to generate errors instead.

#### `-Werror=some-warning`
Enable warning `some-warning`, and set it to generate an error.

#### `-Wno-error=some-warning`
Downgrade warning `some-warning` from an error to a regular warning. If `some-warning` is already at the warning level, or `some-warning` is not enabled, this will no op.

# Warning Option Semantics
By default, Porytiles disables all warnings, since input assets that generate warnings upon compilation will technically still compile to a valid tileset. However, I recommend that you enable warnings to catch silly mistakes or usage misundertandings. The best setting is to just enable `-Wall` and be done with it. However, you can enable or disable particular warnings with `-Wsome-warning`, where `some-warning` is the name of some warning listed in the next section.

## Warning Command Line Precedence
Warning options on the command line follow some simple precedence rules. Higher priority options always take precedence over lower priority options. The option priority is as follows, from highest to lowest:

1. `-Wnone`
   1. This option will supersede any other supplied warning option. If `-Wnone` is suppled anywhere on the command-line, all warnings will be disabled regardless of any other supplied warning options.
2. `-Werror` / `-Werror=some-warning`
   1. The next highest priority is `-Werror` and family. This means that specifying both `-Wsome-warning` and `-Werror=some-warning` on the same command line will always result in `some-warning` generating an error, no matter which order these two options were supplied.
3. `-Wsome-warning`
   1. `-Wsome-warning` takes priority only over `-Wall`. This is useful because you may want to enable all warnings, and then specifically disable a particular warning like: `-Wall -Wno-some-warning` or `-Wno-some-warning -Wall`
4. `-Wall`
   1. `-Wall` takes the lowest priority of all options. Specific warning or warning-as-error requests will always override the general `-Wall` settings.

Warning options at the same level of precedence are evaluated in left-to-right order. For example, the following commandline would result in `some-warning` being enabled: `-Wsome-warning -Wno-some-warning -Wsome-warning`, since `-Wsome-warning` is the right-most option related to `some-warning`.

# Specific Warnings


