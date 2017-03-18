# Rust
## Docs:
* [crates.io](https://crates.io/)
* [rust book](https://doc.rust-lang.org/book/). fyi: [book renderer](https://github.com/azerupi/mdBook) is written in rust. 
## Setup.
### Downloading installation:
Download [rustup](https://www.rustup.rs/).  
Download [intellij community](https://www.jetbrains.com/idea/download/download-thanks.html?code=IIC) 
Install plugin using `File -> Settings -> Plugins -> Rust`  
### Toying aroung with cargo.
Setup new project: `cargo new --bin hello_world`  
run using `cargo run`  
test using `cargo test`  
Cargo supports incremental build, using variable `CARGO_INCREMENTAL=1`  
Cargo supports conditional compilation. using `#[cfg[]]` e.g `#[cfg[test]]`  
Cargo easy dependency management.  
Rust by defaults builds everything statically.  
#### cargo dependency management
review project rust_deps on this repo.  
Cargo of course supports things as: yanking version, handles multiple different version in one project, etc.  
talk about Cargo.lock, depending on path deps, direct git deps. particular commit deps.


