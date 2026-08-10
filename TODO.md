# work notes

- [x] jj local git worktree skill (commit skill here)
- [ ] CI: unified script like `https://github.com/djmaxus/autodj/blob/develop/ci.sh`
  - [x] CI build profile (the fastest)
  - [x] cargo-audit -> cargo-deny (advisories); cargo-outdated pending
  - [x] cargo-fmt
  - [x] cargo check
  - [ ] cargo fix
  - [x] cargo clippy
  - [x] cargo (nex)test
  - [x] cargo doc (doc build test)
  - [ ] Workflow/Action for devenv with caching and return codes passing
  - [ ] commit lints (conventional)
  - [ ] other lints from StrataTrapper/matlab-repo-init
  - [ ] demo workflow
- [ ] Usage examples
- [x] License (rust/python compatible, maybe MIT, necessary attribution)
- [x] CLI
- [ ] main usage scenarios declared in devenv.nix
- [ ] README.md
- [ ] enable currently muted clippy lints
- [x] regression tests (with insta)
- [ ] profiling
- [ ] unit tests
- [x] integration tests (check invariants)
- [ ] profiling script
- [ ] PyO3 bindings
  - [ ] usage demo
- [x] MEX bindings
  - [x] usage demo
- [ ] Doc comments
- [ ] Nix flake
  - [ ] pure devenv shell
- [ ] Squash commit history into final

```rust
/* TODO: add
- [x] regression testing
- [x] benchmarking
- [x] profiling
- [x] test coverage
- [x] fuzz testing
- [x] lints
- [x] CI
- [x] CLI as a separate crate
- [x] full statictics run
- [ ] caching
- [ ] Python bindings
- [x] Matlab mex binding crates with args {csv,injection params, sampling params}
- [x] devenv
- [ ] logging
- [ ] orx paralleizm library
- [ ] Rust API guidelines
- [ ] GPU
- [ ] wasm target
- [ ] remove unwraps and expects
- [x] devenv tasks for automation
- [x] unify workspace dependencies
*/
//! TODO: include README.md as a library doc comment
```

## Commands

```sh
# Build

cargo insta test

# Run profiling with samply
cargo build --profile fuzz && samply record ./target/fuzz/co2block

# Code coverage
cargo llvm-cov
```
