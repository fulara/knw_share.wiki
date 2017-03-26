# Rust
Rust is a systems programming language that runs blazingly fast, prevents segfaults, and guarantees thread safety. 

* zero-cost abstractions
* move semantics
* guaranteed memory safety
* threads without data races
* trait-based generics
* pattern matching
* type inference
* minimal runtime
* efficient C bindings

Mention: no gc, RAII based - 'Drop'. 

## Docs:
* [crates.io](https://crates.io/)
* [rust book](https://doc.rust-lang.org/book/). fyi: [book renderer](https://github.com/azerupi/mdBook) is written in rust. 
## Setup.
### Downloading installation:
Download [rustup](https://www.rustup.rs/).  
install rust docs for idea: `rustup component add rust-docs`  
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
### Rust type system.
* [Structs](https://doc.rust-lang.org/book/structs.html)
* [Enums](https://doc.rust-lang.org/book/enums.html) - mention errors
* [Generics](https://doc.rust-lang.org/book/generics.html) - mention monomorfization
* [Traits](https://doc.rust-lang.org/book/traits.html)
* [Casting](https://doc.rust-lang.org/book/casting-between-types.html) Mention that Rust does not like implicit conversion.
### Rust access management within project.
File means module.  
either private or pub. pub can be accessed by outside world. private can be accessed by this module and descendants.
Single project compiles into single .o file in a nutshell.  
### Review error handling propagation.
Review project on this repo, rust_err.
### Borrow checker.
* Review project on this repo borrowck_2_strings.
* Rust allows Either 1mut ref or multiple immutable refs.
### rust csv.
* Review project on this repo rust_csv
### testing
* review test projects. mention possibility of filtering, show in ide.
### slices.
* Improvise.  

## topic to talk about: 
map, String how is it solved in c++ and how in Rust. querying by "abc" but map have String.