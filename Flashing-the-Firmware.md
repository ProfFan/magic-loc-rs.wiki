If you have the `Magic-Loc-S3` board, just connect the USB-C cable and type:
```rust
DEFMT_LOG="info" cargo run --release
```

`info` here is the verbosity of [defmt](https://defmt.ferrous-systems.com) logging. `defmt` is a high-performance logging system that avoids raw strings to save serial bandwidth.

Note you have to configure the board at least once. See wiki.