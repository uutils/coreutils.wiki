This page contains project ideas for the Google Summer of Code for uutils. Feel free to suggest project ideas of your own.

[Guidelines for the project list](https://google.github.io/gsocguides/mentor/defining-a-project-ideas-list)

## Implement `stty`
The `stty` utility is currently not implemented, but should be included.

- Difficulty: TBD
- Size: TBD
- Mentors: TBD
- Required skills:
  - Rust
  - Basic knowledge about the terminal

## Localization
Support for localization for formatting, quoting & sorting in various utilities, like `date`, `ls` and `sort`.

- Difficulty: TBD
- Size: TBD
- Mentors: TBD
- Required skills:
  - Rust

## Better GNU test reports
Better integration with the GNU tests, because they usually test many cases in one sh file and I would like to have more detailed feedback on how many tests inside a file are passing.

- Difficulty: TBD
- Size: TBD
- Mentors: TBD
- Required skills:
  - Rust
  - Bash
  - (preferably) CI/CD

## A multicall binary and core library for `findutils`
`findutils` currently exists of a few unconnected binaries. It would be nice to have a multicall binary (like `coreutils`) and a library of shared functions (like `uucore`).

- Difficulty: TBD
- Size: TBD
- Mentors: TBD
- Required skills:
  - Rust

## Manpages
We would like to generate nice manpages with the same information as the user documentation. These should be generated automatically and formatted nicely.

- Difficulty: TBD
- Size: TBD
- Mentors: TBD
- Required skills:
  - Rust

## Refactoring `factor`
`factor` is currently significantly slower than GNU `factor` and only supports numbers up to 2^64-1. See [issue 1559](https://github.com/uutils/coreutils/issues/1559) and [issue 1456](https://github.com/uutils/coreutils/issues/1456) for more information.

- Difficulty: hard
- Size: TBD
- Mentors: TBD
- Required skills:
  - Rust
  - Optimization techniques
  - (preferably) mathematics

## Pure Rust `stdbuf`
The `stdbuf` utility currently contains C++ code, which is compiled at build time and injected into the command that is being executed at runtime. Ideally, this code would be written in Rust as well, so that we don't need the additional dependencies to compile C++.

- Difficulty: TBD
- Size: TBD
- Mentors: TBD
- Required skills:
  - Rust
  - C++