# SOLID Smell Prompts

Use these prompts to investigate concrete maintenance costs in the current changes or requirements. Cite the affected code and the consequence. Skip proposals for hypothetical variants and prefer the smallest change that addresses the present issue.

## SRP (Single Responsibility)

- File owns unrelated concerns (e.g., HTTP + DB + domain rules in one file)
- Large class/module with low cohesion or multiple reasons to change
- Functions that orchestrate many unrelated steps
- God objects that know too much about the system
- **Ask**: "What is the single reason this module would change?"

## OCP (Open/Closed)

- Behavior required by the current change must be updated in several branches, creating a concrete risk of inconsistent results.
- Existing variants share rules that repeatedly drift when changed separately.
- **Ask**: "Which current change becomes harder or riskier, and would a small local change solve it?"

## LSP (Liskov Substitution)

- Subclass checks for concrete type or throws for base method
- Overridden methods weaken preconditions or strengthen postconditions
- Subclass ignores or no-ops parent behavior
- **Ask**: "Can I substitute any subclass without the caller knowing?"

## ISP (Interface Segregation)

- Interfaces with many methods, most unused by implementers
- Callers depend on broad interfaces for narrow needs
- Empty/stub implementations of interface methods
- **Ask**: "Do all implementers use all methods?"

## DIP (Dependency Inversion)

- A direct dependency on I/O, storage, or networking prevents a test or behavior required now.
- An import chain couples shared business rules to infrastructure that must change for the current work.
- **Ask**: "What concrete change or verification is blocked by this dependency?"

---

## Common Code Smells (Beyond SOLID)

| Smell | Signs |
|-------|-------|
| **Hard-to-follow control flow** | Branches obscure a concrete ordering, state, or error-handling rule. Line count alone is insufficient. |
| **Feature envy** | Method uses more data from another class than its own |
| **Data clumps** | Same group of parameters passed together repeatedly |
| **Primitive obsession** | Using strings/numbers instead of domain types |
| **Shotgun surgery** | One change requires edits across many files |
| **Divergent change** | One file changes for many unrelated reasons |
| **Dead code** | Unreachable or never-called code |
| **Speculative generality** | Abstractions for hypothetical future needs |
| **Magic numbers/strings** | Hardcoded values without named constants |

---

## Refactor Heuristics

1. **Split by responsibility, not by size** - A small file can still violate SRP
2. **Introduce abstraction only when needed** - Show which current requirement or recurring maintenance problem it solves. Keep the direct implementation when it already serves that need.
3. **Keep refactors incremental** - Isolate behavior before moving
4. **Preserve behavior first** - Add tests before restructuring
5. **Name things by intent** - If naming is hard, the abstraction might be wrong
6. **Prefer composition over inheritance** - Inheritance creates tight coupling
7. **Use types for meaningful invariants** - Consider a type change when callers can currently create an invalid state with a concrete consequence and the change would simplify enforcement.
