# Windows-spawn

Windows process creation with explicit handle ownership, Jobs, and pseudoconsoles.

## Installation

```sh
cargo add windows-spawn
```

## Usage

```rust
use windows_spawn::Command;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let output = Command::new("cmd.exe")
        .args(["/D", "/C", "echo hello"])
        .output()?;
    assert!(output.status.success());
    Ok(())
}
```

## Documentation

[Read the documentation](docs/README.md).

## Contact

Report bugs and request features in [GitHub Issues](https://github.com/34dipity/windows-spawn/issues).
For general questions, private inquiries, or questions about more than one project, email [hi@yasunobu.dev](mailto:hi@yasunobu.dev).
Follow the [security policy](https://github.com/34dipity/windows-spawn/blob/main/SECURITY.md) to report a vulnerability.

## License

Licensed under either of the [Apache License, Version 2.0](LICENSE-APACHE) or the [Massachusetts Institute of Technology (MIT) license](LICENSE-MIT), at your option.
You license each contribution you submit under the same two licenses, without other terms, unless you state otherwise.
