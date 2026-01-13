# Copilot Instructions for rust-learning

This is a Rust learning project. The codebase is structured to develop Rust skills through practical examples and mini-projects.

## Project Purpose
A personal learning repository for mastering Rust fundamentals, intermediate concepts, and best practices. Code emphasizes clarity and educational value over production optimization.

## Code Organization
- **Standalone modules**: Each directory under root typically contains a self-contained learning exercise or mini-project
- **Cargo workspace**: Use `Cargo.toml` at the root to manage multiple binary/library targets
- **Examples**: Place runnable examples in `examples/` directories within projects

## Rust-Specific Conventions

### Error Handling
- Prefer `Result<T, E>` for fallible operations over panics
- Use `?` operator to propagate errors rather than `.unwrap()` in library code
- Reserve panics for precondition violations and test assertions only

### Type System Best Practices
- Leverage Rust's type system: use type aliases and newtypes for semantic clarity
- Use generics with trait bounds rather than `dyn Trait` for compile-time polymorphism
- Pattern match exhaustively; let compiler catch missing cases

### Naming & Style
- Follow standard Rust naming: `snake_case` for functions/variables, `CamelCase` for types
- Use meaningful names over generic ones (e.g., `parse_config()` not `process()`)
- Document public APIs with doc comments; use `///` for public items, `//!` for module-level

## Testing Patterns
- Write unit tests inline with `#[cfg(test)]` modules at the bottom of each file
- Place integration tests in `tests/` directory at crate root
- Run tests: `cargo test`, with specific filters: `cargo test test_name`

## Build & Run Commands
- **Build**: `cargo build`
- **Run**: `cargo run` (for binaries) or `cargo run --bin <name>` for multi-binary workspaces
- **Test**: `cargo test`
- **Check**: `cargo check` (fast syntax/borrow checker pass without codegen)
- **Format**: `cargo fmt` (auto-format code to Rust style guidelines)
- **Lint**: `cargo clippy` (catch common mistakes and style issues)

## Documentation Standards
- Add doc tests with `///` comments for examples that compile and run
- Use `cargo doc --open` to view generated documentation
- Include module-level documentation explaining purpose and usage

## Common Pitfalls to Avoid
- Don't over-use `clone()` to avoid borrow checker; refactor to proper ownership
- Avoid string concatenation in loops; use `String::from_iter()` or `write!` macro
- Don't suppress clippy warnings; fix the underlying issue or document the exception

## Iteration Strategy for New Code
1. Write the function signature first
2. Implement core logic with type-driven development
3. Add tests before worrying about optimization
4. Run `cargo clippy` and `cargo fmt` to clean up
5. Document public interfaces with examples
