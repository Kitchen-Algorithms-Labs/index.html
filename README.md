# index.html
Service-code-sandbox
# RULES.md - AraNet Architecture & Execution Contract

## 1. Runtime & Constraints
- Language: Pure Java 21+. No external build dependencies (Zero Maven/Gradle runtime libraries).
- Target: GraalVM Native Image compilation to a standalone, zero-dependency binary.
- Air-Gap Standard: No network sockets, external telemetry, or remote API calls. Runs fully offline.

## 2. Interface Contract
- Input: Raw text received exclusively via standard input (`stdin`) or explicit local file path argument.
- Output: Deterministic verification results emitted cleanly to standard output (`stdout`). Errors to `stderr`.
- Process Exit Codes: `0` for verified/accepted, `1` for rejected/invalid, `2` for syntax/operational error.

## 3. Core Engine Principles
- Deterministic Finite Automaton (DFA) state machines only. No probabilistic scoring or non-deterministic branching.
- Linear execution: Process input in single-pass linear scans ($O(N)$ runtime) using explicit memory buffers.
- Non-Goals: AraNet does not judge moral truth, generate subjective prose, or interpret vibe. It verifies structural and rule compliance.

## 4. Testing & "Done" Definition
- Every state machine must be accompanied by explicit fixture tests (valid inputs, invalid inputs, edge empty strings).
- Code is not "done" until it compiles cleanly with `javac` and passes local fixture assertions without warnings.
