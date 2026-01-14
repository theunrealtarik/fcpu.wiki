## Expression vs Statement

### Expressions

- Are **transient computations**.
- Operate in terms of `OperandLocation`:
  - `OperandLocation::REG` → value stored in a CPU register.
  - `OperandLocation::STK` → value stored on the stack.
  - `OperandLocation::IMM` → immediate literal (temporary, ephemeral).
- Elements that are of type `OperandLocation::IMM` are lowered and evaluated.
- Never commit `IMM` to the symbol table.

For example:
```rs
let x = 5 + 1;
// IMM(5) + IMM(1) = IMM(6)
// MOV R IMM(6)
```

### Statements

- Anchor values to actual **storage locations**.
- Operate in terms of `VariableLocation`:
  - `VariableLocation::REG` → variable stored in a register.
  - `VariableLocation::STK` → variable stored on the stack.
- Convert `OperandLocation` from expressions into storage locations.
- Assignments (`Assign`) and declarations (`Let`) handle `OperandLocation::IMM` by allocating a temporary register.

## Variable Design

- `Variable` struct only tracks **where the variable lives**, never ~~literal values~~.
- `OperandLocation::IMM` is **never part of a variable's location**.
- Symbol table maps identifiers → `VariableLocation`.
- Helper conversion from `VariableLocation` → `OperandLocation` for codegen is allowed.

## Operand

- `OperandLocation` is the **playground for expressions**.
- Can contain `OperandLocation::IMM` because expressions can be literals.
- Expressions return `OperandLocation` to allow flexible lowering.
- Statements decide how to handle operands and move them into storage.

## Code Generation Philosophy

- Codegen works with **operand locations** first.
- When lowering expressions, handle `OperandLocation::IMM` by allocating temporary registers as needed.
- After evaluation, move results into variable storage (`VariableLocation`).
- Free temporary registers immediately after use.

## Semantic Rules

- `OperandLocation::IMM` is ephemeral and never persisted in the symbol table.
- Variables only point to real locations (`VariableLocation::REG` or `VariableLocation::STK`).
- Expressions are composable; statements give them meaning by anchoring them to storage.
- All lowering and register allocation respects the distinction between **transient operand** and **persistent storage**.

## Naming Conventions

- `OperandLocation` → used in expressions and codegen, may include `IMM`.
- `VariableLocation` → used in symbol table for persistent storage, excludes `IMM`.
- This separation prevents bugs and enforces clarity in the compiler design.

