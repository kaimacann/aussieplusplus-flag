# Aussieplusplus Flag

## Overview

A UTS Cybersecurity Society CTF challenge involving Aussie++.

- **Features:**
  - Interpret Aussie++ programs from the command line.
  - Run right-side-up and upside-down flag examples.

The [Aussie++ project on Kai's Portfolio](https://kaimacann.netlify.app/) links to this repository. Its live playground is currently hosted separately at [aussieplusplus.vercel.app](https://aussieplusplus.vercel.app/).

## Configuration

### Installation

Install Rust and Cargo. From the repository root, run the right-side-up example:

```sh
cargo run --manifest-path aussieplusplus/Cargo.toml --bin aussie_plus_plus -- flag-right-side-up.aussie
```

Run the upside-down example with:

```sh
cargo run --manifest-path aussieplusplus/Cargo.toml --bin aussie_plus_plus -- --upside-down flag.aussie
```

The interpreter prints a celebratory message after a sample executes.

## Development

### Local servers

This repository has no local web-server script. The interpreter runs from the command line; its hosted playground is linked above.

From the repository root:

```sh
cargo fmt --manifest-path aussieplusplus/Cargo.toml
cargo test --manifest-path aussieplusplus/Cargo.toml
```

Install Node.js and pnpm 10.30.3, then install the pinned Terra Hygiene CLI and run its full Rust workflow:

```sh
pnpm install
pnpm run hygiene:check
```

Hygiene 2.2.0 has no built-in Rust profile, so `quality.json` leaves JavaScript and TypeScript extensions empty and runs Rust formatting, Clippy, and `cargo check` directly. Build and functional tests remain separate.

### Contributing

Keep example changes runnable with the interpreter.

## Repo

### Structure

`aussieplusplus/` contains the Rust crate and interpreter binary. `flag.aussie` and `flag-right-side-up.aussie` are runnable source examples.

- [Right-side-up source](flag-right-side-up.aussie)

## License

No license file is present. Get permission from the repository owner before reusing or redistributing the source.
