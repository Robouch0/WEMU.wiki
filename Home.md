# WEMU Developer Wiki

WEMU is a work-in-progress Wii U emulator written in C++. This wiki contains the technical documentation for contributors.

---

## Getting started

| Page | Description |
|---|---|
| [Dev Environment Setup](Dev-Environment-Setup) | Dependencies, build instructions (core / gui / vulkan), CLion setup, clang-format & clang-tidy |
| [Architecture Overview](Architecture-Overview) | Repository layout, sub-project roles, current and planned data flows |

## Internals

| Page | Description |
|---|---|
| [ELF/RPX Loader Internals](ELF-RPX-Loader-Internals) | How the binary loader works, `BeDecoder`, the `Binary` struct, compressed sections (`SHF_DEFLATED`), RPX extension |
| [Adding a PowerPC Instruction](Adding-a-PowerPC-Instruction) | Full walkthrough: ISA lookup → X-macro table → implementation → CMake → unit test |
| [Writing Unit Tests](Writing-Unit-Tests) | Test fixture, `EncodedInstruction` construction, naming conventions, coverage report |

---

> Source of truth: [`docs/contributing/`](https://github.com/Robouch0/WEMU/tree/dev/docs/contributing) in the main repository.
