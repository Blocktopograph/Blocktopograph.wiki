### Prerequisite
- Termux (for best)
- Rust
  - `apt install rust`
- Proot (for permission issues)
  - `apt install proot && proot -0 bash`

### Start
*In proot bash*
```sh
cd blocktopograph
RUSTFLAGS="-C target-cpu=native" cargo build --release
```

After that `libblocktopograph.so` file will shown in `./target/release` folder