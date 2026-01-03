# pluma-plugin-trait

A Rust trait defining the plugin interface for [PluMA](https://github.com/FIUBioRG/PluMA) (Plugin-based Microbiome Analysis).

## Overview

This crate provides the `PluMAPlugin` trait that defines a standard interface for creating plugins compatible with the PluMA framework. PluMA is a lightweight, flexible, and highly scalable pipeline for analyzing microbiome data.

## Usage

Add this to your `Cargo.toml`:

```toml
[dependencies]
pluma-plugin-trait = "1.1"
```

Then implement the trait for your plugin:

```rust
use pluma_plugin_trait::PluMAPlugin;

struct MyPlugin {
    // your plugin state
}

impl PluMAPlugin for MyPlugin {
    fn input(&mut self, filepath: String) -> Result<(), Box<dyn std::error::Error>> {
        // Read input data from filepath
        Ok(())
    }

    fn run(&mut self) -> Result<(), Box<dyn std::error::Error>> {
        // Execute your algorithm
        Ok(())
    }

    fn output(&mut self, filepath: String) -> Result<(), Box<dyn std::error::Error>> {
        // Write results to filepath
        Ok(())
    }
}
```

## The PluMAPlugin Trait

```rust
pub trait PluMAPlugin {
    fn input(&mut self, filepath: String) -> Result<(), Box<dyn std::error::Error>>;
    fn run(&mut self) -> Result<(), Box<dyn std::error::Error>>;
    fn output(&mut self, filepath: String) -> Result<(), Box<dyn std::error::Error>>;
}
```

### Methods

- **`input`**: Read and parse input data from the specified file path
- **`run`**: Execute the plugin's main algorithm or computation
- **`output`**: Write results to the specified file path

## License

MIT License - see [LICENSE.md](LICENSE.md) for details.

## Author

Joseph R. Quinn
