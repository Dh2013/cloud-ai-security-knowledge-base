# Lesson 00.01.01.01 — Binary and Hexadecimal

[Chapter](README.md) · [Module](../README.md) · [Home](../../../../README.md)

**Status:** Drafted for study; not yet validated by the learner.

## Objectives

Explain base 2 and base 16; convert small numbers by hand; understand why bytes, masks and binary representations appear in security engineering.

## Micro-notion 1 — Binary (base 2)

Binary uses two digits: 0 and 1. Each position represents a power of two, starting at 2^0 on the right. For example, `1011` represents 8 + 0 + 2 + 1 = 11 in decimal.

| Position | 2^3 | 2^2 | 2^1 | 2^0 |
|---|---:|---:|---:|---:|
| Weight | 8 | 4 | 2 | 1 |
| Digit | 1 | 0 | 1 | 1 |

## Micro-notion 2 — Hexadecimal (base 16)

Hexadecimal uses 0–9 and A–F (values 10–15). A single hex digit represents four bits. `0x2A` equals 2 × 16 + 10 = 42. A byte contains eight bits and can be displayed as two hex digits, such as `2A`.

## Micro-notion 3 — Conversion and security relevance

`0010 1010` = `0x2A` = 42. Leading zeroes can preserve the display width, but do not change the numeric value. Hex is a representation, not encryption. It is useful for interpreting byte-oriented identifiers, file headers and cryptographic digests; it does not itself prove authenticity or confidentiality.

```python
value = 42
print(bin(value))      # 0b101010
print(format(value, "08b"))  # 00101010
print(hex(value))      # 0x2a
assert int("2A", 16) == int("101010", 2) == 42
```

## Exercises

1. Convert `1101` to decimal.
2. Convert 31 to binary and hexadecimal.
3. Convert `0xFF` to decimal and eight-bit binary.
4. Explain why a hexadecimal string is not necessarily an encrypted message.

## Corrections

1. 8 + 4 + 1 = 13.
2. `11111` and `0x1F`.
3. 255 and `11111111`.
4. Hex encodes a representation of numbers or bytes; it does not use a secret key to protect confidentiality.

## Flashcards

- How many bits correspond to one hex digit? Four.
- How many bits are in a byte? Eight.
- Is hex encryption? No.

## Vocabulary

Binary — binaire; hexadecimal — hexadécimal; bit — bit; byte — octet; place value — valeur de position.

## Mastery

- [ ] Convert five values both ways without a calculator.
- [ ] Run the Python example and verify the output.
- [ ] Explain the difference between encoding and encryption.
- [ ] Review in 1, 7, 30 and 90 days.

## References

- [Python built-in functions: bin, hex and int](https://docs.python.org/3/library/functions.html)
- [CS50 course materials](https://cs50.harvard.edu/x/)
