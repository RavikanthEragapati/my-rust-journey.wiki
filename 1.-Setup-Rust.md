
# Follow the installations steps

https://doc.rust-lang.org/book/ch01-01-installation.html#installing-rustup-on-linux-or-macos


## Mac Installation command
``` cmd
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh 
```

This command will install **cargo** (package manager like gradle/maven), **rustc** (compiler), **rustup** (versions manager of Rust lang) CLIs.

## Output: 
```cmd
info: downloading installer
warn: it looks like you have an existing rustup settings file at:
warn: /Users/ravieragapati/.rustup/settings.toml

Welcome to Rust!

This will download and install the official compiler for the Rust
programming language, and its package manager, Cargo.

Rustup metadata and toolchains will be installed into the Rustup
home directory, located at:

  /Users/ravieragapati/.rustup

This can be modified with the RUSTUP_HOME environment variable.

The Cargo home directory is located at:

  /Users/ravieragapati/.cargo

This can be modified with the CARGO_HOME environment variable.

The cargo, rustc, rustup and other commands will be added to
Cargo's bin directory, located at:

  /Users/ravieragapati/.cargo/bin

This path will then be added to your PATH environment variable by
modifying the profile files located at:

  /Users/ravieragapati/.profile
  /Users/ravieragapati/.zshenv
  /Users/ravieragapati/.tcshrc

You can uninstall at any time with rustup self uninstall and
these changes will be reverted.

Current installation options:


    default host tuple: aarch64-apple-darwin
     default toolchain: stable (default)
               profile: default
  modify PATH variable: yes

1) Proceed with standard installation (default - just press enter)
2) Customize installation
3) Cancel installation
>

info: profile set to default
info: default host tuple is aarch64-apple-darwin
warn: Updating existing toolchain, profile choice will be ignored
info: syncing channel updates for stable-aarch64-apple-darwin
info: latest update on 2026-09-03 for version 1.98.1 (48a229cea 2026-09-01)
info: removing previous version of component cargo
info: removing previous version of component clippy
info: removing previous version of component rust-docs
info: removing previous version of component rust-std
info: removing previous version of component rustc
info: removing previous version of component rustfmt
info: downloading 6 components
        cargo installed                        8.49 MiB                                                                        clippy installed                        2.78 MiB                                                                     rust-docs installed                       23.01 MiB                                                                      rust-std installed                       28.38 MiB                                                                         rustc installed                       46.68 MiB                                                                       rustfmt installed                        1.43 MiB                                                                 info: default toolchain set to stable-aarch64-apple-darwin

  stable-aarch64-apple-darwin updated - rustc 1.98.1 (48a229cea 2026-09-01) (from rustc 1.92.0 (ded5c06cf 2025-12-08))


Rust is installed now. Great!

To get started you may need to restart your current shell.
This would reload your PATH environment variable to include
Cargo's bin directory ($HOME/.cargo/bin).

To configure your current shell, you need to source the
corresponding env file under $HOME/.cargo.

Consider running the right command for your shell (note the leading DOT):
. "$HOME/.cargo/env"           # For sh/ash/dash/pdksh/zsh
source "$HOME/.cargo/env.tcsh" # For tcsh
```
