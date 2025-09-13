# `ili9488-rs`

[![Crates.io](https://img.shields.io/crates/d/ili9488-rs.svg)](https://crates.io/crates/ili9488-rs)
[![Crates.io](https://img.shields.io/crates/v/ili9488-rs.svg)](https://crates.io/crates/ili9488-rs)
[![Released API docs](https://docs.rs/ili9488-rs/badge.svg)](https://docs.rs/ili9488-rs)

<p align="center">
  <img width="460" height="300" src="https://github.com/user-attachments/assets/83c926e7-390c-43b6-a6a6-9a0e3363a499">
</p>

> A platform agnostic driver to interface with the ILI9488 TFT
> LCD display

> This is a fork of [ili9431-rs](https://github.com/yuri91/ili9341-rs) that was coverted to an ILI9488 driver

> For an alternative ILI9488 driver, checkout [mipidsi](https://github.com/almindor/mipidsi)  

## What works

- Putting pixels on the screen
- Change the screen orientation
- Hardware scrolling
- Rendering images
- Compatible with [embedded-graphics](https://docs.rs/embedded-graphics)

## TODO

- [ ] Add Rgb111 for embedded-graphics
- [ ] Add touchscreen example
- [ ] ???

## Examples

Run examples using
```bash
cargo run --example <example name>  --release

# example:
cargo run --example hello_world  --release
```

Examples are configured for an STM32L432KC.

See the [Display Data Format](https://www.displayfuture.com/Display/datasheet/controller/ILI9488.pdf#page=119) section of the ILI9488's datasheet for allowed pixel formats.

## Setup

> [!TIP]
> For Windows, using [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) and [USBIPD-WIN](https://learn.microsoft.com/en-us/windows/wsl/connect-usb) is recommended for a smoother setup experience. If using WSL, follow the Linux instructions for installations.

1. Install the Rust Toolchain, https://docs.rust-embedded.org/book/intro/install.html
> [!NOTE]
>  The examples are configured for an STM32L432KC, so use
> ```bash
> rustup target add thumbv7em-none-eabihf
> ```

2. Install the debugger, the project is setup to use [probe-rs](https://probe.rs/docs/getting-started/installation/) 

3. You might need to adjust `.cargo/config.toml`, `Cargo.toml` and possibly update pin numbers or peripherals to match the specific MCU or board you are using if it is not an STM32L432KC.

   * [ ] Update `.cargo/config.toml` with the correct probe-rs command to use your specific MCU. For example for L4R5ZI-P it should be `probe-rs run --chip STM32L4R5ZITxP`. (use `probe-rs chip list` to find your chip)
   * [ ] Update Cargo.toml to have the correct `embassy-stm32` feature. For example for L4R5ZI-P it should be `stm32l4r5zi`. Look in the `Cargo.toml` file of the `embassy-stm32` project to find the correct feature flag for your chip.
   * [ ] If your board has a special clock or power configuration, make sure that it is set up appropriately.
   * [ ] If your board has different pin mapping, update any pin numbers or peripherals in the given example code to match your schematic

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  http://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the
work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any
additional terms or conditions.

### Resources

> ILI9488 Datasheet: https://www.hpinfotech.ro/ILI9488.pdf

> Lcd Wiki: https://www.lcdwiki.com/3.5inch_SPI_Module_ILI9488_SKU:MSP3520

### Credits

This crate is a fork of https://github.com/yuri91/ili9341-rs.

Bodmer's [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI/blob/master/TFT_Drivers/ILI9488_Init.h) library for the ILI9488's initialization sequence.

Nyan Cat animation frames: https://github.com/iliana/html5nyancat/tree/master
