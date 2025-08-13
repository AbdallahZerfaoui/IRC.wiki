# IRC Nickname Protocol Compliance Review

I see several obvious issues related to nickname handling:

---

## 1. Overly Restrictive Nickname Character Validation

The `parse_nick` function in your `Server` class uses `std::isalnum` to validate nickname characters [1].  
This is **too restrictive** and does not comply with the IRC protocol specification.

**Protocol requirement:**  
Nicknames **MUST** allow at least:
- Alphanumeric characters
- Square and curly brackets: `[]{}`
- Backslashes: `\`
- Pipe character: `|`

Your current validation:
- Rejects valid IRC nicknames containing these allowed characters.
- Does not check for characters that **MUST NOT** be present in a nickname:
  - Space, comma, asterisk, question mark, exclamation mark, at sign.
- Does not check for characters that **MUST NOT** start a nickname:
  - Dollar sign, colon, channel type prefix, channel membership prefix.

---

## 2. Missing Nickname Length Enforcement

The code does **not** implement any length limit for nicknames.  
The *IRC Nickname Protocol Compliance & Handling* source identifies this as a problem:  
> "Nickname length limit (NICKLEN from RPL_ISUPPORT) is not enforced" [4].

**Protocol requirement:**  
- The server should advertise `NICKLEN` in `RPL_ISUPPORT` to define the maximum nickname length.
- The server must enforce this limit on incoming `NICK` commands.
- Without enforcement:
  - Clients might set nicknames longer than allowed.
  - Other servers or clients may truncate or reject the nickname, causing unpredictable behavior.

---

## 3. Incorrect Case Mapping for Uniqueness Checks

The `is_duplicate_nickname` function [6] performs **direct string comparison**:

```cpp
client.second.get_nickname() == nickname
