# Solidity Basics — SPDX, Pragma & Contract Structure

At the very beginning of a Solidity smart contract, you'll typically see 3 important things:

1. **SPDX License Identifier**
2. **pragma**
3. **Contract Structure**

Let's understand what each one is and why it's needed — from the ground up.

---

## Table of Contents

- [1. SPDX License Identifier](#1-spdx-license-identifier)
- [2. pragma](#2-pragma)
- [3. Contract Structure](#3-contract-structure)

---

## 1. SPDX License Identifier

At the very top of a Solidity file, you'll usually see:

```solidity
// SPDX-License-Identifier: MIT
```

This line declares **which license** this code is published under.

### Why is it needed?

When you make a smart contract public (on GitHub, a blockchain explorer, etc.), the license tells others whether and how they can use your code.

| License      | Meaning                                                |
| ------------ | ------------------------------------------------------ |
| `MIT`        | Anyone can use it freely                               |
| `GPL-3.0`    | Can be used, but derivative work must stay open-source |
| `UNLICENSED` | No one is permitted to use it                          |

### Example

```solidity
// SPDX-License-Identifier: MIT
```

This means: _"This code is published under the MIT license."_

### What happens if you skip it?

The compiler may throw a warning like:

```
Warning: SPDX license identifier not provided
```

> ✅ **Best practice:** Always include the SPDX identifier at the top of every Solidity file.

---

## 2. pragma

The `pragma` directive tells the Solidity compiler **which version** to use when compiling your contract.

### Example

```solidity
pragma solidity ^0.8.18;
```

### Breaking it down

| Part       | Meaning                     |
| ---------- | --------------------------- |
| `solidity` | The programming language    |
| `^0.8.18`  | The compiler version to use |

### Why is it needed?

Different versions of Solidity can have different syntax rules and security behaviors. Specifying the version ensures your contract is compiled exactly as intended.

---

### What does the `^` symbol mean?

```solidity
pragma solidity ^0.8.18;
```

This means: _"Use version 0.8.18 or any higher compatible version."_

| Version  | Allowed? |
| -------- | -------- |
| `0.8.18` | ✅ Yes   |
| `0.8.19` | ✅ Yes   |
| `0.8.20` | ✅ Yes   |
| `0.9.0`  | ❌ No    |

---

### Common pragma Examples

**Fixed version** — only exactly `0.8.18` will work:

```solidity
pragma solidity 0.8.18;
```

**Version range** — any `0.8.x` is allowed, but `0.9.x` is not:

```solidity
pragma solidity >=0.8.0 <0.9.0;
```

---

### Why Does the Solidity Version Matter for Security?

Older versions of Solidity had an **integer overflow** vulnerability. Consider this example:

```solidity
uint8 x = 255;
x = x + 1;
```

| Version           | Result                       |
| ----------------- | ---------------------------- |
| Old versions      | Silently wraps around to `0` |
| `0.8.0` and above | Throws an error (reverts)    |

> 🔒 Version `0.8.0` introduced **automatic overflow/underflow checks**, significantly improving contract security.

---

## 3. Contract Structure

A complete Solidity file combining everything discussed looks like this:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;

contract MyContract {
    // your code goes here
}
```

Each part plays a specific role:

| Line                              | Purpose                           |
| --------------------------------- | --------------------------------- |
| `// SPDX-License-Identifier: MIT` | Declares the open-source license  |
| `pragma solidity ^0.8.18;`        | Specifies the compiler version    |
| `contract MyContract { ... }`     | Defines the smart contract itself |

---
