# Hi, I'm Louis

I'm studying Computational Biology and Bioinformatics at ETH Zurich, and along the way I developed a particular interest in low-level systems programming. I love understanding how systems work all the way down to the smallest primitives, and I apply this curiosity in projects like OS kernels, compilers and concurrency primitives.

Currently I'm working on [modos](https://github.com/lmeller-git/modos), a modular kernel aiming to support multiple targets and personalities.

## Cool projects I've built or am building

**OS and systems**
- [tinyOS](https://github.com/lmeller-git/tinyOS): preemptive x86-64 kernel in Rust with its own userland ([shell and terminal emulator](https://github.com/lmeller-git/tinyterm), [utilities](https://github.com/lmeller-git/tinyosprograms) and [standard library](https://github.com/lmeller-git/libtinyos))

**Concurrency**
- [nblf-queue](https://github.com/lmeller-git/nblf-queue): lock-free MPMC queue, on par with crossbeam's `ArrayQueue` in SPSC/MPSC workloads
- [mpmc-resize](https://github.com/lmeller-git/mpmc-resize): makes bounded lock-free collections resizable, with derived relaxation bounds
- [kasino](https://github.com/lmeller-git/kasino): framework for sharded lock-free queues
- [shardedRwLock](https://github.com/lmeller-git/shardedRwLock): sharded read-write lock built on kasino
- [lf-slots](https://github.com/lmeller-git/lf-slots): lock-free indexpools
- [echeneis](https://github.com/lmeller-git/echeneis): experimental model checker for obstruction free code

**Compilers and tools**
- [mini_compiler](https://github.com/lmeller-git/mini_compiler): compiler for a small language to x86-64, with an [LSP server](https://github.com/lmeller-git/mini_compiler_lsp) and [Tree-sitter grammar](https://github.com/lmeller-git/mini_compiler_treesitter)
- [ast-sqlite-fuzzer](https://github.com/lmeller-git/ast-sqlite-fuzzer): structure-aware SQL fuzzer for SQLite

**Other**
- [Ramis](https://github.com/lmeller-git/Ramis): concurrent tree search with Python bindings

**Open Source**
- [rust-clippy PR #17189](https://github.com/rust-lang/rust-clippy/pull/17189): `disallowed_modules` lint *(under review)*

<!--
**lmeller-git/lmeller-git** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
