# Compiler Philosophy and Design Notes

This document explains the guiding principles of the compiler, including the distinction between expressions and statements, operand vs variable locations, and code generation philosophy.

---

## 1. Expression vs Statement

### Expressions

- Are **transient computations**.
- Operate in terms of [`OperandLocation`](./src/lib/backend/mem.rs#L199):
  - [`OperandLocation::REG`](./src/lib/backend/mem.rs#L199) → value stored in a CPU register.
  - [`OperandLocation::STK`](./src/lib/backend/mem.rs#L199) → value stored on the stack.
  - [`OperandLocation::IMM`](./src/lib/backend/mem.rs#L199) → immediate literal (temporary, ephemeral).
- Can be combined, lowered, and evaluated.
- Never commit `IMM` to the symbol table.

### Statements

- Anchor values to actual **storage locations**.
- Operate in terms of [`VariableLocation`](./src/lib/backend/mem.rs#L184):
  - [`VariableLocation::REG`](./src/lib/backend/mem.rs#L184) → variable stored in a register.
  - [`VariableLocation::STK`](./src/lib/backend/mem.rs#L184) → variable stored on the stack.
- Convert [`OperandLocation`](./src/lib/backend/mem.rs#L199) from expressions into storage locations.
- Assignments (`Assign`) and declarations (`Let`) handle [`OperandLocation::IMM`](./src/lib/backend/mem.rs#L199) by allocating a temporary register.

---

## 2. Variable Design

- [`Variable`](./src/lib/backend/mem.rs) struct only tracks **where the variable lives**, never literal values.
- [`OperandLocation::IMM`](./src/lib/backend/mem.rs#L199) is **never part of a variable's location**.
- Symbol table maps identifiers → [`VariableLocation`](./src/lib/backend/mem.rs#L184).
- Helper conversion from [`VariableLocation`](./src/lib/backend/mem.rs#L184) → [`OperandLocation`](./src/lib/backend/mem.rs#L199) for codegen is allowed.

---

## 3. Operand Philosophy

- [`OperandLocation`](./src/lib/backend/mem.rs#L199) is the **playground for expressions**.
- Can contain [`OperandLocation::IMM`](./src/lib/backend/mem.rs#L199) because expressions can be literals.
- Expressions return [`OperandLocation`](./src/lib/backend/mem.rs#L199) to allow flexible lowering.
- Statements decide how to handle operands and move them into storage.

---

## 4. Code Generation Philosophy

- Codegen works with **operand locations** first.
- When lowering expressions, handle [`OperandLocation::IMM`](./src/lib/backend/mem.rs#L199) by allocating temporary registers as needed.
- After evaluation, move results into variable storage ([`VariableLocation`](./src/lib/backend/mem.rs#L184)).
- Free temporary registers immediately after use.

---

## 5. Semantic Rules

- [`OperandLocation::IMM`](./src/lib/backend/mem.rs#L199) is ephemeral and never persisted in the symbol table.
- Variables only point to real locations ([`VariableLocation::REG`](./src/lib/backend/mem.rs#L184) or [`VariableLocation::STK`](./src/lib/backend/mem.rs#L184)).
- Expressions are composable; statements give them meaning by anchoring them to storage.
- All lowering and register allocation respects the distinction between **transient operand** and **persistent storage**.

---

## 6. Naming Conventions

- [`OperandLocation`](./src/lib/backend/mem.rs#L199) → used in expressions and codegen, may include `IMM`.
- [`VariableLocation`](./src/lib/backend/mem.rs#L184) → used in symbol table for persistent storage, excludes `IMM`.
- This separation prevents bugs and enforces clarity in the compiler design.

---

## 7. Summary

- **Expressions** = playground, may include [`OperandLocation::IMM`](./src/lib/backend/mem.rs#L199).
- **Statements** = storage anchor, never `IMM`.
- **Variables** = symbolic reference to storage, clean separation from temporary computations.
- **Codegen** = works with operands first, converts to storage as needed, frees temps immediately.
- Philosophy encourages **clarity, safety, and proper register management**.
