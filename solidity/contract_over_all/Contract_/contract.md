# Solidity Contract Structure

In Solidity, all logic is written **inside a contract**. Think of a contract as the core building block of every smart contract application.

---

## Table of Contents

- [Basic Structure](#basic-structure)
- [What is a Contract?](#what-is-a-contract)
- [Contract Structure Diagram](#contract-structure-diagram)
- [Full Basic Example](#full-basic-example)
- [Line-by-Line Breakdown](#line-by-line-breakdown)

---

## Basic Structure

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;

contract MyContract {

}
```

---

## What is a Contract?

A Solidity `contract` is similar to a **class in JavaScript or Python**.

Inside a contract, you can:

| What                | Purpose                                    |
| ------------------- | ------------------------------------------ |
| **State Variables** | Store persistent data on the blockchain    |
| **Functions**       | Define the logic and behavior              |
| **Events**          | Emit logs that external apps can listen to |
| **Modifiers**       | Add reusable access control or conditions  |
| **Errors**          | Define custom error messages               |
| **Constructor**     | Run one-time setup logic at deployment     |

---

## Contract Structure Diagram

A well-organized Solidity contract typically follows this order:

```
// SPDX-License-Identifier
        ↓
// Pragma Version
        ↓
// Contract Declaration
        ↓
    State Variables
        ↓
    Constructor
        ↓
    Functions
        ↓
Events / Modifiers / Errors
```

> ✅ **Best practice:** Always follow this order to keep your contracts clean and readable.

---

## Full Basic Example

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;

contract MyContract {

    // state variable
    uint public number;

    // function
    function setNumber(uint _num) public {
        number = _num;
    }

}
```

---

## Line-by-Line Breakdown

```solidity
// SPDX-License-Identifier: MIT
```

Declares the license for this contract. `MIT` means anyone can freely use this code.

---

```solidity
pragma solidity ^0.8.18;
```

Tells the compiler to use Solidity version `0.8.18` or any compatible higher version.

---

```solidity
contract MyContract {
```

Declares a new contract named `MyContract`. Everything inside the `{ }` belongs to this contract.

---

```solidity
uint public number;
```

| Part     | Meaning                                              |
| -------- | ---------------------------------------------------- |
| `uint`   | Unsigned integer — a non-negative whole number       |
| `public` | Anyone can read this value from outside the contract |
| `number` | The name of the state variable                       |

This variable is stored **permanently on the blockchain** (in Storage).

---

```solidity
function setNumber(uint _num) public {
    number = _num;
}
```

| Part            | Meaning                                                |
| --------------- | ------------------------------------------------------ |
| `function`      | Keyword to declare a function                          |
| `setNumber`     | The function name                                      |
| `uint _num`     | A parameter — an unsigned integer passed by the caller |
| `public`        | This function can be called by anyone                  |
| `number = _num` | Assigns the passed value to the state variable         |

> 💡 By convention, function **parameters** are prefixed with `_` (e.g., `_num`) to distinguish them from state variables.

---

## Summary

| Component      | Role                                      |
| -------------- | ----------------------------------------- |
| `SPDX`         | License declaration                       |
| `pragma`       | Compiler version specification            |
| `contract`     | The container for all your logic and data |
| State variable | Persistent on-chain data                  |
| Function       | Logic that reads or modifies the state    |

---
