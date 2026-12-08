# Aussieplusplus Flag

## Overview

A UTS Cybersecurity Society CTF challenge involving Aussie++.

**Features:**

- Interpret Aussie++ programs from the command line.
- Run right-side-up and upside-down flag examples.

Aussie++ Flag lets you run two playful programs that draw the Australian flag with the interpreter.

The [Aussie++ project on Kai's Portfolio](https://kaimacann.netlify.app/) links to this repository. Its live playground is currently hosted separately at [aussieplusplus.vercel.app](https://aussieplusplus.vercel.app/).

## Get started

Install Rust and Cargo. From the repository root, run either example:

```sh
cargo run --bin aussie_plus_plus -- samples/flag-right-side-up.aussie
cargo run --bin aussie_plus_plus -- --upside-down samples/flag.aussie
```

The interpreter prints a celebratory message after a sample executes. This repository has no local web-server script; the interpreter runs from the command line.

## Validation

| Command                                     | Purpose                                             |
| ------------------------------------------- | --------------------------------------------------- |
| `pnpm run hygiene:check`                    | Run the configured Terra Hygiene checks             |
| `cargo fmt -- --check`                      | Check Rust formatting                               |
| `cargo clippy --all-targets -- -D warnings` | Run Rust lints                                      |
| `cargo test`                                | Run Rust unit tests                                 |
| `pnpm run test`                             | Run the project test suite and both sample programs |
| `pnpm run build`                            | Build the interpreter and generated documentation   |

Install Node.js and pnpm 10.30.3 before running the pnpm commands. Terra Hygiene runs the configured Rust formatting, Clippy, and `cargo check` commands from `quality.json`.

## Structure

`src/` contains the Rust interpreter. `samples/` contains the runnable flag examples. `tests/todo.md` tracks open test ideas. `config/` contains formatting and quality configuration.

## References

- [Rust crate manifest](Cargo.toml)
- [Flag source](samples/flag.aussie)
- [Right-side-up example](samples/flag-right-side-up.aussie)
- [License and private-use rights](LICENSE)
- [Repository quality workflow](.github/workflows/repository-check.yml)

The sample output includes profanity.

## Contributing

Keep example changes runnable with the interpreter. Open pull requests against `development`, review the repository-check workflow, and keep unrelated changes out of the pull request.
