# Antigravity C++ LSP Agent

An autonomous, self-correcting agentic C++ compilation and verification pipeline built on modern AI standards. This project implements a local workspace loop that writes C++ code, attempts compilation with `g++ -std=c++20`, automatically extracts compilation error logs, and runs a self-correction loop to patch and fix code until it compiles and runs flawlessly.

## Core Features
- **Autonomous Self-Correction Loop**: Integrates with the Gemini Pro SDK (`gemini-1.5-flash`) to parse standard library containers, smart pointers (`std::unique_ptr`), and concepts.
- **LSP Daemon Integration**: Provides a structured JSON-RPC wrapper in `cpp_agent_service.py` to seamlessly service editor auto-completions, diagnostic lookups, and on-the-fly fixes for editors like VS Code, Neovim, and Vim.
- **C++20 & C++23 Readiness**: Structured around core modern templates (`Numeric`, `Incrementable` constraints) and clean RAII resource wrappers.

## Getting Started
1. Run the local service hook daemon:
   ```bash
   python cpp_agent_service.py
   ```
2. Configure your editor's LSP client to pipe files to the daemon stdin/stdout stream.
